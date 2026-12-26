
---
name: lyric-video-coding
description: Panduan membuat proyek, sinkronisasi lirik, dan kode video lirik berbasis kode (termasuk nuansa reggae/thumbnail) untuk alur render di luar HP.
---

# Tujuan
Menyusun struktur proyek video lirik berbasis kode yang rapi, terpisah antara data lirik dan komponen animasi, serta siap di-render di CI/cloud/PC.

# Aturan Wajib
1. Selalu konfirmasi atau tetapkan sebelum menulis kode: durasi lagu, format lirik (.lrc, .srt, atau JSON), rasio (9:16 atau 16:9), dan FPS (30 atau 60).
2. Pisahkan file data lirik/timestamp dari komponen animasi teks dan latar visual.
3. Jaga gaya visual tetap konsisten (misalnya palet warna hangat, tipografi yang mudah dibaca di layar kecil, dan area aman teks/safe area).
4. Jangan mengandalkan rendering video berat di memori lokal HP; siapkan skrip/konfigurasi untuk dijalankan di luar perangkat Android.

# Format Output
- Pohon folder singkat.
- Contoh struktur data lirik/timing.
- Kode utama animasi/renderer.
- Catatan singkat cara menjalankan build di luar HP.
- 
