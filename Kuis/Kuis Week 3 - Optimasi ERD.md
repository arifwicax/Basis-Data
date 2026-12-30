# Kuis Lisan Minggu 3 — Optimasi ERD

**Mata kuliah:** Basis Data (SI2514010)  
**Dosen pengampu:** Arif Wicaksono Septyanto, S.Kom., M.Kom.  
**Bentuk:** Tanya jawab lisan secara spontan dan dua soal praktik tambahan  
**Jumlah:** 20 pertanyaan lisan dan 2 soal praktik beserta jawaban  
**Waktu jawaban yang disarankan:** 30–60 detik per pertanyaan  
**Fokus:** Pemahaman konsep dan analisis singkat optimasi ERD.

**Sumber materi:** [Modul Week 3 — Optimasi ERD](../Modul/Week%203%20-%20Optimasi%20ERD.md) dan [Slide Week 3 — Optimasi ERD](../Slide/Week%203%20-%20Optimasi%20ERD.pdf).

## Panduan Pelaksanaan

1. Dosen mengajukan satu pertanyaan kepada mahasiswa yang mendapat giliran. Pertanyaan dapat dipilih sesuai materi yang sedang dibahas.
2. Mahasiswa menjawab langsung dengan bahasa sendiri, cukup 1–3 kalimat. Berikan waktu beberapa detik untuk memahami pertanyaan.
3. Setiap pertanyaan berdiri sendiri. Mahasiswa tidak perlu menggambar ERD, menulis struktur tabel, atau menjawab soal sebelumnya.
4. Jika jawaban terlalu singkat, dosen dapat meminta penjelasan dengan pertanyaan, “Apa alasannya?” atau “Bisa berikan contoh?”
5. Kunci jawaban di akhir dokumen digunakan sebagai pegangan dosen dan tidak ditampilkan saat pertanyaan diajukan.
6. Jika kuis dinilai, berikan jumlah pertanyaan dan tingkat kesulitan yang sebanding kepada setiap mahasiswa.

## Pertanyaan untuk Mahasiswa

### 1. Tujuan Optimasi

Menurut kamu, apa tujuan utama melakukan optimasi ERD?

### 2. Jumlah Entitas

Apakah ERD dengan lebih sedikit entitas pasti lebih baik? Jelaskan alasannya secara singkat.

### 3. Data Berulang

Alamat sekolah yang sama ditulis pada data 100 mahasiswa. Bagaimana cara mengurangi pengulangan data tersebut?

### 4. Anomali Pembaruan

Alamat sebuah sekolah berubah, tetapi hanya sebagian data mahasiswa yang diperbarui. Apa masalah yang terjadi?

### 5. Entitas Lemah

Apa yang membedakan entitas lemah dari entitas kuat?

### 6. Foreign Key

Apakah setiap entitas yang memiliki foreign key pasti merupakan entitas lemah? Mengapa?

### 7. Pemilihan Primary Key

Nama hobi bisa berubah. Mengapa ID hobi yang tetap lebih cocok digunakan sebagai primary key?

### 8. Alternative Key

Nama hobi bersifat unik dan wajib diisi, tetapi ID hobi dipilih sebagai primary key. Apa kedudukan nama hobi sebagai key?

### 9. Riwayat KRS

KRS hanya menyimpan NIM, kode mata kuliah, dan nilai. Informasi apa yang perlu ditambahkan agar pengambilan ulang pada periode berbeda dapat dibedakan?

### 10. Atribut pada Relasi

Mengapa nilai mata kuliah disimpan pada KRS, bukan langsung pada data mahasiswa?

### 11. Relasi Many-to-Many

Banyak mahasiswa mengambil banyak mata kuliah. Saat diterapkan menjadi tabel, apa fungsi tabel penghubung KRS?

### 12. Domain Atribut

Mengapa nomor telepon lebih tepat disimpan sebagai teks daripada bilangan?

