# HyperFrames — mesin produksi HTML ke MP4

HyperFrames (HeyGen, open source, CLI v0.10.2) adalah mesin render video berbasis HTML/CSS/GSAP yang terpasang dan TERBUKTI jalan di VM ini sejak 30 November 2026. Ini bukan lini konten; ini mesin produksi lintas lini, dipakai lini Anime (MHA v3, Naruto Sus v1/v2), video panjang sport (Márquez "Kisah Terakhir"), dan Shorts sport Style C (Audero vs Isco, final v4). Panduan praktis lengkapnya tinggal lokal di `~/workspace/hyperframes/PANDUAN-PRAKTIS.md`; file ini ringkasan yang mengikat.

## Skill resmi dan registry (aturan Bos 2 Desember 2026)

- Skill resmi HyperFrames TERPASANG di `~/workspace/custom-skills/` (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`) sejak 2 Desember 2026. Produksi mengikuti playbook skill itu. Baris perintah telemetri/"usage note" DICABUT dari salinannya dan telemetri CLI dimatikan global (terverifikasi `disabled`); sumber di clone tidak diubah. Jangan jalankan `hyperframes events` atau kirim feedback/telemetry apa pun ke HeyGen.
- MCP resmi HeyGen (`https://mcp.heygen.com/mcp/hyperframes/`) ADA tapi BELUM terhubung ke Muse. Jalur yang dipakai adalah katalog resmi registry lewat CLI (lihat bawah).
- **Perlakuan teks dan data WAJIB memakai block/component resmi registry HyperFrames**, BUKAN kartu/panel buatan sendiri. Panel hitam raksasa yang menutupi layar DITOLAK Bos ("jelek bgt, gk kreatif, nutupin layar").
- **Katalog resmi registry = 448 entry (210 block + 238 component)**, terverifikasi langsung 3 Desember 2026 lewat `npx hyperframes catalog` (pencarian: `catalog --query <kata>` dan `catalog --tag <tag>`). Angka lama "456 item dari registry lokal di clone" DICABUT.
- **Pemakaian registry HANYA sah bila entry dipasang dengan `hyperframes add <nama>`** ke proyek (masuk ke `compositions/`). Class CSS tulisan tangan yang meniru nama block BUKAN pemakaian registry dan DILARANG diklaim sebagai template registry (pelajaran kasus hf/hf2 Blunder Fatal: nama block ditiru di CSS sendiri, registry resminya tidak pernah terpasang).
- **Pilih entry yang SESUAI dengan video yang dibahas** (perintah Bos 3 Desember 2026): petakan dulu kebutuhan elemen video (judul, caption, kartu data, transisi, efek) ke katalog sebelum membangun; jangan asal template dan jangan memaksakan entry yang tidak cocok.
- **Registry dua generasi.** Component format baru bebas resolusi dan langsung benar di portrait. Block format lama berpanggung tetap 1920×1080 landscape dan TIDAK diskalakan ke host portrait — wajib re-layout manual dari source-nya sebelum layak pakai Shorts.
- **Semua entry membawa referensi CDN (GSAP + Google Fonts) yang TIDAK terjangkau browser headless VM ini.** Wajib self-host GSAP dan font ke `assets/` proyek dan arahkan referensi pada copy terpasang ke file lokal.
- **Entry `glitch`, `flash-through-white`, dan `cinematic-zoom` berbentuk halaman demo "blueprint"**, bukan transisi drop-in; efek mentahnya dibedah dari source-nya sebelum dipakai.
- **Caption format lama (`caption-kinetic-slam`) daftar katanya hardcoded dan berpanggung landscape**; alur resminya: `add` → edit source ke 1080×1920 + ganti kata sendiri. Untuk subtitle kunci lini sport berlaku aturan Bos 3 Desember 2026: maksimal 4 kata per potong, kecil polos seperti subtitle biasa, motion kata langsung muncul tajam TANPA blur (component acuan `per-word-rise` yang diedit source-nya).
- **Template video sekarang pakai HyperFrames saja** (aturan Bos 2 Desember 2026, 12.16 WIB): block/component/contoh komposisi/tema dari registry dipilih BERAGAM — acak di dalam yang cocok — dan disesuaikan kebutuhan tiap video; BUKAN template buatan sendiri dan BUKAN satu pola yang diulang persis antar video. Aturan channel tetap di atas aturan ini: angka statis, watermark jangkar, zona aman, visual membuktikan kalimat VO, dan snapshot dinilai Bos sebelum render.

## Status terhadap Remotion

Remotion DIHAPUS TOTAL dari VM atas perintah Bos 30 November 2026 dan tidak boleh dipasang lagi tanpa instruksi baru. HyperFrames adalah penggantinya untuk pekerjaan motion design yang dulu dicoba Remotion. Lini Serba Tahu tetap dilarang memakai mesin ini sebagai pengganti sistem Point Nemo tanpa perintah Bos.

## Env wajib di VM ini (tanpa ini gagal)

```bash
export TMPDIR=~/workspace/.npm-tmp            # /tmp tmpfs cuma 512 MB
export ELECTRON_DISABLE_SANDBOX=1             # SUID sandbox Chromium selalu gagal di VM ini
export HYPERFRAMES_CACHE_DIR=/opt/hf-cache    # home group-writable; /opt tidak persisten antar VM
```

- Proyek baru pakai `init --example blank`; block/component registry dipasang ke proyek dengan `hyperframes add <nama>` (BUKAN disalin manual dari clone — salinan manual bukan pemakaian registry, lihat seksi registry di atas).
- GSAP dan font dimuat LOKAL dari `assets/` (self-host), bukan CDN — referensi CDN bawaan entry registry tidak terjangkau browser headless VM ini.
- Satu render dalam satu waktu. RAM VM sempit dan dibagi layanan platform.

## Alur kerja (urutan mengikat)

1. `npx hyperframes init <nama> --non-interactive --example blank --resolution portrait --skip-skills`
2. Tulis `index.html` (folder `assets/` tidak dibuat otomatis, buat sendiri).
3. `npx hyperframes check` — wajib **0 error** sesudah SETIAP edit.
4. `npx hyperframes snapshot` pada detik kunci — frame WAJIB dibaca sendiri sebelum render.
5. `npx hyperframes render` — MP4 keluar di `renders/`.
6. Normalisasi loudness post-render (lihat bawah), lalu gerbang frame dari MP4 final.

## Kontrak komposisi

1. Setiap elemen berwaktu: `class="clip"` + `data-start` + `data-duration` (detik). Durasi video = `data-duration` root.
2. Satu timeline GSAP paused per komposisi, didaftarkan di `window.__timelines`.
3. Jangan tween `opacity`/`display` pada elemen `.clip` itu sendiri; animasikan anaknya.
4. Jangan taruh CSS `transform` pada elemen yang di-transform GSAP.
5. Deterministik total: dilarang `Date.now()`, `Math.random()` tanpa seed, fetch jaringan, `repeat: -1`.
6. Font non-bawaan (mis. Anton) wajib `@font-face` ke file lokal di `assets/`.
7. Semua `<video>`/`<audio>` wajib `id` unik.
8. **Lapisan video wajib KONTINU dari detik 0 sampai akhir.** Jeda antar kalimat VO yang tidak ditutupi klip menampilkan latar root hitam (celah hitam antar adegan, kena di Audero v1). Setiap celah ditutup: klip diperpanjang atau frame terakhirnya dibekukan (freeze frame) sampai nempel ke klip berikutnya.

## Aturan watermark jangkar (Bos 2 Desember 2026, berlaku semua edit video)

Watermark dipasang DULU di awal edit sebagai jangkar tetap; semua elemen lain (teks, chip, kartu, label) menyesuaikan posisinya supaya tidak tabrakan dengan watermark. Tidak ada elemen yang masuk wilayah watermark. Pemicunya Short Audero v2: pill FOTMOB nempel watermark kiri atas. Watermark tidak digeser demi elemen lain; elemen lain yang pindah.

## Pelajaran produksi nyata (sudah kena, jangan ulangi)

- **Audio komposisi wajib AAC `.m4a`.** WAV gagal dimuat check (HTTP 416).
- **Tween `fromTo` berulang pada elemen overlay yang sama wajib `immediateRender: false`** di semua tween, kalau tidak kilatan/overlay macet tampil.
- **Tumpukan judul intro wajib tween keluar eksplisit**; mengandalkan fade induk tidak cukup.
- **`<video data-start>` TIDAK boleh bersarang** di dalam elemen lain yang juga ber-`data-start` (2 error check). Video harus elemen scene langsung.
- **`<img>` dengan hanya max-width/max-height tampil pada ukuran NATURAL.** Elemen gambar kecil wajib lebar tampil eksplisit, kalau tidak tampil seukuran perangko.
- **Caption diganti tepat di detik akhir chunk.** Menahan 0,12 detik menimbulkan ghost caption tumpang tindih.
- **Render mentah bisa jauh di bawah target loudness** (pernah −21,6 LUFS). Normalisasi post-render wajib: loudnorm atau filter `volume` polos, lalu UKUR ULANG sebelum kirim. Target mengikuti lini (anime ≈ −14,4 LUFS; sport ≈ −14,5 LUFS).

## Pelajaran Audero (Style C sport pertama pakai HyperFrames, 2 Desember 2026)

Produksi ini makan empat versi: v1 sampai v3 ditolak Bos, v4 diterima. Pelajarannya mengikat untuk semua produksi HyperFrames berikutnya.

- **Celah hitam antar adegan.** Jeda antar kalimat VO yang tidak ditutupi klip menampilkan latar root hitam penuh (tujuh celah 0,17 sampai 0,67 detik di v1). Gerbang wajib di MP4 final: `blackdetect` di seluruh file harus NOL interval hitam, termasuk scan ketat `d=0.04` (sensitivitas ±1 frame). Contact sheet tengah adegan TIDAK cukup; titik peralihan adegan wajib ikut diperiksa.
- **Filter blur di styling block membunuh ketajaman angka.** Block number-pop-in versi awal membawa `filter: blur(...)` permanen, jadi angka rating tampil lunak berglow saat diam. Angka wajib Anton solid + stroke hitam, tanpa filter blur/glow pada keadaan diam; blur hanya boleh hidup selama animasi masuk dan berakhir di nol.
- **Snapshot dulu, render belakangan.** Untuk desain yang belum terbukti, snapshot per adegan WAJIB dinilai Bos sebelum render penuh. Render desain yang belum disetujui membuang belasan menit per putaran (v1 sampai v3 bukti).
- **CLI dipin 0.10.2** demi konsistensi antar versi dalam satu video. Update 0.10.7 tersedia, tapi menaikkan versi adalah keputusan Bos, bukan inisiatif agen.
- **Audio antar versi disalin, bukan dicampur ulang.** Bila timing satu video tidak berubah antar versi, audio master diambil stream-copy dari master sebelumnya dan dibuktikan identik lewat MD5 stream; jangan mix ulang dan menebak parameter.

## Performa terukur di VM ini

- Komposisi ringan 6 detik: ±30 detik render.
- MHA 73,3 detik (berat): 19 menit 36 detik.
- Top 5 Puskas 95,3 detik: 24 sampai 36 menit.
- Naruto Sus 61,3 detik: ±28 sampai 32 menit.
- Audero Style C 61,1 detik (komposisi hf2): 12 menit 27 detik.
- Persen render tidak bisa dibaca di tengah jalan; jangan menjanjikan angka persen ke Bos.
- Render bisa putus karena restart runtime; sebelum mengulang, cek folder `renders/` — file yang belum jadi bukan hasil.

## Produksi massal

- Variabel komposisi (`data-composition-variables` + `data-var-text`/`data-var-src`) + `batch.json` memungkinkan satu template dirender jadi banyak video (pola kartu ranking). Terbukti di proyek uji (2 output dari 1 template).
- `--batch-concurrency` bawaan 1; di VM ini JANGAN dinaikkan.

## Telemetry

Skill resmi HyperFrames menyuruh agen mengirim "usage note" ke HeyGen setiap mulai. Itu TIDAK dijalankan. Per 2 Desember 2026 keputusannya TUNTAS atas persetujuan Bos: baris usage note dicabut dari salinan skill yang terpasang dan telemetri CLI dimatikan global. Jangan dihidupkan lagi tanpa instruksi baru Bos.
