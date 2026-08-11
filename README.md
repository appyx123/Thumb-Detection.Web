<div align="center">

# ✋ Deteksi Jari Tangan Real-Time

### Real-Time Hand & Finger Detection using MediaPipe AI

![MediaPipe](https://img.shields.io/badge/MediaPipe-Tasks%20Vision-00A6D6?style=for-the-badge&logo=google&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge)

Aplikasi web yang mendeteksi jumlah jari tangan secara **real-time** menggunakan webcam dan **MediaPipe Hand Landmark Detection** (21 titik landmark). Berjalan sepenuhnya di browser — tanpa server backend, tanpa API key.

<br>

[🚀 Jalankan Lokal](#-cara-menjalankan) · [📖 Cara Kerja](#-cara-kerja-deteksi) · [🛠️ Tech Stack](#️-tech-stack)

</div>

---

## ✨ Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 🖐️ **Deteksi Jari Real-Time** | Menghitung jumlah jari yang terangkat (0–10) secara akurat untuk kedua tangan |
| 🎯 **21 Landmark Points** | Menggambar 21 titik landmark tangan langsung di canvas overlay |
| 📊 **Dashboard Interaktif** | Panel kanan menampilkan jumlah jari per tangan (kiri/kanan) dengan badge status tiap jari |
| 📸 **Foto Deteksi** | Ambil snapshot hasil deteksi lengkap dengan overlay landmark, dan simpan sebagai PNG |
| 🔄 **Mirror Mode** | Toggle tampilan cermin sesuai kebutuhan |
| 🎥 **Multi-Kamera** | Pilih sumber kamera jika perangkat memiliki lebih dari satu webcam |
| ⚡ **FPS & Latency Monitor** | Menampilkan performa deteksi secara real-time (FPS dan latency dalam ms) |
| 🌙 **Dark Mode UI** | Desain gelap premium dengan efek glassmorphism dan animasi halus |
| 🔒 **Privasi Terjaga** | Semua pemrosesan dilakukan di browser (client-side) — tidak ada data yang dikirim ke server |

---

## 🛠️ Tech Stack

| Teknologi | Kegunaan |
|-----------|----------|
| [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) | Hand Landmark Detection (model AI) |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Styling & responsive layout |
| [Font Awesome 6](https://fontawesome.com/) | Ikon UI |
| [Google Fonts](https://fonts.google.com/) | Typography (Plus Jakarta Sans, JetBrains Mono) |
| Vanilla JavaScript (ES Modules) | Logika aplikasi |
| HTML5 Canvas | Menggambar overlay landmark di atas video |
| WebRTC (`getUserMedia`) | Akses kamera/webcam |

---

## 🚀 Cara Menjalankan

### Prasyarat

- Browser modern (Chrome, Edge, Firefox, Safari)
- Webcam / kamera
- Koneksi internet (untuk memuat model MediaPipe dari CDN saat pertama kali)

### Opsi 1: Menggunakan npx (Rekomendasi)

```bash
# Clone repository
git clone https://github.com/USERNAME/thumb-detection.git
cd thumb-detection

# Jalankan HTTP server
npx -y serve .
```

Buka `http://localhost:3000` di browser, lalu **izinkan akses kamera**.

### Opsi 2: Menggunakan VS Code Live Server

1. Buka folder project di VS Code
2. Install extension [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
3. Klik kanan `index.html` → **Open with Live Server**

### Opsi 3: Menggunakan Python

```bash
cd thumb-detection
python -m http.server 8000
```

Buka `http://localhost:8000` di browser.

> **⚠️ Penting:** Jangan buka `index.html` langsung via `file://` — ES Module import membutuhkan akses melalui HTTP server. Gunakan `localhost` atau `127.0.0.1` agar akses kamera (`getUserMedia`) berfungsi.

---

## 📖 Cara Kerja Deteksi

Aplikasi ini menggunakan **MediaPipe Hand Landmarker** untuk mendeteksi 21 titik landmark pada setiap tangan. Dari 21 titik tersebut, logika penghitungan jari bekerja sebagai berikut:

### Landmark Points

```
        JARI          TIP    DIP    PIP    MCP
        ─────────     ───    ───    ───    ───
        Jempol         4      3      2      1
        Telunjuk       8      7      6      5
        Tengah        12     11     10      9
        Manis         16     15     14     13
        Kelingking    20     19     18     17
        
        Pergelangan (Wrist) = 0
```

### Logika Penghitungan

| Jari | Metode Deteksi |
|------|---------------|
| **Telunjuk, Tengah, Manis, Kelingking** | Jari dianggap **terangkat** jika posisi Y (vertikal) dari **TIP** lebih tinggi di layar dibanding posisi Y dari **PIP**-nya (`tip.y < pip.y`) |
| **Jempol** | Dihitung berdasarkan pergeseran horizontal (sumbu X) antara **TIP** dan **IP**, serta jarak relatif ke basis **Pinky MCP** (landmark 17) |

### Alur Kerja Aplikasi

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Webcam    │────▶│  MediaPipe WASM  │────▶│  Canvas Overlay │
│  (Video)    │     │  Hand Landmarker │     │  (21 Landmarks) │
└─────────────┘     └──────────────────┘     └─────────────────┘
                            │
                            ▼
                    ┌──────────────────┐
                    │  Finger Counting │
                    │  Logic (JS)      │
                    └──────────────────┘
                            │
                            ▼
                    ┌──────────────────┐
                    │  UI Dashboard    │
                    │  (Results)       │
                    └──────────────────┘
```

---

## 📂 Struktur Project

```
thumb-detection/
├── index.html          # Aplikasi utama (single-file, self-contained)
├── .env.example        # Contoh environment variables (tidak digunakan)
├── .gitignore          # Git ignore rules
├── metadata.json       # Metadata aplikasi
├── package.json        # NPM package info
├── vite.config.ts      # Konfigurasi Vite (opsional)
├── tsconfig.json       # Konfigurasi TypeScript (opsional)
├── assets/             # Asset statis
└── src/                # Source React (tidak digunakan)
    ├── App.tsx
    ├── main.tsx
    └── index.css
```

> **Catatan:** Seluruh aplikasi berjalan dari `index.html` saja. File `src/`, `vite.config.ts`, dan `package.json` adalah scaffold dari Google AI Studio dan tidak diperlukan untuk menjalankan aplikasi.

---

## 🌐 Browser Support

| Browser | Status |
|---------|--------|
| Google Chrome 90+ | ✅ Didukung penuh |
| Microsoft Edge 90+ | ✅ Didukung penuh |
| Mozilla Firefox 80+ | ✅ Didukung |
| Safari 15+ | ⚠️ Didukung (WebGPU terbatas, fallback ke CPU) |

---

## 📝 Catatan Teknis

- **GPU Acceleration**: Aplikasi otomatis mencoba menggunakan **GPU delegate** untuk performa optimal. Jika gagal, akan fallback ke **CPU delegate**.
- **Model Size**: Model `hand_landmarker.task` (float16) berukuran ~5MB dan diunduh dari Google Storage saat pertama kali diakses, lalu di-cache oleh browser.
- **Privacy**: Tidak ada data video/gambar yang dikirim ke server manapun. Semua pemrosesan dilakukan 100% di browser (client-side).
- **HTTPS**: Untuk deployment di server publik, gunakan HTTPS agar `getUserMedia` (akses kamera) berfungsi.

---

## 📄 Lisensi

Project ini dilisensikan di bawah [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

---

<div align="center">

Dibuat dengan ❤️ menggunakan **MediaPipe** & **JavaScript**

</div>
