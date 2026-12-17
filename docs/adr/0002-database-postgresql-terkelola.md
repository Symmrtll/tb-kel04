# 0002 Memakai PostgreSQL terkelola untuk data kependudukan dan permohonan surat

Status: Diusulkan | Tanggal: 2026-12-15

## Konteks

Sistem menyimpan data kependudukan sederhana (NIK, Nomor KK, nama, alamat) serta riwayat permohonan surat warga. Kebutuhan penyimpanan diperkirakan 25 GB untuk skenario 1.000 pengguna dan 241 GB untuk skenario 10.000 pengguna per tahun termasuk cadangan. Data NIK dan KK merupakan data pribadi yang wajib dilindungi kerahasiaan dan ketersediaannya menurut UU PDP 27/2022.

## Keputusan

Kami memilih **Amazon RDS PostgreSQL** sebagai database relasional terkelola (didukung rencana **Amazon S3** untuk penyimpanan berkas PDF surat terbit).

## Alternatif yang ditolak

- **Database PostgreSQL di dalam container lokal/VM:** Ditolak karena rentan kehilangan data apabila container dimulai ulang serta membebani operator desa untuk mengurus pencadangan harian dan enkripsi disk secara manual.

## Konsekuensi

- (+) Menyediakan pencadangan otomatis harian, pemulihan titik waktu (point-in-time recovery), serta enkripsi saat tersimpan dan saat transit (SQL/TLS) sesuai prinsip UU PDP.
- (+) Kompatibel penuh dengan aplikasi buku tamu PHP dari Praktikum 7–8 tanpa perubahan skema kueri.
- (-) Menambah komponen biaya tetap bulanan dibanding menjalankan database di dalam satu mesin yang sama dengan aplikasi web.
