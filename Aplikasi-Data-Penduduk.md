Pertama membuat project baru dengan nama arsip-penduduk  menggunakan command line(cmd)
 ![1](https://user-images.githubusercontent.com/62319630/88451106-67bf1a80-ce7e-11ea-8dec-457455d79795.JPG)
Selanjutnya Membuka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![2](https://user-images.githubusercontent.com/62319630/88451107-6988de00-ce7e-11ea-9830-65d355c83be7.JPG)
 
Kemudian, memasang template dengan menggunakan material desain , yaitu menggunakan perintah ng add @angular/material
Kemudian MD akan  memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.
![3](https://user-images.githubusercontent.com/62319630/88451108-6a217480-ce7e-11ea-8d43-26b4299e2f2d.JPG)
 
Lalu, menerapkan template dalam aplikasi, Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![4](https://user-images.githubusercontent.com/62319630/88451109-6aba0b00-ce7e-11ea-9c6a-1c15b7f13db9.JPG)
![5](https://user-images.githubusercontent.com/62319630/88451110-6b52a180-ce7e-11ea-9df7-3d8f93da6956.JPG)
 
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
![6](https://user-images.githubusercontent.com/62319630/88451111-6beb3800-ce7e-11ea-83aa-3489893d65b1.JPG)
Menambahkan CSS pada file app.component.css dengan kode berikut ini:
![7](https://user-images.githubusercontent.com/62319630/88451113-6c83ce80-ce7e-11ea-8196-bbb2ca3c3d96.JPG)
 
Menambahkan button pada app.component.html didalam Toolbar 
![8](https://user-images.githubusercontent.com/62319630/88451114-6db4fb80-ce7e-11ea-82a4-4075ca2ee364.JPG)
Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama penduduk.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![9](https://user-images.githubusercontent.com/62319630/88451115-6e4d9200-ce7e-11ea-8a4f-58f03ed34844.JPG)
Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
 ![10](https://user-images.githubusercontent.com/62319630/88451117-6ee62880-ce7e-11ea-8cab-31c7855e1a4d.JPG)
Tampilan akan seperti berikut
 ![11](https://user-images.githubusercontent.com/62319630/88451118-6f7ebf00-ce7e-11ea-9172-1c3ca42d7939.JPG)
Pada app.component.html dengan struktur berikut
 ![12](https://user-images.githubusercontent.com/62319630/88451119-70afec00-ce7e-11ea-91b0-a91237d6fec3.JPG)
Tampilan seperti berikut
 ![13](https://user-images.githubusercontent.com/62319630/88451122-71e11900-ce7e-11ea-91c2-0e290fe50fbb.JPG)
Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 ![14](https://user-images.githubusercontent.com/62319630/88451123-73124600-ce7e-11ea-9f37-c3e44e2b7ee3.JPG)
Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
 ![15](https://user-images.githubusercontent.com/62319630/88451125-73aadc80-ce7e-11ea-984b-44f94bd9c126.JPG)

Membuat desain HTML untuk menambahkan data penduduk baru. Pada file tambah-data/tambah-data.component.html buatlah kode HTML berikut: 
 ![16](https://user-images.githubusercontent.com/62319630/88451126-74437300-ce7e-11ea-9d89-3e6ea9b6a9f7.JPG)
Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
 ![17](https://user-images.githubusercontent.com/62319630/88451128-74dc0980-ce7e-11ea-8377-24de642464b7.JPG)

Tampilan tambah data baru 
![18](https://user-images.githubusercontent.com/62319630/88451129-7574a000-ce7e-11ea-8b9d-eae9174c3a2d.JPG)
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 ![19](https://user-images.githubusercontent.com/62319630/88451130-76a5cd00-ce7e-11ea-924f-fa91c97145ff.JPG)

Menambahkan kode HTML berikut ini pada detail-data.component.html: 
![20](https://user-images.githubusercontent.com/62319630/88451131-773e6380-ce7e-11ea-83ca-a393044fce87.JPG)
Komponen DetailData akan secara otomatis masuk ke app.module.ts
 ![21](https://user-images.githubusercontent.com/62319630/88451132-77d6fa00-ce7e-11ea-8f69-aea4aed0045a.JPG)
Mambahkan komponen DetailDataComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetaiDataComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
 ![22](https://user-images.githubusercontent.com/62319630/88451133-786f9080-ce7e-11ea-84fa-0477275e2daf.JPG)
Kemudian panggil fungsi detailData() melalui tombol DETAIL pada list menu.
 ![23](https://user-images.githubusercontent.com/62319630/88451134-79082700-ce7e-11ea-9733-ebb44021ac47.JPG)
Tampilan detail data
 ![24](https://user-images.githubusercontent.com/62319630/88451135-79a0bd80-ce7e-11ea-8cae-6a6c45a2e806.JPG)



**selanjutnya** membuat form login
![1](https://user-images.githubusercontent.com/62319630/88450138-ec0d9f80-ce76-11ea-9a18-2cc7d19b20bd.JPG)
![2](https://user-images.githubusercontent.com/62319630/88450139-edd76300-ce76-11ea-833d-654ebf07473a.JPG)
![3](https://user-images.githubusercontent.com/62319630/88450140-ee6ff980-ce76-11ea-8f85-078ddc8256ba.JPG)
![4](https://user-images.githubusercontent.com/62319630/88450141-efa12680-ce76-11ea-870f-0499c57ef665.JPG)
![5](https://user-images.githubusercontent.com/62319630/88450142-efa12680-ce76-11ea-8d09-0da3800a9fdd.JPG)
![6](https://user-images.githubusercontent.com/62319630/88450143-f0d25380-ce76-11ea-9115-556e866835d4.JPG)
![7](https://user-images.githubusercontent.com/62319630/88450144-f16aea00-ce76-11ea-8f3a-1292f8f8271c.JPG)
