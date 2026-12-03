# STYLE FOOFTLY — Spesifikasi Style Kompilasi Bola "Label & Lingkaran"

Studi dari channel YouTube **@fooftly**, dibedah 3 Desember 2026 dari 6 Shorts sampel (unduhan yt-dlp, contact sheet per detik + sheet rapat 0–3 detik, dibaca frame per frame). Ditulis supaya editor lain bisa mengeksekusi style ini tanpa menonton ulang. Angka dalam % berlaku untuk semua rasio; ekuivalen piksel diberikan untuk kanvas Aspal Rumput 1080×1920.

> Catatan kanvas: file master Fooftly terukur **2160×2880 (3:4)**. Untuk Aspal Rumput tetap pakai kanvas channel 1080×1920 (9:16) — semua elemen style ini berbasis % frame dan tidak bergantung rasio.

---

## 1. Sampel yang dibedah

| # | Judul | Views | Upload | Durasi | Tipe |
|---|-------|-------|--------|--------|------|
| 1 | Van Dijk Shows His Class ❤️ (DRTfgBn7qno) | 22 jt | 2026-09-16 | 20 dtk | Cerita tunggal |
| 2 | Everyone Copying PSG Kick-Off Tactic 😮 (YVKHdWpYVN4) | 12 jt | 2026-10-17 | 25 dtk | Montase multi-tim |
| 3 | 0 IQ Free Kicks 😂🧠 (3hjKYiRl4m4) | 12 jt | 2026-09-20 | 29 dtk | Kompilasi multi-momen |
| 4 | Griezmann Felt Bad For Them 😔 (2lLwxRAJ-t0) | 3,1 jt | 2026-11-28 | 24 dtk | Cerita tunggal |
| 5 | Scariest Substitutions in Football 💀 (Ifump9nuWEA) | 2,4 jt | 2026-11-29 | 31 dtk | Kompilasi multi-momen |
| 6 | Sportsmanship vs Former Club 👏 (-XbEIruogmY) | 1,5 jt | 2026-11-30 | 22 dtk | Dua cerita |

Folder bukti: `sheet/<id>/A-intro-0-3s.png` (12 frame rapat 0–3 dtk), `sheet/<id>/B-full-1fps.png` (seluruh video per 1 dtk), `sheet/<id>/key-*.png` (frame kunci resolusi besar).

**Inti sistemnya:** video kompilasi bola **tanpa intro, tanpa voice-over, tanpa caption transkrip**. Cerita dibawa oleh tiga alat yang selalu sama: (1) **label nama melayang** yang menempel dan mengikuti pemain, (2) **lingkaran sorot berwarna** yang mengunci pemain/bola, (3) **teks dialog & vonis pendek** bergaya meme (kutipan palsu, catatan `*asterisk*`, vonis kuning di akhir). Emoji besar dari judul ditempel sebagai stiker emosi. Musik latar membawa ritme; potongan cepat 1,2–3 detik per shot.

---

## 2. Struktur video (berlaku di 6/6 sampel)

1. **Detik 0 langsung aksi.** Frame pertama sudah footage pertandingan (shot lebar atau closeup momen). TIDAK ada kartu judul, logo pembuka, atau hitung mundur. Judul hanya hidup di judul YouTube.
2. **0,25–0,5 detik pertama:** label nama + lingkaran pada subjek utama muncul (pop-in / draw-in) — penonton langsung tahu harus menonton siapa.
3. **Badan:** rangkaian shot pendek mengikuti satu alur (cerita tunggal) atau 4–8 momen lepas (kompilasi). Setiap pergantian subjek/tim ditandai label atau chip baru.
4. **Penutup (2–3 detik terakhir):** momen vonis — subjek diam/berjalan dalam closeup atau medium shot, ditempeli **teks vonis kuning** dan/atau **emoji besar**, ditahan ≥2 detik. Varian: foto still dengan chip label (mis. `AFTER GAME:`). TIDAK ada outro, CTA, atau kartu logo.

## 3. Elemen visual — spesifikasi persis

