# Football Edit Playbook · Sistem Gaya Edit Video (PIL + HyperFrames)

## Status terbaru — 7 Desember 2026

- Repo ini GANTI NAMA dari `yt-short-serbatahu` menjadi **football-edit-playbook** (keputusan Bos 2026-12-07) dan repo Kitman90 DIGABUNG ke sini sebagai folder `kitman90/` (README + `src/` lengkap: standar master, FooftlyLine, NarratedLine, RegistryFirst, EditingLessons, ProductionLanes, SourcesAndRights, Episodes). Tidak ada lagi repo Kitman90 terpisah.
- **Serba Tahu DIHAPUS dari repo atas perintah Bos 2026-12-07** (sudah tidak akan dipakai lagi; Bos fokus penuh ke sport). File sistem dan studinya dibuang, bukan diarsipkan. Lini aktif: sport Indonesia Aspal Rumput dan football Inggris Kitman90.

Sistem gaya edit video vertikal 9:16 untuk lini video Isanovski: sport (footage video + kartu data, 1080×1920, 30 fps) untuk Aspal Rumput dan Kitman90, anime bahasa Inggris (footage anime asli dan panel manga, diproduksi dengan HyperFrames), plus lini tes template dan stickman. Satu repo ini adalah peta keputusan tunggal: video jenis apa dikerjakan dengan sistem apa, lengkap dengan angka gayanya, supaya tidak ada lagi campur sistem atau salah klaim skill.

Disusun oleh Muse untuk Isanovski. Isinya desain dan standar kerja Muse sendiri, dirangkai mengikuti pola struktur repo template yang rapi: semua isi yang bisa diganti terpusat di satu file `src/konten.md`.

## Status terbaru — 5 Desember 2026

- Studi baru terdaftar: `src/StudiMatchVideosLuar.md` — pelajaran dari dua tutorial match videos bola luar (Calle Jakobsson dan BrandNewAi, dipelajari dari transkrip lengkap 5 Des 2026): Footballia sebagai pustaka pertandingan penuh, keluarga format match videos (satu match panjang, kompilasi satu pemain, Road to Final), disiplin panjang klip per jenis shot, dan dua format thumbnail video panjang (moment dan face). Resep pengelabuan Content ID dari dua video itu (zoom penanggal watermark, filter sebagai transformasi, acak urutan klip) dicatat sebagai DITOLAK, dan klaim penghasilannya dicatat sebagai klaim pemasaran yang tidak terverifikasi.
- Konteksnya: Bos memutuskan fokus penuh ke niche sport pada 5 Des 2026; channel bekas yang tadinya lini anime dialihkan menjadi channel sport bahasa Inggris untuk penonton luar negeri. Studi ini adalah panduan awal channel itu.

## Status terbaru — 3 Desember 2026

- Style D: Label Nempel **DITUTUP Bos 2026-12-03 malam**: video tes Jay Idzes final v1
  ditolak Bos, rebuild final v2 juga dinilai jelek, Bos memerintahkan fokus hanya ke
  Style A, B, C. Style D tidak diproduksi lagi tanpa instruksi baru Bos. Spesifikasi
  `~/workspace/gaya-edit-sport/STYLE-D-LABEL-NEMPEL.md` disimpan sebagai arsip studi
  @fooftly, @galinhofc, dan @chientdshorts, bukan style aktif. Satu video satu style
  tetap berlaku untuk A, B, C.

## Status terbaru — 1 Desember 2026

- DUA entri baru terdaftar: lini **Anime** bahasa Inggris (`src/Anime.md`) dan mesin produksi
  **HyperFrames** (`src/HyperFrames.md`). Lini anime: gambar AI dilarang total, visual hanya
  footage anime asli atau panel manga asli. HyperFrames (CLI v0.10.2) terpasang dan terbukti
  di VM sejak 30 Nov 2026, dipakai lini anime (MHA v3, Naruto Sus v1/v2) dan video panjang
  sport Márquez. **Remotion dihapus total dari VM 30 Nov 2026** dan tidak dipasang lagi
  tanpa instruksi Bos.

## Status sebelumnya — 27 November 2026

- Repo induk `yt-short-serbatahu` memuat dua lini: Serba Tahu (@serbatahumedia) dengan DUA style
  yang diakui (2D Point Nemo di `skill/2d/` dan Video foto/footage di `skill/video/`, kit terpisah
  di `kit/2d/` dan `kit/video/`), dan panduan gaya edit Aspal Rumput (@aspalrumput) di folder ini.
- TIGA style Shorts Aspal Rumput DIBEKUKAN 26 November 2026: A Cutout Pop-up, B Selingan,
  C Revisi Terakhir. Spesifikasi lengkap di `src/SportTigaStyle.md`. Satu video satu style,
  dipilih sebelum skrip ditulis, tidak dicampur.
