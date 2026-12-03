# STYLE GALINHO — Spesifikasi Style Kompilasi Label-Tracking (dari @galinhofc)

Bedah 6 Shorts @galinhofc, 3 Des 2026. Style ini = kompilasi momen sepak bola TANPA narator, digerakkan oleh label nama pemain yang menempel dan mengikuti subjek (tracking) di atas footage siaran full-bleed. Bukti visual: folder `sheet/` (12 contact sheet, 2 per video: `-awal` = 3 detik pertama pada 6fps, `-badan` = sisa durasi pada 1fps). File sumber: folder `sampel/`.

## 1. Sampel yang dibedah

| ID | Judul | Upload | Durasi | Views | Isi |
|---|---|---|---|---|---|
| vvAcju4WNR8 | Rare Moments with Mascots 🤯😮 | 2026-11-21 | 17,8 dtk | 1.056.087 | Messi, maskot Hull, Gerrard, Insigne |
| NyJuxj_IKGU | Rare Throw in Moments in Football 🤯😮 | 2026-11-22 | 18,0 dtk | 197.862 | Messi, De Bruyne, De Gea |
| 1fvk3nZlFSY | Rare Moments with Penalties 🤯🔥 | 2026-11-14 | 15,7 dtk | 116.517 | Penalti salto Awana, Dimarco/Lautaro, Kerem |
| ftPl6e23jlQ | 300 IQ Goals in Football 🧠🥶 | 2026-11-30 | 17,0 dtk | 46.008 | Yamal/Olmo, De Bruyne, Rodrigo, Alvarez/Rodri |
| -wpedO2f9Bc | When Players Score Easy Tap In Goals 😅 | 2026-11-28 | 20,6 dtk | 40.844 | Ronaldo/Benzema, Haaland, Mbappe, Balotelli, Ramsey |
| MuTFD62sUdo | 2 Penalties Saves in 1 Game 🤯🔥 | 2026-12-02 | 19,3 dtk | 14.874 | Stekelenburg vs De Bruyne/Aguero, Herrera vs Benzema |

Format teknis sampel: 60fps, raster unduhan 720×960 (3:4). Untuk produksi Aspal Rumput pakai kanvas 1080×1920 dan skala semua ukuran relatif di bawah ke lebar 1080.

## 2. Sistem inti (konsisten di 6/6 sampel — ini tulang style-nya)

1. **Tanpa intro sama sekali.** Frame 0 langsung footage momen pertama. Tidak ada kartu judul, tidak ada logo pembuka, tidak ada hitung mundur.
2. **Tanpa voice over dan tanpa caption narasi.** Tidak ada satu pun kalimat penjelas di layar dalam 6 sampel. Cerita disampaikan urutan klip + label saja. (Kontras total dengan lini utama Aspal Rumput yang VO-driven; style ini murni visual.)
3. **Satu tema per video, dinyatakan hanya oleh judul YouTube** ("Rare Moments with…", "When Players…", "300 IQ Goals…"). Di dalam video tidak ada teks tema.
4. **Label nama pemain tracking = perangkat tanda tangan.** Setiap klip membuka dengan label nama subjek utama menempel di atas kepala pemain dan mengikutinya selama klip berjalan (lihat §3.1). Penonton tidak pernah menebak siapa yang harus ditonton.
5. **Footage siaran full-bleed**, di-crop vertikal dan di-reframe mengikuti aksi (pan digital mengikuti bola/pemain). Potongan sudut kamera bawaan siaran dipertahankan apa adanya.
6. **Hard cut antar klip, tanpa transisi.** 3–5 klip per video, rata-rata klip 3,5–5,5 detik (lihat §5).
7. **Watermark kecil "GALINHO.FC"** menempel sepanjang video (lihat §3.7). Untuk Aspal Rumput ganti teksnya dengan watermark sendiri.
8. **Tanpa outro.** Video berhenti di frame terakhir klip terakhir, sering di close-up reaksi. Tidak ada end card, tidak ada CTA.

## 3. Elemen rinci

Semua ukuran relatif terhadap lebar frame (L). Pada kanvas 1080: 1% L = ±11px.

