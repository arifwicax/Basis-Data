# Kuis dan Latihan Minggu 1–2 — Pengantar dan Pemodelan Basis Data

**Mata kuliah:** Basis Data (SI2514010)
**Materi:** Pengantar Basis Data dan Pemodelan Basis Data
**Bentuk:** Pilihan ganda, benar atau salah, menjodohkan, isian, klasifikasi, esai/studi kasus, dan pembuatan ERD
**Jumlah soal:** 82 soal: 20 soal kuis utama + 62 latihan tambahan
**Skor maksimal kuis utama:** 100

**Sumber materi:** [Week 1 — Pengantar Basis Data](../Modul/Week%201%20-%20Pengantar%20Basis%20Data.md) dan [Week 2 — Pemodelan Basis Data](../Modul/Week%202%20-%20Pemodelan%20Basis%20Data.md).

## Petunjuk

1. Kerjakan seluruh soal sebelum melihat bagian kunci jawaban di akhir dokumen.
2. Untuk pilihan ganda, pilih satu jawaban yang paling tepat.
3. Untuk benar atau salah, tuliskan keputusan dan alasan singkat; koreksi pernyataan yang salah.
4. Untuk menjodohkan, isian, dan klasifikasi, ikuti instruksi masing-masing soal.
5. Untuk esai dan studi kasus, gunakan bahasa sendiri, sertakan alasan, dan nyatakan asumsi jika diperlukan.
6. Kuis utama nomor 1–20 bernilai 5 poin per jawaban benar (maksimal 100). Latihan L1–L62 digunakan untuk penguatan materi dan tidak masuk nilai kuis utama.
7. Pembahasan dibatasi pada materi Week 1–2; soal SQL hanya menguji fungsi dasar perintah yang telah diperkenalkan.

## Bagian I — Soal Kuis Utama

### 1

Manakah pernyataan yang paling tepat untuk membedakan data dan informasi?

A. Data selalu berupa angka, sedangkan informasi selalu berupa teks.
B. Data adalah fakta yang dicatat, sedangkan informasi adalah data yang telah diberi konteks atau diolah sehingga bermakna.
C. Data hanya disimpan dalam file, sedangkan informasi hanya disimpan dalam basis data.
D. Data digunakan oleh komputer, sedangkan informasi hanya digunakan oleh manusia.

### 2

Catatan `P001`, `Laptop Edu`, `7.500.000`, dan `8` menjadi informasi apabila ....

A. disimpan dalam empat file yang berbeda
B. diubah seluruhnya menjadi angka
C. diberi konteks bahwa P001 adalah Laptop Edu dengan harga Rp7.500.000 dan stok 8 unit
D. dicetak pada sebuah laporan

### 3

Basis data adalah ....

A. kumpulan aplikasi yang terpasang pada komputer
B. kumpulan file yang selalu berbentuk spreadsheet
C. kumpulan data yang saling berhubungan, disimpan secara terstruktur, dan dikelola agar mudah diakses serta dipelihara
D. perangkat keras untuk menyimpan cadangan data

### 4

Sebuah sistem dapat menemukan data mahasiswa dengan cepat, tetapi data yang ditampilkan salah. Berdasarkan konsep efektif dan efisien, sistem tersebut ....

A. efektif dan efisien
B. efektif, tetapi tidak efisien
C. efisien, tetapi tidak efektif
D. tidak efektif dan tidak efisien

### 5

Penggunaan file biasa paling sesuai untuk ....

A. sistem transaksi bank yang digunakan ribuan pengguna secara bersamaan
B. sistem akademik dengan banyak data yang saling berhubungan
C. dokumen pribadi atau konfigurasi sederhana
D. sistem rumah sakit yang memerlukan aturan akses terperinci

### 6

Bagian akademik dan keuangan menyimpan alamat mahasiswa dalam file masing-masing. Alamat hanya diperbarui oleh bagian akademik sehingga kedua file berisi alamat berbeda. Kondisi ini disebut ....

A. agregasi
B. inkonsistensi data
C. metadata
D. isolasi transaksi

### 7

Penyimpanan data mahasiswa yang sama secara berulang pada beberapa file disebut ....

A. redundansi
B. relasi
C. recovery
D. normalisasi

### 8

Dua kasir mengubah file stok yang sama pada waktu hampir bersamaan dan perubahan kasir pertama tertimpa. Kelemahan sistem file yang ditunjukkan adalah ....

A. struktur data tidak teratur
B. kesulitan akses bersamaan
C. keterbatasan media penyimpanan
D. kesalahan metadata

### 9

Database Management System (DBMS) adalah ....

A. diagram untuk menggambarkan hubungan antarentitas
B. perangkat lunak untuk membuat, mengakses, mengelola, dan memelihara basis data
C. kumpulan data mentah yang belum diolah
D. bahasa pemrograman untuk membuat situs web

### 10

Urutan hubungan komponen yang benar adalah ....

A. Pengguna → Basis Data → Aplikasi/SQL → DBMS → Media Penyimpanan
B. DBMS → Pengguna → Media Penyimpanan → Basis Data
C. Pengguna → Aplikasi/SQL → DBMS → Basis Data → Media Penyimpanan
D. Aplikasi/SQL → Pengguna → Basis Data → Media Penyimpanan → DBMS

### 11

Fitur DBMS yang paling langsung membantu mengembalikan data setelah terjadi kegagalan adalah ....

A. backup, log, dan recovery
B. nama file dan direktori
C. format teks dan gambar
D. salin dan pindah file

### 12

Manakah pasangan produk dan model data yang tepat?

A. PostgreSQL — relasional
B. MongoDB — relasional
C. Redis — document database
D. MySQL — key-value store

### 13

Pada tabel `mahasiswa`, kolom `nim` digunakan untuk membedakan setiap mahasiswa. Kolom tersebut merupakan ....

A. foreign key
B. metadata
C. primary key
D. record

### 14

Dalam tabel `mahasiswa`, kolom `kode_jurusan` mengacu pada data di tabel `jurusan`. Kolom `kode_jurusan` berfungsi sebagai ....

A. foreign key
B. primary key tabel mahasiswa
C. skema basis data
D. record mahasiswa

### 15

Pernyataan bahwa kolom `nama` bertipe `VARCHAR(100)` merupakan contoh ....

A. record
B. metadata
C. transaksi
D. redundansi

### 16

Kelompok yang seluruhnya berisi perintah Data Definition Language (DDL) adalah ....

A. `CREATE`, `ALTER`, dan `DROP`
B. `SELECT`, `INSERT`, dan `UPDATE`
C. `COMMIT`, `ROLLBACK`, dan `SELECT`
D. `INSERT`, `DELETE`, dan `TRUNCATE`

### 17

Perintah SQL yang digunakan untuk membaca data adalah ....

A. `SELECT`
B. `ALTER`
C. `COMMIT`
D. `DROP`

### 18

Perbedaan yang tepat antara `COMMIT` dan `ROLLBACK` adalah ....

A. `COMMIT` membuat tabel, sedangkan `ROLLBACK` menghapus tabel.
B. `COMMIT` membaca data, sedangkan `ROLLBACK` mengubah data.
C. `COMMIT` mengesahkan perubahan transaksi, sedangkan `ROLLBACK` membatalkan perubahan yang belum disahkan.
D. `COMMIT` dan `ROLLBACK` memiliki fungsi yang sama.

### 19

Dalam ERD sistem peminjaman kendaraan, `Kendaraan` paling tepat disebut ....