### 3.1 Label nama pemain (elemen tanda tangan, 6/6 sampel)
- Chip persegi sudut membulat kecil (±8 px @1080), **hitam pekat**, teks **putih, kapital, extra-bold, tegak** (sans geometris berat, keluarga Archivo Black/Anton).
- Tinggi huruf ≈ **1,6–2% tinggi frame** (±32–38 px @1920). Padding horizontal ±0,6× tinggi huruf.
- Di bawah chip ada **segitiga penunjuk ▼** kecil menunjuk kepala pemain. Kode warna segitiga: **putih** = pemain biasa, **merah** = subjek sorotan utama, **biru** = lawan / tim kedua.
- Posisi: melayang tepat di atas kepala pemain dan **mengikuti gerakannya terus-menerus (tracking penuh)** sampai shot berakhir. Label pemain kedua muncul menyusul (±0,5–1 dtk sesudah label pertama) tepat saat pemain itu jadi relevan.
- Masuk: pop-in cepat ≤0,25 dtk. Tidak ada animasi keluar khusus — hilang bersama potongan.
- Varian deluxe (cerita pemain pindahan): **foto wajah bulat** Ø ≈7% lebar frame, border putih ±3 px, ditumpuk di atas chip nama (bukti: label AUBAMEYANG, sheet `-XbEIruogmY` A + B).

