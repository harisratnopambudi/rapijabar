# 📻 RAPI Jabar — Alokasi Frekuensi Jawa Barat 2019

<div align="center">

![RAPI Jabar](https://img.shields.io/badge/RAPI-Daerah%2010%20Jawa%20Barat-00c8ff?style=for-the-badge&logo=radio&logoColor=white)
![Status](https://img.shields.io/badge/Status-Aktif-39ff14?style=for-the-badge)
![Frekuensi](https://img.shields.io/badge/VHF-142.000–143.600%20MHz-ff6b35?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**Website interaktif untuk mencari alokasi frekuensi RAPI Daerah 10 Provinsi Jawa Barat berdasarkan SK Rakerdasus 21 April 2019.**

🌐 **Live Demo → [harisratnopambudi.github.io/rapijabar](https://harisratnopambudi.github.io/rapijabar/)**

</div>

---

## 📋 Tentang Proyek

Website ini memudahkan anggota dan masyarakat umum untuk mencari **alokasi frekuensi RPU dan frekuensi koordinasi** tingkat Daerah, Wilayah, dan Lokal RAPI Daerah 10 Jawa Barat secara cepat dan mudah — tanpa harus membaca dokumen panjang.

Data bersumber dari **Surat Ketetapan Nomor: 04.09.RAKREDASUS.10.0419** yang ditetapkan pada **21 April 2019** di Bandung oleh Rapat Kerja Daerah Khusus RAPI Daerah 10 Provinsi Jawa Barat.

---

## ✨ Fitur

| Fitur | Keterangan |
|---|---|
| 🔍 **Pencarian Wilayah** | Cari frekuensi berdasarkan nama kota/kabupaten, kode, atau frekuensi |
| 📡 **Detail Lokal** | Tampilkan semua lokal dalam suatu wilayah beserta callsign & frekuensinya |
| 📊 **Tabel Frekuensi** | Filter tabel frekuensi 142–143 MHz yang relevan per wilayah |
| 🗼 **Data RPU** | Info 4 lokasi RPU Daerah beserta TX/RX frekuensi |
| 📄 **Surat Ketetapan** | Tampilan lengkap isi SK Rakerdasus 2019 dalam modal |
| 👥 **Visitor Counter** | Counter pengunjung real-time (online, hari ini, total) |
| 🌙 **Dark Mode** | Tampilan gelap bertema radio/sinyal untuk kenyamanan mata |
| 📱 **Responsive** | Dapat diakses di desktop maupun mobile |

---

## 📡 Data yang Tersedia

- **27 Wilayah** RAPI se-Jawa Barat (Kode 01–31)
- **150+ Lokal** RAPI di seluruh Jawa Barat
- **81 alokasi frekuensi** pada pita 142.000 – 143.600 MHz
- **4 lokasi RPU** Daerah 10 Jawa Barat
- Frekuensi Nasional (143.000 & 143.500 MHz)
- Frekuensi RAPIDA Jawa Barat (142.900 MHz / JZ10ZZD)

### Wilayah yang Tersedia

| Kode | Wilayah | Frekuensi |
|:---:|---|:---:|
| W01 | Kota Tasikmalaya | 142.260 MHz |
| W05 | Kabupaten Bogor | 142.400 MHz |
| W06 | Kabupaten Sukabumi | 142.340 MHz |
| W07 | Kabupaten Cianjur | 143.140 MHz |
| W08 | Kabupaten Purwakarta | 143.120 MHz |
| W09 | Kabupaten Subang | 142.500 MHz |
| W10 | Kabupaten Karawang | 142.460 MHz |
| W11 | Kota Bekasi | 143.460 MHz |
| W12 | Kota Bandung | 142.700 MHz |
| W13 | Kabupaten Sumedang | 143.080 MHz |
| W14 | Kabupaten Garut | 143.060 MHz |
| W15 | Kabupaten Tasikmalaya | 142.940 MHz |
| W16 | Kabupaten Ciamis | 142.920 MHz |
| W17 | Kota Cirebon | 143.260 MHz |
| W18 | Kabupaten Kuningan | 143.420 MHz |
| W19 | Kabupaten Indramayu | 142.700 MHz |
| W20 | Kabupaten Majalengka | 142.540 MHz |
| W22 | Kabupaten Bandung | 142.640 MHz |
| W23 | Kota Cimahi | 142.860 MHz |
| W24 | Kota Depok | 142.380 MHz |
| W25 | Kota Bogor | 143.380 MHz |
| W26 | Kabupaten Cirebon | 143.380 MHz |
| W27 | Kota Banjar | 142.820 MHz |
| W28 | Kabupaten Bandung Barat | 143.100 MHz |
| W29 | Kabupaten Bekasi | 142.260 MHz |
| W30 | Kabupaten Pangandaran | 142.360 MHz |
| W31 | Kota Sukabumi | 143.420 MHz |

---

## 🚀 Deploy ke GitHub Pages

### Langkah-langkah:

1. **Fork atau clone** repository ini
   ```bash
   git clone https://github.com/harisratnopambudi/rapijabar.git
   cd rapijabar
   ```

2. **Pastikan file utama bernama `index.html`**
   ```bash
   # Jika masih bernama rapi-jabar-frekuensi.html, rename dulu:
   mv rapi-jabar-frekuensi.html index.html
   ```

3. **Push ke GitHub**
   ```bash
   git add .
   git commit -m "Initial commit - RAPI Jabar Frekuensi"
   git push origin main
   ```

4. **Aktifkan GitHub Pages**
   - Buka repo di GitHub
   - Klik **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `root`
   - Klik **Save**

5. Website live di: `https://harisratnopambudi.github.io/rapijabar/`

---

## 🛠️ Teknologi

- **HTML5** — Struktur halaman
- **CSS3** — Styling dengan custom properties & clip-path
- **Vanilla JavaScript** — Logika pencarian, filter, dan counter
- **Google Fonts** — Share Tech Mono, Barlow Condensed, Barlow
- **Persistent Storage API** — Visitor counter lintas sesi
- **JSON-LD Structured Data** — SEO optimization (FAQPage, Dataset, Organization)

---

## 🔍 SEO

Website ini dilengkapi optimasi SEO lengkap:

- ✅ Meta title & description teroptimasi
- ✅ Open Graph & Twitter Card
- ✅ JSON-LD Structured Data (WebSite, Organization, Dataset, FAQPage, BreadcrumbList)
- ✅ FAQ rich snippets untuk Google Search
- ✅ Canonical URL
- ✅ Hidden semantic content untuk crawler

---

## 📁 Struktur File

```
rapijabar/
├── index.html        # File utama (single-page app)
├── README.md         # Dokumentasi ini
└── og-image.jpg      # (opsional) Gambar untuk Open Graph/sosmed
```

---

## 📜 Dasar Hukum

- Undang-Undang Nomor 36 Tahun 1999 tentang Telekomunikasi
- Peraturan Pemerintah Nomor 52 Tahun 2000 tentang Penyelenggaraan Telekomunikasi
- Peraturan Menteri Kominfo Nomor 17 Tahun 2018 tentang Kegiatan Amatir Radio dan Komunikasi Radio Antar Penduduk
- **SK Rakerdasus RAPI Daerah 10 Nomor: 04.09.RAKREDASUS.10.0419 tanggal 21 April 2019**

---

## 🤝 Kontribusi

Jika menemukan data yang tidak sesuai atau ingin menambahkan data lokal baru, silakan:

1. Fork repository ini
2. Buat branch baru: `git checkout -b update/data-lokal-xxx`
3. Edit data di bagian `const data = { ... }` dalam `index.html`
4. Submit Pull Request dengan keterangan perubahan

---

## 📞 Kontak & Informasi

- **Organisasi**: RAPI Daerah 10 Provinsi Jawa Barat
- **Callsign Daerah**: JZ10ZZD — 142.900 MHz
- **Sumber Data**: [jz10qps.wordpress.com](https://jz10qps.wordpress.com/2019/09/15/alokasi-frekuensi-rpu-dan-lokasi-rpu-serta-alokasi-frekuensi-koordinasi-pada-tingkat-daerah-wilayah-dan-lokal-di-jawa-barat-2019/)

---

## 👨‍💻 Developer

<div align="center">

**Haris DevLab**

[![GitHub](https://img.shields.io/badge/GitHub-harisratnopambudi-181717?style=flat-square&logo=github)](https://github.com/harisratnopambudi)
[![Website](https://img.shields.io/badge/Website-harisdevlab.online-00c8ff?style=flat-square&logo=googlechrome&logoColor=white)](https://harisdevlab.online)

*"Membangun tools yang berguna untuk komunitas radio komunikasi Indonesia"*

</div>

---

## 📄 Lisensi

```
MIT License

Copyright (c) 2025 Haris DevLab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software.
```

---

<div align="center">

Made with ❤️ by **Haris DevLab** for the RAPI community of Jawa Barat

⭐ Kalau berguna, jangan lupa kasih **Star** di repo ini!

</div>
