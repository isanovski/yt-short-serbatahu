# Tutorial Edit Video di Linux VPS — Panduan Eksekusi untuk Agen AI

Dokumen ini mengajarkan CARA mengedit video secara teknis di VPS Linux tanpa GUI,
dari praktik nyata lini video Isanovski (Aspal Rumput dan Serba Tahu). Isinya
instruksi kerja, bukan teori: apa yang dipasang, urutan kerjanya bagaimana, dan
jebakan apa saja yang sudah terbukti memakan waktu di VPS ini.

Tutorial ini hanya soal eksekusi teknis. Aturan GAYA (sistem apa untuk video apa,
angka gaya, tiga style Shorts sport, larangan footage, zona aman) tetap tinggal di
dokumen gayanya dan menang atas tutorial ini:

- Peta keputusan tunggal: `src/konten.md`
- Tiga style Shorts sport: `src/SportTigaStyle.md`
- Aturan lanskap sport: `src/Sport.md`
- Sistem Serba Tahu: `src/SerbaTahu.md`

Kalau tutorial ini bertabrakan dengan dokumen gaya, ikuti dokumen gaya.

## 1. Gambaran sistem

Edit video di sini 100 persen kode. Tidak ada Premiere, CapCut, atau editor GUI
apa pun, dan tidak ada layar di VPS. Rantai alatnya:

- **Python + Pillow (PIL)** — merakit gambar per frame: kartu penjelasan, caption,
  overlay angka, watermark, dan seluruh grafis digambar sebagai gambar, lalu
  ditempel ke frame video satu per satu.
- **ffmpeg / ffprobe** — memotong footage, encode x264, menggabungkan video dan
  audio, menormalkan loudness, dan memeriksa hasil akhir.
- **faster-whisper** — alignment: mencocokkan audio VO asli dengan naskah supaya
  tiap segmen visual tahu persis detik berapa ia tampil.

Alur baku semua lini, tidak bisa ditukar urutannya:

1. Skrip VO ditulis dulu dan dikirim ke Bos.
2. Bos merekam VO dengan suaranya sendiri.
3. Visual dibangun SATU KALI mengikuti timing VO itu. Tidak ada visual yang
   dibuat sebelum VO ada, dan tidak ada render ulang hanya untuk menebak timing.

Pola kontraknya: skrip dan rencana segmen ditulis sebagai kontrak (di lini sport
berupa JSON episode), lalu driver mesin merender dari kontrak itu. Episode baru
dibuat lewat driver template, bukan merakit ulang dari folder episode lama.
Perintah driver dan lokasi template ada di `src/konten.md` bagian `template`.

Canvas yang berlaku: vertikal 1080x1920 (sport 30 fps, Serba Tahu 24 fps) dan
lanskap 1920x1080 untuk video panjang. Angka lengkap per lini ada di
`src/konten.md`.

## 2. Persiapan VPS

Cek dan siapkan sebelum produksi pertama:

```bash
ffmpeg -version          # wajib ada; VPS ini menjalankan ffmpeg 8.x
ffprobe -version
python3 --version
python3 -m venv ~/workspace/tools/video-venv
source ~/workspace/tools/video-venv/bin/activate
pip install pillow faster-whisper
```

Hal yang wajib dicek satu per satu:

- **Font lokal.** Judul sport memakai font Anton; mesin juga membawa font lain
  (Archivo Black, Inter, Fraunces, dan kawan-kawannya) di folder font mesin
  template. Jangan mengandalkan font bawaan sistem selain DejaVu: teks yang
  dirender dengan font pengganti akan beda lebar dan bisa keluar kotak.
  Ukur teks selalu dari kotak glif nyata font aslinya, bukan perkiraan.
- **Ruang disk.** Cek `df -h` sebelum render besar. Hasil antara (frame PNG,
  klip potongan, WAV) cepat menumpuk; bersihkan sesudah episode selesai.
- **Jebakan /tmp kecil.** Di VPS ini `/tmp` adalah tmpfs hanya sekitar 512 MB.
  `pip install` paket ber-wheel besar (opencv, torch bawaan faster-whisper, dan
  sejenisnya) akan gagal `No space left on device` padahal disk utama masih
  kosong puluhan GB. Jalan keluar yang terbukti:

  ```bash
  mkdir -p ~/workspace/.pip-tmp
  TMPDIR=~/workspace/.pip-tmp pip install <paket-besar>
  rm -rf ~/workspace/.pip-tmp ~/.cache/pip
  ```

- **Satu pekerjaan besar dalam satu waktu.** VPS ini kecil dan CPU-nya dibagi.
  Dua render besar yang jalan bersamaan masing-masing berjalan sekitar separuh
  kecepatan (terbukti berulang kali). Render satu per satu, dan buat render
  bisa dilanjutkan dari checkpoint bila pekerjaannya panjang.
