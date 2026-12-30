# Kuis Week 12 - Join Query

## Tabel yang Digunakan

```sql
CREATE TABLE mahasiswa (
    nim        VARCHAR(10) PRIMARY KEY,
    nama       VARCHAR(50) NOT NULL,
    angkatan   INT NOT NULL,
    prodi      VARCHAR(30) NOT NULL
);

CREATE TABLE mata_kuliah (
    kode_mk    VARCHAR(10) PRIMARY KEY,
    nama_mk    VARCHAR(50) NOT NULL,
    sks        INT NOT NULL
);

CREATE TABLE krs (
    id_krs     INT AUTO_INCREMENT PRIMARY KEY,
    nim        VARCHAR(10) NOT NULL,
    kode_mk    VARCHAR(10) NOT NULL,
    semester   VARCHAR(10) NOT NULL,
    nilai      CHAR(2),
    FOREIGN KEY (nim)     REFERENCES mahasiswa(nim),
    FOREIGN KEY (kode_mk) REFERENCES mata_kuliah(kode_mk)
);
```

Relasi: satu mahasiswa mengambil banyak mata kuliah, dan satu mata kuliah diambil banyak mahasiswa (banyak-ke-banyak, dijembatani tabel `krs`).

## Data Awal

```sql
INSERT INTO mahasiswa VALUES
('2101001', 'Andi Pratama',   2021, 'Informatika'),
('2101002', 'Budi Santoso',   2021, 'Sistem Informasi'),
('2202003', 'Citra Lestari',  2022, 'Informatika'),
('2303004', 'Dewi Anggraini', 2023, 'Sistem Informasi');

INSERT INTO mata_kuliah VALUES
('IF101', 'Basis Data',       3),
('IF102', 'Pemrograman Web',  3),
('IF103', 'Algoritma',        4),
('SI101', 'Analisis Sistem',  2);

INSERT INTO krs (nim, kode_mk, semester, nilai) VALUES
('2101001', 'IF101', 'Ganjil 2023', 'A'),
('2101001', 'IF102', 'Ganjil 2023', 'B'),
('2101002', 'SI101', 'Ganjil 2023', 'A'),
('2202003', 'IF101', 'Genap 2024',  NULL),
('2202003', 'IF103', 'Genap 2024',  'B'),
('2303004', 'SI101', 'Genap 2024',  'C');
```

## Soal

**Soal 1 (Create)**
Tambahkan mahasiswa baru dengan NIM `2404005`, nama `Eka Putri`, angkatan `2024`, dan prodi `Informatika`.

**Soal 2 (Read - INNER JOIN)**
Tampilkan NIM, nama mahasiswa, kode mata kuliah, dan nama mata kuliah untuk seluruh data KRS. Urutkan berdasarkan NIM.

**Soal 3 (Read - JOIN tiga tabel)**
Tampilkan nama mahasiswa, nama mata kuliah, semester, dan nilai untuk mahasiswa dengan prodi `Informatika`.

**Soal 4 (Read - LEFT JOIN)**
Tampilkan seluruh mahasiswa beserta mata kuliah yang diambilnya. Mahasiswa yang belum mengambil KRS tetap harus tampil (kolom mata kuliah bernilai NULL).

**Soal 5 (Read - agregasi dengan JOIN)**
Tampilkan nama mahasiswa dan jumlah total SKS yang diambilnya. Hanya tampilkan mahasiswa dengan total SKS lebih dari 3.

**Soal 6 (Read - data tidak berpasangan)**
Tampilkan nama mata kuliah yang belum pernah diambil oleh siapa pun.

**Soal 7 (Update)**
Ubah nilai mahasiswa `2202003` pada mata kuliah `IF101` menjadi `A`.

**Soal 8 (Update dengan JOIN)**
Ubah nilai menjadi `A` untuk seluruh mahasiswa berprodi `Sistem Informasi` yang mengambil mata kuliah `SI101`.

**Soal 9 (Delete)**
Hapus seluruh data KRS milik mahasiswa `2303004`.

**Soal 10 (Delete dengan JOIN)**
Hapus data KRS untuk mata kuliah yang memiliki SKS = 2.

## Kunci Jawaban

**1.**

```sql
INSERT INTO mahasiswa (nim, nama, angkatan, prodi)
VALUES ('2404005', 'Eka Putri', 2024, 'Informatika');
```

**2.**

```sql
SELECT m.nim, m.nama, mk.kode_mk, mk.nama_mk
FROM krs k
INNER JOIN mahasiswa m     ON k.nim = m.nim
INNER JOIN mata_kuliah mk  ON k.kode_mk = mk.kode_mk
ORDER BY m.nim;
```

**3.**

```sql
SELECT m.nama, mk.nama_mk, k.semester, k.nilai
FROM mahasiswa m
JOIN krs k          ON m.nim = k.nim
JOIN mata_kuliah mk ON k.kode_mk = mk.kode_mk
WHERE m.prodi = 'Informatika';
```

**4.**

```sql
SELECT m.nim, m.nama, mk.nama_mk
FROM mahasiswa m
LEFT JOIN krs k          ON m.nim = k.nim
LEFT JOIN mata_kuliah mk ON k.kode_mk = mk.kode_mk;
```

**5.**

```sql
SELECT m.nama, SUM(mk.sks) AS total_sks
FROM mahasiswa m
JOIN krs k          ON m.nim = k.nim
JOIN mata_kuliah mk ON k.kode_mk = mk.kode_mk
GROUP BY m.nim, m.nama
HAVING SUM(mk.sks) > 3;
```

**6.**

```sql
SELECT mk.nama_mk
FROM mata_kuliah mk
LEFT JOIN krs k ON mk.kode_mk = k.kode_mk
WHERE k.id_krs IS NULL;
```

**7.**

```sql
UPDATE krs
SET nilai = 'A'
WHERE nim = '2202003' AND kode_mk = 'IF101';
```

**8.**

```sql
UPDATE krs k
JOIN mahasiswa m ON k.nim = m.nim
SET k.nilai = 'A'
WHERE m.prodi = 'Sistem Informasi' AND k.kode_mk = 'SI101';
```

**9.**

```sql
DELETE FROM krs
WHERE nim = '2303004';
```

**10.**

```sql
DELETE k
FROM krs k
JOIN mata_kuliah mk ON k.kode_mk = mk.kode_mk
WHERE mk.sks = 2;
```

> Catatan: sintaks `UPDATE ... JOIN` dan `DELETE ... JOIN` pada soal 8 dan 10 adalah sintaks MySQL. Untuk PostgreSQL gunakan `UPDATE ... FROM` atau `DELETE ... USING`.
