# Kebutuhan Sistem Informasi Desa (Kasus No. 4)

## 1. Workload

- **Jenis:** Web transaksional ringan dan portal informasi publik. Warga mengajukan permohonan surat melalui formulir daring, membaca pengumuman desa, dan mengunduh dokumen surat yang telah disahkan operator desa.
- **Pola beban:** Musiman. Pada hari biasa trafik rendah (±30 permohonan/hari), tetapi melonjak pada periode yang dapat diprediksi seperti masa pendaftaran sekolah (PPDB) dan pendataan/penyaluran bantuan sosial (bansos).
- **Kapan puncak & rasio:** Puncak terjadi pada pagi hingga siang hari (pukul 08.00–13.00 WIB) selama minggu pendaftaran sekolah dan pencairan bansos, dengan rasio puncak sekitar **10× beban biasa** (±300 permohonan/hari).
- **Paling dulu habis:** **RAM dan Jaringan (Bandwidth)**. Lonjakan akses formulir dan pengumuman secara bersamaan mengonsumsi memori _worker_ web server, sementara koneksi internet kantor desa yang kadang lambat membuat halaman berat rentan mengalami _timeout_.
- **Strategi kapasitas:** **Tambah terjadwal / auto scaling ringan dengan kompresi aset statis**, yaitu menaikkan kapasitas _instance_ menjelang periode pendaftaran sekolah/bansos dan menjaga ukuran halaman tetap ringkas (< 150 KB).

## 2. Asumsi 

> **Catatan sumber angka:** Hasil pengukuran P8 (`docker stats` untuk CPU% dan RAM, serta `ab` untuk RPS) belum lengkap. Oleh karena itu, waktu CPU per request dan RAM aplikasi ditulis sebagai **asumsi perencanaan**. Jika hasil ukur P8 tersedia, ganti nilai asumsi dengan angka hasil ukur menggunakan rumus `waktu CPU per request = (CPU% ÷ 100) ÷ RPS`.

| Asumsi                         | Nilai  | Sumber / Alasan                                                                                                               |
| :----------------------------- | :----- | :---------------------------------------------------------------------------------------------------------------------------- |
| Pengguna bersamaan saat puncak | 10%    | Asumsi standar modul untuk layanan publik berbasis portal; warga mengakses bergantian saat pengumuman bansos/PPDB dibuka.     |
| Jeda antar request             | 5 dtk  | Warga membaca panduan syarat surat dan mengisi kolom formulir NIK/KK sebelum mengirim permintaan berikutnya.                  |
| Waktu CPU per request          | 50 ms  | Asumsi standar- modul (0,05 detik) karena aplikasi berbasis PHP ringan tanpa komputasi berat dan data ukur P8 belum lengkap.   |
| RAM aplikasi saat dibebani     | 600 MB | Asumsi berdasarkan profil kontainer PHP + PostgreSQL ringan pada pengujian lokal P7/P8.                                       |
| RAM sistem operasi per mesin   | 500 MB | Asumsi standar modul untuk RAM OS pada mesin aplikasi.                                                                        |
| Data per pengguna per bulan    | 1 MB   | Data teks permohonan surat (domisili, keterangan usaha, SKTM), metadata NIK/KK, serta arsip PDF surat terbit berukuran kecil. |
| Data awal                      | 0,5 GB | Perkiraan data awal aplikasi dan basis data sebelum pengguna bertambah.                                                       |
| Headroom                       | 30%    | Cadangan kapasitas standar modul untuk menyerap fluktuasi mendadak tanpa menurunkan responsivitas.                            |
| Ukuran rata-rata halaman       | 150 KB | Dioptimalkan agar ringan diakses melalui koneksi internet kantor desa yang kadang lambat.                                     |

## 3. Tabel kebutuhan

| Kebutuhan                         | 1.000 pengguna      | 10.000 pengguna             |
| :-------------------------------- | :------------------ | :-------------------------- |
| Bersamaan saat puncak             | 100 pengguna        | 1.000 pengguna              |
| Request per detik (RPS)           | 20 RPS              | 200 RPS                     |
| vCPU (+ headroom 30%)             | 2 vCPU (1 × 2 vCPU) | 13 vCPU → 4 × 4 vCPU        |
| RAM per mesin (+ OS 500 MB + 30%) | 2 GB                | 2 GB per mesin (total 8 GB) |
| Disk 1 tahun (+ backup 2×)        | 25 GB               | 241 GB                      |
| Bandwidth puncak                  | 24 Mbps             | 240 Mbps                    |

**Langkah hitungan:**

- **Bersamaan saat puncak:**
  - 1.000 × 10% = 100 pengguna
  - 10.000 × 10% = 1.000 pengguna
- **RPS:**
  - 100 ÷ 5 dtk = 20 RPS
  - 1.000 ÷ 5 dtk = 200 RPS
- **vCPU (+ headroom 30%):**
  - 20 × 0,05 × 1,3 = 1,3 → dibulatkan ke ukuran mesin 2 vCPU (1 × 2 vCPU)
  - 200 × 0,05 × 1,3 = 13 → 4 × 4 vCPU (total 16 vCPU)
- **RAM per mesin:**
  - (600 MB + 500 MB) × 1,3 = 1.430 MB (~1,43 GB) → dibulatkan ke 2 GB per mesin
  - Untuk 10.000 pengguna dengan 4 mesin: 2 GB × 4 = 8 GB total
- **Disk 1 tahun (+ backup 2×):**
  - (0,5 GB + (1.000 × 1 MB × 12)) × 2 = (0,5 GB + 12 GB) × 2 = 25 GB
  - (0,5 GB + (10.000 × 1 MB × 12)) × 2 = (0,5 GB + 120 GB) × 2 = 241 GB
- **Bandwidth puncak:**
  - 20 × 150 KB × 8 = 24.000 Kbps = 24 Mbps
  - 200 × 150 KB × 8 = 240.000 Kbps = 240 Mbps

## 4. Target layanan

- **Uptime:** **99,5%** per bulan. Angka ini setara dengan toleransi gangguan maksimal ±3,6 jam per bulan; pemeliharaan terencana dijadwalkan di luar jam layanan kantor desa sesuai anggaran desa yang sangat kecil.
- **Latency:** **p95 halaman utama dan formulir surat di bawah 2,5 detik** pada koneksi standar dan di bawah **4 detik** pada koneksi kantor desa yang lambat.

## 5. Kebutuhan fungsional

1. Warga dapat mengajukan permohonan surat keterangan (domisili, keterangan usaha, dan SKTM) secara daring dengan mengisi data NIK, KK, dan keperluan surat.
2. Warga dapat memantau status pengajuan surat dan mengunduh berkas surat yang telah diverifikasi.
3. Warga dapat membaca pengumuman resmi pemerintah desa (jadwal posyandu, bansos, dan informasi layanan).
4. Operator desa (1 orang) dapat memverifikasi permohonan masuk, mengesahkan surat keterangan, dan mengelola data kependudukan sederhana.
5. Operator desa dapat mengembalikan permohonan yang belum lengkap kepada warga disertai alasan perbaikan.
