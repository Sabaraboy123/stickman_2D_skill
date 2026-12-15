---
name: stickman-2d-animation
description: Membuat animasi 2D gaya komik satir (bobblehead stickman) format vertikal (9:16) dan merendernya menjadi video MP4 per adegan.
---

# Instruksi Animasi 2D Komik Satir

Saat pengguna meminta dibuatkan animasi 2D dari naskah cerita, ikuti langkah-langkah berikut secara berurutan:

## 1. Perencanaan Adegan (Storyboard Shorts)
- Pecah cerita menjadi adegan pendek berdurasi **maksimal 15 detik per klip** agar proses rendering ringan dan tidak timeout.
- Gunakan rasio vertikal **9:16** (resolusi **`540x960`** atau **`1080x1920`** piksel) yang optimal untuk YouTube Shorts, TikTok, dan Reels.

## 2. Desain Karakter & Gaya Visual (Gaya Komik Satir)
Gunakan **Python** (`PIL`/`Pillow`, `numpy`, dan `imageio` atau `moviepy`) untuk menggambar dengan gaya kartun 2D *flat-shading*:
- **Karakter (*Bobblehead Stickman*):** Kepala bulat/oval besar berkulit putih atau krem dengan garis tepi (*outline*) hitam tebal, badan berbentuk trapesium sederhana lengkap dengan kostum/atribut sesuai peran (misal: beskap, mahkota, jas, atau seragam VOC), serta tangan dan kaki berupa garis hitam melengkung.
- **Ekspresi Wajah:** Gambar mata, alis, dan mulut secara dinamis untuk menunjukkan emosi (marah, licik, lelah, tertawa).
- **Latar & Properti:** Gunakan latar belakang ruangan atau peta berwarna solid/hangat lengkap dengan objek pendukung (meja kayu, gulungan kertas, tumpukan koin, label teks penanda peran).
- **Gerakan Terbatas (*Limited Animation*):** Fokuskan animasi pada gerakan berulang (*looping*) seperti mulut berbicara, tangan menunjuk/menandatangani, atau objek yang jatuh/terbelah agar gerakan terlihat hidup namun hemat komputasi.

## 3. Rendering Output
- Render **satu adegan (15 detik)** terlebih dahulu pada kecepatan **24 FPS** (360 frame).
- Simpan dan ekspor hasil akhir sebagai file video **`adegan_1.mp4`** (atau sesuai nomor adegan) yang siap diunduh oleh pengguna.
