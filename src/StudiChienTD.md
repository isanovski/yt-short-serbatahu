# STYLE CHIENTD — Spesifikasi Style Montage Skill Bola (dari @chientdshorts)

Studi 3 Des 2026 dari 6 sampel Shorts asli channel. Spesifikasi ini ditulis supaya editor lain bisa mengeksekusi tanpa menonton ulang. Semua angka diukur dari frame sampel (sheet bukti di folder `sheet/`), bukan tebakan.

## Sampel yang dibedah

| ID | Judul | Upload | Durasi | Views saat diambil | Peran dalam studi |
|---|---|---|---|---|---|
| 9ELDxWEZXc8 | Legendary Counter Attack | 16 Okt 2026 | 14,5 dtk | ±9,4 jt | Serangan balik satu play + replay gol |
| M8XDAJv7PXg | GOAT Bicycle Kick Journey | 8 Sep 2026 | 18,7 dtk | ±9,1 jt | Montage 4 klip satu skill |
| k9TEJ9rLsnc | GOAT show off his skills | 2 Sep 2026 | 21,5 dtk | ±4,8 jt | Format eskalasi "Challenge Level" |
| gS_CLg6phkc | When Messi Teachs Teammates | 27 Agu 2026 | 17,0 dtk | ±4,8 jt | Dua pemain berlabel, latihan ke laga |
| ZgWf6Sv8dAA | Which goal better? | 3 Nov 2026 | 16,1 dtk | ±2,6 jt | Format komparasi dua gol mirip |
| KbMsa5djWlk | Practice makes perfect Messi | 25 Nov 2026 | 17,8 dtk | ±255 rb | Sampel terbaru, format practice vs game |

File video di `sampel/`, contact sheet di `sheet/<id>-full.jpg` (1 frame per detik) dan `sheet/<id>-awal.jpg` (2 fps untuk 3 detik pertama), frame ukur resolusi asli di `sheet/ukur-*.png`.

## 1. Format dan struktur

- **Kanvas 1080×1350 (rasio 4:5)**, bukan 9:16. Footage broadcast 16:9 di-crop tengah masuk ke 4:5. (Bukti: ffprobe semua sampel 1080×1350.)
- **Durasi 14–22 detik.** Tidak pernah lebih panjang dari ±22 dtk di sampel.
- **TANPA intro.** Tidak ada kartu judul pembuka, tidak ada hitung mundur, tidak ada logo pembuka. Frame 0 langsung footage aksi, dan label pemain sudah menempel sejak frame 0–0,5 dtk. (Bukti: semua `sheet/*-awal.jpg` frame pertama.)
- **TANPA voice over dan TANPA caption narasi.** Tidak ada satu pun teks kalimat penjelas di 6 sampel. Seluruh cerita dibawa oleh pilihan klip, label nama, dan judul ketik pendek. Audio di luar bedah frame ini, tapi formatnya montage musik, bukan narasi.
- **Struktur baku:** 1 tema skill/momen → 2–6 klip pendek, satu aksi per klip → klip terakhir selalu puncak (gol atau aksi terbaik) → fade gelap penutup. Varian struktur:
  - *Satu play penuh* (v1): satu serangan utuh 0–11 dtk, lalu potong flash ke replay sudut dekat untuk golnya (11–14,5 dtk).
  - *Montage eskalasi* (v2, v3): klip-klip skill yang sama makin sulit, judul segmen naik level ("CHALLENGE LEVEL 1" → "LEVEL 999+").
  - *Practice vs game* (v6): segmen latihan dulu (label segmen "MESSI ON PRACTICE"), lalu satu klip laga utuh (label "ON GAME") membuktikan skill yang sama.
  - *Komparasi* (v5): gol pemain A jalan sebagai klip utama, gol mirip pemain B muncul sebagai inset bertopeng di tengah play.

## 2. Label pemain (elemen paling khas, ADA DI 6/6 SAMPEL)