A. entitas
B. atribut
C. nilai data
D. perintah SQL

### 20

Mengapa penggunaan DBMS tidak otomatis menjamin kualitas sebuah sistem basis data?

A. Karena DBMS hanya dapat menyimpan data berbentuk angka.
B. Karena rancangan buruk, query tidak tepat, hak akses berlebihan, atau backup yang tidak diuji tetap dapat menimbulkan masalah.
C. Karena DBMS tidak mendukung akses oleh banyak pengguna.
D. Karena DBMS selalu menghasilkan data yang saling bertentangan.

## Bagian II — Soal Latihan Tambahan


Latihan L1–L62 mencakup materi pengantar dan pemodelan basis data. Latihan ini tidak termasuk dalam perhitungan nilai kuis utama.

### A. Pilihan Ganda

#### L1

Dalam notasi ERD Chen, simbol yang digunakan untuk merepresentasikan entitas adalah ....

A. elips
B. persegi panjang
C. belah ketupat
D. garis

#### L2

Relasi dalam ERD adalah ....

A. karakteristik yang menjelaskan entitas
B. hubungan yang terjadi antara dua atau lebih entitas
C. tipe data yang digunakan oleh atribut
D. aturan penamaan primary key

#### L3

Kardinalitas dalam ERD menunjukkan ....

A. jumlah atribut yang wajib dimiliki entitas
B. banyaknya instance suatu entitas yang dapat berhubungan dengan instance entitas lain
C. jumlah tabel yang terdapat dalam basis data
D. panjang maksimum nilai suatu atribut

#### L4

Manakah contoh relasi *one-to-many* yang tepat?

A. Satu mahasiswa memiliki satu NIM dan satu NIM dimiliki satu mahasiswa.
B. Satu dosen dapat mengajar banyak mata kuliah, sedangkan setiap mata kuliah pada kasus ini diajar oleh satu dosen.
C. Banyak mahasiswa mengikuti banyak mata kuliah.
D. Satu kelas menggunakan satu ruangan dan satu ruangan hanya digunakan satu kelas.

#### L5

Dalam notasi ERD Chen, atribut digambarkan menggunakan ....

A. persegi panjang
B. elips
C. belah ketupat
D. garis ganda

### B. Benar atau Salah

Tentukan apakah setiap pernyataan berikut **Benar** atau **Salah**, lalu tuliskan koreksi singkat jika pernyataannya salah.

#### L6

Atribut digunakan untuk menjelaskan karakteristik suatu entitas, misalnya `nama` dan `tanggal_lahir` pada entitas `Mahasiswa`.

#### L7

Primary key boleh memiliki nilai yang sama pada dua baris selama kedua baris tersebut mempunyai foreign key yang berbeda.

#### L8

Pada relasi *many-to-many* antara `Mahasiswa` dan `MataKuliah`, satu mahasiswa dapat mengambil banyak mata kuliah dan satu mata kuliah dapat diambil banyak mahasiswa.

### C. Menjodohkan

#### L9

Jodohkan istilah pada kolom kiri dengan contoh yang paling tepat pada kolom kanan. Setiap pilihan hanya digunakan satu kali.

| No. | Istilah      | Pilihan contoh                            |
| --: | ------------ | ----------------------------------------- |
|   1 | Entitas      | A. `nim` pada entitas `Mahasiswa`      |
|   2 | Atribut      | B. Mahasiswa mengambil MataKuliah         |
|   3 | Relasi       | C. `Mahasiswa`                           |
|   4 | Kardinalitas | D. Satu Jurusan memiliki banyak Mahasiswa |

### D. Isian Singkat

#### L10

Perhatikan dua tabel berikut.

```text
Jurusan(kode_jurusan, nama_jurusan)
Mahasiswa(nim, nama, kode_jurusan)
```

Tuliskan primary key pada masing-masing tabel dan foreign key yang membentuk hubungan antartabel.

### E. Uraian dan Studi Kasus

#### L11

Jelaskan perbedaan entitas dan atribut. Gunakan sistem perpustakaan untuk memberikan masing-masing satu contoh yang belum digunakan pada soal sebelumnya.

#### L12

Buat masing-masing satu contoh relasi *one-to-one*, *one-to-many*, dan *many-to-many*. Jelaskan alasan penentuan kardinalitas setiap contoh.

#### L13

Sebuah toko ingin menyimpan data pelanggan dan pesanan. Setiap pelanggan dapat membuat banyak pesanan, tetapi setiap pesanan hanya dibuat oleh satu pelanggan.

1. Tentukan entitas yang terlibat.
2. Tentukan kardinalitas relasinya.
3. Usulkan primary key untuk setiap entitas.
4. Tentukan lokasi foreign key dan jelaskan alasannya.

### F. Pilihan Ganda Lanjutan

#### L14

Tujuan utama pemodelan basis data sebelum tabel dan SQL dibuat adalah ....

A. memperbanyak atribut agar seluruh fakta dunia nyata disimpan
B. merepresentasikan data, hubungan, dan aturan bisnis secara terstruktur sesuai kebutuhan
C. menentukan warna tampilan aplikasi
D. menggantikan seluruh komunikasi dengan pengguna

#### L15

Mengapa model basis data disebut sebagai penyederhanaan dunia nyata?

A. Model hanya memuat objek dan informasi yang relevan dengan kebutuhan sistem.
B. Model selalu menghapus seluruh relasi antardata.
C. Model hanya boleh memiliki satu entitas.
D. Model tidak memerlukan aturan bisnis.

#### L16

Seorang analis membuat diagram berisi entitas dan hubungan utama tanpa menentukan tipe data atau DBMS. Diagram tersebut termasuk model ....

A. fisik
B. logis
C. konseptual
D. transaksi

#### L17

Rancangan yang telah memuat atribut lengkap, candidate key, primary key, foreign key, kardinalitas, dan normalisasi tetapi belum terikat pada DBMS tertentu termasuk model ....

A. konseptual
B. logis
C. fisik
D. semantik murni

#### L18

Manakah unsur yang paling khas terdapat pada model fisik?

A. objek bisnis dan hubungan umum
B. kebutuhan pengguna tanpa detail teknis
C. tipe data, panjang kolom, indeks, dan sintaks sesuai DBMS
D. daftar kata benda dari deskripsi masalah

#### L19

Pernyataan yang tepat mengenai entitas dan instance adalah ....

A. `Mahasiswa` adalah instance, sedangkan Ayu dengan NIM 1025001 adalah jenis entitas.
B. Entitas dan instance selalu mempunyai arti yang sama.
C. `Mahasiswa` adalah jenis entitas, sedangkan Ayu dengan NIM 1025001 adalah salah satu instance-nya.
D. Instance hanya dapat berupa atribut key.

#### L20

Dalam sistem pengiriman, alamat perlu memiliki jenis alamat, penerima, koordinat, dan riwayat perubahan sendiri. Keputusan pemodelan yang paling tepat adalah ....

A. mengabaikan alamat karena bukan manusia
B. menyimpan seluruh informasi alamat sebagai satu nilai tanpa struktur
C. mempertimbangkan `Alamat` sebagai entitas karena memiliki data dan riwayat yang perlu dikelola
D. menjadikan `Alamat` sebagai nama relasi tanpa atribut

#### L21

Perbedaan yang tepat antara derajat relasi dan kardinalitas adalah ....

