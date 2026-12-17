# 0003 Menempatkan seluruh infrastruktur cloud di region Jakarta (ap-southeast-3)

Status: Diusulkan | Tanggal: 2026-12-15

## Konteks

Sistem Informasi Desa merupakan penyelenggara sistem elektronik (PSE) lingkup publik milik instansi pemerintah yang memproses data kependudukan (NIK/KK) warga Indonesia. Sesuai PP 71/2019 Pasal 20, instansi pemerintah wajib mengelola, memproses, dan menyimpan data elektronik di wilayah Indonesia.

## Keputusan

Kami menetapkan **AWS Region Asia Pacific (Jakarta) dengan kode `ap-southeast-3`** sebagai lokasi deployment seluruh layanan sistem.

## Alternatif yang ditolak

- **AWS Region Singapore (`ap-southeast-1`) atau region luar negeri lainnya (GUGUR):** Ditolak secara mutlak pada tahap cek regulasi karena melanggar kewajiban residensi data instansi pemerintah dalam negeri menurut PP 71/2019.

## Konsekuensi

- (+) Memenuhi syarat kepatuhan hukum nasional (PP 71/2019 dan UU PDP) serta memberikan waktu tempuh jaringan (latency) yang singkat bagi warga dan kantor desa di Indonesia.
- (-) Tarif layanan di region Jakarta sedikit lebih tinggi dibanding region Singapura.
- (*) **Catatan lingkungan latihan:** Selama pengerjaan Tugas Besar (P9–P15), aplikasi dijalankan secara lokal di laptop menggunakan Docker/kind dengan data fiktif dan tidak menggunakan data NIK/KK warga sungguhan.
