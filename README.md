# overview

# Bimbel JET – Systems Overview

Dokumentasi resmi seluruh sistem digital yang berjalan di ekosistem Bimbel JET.  
Organisasi ini digunakan sebagai pusat koordinasi pengembangan aplikasi internal, operasional, dan akademik.

---

## 🌐 Sistem yang Termasuk dalam Ekosistem Bimbel JET

> Catatan: Hanya proyek yang **milik Bimbel JET**.  
Proyek eksternal seperti **AMKA-App** tidak termasuk di sini.

| # | Sistem             | Repo                                                | Status     | Teknologi                  | Deskripsi Singkat                                                        |
|---|--------------------|-----------------------------------------------------|------------|----------------------------|---------------------------------------------------------------------------|
| 1 | Sensipay Mini      | https://github.com/yuliandanu18/sensipay-mini      | Aktif      | Laravel, MySQL             | Sistem pembayaran, invoice, dan angsuran.                                |
| 2 | Sensijet           | *(rencana: bimbeljet-systems/sensijet)*            | Prototipe  | Laravel, Tailwind, MySQL   | Sistem absensi siswa & guru, manajemen kelas, jadwal, dan laporan.       |
| 3 | POS JET            | *(rencana: bimbeljet-systems/posjet-mini)*         | Draft      | Laravel / PHP              | Pencatatan kas harian, fee guru, dan biaya operasional.                   |
| 4 | JETLAB             | *(rencana: bimbeljet-systems/jetlab)*              | Draft      | Laravel mini + Docs        | Kurikulum berbasis eksperimen & simulasi dunia nyata untuk SD–SMA.       |
| 5 | Jet Wallet         | *(rencana: bimbeljet-systems/jet-wallet)*          | Konsep     | Laravel + Sheets           | Dompet internal, poin siswa, dan rencana modul kepemilikan saham JET.    |
| 6 | Jet Reporting      | *(rencana: bimbeljet-systems/jet-reporting)*       | Rencana    | Laravel + Charts.js        | Dashboard owner: keuangan, pembayaran, sesi, guru, profit.               |
| 7 | Jet Marketing Site | *(rencana: bimbeljet-systems/jet-marketing)*       | Draft      | Blogger / HTML / Laravel   | Website publik, landing page program, dan funnel pendaftaran.            |

---

## 🧩 Arsitektur Sederhana Ekosistem

- **Layer Operasional**
  - Sensipay: keuangan & pembayaran
  - POS JET: kas harian
  - Jet Reporting: dashboard owner

- **Layer Akademik**
  - Sensijet: siswa, guru, absensi, jadwal
  - JETLAB: kurikulum & modul eksperimen

- **Layer Publik**
  - Marketing Site: landing + blog
  - WhatsApp Notification Gateway

- **Layer Masa Depan**
  - Jet Wallet: dompet internal
  - Jet Share System / Saham Internal 4 pemilik JET

---

## 🛠 Pedoman Pengembangan

- Semua repo baru memakai naming:
  - `sensijet`
  - `sensipay-mini`
  - `posjet-mini`
  - `jet-wallet`
  - `jetlab`
  - `jet-marketing`
  - `jet-reporting`

- Bahasa: PHP (Laravel), JS, Tailwind.
- Style: folder rapi, route bersih, Readme setiap repo wajib ada.

---

## 📌 Catatan

Organisasi ini hanya mencakup **Bimbel JET**, bukan proyek luar seperti:
- AMKA Project / AMKA-App  
- Balik Buku  
- Java Resonance  
- Bumi Band  

Jika suatu saat JET mau punya **aplikasi saham internal** untuk ke-4 pemilik, repositorinya akan dibuat terpisah (`jet-share-system`).

---

Selesai.
