# Web IPM & PPM Alat Kesehatan MHKN — Mayapada Hospital Kuningan (Versi 2.3.1 — AI Biomedis + KPI Keandalan + Database Terpusat)

Live: https://selamet1994.github.io/ipm-ppm-mhkn/ dan https://biomedismhkn.my.id/ (repo `ipm-ppm-mhkn-biomedis`, isi sama, satu database)

Web satu-file (`index.html`) untuk mengolah jadwal IPM (Inspeksi & Pemeliharaan
Preventif), kalibrasi, dan PPM (Planned Preventive Maintenance) alat kesehatan
Mayapada Hospital Kuningan dengan metode EM (Equipment Management).

Data awal tertanam di `index.html`: **656 unit, 122 jenis, 28 ruangan** dari
file *Jadwal IPM Alat Kesehatan MHKN Metode EM* (tahun acuan 2026), 207 unit
EM ≥ 15, 575 rencana IPM/tahun, 430 kalibrasi (September).

## AI Biomedis (2.3.1: panel memanggil backend ai.chat Gemini, fallback mesin data lokal berlabel jujur; baru di 2.3.0)

Tombol **✨ AI Biomedis** hanya tampil setelah login tim (admin/biomedis/viewer).
Panel chat Bahasa Indonesia menjawab dari data tersinkron: inventaris, EM
tertinggi, jadwal IPM/kalibrasi terdekat dan terlambat, realisasi, kerusakan/
insiden/tag-out, KPI downtime, checklist per alat, dan ringkasan siap salin
ke WhatsApp. Bawaan memakai **mesin data lokal** (dihitung langsung dari data,
label mode tampil di panel). Bila admin memasang `AI_API_KEY` di Script
Properties backend Apps Script (opsional `AI_API_URL`, `AI_MODEL`), pertanyaan
diteruskan ke model AI eksternal lewat action `ai.chat` yang wajib login;
kunci tidak pernah ada di frontend. Tanpa kunci, tidak ada pura-pura AI —
jawaban tetap akurat dari data lokal.

## Fitur

