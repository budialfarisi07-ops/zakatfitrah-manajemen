# Panduan Deploy Aplikasi Zakat Fitrah (PWA)

Aplikasi ini sudah diubah menjadi **PWA (Progressive Web App)**. Artinya, saat dibuka di HP dan di-"Add to Home Screen" / "Install", akan muncul **ikon aplikasi sendiri** (bukan ikon Chrome), tampil fullscreen tanpa address bar, dan tetap bisa dibuka meski koneksi lambat/offline (data tetap tersimpan di localStorage HP masing-masing seperti sebelumnya).

## Isi folder ini
- `index.html` – aplikasi utama (sudah ditambahi manifest, meta tag, dan pendaftaran service worker)
- `manifest.json` – identitas aplikasi (nama, warna, ikon)
- `sw.js` – service worker untuk caching offline
- `icon-192.png`, `icon-512.png` – ikon aplikasi
- `icon-maskable-192.png`, `icon-maskable-512.png` – ikon versi "maskable" khusus Android (adaptive icon)
- `apple-touch-icon.png` – ikon khusus untuk iPhone/iPad
- `favicon-32.png` – ikon tab browser

**Penting:** Kelima file pendukung (manifest, sw.js, dan semua ikon) **harus berada di folder yang sama** dengan `index.html`, dan jangan diubah namanya — kalau diubah, sesuaikan juga referensinya di dalam `index.html`/`manifest.json`.

## Syarat wajib: harus lewat HTTPS
PWA (service worker + install prompt) **tidak akan berfungsi** kalau dibuka langsung dari file lokal (`file:///...`). Harus di-hosting di server dengan HTTPS. Untungnya banyak pilihan hosting gratis. Berikut 3 cara termudah:

---

### Opsi 1: Netlify Drop (paling cepat, tanpa akun pun bisa coba)
1. Buka https://app.netlify.com/drop di browser laptop/PC.
2. Login/daftar akun Netlify (gratis) agar link permanen.
3. **Drag & drop seluruh folder ini** (yang isinya `index.html`, `manifest.json`, `sw.js`, dan file ikon) ke halaman tersebut.
4. Netlify otomatis memberi URL, misalnya `https://nama-acak.netlify.app`.
5. Buka URL itu di HP → menu browser → **"Add to Home Screen" / "Install app"**.

Redeploy berikutnya: cukup drag & drop ulang folder yang sudah diupdate ke halaman **Deploys** situs Netlify yang sama.

---

### Opsi 2: GitHub Pages (gratis, cocok kalau mau simpan histori perubahan)
1. Buat repository baru di GitHub (bisa nama bebas, misal `zakat-fitrah-app`).
2. Upload semua file di folder ini ke repository tersebut (lewat web GitHub: **Add file → Upload files**, atau via `git push`).
3. Masuk ke **Settings → Pages** di repo tersebut.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit, GitHub akan memberi URL seperti `https://username.github.io/zakat-fitrah-app/`.
6. Buka URL itu di HP → install seperti biasa.

Redeploy berikutnya: upload ulang/replace file yang berubah (biasanya `index.html`) ke repo yang sama → tunggu ± 1 menit, GitHub Pages otomatis update.

**Catatan versi cache:** setiap kali kamu redeploy perubahan pada `index.html`, buka `sw.js` dan naikkan angka versi di baris:
```js
const CACHE_NAME = 'zakat-fitrah-cache-v1';
```
menjadi `v2`, `v3`, dst. Ini memastikan HP pengguna lama mengambil versi terbaru, bukan cache basi.

---

### Opsi 3: Vercel
1. Daftar/login di https://vercel.com (bisa pakai akun GitHub).
2. Klik **Add New → Project**, hubungkan ke repo GitHub yang sudah dibuat di Opsi 2 (atau upload manual via Vercel CLI: `vercel deploy`).
3. Karena ini situs statis, biarkan pengaturan default (tanpa build command) → **Deploy**.
4. Vercel memberi URL seperti `https://zakat-fitrah-app.vercel.app`.

---

## Cara install di HP setelah situs online

**Android (Chrome):**
1. Buka link situsnya di Chrome.
2. Akan muncul tombol **"Install Aplikasi"** di dalam app (di sidebar/menu), atau bisa juga lewat menu titik tiga Chrome → **"Install app" / "Add to Home screen"**.
3. Ikon aplikasi (mosque hijau) akan muncul di layar utama HP, terpisah dari Chrome.

**iPhone/iPad (Safari — wajib pakai Safari, bukan Chrome):**
1. Buka link situsnya di **Safari**.
2. Tap ikon **Share/Bagikan** (kotak dengan panah ke atas).
3. Pilih **"Add to Home Screen"**.
4. Ikon aplikasi akan muncul di layar utama, terbuka fullscreen tanpa address bar Safari.

> Di iOS, tombol "Install Aplikasi" otomatis di dalam app tidak akan muncul (keterbatasan Safari/iOS), jadi instalasi harus lewat langkah manual Share → Add to Home Screen di atas.

---

## Cek apakah PWA sudah valid
Setelah online, buka situsnya di **Chrome desktop** → tekan `F12` (DevTools) → tab **Application** → bagian **Manifest** dan **Service Workers**. Kalau tidak ada tanda error merah di sana, berarti sudah siap untuk di-install.

## Catatan penting soal data
Data tetap tersimpan di `localStorage`, **per perangkat & per browser** — sama seperti sebelumnya, install sebagai PWA tidak mengubah cara penyimpanan datanya. Tetap gunakan fitur **Export/Backup JSON** yang sudah ada di aplikasi secara rutin agar data tidak hilang jika HP di-reset atau cache browser dibersihkan.