### 13. Batasan Nilai

Apa risiko jika status peminjaman boleh diisi dengan teks apa saja tanpa pilihan nilai yang jelas?

### 14. Generalisasi

Mahasiswa dan dosen sama-sama menjadi peminjam perpustakaan serta memiliki nama dan kontak. Apa manfaat membuat entitas umum Anggota?

### 15. Aturan Jenis Anggota

Batas jumlah pinjaman berbeda untuk mahasiswa dan dosen. Mengapa aturan itu lebih baik disimpan pada JenisAnggota?

### 16. Kolom Berulang

Tabel peminjaman memiliki kolom buku1, buku2, dan buku3. Bagaimana agar transaksi bisa memuat lebih dari tiga buku tanpa menambah kolom?

### 17. Tanggal Pengembalian

Buku dalam satu transaksi bisa dikembalikan pada tanggal berbeda. Di mana tanggal kembali sebaiknya disimpan?

### 18. Atribut Composite

Laporan perlu mengelompokkan anggota berdasarkan kota. Mengapa alamat lengkap sebaiknya dipecah menjadi bagian seperti jalan, kota, dan provinsi?

### 19. Atribut Derived

Mengapa umur lebih baik dihitung dari tanggal lahir daripada disimpan sebagai angka tetap?

### 20. Anomali Penghapusan

Informasi sekolah hanya tersimpan pada data mahasiswa. Apa risikonya jika mahasiswa terakhir dari sekolah itu dihapus?

## Kunci Jawaban Singkat untuk Dosen

Jawaban berikut menunjukkan inti yang diharapkan. Mahasiswa tidak harus menggunakan kalimat atau istilah yang persis sama selama maknanya benar. Penjelasan entitas lemah dan alternative key mengikuti pelurusan konsep pada modul.

### Jawaban 1

Optimasi ERD bertujuan memperbaiki rancangan agar penyimpanan lebih efisien, pengulangan data dan risiko anomali berkurang, serta model lebih fleksibel menghadapi perubahan kebutuhan.

### Jawaban 2

Tidak. Kualitas ERD ditentukan oleh kesesuaian dengan aturan bisnis dan pengelolaan data. Menambah entitas Sekolah, misalnya, justru mengurangi pengulangan informasi sekolah pada Mahasiswa.

### Jawaban 3

Pisahkan informasi sekolah ke entitas Sekolah. Setiap mahasiswa cukup menyimpan ID sekolah sebagai referensi sehingga alamat sekolah disimpan di satu tempat.

### Jawaban 4

Terjadi ketidakkonsistenan alamat: sekolah yang sama memiliki beberapa versi alamat. Ini merupakan contoh update anomaly karena satu fakta harus diperbarui pada banyak baris.

### Jawaban 5

Entitas kuat mempunyai key mandiri. Identitas entitas lemah bergantung pada key entitas pemilik dan partial key; misalnya detail pesanan dikenali melalui gabungan ID pesanan dan nomor baris.

### Jawaban 6

Tidak. Foreign key menunjukkan referensi ke entitas lain, sedangkan entitas lemah bergantung pada entitas pemilik untuk identitasnya. Mahasiswa tetap memiliki identitas mandiri berupa NIM meskipun merujuk sekolah melalui foreign key.

### Jawaban 7

ID yang tetap membuat identitas dan referensi dari tabel lain tetap stabil ketika nama hobi diperbaiki. Perubahan nama tidak mengharuskan perubahan key yang dirujuk.

### Jawaban 8

Nama hobi menjadi alternative key, yaitu candidate key yang tidak dipilih sebagai primary key. Aturan unik dan wajib isi tetap dipertahankan meskipun sudah ada ID hobi.

### Jawaban 9

Tambahkan tahun dan semester untuk menunjukkan periode pengambilan. Dengan demikian, mata kuliah yang diulang pada periode berbeda memiliki catatan tersendiri.

### Jawaban 10

