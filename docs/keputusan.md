# Keputusan Solusi Sistem Informasi Desa

## 1. Cek regulasi (syarat wajib dulu)

| Pertanyaan | Kasus kami | Regulasi | Perlakuan |
| :--- | :--- | :--- | :--- |
| Ada data pribadi? | Ya (NIK, Nomor KK, nama, alamat warga) | UU PDP 27/2022 + PP 33/2026 | Masuk bobot kepatuhan (enkripsi data & rencana notifikasi insiden 3×24 jam) |
| Instansi pemerintah? | Ya (Pemerintah Desa — lingkup publik) | PP 71/2019 Pasal 20 | **Syarat wajib:** sistem & data wajib di region **Indonesia** (region luar negeri **GUGUR**) |
| Kesehatan atau bank? | Tidak (administrasi kependudukan desa) | Permenkes 24/2022 / POJK | Tidak berlaku (-) |
| Dibuka online? | Ya (layanan warga daring) | Permenkomdigi 5/2025 (PSE Publik) | **Langkah wajib:** pendaftaran PSE Lingkup Publik sebelum layanan dibuka |

## 2. Alternatif

*Spesifikasi mengacu kebutuhan 1.000 pengguna: 2 vCPU, 2 GB RAM, 30 GB SSD, region Jakarta/Indonesia. Biaya adalah estimasi bulanan dari kalkulator harga resmi (perlu diverifikasi ulang sebelum implementasi).*

| Alternatif | Layanan + padanan (2 provider) | Perkiraan Biaya/bulan | Lolos syarat wajib? |
| :--- | :--- | :--- | :--- |
| **ALT 1: VM / IaaS** | **AWS EC2** (`t3.small` 2 vCPU, 2 GB RAM, 30 GB EBS, `ap-southeast-3` Jakarta) / Padanan: **GCP Compute Engine** (`e2-small`, `asia-southeast2` Jakarta) | ±Rp360.000 ($22/bln) | **Lolos** (Region Indonesia) |
| **ALT 2: PaaS Container** | **AWS Elastic Beanstalk** (1 × `t3.small` + RDS PostgreSQL `db.t4g.micro` Single-AZ, `ap-southeast-3` Jakarta) / Padanan: **Azure App Service** (`B1`, `indonesiacentral` Jakarta) | ±Rp580.000 ($36/bln) | **Lolos** (Region Indonesia) |
| **ALT 3: Managed Kubernetes** | **AWS EKS** (Control plane + 1 worker node `t3.small`, `ap-southeast-3` Jakarta) / Padanan: **GCP GKE** (`asia-southeast2` Jakarta) | ±Rp1.650.000 ($103/bln) | **Lolos** (Region Indonesia) |
| **ALT 4: PaaS Luar Negeri (Pembanding)** | **AWS Elastic Beanstalk / Render** (Region Singapore `ap-southeast-1`) | ±Rp310.000 ($19/bln) | **GUGUR** (Melanggar PP 71/2019: di luar wilayah Indonesia) |

## 3. Kriteria dan bobot (total 100)

1. **Biaya (35):** Anggaran pemerintah desa sangat kecil sehingga efisiensi biaya operasional bulanan menjadi penentu utama keberlanjutan sistem.
2. **Keahlian Tim / Kemudahan Kelola (20):** Sistem hanya dioperasikan oleh 1 orang perangkat desa tanpa programmer tetap.
3. **Kepatuhan & Keamanan Data NIK/KK (20):** Menyimpan data kependudukan warga (NIK/KK) yang dilindungi UU PDP sehingga memerlukan isolasi jaringan dan enkripsi dasar.
4. **Skalabilitas Musiman (10):** Mampu dinaikkan kapasitasnya secara terjadwal saat masa pendaftaran sekolah dan penyaluran bansos.
5. **Waktu Rilis (10):** Aplikasi PHP + Docker yang sudah ada dapat segera dideploy tanpa penulisan ulang kode.
6. **Kontrol Infrastruktur (5):** Cukup kontrol dasar atas server dan pencadangan database harian.

**Bobot tertinggi — Biaya (35):** pemerintah desa memiliki anggaran operasional yang sangat kecil, sehingga biaya bulanan menjadi penentu utama apakah sistem dapat dioperasikan secara berkelanjutan.

## 4. Matriks keputusan (skor 1–5)

| Kriteria | Bobot | ALT 1 (VM / EC2) | ALT 2 (PaaS / Beanstalk) | ALT 3 (K8s / EKS) |
| :--- | :---: | :---: | :---: | :---: |
| Biaya | 35 | 5 | 4 | 1 |
| Keahlian Tim | 20 | 3 | 5 | 1 |
| Kepatuhan & Keamanan | 20 | 3 | 4 | 4 |
| Skalabilitas | 10 | 3 | 4 | 5 |
| Waktu Rilis | 10 | 4 | 5 | 2 |
| Kontrol | 5 | 5 | 3 | 4 |
| **Nilai total** | **100** | **3,90** | **4,25** | **2,25** |