- Teks nama pemain HURUF BESAR SEMUA, font sans display **heavy rounded bold, sedikit miring (italic)**, tanpa bar/pill di belakangnya (kecuali saat glow menyala, lihat §5).
- **Warna berkode pemain, konsisten satu video penuh:** pemain utama **kuning #FFD800–#FFE600**, pemain kedua **hijau neon #00E63E–#00FF41**. Di v1 semua pemain Argentina berlabel kuning (COACH, MOLINA, ALVAREZ, M.ALLISTER, MESSI, DI MARIA) bergantian mengikuti pemegang bola.
- **Penanda segitiga kecil** warna sama dengan teks, tepat di bawah teks, menunjuk ke kepala pemain.
- Posisi: menempel **di atas kepala pemain, mengikuti geraknya frame per frame** (tracking). Label tidak pernah statis di layar sementara pemainnya bergerak.
- Ukuran: tinggi huruf ±36–44 px di kanvas 1350 (±2,7–3,3% tinggi frame). Di shot jauh label tetap ukuran layar yang sama, jadi relatif besar terhadap pemain kecil — memang disengaja supaya terbaca.
- Label muncul sejak detik 0 untuk pemain pembuka; label pemain lain muncul saat pemain itu jadi pusat aksi, hilang saat fokus pindah.
- Bukti: `sheet/ukur-v1-t3.png` (label MOLINA kuning + segitiga di atas kepala), `sheet/gS_CLg6phkc-awal.jpg` (MESSI kuning dan MBAPPE hijau berdampingan sejak frame 0).

## 3. Judul ketik (typewriter, ADA DI 5/6 SAMPEL)

- Judul pendek 2–4 kata, HURUF BESAR, font yang sama dengan label (heavy rounded bold), **diketik huruf per huruf** dari kiri, total ±1–1,5 detik sampai lengkap. (Bukti progres ketik: `sheet/9ELDxWEZXc8-awal.jpg` "LEGE → LEGENDARY CO → LEGENDARY COUNTER AT…", `sheet/k9TEJ9rLsnc-awal.jpg` "CHAL → CHALLENGE LE…".)
- **Warna per kata, bukan satu warna:** kata pertama hijau neon, kata berikutnya merah #FF2222, kata angka/penutup magenta #FF00E5. Contoh terukur: "LEGENDARY COUNTER ATTACK" hijau semua (v1, pengecualian satu warna); "CHALLENGE (merah) LEVEL (hijau) 1 (magenta)"; "WHICH (hijau) GOAL BETTER? (merah)"; "MESSI'S (hijau) BICYCLE KICK (merah)"; "MESSI (hijau) ON PRACTICE (merah)".
- Ukuran: tinggi huruf ±44–52 px (±3,3–3,9% tinggi frame); judul v1 membentang ±79% lebar frame.
- Posisi default: **kiri, menempel tepi kiri x≈2–8%, y≈33%** (v3, v5, v6) sampai **y≈45–48%** (v1, sejajar garis watermark). Varian: top-center y≈5% (v2 "MESSI'S BICYCLE KICK").
- Judul tinggal di layar ±2–4 detik lalu hilang bersih. Tidak ada judul yang bertahan sampai akhir video.
- Bayangan teks: drop shadow gelap lembut, tanpa stroke tebal dan tanpa bar.
- Bukti ukur: `sheet/ukur-v1-t3.png` (judul hijau y≈45–48%, lebar ±79%).

## 4. Watermark channel

- Teks "chientd" lowercase, font rounded, **putih opacity ±40–50%**, tinggi ±28–32 px (±2,2% tinggi frame).
- Posisi statis sepanjang video: **tepi kiri x≈0–4%, y≈44–46%**. Tidak bergerak, tidak berubah ukuran, ada di semua klip dan semua sampel (6/6).
- Bukti: `sheet/ukur-v6-t25.png` (watermark di x≈45–190, y≈605 dari 1350).

## 5. Efek khas pada pemain dan bola