A. Derajat menghitung atribut, sedangkan kardinalitas menghitung tabel.
B. Derajat menunjukkan jumlah jenis entitas yang terlibat, sedangkan kardinalitas menunjukkan banyaknya instance yang dapat berhubungan.
C. Derajat hanya digunakan pada model fisik, sedangkan kardinalitas hanya digunakan pada SQL.
D. Keduanya merupakan istilah yang sama.

### G. Klasifikasi

#### L22

Klasifikasikan setiap contoh berikut sebagai atribut **simple**, **multivalue**, **composite**, atau **derivatif**.

1. `sks` yang tidak perlu dipecah lagi.
2. Beberapa `nomor_telepon` milik seorang mahasiswa.
3. `alamat` yang terdiri dari jalan, kota, provinsi, dan kode pos.
4. `umur` yang dihitung dari tanggal lahir.

#### L23

Klasifikasikan setiap relasi berikut berdasarkan derajatnya: **unary**, **binary**, atau **ternary**.

1. `MataKuliah memiliki_prasyarat MataKuliah`.
2. `Mahasiswa mengunjungi Perpustakaan`.
3. `Dokter memberikan Obat kepada Pasien`, ketika fakta bisnis bergantung pada kombinasi ketiganya.

#### L24

Jodohkan komponen notasi Chen berikut dengan simbolnya.

| No. | Komponen           | Pilihan simbol                             |
| --: | ------------------ | ------------------------------------------ |
|   1 | Relasi             | A. Elips ganda                             |
|   2 | Atribut key        | B. Belah ketupat                           |
|   3 | Atribut multivalue | C. Elips bergaris putus-putus              |
|   4 | Atribut derivatif  | D. Elips dengan nama atribut digarisbawahi |

### H. Analisis Pernyataan dan Isian

#### L25

Sebuah aturan bisnis menyatakan: “Seorang dosen **dapat** belum membimbing mahasiswa, sedangkan setiap mahasiswa **harus** memiliki tepat satu dosen pembimbing.” Tuliskan partisipasi minimum dan maksimum pada kedua sisi relasi.

#### L26

Susun langkah berikut menjadi urutan pembuatan ERD yang benar.

- validasi model dengan aturan bisnis;
- identifikasi relasi;
- lengkapi atribut non-key;
- identifikasi entitas;
- tentukan derajat, kardinalitas, dan partisipasi;
- tentukan atribut key.

#### L27

Jelaskan mengapa relasi dalam ERD perlu dibaca dalam dua arah. Gunakan contoh `Penerbit menerbitkan Buku` dalam jawaban.

#### L28

Apa yang dimaksud dengan *semantic data model*, dan mengapa aturan bisnis tertulis tetap diperlukan meskipun sudah ada diagram?

### I. Studi Kasus Terpadu

#### L29

Sebuah sekolah hendak menjadikan `warna_kesukaan` sebagai atribut wajib pada data KRS mahasiswa. Evaluasi keputusan tersebut berdasarkan prinsip model sebagai penyederhanaan dunia nyata.

#### L30

Sebuah toko menyimpan data berikut dalam satu file:

```text
kode_pelanggan, nama_pelanggan, id_pesanan, tanggal_pesanan,
kode_produk, nama_produk, jumlah, harga, nomor_telepon_1, nomor_telepon_2
```

Jawablah pertanyaan berikut.

1. Identifikasi sedikitnya tiga masalah pemodelan atau penyimpanan data.
2. Usulkan entitas utama dan satu entitas asosiatif yang diperlukan.
3. Tentukan contoh primary key dan foreign key.
4. Jelaskan cara menangani banyak nomor telepon pelanggan.
5. Sebutkan satu risiko sistem file yang mungkin muncul ketika data membesar dan satu manfaat DBMS yang menanganinya.

### J. Penguatan Materi Minggu 1

#### L31

Jodohkan perintah SQL berikut dengan fungsi utamanya.

| No. | Perintah     | Pilihan fungsi                                                |
| --: | ------------ | ------------------------------------------------------------- |
|   1 | `INSERT`   | A. Mengganti nama objek basis data                            |
|   2 | `UPDATE`   | B. Mengosongkan seluruh isi tabel tanpa menghapus strukturnya |
|   3 | `DELETE`   | C. Menambahkan baris data                                     |
|   4 | `TRUNCATE` | D. Mengubah data pada baris yang telah ada                    |
|   5 | `RENAME`   | E. Menghapus baris data                                       |

#### L32

Lengkapi istilah yang tepat: **tabel**, **record/baris**, atau **skema**.

1. Keseluruhan rancangan yang memuat tabel, atribut, key, dan hubungan disebut ....
2. Kumpulan data mengenai satu jenis objek, misalnya `Mahasiswa`, disebut ....
3. Data lengkap mengenai Ayu dengan NIM 1025001 pada tabel `Mahasiswa` merupakan satu ....

#### L33

Identifikasi kelemahan utama sistem file pada setiap kasus berikut.

1. File gaji dapat disalin oleh pegawai yang seharusnya hanya boleh melihat data kehadiran.
2. File penjualan memakai tanggal `DD-MM-YYYY`, sedangkan file gudang memakai `YYYY/MM/DD`, sehingga laporan gabungan sering gagal.
3. Pencarian satu transaksi mengharuskan aplikasi membaca jutaan baris dari awal.

#### L34

Sebutkan empat tujuan atau manfaat penggunaan basis data selain mengurangi redundansi. Berikan satu contoh penerapannya dalam kegiatan organisasi.

### K. Benar atau Salah Tambahan — Minggu 1–2

Tentukan **Benar** atau **Salah** untuk L35–L46. Sertakan alasan singkat dan koreksi jika salah.

#### L35

Basis data dan DBMS merupakan hal yang sama karena keduanya adalah perangkat lunak pengelola data.

#### L36

Redundansi berarti data yang sama disimpan berulang, sedangkan inkonsistensi terjadi ketika salinan data tersebut memiliki nilai berbeda.

#### L37

File biasa masih dapat digunakan untuk dokumen pribadi dan pertukaran data sederhana.

#### L38

Penggunaan DBMS membuat pengaturan hak akses dan pengujian backup tidak lagi diperlukan.

#### L39

`ALTER` digunakan untuk mengubah struktur tabel, sedangkan `UPDATE` digunakan untuk mengubah isi data.

#### L40

`ROLLBACK` mengesahkan perubahan transaksi agar tersimpan, sedangkan `COMMIT` membatalkan perubahan yang belum disahkan.

#### L41

Model konseptual harus menentukan tipe data, panjang kolom, dan indeks sesuai DBMS yang dipilih.

#### L42

Atribut `alamat` dapat diperlakukan sebagai composite apabila jalan, kota, dan kode pos perlu diolah secara terpisah.

#### L43

Jika `umur` disimpan tanpa diperbarui seiring waktu, nilainya dapat tidak sesuai dengan tanggal lahir dan tanggal saat ini.

#### L44

Relasi `Pegawai membawahi Pegawai` memiliki derajat binary karena kata `Pegawai` muncul dua kali.

#### L45

Dalam relasi satu program studi memiliki banyak mahasiswa, nilai foreign key `kode_prodi` dapat sama pada beberapa baris mahasiswa.

#### L46

Kardinalitas maksimum 1:N sudah cukup untuk mengetahui apakah setiap instance wajib berpartisipasi dalam relasi.

### L. Esai Tambahan — Minggu 1–2

Jawablah L47–L52 dengan uraian singkat, alasan, dan contoh yang relevan.

#### L47