*Rumus: Nilai total = SUMPRODUCT(bobot, skor) ÷ 100. ALT 4 tidak diberi skor karena GUGUR pada syarat wajib region Indonesia.*

**Alasan skor:**

- **Biaya (35):** ALT 1 mendapat 5 karena paling hemat (±Rp360 rb/bln); ALT 2 mendapat 4 karena masih terjangkau (±Rp580 rb/bln) sudah termasuk database terkelola; ALT 3 mendapat 1 karena biaya *control plane* EKS melampaui anggaran desa.
- **Keahlian Tim (20):** ALT 2 mendapat 5 karena *patching* OS dan *deployment* kontainer terotomatisasi bagi 1 operator desa; ALT 1 mendapat 3 karena perlu perawatan OS Linux manual; ALT 3 mendapat 1 karena terlalu rumit tanpa tim DevOps.
- **Kepatuhan & Keamanan (20):** ALT 2 dan ALT 3 mendapat 4 karena enkripsi *at-rest*, TLS otomatis, dan *automated backup* bawaan; ALT 1 mendapat 3 karena pengaturan *firewall* dan enkripsi harus manual.
- **Skalabilitas (10):** ALT 3 mendapat 5 karena orkestrasi klaster penuh; ALT 2 mendapat 4 karena mendukung *auto-scaling* maupun penambahan jadwal saat bansos/PPDB; ALT 1 mendapat 3 karena *vertical scaling* memerlukan *downtime* singkat.
- **Waktu Rilis (10):** ALT 2 mendapat 5 karena langsung menjalankan *image* Docker P7; ALT 1 mendapat 4 karena perlu instalasi Docker manual; ALT 3 mendapat 2 karena perlu konfigurasi klaster dan *ingress* kompleks.
- **Kontrol (5):** ALT 1 mendapat 5 karena akses penuh ke OS; ALT 3 mendapat 4 karena kontrol penuh atas manifest klaster; ALT 2 mendapat 3 karena akses lapisan OS dibatasi oleh platform PaaS.

## 5. Uji kepekaan

- **Skenario 1 — Bobot Biaya dinaikkan +10 poin (35 → 45), Keahlian Tim dikurangi -10 poin (20 → 10):**
  - ALT 1 (VM / EC2) = **4,10**
  - ALT 2 (PaaS / Beanstalk) = **4,15**
  - **Hasil:** Pemenang **tetap ALT 2 (PaaS)** dengan selisih menyempit menjadi **0,05**.
- **Skenario 2 — Kapan pemenang berganti?**
  - Pemenang baru berganti ke ALT 1 apabila bobot Biaya dinaikkan **+12 poin** (menjadi 47, dengan Keahlian Tim turun menjadi 8), memberi skor ALT 1 = **4,14** dan ALT 2 = **4,13**. Keputusan memilih PaaS cukup sensitif terhadap anggaran sehingga efisiensi biaya bulanan wajib dipantau berkala.

## 6. Keputusan

- **Alternatif terpilih:** **ALT 2 — PaaS berbasis container (AWS Elastic Beanstalk + Amazon RDS PostgreSQL)**, karena (1) meniadakan beban pemeliharaan OS bagi 1 operator desa non-programmer, (2) langsung memakai paket Docker P7 untuk rilis cepat, dan (3) menyediakan pencadangan otomatis serta enkripsi bawaan untuk data NIK/KK warga.
- **Model deployment:** **Public Cloud** dengan isolasi jaringan privat (VPC) dan pendaftaran sebagai PSE Lingkup Publik.
- **Provider & region:** **Amazon Web Services (AWS) — Asia Pacific (Jakarta)**, kode region: **`ap-southeast-3`** (memenuhi PP 71/2019 Pasal 20 bahwa sistem dan data instansi pemerintah dikelola, diproses, dan disimpan di Indonesia).
- **Risiko vendor lock-in & exit plan:** Ketergantungan pada konfigurasi *environment* Elastic Beanstalk dan RDS. *Exit plan*: aplikasi dikemas dalam `Dockerfile` standar sehingga dapat dipindahkan ke VPS Docker lokal atau penyedia cloud Indonesia lain kapan saja, dan database diekspor memakai `pg_dump`.
- **Ditinjau ulang bila:** (1) Jumlah warga aktif atau permohonan surat meningkat > 5× lipat, (2) anggaran desa turun drastis sehingga biaya harus ditekan ke VPS tunggal, atau (3) pemerintah kabupaten menyediakan pusat data terpusat untuk seluruh desa.