### 3.1 Label nama (elemen wajib, muncul di setiap klip)
- Teks: nama belakang pemain saja, HURUF KAPITAL, font sans bold condensed (keluarga Anton/Archivo Black), putih dengan outline hitam tipis dan bayangan lembut. Tinggi huruf ±2–2,8% L.
- Di bawah teks, tepat di tengah: **segitiga ▼ kecil** (±1,2–1,8% L) yang ujungnya menyentuh atas kepala subjek. Segitiga adalah penunjuknya; teks selalu di atas segitiga.
- Warna segitiga bervariasi antar klip (merah paling sering; terlihat juga pink, hijau, biru muda, biru tua). Aturan praktisnya: pilih warna kontras terhadap latar di klip itu. Bukan kode baku — jangan dipaksakan jadi aturan tim.
- Warna teks: putih default. **Kuning** dipakai untuk subjek penekanan tertentu (MESSI di video maskot, DIMARCO di video penalti) — tidak konsisten ketat; resep aman: satu subjek kuning per video, sisanya putih.
- Gerak: label **mengikuti subjek frame demi frame** (tracking penuh, termasuk saat kamera broadcast bergerak). Label muncul dalam ±0,2–0,3 detik pertama klip (fade/pop halus dari transparan), hilang tepat saat hard cut.
- Bukti: semua sheet `-awal`; contoh terjelas `sheet/NyJuxj_IKGU-awal.jpg` (label MESSI mengikuti dari tengah ke kanan bawah selama 3 detik penuh).

### 3.2 Label + cutout kepala (varian shot lebar)
- Bila subjek kecil di frame (shot taktis lebar), label ditambah **cutout kepala pemain** (foto wajah dipotong mengikuti kontur kepala, tanpa lingkaran) tepat di atas teks nama. Lebar cutout ±9–13% L.
- Contoh: YAMAL (ftPl6e23jlQ), RONALDO dan DE BRUYNE dan AGUERO dan BENZEMA (MuTFD62sUdo, -wpedO2f9Bc). Di shot dekat varian ini tidak dipakai.
- Dalam satu frame bisa dua label sekaligus: subjek utama pakai cutout, subjek sekunder nama saja (RONALDO cutout + BENZEMA nama; YAMAL cutout + OLMO nama).

### 3.3 Panah penunjuk (varian label kedua)
- Untuk subjek non-pemain atau subjek yang tidak jelas posisinya (maskot anak), label "MASCOT" putih + **panah kuning solid besar** (panjang ±10–14% L) dari label menunjuk langsung ke subjek, menggantikan segitiga kecil.
- Bukti: `sheet/vvAcju4WNR8-awal.jpg` baris 2–3 dan `-badan.jpg` (MASCOT + panah kuning di semua adegan maskot).

### 3.4 Lingkaran sorot
- Dipakai saat objek penting terlalu kecil untuk dilabeli: lingkaran stroke tebal (±0,8–1,2% L), diameter ±12–20% L, mengikuti objek.
- Kuning solid = pemain/objek kunci (DIMARCO, pemain yang dilanggar di klip Lautaro). Merah solid = benda/insiden (botol di lapangan, klip De Bruyne throw-in). Merah dashed = detail gestur (tangan kiper Herrera yang menunjuk).
- Bukti: `sheet/1fvk3nZlFSY-badan.jpg` (lingkaran kuning), `sheet/NyJuxj_IKGU-badan.jpg` (lingkaran merah), `sheet/MuTFD62sUdo-badan.jpg` (lingkaran merah dashed).

### 3.5 Flash warna momen puncak
- Pada momen puncak (gol masuk, save, insiden fisik) muncul **wash merah-oranye menutupi seluruh frame selama ±3–6 frame**, seperti kedip warna. Terlihat di 4/6 sampel (Messi merebut bola, save Stekelenburg ×2, tap-in Benzema, save Herrera).
- Ini penanda emosi satu-satunya selain emoji; jangan dipakai di momen biasa.
- Bukti: `sheet/NyJuxj_IKGU-awal.jpg` frame terakhir, `sheet/MuTFD62sUdo-awal.jpg` baris 2, `sheet/-wpedO2f9Bc-awal.jpg` baris 3.

### 3.6 Banner konteks atas (khusus video satu cerita)
- Bila video mengikuti satu alur (satu pertandingan / urutan kejadian), muncul teks konteks di **tengah atas (y ±6–10% dari atas)**: format `*1ST PENALTY*`, `*2ND PENALTY*` — putih bold, ±3% L, dibungkus asterisk.
- Hanya muncul di MuTFD62sUdo (satu-satunya sampel bercerita tunggal). Di video kompilasi acak elemen ini tidak ada.
- Bukti: `sheet/MuTFD62sUdo-awal.jpg` dan `-badan.jpg`.

