# Sistem Informasi Desa  Kelompok 4 (Kasus No. 4)


Sistem ini memfasilitasi permohonan surat warga secara daring (domisili, keterangan usaha, SKTM), pengumuman desa, serta pengelolaan data kependudukan sederhana bagi perangkat desa dan warga.

## Anggota

| NIM         | Nama                | Peran                          | Bagian yang Dipimpin                                 |
| :---------- | :------------------ | :----------------------------- | :--------------------------------------------------- |
| 24161562035 | Syamrotul Fuat      | Koordinator Repo & Dokumentasi | Bagian A (`README.md`, struktur repo, `index.php`)   |
| 24161562059 | Kefvin Saprilianto  | Analis Kebutuhan               | Bagian B (`docs/kebutuhan.md`)                       |
| 24161562063 | Ramansya Widya S    | Analis Solusi & Biaya          | Bagian C (`docs/keputusan.md` + spreadsheet matriks) |
| 24161562070 | Agnestya Sri Puji L | Perancang Diagram              | Bagian D (`docs/arsitektur.md` + diagram Mermaid)    |
| 24161562058 | Putri Nur Aisyah    | Penulis ADR                    | Bagian E (`docs/adr/0001` s.d. `0003`)               |

## Aplikasi dasar

## Aplikasi dasar

Buku tamu dari repo `cc-24161562035-app` milik Syamrotul Fuat dipilih karena struktur _container_ dan konfigurasi PostgreSQL-nya paling rapi. Aplikasi ini juga sudah terbukti berjalan baik menggunakan Docker Compose (P7) serta memiliki manifest Kubernetes `k8s/app.yaml` yang teruji di _kind_ (P8).

## Cara menjalankan

- Docker compose (P7): `docker compose up -d --build`, buka `localhost:8080`
- Kubernetes (P8): manifest di `k8s/app.yaml`

## Dokumen desain

- [Kebutuhan](docs/kebutuhan.md)
- [Keputusan](docs/keputusan.md)
- [Arsitektur](docs/arsitektur.md)
- [ADR](docs/adr/)
