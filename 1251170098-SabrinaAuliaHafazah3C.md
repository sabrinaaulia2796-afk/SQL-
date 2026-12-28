# SQL CHECK, SQL DEFAULT, SQL CREATE INDEX 

**1.SQL CHECK**

SQL Check, adalah perintah atau batasan (constraint) dalam sql yang dipakai untuk memastikan data yang dimasukkan ke dalam suatu kolom memenuhi kondisi tertentu. Check memeriksa apakah datanya memenuhi kondisi TRUE (benar) atau FALSE (salah). Kalau data memenuhi kondisi (TRUE), data bisa dijalankan, kalau data memenuhi kondisi (FALSE) salah proses INSERT/UPDATE nya dibatalkan dan errorr. 

Contoh check constraint 

**Check constrain pada CREATE TABLE**

Perintah SQL di bawah ini dipakai untuk membuat CHECK Constraint pada kolom "Age" saat tabel "Mahasiswa" dibuat. Dicontoh, CHECK Constraint berfungsi untuk memastikan nilai pada kolom "Age" harus mempunyai nilai 18 atau lebih 


    CREATE TABLE Mahasiswa 

          ID int PRIMARY KEY, 

          Name varchar(100) NOT NULL, 

          Age int CHECK (Age >=19)

      );

**Memberikan nama CHECK Constraint**

Check constraint juga bisa diberikan nama dan menentukan constraint pada beberapa kolom 

      CREATE TABLE Mahasiswa

            ID int PRIMARY KEY, 

            Name varchar(100) NOT NULL, 

            Age int

            IPK DECIMAL(3,2)

            CONSTRAINT chk_Mahasiswa

            CHECK (Age >=19 AND IPK <=4.00)

      );

**Check Constraint pada ALTER TABLE**

Kalau tabel sudah dibuat sebelumnya, Check constraint masih dapat ditambahkan menggunakan perintah ALTER TABLE

        ALTER TABLE Mahasiswa 

        ADD CHECK (Umur >=19);

**Memberikan nama pada Check constraint beberapa kolom**

Untuk memberikan nama pada CHECK Constraint sekaligus menerapkan aturan pada beberapa kolom, bisa menggunakan sintaks ini: 

        ALTER TABLE Mahasiswa 

        ADD CONSTRAINT chk_MahasiswaAge CHECK (Age >= 19 AND IPK = 4.00);

**Menghapus check constraint**

Check constraint yang dibuat bisa dihapus menggunakan perintah dibawah ini:

        ALTER TABLE Mahasiswa 

        DROP CHECK chk_Mahasiswa;

**2.SQL DEFAULT**

Adalah aturan yang dipakai untuk memberikan nilai secara otomatis pada suatu kolom jika pengguna tidak memasukkan niilai tertentu. Nilai default tersebut akan diberikan kepada setiap data baru yang dimasukkan jika tidak ada nilai yang ditentukan oleh pengguna. 

**Default Constraint pada CREATE TABLE** 

Default constraint bisa ditambahkan ketika membuat tabel menggunakan perintah CREATE TABLE. Contoh dibawah ini menetapkan nilai default pada kolom 'Status' pada kolom 'Mahasiswa' 

        CREATE TABLE Mahasiswa ( 

              ID int PRIMARY KEY, 

              Name varchar(100) NOT NULL, 

              Umur int, 

              Status varchar(50) DEFAULT 'Aktif'
        );

Defaut Constraint juga bisa dipakai untuk memasukkan nilai yang berasal dari sistem, menggunakan fungsi seperti CURRENT_DATE()

        CREATE TABLE Mahasiswa (

              ID int PRIMARY KEY, 

              Name varchar(100) NOT NULL, 

              NIM int NOT NULL, 

              RegistrationDate date DEFAULT CAST (GETDATE() AS date)
        );

**DEFAULT Constraint pada ALTER TABLE**

        ALTER TABLE Mahasiswa 

        ADD CONSTRAINT df_Status DEFAULT 'Aktif' FOR Status;

**Mengapus DEFAULT CONSTRAINT**

Default constraint yang sudah dibuat bis dihapus jika tidak diperlukan lagi. 

**Untuk MySQL** 

        ALTER TABLE Mahasiswa 

        ALTER Status DROP DEFAULT;

**Untuk SQL server**

      ALTER TABLE Mahasiswa 

      DROP CONSTRAINT df_Status;