- **KPI Keandalan alat high-end** (baru di 2.1.0, alur dua tahap di 2.1.1) — menu khusus log downtime
  dan rekap keandalan/uptime CT-SCAN, MRI, dan Cathlab Unit terhadap target
  KPI 98% (dari Logbook KPI Keandalan Alkes). Admin mengatur daftar alat
  high-end dari inventaris serta hari kerja/bulan, jam operasional/hari, dan
  target per alat; biomedis+admin mencatat log (viewer hanya membaca),
  tersinkron antar perangkat dengan antrean offline. Planned Maintenance
  tidak mengurangi keandalan; durasi lintas tengah malam terhitung otomatis;
  log unplanned bisa sekalian dicatat sebagai kerusakan penambah EM (sekali
  hitung). Rekap bulanan + tren 12 bulan, cetak A4 (dokumen ke-6 Cetak
  Hasil), unduh Excel (.xls) dan CSV log. Data awal kosong dengan satu
  contoh berlabel CONTOH yang bisa dihapus permanen. Alur dua tahap
  (2.1.1): jam mulai dicatat saat alat berhenti (status BERLANGSUNG,
  estimasi lama downtime berjalan tampil hidup tiap menit, benar lintas
  tengah malam/hari), jam selesai diisi setelah alat normal lewat tombol
  "Alat Sudah Normal — Selesai Sekarang"; selama berlangsung catatan belum
  masuk angka final rekap (tampil sebagai estimasi + proyeksi "bila selesai
  sekarang"), dan cetak/Excel/CSV menandainya BERLANGSUNG (estimasi).

- **Database terpusat + login teknisi** (baru di 2.0.0) — isian realisasi,
  PPM, foto bukti, temuan, dan perubahan alat tersinkron ke Google
  Sheets/Drive lewat backend Apps Script; antrean offline, dialog konflik,
  menu Pengguna dan menu Data & Backup khusus admin, dan migrasi data lama dari menu Data.

- **Nama tim + perbaikan audit Chrome** (baru di 1.9.3) — Eky Juniarzon,
  Rio Permadi, dan Helen Distiana Fitri menjadi pilihan pelaksana PPM,
  penugasan, realisasi, dan verifikator (nama lain tetap bisa diketik);
  Selamet Efendi — Kepala Unit FMS menjadi penandatangan/mengetahui laporan.
  Memperbaiki Laporan per Teknisi, UI setelah cetak stiker, regenerasi jadwal
  frekuensi T, cakupan Evaluasi Mutu EM ≥ 15, ringkasan draft PPM, bulan
  Scan QR terdekat, fallback Bagikan, pill header, kota tanda tangan
  Kuningan, rekap temuan kritis tertutup, filter jenis+EM Inventaris, dan
  hapus permanen alat terhapus.

- **Branding Mayapada Hospital Kuningan** (baru di 1.9.2) — logo Mayapada +
  tulisan "Mayapada Hospital Kuningan" di header utama, hero dashboard, kop
  dokumen cetak A4, kop panduan HTML/cetak, footer, favicon, dan judul tab.
  Logo tertanam sebagai data URI di `index.html` (mandiri/offline, tanpa file
  eksternal); stiker QR 50×30 mm tetap ringkas agar QR mudah terbaca.

- **Bantuan / pusat belajar** (baru di 1.9.1) — manual lengkap berbahasa
  Indonesia di menu Bantuan: 22 topik accordion (gambaran umum, cara mulai,
  semua menu, metode EM, EM dinamis kerusakan, jadwal, PPM langkah demi
  langkah, scan QR, temuan, kalibrasi, mutu, cetak hasil & stiker QR,
  template, data/backup & batasan statis, keamanan, glosarium, FAQ/
  pemecahan masalah, checklist belajar), pencarian topik langsung, jalur
  belajar Pengguna baru / Teknisi PPM / Admin-Biomedis / Laporan & cetak,
  tombol membuka menu terkait, serta unduh panduan HTML mandiri dan cetak
  panduan A4.
- **Dashboard** — KPI, grafik beban IPM/kalibrasi per bulan, peringatan
  (penumpukan September, 226 unit tanpa bulan kalibrasi, puncak April/Oktober).
- **Inventaris** — cari/filter 656 unit, detail EM (Fungsi + Risiko +
  Pemeliharaan + Insiden) dan jadwal 12 bulan, tambah/edit/hapus unit dengan
  EM terhitung otomatis, riwayat per unit, filter kerusakan/EM dinamis.
- **EM dinamis — kerusakan masuk komponen Insiden** (baru di 1.9.0) — tombol
  **Lapor Kerusakan** di kartu/detail Inventaris, hasil scan QR, dan menu
  Temuan. EM aktif = F + R dasar + M + Insiden aktif, dengan Insiden aktif =
  clamp(Insiden awal + poin kerusakan aktif, −2, +2); Risiko dasar tidak
  berubah. Poin: Ringan +1/6 bulan, Sedang +1/12 bulan, Berat/tag-out/
  downtime >24 jam +2/12 bulan, Keselamatan/near miss +2/24 bulan; kejadian
  kedua dalam 12 bulan langsung +2, ketiga ditandai rusak berulang perlu
  analisis akar masalah. Poin berlaku sejak dilaporkan, masa pengaruh
  dihitung sejak perbaikan terverifikasi, dan turun otomatis setelahnya.
  Formulir berisi tanggal, sumber, gejala, dampak, kelas, tiket opsional,
  foto bukti, pelapor, penanggung jawab, target, dan pratinjau EM/frekuensi
  sebelum–sesudah. Status Dilaporkan → Dikerjakan → Menunggu suku
  cadang/vendor → Selesai diperbaiki → Terverifikasi; penutupan wajib
  tindakan, komponen diganti, downtime, hasil uji (wajib untuk
  Berat/Keselamatan), status akhir, pelaksana, verifikator, dan foto
  sesudah. Koreksi kelas tercatat dengan alasan/pengubah. Temuan PPM yang
  gagal dan kalibrasi Tidak laik otomatis menjadi satu kejadian kerusakan
  (anti dobel hitung). Bila interval IPM menjadi lebih rapat, IPM tambahan
  dihitung dari IPM terakhir selesai (maks 30 hari sejak EM berubah bila
  sudah lewat, kecuali alat masih tag-out).
- **Jadwal & Realisasi** — per bulan, filter IPM/kalibrasi/ruangan, centang
  selesai + tanggal + pelaksana + catatan, unduh CSV per bulan dan setahun.
- **PPM & Checklist** — daftar kerja dari jadwal (jatuh tempo/terlambat/
  mendatang), penugasan teknisi, formulir checklist universal 16 item +
  spesifik keluarga alat (semua 122 jenis terpetakan ke 20 keluarga),
  pengukuran angka, item KRITIS yang gagal memblokir status laik operasi dan
  wajib Tidak Laik + tag-out, temuan tindak lanjut otomatis, draft tersimpan
  otomatis, tanda tangan di layar, PPM selesai otomatis menandai realisasi IPM.
- **Temuan** — daftar temuan terbuka/tertutup, target selesai, penanggung
  jawab, kaitan ke kejadian kerusakan dan EM dinamis.
- **Evaluasi Mutu** — kepatuhan IPM & kalibrasi alat EM ≥ 15 terhadap target
  90% per bulan evaluasi + tabel pencapaian per bulan.
- **Template** — lihat/edit/tambah/nonaktifkan item checklist per keluarga,
  cakupan 122/122 jenis, versi & status pengesahan.
- **Cetak** — formulir PPM A4, label satuan dan label massal bulan terpilih,
  rekap CSV PPM.
- **Data** — ekspor/impor JSON (backup & pindah perangkat, termasuk
  kejadian kerusakan, foto, dan riwayat perubahan EM), reset data lokal.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (mis. `ipm-ppm-mhkn`), lalu push isi folder
   ini (`index.html`, `README.md`, `.nojekyll`) ke branch `main`.
2. Di repository: **Settings → Pages → Build and deployment → Source:
   Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, Save.
3. Tunggu ±1 menit; web tayang di `https://<username>.github.io/ipm-ppm-mhkn/`.

Tidak ada build step dan tidak ada CDN/framework eksternal — satu file HTML
mandiri, bisa juga dibuka langsung dari file (offline) di HP/PC.

## Database terpusat & sinkronisasi

- Login per pengguna; realisasi, formulir PPM, foto bukti, temuan,
  kerusakan/EM dinamis, dan perubahan unit tersimpan di database bersama
  Google Sheets/Drive MHKN dan **tersinkron antar teknisi/HP**. Isian
  offline masuk antrean perangkat dan terkirim saat online.
- **Data awal 656 unit tertanam di kode** — repository publik, jadi daftar
  alat awal (nama, serial, ruangan) terlihat publik; isian operasional
  berada di database bersama di balik login.
- Checklist PPM bersifat **panduan generik**; tidak menggantikan manual
  pabrikan, SPO MHKN, dan kalibrasi/uji fungsi resmi. Template wajib ditinjau
  dan disahkan tim Biomedis sebelum dipakai resmi.
- Ekspor JSON berkala dari menu **Data** (admin) sebagai backup tambahan.

## Hak Cipta

© 2026 Selamet Efendi MHKN. Hak cipta dilindungi. Dilarang menghapus, mengubah, atau mengklaim kepemilikan tanpa izin pembuat. Pembuat: Selamet Efendi MHKN.
