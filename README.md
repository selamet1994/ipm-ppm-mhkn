# Web IPM & PPM Alat Kesehatan MHKN (Versi Statis 1.8.0)

Live: https://selamet1994.github.io/ipm-ppm-mhkn/

Web satu-file (`index.html`) untuk mengolah jadwal IPM (Inspeksi & Pemeliharaan
Preventif), kalibrasi, dan PPM (Planned Preventive Maintenance) alat kesehatan
Mayapada Hospital Kuningan dengan metode EM (Equipment Management).

Data awal tertanam di `index.html`: **656 unit, 122 jenis, 28 ruangan** dari
file *Jadwal IPM Alat Kesehatan MHKN Metode EM* (tahun acuan 2026), 207 unit
EM ≥ 15, 575 rencana IPM/tahun, 430 kalibrasi (September).

## Fitur

- **Dashboard** — KPI, grafik beban IPM/kalibrasi per bulan, peringatan
  (penumpukan September, 226 unit tanpa bulan kalibrasi, puncak April/Oktober).
- **Inventaris** — cari/filter 656 unit, detail EM (Fungsi + Risiko +
  Pemeliharaan + Insiden) dan jadwal 12 bulan, tambah/edit unit dengan EM
  terhitung otomatis, riwayat per unit.
- **Jadwal & Realisasi** — per bulan, filter IPM/kalibrasi/ruangan, centang
  selesai + tanggal + pelaksana + catatan, unduh CSV per bulan dan setahun.
- **PPM & Checklist** — daftar kerja dari jadwal (jatuh tempo/terlambat/
  mendatang), penugasan teknisi, formulir checklist universal 16 item +
  spesifik keluarga alat (semua 122 jenis terpetakan ke 20 keluarga),
  pengukuran angka, item KRITIS yang gagal memblokir status laik operasi dan
  wajib Tidak Laik + tag-out, temuan tindak lanjut otomatis, draft tersimpan
  otomatis, tanda tangan di layar, PPM selesai otomatis menandai realisasi IPM.
- **Temuan** — daftar temuan terbuka/tertutup, target selesai, penanggung jawab.
- **Evaluasi Mutu** — kepatuhan IPM & kalibrasi alat EM ≥ 15 terhadap target
  90% per bulan evaluasi + tabel pencapaian per bulan.
- **Template** — lihat/edit/tambah/nonaktifkan item checklist per keluarga,
  cakupan 122/122 jenis, versi & status pengesahan.
- **Cetak** — formulir PPM A4, label satuan dan label massal bulan terpilih,
  rekap CSV PPM.
- **Data** — ekspor/impor JSON (backup & pindah perangkat), reset data lokal.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (mis. `ipm-ppm-mhkn`), lalu push isi folder
   ini (`index.html`, `README.md`, `.nojekyll`) ke branch `main`.
2. Di repository: **Settings → Pages → Build and deployment → Source:
   Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, Save.
3. Tunggu ±1 menit; web tayang di `https://<username>.github.io/ipm-ppm-mhkn/`.

Tidak ada build step dan tidak ada CDN/framework eksternal — satu file HTML
mandiri, bisa juga dibuka langsung dari file (offline) di HP/PC.

## Keterbatasan versi statis (penting)

- **Data hanya tersimpan di browser perangkat ini** (`localStorage`):
  realisasi, formulir PPM, temuan, edit unit, dan template **belum tersinkron
  antar teknisi/HP**, dan hilang bila cache browser dibersihkan. Ekspor JSON
  secara berkala dari menu **Data** sebagai backup.
- **Data awal 656 unit tertanam di kode** — bila repository publik, daftar
  alat (nama, serial, ruangan) terlihat publik. Pertimbangkan repository
  private (Pages dari repo private butuh paket berbayar) atau jalur backend.
- Checklist PPM bersifat **panduan generik**; tidak menggantikan manual
  pabrikan, SPO MHKN, dan kalibrasi/uji fungsi resmi. Template wajib ditinjau
  dan disahkan tim Biomedis sebelum dipakai resmi.

## Rencana upgrade

Jalur proper berikutnya: frontend tetap di GitHub Pages, backend Google Apps
Script + database Google Sheets + login (pola yang sama seperti
`fms-mhkn-webapp`), sehingga data PPM tersinkron antar teknisi, ada kontrol
akses, dan inventaris tidak terekspos di repo. Ekspor JSON dari versi statis
ini menjadi bahan migrasi datanya.
