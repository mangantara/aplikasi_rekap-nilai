# Koreksi Ujian & Rekap Nilai

Aplikasi untuk guru: memasukkan butir soal dan kunci, mengisi jawaban siswa, lalu langsung mendapat nilai, status tuntas/remedial, dan analisis tiap butir soal (tingkat kesulitan dan daya beda).

Seluruh aplikasi ada di satu file `index.html`. Tidak perlu instalasi: cukup buka di peramban (Chrome, Edge, Safari, dll.), di laptop maupun HP.

## Jenis soal

Pilihan ganda (PG), PG kompleks, Benar/Salah, Menjodohkan, Isian, dan Uraian. PG, PG kompleks, dan Benar/Salah dinilai otomatis dari kunci. Isian, Uraian, dan Menjodohkan diisi poinnya oleh guru.

## Alur pemakaian

1. **Soal & Kunci**: isi kelas, mata pelajaran, tanggal, dan KKTP. Buat butir soal, lalu isi kuncinya (klik atau tempel sekaligus).
2. **Jawaban**: tempel daftar nama dari Excel, lalu isi jawaban dengan tombol angka (1 = A, 2 = B, …) atau tempel satu blok dari Excel/Sheets.
   - **Kunci cepat**: kunci juga bisa diisi di baris *Kunci* tabel ini. Klik kotak kunci butir 1, tekan tombol yang sama (1 = A, …; untuk B/S tombol 1 = Benar, 2 = Salah), kursor pindah sendiri. PG kompleks (kunci maupun jawaban siswa): pilih semua huruf lalu tekan Enter/Spasi, karena siswa bisa memilih lebih banyak dari kunci. Panah bawah turun ke siswa pertama, panah atas dari siswa pertama naik ke baris kunci.
   - **Jeda tiap siswa**: setelah butir terakhir seorang siswa diisi, kursor berhenti dulu dan menampilkan total skor, nilai, serta nomor yang salah, sebagian, kosong, dan benar, supaya guru sempat menulis nilai di lembar jawaban. Tekan Lanjut, Enter, atau Spasi untuk ke siswa berikutnya. Bisa dimatikan dengan tombol *Jeda tiap siswa*.
   - **Suara benar/salah**: tiap jawaban PG, PG kompleks, dan B/S yang diisi berbunyi: nada naik = benar, nada tengah = benar sebagian, nada rendah = salah. Bisa dimatikan dengan tombol *Suara*.
3. **Hasil**: nilai, peringkat (nilai sama mendapat peringkat sama), rata-rata, sebaran, dan daftar siswa yang perlu remedial. Bisa disalin ke Excel/Sheets atau diunduh sebagai CSV.
   - **Unduh Excel**: satu berkas `.xlsx` berisi sheet *Rekap*, sheet *Per butir* (tanda ✓ ½ ✗ per nomor untuk semua siswa), dan satu sheet per siswa (jawaban, kunci, skor, dan keterangan benar/salah tiap nomor).
   - **Cetak / PDF kartu hasil**: kartu per siswa berisi nilai dan tanda benar/salah per nomor, 1 sampai 8 kartu per lembar A4 (otomatis disarankan sesuai jumlah butir) agar hemat kertas. Untuk PDF, pilih *Simpan sebagai PDF* di jendela cetak.
4. **Analisis**: tingkat kesulitan (rata-rata skor ÷ poin maksimum) dan daya beda (kelompok atas dan bawah masing-masing sekitar 27%, butuh minimal 4 siswa), beserta saran tindak lanjut.
5. **Cadangan**: unduh atau salin cadangan `.json`, dan pulihkan di perangkat lain.

## Impor dari ZipGrade

Tombol **📥 Impor Excel (ZipGrade)** (tab Soal & Kunci dan Jawaban) membaca ekspor ZipGrade "full" (`.xlsx` atau `.csv`, kolom `StudentID`, `Stu1`, `PriKey1`, `Points1`, `Mark1`, …). Berkas dibaca di peramban, tidak diunggah ke mana pun.

- Kunci diambil dari `PriKey`. Jenis ditebak: satu huruf = PG, beberapa huruf = PG kompleks, kunci B/S = Benar/Salah. Jenis dan poin maks bisa dibetulkan di pratinjau.
- Poin maks PG kompleks = jumlah huruf kunci; skor = pilihan benar − pilihan salah, minimal 0, memilih semua opsi = 0, jawaban persis kunci = penuh. PG/B-S mengikuti poin ZipGrade (biasanya 1).
- Jawaban ganda di soal tunggal ditandai × dan dihitung salah.
- Siswa ditempatkan sesuai No. absen (`StudentID`) ke daftar nama yang sudah ada, atau daftar siswa diganti dengan isi berkas.
- Setelah impor, poin tiap butir tetap bisa diubah di Soal & Kunci dan nilai langsung dihitung ulang.

## Penyimpanan data

Data tersimpan di peramban perangkat itu saja (localStorage) dan tidak dikirim ke server. Membersihkan data peramban akan menghapusnya, jadi rutin unduh cadangan.

## Pengaturan versi (bagian atas skrip di `index.html`)

| Pengaturan | Arti |
|---|---|
| `MODE` | `'login'` = perlu email pembelian; `'gratis'` = tanpa login, maksimal `BATAS_SISWA_GRATIS` siswa |
| `URL_SCRIPT` | Alamat Google Apps Script untuk cek email pembelian |
| `PRODUK` | Nama produk yang dikirim saat login (`Koreksi Ujian & Rekap Nilai`). Kolom **Produk** di sheet pembeli harus memuat teks ini, misalnya `Aplikasi Koreksi Ujian & Rekap Nilai` |
| `PRODUK_LAMA` | Nama produk lama yang tetap diterima (`Aplikasi Rekap Nilai`), supaya pembeli lama tetap bisa masuk |
| `BATAS_SISWA_GRATIS` | Batas siswa di versi gratis (versi login: 500) |
| `LYNK_URL` | Tautan halaman produk Lynk.id yang ditampilkan di versi gratis (boleh kosong) |

## Login

Saat masuk, aplikasi memanggil `URL_SCRIPT?aksi=cek&produk=<PRODUK>&email=<email>`. Apps Script mencari email itu di sheet pembeli dan memastikan kolom Produk memuat nama `PRODUK`, sehingga email hanya bisa masuk ke aplikasi yang dibeli. Script yang sama dipakai juga oleh katrol-nilai dan olah-nilai-siswa (lihat `apps-script-cek-per-aplikasi.gs` di repo olah-nilai-siswa).

Setelah berhasil masuk sekali, aplikasi tetap bisa dipakai tanpa internet. Status pembelian dicek ulang di latar belakang paling cepat setiap 6 jam saat ada internet.