Nilai merupakan hasil mahasiswa pada mata kuliah dan periode tertentu. Satu mahasiswa memiliki banyak nilai, sehingga nilai melekat pada kejadian pengambilan mata kuliah yang dicatat dalam KRS.

### Jawaban 11

KRS menyimpan pasangan mahasiswa dan mata kuliah yang diambil, beserta informasi hubungan seperti periode dan nilai. Tabel ini menghubungkan Mahasiswa dan MataKuliah melalui dua relasi satu-ke-banyak.

### Jawaban 12

Nomor telepon adalah pengenal, bukan nilai untuk perhitungan. Penyimpanan sebagai teks mempertahankan nol di depan dan dapat menampung tanda tambah pada kode negara.

### Jawaban 13

Status dapat ditulis tidak konsisten atau salah ketik sehingga pencarian dan laporan menjadi sulit. Daftar nilai yang jelas, misalnya DIPINJAM dan DIKEMBALIKAN, membantu menjaga konsistensi.

### Jawaban 14

Anggota menampung atribut umum dan menjadi satu acuan untuk peminjaman sehingga model tidak mengulang struktur yang sama. Atribut khusus mahasiswa dan dosen tetap dapat disimpan pada subtype masing-masing.

### Jawaban 15

Aturan tersebut berlaku bagi satu jenis anggota, sehingga cukup disimpan sekali untuk setiap jenis. Jika batas pinjaman berubah, pembaruan tidak perlu dilakukan pada data setiap anggota.

### Jawaban 16

Gunakan DetailSirkulasi dan simpan setiap buku yang dipinjam sebagai satu baris yang merujuk transaksi. Jumlah buku dapat bertambah melalui penambahan baris, dengan tetap mengikuti batas pinjaman yang berlaku.

### Jawaban 17

Simpan pada DetailSirkulasi, yaitu detail untuk setiap buku dalam transaksi. Dengan begitu, setiap buku memiliki tanggal kembali sendiri dan dapat bernilai NULL selama belum dikembalikan.

### Jawaban 18

Alamat merupakan atribut composite yang dapat diuraikan menjadi bagian bermakna. Kolom kota yang terpisah memudahkan pengelompokan tanpa harus mengambil nama kota dari teks alamat lengkap.

### Jawaban 19

Umur merupakan atribut derived yang berubah seiring waktu. Menghitungnya dari tanggal lahir dan tanggal acuan menghasilkan umur yang sesuai tanpa perlu memperbarui angka umur secara berkala.

### Jawaban 20

Informasi sekolah ikut hilang meskipun sekolah tersebut masih ada. Ini disebut delete anomaly dan dapat dicegah dengan menyimpan informasi sekolah pada entitas tersendiri.

## Pedoman Penilaian Lisan

Gunakan skala berikut untuk setiap pertanyaan yang diberikan.

| Skor | Kriteria |
| --- | --- |
| 4 | Inti jawaban benar dan alasan atau penjelasannya sesuai dengan pertanyaan. |
| 3 | Inti jawaban benar, tetapi penjelasannya belum lengkap. |
| 2 | Sebagian konsep benar, tetapi masih ada kekeliruan penting. |
| 1 | Jawaban berkaitan dengan topik, tetapi belum menjawab inti pertanyaan. |
| 0 | Tidak menjawab atau jawaban tidak sesuai konsep. |

**Nilai akhir = (total skor yang diperoleh ÷ skor maksimal pertanyaan yang diberikan) × 100.**

Contoh: mahasiswa mendapat 3 pertanyaan dengan total skor 9 dari maksimal 12, sehingga nilainya 75. Penilaian mengutamakan pemahaman konsep; mahasiswa tidak harus menjawab panjang, menghafal redaksi kunci, atau menyebut istilah teknis jika sudah menjelaskan maknanya dengan tepat.

## Soal Praktik Tambahan — Membuat dan Mengimplementasikan ERD