Sebuah perpustakaan menyimpan nama anggota berulang kali pada file peminjaman. Ketika nama anggota diperbaiki, sebagian catatan masih memuat nama lama.

1. Jelaskan perbedaan redundansi dan inkonsistensi dalam kasus tersebut.
2. Usulkan pemisahan data anggota dan peminjaman beserta key penghubungnya.
3. Jelaskan satu manfaat DBMS untuk pengelolaan data tersebut.

#### L48

Jelaskan perbedaan model konseptual, logis, dan fisik menggunakan satu contoh sistem akademik yang sama. Sebutkan fokus dan contoh luaran setiap tahap; tidak perlu menulis SQL lengkap.

#### L49

Data mahasiswa mencakup NIM, alamat yang perlu dipisah menjadi jalan dan kota, beberapa nomor telepon, serta umur yang dihitung dari tanggal lahir.

1. Identifikasi atribut key, composite, multivalue, dan derivatif pada deskripsi tersebut.
2. Jelaskan cara menangani nomor telepon pada model relasional.
3. Jelaskan risiko menyimpan umur tanpa mekanisme pembaruan.

#### L50

Seorang mahasiswa dapat belum mengambil mata kuliah atau mengambil banyak mata kuliah. Satu mata kuliah dapat belum diambil atau diambil banyak mahasiswa. Sistem perlu mencatat semester, tahun, dan nilai setiap pengambilan. Mahasiswa boleh mengambil kembali mata kuliah pada periode berbeda, tetapi hanya sekali dalam periode semester dan tahun yang sama.

1. Tentukan kardinalitas maksimum dan partisipasi minimum hubungan mahasiswa dengan mata kuliah.
2. Jelaskan mengapa diperlukan entitas asosiatif `KRS`.
3. Usulkan atribut, primary key, dan foreign key untuk `KRS` sesuai aturan tersebut.
4. Jelaskan mengapa `nilai` ditempatkan pada `KRS`.

#### L51

Pada Toko XYZ, satu gudang dapat menyimpan banyak jenis barang dan satu jenis barang dapat berada di banyak gudang. Jumlah stok suatu jenis barang dapat berbeda di setiap gudang.

1. Tentukan kardinalitas hubungan `Gudang`–`Barang`.
2. Usulkan entitas asosiatif beserta key penghubungnya.
3. Jelaskan tempat yang tepat untuk atribut `jumlah_stok` dan alasannya.

#### L52

Seorang perancang langsung membuat tabel setelah membaca daftar kata benda dalam deskripsi kebutuhan, tanpa memeriksa hubungan dan aturan bisnis.

1. Jelaskan dua risiko dari cara kerja tersebut.
2. Uraikan langkah validasi ERD yang dapat dilakukan berdasarkan materi Week 2.
3. Berikan contoh aturan bisnis yang perlu dibaca dalam dua arah.

### M. Soal Cerita — Membuat ERD Sederhana

Untuk setiap soal L53–L62:

1. Tentukan entitas dan atribut yang diperlukan.
2. Tandai primary key (PK) dan foreign key (FK) pada rancangan logis.
3. Gambarkan ERD beserta nama relasi, kardinalitas, dan partisipasi minimum.
4. Jelaskan setiap hubungan dalam dua arah.

Gunakan notasi Chen atau Crow's Foot secara konsisten. Cukup ikuti kebutuhan pada cerita; tidak perlu menulis SQL.

#### L53 — Perpustakaan

Perpustakaan sekolah mencatat anggota, buku, dan peminjaman. Data anggota meliputi nomor anggota dan nama. Setiap buku fisik memiliki kode buku yang berbeda dan judul. Setiap catatan peminjaman memiliki nomor peminjaman, tanggal pinjam, dan tanggal kembali yang boleh belum diisi. Satu catatan hanya untuk satu anggota dan satu buku. Anggota dapat meminjam berkali-kali, dan buku dapat dipinjam berkali-kali pada waktu berbeda. Anggota dan buku yang baru didaftarkan boleh belum memiliki peminjaman.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L54 — Rumah Sakit

Rumah sakit mencatat pasien, dokter, dan pemeriksaan rawat jalan. Pasien memiliki nomor pasien dan nama; dokter memiliki nomor dokter dan nama. Setiap pemeriksaan memiliki nomor pemeriksaan, tanggal, dan keluhan serta ditangani tepat satu dokter untuk tepat satu pasien. Pasien dapat diperiksa berkali-kali, dan dokter dapat menangani banyak pemeriksaan. Pasien dan dokter boleh terdaftar sebelum memiliki catatan pemeriksaan.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L55 — Sekolah

Sekolah ingin mendata kelas dan siswa pada semester berjalan, tanpa menyimpan riwayat perpindahan kelas. Kelas memiliki kode kelas dan nama kelas. Siswa memiliki NIS dan nama. Setiap siswa wajib terdaftar pada tepat satu kelas, sedangkan satu kelas dapat menampung banyak siswa. Kelas baru boleh belum memiliki siswa.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L56 — Toko Kelontong

Toko mengelompokkan produk berdasarkan kategori. Setiap kategori memiliki kode kategori dan nama kategori. Setiap produk memiliki kode produk, nama produk, dan harga. Satu produk wajib masuk tepat satu kategori; satu kategori dapat memuat banyak produk. Kategori boleh dibuat sebelum ada produk yang dimasukkan.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L57 — Laundry

Laundry mencatat pelanggan dan pesanan cucian. Pelanggan memiliki nomor pelanggan, nama, dan satu nomor telepon. Pesanan memiliki nomor pesanan, tanggal masuk, berat cucian, dan status pengerjaan. Setiap pesanan berasal dari tepat satu pelanggan. Pelanggan dapat membuat banyak pesanan dan boleh didaftarkan sebelum menyerahkan cucian. Satu pesanan cukup dicatat berdasarkan berat total, tanpa rincian tiap pakaian.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L58 — Penyewaan Sepeda

Tempat penyewaan mencatat pelanggan, sepeda, dan transaksi sewa. Pelanggan memiliki nomor pelanggan dan nama. Sepeda memiliki kode sepeda dan jenis. Setiap transaksi memiliki nomor sewa, tanggal sewa, dan tanggal kembali yang boleh belum diisi. Satu transaksi hanya melibatkan satu pelanggan dan satu sepeda. Pelanggan dapat menyewa berkali-kali, dan sepeda dapat disewa berkali-kali pada waktu berbeda. Pelanggan dan sepeda baru boleh belum memiliki transaksi.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L59 — Hotel

Hotel mencatat tamu, kamar, dan pemesanan. Tamu memiliki nomor tamu dan nama. Kamar memiliki nomor kamar dan tipe kamar. Pemesanan memiliki nomor pemesanan, tanggal masuk, dan tanggal keluar. Setiap pemesanan dibuat oleh tepat satu tamu untuk tepat satu kamar. Tamu dapat membuat banyak pemesanan, dan kamar dapat dipesan berkali-kali untuk periode berbeda. Tamu dan kamar boleh terdaftar tanpa pemesanan. Rincian tamu pendamping tidak dicatat.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L60 — Restoran

Restoran mencatat meja dan pesanan makan di tempat. Meja memiliki nomor meja dan kapasitas. Pesanan memiliki nomor pesanan, waktu pemesanan, dan total harga. Setiap pesanan dikaitkan dengan tepat satu meja. Satu meja dapat memiliki banyak pesanan sepanjang waktu dan boleh belum pernah digunakan. Untuk latihan ini, restoran hanya membutuhkan ringkasan pesanan, tanpa rincian menu dan tanpa penggabungan meja.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L61 — Tempat Kursus