- **apt bisa sangat lambat** lewat proxy egress (pernah sekitar 24 menit) dan
  sebagian indeks bisa gagal unduh. Untuk installer yang memanggil apt di bawah
  `set -e`, pasang dulu paket yang kurang secara manual supaya tahap apt
  terlewati.

## 3. Sumber footage

- Unduh dengan yt-dlp, dan di VPS ini yt-dlp **wajib** memakai
  `--no-check-certificates` (sertifikat proxy egress tidak dipercaya certifi):

  ```bash
  yt-dlp --no-check-certificates -f "bv*[height<=1080]+ba/b[height<=1080]" <url>
  ```

- Unduh **satu per satu dan berjeda**, jangan paralel membabi buta. Hormati
  batas unduh sumbernya; satu kegagalan jangan dijawab dengan mengulang
  permintaan yang sama berkali-kali.
- **Label resolusi unggahan tidak bisa dipercaya.** Video yang dilabeli 1080p
  bisa ternyata lunak. Sebelum footage dipakai, ekstrak frame asli dari detik
  yang akan dipakai, crop wilayah subjeknya, dan nilai ketajamannya dari crop
  itu. Footage lama: utamakan master restorasi. Foto subjek untuk intro wajib
  foto HD yang tajam dari berkas aslinya, bukan crop frame siaran.
- Footage wajib **video bergerak beneran**; foto diam hanya untuk style yang
  memang memintanya (Style B Selingan dan segmen sejarah Style C). Subjek yang
  dibahas harus di tengah frame untuk crop 9:16.
- Timestamp segmen wajib diverifikasi seek akurat dari sumber asli: ekstrak
  frame dengan `-ss` SEBELUM `-i` pada detik yang dimaksud, beri label detiknya,
  dan periksa frame awal, tengah, akhir segmen. Jangan menebak timestamp dari
  contact sheet hasil filter `fps=` — pada sumber VFR hasilnya bergeser.
- Aturan sumber per lini (kompetisi apa yang dilarang, kredit sumber wajib di
  mana) ada di dokumen gaya. Ikuti itu; tutorial ini tidak mengulanginya.

## 4. Timing: alignment whisper adalah satu-satunya sumber

- Sesudah VO asli masuk, timing segmen **tidak pernah** ditebak dari panjang
  teks. Alignment faster-whisper atas audio VO asli adalah satu-satunya sumber
  timing: dari sanalah batas detik tiap frasa, caption, dan kartu ditentukan.
- **Teks diambil dari naskah bersih**, bukan dari transkrip whisper. Transkrip
  ASR hanya dipakai untuk mencocokkan posisi kata, tidak pernah dipercaya
  untuk angka, nama orang, dan nama tempat — ASR terbukti mengubah angka dan
  salah dengar nama. Transkrip yang kacau bukan bukti Bos mengubah naskah.
- Sebelum produksi, verifikasi VO dengan transkrip: apakah rekaman lengkap
  sampai kalimat terakhir naskah, dan apakah angka serta nama kunci terucap
  benar. Pemeriksaan ini pernah menangkap rekaman yang kehilangan paragraf
  penutup sebelum satu frame pun dirender.
- Nama klub dan kota asing di naskah rawan salah ucap oleh pembaca maupun TTS;
  eja fonetis di naskah bila perlu (contoh nyata: Lille ditulis "Lil").

## 5. Komposit: pola yang terbukti

Pola baku komposit lini ini, hasil dari beberapa kali kegagalan graf ffmpeg
(lihat bagian 7):

1. **Mix audio dulu, terpisah.** VO dan SFX digabung jadi SATU berkas WAV final
   (resep ducking di bagian 6) sebelum urusan gambar dimulai.
2. **Tempel overlay per frame pakai PIL.** Decoder ffmpeg mengeluarkan frame
   mentah (rawvideo) lewat pipe ke Python; PIL menggambar caption, kartu, dan
   overlay di atas tiap frame; hasilnya dialirkan lewat pipe kedua ke satu
   encoder x264 yang bersih. Tidak ada graf filter ffmpeg raksasa.
3. **Satu encode bersih.** Video hasil komposit digabung dengan WAV final,
   dinormalkan loudness-nya, selesai. Pass tambahan (watermark) dilakukan
   sebagai langkah terpisah yang pendek, bukan ditumpuk ke encode utama.

Kenapa begini: graf filter_complex besar dengan belasan input terbukti bisa
berhenti total secara deterministik di VPS ini (bagian 7). Jalur PIL per frame
lebih lambat per frame tapi tidak pernah macet, dan memberi kontrol piksel
penuh: teks auto-fit dari kotak glif nyata, posisi kartu persis, dan tidak ada
kejutan filter.