Dua soal berikut dikerjakan sebagai praktik tertulis atau demonstrasi, terpisah dari 20 pertanyaan lisan. Mahasiswa membuat ERD, mengimplementasikannya menjadi tabel, lalu menjelaskan hasilnya. **Bobot: 50 poin per soal, total 100 poin praktik.** Nilai praktik dihitung terpisah dari nilai lisan.

Implementasi contoh menggunakan **SQLite** dengan foreign key diaktifkan. Mahasiswa boleh menggunakan DBMS lain dengan menyesuaikan sintaks tanpa mengubah aturan bisnis. Gunakan data fiktif untuk pengujian.

### Soal 21 — Sistem Rekam Medis Klinik

Sebuah klinik ingin mencatat pasien, dokter, kunjungan, dan obat yang diresepkan. Rancangan awal mengulang nama pasien serta dokter pada setiap kunjungan dan menyediakan kolom `obat1`, `obat2`, serta `obat3`.

Aturan bisnis untuk kasus sederhana ini:

- Setiap pasien memiliki nomor rekam medis yang unik. Data pasien meliputi nama dan tanggal lahir.
- Setiap dokter memiliki ID dan nama. Satu pasien maupun dokter dapat memiliki banyak kunjungan, termasuk belum memiliki kunjungan.
- Setiap kunjungan melibatkan tepat satu pasien dan satu dokter, serta mencatat waktu kunjungan, keluhan, dan satu ringkasan diagnosis. Pasien dapat berkunjung lebih dari sekali pada hari yang sama.
- Kunjungan dapat selesai tanpa resep atau memiliki banyak obat. Satu jenis obat dapat diresepkan pada banyak kunjungan.
- Setiap obat memiliki ID, nama, dan satuan. Untuk setiap obat dalam kunjungan, simpan jumlah dan aturan pakai. Obat yang sama hanya boleh muncul sekali dalam satu kunjungan dan jumlah harus lebih dari nol.

**Tugas:**

1. Buat ERD yang memuat entitas, atribut, PK, FK, serta kardinalitas dan partisipasi relasi. **(20 poin)**
2. Implementasikan ERD menggunakan `CREATE TABLE`, termasuk batasan unik, wajib isi, dan pemeriksaan jumlah. **(20 poin)**
3. Berikan contoh satu kunjungan dengan dua obat serta query untuk menampilkan resepnya. Jelaskan mengapa rancangan ini lebih baik daripada kolom obat berulang. **(10 poin)**

### Soal 22 — Sistem Pemesanan Tiket Bioskop

Sebuah bioskop ingin mencatat film, studio, kursi, jadwal tayang, dan pemesanan tiket. Rancangan awal menyimpan kursi pesanan dalam kolom `kursi1`, `kursi2`, dan `kursi3`.

Aturan bisnis untuk kasus sederhana ini:

- Film memiliki ID, judul, dan durasi dalam menit. Studio memiliki ID dan nama yang unik.
- Setiap kursi berada pada tepat satu studio. Nomor kursi, misalnya A1, unik dalam satu studio tetapi boleh dipakai di studio lain.
- Setiap jadwal menayangkan tepat satu film pada satu studio dan mencatat waktu mulai serta harga tiket. Film dan studio dapat memiliki banyak jadwal atau belum memiliki jadwal.
- Setiap pemesanan mencatat nama pemesan dan waktu pemesanan, berlaku untuk tepat satu jadwal, serta memuat minimal satu kursi. Satu jadwal dapat memiliki banyak pemesanan.
- Kursi yang dipesan harus berasal dari studio tempat jadwal tersebut berlangsung. Kursi yang sama tidak boleh terjual dua kali pada jadwal yang sama, tetapi boleh dijual untuk jadwal berbeda.
- Simpan harga jual per kursi saat pemesanan agar riwayat penjualan tetap benar jika harga pada jadwal berubah.
- Kasus ini hanya mencakup pemesanan yang sudah dikonfirmasi; pembayaran, pembatalan, dan pemeriksaan jadwal studio yang saling bertabrakan berada di luar cakupan soal.