Tempat kursus mencatat peserta, kelas kursus, dan pendaftaran. Peserta memiliki nomor peserta dan nama. Kelas kursus memiliki kode kelas dan nama kelas. Satu peserta dapat mengikuti banyak kelas, dan satu kelas dapat diikuti banyak peserta. Peserta dan kelas boleh belum memiliki pendaftaran. Setiap pendaftaran memiliki nomor pendaftaran dan tanggal daftar serta menghubungkan tepat satu peserta dengan tepat satu kelas. Peserta hanya boleh mendaftar sekali pada kelas yang sama.

Buatlah ERD sederhana berdasarkan cerita tersebut.

#### L62 — Kantor

Kantor mencatat divisi dan pegawai yang aktif saat ini. Divisi memiliki kode divisi dan nama divisi. Pegawai memiliki nomor pegawai, nama, dan tanggal mulai bekerja. Setiap pegawai wajib ditempatkan pada tepat satu divisi. Satu divisi dapat memiliki banyak pegawai dan boleh baru dibentuk tanpa pegawai. Riwayat perpindahan divisi belum perlu disimpan.

Buatlah ERD sederhana berdasarkan cerita tersebut.

---

## Bagian III — Kunci Jawaban dan Pembahasan

Seluruh kunci dan pedoman jawaban ditempatkan di bawah ini.

### Kunci Kuis Utama (1–20)

| No. | Jawaban | Pembahasan                                                                                                           |
| --: | :-----: | -------------------------------------------------------------------------------------------------------------------- |
|   1 |    B    | Data merupakan fakta yang dicatat; informasi merupakan data yang sudah diberi konteks atau diolah agar bermakna.     |
|   2 |    C    | Konteks menjelaskan arti dan hubungan nilai-nilai mentah sehingga dapat dipahami.                                    |
|   3 |    C    | Basis data berisi data yang saling berhubungan, terstruktur, serta dapat diakses dan dipelihara.                     |
|   4 |    C    | Sistem efisien karena cepat, tetapi tidak efektif karena hasilnya tidak benar.                                       |
|   5 |    C    | File biasa memadai untuk dokumen pribadi, konfigurasi, pertukaran sederhana, atau arsip.                             |
|   6 |    B    | Inkonsistensi terjadi ketika salinan data yang sama memiliki nilai berbeda.                                          |
|   7 |    A    | Redundansi adalah penyimpanan data yang sama secara berulang.                                                        |
|   8 |    B    | Tanpa pengelolaan konkurensi, perubahan dari satu pengguna dapat menimpa perubahan pengguna lain.                    |
|   9 |    B    | DBMS adalah perangkat lunak yang menjadi pengelola basis data.                                                       |
|  10 |    C    | Pengguna berinteraksi melalui aplikasi atau SQL, kemudian DBMS mengelola basis data pada media penyimpanan.          |
|  11 |    A    | Backup dan log mendukung proses recovery setelah kegagalan.                                                          |
|  12 |    A    | PostgreSQL adalah DBMS relasional; MongoDB berbasis dokumen dan Redis umum digunakan sebagai key-value store.        |
|  13 |    C    | Primary key membedakan setiap baris secara unik.                                                                     |
|  14 |    A    | Foreign key menghubungkan sebuah tabel dengan tabel lain.                                                            |
|  15 |    B    | Metadata menjelaskan struktur data, termasuk nama kolom dan tipe datanya.                                            |
|  16 |    A    | `CREATE`, `ALTER`, dan `DROP` digunakan untuk mendefinisikan atau mengubah struktur basis data.                |
|  17 |    A    | `SELECT` merupakan perintah DML untuk membaca data.                                                                |
|  18 |    C    | `COMMIT` mengesahkan perubahan, sedangkan `ROLLBACK` membatalkan perubahan yang belum disahkan.                  |
|  19 |    A    | Entitas adalah objek atau konsep yang datanya disimpan dalam basis data.                                             |
|  20 |    B    | DBMS menyediakan fasilitas pengelolaan, tetapi mutu sistem tetap bergantung pada rancangan dan penerapan yang benar. |

### Kunci Latihan Tambahan (L1–L34)

### Pilihan Ganda

| Soal | Jawaban | Pembahasan                                                                                                                        |
| ---- | :-----: | --------------------------------------------------------------------------------------------------------------------------------- |
| L1   |    B    | Dalam notasi Chen, entitas digambarkan sebagai persegi panjang.                                                                   |
| L2   |    B    | Relasi menyatakan hubungan atau asosiasi antara dua atau lebih entitas.                                                           |
| L3   |    B    | Kardinalitas menyatakan berapa banyak instance suatu entitas dapat berhubungan dengan instance entitas lain.                      |
| L4   |    B    | Satu dosen berhubungan dengan banyak mata kuliah, sedangkan setiap mata kuliah pada kasus tersebut berhubungan dengan satu dosen. |
| L5   |    B    | Dalam notasi Chen, atribut digambarkan sebagai elips.                                                                             |

### Benar atau Salah

| Soal | Jawaban | Pembahasan                                                                                                                     |
| ---- | :-----: | ------------------------------------------------------------------------------------------------------------------------------ |
| L6   |  Benar  | Atribut mencatat karakteristik atau properti dari sebuah entitas.                                                              |
| L7   |  Salah  | Nilai primary key wajib unik untuk setiap baris dan tidak boleh `NULL`. Perbedaan foreign key tidak mengubah aturan tersebut. |
| L8   |  Benar  | Kedua sisi dapat memiliki banyak pasangan sehingga kardinalitasnya *many-to-many*.                                            |

### Menjodohkan

L9: **1–C, 2–A, 3–B, 4–D**.

### Isian Singkat

#### L10

- Primary key tabel `Jurusan`: `kode_jurusan`.
- Primary key tabel `Mahasiswa`: `nim`.
- Foreign key tabel `Mahasiswa`: `kode_jurusan`, yang merujuk pada `Jurusan(kode_jurusan)`.

### Pedoman Jawaban Uraian dan Studi Kasus

#### L11

Entitas adalah objek atau konsep yang datanya ingin disimpan, sedangkan atribut adalah karakteristik yang menjelaskan entitas. Contoh pada sistem perpustakaan: `Buku` merupakan entitas, sedangkan `isbn` atau `judul_buku` merupakan atributnya.

#### L12

Contoh jawaban:

- *One-to-one*: satu `Penduduk` memiliki satu `KTP`, dan satu `KTP` hanya dimiliki satu penduduk.
- *One-to-many*: satu `Penerbit` menerbitkan banyak `Buku`, dan setiap buku pada kasus ini diterbitkan satu penerbit.
- *Many-to-many*: banyak `Anggota` dapat meminjam banyak `Buku` pada waktu yang berbeda. Dalam implementasi relasional, hubungan ini dapat dipecah menggunakan entitas penghubung `Peminjaman`.

Contoh lain dapat diterima selama aturan pada kedua sisi relasi dijelaskan secara konsisten.

#### L13

1. Entitas: `Pelanggan` dan `Pesanan`.
2. Kardinalitas: satu `Pelanggan` ke banyak `Pesanan` (*one-to-many* atau 1:N).
3. Contoh primary key: `id_pelanggan` pada `Pelanggan` dan `id_pesanan` pada `Pesanan`.
4. `id_pelanggan` ditempatkan sebagai foreign key pada `Pesanan` karena setiap pesanan harus merujuk kepada pelanggan yang membuatnya.

