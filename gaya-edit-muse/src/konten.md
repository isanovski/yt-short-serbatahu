# konten.md — ✏️ semua isi yang bisa diganti

File pusat repo ini. Peta keputusan, prinsip inti, dan semua angka gaya tiap sistem ada di sini. File sistem di folder yang sama berisi cara kerja lengkapnya. Kalau angka di file sistem beda dengan file ini, file ini yang menang.

## peta
- `serbaTahu`: Sistem Point Nemo — TERKUNCI, satu-satunya untuk Serba Tahu — template eksekusi `template/serba-tahu/`
- `sport`: Sistem Sport Muse — standar lini sport — template eksekusi `template/sport/` — studi kanal pembanding: `StudiKanalSport.md` — studi match videos luar (Footballia, keluarga format match videos, thumbnail moment/face; resep pengelabuan Content ID-nya DITOLAK): `StudiMatchVideosLuar.md` — Shorts punya TIGA style resmi terkunci (dibekukan 26 Nov 2026): A Cutout Pop-up, B Selingan, C Revisi Terakhir — spesifikasi lengkap `SportTigaStyle.md`, angka ringkas di `tigaStyleSport` bawah — Style D Label Nempel **DITUTUP Bos 2026-12-03 malam** (video tes Idzes v1 ditolak, rebuild v2 juga dinilai jelek, perintah fokus hanya A/B/C): `StyleDLabelNempel.md` sekarang ARSIP studi dari `StudiFooftly.md`, `StudiGalinho.md`, `StudiChienTD.md`, BUKAN style aktif — mesin produksi aktif Shorts sport adalah HyperFrames (lihat `mesinHyperFrames` bawah), jalur PIL adalah legasi
- `eksperimen`: template dan pack pihak ketiga (Maliki, motion-skills) — bukan standar, wajib dilabeli eksperimen
- `stickman`: skill `directing-stickman-videos`, Mode Autopilot — lini sendiri
- `kartun3d`: skill `cartoon-3d-short` — lini sendiri, chat khusus — DITUTUP: Remotion dihapus total dari VM 30 Nov 2026
- `anime`: lini anime bahasa Inggris faceless (channel bekas ±600 subscriber, penonton luar negeri) — aturan keras: gambar AI dilarang total, visual hanya footage anime asli atau panel manga asli — spesifikasi `Anime.md`, angka ringkas di `angkaAnime` bawah — mesin produksinya HyperFrames
- `hyperframes`: MESIN produksi HTML ke MP4 (bukan lini konten) — lintas lini, terpasang dan terbukti di VM sejak 30 Nov 2026, pengganti Remotion — spesifikasi dan pelajaran produksinya `HyperFrames.md`, ringkasan di `mesinHyperFrames` bawah

## prinsip
1. VO dulu: naskah ke Bos, Bos merekam, visual mengikuti timing suaranya. Naskah bersih adalah kebenaran, bukan transkrip otomatis.
2. Satu video, satu sistem. Tidak mencampur sistem di tengah video.
3. Teks tidak pernah tumpang tindih. Satu elemen teks aktif dalam satu waktu, semua teks muat di kotaknya.
4. Gerbang visual wajib: frame dari MP4 final diperiksa sendiri sebelum kirim. Frame diam tidak membuktikan gerak, laju zoom dan pan ikut diperiksa.
5. Nama file beda tiap versi revisi (v2, v3, v4) supaya tidak tertukar di HP Bos.
6. Klaim repo atau skill hanya yang terpasang, terbaca, dan benar-benar terpakai dalam build. Kalau cuma idenya, katakan idenya.
7. Perubahan gaya lewat pratinjau pendek dan acc Bos dulu, bukan langsung render penuh.