**Tugas:**

1. Buat ERD yang memuat entitas, atribut, PK, FK, serta kardinalitas dan partisipasi relasi. **(20 poin)**
2. Implementasikan ERD menggunakan `CREATE TABLE`. Pastikan kursi sesuai studio dan penjualan kursi ganda pada jadwal yang sama ditolak. **(20 poin)**
3. Berikan contoh pemesanan dua kursi dan query untuk menampilkan tiketnya. Jelaskan cara rancangan mendukung pemesanan lebih dari tiga kursi. **(10 poin)**

## Jawaban Soal Praktik

### Jawaban 21 — ERD Rekam Medis

Pasien, Dokter, dan Obat menyimpan data induk. Kunjungan menyimpan kejadian pemeriksaan. DetailResep menjadi entitas asosiatif antara Kunjungan dan Obat karena jumlah serta aturan pakai bergantung pada pasangan tersebut.

```mermaid
erDiagram
    PASIEN ||--o{ KUNJUNGAN : menjalani
    DOKTER ||--o{ KUNJUNGAN : memeriksa
    KUNJUNGAN ||--o{ DETAIL_RESEP : memiliki
    OBAT ||--o{ DETAIL_RESEP : diresepkan

    PASIEN {
        int id_pasien PK
        string nomor_rm UK
        string nama
        date tanggal_lahir
    }
    DOKTER {
        int id_dokter PK
        string nama
    }
    KUNJUNGAN {
        int id_kunjungan PK
        int id_pasien FK
        int id_dokter FK
        datetime waktu_kunjungan
        string keluhan
        string diagnosis
    }
    OBAT {
        int id_obat PK
        string nama
        string satuan
    }
    DETAIL_RESEP {
        int id_kunjungan PK, FK
        int id_obat PK, FK
        int jumlah
        string aturan_pakai
    }
```

Setiap Kunjungan wajib merujuk satu Pasien dan satu Dokter. Setiap DetailResep wajib merujuk satu Kunjungan dan satu Obat. Kunjungan boleh memiliki nol detail resep. PK gabungan DetailResep adalah `(id_kunjungan, id_obat)`; tanggal kunjungan tidak dijadikan key karena pasien dapat datang beberapa kali sehari.

#### Implementasi SQL Rekam Medis

Jalankan contoh ini pada basis data latihan rekam medis yang kosong. Tanggal dan waktu disimpan sebagai teks berformat ISO pada SQLite. Pada contoh ini, jumlah obat menggunakan bilangan bulat dalam satuan obat yang dicatat.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE Pasien (
    id_pasien INTEGER PRIMARY KEY,
    nomor_rm TEXT NOT NULL UNIQUE,
    nama TEXT NOT NULL,
    tanggal_lahir TEXT NOT NULL
);

CREATE TABLE Dokter (
    id_dokter INTEGER PRIMARY KEY,
    nama TEXT NOT NULL
);

CREATE TABLE Obat (
    id_obat INTEGER PRIMARY KEY,
    nama TEXT NOT NULL,
    satuan TEXT NOT NULL
);

CREATE TABLE Kunjungan (
    id_kunjungan INTEGER PRIMARY KEY,
    id_pasien INTEGER NOT NULL,
    id_dokter INTEGER NOT NULL,
    waktu_kunjungan TEXT NOT NULL,
    keluhan TEXT NOT NULL,
    diagnosis TEXT NOT NULL,
    FOREIGN KEY (id_pasien) REFERENCES Pasien(id_pasien),
    FOREIGN KEY (id_dokter) REFERENCES Dokter(id_dokter)
);

