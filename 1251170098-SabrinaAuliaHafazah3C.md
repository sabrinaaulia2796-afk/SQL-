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

        




  




  