Aturan komposit yang mengikat dari dokumen gaya: teks tidak pernah tumpang
tindih, satu elemen teks aktif dalam satu waktu, semua teks muat di kotaknya,
dan semua elemen penting di dalam zona aman canvas.

## 6. Audio

- **Audio siaran dari sumber footage mati total.** Yang terdengar hanya VO,
  SFX pustaka, dan bila diminta musik atau ambience generik bebas lisensi.
- **Target loudness:** master sekitar −14 sampai −14,5 LUFS, true peak sekitar
  −1,0 (Serba Tahu) sampai −1,5 (sport). Ukur dengan `loudnorm` atau
  `ebur128` sesudah encode, jangan mengira-ngira dari peak sampel.
- **Ducking SFX di bawah VO memakai sidechaincompress, dan urutannya menentukan
  segalanya.** Input PERTAMA adalah sinyal yang di-duck (SFX), input KEDUA
  adalah key (VO). VO wajib di-`asplit` dulu karena dipakai dua kali: sekali
  sebagai key, sekali sebagai suara utama di mix akhir.

  ```text
  [vo]asplit=2[vomain][vokey];
  [sfx][vokey]sidechaincompress=threshold=...:ratio=...[ducked];
  [vomain][ducked]amix=inputs=2
  ```

  Urutan terbalik (`[vo][sfx]sidechaincompress`) membuat keluaran berisi VO
  terproses yang lalu dicampur lagi dengan VO asli: hasilnya suara ganda
  seperti menggema dan SFX hilang dari mix. Ini pernah benar-benar terjadi.
- Sesudah mix, **verifikasi dengan telinga dan angka**: cek SFX benar-benar
  terdengar di bawah VO, VO tunggal (tidak ganda), dan loudness sesuai target.
  Angka LUFS yang benar tidak membuktikan mix-nya benar.

## 7. Jebakan ffmpeg yang sudah terbukti di VPS ini

Daftar larangan berikut semuanya pernah kejadian nyata di VPS ini. Jangan
dibuktikan ulang.

1. **Graf filter raksasa bisa DEADLOCK deterministik.** Satu graf berisi 15
   input PNG `-loop 1` + sekuens PNG + `subtitles` + `sidechaincompress`
   berhenti total dua kali di ukuran keluaran yang persis sama (20.709.424
   byte): proses hidup, CPU nol, berkas tidak tumbuh. Membuang sidechain dari
   graf tidak menolong.
   → Pola benar: pola komposit bagian 5 (audio dimix terpisah, overlay ditempel
   PIL per frame, satu encode bersih).
   → Cara memastikan encode macet: cek field 14+15 `/proc/<pid>/stat` (waktu
   CPU proses) dua kali berjarak 10 detik. Tidak bergerak = macet, bunuh
   prosesnya, jangan ditunggu.

2. **Filter `loop=loop=-1` pada overlay membuat encode tidak pernah selesai.**
   Stream overlay tidak pernah EOF: kasus nyata encode jalan 100 menit, berkas
   membengkak 460 MB, moov tidak pernah tertulis, pekerjaan macet total.
   → Pola benar: PNG watermark sebagai input `-loop 1` terpisah, filter
   `overlay=...:shortest=1`, dan `-shortest` di keluaran. Sesudah pass
   watermark, WAJIB `ffprobe`: durasi hasil harus sama dengan berkas dasar.

3. **sidechaincompress terbalik = suara menggema.** Lihat bagian 6. Input
   pertama yang di-duck, kedua key. Selalu.

4. **Dua render besar bersamaan = separuh kecepatan masing-masing.** CPU VPS
   dibagi. Antrekan render, dan sampaikan ke Bos sejak awal bila ada dua
   pekerjaan berjalan, supaya waktu tunggunya tidak jadi kejutan.

5. **Skala pecahan pada render bisa menghasilkan dimensi bukan integer.**
   Pada lini Remotion, `--scale 1.3333` atas komposisi 1080x1920 menghasilkan
   tinggi 2559,936 dan ditolak saat stitch. Jalan keluarnya: daftarkan
   komposisi terpisah pada ukuran target persis (mis. 1440x2560) dan render
   tanpa `--scale`. Pelajaran umumnya: hitung dimensi keluaran sebelum render,
   jangan sesudah gagal.

6. **Render satu frame bisa menipu.** Pada proyek Remotion lini kartun, render
   satu frame selalu menghasilkan frame kosong (artefak flush composer).
   Untuk QA frame, render RANGE multi-frame lalu ekstrak frame-nya dengan
   ffmpeg. Frame pertama tiap render di lini itu juga selalu langit kosong;
   jangan menilai dari frame pertama.

## 8. Watermark dan elemen tetap