- **Spotlight lingkaran lembut (4/6):** lingkaran radial putih transparan, tepi feather lebar, diameter ±22–28% lebar frame, dipasang **di kaki pemain kunci** saat dia pemegang bola utama. Di v1 spotlight berpindah dari pemain ke pemain mengikuti aliran bola. Di v5 spotlight ada di dalam inset untuk Messi. Bukti: `sheet/ukur-v1-t3.png`, `sheet/9ELDxWEZXc8-full.jpg`.
- **Glow outline siluet (3/6):** pada momen "power-up" (hook pembuka v5/v6, puncak tendangan v2), siluet pemain diberi **garis cahaya putih kehijauan/cyan dengan bloom ±15–25 px**, menyala ±1–2 detik. Saat glow menyala di v6, label pemain berubah memakai **pill sobek hijau tua/hitam** di belakang teks kuning. Di v2 glow berwarna emas mengikuti lekuk badan/kaki saat bicycle kick. Bukti: `sheet/ukur-v6-t25.png`, `sheet/ZgWf6Sv8dAA-awal.jpg` frame 3–6, `sheet/M8XDAJv7PXg-awal.jpg` frame 5–6.
- **Streak cahaya bola (4/6):** garis cahaya mengikuti lintasan bola sesaat sesudah tendangan — kuning di v2, berkas biru-putih vertikal di v3/v4, busur ungu di v5, putih di v5/v6. Durasi ±0,3–0,8 detik, menggambar arah bola lalu hilang.
- **Cincin penanda bola (situasional, v3):** ring merah tipis diameter ±2–3% lebar frame mengelilingi bola pada shot sangat jauh supaya bola ketemu mata.
- **Emoji stiker (3/6):** emoji besar (🥶 dan sejenisnya) ±8–11% lebar frame, melayang di samping pemain atau menutupi wajah pemain (v2), muncul di momen reaksi/penekanan, bukan dekorasi permanen. Bukti: `sheet/ukur-v6-t25.png` (emoji biru ±110 px di kanan pemain).
- **Inset komparasi bertopeng (khas v5):** klip kedua dipasang sebagai jendela di tengah frame utama, tepinya **mask organik kasar seperti sobekan kuas**, isi inset digelapkan, spotlight putih di pemain inset. Ukuran inset ±45–55% lebar frame, tampil ±4–5 detik di tengah play klip utama.

## 6. Transisi dan ritme potong

- **Hard cut adalah transisi default** antar klip. Tidak ada dissolve/wipe dekoratif.
- **Flash full-frame 2–4 frame** di pergantian segmen besar: putih-kuning menyilaukan (v1 sebelum replay gol, v3 antar level, v4), kadang **wash warna** oranye/merah (v4) atau hijau (frame terakhir v4). Flash dipakai hemat, 1–2 kali per video, selalu di batas segmen, bukan di tiap potong.
- **Ritme:** 2–6 klip per video 14–22 dtk → klip rata-rata 3–6 dtk, setara **±2–4 potongan per 10 detik**. Potongan selalu di puncak aksi (bola ditendang, skill terjadi), bukan di tengah gerakan mati.
- **Push-in lambat** dipakai di hook v6 (zoom masuk ke pemain diam ±2 dtk sebelum glow menyala). Selain itu kamera mengikuti footage asli apa adanya.
- **Penutup: fade ke hitam/gelap ±0,3–0,5 detik** di ujung (v2, v3, v6 frame terakhir tampak jelas menggelap). **Tanpa outro, tanpa kartu akhir, tanpa CTA, tanpa logo penutup** (6/6).

## 7. Perlakuan footage dan palet

- Grade **vivid**: saturasi dan kontras dinaikkan dari broadcast asli; hijau rumput pekat, jersey jenuh. Tidak ada filter sinematik redup.
- Footage bermacam sumber (broadcast, fan-cam, klip latihan) dipakai apa adanya termasuk watermark sumber orang lain yang kebetulan ada (v4 ada watermark PES2020 dari sumbernya) — untuk Aspal Rumput ini TIDAK ditiru, lihat catatan adaptasi.
- Palet teks/efek tetap: **kuning #FFD800, hijau neon #00E63E, merah #FF2222, magenta #FF00E5, putih**. Empat warna neon di atas hijau rumput adalah identitas visualnya.

## 8. Yang konsisten vs sekali pakai

**Sistem (wajib kalau memakai style ini):** format pendek 14–22 dtk; tanpa intro; label pemain tracking berkode warna + segitiga; judul ketik multi-warna yang hilang sendiri; watermark kecil statis kiri-tengah; hard cut + flash hemat di batas segmen; satu aksi per klip; grade vivid; fade gelap penutup tanpa outro.

**Semi-konsisten (pakai sesuai momen):** spotlight kaki (4/6), streak bola (4/6), glow siluet (3/6), emoji stiker (3/6).

**Sekali pakai / varian format:** inset bertopeng komparasi (v5), cincin bola merah (v3), judul top-center (v2), pill gelap di belakang label saat glow (v6), label segmen "ON GAME" (v6), angka level raksasa "999+" (v3).

## 9. Resep eksekusi per video (checklist editor)