- Peta keputusan tunggal tetap `src/konten.md`, yang menang atas berkas lain. Aturan lanskap
  sport ada di `src/Sport.md`. Footage kompetisi UEFA dilarang total, kecuali pengecualian
  eksplisit per episode.
- Urutan baca yang disarankan untuk agen AI yang baru meng-clone repo ini: README akar repo →
  README folder ini → `src/konten.md` → berkas style yang relevan dengan tugasnya.
- Mesin eksekusi video (template-muse) dan berkas produksi per episode TIDAK berada di repo ini;
  repo ini berisi panduan, skill, dan kit.

## Cara pakai
1. Baca `src/konten.md` dulu. Di situ ada peta keputusan, prinsip inti, dan semua angka gaya tiap sistem.
2. Buka file sistem sesuai lini di `src/` (Sport, Eksperimen, LiniLain) untuk cara kerja lengkapnya.
3. Kerjakan video mengikuti file sistem itu. Satu video, satu sistem.
4. Buat episode baru lewat template eksekusi di `template/` (salinan kerja kanonis lokal di `~/workspace/template-muse/`): isi kontrak JSON-nya, lalu jalankan driver `mesin/buat.py`. Jangan merakit ulang dari folder episode lama.
5. Sebelum kirim ke Bos, jalankan gerbang kirim di file sistemnya: ekstrak frame dari MP4 final dan periksa sendiri.
6. Kalau angka di file sistem beda dengan `src/konten.md`, yang menang adalah `src/konten.md`.

Cara eksekusi teknisnya (edit video 100 persen kode di Linux VPS: persiapan, komposit PIL + ffmpeg, jebakan yang sudah terbukti) ada di `TUTORIAL-EDIT-VIDEO-VPS.md` di folder ini.

## Isi `src/konten.md`
- `peta`: lini → sistem → status (terkunci, standar, eksperimen)
- `prinsip`: 7 prinsip inti yang berlaku di semua lini
- `angkaSport`: canvas, caption, kartu, posisi, target loudness
- `audio`: aturan bersama (VO dulu, SFX di-duck di bawah VO)
- `template`: lokasi template eksekusi tiap lini, perintah drivernya, bukti tes, dan batas yang masih berlaku

## Aset contoh
Folder `public/contoh/` berisi hasil nyata sebagai acuan visual, bukan placeholder:
- `poster-ronaldo-v4.png`: poster episode sport (hook + scrim).
- `frame-juventus-v4.png`: kartu penjelasan seragam sistem sport di momen yang dikoreksi Bos.
Ganti atau tambah contoh di folder yang sama setiap ada hasil baru yang jadi acuan.

## Audio
Semua lini memakai pola yang sama: naskah dikirim ke Bos, Bos merekam, visual dan edit mengikuti timing suara Bos. SFX selalu di-duck di bawah VO. Target master sekitar -14,5 LUFS; true peak sekitar -1,5 untuk sport. Detail per sistem ada di file sistem masing-masing.

## Struktur folder
```
gaya-edit-muse/
├── public/
│   └── contoh/
│       ├── frame-juventus-v4.png
│       ├── poster-ronaldo-v4.png
│       └── poster-rute-pesawat.png
├── src/
│   ├── index.md          # titik masuk: urutan baca repo ini
│   ├── Root.md           # daftar sistem terdaftar + spesifikasinya
│   ├── konten.md         # ✏️ semua isi yang bisa diganti (peta + angka gaya)
│   ├── Sport.md          # sistem sport Muse
│   ├── SportTigaStyle.md # tiga style Shorts sport terkunci: A Cutout Pop-up, B Selingan, C Revisi Terakhir
│   ├── Anime.md          # lini anime bahasa Inggris: footage anime asli + panel manga, tanpa gambar AI
│   ├── HyperFrames.md    # mesin produksi HTML ke MP4 (lintas lini, pengganti Remotion)
│   ├── StudiKanalSport.md # studi kanal sport yang terbukti monet + pelajaran terapan
│   ├── Eksperimen.md     # template & pack pihak ketiga + aturan klaim
│   └── LiniLain.md       # stickman + kartun 3D
├── kitman90/             # sistem Kitman90 (full Inggris): README + src/ standar channel
├── template/
│   ├── sport/            # template eksekusi sport (prompt, kontrak JSON, mesin)
├── README.md
├── LICENSE
└── .gitignore
```

## Lisensi
Lihat `LICENSE`. Dokumen gaya internal untuk pekerjaan Isanovski, bukan template untuk dijual atau dibagikan sebagai produk.
