# RuangTenang (GitHub Pages PWA)

Paket siap unggah ke GitHub Pages agar **RuangTenang** bisa di-install ke layar utama HP.

## Isi File
- `index.html` — Aplikasi utama (Roda Emosi Spesifik -> Inti, Obat & Efek Samping, Aktivitas Adaptif, Laporan Dokter)
- `manifest.json` — Konfigurasi PWA untuk layar utama HP
- `sw.js` — Service Worker ringan untuk caching shell aplikasi
- `icon-192.png` & `icon-512.png` — Ikon aplikasi

## Cara Deploy ke GitHub Pages
1. Buat repository baru di GitHub (misal `ruangtenang`, boleh **Public** untuk GitHub Pages gratis).
2. Upload **semua 5 file** di folder ini langsung ke root repository (`Add file` -> `Upload files` -> `Commit changes`).
3. Buka tab **Settings** -> **Pages** -> pada bagian *Build and deployment*:
   - Source: **Deploy from a branch**
   - Branch: **main** / folder **/ (root)** -> klik **Save**.
4. Tunggu ~1 menit, lalu buka link `https://<username>.github.io/ruangtenang/` di HP:
   - **Android (Chrome):** Menu `⋮` -> **Instal aplikasi / Tambahkan ke layar utama**
   - **iPhone (Safari):** Ikon **Bagikan** -> **Tambah ke Layar Utama**

> Catatan privasi: Semua catatan emosi dan obat tersimpan **lokal di browser HP kamu**, tidak dikirim ke server GitHub. Repo GitHub hanya menyimpan kode aplikasi kosongnya.
