# Cara menggunakan Color Picker: Photo & RAL

Dikelola oleh pengembang (lapnito.cz s.r.o.). Dicocokkan dengan toko aplikasi pada 2026-11-27.

## Apa yang saya perlukan sebelum mulai?

Anda perlu ponsel berkamera dan Color Picker: Photo & RAL yang dipasang dari App Store atau Google Play (lihat [ketersediaan](availability.md)). Koneksi internet tidak diperlukan. Halaman toko menyebut aplikasi ini sepenuhnya offline. Untuk mengambil warna dari kamera atau galeri, aplikasi memerlukan akses kamera dan foto.

## Bagaimana cara membaca warna dengan kamera?

1. Buka pengambilan kamera di Color Picker: Photo & RAL.
2. Arahkan kamera ke dinding, kain, atau benda.
3. Bekukan bingkai saat area yang diinginkan terlihat.
4. Kunci warnanya.
5. Periksa meteran keyakinan. Jika cahayanya sulit, kalibrasi white balance lalu baca ulang.

README di repositori menambahkan satu tips praktis: gunakan cahaya yang baik dan netral, dan pegang ponsel dengan stabil.

## Bagaimana cara mengambil warna dari foto?

1. Pilih gambar.
2. Biarkan aplikasi mengekstrak warna dominan, atau pasang titik sampel secara manual.
3. Cubit untuk memperbesar jika Anda butuh titik yang tepat.

## Bagaimana cara mendapatkan kode warna?

Buka warna yang disimpan. Color Picker: Photo & RAL menampilkannya dalam HEX, RGB, HSL, CMYK, LAB, dan OKLCH.

## Bagaimana cara mencocokkan warna cat?

1. Tangkap warna dari dinding atau dari foto.
2. Bandingkan dengan katalog RAL Classic bawaan. Perbandingannya memakai Delta E (CIEDE2000).
3. Jika merek cat Anda memakai katalog lain, impor katalog itu dan bandingkan dengannya.

## Bagaimana cara memeriksa aksesibilitas palet?

1. Masukkan warna ke dalam palet dan beri peran.
2. Jalankan pemeriksaan kontras WCAG AA/AAA.
3. Lihat pratinjau palet dalam simulasi buta warna (protanopia, deuteranopia, tritanopia, skala abu-abu).
4. Baca laporan kesehatan palet untuk duplikat, kontras rendah, dan risiko penglihatan warna.

## Bagaimana cara mengekspor warna ke proyek saya?

Pilih palet dan ekspor dalam format yang dibaca alat Anda: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE atau ACO, Apple CLR, atau CSV.

## Bagaimana cara menjaga pustaka saya tetap aman?

Buat cadangan terenkripsi di perangkat. Sebelum memulihkan, gunakan pratinjau pemulihan. Sinkronisasi Google Drive bersifat opsional.

## Bagaimana cara mendapatkan kode warna tanpa aplikasi ini?

Jika warnanya sudah ada di gambar digital di komputer, alat eyedropper di perangkat lunak desain desktop bisa membaca kodenya. README menyebut Color Picker: Photo & RAL sebagai alat sejenis untuk permukaan di dunia nyata.
