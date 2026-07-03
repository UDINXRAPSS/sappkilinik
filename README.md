# Sistem Manajemen Klinik — Sehat Sentosa

Template project sistem manajemen klinik berbasis **HTML, CSS, dan JavaScript murni**
(tanpa framework, tanpa backend). Data disimpan di `localStorage` browser, jadi bisa
langsung dijalankan tanpa install database atau server apa pun.

> Tersedia 2 versi:
> - `klinik-app/` — versi terpisah (HTML, CSS, JS di file masing-masing), lebih rapi untuk dikembangkan.
> - `klinik-app-single/index.html` — versi satu file saja (CSS & JS digabung langsung ke HTML), tinggal buka 1 file tanpa folder lain.

## Fitur

- **Dashboard** — ringkasan pasien, antrian, kunjungan, dan pendapatan harian.
- **Pendaftaran Pasien** — tambah & cari data pasien, lihat riwayat kunjungan.
- **Rekam Medis** — catat keluhan, diagnosis, dan tindakan per kunjungan.
- **Antrian** — ambil nomor antrian, panggil nomor berikutnya, papan status "sedang dilayani".
- **Jadwal Dokter** — atur jadwal praktik per dokter per hari.
- **Billing & Pembayaran** — buat invoice dari daftar layanan, tandai lunas, riwayat invoice.

## Cara Menjalankan di VS Code

1. Buka folder `klinik-app` ini di VS Code (`File > Open Folder...`).
2. Install extension **Live Server** (oleh Ritwick Dey) dari tab Extensions VS Code, jika belum ada.
3. Klik kanan pada `index.html` → pilih **"Open with Live Server"**.
4. Browser akan otomatis terbuka di `http://127.0.0.1:5500` (atau port serupa).

Alternatif tanpa extension: cukup buka file `index.html` langsung di browser
(double-click), sebagian besar fitur tetap berjalan normal.

## Struktur Project

```
klinik-app/
├── index.html          # Shell utama aplikasi (SPA)
├── css/
│   └── style.css       # Semua styling
├── js/
│   ├── storage.js       # Lapisan data (localStorage)
│   ├── pasien.js         # Modul pendaftaran pasien
│   ├── rekamMedis.js      # Modul rekam medis
│   ├── antrian.js         # Modul antrian
│   ├── jadwal.js           # Modul jadwal dokter
│   ├── billing.js          # Modul billing & pembayaran
│   ├── dashboard.js        # Modul ringkasan dashboard
│   └── app.js               # Router utama & inisialisasi
└── README.md
```

## Catatan Penting

- **Data tersimpan per-browser.** Karena memakai `localStorage`, data hanya
  tersimpan di browser & komputer yang sama. Untuk data yang tersinkron antar
  perangkat / multi-user, sistem ini perlu diarahkan ke backend + database
  sungguhan (mis. Node.js + PostgreSQL, atau Laravel + MySQL).
- **Reset data** tersedia di sidebar kiri bawah bila ingin mengosongkan semua data uji coba.
- Kode ditulis modular per fitur (`js/*.js`) agar mudah dikembangkan lebih lanjut —
  misalnya mengganti fungsi `Storage.get()` / `Storage.save()` di `storage.js`
  dengan pemanggilan `fetch()` ke API asli tanpa mengubah modul lainnya.

## Mengembangkan Lebih Lanjut

Beberapa ide lanjutan yang bisa ditambahkan:
- Login & multi-role (admin, dokter, kasir, resepsionis).
- Cetak invoice / kartu antrian ke PDF.
- Grafik statistik kunjungan & pendapatan bulanan.
- Sinkronisasi data ke backend nyata (REST API / Firebase / Supabase).
