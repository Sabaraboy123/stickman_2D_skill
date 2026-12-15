---
name: stickman-2d-animation
description: Membuat animasi 2D stickman dengan gerakan halus dan merendernya menjadi video MP4.
---

# Instruksi Animasi 2D Stickman

Saat pengguna meminta dibuatkan animasi 2D, ikuti langkah-langkah berikut secara berurutan:

## 1. Perencanaan Adegan (Storyboard)
- Pecah cerita pengguna menjadi adegan-adegan pendek (maksimal 3-5 detik per adegan).
- Tentukan pose kunci (keyframe) karakter stickman untuk setiap gerakan (berdiri, berlari, melompat, menyerang, dll).

## 2. Pembuatan Kode Animasi
- Gunakan **Python** (dengan library `matplotlib`, `PIL`/`Pillow`, dan `imageio` atau `moviepy` / `ffmpeg`) untuk menggambar karakter stickman berbasis vektor/garis halus (anti-aliased).
- Pastikan sendi karakter (kepala, bahu, siku, tangan, pinggul, lutut, kaki) terhubung secara proporsional dan bergerak menggunakan interpolasi (easing) agar gerakan tidak kaku.
- Tambahkan efek visual sederhana seperti garis gerak (*motion blur/slash*), bayangan lantai, dan latar belakang minimalis.

## 3. Rendering Output
- Gabungkan seluruh frame pada kecepatan **24 FPS** atau **30 FPS**.
- Simpan dan ekspor hasil akhir sebagai file video **`animasi_stickman.mp4`** yang siap diunduh oleh pengguna.