### Kunci Pilihan Ganda Lanjutan

| Soal | Jawaban | Pembahasan                                                                                                                                                                        |
| ---- | :-----: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L14  |    B    | Pemodelan merepresentasikan data, hubungan, dan aturan bisnis agar struktur basis data sesuai kebutuhan.                                                                          |
| L15  |    A    | Model memilih bagian dunia nyata yang relevan; banyaknya atribut bukan ukuran utama kualitas model.                                                                               |
| L16  |    C    | Model konseptual berfokus pada objek dan hubungan bisnis tanpa detail DBMS.                                                                                                       |
| L17  |    B    | Model logis memperinci atribut, key, relasi, constraint, dan normalisasi tanpa detail implementasi produk tertentu.                                                               |
| L18  |    C    | Model fisik mencakup rincian implementasi seperti tipe data, panjang kolom, indeks, dan sintaks DBMS.                                                                             |
| L19  |    C    | Jenis entitas adalah kelompok objek, sedangkan instance adalah satu anggota konkret dari kelompok tersebut.                                                                       |
| L20  |    C    | Sebuah konsep layak dipertimbangkan sebagai entitas ketika penting bagi sistem, memiliki atribut sendiri, instance-nya perlu dibedakan, dan mempunyai hubungan dengan objek lain. |
| L21  |    B    | Derajat menghitung jenis entitas yang berpartisipasi; kardinalitas menjelaskan banyaknya instance yang dapat berhubungan.                                                         |

### Kunci Klasifikasi

#### L22

1. `sks`: **simple**.
2. Beberapa `nomor_telepon`: **multivalue**.
3. `alamat`: **composite**.
4. `umur`: **derivatif**.

#### L23

1. `MataKuliah memiliki_prasyarat MataKuliah`: **unary**.
2. `Mahasiswa mengunjungi Perpustakaan`: **binary**.
3. `Dokter memberikan Obat kepada Pasien`: **ternary**.

#### L24

**1–B, 2–D, 3–A, 4–C**.

### Pedoman Jawaban Analisis dan Isian

#### L25

- Pada sisi dosen, seorang dosen dapat membimbing **0 sampai banyak mahasiswa (`0..N`)**.
- Pada sisi mahasiswa, setiap mahasiswa harus mempunyai **tepat satu dosen (`1..1`)**.

Kata “dapat belum” menunjukkan partisipasi minimum 0, sedangkan kata “harus” menunjukkan minimum 1.

#### L26

Urutan yang benar:

1. identifikasi entitas;
2. tentukan atribut key;
3. identifikasi relasi;
4. tentukan derajat, kardinalitas, dan partisipasi;
5. lengkapi atribut non-key;
6. validasi model dengan aturan bisnis.

#### L27

Relasi perlu dibaca dalam dua arah karena satu kalimat belum tentu menjelaskan aturan pada kedua sisi. Contohnya, “satu penerbit menerbitkan banyak buku” harus dilengkapi dengan aturan dari arah sebaliknya, misalnya “setiap buku diterbitkan tepat satu penerbit”. Tanpa pembacaan dua arah, kardinalitas dan partisipasi dapat ditafsirkan berbeda.

#### L28

*Semantic data model* menggambarkan objek, atribut, dan hubungan dengan menekankan makna hubungan melalui kata atau frasa, misalnya “Mahasiswa mengambil MataKuliah”. Aturan bisnis tertulis tetap diperlukan untuk menjelaskan batasan yang belum tampak dari simbol, seperti apakah hubungan wajib, jumlah pasangan yang diizinkan, dan pengecualian yang berlaku.

### Pedoman Jawaban Studi Kasus Terpadu

#### L29

Keputusan tersebut kurang tepat apabila `warna_kesukaan` tidak digunakan oleh proses KRS atau laporan akademik. Model seharusnya hanya menyimpan data yang relevan dengan kebutuhan sistem. Atribut itu dapat dipertimbangkan pada sistem lain jika memang memiliki tujuan bisnis yang jelas.

#### L30

Contoh jawaban:

1. Masalah yang dapat ditemukan antara lain nama pelanggan dan produk berulang, perubahan data berpotensi menimbulkan inkonsistensi, data pesanan bercampur dengan detail produk, dan beberapa nomor telepon ditempatkan sebagai kolom berulang.
2. Entitas utama: `Pelanggan`, `Pesanan`, dan `Produk`. Entitas asosiatif: `DetailPesanan`, yang menghubungkan `Pesanan` dengan `Produk` dan menyimpan `jumlah` serta harga transaksi.
3. Contoh key:
   - `Pelanggan.id_pelanggan` sebagai primary key;
   - `Pesanan.id_pesanan` sebagai primary key dan `id_pelanggan` sebagai foreign key;
   - `Produk.kode_produk` sebagai primary key;
   - `DetailPesanan(id_pesanan, kode_produk)` sebagai primary key gabungan sekaligus foreign key ke `Pesanan` dan `Produk`.
4. Nomor telepon yang berjumlah banyak sebaiknya dipindahkan ke entitas `TeleponPelanggan`, misalnya dengan primary key gabungan `(id_pelanggan, nomor_telepon)`.
5. Ketika data membesar, pencarian file dapat melambat karena aplikasi harus membaca banyak data secara langsung. DBMS menyediakan query, indeks, dan pengelolaan penyimpanan untuk meningkatkan efisiensi akses. Jawaban lain seperti konflik akses yang ditangani transaksi atau pemulihan melalui backup dan recovery juga dapat diterima.

### Kunci Penguatan Materi Minggu 1

#### L31

**1–C, 2–D, 3–E, 4–B, 5–A**.

`INSERT`, `UPDATE`, dan `DELETE` digunakan untuk memanipulasi isi data. `TRUNCATE` dan `RENAME` digunakan untuk mengelola struktur atau objek basis data dan dikelompokkan sebagai DDL dalam materi ini.

#### L32

1. **Skema**.
2. **Tabel**.
3. **Record/baris**.

#### L33

1. **Keamanan data rendah** karena hak akses pada sistem file sulit diatur secara terperinci.
2. **Sulit menggabungkan data** karena format antarsumber berbeda dan memerlukan pembersihan.
3. **Performa dapat memburuk** karena pencarian harus membaca file besar secara langsung tanpa fasilitas optimasi seperti indeks dan optimizer query DBMS.

#### L34

Empat dari tujuan berikut dapat digunakan:

- menyimpan data secara terstruktur;
- menjaga integritas, akurasi, dan konsistensi;
- meningkatkan kecepatan serta efisiensi akses;
- mendukung akses oleh banyak pengguna;
- mendukung pemodelan, laporan, dan analisis bisnis;
- meningkatkan keamanan data;
- mendukung pertumbuhan volume data atau skalabilitas;
- menyediakan backup dan recovery.

Contoh penerapan: pada sistem penjualan, kasir mencatat transaksi, gudang memantau stok, dan manajer melihat produk terlaris menggunakan sumber data terkelola yang sama.

### Kunci Benar atau Salah Tambahan

