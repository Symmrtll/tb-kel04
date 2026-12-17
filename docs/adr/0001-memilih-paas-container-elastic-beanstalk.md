# 0001 Memakai PaaS berbasis container di Public Cloud

Status: Diusulkan | Tanggal: 2026-12-15

## Konteks

Pemerintah desa melayani ±4.000 warga dengan ±30 permohonan surat per hari yang melonjak 10× saat pendaftaran sekolah dan bantuan sosial (20 RPS pada simulasi 1.000 pengguna, membutuhkan 2 vCPU dan 2 GB RAM). Anggaran desa sangat kecil dan pengelolaan harian hanya dilakukan oleh 1 orang operator desa yang bukan programmer.

## Keputusan

Kami memilih **PaaS berbasis container (AWS Elastic Beanstalk)** dengan model deployment **Public Cloud** terisolasi VPC.

## Alternatif yang ditolak

- **VM / IaaS — AWS EC2 (skor matriks: 3,90):** Ditolak karena meskipun biaya sewanya lebih murah, operator desa harus mengelola pembaruan keamanan sistem operasi, konfigurasi firewall, dan skrip cadangan secara manual tanpa staf IT.
- **Managed Kubernetes — AWS EKS (skor matriks: 2,25):** Ditolak karena biaya control plane dan kompleksitas orkestrasi klaster jauh melampaui anggaran maupun kebutuhan beban kerja desa.

## Konsekuensi

- (+) Pembaruan sistem operasi dan deployment image Docker berjalan otomatis sehingga aman dikelola oleh 1 operator non-programmer.
- (+) Kapasitas dapat dinaikkan secara terjadwal menjelang periode pendaftaran sekolah dan penyaluran bansos.
- (-) Biaya bulanan (±Rp580.000) sedikit lebih tinggi dibanding VM tunggal, dan hasil uji kepekaan menunjukkan keunggulan skor akan menipis (selisih 0,05) jika bobot biaya dinaikkan +10 poin; keputusan ini perlu ditinjau bila anggaran berubah drastis.