### 3.7 Watermark
- Teks "GALINHO.FC" kecil (±1,5% L), semi-transparan (±60%), warna putih atau kuning-hijau pucat.
- **Posisinya tidak baku antar video** — satu posisi tetap per video, dipilih di area yang kosong aksi: atas-kiri (1fvk3nZlFSY), atas-kanan (NyJuxj_IKGU), bawah-tengah (ftPl6e23jlQ, -wpedO2f9Bc, MuTFD62sUdo). Di video maskot watermark menyatu sebagai subteks kecil di bawah label MESSI.
- Resep Aspal Rumput: pakai lockup watermark sendiri, satu posisi per video di area mati, jangan ditengah aksi.

### 3.8 Sticker emoji reaksi
- Satu emoji besar (±8–11% L) ditempel sesaat di dekat subjek pada momen lucu/geram: 😂 (maskot menari), 😡 (De Bruyne), 💀 (close-up kiper sesudah save, MuTFD62sUdo).
- Maksimal ±1 emoji per klip, muncul di momen reaksi saja, bukan dekorasi permanen.
- Bukti: `sheet/vvAcju4WNR8-badan.jpg` frame 1, `sheet/NyJuxj_IKGU-badan.jpg` baris 2, `sheet/MuTFD62sUdo-badan.jpg`.

### 3.9 Perlakuan footage
- **Push-in digital**: beberapa klip memperbesar crop secara halus mengikuti subjek (adegan Messi throw-in: skala membesar terus selama ±3 detik). Zoom lambat, bukan zoom loncat.
- **Slow-motion replay bawaan siaran dipertahankan**: momen terbaik (penalti salto Awana) ditayangkan dua kali — real-time lalu replay slow-mo close-up dari siaran. Editor tidak membuat slow-mo sendiri di sampel ini; ia memakai replay yang sudah ada di footage.
- **Tidak ada** freeze frame editor, tidak ada speed ramp buatan, tidak ada grade warna menyeluruh. Warna = warna siaran asli, kecuali flash §3.5.
- Bokeh/lampu kuning lembut di tepi frame hanya muncul di satu klip (ftPl6e23jlQ awal) — **sekali pakai, bukan sistem**.

### 3.10 Penutup
- Berhenti di frame terakhir momen terakhir (dua sampel berakhir di close-up reaksi pemain/kiper). Tanpa rangkuman, tanpa teks penutup, tanpa logo akhir.

## 4. Palet dan tipografi

- Tipografi: satu keluarga saja — sans bold condensed kapital untuk semua teks (label, banner). Tidak ada font kedua, tidak ada teks serif/tulisan tangan.
- Palet overlay: putih #FFFFFF (teks utama), kuning #FFD21F± (penekanan, panah, lingkaran), merah #FF2A2A± (segitiga/lingkaran/flash), oranye pada flash, hijau/pink/biru muda hanya sebagai varian segitiga.
- Outline teks hitam tipis konstan; tidak ada kotak latar di belakang teks mana pun (teks selalu langsung di atas footage).

## 5. Ritme potong (terukur)

| Video | Durasi | Klip editor | Potongan scene terdeteksi* | Pola |
|---|---|---|---|---|
| vvAcju4WNR8 | 17,8 | 4 | 14 (±7,9/10 dtk) | 1 momen maskot per klip |
| NyJuxj_IKGU | 18,0 | 4–5 | 18 (±10/10 dtk) | insiden pertama paling lama (±7 dtk, 2 sudut) |
| 1fvk3nZlFSY | 15,7 | 3–4 | 6 (±3,8/10 dtk) | paling lambat; klip pembuka + replay slow-mo |
| ftPl6e23jlQ | 17,0 | 4 | 14 (±8,2/10 dtk) | 1 rangkaian gol per klip |
| -wpedO2f9Bc | 20,6 | 5 | 22 (±10,7/10 dtk) | tercepat; banyak sudut bawaan siaran |
| MuTFD62sUdo | 19,3 | 2 cerita / ±6 segmen | 18 (±9,3/10 dtk) | banner konteks memisahkan babak |

\* Deteksi ffmpeg scene >0,4 — termasuk potongan sudut kamera bawaan siaran dan frame flash. Angka editor murninya adalah kolom "Klip editor": **3–5 klip per video, klip 3,5–5,5 detik, hard cut semua**.

## 6. Resep produksi (urutan kerja editor)

