# Rekap Nilai & Analisis Butir

Aplikasi untuk guru: memasukkan butir soal dan kunci, mengisi jawaban siswa, lalu langsung mendapat nilai, status tuntas/remedial, dan analisis tiap butir soal (tingkat kesulitan dan daya beda).

Seluruh aplikasi ada di satu file `index.html`. Tidak perlu instalasi: cukup buka di peramban (Chrome, Edge, Safari, dll.), di laptop maupun HP.

## Jenis soal

Pilihan ganda (PG), PG kompleks, Benar/Salah, Menjodohkan, Isian, dan Uraian. PG, PG kompleks, dan Benar/Salah dinilai otomatis dari kunci. Isian, Uraian, dan Menjodohkan diisi poinnya oleh guru.

## Alur pemakaian

1. **Soal & Kunci**: isi kelas, mata pelajaran, tanggal, dan KKTP. Buat butir soal, lalu isi kuncinya (klik atau tempel sekaligus).
2. **Jawaban**: tempel daftar nama dari Excel, lalu isi jawaban dengan tombol angka (1 = A, 2 = B, …) atau tempel satu blok dari Excel/Sheets.
3. **Hasil**: nilai, peringkat (nilai sama mendapat peringkat sama), rata-rata, sebaran, dan daftar siswa yang perlu remedial. Bisa disalin ke Excel/Sheets atau diunduh sebagai CSV.
4. **Analisis**: tingkat kesulitan (rata-rata skor ÷ poin maksimum) dan daya beda (kelompok atas dan bawah masing-masing sekitar 27%, butuh minimal 4 siswa), beserta saran tindak lanjut.
5. **Cadangan**: unduh atau salin cadangan `.json`, dan pulihkan di perangkat lain.

## Penyimpanan data

Data tersimpan di peramban perangkat itu saja (localStorage) dan tidak dikirim ke server. Membersihkan data peramban akan menghapusnya, jadi rutin unduh cadangan.

## Pengaturan versi (bagian atas skrip di `index.html`)

| Pengaturan | Arti |
|---|---|
| `MODE` | `'login'` = perlu email pembelian; `'gratis'` = tanpa login, maksimal `BATAS_SISWA_GRATIS` siswa |
| `URL_SCRIPT` | Alamat Google Apps Script untuk cek email pembelian |
| `PRODUK` | Nama produk yang dikirim saat login. Harus sama dengan isi kolom **Produk** di sheet pembeli |
| `BATAS_SISWA_GRATIS` | Batas siswa di versi gratis (versi login: 500) |
| `LYNK_URL` | Tautan halaman produk Lynk.id yang ditampilkan di versi gratis (boleh kosong) |

## Login

Saat masuk, aplikasi memanggil `URL_SCRIPT?aksi=cek&produk=<PRODUK>&email=<email>`. Apps Script mencari email itu di sheet pembeli dan memastikan kolom Produk memuat nama `PRODUK`, sehingga email hanya bisa masuk ke aplikasi yang dibeli. Script yang sama dipakai juga oleh katrol-nilai dan olah-nilai-siswa (lihat `apps-script-cek-per-aplikasi.gs` di repo olah-nilai-siswa).

Setelah berhasil masuk sekali, aplikasi tetap bisa dipakai tanpa internet. Status pembelian dicek ulang di latar belakang paling cepat setiap 6 jam saat ada internet.