## template
Template eksekusi tinggal di folder `template/` repo ini sebagai salinan snapshot. Salinan kerja kanonis lokal ada di `~/workspace/template-muse/`. Episode baru WAJIB dibuat lewat driver template, bukan merakit ulang dari folder episode lama.
- `sport`: **JALUR LEGASI mesin lama (PIL), BUKAN jalur baku sekarang** — produksi aktif memakai HyperFrames (lihat `mesinHyperFrames`). Catatan legasi: prompt `PROMPT-SKRIP.md`, kontrak `naskah/contoh.json`, driver `python3 mesin/buat.py naskah/<episode>.json --vo <vo.wav> --klipdir <folder-klip> --keluar <mp4>`. Teruji 18 Nov 2026: contoh Ronaldo direproduksi dari JSON saja, alignment 232/232 token, caption 88 potong maksimal 3 kata (standar caption LAMA, sudah digantikan aturan kunci 3 Des 2026 di `angkaSport`), jendela overlay sama persis dengan final v4 yang di-acc Bos.
- `serbaTahu`: prompt `PROMPT-NASKAH.md`, kontrak `naskah/contoh.json`, driver `python3 mesin/buat.py naskah/<episode>.json --vo <vo.wav> --keluar <mp4>` (opsi `--babak` untuk subset). Teruji 18 Nov 2026: babak 1-2 episode Prancis 12 Zona Waktu dirender dari JSON saja (30,75 detik), frame hook, kartu angka Kertas Stiker, pill kuis, dan penghitung lolos pemeriksaan sendiri.
- Batas template Serba Tahu yang masih berlaku: panggung kustom per topik (globe gnomonic, diagram khusus) tetap ditulis sebagai modul perluasan lewat `panggung.jenis: "kustom"`; peraga `rute` terpasang tapi belum teruji render; sorot wilayah bertahap belum ada (sorot tampil sekaligus); render peta lambat, sekitar 1-1,6 detik per frame.

## angkaSerbaTahu
- `canvas`: 1080×1920, 24 fps, animasi 2D penuh digambar kode (PIL)
- `zonaAman`: x 62-928, y 162-1598
- `centerHeadline`: x 540 — `centerCaption`: x 495 (watermark juga x 495)
- `naskah`: 230-280 kata, 6 babak, kalimat terakhir melingkar ke klaim pembuka
- `visualDiamMaks`: 10 detik — `transisiBabak`: ganti warna latar, crossfade 0,5 detik
- `audio`: master sekitar -14,5 LUFS, true peak maksimal -1,0

## angkaSport
- `canvas`: 1080×1920, 30 fps
- `mesin`: HyperFrames adalah jalur baku produksi Shorts sport sekarang — jalur komposit PIL per frame adalah LEGASI mesin lama, bukan jalur aktif
- `zonaAman`: semua teks dan elemen penting di dalam x 40–930, y 150–1580 — pengecualian satu-satunya watermark di zona jangkar
- `caption`: DIKUNCI Bos 3 Des 2026 — maksimal 4 KATA per potong, tampilan kecil polos seperti subtitle normal dan jelas terbaca, posisi agak ke atas dari dasar frame (baseline ±1509), motion kata langsung muncul TAJAM + naik pendek (blur-to-sharp DILARANG), DILARANG default template yang sama antar video (perlakuan dipilih per video dari 14 preset/variasi), BAR HITAM SOLID bukan default, contoh terpilih Blunder Fatal: teks Anton putih stroke hitam tebal langsung di footage TANPA bar, lantai auto-fit font 64 (potong lebih pendek daripada mengecilkan font)
- `kartu`: pool 20 template penjelasan struktural BERBEDA, pilihan ACAK adalah default — segmen grafis data wajib berlatar visual bukan gradasi polos — teks penjelasan hilang dari layar begitu penjelasannya selesai — lencana/bar nama/kredit footage tampil ±4 detik di awal adegan saja
- `kartuPenghitung`: y 810 — `pillPenutup`: mulai y 940
- `footage`: wajib video bergerak, subjek fokus di tengah, timestamp dari sheet seek akurat — footage UEFA dilarang total — klip Premier League kontinu dipecah di bawah ±5 detik (bisa kena blokir global)
- `blur`: hanya logo/bug BROADCAST yang diblur — watermark/logo SUMBER dibiarkan — latar tidak diblur (pengecualian: latar intro cutout digelapkan TANPA blur)
- `komposisi`: grafis-dulu — footage aksen 2-4 detik per momen, tanpa momen utuh (gol, overtake, insiden tidak ditayangkan penuh)
- `audio`: master sekitar -14,5 LUFS, true peak sekitar -1,5, SFX di-duck di bawah VO — audio siaran mati total, crowd dari pustaka generik bebas lisensi
- `watermark`: @aspalrumput wajib di semua final — dipasang PERTAMA sebagai jangkar tetap sebelum elemen lain, lockup di zona jangkar x 40–404, y 48–126, semua elemen lain menyesuaikan supaya tidak tabrakan (aset kanonis vertikal/lanskap + pill lanskap per kategori tetap seperti di `Sport.md`)
- `ujiChecks`: tab Checks YouTube Studio diperiksa dari unggahan tidak publik sebelum tayang; keputusan tayang dari hasilnya, dicatat di berkas info episode
- `campuranEpisode`: data dan rekor dominan grafis = mesin iklan; reaksi event footage aksen = mesin penonton

