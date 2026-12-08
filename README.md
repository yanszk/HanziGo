# HanziGo

Aplikasi belajar bahasa Mandarin yang dapat digunakan di PC maupun Android. Slogan: **Belajar Mandarin di mana saja.**

## Menjalankan di PC
- Buka `index.html` langsung di browser untuk menggunakan aplikasi lokal.
- Untuk mengaktifkan instalasi PWA dan cache offline, jalankan folder ini melalui server lokal:
  - `python -m http.server 8000`
  - Buka `http://localhost:8000`

## Menjalankan di Android
- Unggah folder ini ke hosting HTTPS.
- Buka alamat aplikasi menggunakan Chrome Android.
- Pilih menu browser **Tambahkan ke layar utama / Install app**.
- Setelah cache awal selesai, halaman utama dapat dimuat offline.

## Data & privasi
- Progres, pengaturan, kosakata pribadi, dan hasil simulasi disimpan di `localStorage` browser/perangkat.
- Gunakan **Pengaturan → Cadangan manual** untuk mengekspor atau memulihkan progres antarperangkat.
- **Roleplay percakapan harian** menyediakan enam skenario per tingkat HSK 1–6, dengan lima atau tujuh giliran percakapan, pilihan respons, pinyin, arti, dan audio browser. Skenario cakupan melatih kosakata representatif tiap tingkat dan seluruh pola tata bahasa yang tersedia di aplikasi; materi tersedia offline dan tidak memakai AI.
- **Impor Anki** menerima ekspor Notes in Plain Text (`.txt`) atau `.csv`, termasuk pemisah dan nama kolom dari metadata Anki. Kolom Hanzi dan arti wajib, pinyin opsional; berkas `.apkg` tidak didukung.
- Fitur sinkronisasi akun/obrolan AI bawaan proyek asal bergantung pada lingkungan Claude yang mendukung `window.claude`; fitur tersebut tidak otomatis aktif pada file HTML mandiri atau hosting biasa.
- Suara memakai Speech Synthesis browser. Ketersediaan suara Mandarin bergantung pada perangkat.
- Pengenalan suara memerlukan browser yang mendukung Web Speech API dan izin mikrofon.

## Catatan versi
- Tema terang menjadi tema awal; tema gelap tetap tersedia di Pengaturan.
- Label menu **Atur** diganti menjadi **Pengaturan**.
- Identitas aplikasi diperbarui menjadi **HanziGo**.