1. Pilih tema satu kalimat (pola judul: "Rare Moments with X" / "When Players Y" / "Top N Z"). Kumpulkan 3–5 klip momen sesuai tema, masing-masing berisi satu aksi utuh 3,5–5,5 detik.
2. Crop tiap klip ke vertikal, reframe agar subjek utama dan bola selalu di dalam frame; tambah push-in halus (maks ±10–15% skala) bila subjek menjauh.
3. Susun klip hard cut. Klip terkuat/terjelas pertama (tanpa intro, langsung aksi). Bila ada replay slow-mo resmi dari siaran untuk momen terbaik, taruh tepat sesudah versi real-time-nya.
4. Di tiap klip, labeli subjek utama sejak frame pertama klip: nama + segitiga, tracking mengikuti kepala subjek sampai klip berakhir. Subjek kecil → tambah cutout kepala. Subjek non-pemain → label + panah kuning.
5. Objek penting yang terlalu kecil → lingkaran sorot mengikuti objek (kuning = pemain, merah = benda/insiden).
6. Momen puncak → flash merah-oranye 3–6 frame. Momen reaksi → satu sticker emoji dekat subjek. Jangan keduanya berlebihan: total efek khusus ±1 per klip.
7. Bila video satu cerita berurutan: banner konteks `*…*` tengah-atas di tiap babak.
8. Watermark kecil satu posisi tetap di area mati. Selesai — ekspor tanpa outro.

## 7. Do / Don't

**Do**
- Label muncul sejak frame pertama klip dan tracking tidak pernah lepas dari subjek.
- Satu klip satu momen utuh: jangan memotong aksi di tengah.
- Biarkan suara dan gambar siaran apa adanya; style ini hidup dari kejelasan subjek, bukan efek.

**Don't**
- Jangan tambah intro, VO, atau caption kalimat — itu membunuh identitas style ini.
- Jangan pakai transisi (dissolve, wipe, zoom transition) antar klip. Hard cut saja.
- Jangan beri kotak latar pada label/banner; teks selalu langsung di footage dengan outline hitam.
- Jangan pakai lebih dari dua label bersamaan, dan jangan labeli pemain yang bukan subjek momen.
- Jangan pakai flash warna di luar momen puncak.

## 8. Pemetaan ke HyperFrames (registry resmi, katalog 448 entry)

Semua nama di bawah terverifikasi ada di `catalog-full.json` (448 entry). Tidak ada entry berkategori sport/football sama sekali di katalog (0 hasil) — seluruh style ini dirangkai dari primitif generik + kustom.