## tigaStyleSport
Shorts Aspal Rumput resmi tiga style (dibekukan Bos 26 Nov 2026, spesifikasi lengkap `SportTigaStyle.md`). Satu video satu style, dipilih sebelum skrip ditulis, tidak dicampur.
- `styleA-cutout-popup`: style utama — intro cutout 5 detik FORMULA TERUKUR 3 Des 2026: VO WAJIB dari detik 0 menimpa intro (intro bisu hanya SFX DILARANG), hero tinggi 80–89% frame dengan kepala y 12–20% dan dasar menyentuh tepi bawah, figur samping DI BELAKANG hero dan TERANGKAT (kepala y 4–8%, tinggi tampak 46–51%, badan tertutup hero berakhir ±y 52–55%), teks besar menimpa torso bawah hero y ±54–81% lebar 80–90% frame (label kecil di strip oranye, kata raksasa sampai 13% tinggi frame, baris kedua di strip gelap, strip kuning teks hitam), figur masuk berurutan 0,25/0,50/0,75/1,00 detik lalu DIAM TOTAL tanpa goyang, TANPA outline putih (potongan bersih + bayangan lembut, kesan stiker dari stroke hitam tebal teks), BADGE PILL MERAH SUDAH TIDAK ADA, caption dilarang selama intro, latar spesifik episode digelapkan TANPA blur dengan gerak halus boleh — VO 200-280 kata — durasi 85-115 detik — penutup pertanyaan A/B — mesin sport penuh (caption kunci 3 Des 2026: maks 4 kata per potong dipilih per video dari 14 preset, 20 template penjelasan struktural berbeda dengan pilihan acak sebagai default, palet acak, SFX pustaka, angka statis) — watermark ikon bola sesudah intro
- `styleB-selingan`: model episode Jay Idzes — slideshow foto pers satu foto per fakta + 1-2 sisipan footage — tanpa kartu intro terpisah (detik pertama foto full frame + teks Anton pop) — durasi sekitar 40 detik — subtitle wajib preset mesin sport (aturan caption kunci 3 Des 2026, maks 4 kata per potong), teks penjelasan wajib kartu pool template mesin (20 template, pilihan acak default) — angka STATIS penuh, penghitung berjalan DILARANG (aturan Bos 26 Nov 2026) — watermark bola belah dua sesudah intro — isi/urutan/sudut cerita wajib orisinal
- `styleC-revisi-terakhir`: durasi 40-60 detik — naskah 120-180 kata — tanpa intro (frame 0 langsung momen kunci + caption hook) — kalimat VO pertama adalah klaim judul — momen kunci boleh diulang multi-sudut sebagai ritme — berhenti di fakta/vonis terakhir, tanpa penutup A/B — untuk memecah satu peristiwa panas jadi beberapa video sempit + trivia evergreen — PAGAR TETAP PENUH: footage UEFA dilarang, sumber bersih + kredit wajib, akurasi tidak dilonggarkan, angka statis, caption tetap sistem kita maks 4 kata per potong (aturan kunci 3 Des 2026); yang diambil struktur dan ritmenya, bukan kelonggaran sumber/akurasinya
- `styleD-label-nempel`: **DITUTUP Bos 2026-12-03 malam** — BUKAN style aktif, jangan diproduksi; `StyleDLabelNempel.md` hanya arsip studi