CREATE TABLE DetailResep (
    id_kunjungan INTEGER NOT NULL,
    id_obat INTEGER NOT NULL,
    jumlah INTEGER NOT NULL CHECK (jumlah > 0),
    aturan_pakai TEXT NOT NULL,
    PRIMARY KEY (id_kunjungan, id_obat),
    FOREIGN KEY (id_kunjungan) REFERENCES Kunjungan(id_kunjungan),
    FOREIGN KEY (id_obat) REFERENCES Obat(id_obat)
);

INSERT INTO Pasien VALUES (1, 'RM001', 'Pasien Contoh', '2000-05-12');
INSERT INTO Dokter VALUES (1, 'Dokter Contoh');
INSERT INTO Obat VALUES
    (1, 'Obat Simulasi A', 'tablet'),
    (2, 'Obat Simulasi B', 'botol');
INSERT INTO Kunjungan VALUES
    (1, 1, 1, '2026-09-17 09:00:00',
     'Keluhan simulasi', 'Diagnosis simulasi');
INSERT INTO DetailResep VALUES
    (1, 1, 6, 'Aturan pakai simulasi A'),
    (1, 2, 1, 'Aturan pakai simulasi B');

SELECT k.id_kunjungan, k.waktu_kunjungan,
       p.nomor_rm, p.nama AS pasien, d.nama AS dokter,
       o.nama AS obat, r.jumlah, o.satuan, r.aturan_pakai