- Watermark channel wajib ada di semua final, dipasang sebagai pass terpisah
  sesudah render utama dengan pola anti-deadlock di bagian 7 nomor 2.
- Posisi dan ukurannya konsisten mengikuti dokumen gaya lini masing-masing
  (sport: ikon channel, persisten, posisi tetap). Jangan menggeser-geser antar
  episode.
- **Mulai sesudah intro.** Selama intro (mis. intro cutout sport 5 detik) tidak
  ada watermark, caption, atau label nama.
- Watermark tidak boleh menimpa teks lain. Kasus nyata yang pernah lolos:
  watermark menimpa huruf pertama subjudul kartu data. Saat gerbang frame,
  periksa khusus titik temu watermark dengan kartu dan caption.

## 9. Gerbang mutu WAJIB sebelum kirim

Tidak ada video yang dikirim ke Bos sebelum langkah ini, tanpa kecuali:

1. **Ekstrak frame contoh dari MP4 FINAL** (bukan dari berkas antara) lintas
   durasi: awal, tiap pergantian segmen penting, tengah, dan akhir. Susun jadi
   contact sheet dan LIHAT SENDIRI satu per satu.
2. QA otomatis (tidak ada frame hitam/beku, tidak ada silence aneh, loudness
   sesuai) hanya membuktikan spesifikasi teknis. Ia TIDAK membuktikan mutu
   visual. Laporan "lolos QA" tanpa melihat frame bukan gerbang.
3. Yang diperiksa dari frame final:
   - Teks tumpang tindih (caption menimpa kartu, watermark menimpa subjudul).
   - Keterbacaan kartu di atas footage sibuk: kartu data wajib punya latar
     cukup gelap; teks putih langsung di atas papan iklan stadion terbukti
     jadi kartu paling berantakan walau masih terbaca.
   - Latar atau footage yang berulang antar segmen tanpa alasan.
   - Komposisi intro: wajah subjek utuh tidak terpotong, badge tidak menutup
     mata, foto intro tajam (bukan crop lunak).
   - Angka di layar tampil statis penuh sejak awal (aturan lini sport:
     penghitung berjalan dilarang).
   - Teks bakar bawaan sumber (subtitle bawaan, logo channel sumber) sudah
     diblur sekecil areanya; latar sendiri tidak diblur.
4. **Frame diam tidak membuktikan gerak.** Untuk klaim gerak (zoom, pan, pop-up),
   bandingkan dua frame berjarak dari segmen yang sama dan ukur laju
   zoom/pan-nya.
5. Ukur ulang dari berkas final: durasi sama dengan durasi VO, resolusi dan
   fps sesuai canvas lini, loudness dan true peak di target.
6. Bila ada cacat yang tersisa dan tidak diperbaiki, **sebutkan terus terang**
   saat menyerahkan, jangan disembunyikan di balik kata "final".

## 10. Penamaan dan penyerahan

- **Setiap revisi wajib nama berkas berbeda**: `...-final-v1.mp4`,
  `...-final-v2.mp4`, dan seterusnya. Menimpa berkas lama membuat versi
  tertukar di HP Bos.
- Final disimpan rapi per episode di folder episode/goal-nya, bukan berserakan
  di folder unduhan atau /tmp. Berkas antara boleh dibuang sesudah final
  terverifikasi.
- Selain berkas master, buat salinan kirim yang lebih kecil (CRF sekitar 27)
  untuk dilampirkan di chat; master tetap disimpan utuh.
- Saat menyerahkan, sertakan selalu: judul upload usulan, caption usulan,
  ringkasan isi, dan daftar cacat sisa bila ada (bagian 9 nomor 6). Keputusan
  upload tetap di tangan Bos.

## 11. Penunjuk dokumen

- `src/konten.md` — peta keputusan tunggal dan semua angka gaya. Menang atas
  berkas lain bila ada selisih.
- `src/SportTigaStyle.md` — tiga style Shorts Aspal Rumput yang dibekukan
  26 November 2026 (A Cutout Pop-up, B Selingan, C Revisi Terakhir). Satu video
  satu style, dipilih sebelum skrip ditulis.
- `src/Sport.md` — sistem sport lengkap termasuk aturan lanskap dan standar
  teks tambahan.
- `src/SerbaTahu.md` — sistem Point Nemo Serba Tahu yang terkunci.
- `src/Root.md` dan `src/index.md` — daftar sistem terdaftar dan urutan baca
  repo ini.
- Template eksekusi (kontrak JSON + driver `mesin/buat.py`) ada di folder
  `template/` repo ini; salinan kerja kanonis lokal di `~/workspace/template-muse/`.

Tutorial ini terakhir diperbarui 27 November 2026, dari pengalaman produksi
nyata sampai tanggal itu.
