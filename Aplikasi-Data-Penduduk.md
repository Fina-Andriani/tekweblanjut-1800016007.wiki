Pertama membuat project baru dengan nama arsip-penduduk  menggunakan command line(cmd)
 
Selanjutnya Membuka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

 
Kemudian, memasang template dengan menggunakan material desain , yaitu menggunakan perintah ng add @angular/material
Kemudian MD akan  memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

 
Lalu, menerapkan template dalam aplikasi, Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

 
 
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
 
Menambahkan CSS pada file app.component.css dengan kode berikut ini:

 
Menambahkan button pada app.component.html didalam Toolbar 
Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama penduduk.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
 
Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
 
Tampilan akan seperti berikut
 
Pada app.component.html dengan struktur berikut
 
Tampilan seperti berikut
 
Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 
Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
 

Membuat desain HTML untuk menambahkan data penduduk baru. Pada file tambah-data/tambah-data.component.html buatlah kode HTML berikut: 
 
Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
 

Tampilan tambah data baru 
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 

Mambahkan kode HTML berikut ini pada detail-data.component.html: 
Komponen DetailData akan secara otomatis masuk ke app.module.ts
 
Mambahkan komponen DetailDataComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetaiDataComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
 
Kemudian panggil fungsi detailData() melalui tombol DETAIL pada list menu.
 
Tampilan detail data
 



**selanjutnya** membuat form login
![1](https://user-images.githubusercontent.com/62319630/88450138-ec0d9f80-ce76-11ea-9a18-2cc7d19b20bd.JPG)
![2](https://user-images.githubusercontent.com/62319630/88450139-edd76300-ce76-11ea-833d-654ebf07473a.JPG)
![3](https://user-images.githubusercontent.com/62319630/88450140-ee6ff980-ce76-11ea-8f85-078ddc8256ba.JPG)
![4](https://user-images.githubusercontent.com/62319630/88450141-efa12680-ce76-11ea-870f-0499c57ef665.JPG)
![5](https://user-images.githubusercontent.com/62319630/88450142-efa12680-ce76-11ea-8d09-0da3800a9fdd.JPG)
![6](https://user-images.githubusercontent.com/62319630/88450143-f0d25380-ce76-11ea-9115-556e866835d4.JPG)
![7](https://user-images.githubusercontent.com/62319630/88450144-f16aea00-ce76-11ea-8f3a-1292f8f8271c.JPG)