| Soal | Jawaban | Alasan atau koreksi |
|---|:---:|---|
| L35 | Salah | Basis data adalah kumpulan data terkait yang terstruktur; DBMS adalah perangkat lunak pengelolanya. |
| L36 | Benar | Pengulangan data merupakan redundansi; perbedaan nilai antarsalinan merupakan inkonsistensi. |
| L37 | Benar | File biasa sesuai untuk kebutuhan sederhana seperti dokumen pribadi atau pertukaran data. |
| L38 | Salah | Hak akses tetap perlu diatur dan backup perlu diuji; DBMS tidak otomatis menjamin kualitas pengelolaan. |
| L39 | Benar | `ALTER` mengubah struktur (DDL), sedangkan `UPDATE` mengubah isi data (DML). |
| L40 | Salah | `COMMIT` mengesahkan perubahan; `ROLLBACK` membatalkan perubahan yang belum disahkan. |
| L41 | Salah | Detail tersebut termasuk model fisik; model konseptual berfokus pada kebutuhan bisnis, entitas, dan hubungan utama. |
| L42 | Benar | Atribut composite terdiri dari bagian bermakna yang perlu diolah terpisah. |
| L43 | Benar | Umur bersifat derivatif dan berubah seiring waktu, sehingga umumnya dihitung saat diperlukan. |
| L44 | Salah | Relasi tersebut unary karena hanya melibatkan satu jenis entitas, yaitu `Pegawai`. |
| L45 | Benar | Foreign key dapat berulang pada sisi banyak dalam relasi 1:N. |
| L46 | Salah | Partisipasi minimum tetap diperlukan untuk menjelaskan apakah hubungan opsional (0) atau wajib (1). |

### Pedoman Jawaban Esai Tambahan

Jawaban dengan contoh atau istilah berbeda dapat diterima apabila konsep, alasan, dan aturan bisnisnya konsisten.

#### L47

1. Redundansi terjadi karena nama anggota dicatat berulang pada banyak peminjaman. Inkonsistensi muncul ketika nama pada sebagian catatan berbeda dari nama yang telah diperbaiki.
2. Gunakan `Anggota(id_anggota, nama)` dan `Peminjaman(id_peminjaman, id_anggota, tanggal_pinjam)`. Primary key masing-masing adalah `id_anggota` dan `id_peminjaman`; `Peminjaman.id_anggota` menjadi foreign key ke `Anggota`. Nama cukup dikelola pada data anggota.
3. Contoh manfaat: constraint foreign key membantu memastikan peminjaman merujuk anggota yang terdaftar. Hak akses, akses bersama, atau backup dan recovery juga dapat dijelaskan sebagai manfaat DBMS.

#### L48

- **Konseptual:** berfokus pada kebutuhan bisnis, misalnya entitas `Mahasiswa` dan `MataKuliah` dengan relasi `mengambil`. Luarannya ERD tingkat tinggi tanpa tipe data teknis.
- **Logis:** memperinci atribut, key, dan hubungan; relasi N:M dipetakan melalui `KRS`. Luarannya skema relasional seperti `Mahasiswa(nim, nama)`, `MataKuliah(kode_mk, nama_mk)`, dan `KRS(nim, kode_mk, semester, tahun, nilai)`.
- **Fisik:** menerapkan skema pada DBMS tertentu, misalnya MySQL, dengan tipe `VARCHAR(15)` untuk NIM, constraint, dan indeks yang sesuai. Luarannya definisi tabel atau SQL DDL.

#### L49

1. NIM: key; alamat: composite; nomor telepon: multivalue; umur: derivatif.
2. Gunakan tabel terpisah, misalnya `TeleponMahasiswa(nim, nomor_telepon)`, dengan `nim` sebagai foreign key ke `Mahasiswa` dan pasangan `(nim, nomor_telepon)` sebagai primary key.
3. Umur yang disimpan dapat menjadi kedaluwarsa meskipun tanggal lahir tetap benar. Menghitung umur dari tanggal lahir dan tanggal saat ini membantu menjaga konsistensi.

#### L50

1. Hubungan maksimum adalah N:M. Satu mahasiswa dapat mengambil `0..N` mata kuliah dan satu mata kuliah dapat diambil `0..N` mahasiswa.
2. `KRS` menghubungkan mahasiswa dengan mata kuliah pada periode tertentu dan menyimpan data pengambilan tersebut. Hubungan N:M diubah menjadi dua hubungan 1:N.
3. Contoh struktur: `KRS(nim, kode_mk, semester, tahun, nilai)`. Primary key gabungan `(nim, kode_mk, semester, tahun)` memungkinkan pengambilan ulang pada periode berbeda. `nim` dan `kode_mk` menjadi foreign key ke tabel masing-masing. Setiap baris KRS wajib merujuk tepat satu mahasiswa dan satu mata kuliah. Alternatif ID tambahan dapat diterima jika kombinasi tersebut tetap diberi constraint unik.
4. Nilai bergantung pada mahasiswa, mata kuliah, dan periode pengambilannya; nilai bukan milik mahasiswa saja atau mata kuliah saja.

#### L51

1. Kardinalitas `Gudang`–`Barang` adalah N:M.
2. Contoh entitas asosiatif: `StokGudang(id_gudang, kode_barang, jumlah_stok)`. Pasangan `(id_gudang, kode_barang)` menjadi primary key; masing-masing kolom tersebut juga menjadi foreign key ke `Gudang` dan `Barang`.
3. `jumlah_stok` ditempatkan pada `StokGudang` karena nilainya bergantung pada pasangan gudang dan barang. Menempatkannya hanya pada `Barang` tidak dapat membedakan stok barang yang sama di gudang berbeda.

#### L52

1. Contoh risiko: kata benda yang tidak relevan dijadikan entitas; atribut ditempatkan pada entitas yang salah; key tidak jelas; kardinalitas atau partisipasi tidak sesuai kebutuhan.
2. Baca setiap relasi dalam dua arah, uji model dengan data contoh, periksa dukungan untuk tambah/ubah/hapus dan laporan, konfirmasi istilah kepada pengguna, serta catat asumsi yang belum dipastikan.
3. Contoh: satu divisi dapat memiliki banyak karyawan; setiap karyawan harus terdaftar pada tepat satu divisi. Kedua arah diperlukan untuk menjelaskan batas hubungan dan kewajiban partisipasi.

### Kunci Soal Cerita — ERD Sederhana (L53–L62)

Berikut contoh jawaban berupa rancangan logis sederhana. PK mengidentifikasi setiap baris secara unik dan tidak boleh kosong; FK merujuk key pada entitas lain. Atribut pada kolom “Atribut lain” yang tidak diberi tanda FK merupakan atribut non-key.

Diagram menggunakan notasi Crow's Foot: `||` berarti tepat satu (`1..1`), sedangkan `o{` berarti nol sampai banyak (`0..N`). Pada setiap garis di bawah, satu instance entitas di kiri dapat memiliki nol atau banyak instance entitas di kanan; setiap instance di kanan wajib terhubung ke tepat satu instance di kiri. Nama entitas atau atribut lain dapat diterima selama memenuhi cerita.

#### L53 — Perpustakaan

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `ANGGOTA` | `id_anggota` | nama |
| `BUKU` | `kode_buku` | judul |
| `PEMINJAMAN` | `id_peminjaman` | id_anggota (FK), kode_buku (FK), tanggal_pinjam, tanggal_kembali |

```mermaid
erDiagram
    ANGGOTA ||--o{ PEMINJAMAN : melakukan
    BUKU ||--o{ PEMINJAMAN : tercatat_dalam
```

Anggota dan buku masing-masing berhubungan 1:N dengan peminjaman. `PEMINJAMAN.id_anggota` merujuk `ANGGOTA.id_anggota`, dan `PEMINJAMAN.kode_buku` merujuk `BUKU.kode_buku`. Setiap peminjaman mencatat satu buku fisik; beberapa buku yang dipinjam bersama dicatat terpisah.

