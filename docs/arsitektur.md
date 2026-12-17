# Arsitektur Sistem Informasi Desa (Kasus No. 4)

Sistem Informasi Desa melayani sekitar 4.000 warga untuk mengajukan permohonan surat keterangan secara daring (domisili, keterangan usaha, dan SKTM) serta melihat pengumuman desa. Sistem ini dioperasikan oleh 1 orang perangkat desa dalam lingkungan dengan anggaran terbatas dan koneksi internet kantor desa yang kadang lambat. Sistem juga menyimpan data kependudukan sederhana (NIK/KK) sehingga tunduk pada kewajiban penyimpanan data di wilayah Indonesia. Dokumen ini menggambarkan batas sistem (C4 Level 1) dan komponen utama di dalamnya (C4 Level 2) sesuai keputusan solusi kelompok.

Dokumen terkait: [Kebutuhan Sistem](kebutuhan.md) | [Keputusan Solusi](keputusan.md) | [Catatan Keputusan Arsitektur (ADR)](adr/)

## 1. Diagram Konteks (C4 Level 1)

```mermaid
flowchart LR
    warga["Warga Desa<br/>Mengajukan surat online dan melihat pengumuman"]
    operator["Operator Desa<br/>Memverifikasi permohonan, mengesahkan surat, dan mengelola data warga"]
    sistem["Sistem Informasi Desa<br/>Melayani permohonan surat warga dan informasi kependudukan sederhana secara daring"]
    dukcapil["Sistem Kependudukan / PSE Publik<br/>Verifikasi administratif dan pelaporan layanan publik"]
    notifikasi["Layanan Email / WhatsApp Gateway<br/>Mengirim pemberitahuan status surat selesai"]

    warga -- "Mengisi formulir surat dan unduh PDF" --> sistem
    operator -- "Memverifikasi dan menerbitkan surat" --> sistem
    sistem -. "Validasi dan pelaporan layanan" .-> dukcapil
    sistem -- "Kirim status pengajuan surat" --> notifikasi

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,stroke-dasharray: 5 5,color:#0B1250
    class sistem kita
    class dukcapil,notifikasi luar
```

## 2. Diagram Container (C4 Level 2)

```mermaid
flowchart LR
    warga["Warga Desa<br/>Browser HP / Desktop"]
    operator["Operator Desa<br/>Browser Komputer Kantor Desa"]

    subgraph cloud["AWS Region Asia Pacific Jakarta (ap-southeast-3)"]
        web["Aplikasi Web<br/>PHP + Nginx/Apache (Docker Container)<br/>AWS Elastic Beanstalk"]
        db[("Database Utama<br/>PostgreSQL Terkelola<br/>Amazon RDS")]
        storage[("Penyimpanan Berkas (Rencana)<br/>Arsip PDF Surat dan Lampiran<br/>Amazon S3")]
    end

    gateway["Gateway Notifikasi<br/>API Layanan Pesan"]

    warga -- "HTTPS (kompresi ringan)" --> web
    operator -- "HTTPS" --> web
    web -- "SQL, TLS" --> db
    web -- "HTTPS (S3 API)" --> storage
    web -- "REST API, HTTPS" --> gateway

    style cloud fill:#1A1E2E,stroke:#8A8FA0,color:#FFFFFF
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,stroke-dasharray: 5 5,color:#0B1250
    class gateway luar
```

> **Catatan rencana:** Komponen _Penyimpanan Berkas (Amazon S3)_ dan _Gateway Notifikasi_ masih berupa rencana pengembangan. Aplikasi utama dan basis data mengikuti keputusan pada `docs/keputusan.md`.

## 3. Status implementasi (kode di repositori)

- **Sudah berjalan di aplikasi (`index.php` + `src/`):** modul permohonan surat (domisili, keterangan usaha, SKTM), cek status dengan kode tiket, penerbitan nomor surat dan unduh PDF, pengumuman desa, login operator desa, verifikasi/penolakan permohonan, pengelolaan data kependudukan sederhana (NIK/KK), `/health`, `/healthz`, serta respons 503 ramah saat database gagal.
- **Belum diimplementasikan:** penyimpanan arsip PDF di Amazon S3, gateway notifikasi (email/WhatsApp), integrasi pelaporan PSE/Dukcapil, dan deployment ke AWS Elastic Beanstalk/RDS (aplikasi masih dijalankan lokal dengan Docker Compose/PostgreSQL).
- **Rencana pengembangan:** pemeriksaan keamanan tambahan (rate limit login, hash sandi operator di produksi), uji beban k6, Terraform untuk infrastruktur AWS, serta pipeline deploy otomatis ke Elastic Beanstalk setelah environment AWS tersedia.