### 3.2 Lingkaran sorot (6/6 sampel)
- Elips garis penuh, ketebalan garis ≈ **0,5–0,65% lebar frame** (5–7 px @1080).
- Warna mengikuti subjek: **merah** (sorotan utama), **biru** (subjek/tim lain), **hijau** (tim ketiga), dipakai konsisten dalam satu video.
- Diameter: 1 pemain ≈ **30–40% lebar frame**; grup/duel membesar mengikuti subjek (sampai ±55%).
- Masuk: draw-in / fade-in ±0,4 dtk sambil membesar ke ukuran akhir. Sesudah itu **mengikuti subjek (tracking)**.
- **Varian bola:** lingkaran **putus-putus kuning** (#FFD400), diameter kecil ≈10–14% lebar frame, mengunci BOLA dan mengikutinya lintas potongan selama umpan panjang (bukti: sheet `YVKHdWpYVN4` A + B, `3hjKYiRl4m4` B).
- Kadang ditambah **lencana kecil** di atas lingkaran: crest tim (bukti: FRANCE) atau bendera negara bulat (bukti: Afrika Selatan di `3hjKYiRl4m4`).

### 3.3 Caption kutipan dialog palsu (4/6 sampel)
- Format: **bar hitam per baris teks** (satu bar per baris, ditumpuk), teks **putih, extra-bold, italic, kapital**, tinggi huruf ≈ **3,5–4% tinggi frame**.
- **Tanda kutip kuning** di awal baris pertama dan akhir baris terakhir. Di atas bar ada **ikon kepala berbicara biru** (siluet 🗣 biru + tanda suara kuning), Ø ≈6% lebar frame, rata dengan sisi bar.
- Isi: kalimat pendek yang "diucapkan" pemain/wasit, mis. `"IT HURTS A LOT BUT IT'S OK"`, `"MY DECISION IS RED CARD"`.
- Animasi: **reveal kata demi kata dari kiri**, ±0,12–0,2 dtk per kata, bar ikut memanjang.
- Posisi: kuadran atas dekat pembicara (x mulai ±48%, y 8–22%). Tahan sampai shot berganti.
- Bukti: `sheet/DRTfgBn7qno/key-7.2-quote.png` + B baris 2.

### 3.4 Caption catatan `*asterisk*`
- Bar hitam kecil, teks putih extra-bold kapital **diapit tanda bintang**: `*PURPOSELY MISSES*`, `*DISRESPECT*`, `*HAALAND REVENGE*`.
- Tinggi huruf ≈2,5–3% tinggi frame. Posisi atas-tengah (y 5–10%) atau menempel dekat subjek. Reveal progresif (ketik/kata). Fungsi: komentar narator tanpa suara — menjelaskan maksud momen.
- Bukti: sheet `2lLwxRAJ-t0` B, `3hjKYiRl4m4` B, `-XbEIruogmY` B.

### 3.5 Chip pembicara `NAMA:`
- Bar hitam, teks **putih extra-bold italic kapital + titik dua KUNING**: `SIMEONE:`, `MARIANO:`, `PSG 2025:`.
- Dipakai di shot reaksi (pelatih/pemain menatap kamera/lawan) sebagai penanda "giliran dia". Posisi menempel di bawah/samping subjek (y 55–70%), ukuran seperti label nama tetapi sedikit lebih besar.
- Bukti: sheet `Ifump9nuWEA` A + B, `-XbEIruogmY` B, `YVKHdWpYVN4` B.

### 3.6 Chip tim / konteks di atas frame
- Bar hitam atas-tengah (y 6–13%), teks putih extra-bold tegak lebih besar dari label nama (tinggi huruf ≈4% tinggi frame): `FRANCE`, `MOROCCO`, `USA`, `ARSENAL`.
- Statis selama segmen tim itu berjalan; berganti bersama segmen. Bukti: sheet `YVKHdWpYVN4` A + B + `key-1.5.png`.

### 3.7 Teks vonis penutup (kuning)
- Teks **kuning terang (#FFE800), extra-bold, italic, kapital, TANPA bar dan tanpa stroke**, tinggi huruf ≈ **4–4,5% tinggi frame**, lebar bisa sampai ±92% frame.
- Posisi sepertiga bawah (y 60–92%), di atas watermark. Contoh: `REFUSES CELEBRATION` (dengan ❤️ besar di atasnya).
- Tahan 2–3 detik di shot terakhir. Ini "kalimat terakhir" video — wajib satu, pendek, berupa vonis/kesimpulan emosi.
- Bukti: `sheet/2lLwxRAJ-t0/key-23.0.png` + B baris terakhir.

### 3.8 Stiker emoji besar
- Satu emoji dominan per momen, **samakan dengan emoji di judul** (💀 untuk tema scary, ❤️/💔 untuk respect, 😢 untuk sedih, 😈, 🥴, dst).
- Ukuran besar: Ø ≈ **12–18% lebar frame**. Masuk pop-in.
- Penempatan: menutupi wajah pemain (emoji ekspresi), melayang di samping kepala, atau di atas teks vonis. Boleh menempel mengikuti subjek sebentar.
- Ikon non-emoji sejenis: peluit abu-abu + tanda suara kuning saat wasit meniup (bukti: `3hjKYiRl4m4` A), panah blok tebal kuning/merah menunjuk detail (bukti: `Ifump9nuWEA` B, `3hjKYiRl4m4` B).
- Bukti: `sheet/DRTfgBn7qno/key-6.2-quote.png` (emoji 😥 Ø ±17% lebar), B semua video.

### 3.9 Footer konteks (khusus cerita pemain vs mantan klub)
- Strip bawah ±12–15% frame berisi: teks musim **`2021 - 2022`** (putih extra-bold, tanda pisah **kuning**) + **cutout foto pemain** (jersey klub lama) tinggi ±12% frame di bawah-tengah.
- Muncul hanya di shot lebar selama cerita pemain itu berjalan; hilang di closeup.
- Bukti: sheet `-XbEIruogmY` A baris bawah + B.

### 3.10 Watermark
- Teks `FOOFTLY`: **italic, bold, putih, opacity ±45–55%**, lebar ±28–32% frame, selalu di tengah horizontal.
- Posisi vertikal mengikuti crop tiap shot (teramati 40–75% tinggi frame) — intinya selalu hadir di semua shot, tidak pernah di pojok.
- **Adaptasi Aspal Rumput:** ganti dengan lockup watermark resmi Aspal Rumput dan patuhi aturan zona watermark channel (jangkar kiri atas x40–404 y48–126) — JANGAN meniru posisi tengah Fooftly, itu identitas mereka dan melanggar aturan channel kita.

### 3.11 Perlakuan footage
- **Grade:** saturasi naik ±15–25%, kontras naik, rumput sangat hijau dan vivid; kulit dan jersey "pop". Berlaku seragam di semua sampel.
- **Shot lebar 16:9** ditempel di atas **blur-fill** (salinan footage yang sama diskalakan menutupi frame lalu diburamkan kuat) — terlihat sebagai pita buram di atas frame (bukti: `YVKHdWpYVN4/key-1.5.png`). Shot lain memakai **punch-in crop** memenuhi frame.
- **Zoom:** punch-in digital dari shot lebar ke closeup wajah untuk beat reaksi (sering lompatan crop langsung, bukan zoom halus).
- **Replay momen kunci:** kecepatan **slow-motion ±0,4–0,5×** + **tint oranye/sepia** (grade hangat kuat) — dipakai untuk tekel/kontak dan momen "revenge" (bukti: `DRTfgBn7qno` A baris bawah + B, `3hjKYiRl4m4` B).
- **Grafis siaran asli dipertahankan** (lower-third pergantian pemain, papan VAR) — tidak dibersihkan.

### 3.12 Transisi & ritme potong (terukur)
- **Hard cut ≥90%** antar shot. Satu-satunya transisi efek yang teramati: **blur-zoom singkat ±0,2 dtk** antar momen dalam kompilasi (bukti: frame blur vertikal di `Ifump9nuWEA` B) dan fade cepat pada lingkaran/label (bukan pada gambar).
- Durasi shot tipikal **1,2–3 detik**. Hasil ukur deteksi potongan (ffmpeg scene-detect, ambang 0,35 — angka atas, termasuk pemicu palsu dari kilatan):

| Video | Durasi | Potongan/10 dtk (ukur) | Shot khas |
|-------|--------|------------------------|-----------|
| Van Dijk (DRTfgBn7qno) | 20 dtk | ±8 (termasuk ganti angle replay) | 1,5–2,5 dtk |
| Substitutions (Ifump9nuWEA) | 31 dtk | ±8 | 1–2 dtk per momen |
| 0 IQ Free Kicks (3hjKYiRl4m4) | 29 dtk | ±6 | 1,5–2,5 dtk |
| PSG Kick-Off (YVKHdWpYVN4) | 25 dtk | ±4 | shot umpan panjang ditahan 3–5 dtk |
| Sportsmanship (-XbEIruogmY) | 22 dtk | ±4,5 | 2–3 dtk |
| Griezmann (2lLwxRAJ-t0) | 24 dtk | ±3,5–4 | 2–3 dtk |

- Aturan praktis: **4–8 potongan per 10 detik**; shot boleh ditahan lebih lama hanya bila bola sedang melayang/aksi sedang berjalan (jangan potong di tengah aksi utama).
- Total durasi video: **20–31 detik**. Tidak ada satu pun sampel di atas 31 detik.

### 3.13 Audio (dari bedah visual + cek stream)
- Ada trek audio (Opus) di semua sampel; **tidak ada voice-over dan tidak ada caption transkrip** di satu pun dari 6 video — narasi murni teks meme + musik. Penentuan lagu/SFX per momen di luar bedah frame ini.

### 3.14 Pola judul (bagian dari style)
- Judul Inggris pendek + **satu emoji penanda tema** di akhir: pola `[Momen/Perilaku] + emoji` ("Scariest Substitutions in Football 💀", "When Musiala Lost Control 😮", "Players Scanning + HIM 😂"). Emoji judul = emoji stiker dominan di dalam video.

## 4. Yang konsisten (sistem) vs sekali pakai

**Sistem (wajib ditiru):** tanpa intro • label nama tracking + segitiga berkode warna • lingkaran sorot tracking • emoji stiker besar = emoji judul • teks vonis kuning di akhir • watermark tengah semi-transparan • grade vivid • hard cut cepat • durasi 20–31 dtk • tanpa VO.

**Situasional (pakai bila momennya cocok):** caption kutipan dialog (bila ada interaksi dua orang) • chip pembicara `NAMA:` (bila ada shot reaksi) • caption `*asterisk*` (bila maksud momen perlu dijelaskan) • chip tim atas (montase multi-tim) • footer musim + cutout (cerita mantan klub) • avatar foto di label (subjek utama satu orang) • lingkaran putus-putus (mengikuti bola) • slow-mo tint oranye (replay kontak) • foto still penutup ber-chip (bila ada foto pasca-pertandingan).

## 5. Do / Don't

**DO**
- Mulai dari aksi terbaik di detik 0; label + lingkaran subjek utama tampil sebelum 0,5 dtk.
- Satu fokus per shot: maksimal 2 label bernama + 1 lingkaran aktif.
- Samakan warna lingkaran/segitiga per subjek di seluruh video.
- Tutup dengan satu teks vonis kuning + emoji, tahan ≥2 dtk.
- Potong di akhir aksi, bukan di tengah aksi; tahan shot umpan panjang sampai bola mendarat.

**DON'T**
- Jangan pakai intro, kartu judul, atau bumper logo.
- Jangan pakai caption transkrip/VO — style ini bisu selain musik.
- Jangan ganti warna label dari hitam-putih; warna hanya di segitiga, lingkaran, tanda kutip, titik dua, dan teks vonis.
- Jangan pakai transisi shader mencolok (glitch/warp) — bukan bahasa style ini.
- Jangan biarkan shot statis >5 dtk tanpa aksi berjalan.
- Jangan taruh watermark di pojok (untuk versi Fooftly); untuk Aspal Rumput jangan langgar zona watermark channel.

## 6. Pemetaan ke HyperFrames (registry resmi, 448 entry)

Sumber katalog: `~/workspace/konten-sport-blunder-fatal/hf-registry-test/catalog-full.json` (hasil `npx hyperframes catalog`, terverifikasi 448 entry = 210 block + 238 component). Nama di bawah PERSIS nama entry katalog; tidak ada nama karangan. Catatan umum dari uji registry sebelumnya: entry **block** umumnya berpanggung 1920×1080 dan perlu re-layout manual ke portrait; entry **component** umumnya bebas resolusi; semua entry membawa referensi CDN (GSAP/Google Fonts) yang wajib di-self-host dulu di VM ini.

| # | Elemen style Fooftly | Entry registry | Catatan |
|---|----------------------|----------------|---------|
| 1 | Label nama pemain + segitiga penunjuk | `lt-bold-block` (block, lower-third) + `spring-pop` (component) | Parsial: chip diambil dari gaya lt-bold-block lalu **perlu re-layout portrait + diubah jadi chip melayang kecil** (bukan lower third); segitiga penunjuk = CSS custom kecil; `spring-pop` untuk pop-in. Tracking posisi = keyframe manual (lihat §7). |
| 2 | Avatar foto bulat di atas label | `badge-pop` (component) | Parsial: animasi pop-nya cocok; foto bulatnya sendiri = elemen img border-radius custom. `avatar-cloud` TIDAK cocok (tata letak network komunitas). |
| 3 | Lingkaran sorot pemain (draw-in) | `yt-circle-pointer` (component) | **Padanan terdekat di seluruh katalog**: elips anotasi draw-on + chip. Perlu edit source: warna stroke (merah/biru/hijau), matikan chip countdown, atur ketebalan. Alternatif gaya tangan: `hw-callout-circle` (handwritten — beda rasa, jangan untuk style ini). |
| 4 | Lingkaran putus-putus penjejak bola | `yt-circle-pointer` (component) | Sama seperti #3 + `stroke-dasharray` kuning — perlu edit source. Penjejakan lintas potongan = keyframe manual per shot. |
| 5 | Peredupan di luar lingkaran (opsional) | `yt-feather-highlight` (component) | Spotlight lubang elips feather — cocok bila ingin fokus lebih kuat; Fooftly jarang memakainya, anggap opsional. |
| 6 | Caption kutipan dialog (reveal per kata) | `per-word-rise` (component) atau `per-word-crossfade` (component); alternatif `mk-callout-highlight` (block, karaoke captions) | Reveal per katanya dapat; **bar hitam per baris + tanda kutip kuning + ikon kepala bicara = styling custom** di atas component itu. mk-callout-highlight berpanggung 1920×1080 → re-layout. |
| 7 | Caption `*asterisk*` (reveal ketik) | `typewriter` (component) | Reveal per karakter cocok; bar hitam + tanda bintang = teks/styling custom. |
| 8 | Chip pembicara `NAMA:` | `lt-stack-bars` (block, lower-third) | Bentuk dua bar bertumpuk mirip; perlu re-layout portrait + diskalakan jadi chip kecil + titik dua kuning custom. |
| 9 | Chip tim atas (`FRANCE`) | `lt-bold-block` (block) / `headline-slam` (component) untuk versi besar | lt-bold-block perlu re-layout + skala; headline-slam bebas resolusi tetapi gerakannya slam besar — pakai hanya bila ingin penekanan ekstra, bukan perilaku default Fooftly yang statis. |
| 10 | Teks vonis kuning penutup | `caption-editorial-emphasis` (component) / `mk-emphasis-type` (component) | Gaya emphasis-nya dapat; warna kuning + italic + posisi sepertiga bawah = styling custom. |
| 11 | Stiker emoji besar (pop-in) | `caption-emoji-pop` (component) + `spring-pop` (component) | Mekanisme pop emoji memang ada; emoji besar penutup wajah lebih pas digerakkan `spring-pop` pada aset PNG emoji (Twemoji) custom. |
| 12 | Panah penunjuk detail | `hw-arrow` (component) | Bentuknya handwritten — **beda rasa** dari panah blok tebal Fooftly. Untuk setia pada style: panah = SVG custom; hw-arrow hanya bila varian santai diterima. |
| 13 | Ikon peluit / SFX visual | — | **Tidak ada padanan.** Aset PNG custom + `spring-pop`. |
| 14 | Footer musim + cutout pemain | `freeze-frame-dressing` (block, freeze-frame/cutout) + `lt-clean-bar` (block) | Parsial: teknik cutout-nya sekeluarga; footer musim (teks + garis kuning) = komposisi custom di atas bar bersih. Block 1920×1080 → re-layout. |
| 15 | Blur-fill portrait untuk shot 16:9 | `yt-vertical-fill` (block) | **Fungsi persis sama** (blurred-scale / mirror / copy fill). Berpanggung 1920×1080 → perlu re-layout ke 9:16/3:4, dan pola mirror-fill-nya cocok dengan pita buram teramati. |
| 16 | Punch-in zoom / gerak kamera di footage | `yt-camera-move` (component) | Helper zoom/slide/tilt-pan untuk wrapper video — padanan langsung untuk punch-in crop teranimasi. |
| 17 | Slow-motion replay + tint oranye | — | **Tidak ada padanan.** Katalog tidak punya primitive speed-ramp/slow-mo untuk footage (satu-satunya "speed-ramp" adalah tag transisi `whip-pan-cut`). Slow-mo wajib pra-proses di luar HyperFrames (ffmpeg setpts); tint oranye = overlay/filter CSS custom (atau nuansa dari `organic-light-leak-overlay`, tetapi itu light-leak, bukan grade oranye datar). |
| 18 | Transisi blur-zoom antar momen | `transitions-blur` (block, showcase) / `motion-blur` (component) / `whip-pan-cut` (component) | Parsial: transitions-blur adalah block showcase berisi banyak varian (1920×1080, perlu dibedah + re-layout); untuk blur singkat 0,2 dtk, `motion-blur` pada tepi potongan lebih realistis. Default style tetap hard cut. |
| 19 | Freeze sesaat di puncak momen | `beat-freeze-cut` (block, freeze-frame) | Mekanisme freeze-cut ada; block 1920×1080 → re-layout. Fooftly memakainya hemat — anggap opsional. |
| 20 | Watermark teks tengah | — | **Tidak ada padanan** (0 entry watermark di katalog). Custom: satu div teks statis per shot — trivial. (Untuk Aspal Rumput pakai lockup + zona resmi channel.) |
| 21 | Grade vivid + grain penutup | `grain-overlay` (component) + `vignette` (component) | Grain film halus tersedia; saturasi/kontras vivid = CSS filter pada elemen video (custom, sebaris). Vignette tidak dipakai Fooftly — lewati kecuali perlu. |
| 22 | Judul/hook teks besar pembuka | — (sengaja kosong) | Style ini TIDAK punya teks pembuka; `headline-slam` dkk jangan dipaksakan masuk. |

## 7. Penilaian jujur — yang paling susah direplikasi di HyperFrames VM ini

1. **Tracking label & lingkaran mengikuti pemain/bola — ini inti style-nya dan tidak ada alatnya di HyperFrames.** Tidak satu pun dari 448 entry menyediakan motion tracking; semua overlay HTML/CSS digerakkan keyframe. Artinya setiap label/lingkaran harus dianimasikan manual per shot (keyframe posisi mengikuti subjek, idealnya dari data tracking yang diekspor lebih dulu dari alat lain). Di video Fooftly tracking-nya rapat dan kontinu — menirunya dengan keyframe tangan adalah pekerjaan terberat dan paling memakan waktu dari seluruh style ini, jauh di atas elemen lain.
2. **Slow-motion halus + speed-ramp.** Tidak ada primitive-nya; harus pra-render klip di ffmpeg. VM ini CPU-only: interpolasi gerak (minterpolate) pada footage 4K/1080p lambat dan rawan artefak; slow-mo sederhana (duplikasi frame) akan terlihat patah dibanding aslinya yang mulus.
3. **Re-layout block 1920×1080 ke portrait.** Entry yang paling pas untuk beberapa elemen kunci (`yt-vertical-fill`, `lt-*`, `transitions-blur`, `beat-freeze-cut`) semuanya block berpanggung landscape; masing-masing harus dibedah dan disusun ulang manual untuk 9:16 — bukan tempel langsung.
4. **Biaya render di VM.** Komposisi penuh elemen overlay + footage 4K di renderer software-GL VM ini lambat (pengalaman proyek Blunder Fatal: render 158 dtk makan ±30 menit). Style Fooftly durasinya pendek (20–31 dtk) jadi masih masuk akal, tetapi iterasi keyframe tracking akan terasa berat karena setiap cek visual butuh render/snapshot ulang.
5. **Yang justru mudah:** seluruh sistem teksnya (chip hitam-putih, vonis kuning, asterisk, kutipan) adalah CSS sederhana di atas component reveal yang sudah ada; emoji/panah/ikon tinggal aset PNG + `spring-pop`; blur-fill ada padanan resminya (`yt-vertical-fill`). Bila tracking di §7.1 diselesaikan dengan pipeline keyframe yang rapi, sisa style ini tergolong ringan.

## 8. Ringkasan eksekusi cepat (resep 1 video)

1. Pilih 1 cerita atau 4–8 momen, total 20–31 dtk; tentukan emoji tema (= emoji judul).
2. Potong shot 1,2–3 dtk, hard cut; shot aksi panjang boleh 3–5 dtk.
3. Grade vivid; shot lebar di atas blur-fill; closeup reaksi pakai punch-in.
4. Detik 0–0,5: label nama + lingkaran subjek utama masuk; label pemain lain menyusul saat relevan.
5. Lingkaran putus-putus kuning mengikuti bola pada umpan panjang.
6. Sisipkan sesuai kebutuhan: kutipan dialog / chip `NAMA:` / `*asterisk*` / chip tim / footer musim.
7. Replay kontak: slow-mo 0,4–0,5× + tint oranye.
8. Emoji besar di momen emosi; tutup dengan teks vonis kuning + emoji, tahan ≥2 dtk.
9. Watermark channel selalu hadir (versi Aspal Rumput: lockup + zona resmi).