#### L54 — Rumah Sakit

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `PASIEN` | `id_pasien` | nama |
| `DOKTER` | `id_dokter` | nama |
| `PEMERIKSAAN` | `id_pemeriksaan` | id_pasien (FK), id_dokter (FK), tanggal, keluhan |

```mermaid
erDiagram
    PASIEN ||--o{ PEMERIKSAAN : menjalani
    DOKTER ||--o{ PEMERIKSAAN : menangani
```

Pasien–Pemeriksaan dan Dokter–Pemeriksaan masing-masing memiliki kardinalitas 1:N. `PEMERIKSAAN.id_pasien` merujuk `PASIEN.id_pasien`, sedangkan `PEMERIKSAAN.id_dokter` merujuk `DOKTER.id_dokter`. Tanggal dan keluhan menjadi atribut pemeriksaan karena dapat berbeda pada setiap kunjungan.

#### L55 — Sekolah

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `KELAS` | `kode_kelas` | nama_kelas |
| `SISWA` | `nis` | nama, kode_kelas (FK) |

```mermaid
erDiagram
    KELAS ||--o{ SISWA : menampung
```

Kelas–Siswa memiliki kardinalitas 1:N. `SISWA.kode_kelas` merujuk `KELAS.kode_kelas`. Foreign key ditempatkan pada siswa karena setiap siswa hanya berada pada satu kelas dalam lingkup semester berjalan.

#### L56 — Toko Kelontong

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `KATEGORI` | `kode_kategori` | nama_kategori |
| `PRODUK` | `kode_produk` | nama_produk, harga, kode_kategori (FK) |

```mermaid
erDiagram
    KATEGORI ||--o{ PRODUK : mengelompokkan
```

Kategori–Produk memiliki kardinalitas 1:N. `PRODUK.kode_kategori` merujuk `KATEGORI.kode_kategori`. Nama kategori disimpan pada kategori sehingga tidak perlu diulang sebagai atribut produk.

#### L57 — Laundry

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `PELANGGAN` | `id_pelanggan` | nama, nomor_telepon |
| `PESANAN` | `id_pesanan` | id_pelanggan (FK), tanggal_masuk, berat_cucian, status |

```mermaid
erDiagram
    PELANGGAN ||--o{ PESANAN : membuat
```

Pelanggan–Pesanan memiliki kardinalitas 1:N. `PESANAN.id_pelanggan` merujuk `PELANGGAN.id_pelanggan`. Berat dan status ditempatkan pada pesanan karena setiap pesanan dapat mempunyai berat dan status berbeda.

#### L58 — Penyewaan Sepeda

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `PELANGGAN` | `id_pelanggan` | nama |
| `SEPEDA` | `kode_sepeda` | jenis |
| `SEWA` | `id_sewa` | id_pelanggan (FK), kode_sepeda (FK), tanggal_sewa, tanggal_kembali |

```mermaid
erDiagram
    PELANGGAN ||--o{ SEWA : melakukan
    SEPEDA ||--o{ SEWA : digunakan_dalam
```

Pelanggan–Sewa dan Sepeda–Sewa masing-masing memiliki kardinalitas 1:N. `SEWA.id_pelanggan` merujuk `PELANGGAN.id_pelanggan`, dan `SEWA.kode_sepeda` merujuk `SEPEDA.kode_sepeda`. Catatan transaksi memungkinkan riwayat penyewaan sepeda disimpan.

#### L59 — Hotel

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `TAMU` | `id_tamu` | nama |
| `KAMAR` | `nomor_kamar` | tipe_kamar |
| `PEMESANAN` | `id_pemesanan` | id_tamu (FK), nomor_kamar (FK), tanggal_masuk, tanggal_keluar |

```mermaid
erDiagram
    TAMU ||--o{ PEMESANAN : membuat
    KAMAR ||--o{ PEMESANAN : dipesan_dalam
```

Tamu–Pemesanan dan Kamar–Pemesanan masing-masing memiliki kardinalitas 1:N. `PEMESANAN.id_tamu` merujuk `TAMU.id_tamu`, dan `PEMESANAN.nomor_kamar` merujuk `KAMAR.nomor_kamar`. Tanggal ditempatkan pada pemesanan karena setiap pemesanan memiliki periode sendiri.

#### L60 — Restoran

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `MEJA` | `nomor_meja` | kapasitas |
| `PESANAN` | `id_pesanan` | nomor_meja (FK), waktu_pemesanan, total_harga |

```mermaid
erDiagram
    MEJA ||--o{ PESANAN : digunakan_untuk
```

Meja–Pesanan memiliki kardinalitas 1:N. `PESANAN.nomor_meja` merujuk `MEJA.nomor_meja`. Total harga menjadi atribut pesanan sesuai kebutuhan ringkasan dalam cerita.

#### L61 — Tempat Kursus

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `PESERTA` | `id_peserta` | nama |
| `KELAS_KURSUS` | `kode_kelas` | nama_kelas |
| `PENDAFTARAN` | `id_pendaftaran` | id_peserta (FK), kode_kelas (FK), tanggal_daftar |

```mermaid
erDiagram
    PESERTA ||--o{ PENDAFTARAN : melakukan
    KELAS_KURSUS ||--o{ PENDAFTARAN : menerima
```

Peserta–KelasKursus memiliki hubungan N:M yang diselesaikan melalui `PENDAFTARAN`. `PENDAFTARAN.id_peserta` merujuk `PESERTA.id_peserta`, dan `PENDAFTARAN.kode_kelas` merujuk `KELAS_KURSUS.kode_kelas`. Pasangan `(id_peserta, kode_kelas)` harus unik agar peserta tidak terdaftar dua kali pada kelas yang sama.

#### L62 — Kantor

| Entitas | Primary key (PK) | Atribut lain |
|---|---|---|
| `DIVISI` | `kode_divisi` | nama_divisi |
| `PEGAWAI` | `id_pegawai` | nama, tanggal_mulai, kode_divisi (FK) |

```mermaid
erDiagram
    DIVISI ||--o{ PEGAWAI : menaungi
```

Divisi–Pegawai memiliki kardinalitas 1:N. `PEGAWAI.kode_divisi` merujuk `DIVISI.kode_divisi`. Penempatan foreign key tersebut menunjukkan divisi pegawai saat ini sesuai lingkup cerita.

## Bagian IV — Pedoman Penilaian

### Kuis Utama

Setiap jawaban benar pada nomor 1–20 bernilai 5 poin.


\[
\text{Nilai} = \frac{\text{Jumlah jawaban benar}}{20} \times 100
\]

| Jumlah jawaban benar | Nilai |
| -------------------: | ----: |
|                   20 |   100 |
|                   18 |    90 |
|                   16 |    80 |
|                   14 |    70 |
|                   12 |    60 |
|                   10 |    50 |

### Latihan Tambahan

Latihan L1–L62 tidak masuk nilai kuis utama. Gunakan pembahasan untuk memberikan umpan balik. Pada soal esai, periksa ketepatan konsep, kelengkapan jawaban, serta kesesuaian alasan dan contoh dengan aturan bisnis. Pada soal benar atau salah, periksa keputusan sekaligus alasan atau koreksinya.

Pada soal ERD L53–L62, periksa kesesuaian entitas dan atribut, ketepatan PK/FK, kardinalitas dan partisipasi minimum, serta penjelasan hubungan dalam dua arah.
