# Bayt Al-Quran Online

Portal dan dasbor operasional kelas ngaji, tahsin, serta tahfidz online untuk **Bayt Al-Quran Online** — dirancang ringan, responsif di HP maupun desktop, dan dapat langsung dijalankan melalui **GitHub Pages** tanpa instalasi server tambahan.

## 🌐 Tautan Halaman (GitHub Pages)
- **Halaman Utama (Portal):** `https://sfadilahkhoirunniah-collab.github.io/bayt-alquran-online/`
- **Dasbor Tahfidz & Sertifikat:** `https://sfadilahkhoirunniah-collab.github.io/bayt-alquran-online/tahfidz.html`

> *Catatan: Pastikan GitHub Pages diaktifkan melalui **Settings → Pages → Branch: `main` (`/(root)`)**.*

---

## ✨ Fitur Utama

### 1. Halaman Utama (`index.html`)
- Pengenalan program: **Kelas Tahfidz Regular 30 Juz**, **Tahsin & Tajwid**, serta **Tahfidz & Murojaah**.
- Pilihan format pembelajaran: **Kelas Privat (1-on-1)** dan **Kelas Kelompok Halaqah**.
- Ringkasan ketentuan operasional kelas (koordinasi jadwal di grup, pengingat 30 menit sebelum kelas, izin minimal 60 menit sebelumnya, dan batas evaluasi harian maksimal 5 halaman per sesi).
- Navigasi langsung menuju dasbor operasional (`tahfidz.html`).

### 2. Dasbor Tahfidz & Sertifikat (`tahfidz.html`)
- **Beranda:** Ringkasan jumlah santri aktif, halaqah, dan progres kelengkapan sertifikat.
- **Profil Lembaga:** Pengaturan nama lembaga, nama Arab (opsional), yayasan, ID program, kota, dan kontak.
- **Tahun & Semester:** Pengaturan periode ajaran aktif yang otomatis tampil pada sertifikat.
- **Ustadz/Ustadzah:** Pendataan nama dan spesialisasi pengajar.
- **Kelas & Halaqah:** Pendataan santri, halaqah, target/capaian hafalan atau jilid, serta predikat.
- **Komponen Penilaian:** Pengaturan aspek penilaian dan bobot persentase.
- **Isi Setoran & Nilai:** Input nilai hafalan, tahsin, rata-rata otomatis, dan catatan perkembangan.
- **Kenaikan Juz:** Kontrol status kesiapan penerbitan sertifikat santri.
- **Cetak Sertifikat & PDF:** Pratinjau sertifikat siap cetak / simpan sebagai PDF serta ekspor rekap CSV.
- **Cadangan Data:** Ekspor dan pemulihan data dalam format JSON (karena penyimpanan default menggunakan `localStorage` browser).

---

## 📁 Struktur Repositori

```text
bayt-alquran-online/
├── index.html          # Halaman utama / portal informasi & aturan kelas
├── tahfidz.html        # Dasbor operasional tahfidz, nilai, & cetak sertifikat PDF
├── assets/
│   └── logo-bayt.png   # Logo resmi lembaga (opsional)
├── data/
│   └── template-backup.json  # Contoh cadangan data awal (opsional)
└── README.md           # Dokumentasi repositori
