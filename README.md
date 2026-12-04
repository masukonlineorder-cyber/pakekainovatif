# 🎓 PAK EKA INOVATIF — SiKelas SD

**Aplikasi Web Administrasi Kelas Sekolah Dasar (Kurikulum Merdeka)**  
Dirancang untuk memudahkan pengelolaan data kelas secara terpadu, ringan, dan dapat dikolaborasikan melalui **GitHub** serta **Google Drive**.

🌐 **Akses Aplikasi Web (GitHub Pages):**  
👉 [https://masukonlineorder-cyber.github.io/pakekainovatif/](https://masukonlineorder-cyber.github.io/pakekainovatif/)

---

## ✨ Fitur Utama Aplikasi

| Modul | Fungsi & Kegunaan |
| :--- | :--- |
| **📊 Dashboard Kelas** | Ringkasan kapasitas kelas (**maksimal 32 murid**), persentase kehadiran harian, rata-rata nilai akhir, saldo tabungan, dan status pelunasan buku. |
| **👨‍🎓 Biodata Murid Lengkap** | Pengelolaan biodata lengkap (identitas diri, data orang tua, kontak WhatsApp, data kesehatan) yang terhubung dengan **foto anak dari Google Drive**. |
| **📅 Presensi Harian** | Pencatatan kehadiran harian (**Hadir, Sakit, Izin, Alpa**), tombol *Hadirkan Semua*, serta rekap persentase per bulan maupun semester. |
| **📝 Penilaian Lengkap** | Input **Nilai Harian (PH 1–3)**, **Nilai Alim (ASLM)**, **Nilai PSAS**, serta kalkulasi otomatis **Nilai Akhir** sesuai bobot dan status **KKTP**. |
| **📒 Catatan Kejadian Anak** | Jurnal perkembangan siswa (prestasi, pembinaan, kesehatan, komunikasi wali murid) lengkap dengan tindak lanjut. |
| **💰 Keuangan Murid** | Pencatatan mutasi **Tabungan Anak** (setor/tarik) dan rincian cicilan/pelunasan **Pembayaran Buku**. |
| **🔄 Kolaborasi GitHub & Ekspor** | Sinkronisasi data kelas (`data/sikelas-data.json`) langsung ke repositori GitHub (*Push/Pull*) serta ekspor laporan ke **CSV/Excel**. |

---

## 🚀 Cara Menggunakan & Kolaborasi di GitHub

1. **Buka Aplikasi Web:** Kunjungi tautan GitHub Pages di atas melalui browser HP, tablet, atau laptop.
2. **Atur Identitas Kelas:** Masuk ke menu **Dashboard / Pengaturan** untuk mengisi nama sekolah, kelas, tahun ajaran, dan wali kelas.
3. **Hubungkan Sinkronisasi GitHub:**
   - Buka tab **Kolaborasi GitHub** di dalam aplikasi.
   - Isi **Owner**: `masukonlineorder-cyber`, **Repository**: `pakekainovatif`, **Branch**: `main`, dan **Path Data**: `data/sikelas-data.json`.
   - Masukkan **GitHub Personal Access Token (PAT)** Anda (token tersimpan aman hanya di browser perangkat lokal).
   - Gunakan tombol **Push ke GitHub** untuk menyimpan perubahan data kelas, dan **Pull dari GitHub** saat membuka dari perangkat lain.
4. **Integrasi Foto Google Drive:** Unggah foto murid ke folder Google Drive Anda, atur akses berbagi ke *"Siapa saja yang memiliki link"*, lalu tempel tautannya pada formulir biodata murid.

---

## 📂 Struktur File Repositori

- `index.html` — File utama aplikasi web **SiKelas SD — PAK EKA INOVATIF** (Single-File App).
- `README.md` — Dokumentasi dan panduan penggunaan repositori.
- `data/sikelas-data.json` — Penyimpanan data kelas hasil sinkronisasi dari aplikasi (otomatis dibuat saat *Push*).

---

*Dikembangkan untuk mendukung administrasi kelas yang tertib, digital, dan kolaboratif — **PAK EKA INOVATIF**.*
