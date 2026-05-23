# 🗺️ TravelLog — Personal Journey App

> Rencana & log perjalanan pribadimu. Built for the road, designed for the soul.

![TravelLog Preview](https://img.shields.io/badge/PWA-Ready-orange?style=flat-square&logo=pwa)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?style=flat-square&logo=vercel)
![OpenRouter](https://img.shields.io/badge/AI-OpenRouter-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## ✨ Fitur

| Fitur | Deskripsi |
|-------|-----------|
| 🗺️ **Trip Aktif** | Timeline rute lengkap dengan peta real-time GPS |
| 📋 **Semua Trip** | Riwayat semua perjalanan tersimpan |
| ✏️ **Trip Baru** | Builder stop dinamis untuk rencana perjalanan baru |
| 📸 **Galeri Foto** | Upload & kelola foto per perjalanan |
| 🤖 **AI Assistant** | Trip Planner + Notes Summarizer dengan streaming |
| 📱 **PWA** | Install ke Home Screen, support offline |
| 🔔 **Proximity Alert** | Notifikasi jarak otomatis saat mendekati stop |
| 🌐 **Hermes Web Agent** | AI dengan akses internet real-time |

---

## 🚀 Deploy ke Vercel via GitHub

### Step 1 — Fork / Clone Repository

```bash
# Clone repo ini
git clone https://github.com/USERNAME/travellog.git
cd travellog
```

### Step 2 — Push ke GitHub

```bash
git init
git add .
git commit -m "🗺️ Initial TravelLog PWA"
git branch -M main
git remote add origin https://github.com/USERNAME/travellog.git
git push -u origin main
```

### Step 3 — Deploy ke Vercel

1. Buka [vercel.com](https://vercel.com) → **Login with GitHub**
2. Klik **"Add New Project"**
3. Import repository `travellog` dari GitHub
4. Settings:
   - **Framework Preset:** `Other`
   - **Build Command:** *(kosongkan)*
   - **Output Directory:** `.` (titik/root)
5. Klik **Deploy** 🚀

> **Done!** App langsung live di `https://travellog-xxx.vercel.app`

### Step 4 — Custom Domain (Opsional)

Di Vercel dashboard → **Settings → Domains** → Tambahkan domain kamu.

---

## 🔑 Setup API Keys

### A. OpenRouter API Key (untuk AI Assistant)

1. Daftar di [openrouter.ai](https://openrouter.ai)
2. Buka **Keys** → **Create Key**
3. Copy key yang dimulai dengan `sk-or-v1-...`
4. Di TravelLog app → **🤖 AI Assistant** → Paste key → **💾 Simpan**

> Key tersimpan di browser (localStorage) — **tidak dikirim ke server manapun selain OpenRouter.**

### B. Hermes Agent dengan Web Browsing 🌐

Untuk mengaktifkan AI dengan akses internet real-time:

1. Di AI Assistant → pilih model **"Hermes 3 · 405B 🌐 Web Agent"** atau **"Hermes 2 Pro · 8B 🌐 Web Agent"**
2. Model ini menggunakan suffix `:online` di OpenRouter yang mengaktifkan web search
3. AI akan otomatis browsing internet untuk info terkini (cuaca, kondisi jalan, dll.)

```
Model ID: nousresearch/hermes-3-llama-3.1-405b:online
```

### C. Google Gemini via OpenRouter

Semua model Gemini tersedia via OpenRouter tanpa perlu Google API key terpisah:

```
google/gemini-2.0-flash-001       → Gemini 2.0 Flash (recommended)
google/gemini-2.0-flash-exp:free  → Gemini 2.0 GRATIS
google/gemini-pro-1.5             → Gemini Pro 1.5
google/gemini-flash-1.5           → Gemini Flash 1.5
```

### D. Google Maps API Key (Opsional)

Tanpa key → Leaflet + OpenStreetMap (gratis, berfungsi penuh)
Dengan key → Google Maps tiles premium

1. Buka [console.cloud.google.com](https://console.cloud.google.com)
2. Buat project baru → Enable **Maps JavaScript API**
3. Buat **API Key** → Restrict ke domain kamu
4. Di TravelLog → **⚙️ Pengaturan** → Paste Google Maps API Key

---

## 📱 Install sebagai PWA

### Android (Chrome)
1. Buka app di Chrome
2. Tap menu **⋮** → **"Add to Home Screen"**
3. Tap **"Add"** → App muncul di Home Screen!

### iOS (Safari)
1. Buka app di Safari
2. Tap tombol **Share** (kotak dengan panah atas)
3. Scroll → tap **"Add to Home Screen"**
4. Tap **"Add"**

### Desktop (Chrome/Edge)
1. Klik ikon **install** (⊞) di address bar
2. Atau Menu → "Install TravelLog..."

---

## 🔔 Notifikasi Jarak (Proximity Alert)

Fitur notifikasi akan memberitahu kamu saat mendekati setiap titik stop:

| Jarak | Tipe | Aksi |
|-------|------|------|
| 5 km | Info 🚗 | Bersiap-siap |
| 2 km | Warning ⚠️ | Hampir sampai |
| 500 m | Danger 🔴 | Siap berhenti sekarang |

**Cara aktifkan:**
1. Buka halaman **Trip Aktif**
2. Klik **"🔔 Aktifkan Notifikasi Jarak Stop"**
3. Izinkan notifikasi di browser
4. Biarkan browser tab tetap terbuka saat berkendara

> **Tip:** Untuk notifikasi saat layar mati (background push), app perlu di-hosting dengan HTTPS (Vercel sudah HTTPS ✅) + setup backend Push API terpisah.

**Ubah threshold jarak:**  
**⚙️ Pengaturan** → Notifikasi Jarak → Sesuaikan jarak 1, 2, 3

---

## 📁 Struktur Project

```
travellog/
├── index.html          # App utama (single-file PWA)
├── manifest.json       # PWA manifest
├── sw.js               # Service Worker (offline support)
├── vercel.json         # Konfigurasi deploy Vercel
├── .gitignore          # File yang tidak di-commit
├── icons/
│   ├── icon.svg        # App icon SVG
│   ├── icon-192.png    # PWA icon 192px (generate dari SVG)
│   └── icon-512.png    # PWA icon 512px (generate dari SVG)
└── README.md           # Dokumentasi ini
```

---

## 🛠️ Generate PNG Icons (Opsional)

Untuk PWA icon yang sempurna, generate PNG dari SVG:

```bash
# Install librsvg atau pakai online tool
# Atau pakai: https://realfavicongenerator.net

# Dengan Inkscape:
inkscape icons/icon.svg -w 192 -h 192 -o icons/icon-192.png
inkscape icons/icon.svg -w 512 -h 512 -o icons/icon-512.png
```

---

## 🤖 Tentang Hermes Agent

**Hermes 3 (Nous Research)** adalah model AI yang dioptimalkan untuk:
- ✅ **Function calling** yang akurat
- ✅ **Tool use** (web browsing, code execution)
- ✅ **Instruction following** yang konsisten
- ✅ **Multi-language** (Indonesia + English)

Dengan suffix `:online` di OpenRouter, model mendapat akses ke:
- 🌐 Web search real-time
- 📰 Berita dan info terkini
- 🗺️ Kondisi jalan dan cuaca live
- 📍 Info tempat wisata terbaru

---

## 💾 Data & Privacy

- **Semua data tersimpan di browser** (localStorage) — tidak ada server database
- **API Key** hanya dikirim langsung ke OpenRouter — tidak melewati server lain
- **Foto** tersimpan sebagai base64 di localStorage (max ~5MB total)
- **GPS** hanya diakses saat app aktif di browser, tidak disimpan ke server

---

## 🔧 Kustomisasi

### Ubah Rute Default
Edit array `STOPS_DATA` di `index.html`:

```javascript
const STOPS_DATA = [
  { id:1, name:"Kota Asal", lat:X.XXXX, lng:XX.XXXX, color:"#22C55E", label:"🏁" },
  { id:2, name:"Stop 1",    lat:X.XXXX, lng:XX.XXXX, color:"#FF6B35", label:"1" },
  // tambah lebih banyak...
  { id:7, name:"Tujuan",    lat:X.XXXX, lng:XX.XXXX, color:"#FFD93D", label:"🏝️" },
];
```

### Ganti Nama Default Trip
Edit objek `DEFAULT_TRIP` di `index.html`.

---

## 📝 License

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---

## 🙏 Credits

- **Maps:** [Leaflet.js](https://leafletjs.com) + [OpenStreetMap](https://openstreetmap.org) + [CartoDB Voyager](https://carto.com)
- **AI:** [OpenRouter](https://openrouter.ai) + [Nous Hermes](https://huggingface.co/NousResearch) + [Google Gemini](https://deepmind.google/gemini)
- **Fonts:** [Syne](https://fonts.google.com/specimen/Syne) + [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)
- **Deploy:** [Vercel](https://vercel.com)

---

*Built with ❤️ untuk traveler Sumatera Utara 🌴*
