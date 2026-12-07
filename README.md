# 🌿 HanziGo — Belajar Mandarin di Mana Saja

**HanziGo** adalah aplikasi pembelajaran bahasa Mandarin yang dirancang agar pengguna dapat belajar dengan lebih mudah, fleksibel, dan mandiri. Aplikasi ini dapat digunakan melalui komputer maupun perangkat Android, sehingga belajar Mandarin bisa dilakukan kapan saja dan di mana saja.

> **Belajar Mandarin di mana saja.**

---

## ✨ Fitur Utama

- 📚 **Materi HSK** — Pembelajaran dan kosakata berdasarkan tingkatan HSK.
- 📖 **Kamus Mandarin** — Membantu pengguna mencari dan mempelajari kosakata bahasa Mandarin.
- ✍️ **Latihan Interaktif** — Mendukung kegiatan belajar dan latihan secara mandiri.
- 🔤 **Pinyin** — Membantu pengguna memahami pelafalan kosakata Mandarin.
- 🔊 **Audio Pelafalan** — Menggunakan fitur suara yang tersedia pada browser untuk membantu latihan pengucapan.
- 📱 **Responsif** — Tampilan menyesuaikan ukuran layar komputer, tablet, dan smartphone.
- 🌞 **Tema Terang dan Gelap** — Pengguna dapat memilih tampilan sesuai preferensi.
- 💾 **Penyimpanan Progres** — Pengaturan dan progres belajar disimpan pada browser atau perangkat.
- 📦 **Cadangan Data** — Mendukung ekspor dan pemulihan data melalui fitur cadangan manual.
- 🌐 **Dukungan PWA** — Dapat dipasang sebagai aplikasi melalui browser yang mendukung Progressive Web App.

## 🖥️ Tampilan dan Platform

HanziGo dirancang untuk digunakan pada:

- Windows
- macOS
- Linux
- Android
- Browser modern yang mendukung teknologi web

## 🚀 Cara Menjalankan

### 1. Menjalankan di Komputer

1. Unduh atau clone repositori ini.
2. Ekstrak file jika diunduh dalam format ZIP.
3. Buka folder proyek.
4. Jalankan file `index.html` menggunakan browser.

Untuk mengaktifkan fitur Progressive Web App dan Service Worker, jalankan aplikasi melalui server lokal:

```bash
python -m http.server 8000
```

Kemudian buka alamat berikut di browser:

```text
http://localhost:8000
```

### 2. Menjalankan di Android

1. Buka aplikasi HanziGo melalui alamat hosting yang menggunakan HTTPS.
2. Gunakan browser Google Chrome atau browser lain yang mendukung PWA.
3. Pilih menu **Install app** atau **Tambahkan ke layar utama**.
4. Tunggu proses pemuatan awal selesai.
5. HanziGo dapat dibuka melalui ikon aplikasi di layar utama perangkat.

### 3. Menggunakan GitHub Pages

Anda dapat meng-host HanziGo secara gratis menggunakan GitHub Pages.

1. Buat repositori baru di GitHub.
2. Unggah seluruh file proyek ke repositori.
3. Pastikan file `index.html`, `manifest.webmanifest`, `sw.js`, dan `icon.svg` tersedia.
4. Buka **Settings** pada repositori.
5. Pilih menu **Pages**.
6. Pada bagian *Build and deployment*, pilih **Deploy from a branch**.
7. Pilih branch `main` dan folder `/ (root)`.
8. Klik **Save**.
9. Tunggu proses deployment selesai.

Setelah aktif, GitHub akan memberikan alamat website yang dapat digunakan untuk mengakses HanziGo.

## 📂 Struktur Proyek

```text
HanziGo/
├── index.html
├── manifest.webmanifest
├── sw.js
├── icon.svg
└── README.md
```

| File | Keterangan |
|---|---|
| `index.html` | Halaman utama dan aplikasi HanziGo |
| `manifest.webmanifest` | Konfigurasi Progressive Web App |
| `sw.js` | Service Worker untuk pengelolaan cache |
| `icon.svg` | Ikon aplikasi |
| `README.md` | Dokumentasi proyek |

## 🔐 Data dan Privasi

- Progres belajar, pengaturan, kosakata pribadi, dan data simulasi disimpan secara lokal menggunakan `localStorage` pada browser.
- Data tidak otomatis tersinkronisasi antarperangkat.
- Untuk memindahkan data, gunakan fitur **Pengaturan → Cadangan manual**.
- Fitur suara menggunakan Speech Synthesis yang tersedia pada browser dan perangkat.
- Fitur pengenalan suara memerlukan dukungan Web Speech API serta izin akses mikrofon.
- Ketersediaan suara dan pengenalan suara dapat berbeda pada setiap perangkat dan browser.

**Catatan:** Integrasi sinkronisasi akun dan obrolan AI dari lingkungan Claude pada proyek asal memerlukan lingkungan yang mendukung `window.claude`. Fitur tersebut tidak otomatis aktif pada file HTML mandiri atau hosting GitHub Pages biasa.

## 🛠️ Teknologi

HanziGo menggunakan teknologi web:

- HTML
- CSS
- JavaScript
- Local Storage
- Progressive Web App (PWA)
- Service Worker
- Web Speech API (bergantung pada dukungan browser)

## 🎯 Tujuan Proyek

HanziGo dikembangkan untuk membantu proses pembelajaran bahasa Mandarin agar lebih mudah diakses, praktis, dan fleksibel. Dengan dukungan perangkat komputer dan smartphone, pengguna dapat belajar tanpa harus bergantung pada satu tempat atau perangkat tertentu.

## 📌 Pengembangan Selanjutnya

Beberapa aspek yang dapat dikembangkan lebih lanjut:

- Penambahan materi dan kosakata Mandarin.
- Pengembangan latihan membaca, menulis, mendengar, dan berbicara.
- Penyempurnaan pengalaman belajar pada perangkat mobile.
- Pengembangan sistem akun dan sinkronisasi progres antarperangkat.
- Penambahan fitur pembelajaran interaktif.

## 📄 Lisensi

Lisensi proyek belum ditentukan. Silakan tambahkan file lisensi apabila proyek ini akan didistribusikan atau dikembangkan secara terbuka.

---

**HanziGo — Belajar Mandarin di Mana Saja.** 🌿