**3. SQL CREATE INDEX**

Create index dipakai untuk membuat indeks pada tabel dalam database untuk mempercepat pengambilan data (data retrieval). Pengguna tidak dapat melihat indeks karena hanya dipakai untuk mempercepat pencarian. Memperbarui tabel yang mempunyai indeks butuh waktu yang lebih lama dibandingkan tabel tanpa indeks kaena indeksnya juga mesti diperbarui. 

**Jenis-jenis index**

1.Create index -- yaitu membuat index non-unique (nilai duplikat diperbolehkan)

2. Create unique index -- yaitu mmebuat nilai indeks unique (nilai duplikat yang tidak diboolehkan)

**CREATE INDEX sintaks**

        CREATE INDEX idx_Name

        ON Mahasiswa (Name)

**CREATE UNIQUE INDEX**

        CREATE UNIQUE INDEX idx_NIM 

        ON Mahasiswa (NIM)

**CREATE INDEX pada satu kolom** 

Membuat indeks non-unique bernama idx_name pada kolom name dalam tabel Mahasiswa untuk membantu percepat pencarian data berdasarkan nama mahasiswa. 

        CREATE INDEX idx_name 

        ON Mahasiswa (Name);

**CREATE INDEX pada dua kolom**

Membuat indeks non-unique bernama idx_name_nim pada kombinasi kolom name dan NIM dalam tabel Mahasiswa

        CREATE INDEX idx_name_nim 

        ON Mahasiswa (Name, NIM)

**Mengahpus Index**

SQL server :

        DROP INDEX Mahasiswa.idx_name;

MySQL : 

        ALTER  TABLE Mahasiswa 

        DROP INDEX idx_name;

  ---
date: 2026-12-24T09:00:00+07:00
title: SQL CHECK, SQL DEFAULT, SQL CREATE INDEX 
group: 3C
sorts: 1
terms: "programing"
owner: Sabrina Aulia Hafazah
description: "content description"
---

## General
SQL mempunyai beberapa fitur yang dapat digunakan untuk mengatur data dalam sebuah database. Selain perintah untuk menambahkan, mengubah, dan menghapus data, SQL juga menyediakan constraint dan index yang membantu pengelolaan tabel. Pada materi ini terdapat tiga pembahasan, yaitu SQL CHECK, SQL DEFAULT, dan SQL CREATE INDEX. 

**SQL CHECK** digunakan untuk memberikan batasan terhadap data yang dimasukkan ke dalam tabel.

**SQL Default** berfungsi memberikan nilai secara otomatis apabila pengguna tidak menentukann nilai pada kolom tertentu.

**SQL CREATE INDEX** digunakan untuk membuat indeks agar pencarian data dalam tabel dapat dilakukan dengan lebih cepat. 

## Attribute
**1.SQL CHECK**

SQL CHECK memiliki beberapa karakteristik dalam penggunannya, yaitu: 

-digunakan untuk membatasi nilai yang dapat dimasukkan ke dalam kolom

-memiliki kondisi tertentu yang haru dipenuhi oleh data

-bisa diterapkan pada satu kolom maupun beberapa kolom sekaligus

-dapat ditambahkan ketika membuat tabel menggunakan CREATE TABLE.

-bisa ditambahkan atau dihapus pada tabel yang sudah ada menggunakan ALTER TABLE 

**2.SQL DEFAULT**

SQL DEFAULT memiliki beberapa karakteristik yaitu : 

-memberikan nilai secara otomatis ketika pengguna tidak menentukan nilai suatu kolom

-nilai default dapat berupa teks, angka, maupun tanggal.

-bisa digunakann ketika membuat tabel baru

-bisa ditambahkan atau diubah pada tabel yang sudah dibuat

-setiap database mempunyai aturan sintaks yang mungkin berbeda dalam mengatur DEFAULT. 

**3.SQL CREATE INDEX**

Mempunyai karakteristik berikut :

-digunakan untuk membantu mempercepat pencarian data

-indeks dapat dibuat berdasarkan satu kolom atau gabungan beberapa kolom

-memiliki jenis non-unique index dan unique index

-membutuhkan ruang penyimpanan tambahan 

-dapat mempengaruhi kecepatan proses, penambahan, perubahan, dan penghapusan data karena indeks, juga perlu diperbarui 

## Example

Berikut 5 contoh penggunaan SQL Check, SQL Default, dan SQL Create Index 