| Elemen style | Entry registry | Status | Catatan |
|---|---|---|---|
| Label nama tracking + segitiga ▼ | — (tidak ada padanan) | **Custom wajib** | Katalog tidak punya label penunjuk subjek yang bergerak mengikuti objek. Blok lower-third (`lt-bold-block`, `lt-kicker-name`, `yt-lower-third`) semuanya posisi tetap di tepi bawah dan berpanggung 1920×1080 — salah fungsi dan salah posisi. Bangun komponen sendiri: teks + segitiga SVG, posisi dianimasikan keyframe GSAP mengikuti koordinat subjek per klip. Ini pekerjaan inti style ini. |
| Animasi pop/fade masuk label | `spring-pop` (component) | Langsung pakai | Spring overshoot pop — cocok untuk label yang muncul ±0,2 dtk. Bebas resolusi. |
| Cutout kepala di atas label | — (tidak ada padanan) | **Custom wajib** | `freeze-frame-dressing` (block) memakai cutout untuk dressing freeze-frame scrapbook, bukan label kepala melayang — tidak bisa dipakai langsung. Cutout dibuat di luar HyperFrames (rembg, pola yang sudah dipakai lini sport), lalu dirakit di komposisi sebagai gambar yang ikut keyframe label. |
| Panah kuning besar | `hw-arrow` (component) | Perlu edit source berat | Panah annotation gaya tulisan tangan — bentuk dan gayanya jauh dari panah solid tebal Galinho. Praktisnya gambar SVG sendiri; `hw-arrow` hanya referensi mekanisme draw-on. |
| Lingkaran sorot (kuning/merah, solid/dashed) | `hw-callout-circle` (component) | Perlu edit source | Mekanisme draw-on circle-nya benar, tapi stroke-nya gaya goresan tangan; ganti stroke jadi bersih solid/dashed dan warnai kuning/merah. Alternatif cek: `yt-circle-pointer` (component, annotation circle) dan `cursor-annotate` (component, draw-on highlight). Posisi tetap harus di-keyframe mengikuti objek. |
| Flash merah-oranye momen puncak | `editorial-flash-overlay` (block) | Perlu edit source | Block flash overlay untuk transisi editorial; ubah warna isian jadi merah-oranye, durasi dipadatkan ke 3–6 frame, opacity diturunkan agar footage tetap terbaca. Berpanggung 1920×1080, perlu re-layout ke portrait. `flash-through-white` (block, shader) hanya untuk flash putih — tidak cocok warnanya. |
| Banner konteks atas `*1ST PENALTY*` | `headline-slam` (component) | Langsung pakai (edit teks) | Component bebas resolusi, sudah terbukti jalan di portrait pada proyek uji registry. Pakai varian tenangnya (tanpa slam berlebihan) dan posisikan tengah-atas. |
| Sticker emoji reaksi | `caption-emoji-pop` (component) | Perlu adaptasi | Component ini mem-pop emoji mengikuti caption; di sini emoji berdiri sendiri tanpa caption — pakai mekanisme pop-nya, lepas dari logika caption, tempel sebagai overlay bebas. |
| Push-in digital mengikuti subjek | `yt-camera-move` (component) | Langsung pakai / edit ringan | Primitif gerak kamera kreator (zoom/pan). Untuk push-in halus ±10–15% cukup atur keyframe-nya. `cinematic-zoom` (block) adalah halaman demo shader — jangan dipakai. |
| Slow-motion replay | — (tidak ada padanan) | **Di luar HyperFrames** | Tidak ada entry time-remap/slow-mo di katalog. Perlambat klip di ffmpeg (setpts) sebelum masuk komposisi, atau pakai replay slow-mo bawaan footage seperti sampel aslinya. |
| Freeze sesaat di momen puncak (bila mau) | `beat-freeze-cut` (block) | Perlu re-layout portrait | Block format lama berpanggung 1920×1080 dan ter-render crop di portrait (terbukti di proyek uji) — wajib re-layout manual dari source sebelum dipakai. Style aslinya sendiri tidak memakai freeze editor; elemen ini opsional. |
| Watermark teks kecil | — (tidak ada padanan) | Custom (trivial) | Entry logo di katalog (`logo-sting`, `logo-outro`, `logo-brand-close`) semuanya intro/outro, bukan watermark persisten. Watermark = elemen teks statis biasa di komposisi. |
| Bokeh kuning tepi frame (sekali pakai) | `organic-light-leak-overlay` (block) | Perlu edit source | Overlay light-leak film; perlu re-layout portrait dan penyesuaian warna/opacity. Karena di style asli hanya muncul sekali, elemen ini prioritas paling rendah. |
| Transisi antar klip | — (tidak perlu entry) | Hard cut | Style ini anti-transisi. `whip-pan-cut` (component) tersedia bila suatu hari mau variasi, tapi itu menyimpang dari style. |
| Grain/vignette | `grain-overlay`, `vignette` (component) | Tidak dipakai | Style asli bersih tanpa grain dan tanpa vignette buatan. Jangan ditambah. |

### Penilaian kesulitan replikasi di HyperFrames VM ini
- **Paling susah: label tracking-nya.** Bukan karena efeknya rumit, tapi karena HyperFrames tidak punya pelacakan objek otomatis — setiap label, lingkaran, dan panah harus di-keyframe manual mengikuti koordinat subjek per frame/klip (pekerjaan per klip ± sama beratnya dengan mengedit di editor biasa). Registry tidak membantu di titik ini sama sekali; yang membantu hanya `spring-pop` untuk animasi masuknya.
- **Kedua: cutout kepala.** Harus diproduksi di luar (rembg per pemain per video) dan tidak ada komponen rak yang merakitnya jadi label — semua rakitan tangan di komposisi.
- **Ketiga: block format lama** (`editorial-flash-overlay`, `hw-callout-circle` perlu edit gaya, `beat-freeze-cut`) berpanggung landscape 1920×1080 atau bergaya tulisan tangan — semua butuh bedah source sebelum layak portrait.
- Sisanya ringan: banner (`headline-slam`), emoji pop, push-in (`yt-camera-move`), dan watermark statis adalah pekerjaan kecil. Render portrait di VM ini memakai software GL — hindari entry shader/WebGPU untuk style ini (untungnya tidak dibutuhkan).