1. Pilih SATU tema: satu skill, satu play, satu komparasi, atau satu progresi level. Kumpulkan 2–6 klip, satu aksi per klip, urutkan dari yang ringan ke puncak.
2. Potong tiap klip tepat di aksi; total 14–22 dtk. Buang semua jeda mati.
3. Grade semua klip ke vivid yang sama (samakan saturasi/kontras antar sumber).
4. Pasang label tracking untuk pemain pusat sejak frame 0 (kuning) dan pemain kedua bila ada (hijau), lengkap dengan segitiga; keyframe mengikuti kepala.
5. Ketik judul tema di 0–1,5 dtk (kiri y≈33%, warna per kata), biarkan 2–4 dtk, hapus.
6. Tandai puncak tiap klip: spotlight di kaki pemegang bola utama; streak sesudah tendangan terbesar; glow siluet hanya untuk hook atau puncak terakhir.
7. Flash 2–4 frame hanya di batas segmen besar; akhiri dengan fade gelap 0,3–0,5 dtk. Tidak ada outro.
8. Watermark channel kecil statis di kiri y≈45%.

## 10. Catatan adaptasi untuk Aspal Rumput (bukan bagian style asli)

- **Rasio:** style asli 4:5. Aspal Rumput terkunci 1080×1920 — pakai persentase posisi yang sama persis, kalikan ukuran px dengan 1,42 (1920/1350).
- **VO dan caption:** style asli tanpa VO dan tanpa caption. Pipeline Aspal Rumput yang terkunci adalah VO dulu + caption. Style ini paling aman dipakai sebagai **lapisan visual footage** (label, spotlight, glow, streak, flash) di bawah VO dan caption Aspal Rumput, bukan mengganti pipeline.
- **Watermark:** jangan tiru posisi/teks chientd; pakai lockup Aspal Rumput di zona jangkarnya sendiri yang sudah terkunci.
- **Footage UEFA tetap terlarang** untuk Aspal Rumput walau channel ini memakainya bebas; saringan footage mengikuti aturan lini sendiri.
- **Emoji:** aturan lini sport Aspal Rumput melarang emoji di teks layar — emoji stiker chientd hanya dipakai bila Bos memberi pengecualian per video.

## 11. Pemetaan ke HyperFrames registry resmi (448 entry)

Semua nama entry di bawah diverifikasi ada di `catalog-full.json` (katalog resmi 448 entry di `~/workspace/konten-sport-blunder-fatal/hf-registry-test/`). Tidak ada nama karangan.