###  code snipet 1 -- CHECK CONSTRAINT pada CREATE TABEL 

Pada contoh ini cara membuat CHECK Constraint ketika tabel dibuat. Pada contoh ini, kolom 'Age' mempuunyai batasan usia mahasiswa harus minimal 19 tahun 

        CREATE TABLE Mahasiswa 

                ID int PRIMARY KEY, 

                Name varchar(100) NOT NULL, 

                Age int CHECK (Age >= 19)

        );        

###  code snipet 2 -- DEFAULT Constraint pada CREATE TABLE

Contoh dibawah ini membuat tabel Mahasiswa dengan nilai default aktif pada kolom Status. Kalau pengguna tidak memasukkan nilai status ketika menambahkan data, sistem akan menggunakan nilai aktif 

        CREATE TABLE (

                ID int PRIMARY KEY, 

                Name varchar(100) NOT NULL, 

                Umur int, 

                Status varchar(50) DEFAULT 'Aktif'

        );

###  code snipet 3 -- SQL CREATE INDEX  pada satu kolom 

Contoh berikut membuat indeks bernama idx_name pada kolom Name dalam tabel Mahasiswa. Indeks ini membantu mempercepat pencarian berdasarkan nama Mahasiswa 

            CREATE INDEX idx_name

            ON Mahasiswa (Name);

    indeks ini termasuk non-unique index sehingga nilai yang sama tetap diperbolehkan.

###  code snipet 4 -- SQL CREATE UNIQUE INDEX 

contoh berikut membuat indeks unik pada kolom NIM. Indeks ini memastikan bahwa setiap mahasiswa memiliki NIM yang berbeda.

        CREATE UNIQUE INDEX idx_NIM

        ON Mahasiswa (NIM) 

###  code snipet 5 --SQL Alter table untuk menambahkan Check dan Default 

contoh berikut menggunakan ALTER TABLE untuk menambahkan constraint pada tabel yang sudah dibuat sebelumnya

        ALTER TABLE Mahasiswa

        ADD CONSTRAINT chk_MahasiswaAge 

        CHECK (Age >= 19);

        ALTER TABLE Mahasiswa 

        ADD CONSTRAINT df_Status

        DEFAULT 'Aktif' FOR Status; 

## Security and Privacy

**SQL CHECK** 

-membantu mencegah masuknya data yang tidak sesuai dengan aturan

-mengurangi kesalahan input, misal salah input umur

-membantu menjaga validitas data yang disimpan 

**SQL DEAFULT**

-menghindari kolom tertentu tidak memiliki nilai ketikan nilai otomatis diperlukan

-membantu menjaga konsistensi data

-nilai default tidak boleh dianggap sebagai pengganti validasi keamanan

**SQL CREATE INDEX**

-indeks bisa meningkatkan efisiensi pencarian data 

-indeks bisa menyimpan salinan nilai kolom dan informasi lokasi baris sehingga membutuhkan ruang penyimpnan tambahan 

-pengaturan hak akses terhadap database tetap diperlukan agar pengguna yang tidak berwenang tidak dapat mengakses atau mengubah data 

## Technical Summary

**SQL CHECK**, memvalidasi data berdasarkan kondisi tertentu 

**SQL DEFAULT**, memberikan nilai otomatis pada kolom

**SQL CREATE INDEX**, mempercepat pencarian dan pengambilan data 

**SQL UNIQUE INDEX**, memastikan nilai indeks tidak duplikat

**SQL ALTER TABLE** mengubah struktur tabel 

**SQL DROP INDEX**, menghapus indeks 

## Spesifications

**1.SQL CHECK**

-menggunakan ekspresi logika untuk memeriksa nilai

-menggunakan operator perbandingan seperti =, >, <, >=, dan <=

-bisa menggabungkan beberapa kondisi menggunakan AND dan OR. 

-bisa diterapkan pada satu atau lebih kolom

**2.SQL DEAFULT**

-mendukung nilai default berupa ngka, teks, dan tanggal sesuai tipe data kolom

-perilaku ketika nilai NULL dimasukkan bergantung pada perintah INSERT dan definisi kolom

**3.SQL CREATE INDEX**

-mendukung indeks satu kolom

-mendukung unique dan no-unique index

- memerlukan ruang penyimpanan tambahan

- -kinerja indeks dipengaruhi oleh jumlah data, struktur indeks, dan pola pencarianl;

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2


      




  




  
