# Anime — sistem lini anime bahasa Inggris

Lini channel anime faceless berbahasa Inggris untuk penonton luar negeri, memakai channel bekas lama (±600 subscriber). Keputusan Bos 29 November 2026. Mesin produksinya HyperFrames (lihat `HyperFrames.md`); file ini mengatur gaya dan pagar kontennya.

## Aturan keras visual (Bos 29 Nov 2026)

- **Gambar AI DILARANG TOTAL.** Visual hanya dua sumber: footage anime asli potongan pendek, atau panel manga asli. Tidak ada pengecualian, tidak ada gambar web yang mirip hasil generate.
- Pelajaran penolakan: NARUTOP99 v1 ditolak Bos karena gambar web dinilai "full AI". Naruto Sus v1 ditolak Bos 1 Des 2026 karena footage SD burik dan subtitle tumpang tindih. Dua-duanya jangan di-upload.

## Bentuk konten

- **Shorts ranking countdown** — kerangka Anime Baka: hitung mundur dari data poll RESMI (bukan polling buatan sendiri), tanpa CTA subscribe, tanpa outro. Contoh data: NARUTOP99 (poll global resmi Naruto), WORLD BEST HERO (poll global resmi My Hero Academia).
- **Jangan mengusulkan format poll terus-menerus** (koreksi Bos 30 Nov 2026, "jangan poll mulu"). Ranking dari data resmi yang sudah ada boleh; ide wajib divariasikan (rekor, momen, perbandingan manga vs anime, databook).
- **Video panjang essay per bab** — naskah Inggris dibagi bab, VO per bab diverifikasi satu-satu sebelum digabung. Contoh: "Was Eren Ever Free?" (Attack on Titan, 6 bab, ±13 menit, 100% footage anime).
- Satu video satu pendekatan visual yang konsisten per segmen. Kombinasi panel manga + footage boleh bila footage-nya memang lebih kuat dan bersih (Naruto Sus v2: panel manga mayoritas + footage film The Last untuk adegan romansa).

## Panel manga

- Sumber terbukti: edisi berwarna resmi (contoh Naruto Digital Colored Comics via WeebCentral). Halaman potret ±780x1200; spread bisa 1520x1200.
- Crop wajib menghindari watermark scanlator di pojok kanan bawah halaman.
- Panel tampil sebagai kartu berbingkai putih + bayangan di atas latar blow-up panel yang sama (diburamkan + digelapkan), dengan drift halus (scale dan rotasi kecil).
- Panel kecil WAJIB lebar tampil eksplisit dan di-upscale dulu (Lanczos + UnsharpMask). Panel yang tampil seukuran perangko adalah cacat yang sudah pernah terjadi dan diperbaiki di Naruto Sus v2.
- Fakta manga dan anime bisa beda (contoh: mimisan Sexy Jutsu di manga kena Iruka, di anime kena Hiruzen). Klaim VO tidak diubah demi panel; urutan panel disusun mengikuti klaim.

## Caption dan teks layar

- Caption karaoke per kata, font Anton, kata aktif kuning.
- **Caption duduk di bar hitam solid**, bukan melayang di atas gambar. Pelajaran Naruto Sus v2: caption yang menimpa teks panel terlihat tumpang tindih; bar solid membuat tabrakan itu terbaca sebagai strip subtitle yang disengaja.
- Pergantian chunk caption tepat di detik akhir chunk; menahan caption 0,12 detik lebih lama menimbulkan ghost tumpang tindih.
- Label adegan masuk sesudah adegan mulai dan KELUAR dari layar begitu penjelasannya selesai (aturan teks layar Bos 1 Des 2026, berlaku lintas lini).

## Audio dan angka

- Canvas 1080×1920, 30 fps (Shorts) — video panjang 1920×1080.
- VO dulu seperti lini lain: naskah Inggris dikirim ke Bos, Bos merekam, transkrip whisper diverifikasi lengkap sebelum produksi.
- Master sekitar −14,4 LUFS, true peak sekitar −1,3.
- Jam upload acuan penonton luar negeri: Shorts 07.00 WIB; video panjang 04.00 WIB (utama) atau 07.00 WIB (alternatif).

## Gerbang kirim

Sama seperti lini lain: ekstrak frame dari MP4 final dan periksa sendiri sebelum kirim. Yang wajib terlihat bersih: ukuran panel (tidak kecil), caption tidak tumpang tindih, tidak ada watermark scanlator di dalam crop, tidak ada subtitle bakar bawaan sumber yang menumpuk caption.

## Hasil terbit (acuan)

- NARUTOP99 v3 — Shorts, 100% footage anime TV asli.
- MHA WORLD BEST HERO v3 — Shorts HyperFrames, kartu ranking motion penuh.
- Naruto Sus v2 — Shorts, panel manga berwarna + footage The Last.
- AOT "Was Eren Ever Free?" v2 — video panjang, 100% footage anime, panel 0%.