| Elemen style | Entry registry persis | Catatan pemakaian |
|---|---|---|
| Judul ketik huruf per huruf | `caret-swap` (component) | Padanan terdekat untuk typewriter. Perlu edit source: warna per kata (hijau/merah/magenta), font heavy rounded, posisi kiri y≈33%. |
| Judul tema versi slam (alternatif bila ketik tidak dipakai) | `headline-slam` (component), `char-slam-explode` (component) | Bukan ketik; hanya cadangan gaya masuk teks. Jangan dicampur dalam satu video dengan ketik. |
| Label segmen statis ("ON GAME", "LEVEL 999+") | `lt-kicker-name` (block), `lt-clean-bar` (block) | Perlu edit source: teks + warna neon; block berpanggung landscape, perlu re-layout portrait. |
| Label pemain tracking + segitiga penunjuk | **Tidak ada padanan** | Tidak ada entry label tracking pemain di katalog. Bangun custom: teks + segitiga SVG di komposisi, posisi di-keyframe manual mengikuti kepala. `badge-pop` (component) bisa meminjam animasi pop-in labelnya saja. `lt-soft-pill` (block) hanya untuk label statis, bukan tracking. |
| Spotlight lingkaran lembut di kaki | `yt-feather-highlight` (component) | Langsung pakai sebagai overlay radial feather; posisi/scale di-keyframe manual mengikuti pemain. Alternatif: `spotlight-card` (component) untuk spotlight kartu, kurang cocok untuk kaki pemain. |
| Glow outline siluet pemain | `light-edge` (block) | Shader WebGPU edge glow — **berisiko berat/gagal di VM CPU ini**, jangan diandalkan. Jalur praktis custom: cutout pemain (rembg) + glow CSS berlapis untuk pose beku; `freeze-frame-dressing` (block) membantu dressing cutout-nya, tapi bukan glow gerak. Glow pada pemain bergerak = pekerjaan rotoscope di luar registry. |
| Streak cahaya lintasan bola | `tracing-beam` (component) | Beam mengikuti path — perlu edit source: gambar path manual per shot mengikuti lintasan bola. Alternatif trail: `echo-trail` / `echo-smear` (component) untuk jejak gerak, bukan garis cahaya. |
| Flash putih antar segmen | `flash-through-white` (block) | Bentuknya halaman demo blueprint, bukan drop-in (temuan uji registry 3 Des): bedah source-nya, ambil efek flash-nya saja. |
| Flash wash warna (oranye/kuning) | `editorial-flash-overlay` (block) | Overlay flash editorial; perlu edit source untuk warna wash dan durasi 2–4 frame. Panggung landscape, re-layout portrait. |
| Potong beat + freeze puncak | `beat-freeze-cut` (block) | Untuk potongan sinkron beat dan freeze puncak aksi; block lama berpanggung 1920×1080, wajib re-layout manual ke portrait sebelum pakai. |
| Hard cut antar klip | — (bawaan komposisi) | Bukan entry registry; susun klip berurutan di timeline komposisi. |
| Fade gelap penutup | `fade-through` (component) | Langsung pakai sebagai fade penutup 0,3–0,5 dtk. Alternatif `transitions-dissolve` (block). |
| Push-in lambat di hook | `yt-camera-move` (component) | Camera zoom creator-style; edit durasi/easing saja. `cinematic-zoom` (block) hanya bila perlu zoom transisi dramatis (blueprint, bedah source). |
| Emoji stiker melayang | `caption-emoji-pop` (component) | Aslinya caption-style; perlu edit source untuk jadi stiker bebas melayang di samping pemain. Animasi masuknya bisa dibantu `spring-pop` (component). |
| Cincin penanda bola | **Tidak ada padanan bersih** | `hw-callout-circle` (component) bergaya gambar tangan, tidak cocok dengan ring bersih chientd. Custom ringan: lingkaran SVG + keyframe tracking manual. |
| Inset komparasi bertopeng organik | **Tidak ada padanan** | Pencarian picture-in-picture di katalog = 0 hasil. `comparison-split` / `before-after-wipe` (component) hanya split lurus/wipe, bukan inset bertopeng sobek. Custom penuh: klip kedua + mask SVG organik di komposisi. |
| Watermark statis kiri-tengah | **Tidak ada padanan** | Pencarian watermark di katalog = 0 hasil. Custom: elemen teks/gambar statis (untuk Aspal Rumput pakai lockup zona jangkar yang sudah ada). |
| Grade vivid footage | **Tidak ada padanan grade global** | `grade-split-reveal` (component) itu reveal perbandingan grade, bukan grade penuh. Custom ringan: filter saturate/contrast pada elemen video di komposisi. |
| Slow-motion puncak aksi | — (di luar registry) | Atur playbackRate klip di komposisi atau pra-proses ffmpeg; tidak ada entry slow-motion khusus di katalog. |

## 12. Elemen paling susah direplikasi di HyperFrames VM ini (penilaian jujur)

1. **Tracking label/spotlight/cincin mengikuti pemain dan bola.** Ini jantung style-nya dan HyperFrames tidak punya motion tracking; semua posisi harus di-keyframe manual per shot. Satu video 20 detik dengan 4 klip bisa berarti ratusan keyframe. Layak, tapi ini biaya produksi terbesar.
2. **Glow outline pada pemain yang sedang bergerak.** Butuh rotoscope per frame. Entry `light-edge` adalah shader WebGPU yang tidak aman di VM CPU ini (entry shader berat sudah terbukti bermasalah di uji registry). Yang realistis: glow hanya untuk pose beku/hold 1–2 detik memakai cutout + glow CSS.
3. **Inset komparasi bertopeng sobek.** Tidak ada padanan registry sama sekali; mask organik + dua klip sinkron harus dibangun custom, dan menyamakan momen dua gol mirip tetap pekerjaan timing manual.
4. **Streak lintasan bola.** `tracing-beam` memberi mesin beam-nya, tapi path tiap tendangan berbeda dan harus digambar manual per shot.
5. **Block lama berpanggung landscape.** Beberapa padanan (beat-freeze-cut, lt-*, editorial-flash-overlay) lahir sebagai block 1920×1080 dan tidak diskalakan ke portrait — wajib re-layout dari source sebelum layak pakai, sesuai temuan uji registry 3 Des 2026.