## angkaAnime
Lini anime bahasa Inggris (spesifikasi lengkap `Anime.md`). Keputusan Bos 29 Nov 2026.
- `visual`: gambar AI DILARANG TOTAL — hanya footage anime asli potongan pendek atau panel manga asli
- `shorts`: ranking countdown kerangka Anime Baka dari data poll RESMI, tanpa CTA subscribe, tanpa outro — format poll jangan diusulkan terus-menerus (koreksi Bos 30 Nov 2026)
- `panjang`: essay per bab, VO per bab diverifikasi satu-satu
- `canvas`: Shorts 1080×1920 30 fps — panjang 1920×1080
- `caption`: karaoke per kata font Anton, kata aktif kuning, duduk di BAR HITAM SOLID (tidak melayang di atas gambar), ganti tepat di detik akhir chunk
- `panelManga`: edisi berwarna resmi, crop hindari watermark scanlator pojok kanan bawah, kartu berbingkai putih di atas latar blow-up blur, panel kecil wajib lebar tampil eksplisit + upscale Lanczos
- `audio`: master sekitar −14,4 LUFS, true peak sekitar −1,3
- `jamUpload`: Shorts 07.00 WIB — panjang 04.00 WIB utama, 07.00 WIB alternatif

## mesinHyperFrames
Mesin render HTML/CSS/GSAP ke MP4 (spesifikasi lengkap `HyperFrames.md`). Bukan lini konten.
- `status`: CLI v0.10.2, terpasang dan terbukti di VM sejak 30 Nov 2026 — Remotion dihapus total di hari yang sama, jangan pasang lagi tanpa instruksi Bos
- `envWajib`: `TMPDIR=~/workspace/.npm-tmp`, `ELECTRON_DISABLE_SANDBOX=1`, `HYPERFRAMES_CACHE_DIR=/opt/hf-cache` — pakai example blank; registry resmi 448 entry (210 block + 238 component) lewat `npx hyperframes catalog`, dipasang HANYA dengan `hyperframes add <nama>` (class CSS peniru nama block BUKAN pemakaian registry); pilih entry sesuai video yang dibahas; referensi CDN entry wajib self-host ke `assets/`
- `alur`: init blank → tulis index.html → check 0 error sesudah tiap edit → snapshot dibaca sendiri → render → normalisasi loudness → gerbang frame MP4 final
- `kontrak`: elemen berwaktu wajib clip + data-start + data-duration; satu timeline paused di `window.__timelines`; jangan tween opacity pada .clip; font lokal via @font-face; semua video/audio ber-id unik
- `jebakanTerbukti`: audio komposisi wajib AAC .m4a (WAV gagal 416); tween fromTo berulang wajib immediateRender false; video data-start tidak boleh bersarang dalam elemen ber-data-start; img wajib lebar tampil eksplisit; render mentah bisa −21,6 LUFS jadi normalisasi + ukur ulang wajib
- `performa`: satu render dalam satu waktu; video 60-95 detik berat = 20-36 menit render; persen render tidak bisa dibaca di tengah jalan
- `registry`: katalog resmi 448 entry (210 block + 238 component) via `npx hyperframes catalog`; sah HANYA bila dipasang `hyperframes add <nama>` ke proyek — CSS tulisan tangan peniru nama block dilarang diklaim sebagai registry; entry dipilih sesuai video yang dibahas; block lama berpanggung 1920×1080 wajib re-layout portrait; CDN entry wajib self-host; subtitle kunci sport: maks 4 kata per potong, kecil polos, motion langsung muncul tajam tanpa blur (`per-word-rise` edit source)
- `telemetry`: usage note ke HeyGen TIDAK dijalankan, keputusan di tangan Bos

## audio
- `pola`: VO Bos adalah tulang punggung semua lini, tidak diganti suara sintetis kecuali Bos yang meminta
- `ducking`: urutan sidechaincompress `[sfx][vokey]` — sinyal yang di-duck dulu, key VO kedua
- `renderSport`: LEGASI mesin lama — graf overlay ffmpeg besar dilarang (deadlock), jalur komposit PIL per frame adalah jalur lama; produksi sport aktif sekarang memakai HyperFrames (lihat `mesinHyperFrames`)
