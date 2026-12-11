# Sugar Check! — Rev17 (Thumbnail Baru Game Edukasi Gula)

Pembaruan utama pada paket `sugar-check-rev17-game-thumbnail`:
- **Thumbnail Baru Game Edukasi Gula (*Pixel Life: Sugar Impact*):** Mengganti kartu thumbnail lama pada halaman Login (`#btn-open-pixel-game`) dengan desain pixel art baru yang lebih tajam dan ekspresif (dilengkapi visual karakter, maskot Gula AI, meteran batas gula harian, ikon minuman, tombol `PLAY`, dan tagline).
- **Rasio Presisi Tanpa Crop (`aspect-[10/7]`):** Menyesuaikan proporsi kartu thumbnail tepat dengan resolusi gambar `1000x700` agar seluruh teks, tombol `PLAY`, dan banner bawah tampil utuh di desktop maupun HP.
- **Pembersihan Overlay Ganda:** Menghapus teks, badge, karakter, dan tombol HTML lama yang sebelumnya menumpuk di atas latar, namun tetap mempertahankan fungsi klik, navigasi keyboard (`Enter`/`Space`), dan aksesibilitas (`aria-label` & `sr-only`) untuk membuka modal `#pixel-life-modal`.
- **Aset Master Tersimpan:** Gambar thumbnail tersimpan sebagai base64 langsung di `index.html` & `sugar-check-standalone.html` (bebas broken image) sekaligus tersedia file masternya di `assets/pixel-life-thumbnail.jpg`.
- **Semua Fitur Rev16 Tetap Utuh:** Logo kubus gula 3D baru (`assets/logo-sugar-check.png` & `.svg`), palet warna terpadu (`#221A16`, `#FFF9E6`, `#E6B242`, `#28C76F`, `#FFB800`, `#EA5455`), revisi Hero Home, proteksi mobile halaman Produk, serta seluruh mekanik dan aset game di dalam `#pixel-life-modal` tetap terjaga.
- **Sinkronisasi File Standalone:** `sugar-check-standalone.html` (di dalam folder) dan `sugar-check-standalone-rev17.html` sudah dibundel penuh dan sinkron 100% dengan `index.html`, `style.css`, `gulu-config.js`, `data.js`, `sheet-connector.js`, dan `app.js`.
