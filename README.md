# PANTAU BALITA

Aplikasi sederhana untuk mencatat dan memantau data balita per RW, dibuat dengan **Google AppSheet** (tanpa kode) dan **Google Sheets** sebagai database.

Proyek ini dibuat untuk tugas kuliah Program Studi Bisnis Digital.

> **Catatan:** Repositori ini berisi dokumentasi proyek, bukan kode program. Aplikasinya berjalan di Google AppSheet, dan aksesnya dibatasi karena berisi data kesehatan balita.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Tampilan aplikasi](#tampilan-aplikasi)
- [Teknologi](#teknologi)
- [Struktur database](#struktur-database)
- [Struktur halaman](#struktur-halaman)
- [Rumus yang digunakan](#rumus-yang-digunakan)
- [Cara membuat ulang aplikasi](#cara-membuat-ulang-aplikasi)
- [Pengujian](#pengujian)
- [Keterbatasan](#keterbatasan)
- [Rencana pengembangan](#rencana-pengembangan)
- [Privasi data](#privasi-data)

## Latar belakang

Data balita awalnya tersimpan dalam satu lembar Google Sheets. Bentuk ini menyulitkan petugas untuk mencari data satu balita, melihat balita yang perlu dipantau, dan membuat ringkasan per RW.

PANTAU BALITA menampilkan data tersebut dalam aplikasi yang mudah digunakan di ponsel maupun laptop. Pengguna sasarannya adalah **kader atau petugas** yang mengelola data balita di beberapa RW.

## Fitur

- **Beranda:** total balita dan grafik jumlah balita per status gizi
- **Data Balita:** daftar balita yang dikelompokkan per RW, lengkap dengan halaman detail
- **Tambah, edit, dan hapus data:** melalui formulir, dengan konfirmasi sebelum menghapus
- **Perlu Dipantau:** daftar balita yang status gizinya bukan "Gizi baik"
- **Laporan:** grafik balita yang perlu dipantau per RW dan tabel rekap
- **Pencarian dan filter:** misalnya berdasarkan RW dan status gizi
- **Warna status:** setiap status gizi memiliki warna berbeda agar mudah dikenali

Aplikasi ini **tidak menghitung atau mendiagnosis** status gizi. Status diisi oleh petugas, sedangkan aplikasi hanya mencatat dan menampilkannya.

## Tampilan aplikasi

| Beranda | Laporan | Formulir |
|---|---|---|
| ![Halaman Beranda](screenshots/beranda.png) | ![Halaman Laporan](screenshots/laporan.png) | ![Formulir tambah data](screenshots/formulir.png) |

## Teknologi

| Kebutuhan | Alat |
|---|---|
| Aplikasi | Google AppSheet |
| Database | Google Sheets |
| Desain antarmuka | Figma |

Proyek ini tidak menggunakan bahasa pemrograman, API eksternal, maupun Google Apps Script.

## Struktur database

Aplikasi menggunakan satu tabel bernama `DATA TPK`. Setiap baris mewakili satu balita.

| Kolom | Tipe data | Keterangan |
|---|---|---|
| `No.` | Number | Terisi otomatis |
| `Kode Balita` | Text | **Key** (penanda unik) dan **Label** |
| `RW` | Enum | RW 1 sampai RW 11, wajib diisi |
| `Umur` | Text | Contoh: `2 th 5 bulan`, wajib diisi |
| `BB (Berat Badan)` | Decimal | Dalam kilogram, wajib diisi |
| `TB (Tinggi Badan)` | Decimal | Dalam sentimeter, wajib diisi |
| `Pekerjaan Ayah` | Enum | Pilihan tunggal |
| `Usia Orang Tua` | Number | Dalam tahun |
| `Pendidikan Orang Tua` | Enum | Pilihan tunggal |
| `Faktor Risiko` | EnumList | Bisa lebih dari satu pilihan |
| `Status Gizi` | Enum | 4 pilihan, wajib diisi |
| `Tanggal Periksa` | Date | Otomatis terisi tanggal hari ini, wajib diisi |

**Pilihan Status Gizi**

- Gizi baik
- Berisiko stunting
- Gizi kurang, perlu pemantauan
- Stunting, perlu penanganan

**Pilihan Faktor Risiko**

- Tidak ada faktor risiko signifikan
- BBLR (Berat Badan Lahir Rendah)
- ASI tidak eksklusif
- Riwayat penyakit infeksi berulang
- Sanitasi dan air bersih kurang memadai
- Kelainan jantung bawaan (dilaporkan sebagai penyebab utama BB di bawah rata-rata)

## Struktur halaman

| Halaman | Sumber data | Jenis view | Fungsi |
|---|---|---|---|
| Beranda | Gabungan view | Dashboard | Ringkasan utama |
| Data Balita | `DATA TPK` | Deck | Daftar balita per RW |
| Perlu Dipantau | Slice `Perlu Dipantau` | Deck | Daftar balita per status gizi |
| Laporan | Gabungan view | Dashboard | Grafik per RW dan tabel rekap |
| Detail | `DATA TPK` | Detail | Informasi lengkap satu balita |
| Formulir | `DATA TPK` | Form | Menambah dan mengedit data |

*Slice* adalah saringan yang menampilkan sebagian data tanpa mengubah data aslinya.

## Rumus yang digunakan

**Nomor otomatis** (Initial value kolom `No.`)

```
MAX(DATA TPK[No.]) + 1
```

**Tanggal hari ini** (Initial value kolom `Tanggal Periksa`)

```
TODAY()
```

**Saringan balita yang perlu dipantau** (Row filter condition pada slice)

```
[Status Gizi] <> "Gizi baik"
```

**Total balita** (Display name grafik di Beranda)

```
"Total balita: " & COUNT(DATA TPK[Kode Balita])
```

**Warna status** (contoh kondisi pada Format Rules)

```
[Status Gizi] = "Stunting, perlu penanganan"
```

## Cara membuat ulang aplikasi

1. Buat Google Sheets baru, lalu impor `contoh data.csv` lewat **File > Import**.
2. Pastikan lokal spreadsheet adalah **Indonesia** (**File > Settings**), karena angka desimal pada file contoh memakai koma.
3. Ganti nama sheet menjadi `DATA TPK`.
4. Buka [AppSheet](https://www.appsheet.com), lalu pilih **Create > App > Start with existing data** dan pilih spreadsheet tersebut.
5. Atur tipe data, Key, dan Label sesuai bagian [Struktur database](#struktur-database).
6. Buat slice `Perlu Dipantau` dengan rumus di atas.
7. Buat view sesuai bagian [Struktur halaman](#struktur-halaman).
8. Tambahkan aturan warna di **App > Format Rules**.

## Pengujian

Pengujian dilakukan secara manual oleh pembuat aplikasi, menggunakan satu data percobaan yang kemudian dihapus.

| No. | Yang diuji | Hasil |
|---|---|---|
| 1 | Filter menampilkan jumlah data yang benar | Berhasil |
| 2 | Formulir kosong ditolak | Berhasil |
| 3 | Kode Balita ganda ditolak | Berhasil |
| 4 | Data baru tersimpan ke Google Sheets | Berhasil |
| 5 | Perubahan data tersimpan ke Google Sheets | Berhasil |
| 6 | Konfirmasi muncul sebelum data dihapus | Berhasil |
| 7 | Total balita diperbarui setelah data dihapus | Berhasil |
| 8 | Navigasi antarhalaman berjalan | Berhasil |
| 9 | Aplikasi dapat dibuka di ponsel | Berhasil |

## Keterbatasan

- Setiap balita hanya memiliki satu catatan pemeriksaan, sehingga riwayat dan grafik pertumbuhan belum tersedia.
- Umur ditulis sebagai teks dan tidak bertambah otomatis, karena data sumber tidak memuat tanggal lahir.
- Beberapa nilai tinggi badan pada data sumber masih perlu diverifikasi.
- Tampilan tidak sama persis dengan desain Figma karena pengaturan antarmuka AppSheet terbatas.
- Aplikasi masih berstatus prototipe.

## Rencana pengembangan

- Menambahkan tabel pemeriksaan agar riwayat setiap balita tersimpan
- Menambahkan tanggal lahir agar umur dihitung otomatis
- Menambahkan grafik pertumbuhan per balita
- Menambahkan jadwal posyandu

## Privasi data

Data asli **tidak disertakan** dalam repositori ini. File `contoh-data.csv` seluruhnya berisi **data buatan** untuk keperluan demonstrasi. Isinya tidak menggambarkan balita atau keluarga mana pun, dan tidak boleh dijadikan acuan kesehatan.

## Pembuat

**Rahmat Hadi Saputra**, mahasiswa Bisnis Digital 2023