FROM Kunjungan AS k
JOIN Pasien AS p ON p.id_pasien = k.id_pasien
JOIN Dokter AS d ON d.id_dokter = k.id_dokter
JOIN DetailResep AS r ON r.id_kunjungan = k.id_kunjungan
JOIN Obat AS o ON o.id_obat = r.id_obat
WHERE k.id_kunjungan = 1
ORDER BY o.id_obat;
```

Query menghasilkan dua baris obat untuk kunjungan yang sama. Jumlah obat dapat bertambah dengan menambah baris DetailResep. Nama pasien, dokter, dan obat tidak perlu disalin ke setiap detail. Aturan pakai berada pada detail karena dapat berbeda antarkunjungan meskipun obatnya sama.

**Pemeriksaan hasil:** pasangan kunjungan–obat yang sama harus ditolak jika dimasukkan ulang; jumlah nol harus ditolak; referensi pasien, dokter, atau obat yang tidak ada harus ditolak. Kunjungan tanpa DetailResep tetap diperbolehkan dan tidak muncul pada query resep di atas.

### Jawaban 22 — ERD Bioskop

Kursi diidentifikasi oleh gabungan studio dan nomor kursi. Jadwal menyatakan kejadian penayangan, sedangkan DetailPemesanan menyimpan setiap kursi yang terjual. Diagram berikut menggambarkan model relasional; atribut tambahan pada detail digunakan untuk menerapkan FK gabungan dan batasan keunikan.

```mermaid
erDiagram
    FILM ||--o{ JADWAL : ditayangkan
    STUDIO ||--o{ JADWAL : digunakan
    STUDIO ||--o{ KURSI : memiliki
    JADWAL ||--o{ PEMESANAN : dipesan
    PEMESANAN ||--|{ DETAIL_PEMESANAN : memuat
    KURSI ||--o{ DETAIL_PEMESANAN : terjual

    FILM {
        int id_film PK
        string judul
        int durasi_menit
    }
    STUDIO {
        int id_studio PK
        string nama UK
    }
    KURSI {
        int id_studio PK, FK
        string nomor_kursi PK
    }
    JADWAL {
        int id_jadwal PK
        int id_film FK
        int id_studio FK
        datetime waktu_mulai
        int harga_tiket
    }
    PEMESANAN {
        int id_pemesanan PK
        int id_jadwal FK
        string nama_pemesan
        datetime waktu_pemesanan
    }
    DETAIL_PEMESANAN {
        int id_pemesanan PK, FK
        string nomor_kursi PK, FK
        int id_jadwal FK
        int id_studio FK
        int harga_jual
    }
```

Setiap Jadwal terkait tepat satu Film dan satu Studio. Setiap Pemesanan terkait tepat satu Jadwal dan wajib memiliki minimal satu DetailPemesanan. Setiap detail terkait tepat satu Pemesanan dan satu Kursi. Satu Kursi dapat muncul dalam banyak detail sepanjang jadwalnya berbeda.

#### Implementasi SQL Bioskop

Jalankan contoh berikut pada basis data latihan bioskop yang kosong. Harga disimpan sebagai bilangan bulat rupiah. Nomor kursi hanya unik dalam studio, sehingga `A1` di studio 1 berbeda dari `A1` di studio 2.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE Film (
    id_film INTEGER PRIMARY KEY,
    judul TEXT NOT NULL,
    durasi_menit INTEGER NOT NULL CHECK (durasi_menit > 0)
);

CREATE TABLE Studio (
    id_studio INTEGER PRIMARY KEY,
    nama TEXT NOT NULL UNIQUE
);

CREATE TABLE Kursi (
    id_studio INTEGER NOT NULL,
    nomor_kursi TEXT NOT NULL,
    PRIMARY KEY (id_studio, nomor_kursi),
    FOREIGN KEY (id_studio) REFERENCES Studio(id_studio)
);

CREATE TABLE Jadwal (
    id_jadwal INTEGER PRIMARY KEY,
    id_film INTEGER NOT NULL,
    id_studio INTEGER NOT NULL,
    waktu_mulai TEXT NOT NULL,
    harga_tiket INTEGER NOT NULL CHECK (harga_tiket >= 0),
    UNIQUE (id_jadwal, id_studio),
    FOREIGN KEY (id_film) REFERENCES Film(id_film),
    FOREIGN KEY (id_studio) REFERENCES Studio(id_studio)
);

CREATE TABLE Pemesanan (
    id_pemesanan INTEGER PRIMARY KEY,
    id_jadwal INTEGER NOT NULL,
    nama_pemesan TEXT NOT NULL,
    waktu_pemesanan TEXT NOT NULL,
    UNIQUE (id_pemesanan, id_jadwal),
    FOREIGN KEY (id_jadwal) REFERENCES Jadwal(id_jadwal)
);

CREATE TABLE DetailPemesanan (
    id_pemesanan INTEGER NOT NULL,
    nomor_kursi TEXT NOT NULL,
    id_jadwal INTEGER NOT NULL,
    id_studio INTEGER NOT NULL,
    harga_jual INTEGER NOT NULL CHECK (harga_jual >= 0),
    PRIMARY KEY (id_pemesanan, nomor_kursi),
    UNIQUE (id_jadwal, id_studio, nomor_kursi),
    FOREIGN KEY (id_pemesanan, id_jadwal)
        REFERENCES Pemesanan(id_pemesanan, id_jadwal),
    FOREIGN KEY (id_jadwal, id_studio)
        REFERENCES Jadwal(id_jadwal, id_studio),
    FOREIGN KEY (id_studio, nomor_kursi)
        REFERENCES Kursi(id_studio, nomor_kursi)
);

INSERT INTO Film VALUES (1, 'Petualangan Data', 100);
INSERT INTO Studio VALUES (1, 'Studio 1');
INSERT INTO Kursi VALUES (1, 'A1'), (1, 'A2'), (1, 'A3'), (1, 'A4');
INSERT INTO Jadwal VALUES
    (1, 1, 1, '2026-09-17 19:00:00', 45000);

BEGIN TRANSACTION;
INSERT INTO Pemesanan VALUES
    (1, 1, 'Pemesan Contoh', '2026-09-17 15:00:00');
INSERT INTO DetailPemesanan
    (id_pemesanan, nomor_kursi, id_jadwal, id_studio, harga_jual)
VALUES
    (1, 'A1', 1, 1, 45000),
    (1, 'A2', 1, 1, 45000);
COMMIT;

SELECT p.id_pemesanan, p.nama_pemesan,
       f.judul, s.nama AS studio, j.waktu_mulai,
       dp.nomor_kursi, dp.harga_jual
FROM Pemesanan AS p
JOIN Jadwal AS j ON j.id_jadwal = p.id_jadwal
JOIN Film AS f ON f.id_film = j.id_film
JOIN Studio AS s ON s.id_studio = j.id_studio
JOIN DetailPemesanan AS dp ON dp.id_pemesanan = p.id_pemesanan
WHERE p.id_pemesanan = 1
ORDER BY dp.nomor_kursi;
```

Query menghasilkan dua tiket, yaitu kursi A1 dan A2, masing-masing seharga Rp45.000. Empat kursi dapat dipesan dengan empat baris detail tanpa menambah kolom. Total harga pesanan dapat dihitung dari penjumlahan `harga_jual` pada seluruh detailnya.

**Alasan penggunaan constraint:**

- FK gabungan `(id_pemesanan, id_jadwal)` memastikan detail mengikuti jadwal pada pemesanan.
- FK gabungan `(id_jadwal, id_studio)` memastikan studio pada detail sesuai dengan studio jadwal.
- FK gabungan `(id_studio, nomor_kursi)` memastikan kursi benar-benar tersedia sebagai data kursi di studio tersebut.
- UNIQUE `(id_jadwal, id_studio, nomor_kursi)` mencegah dua pemesanan menjual kursi yang sama pada jadwal yang sama.
- UNIQUE gabungan pada tabel induk Jadwal dan Pemesanan disediakan sebagai target FK gabungan. ID tunggal tetap menjadi PK masing-masing.

`id_jadwal` dan `id_studio` pada detail merupakan pengulangan terkontrol untuk menegakkan batasan melalui FK gabungan. Nilainya tidak boleh berbeda dari data induk. Alternatif rancangan tanpa pengulangan ini dapat diterima jika memiliki mekanisme lain yang benar untuk menjamin aturan yang sama.

**Batas implementasi:** FK tidak menjamin pemesanan memiliki minimal satu detail. Proses aplikasi harus menyimpan header dan detail dalam satu transaksi, memeriksa bahwa sedikitnya satu detail tersimpan sebelum COMMIT, dan melakukan ROLLBACK jika terjadi kegagalan. Proses perubahan data juga harus mencegah penghapusan detail terakhir dari pemesanan yang tetap dikonfirmasi. Contoh SQL di atas membuat dua detail, tetapi belum merupakan prosedur aplikasi untuk seluruh kondisi tersebut.

**Pemeriksaan hasil:** penjualan ulang A1 pada jadwal 1 harus ditolak; kursi dari studio berbeda harus ditolak; detail dengan jadwal berbeda dari pemesanan harus ditolak. A1 boleh dijual lagi pada jadwal lain di studio yang sama. Perubahan `harga_tiket` pada Jadwal tidak mengubah `harga_jual` tiket yang sudah dicatat.

## Pedoman Penilaian Praktik

Gunakan pembagian berikut untuk masing-masing soal praktik.

| Komponen | Poin maksimal |
| --- | ---: |
| Entitas dan atribut sesuai kebutuhan | 8 |
| PK, FK, kardinalitas, dan partisipasi ERD tepat | 12 |
| Tabel SQL sesuai ERD dan berhasil dibuat | 10 |
| Constraint memenuhi aturan bisnis yang diminta | 10 |
| Contoh data dan query menghasilkan keluaran yang benar | 6 |
| Penjelasan manfaat optimasi sesuai kasus | 4 |
| **Total per soal** | **50** |

Rancangan alternatif dapat diterima selama konsisten dengan aturan bisnis. Untuk bioskop, penjelasan mekanisme menjaga minimal satu detail merupakan bagian penilaian pemenuhan aturan bisnis.
