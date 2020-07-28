Assalamu’alaikum Warahmatullahi Wabarakaatuh. 

Bismillahirrahmanirrahim... 

Yuk Simak Bagaimana sih cara membuat CRUD + Login dengan angular. Dan cara membuat rest-api sendiri.

Saya akan membuat aplikasi CRUD + Login dengan Angular mengenai Data Mahasiswa. 
Login hanya bisa dilakukan oleh seorang admin.

Untuk Membuat CRUD + Login dengan Angular dan Membuat Rest – api . Pastikan terlebih dahulu memenuhi syaratnya :
1.	Pastikan PC / Laptop memiliki Text Editor
2.	Sudah memiliki node js dan npm. Jika lupa bisa mengeceknya dengan cara membuka cmd dan mengetikkan **node – v** (untuk mengecek versi dari node js) dan **npm -v** (untuk mengecek versi dari npm)
3.	Pastikan sudah menginstall Angular. Jika belum bisa melakukan install langsung di cmd dengan mengetikkan `ng install @angular/cli.`
4.	Download Codeigniter 3 atau 4, disesuaikan , diperlukan Untuk membuat rest-api
5.	Memiliki apk XAMPP

### Membuat Rest Api

1.	Buatlah Database baru di mysql. Disesuaikan isinya dengan kebutuhan 

![1](https://user-images.githubusercontent.com/62319506/88627033-dfd34d80-d0d5-11ea-9754-b25b62d7f027.jpg)

2.	Kemudian Buka Project File Codeigniter yang telah didownload. Setelah itu lakukan modifikasi pada file **config/database.php** ini berfungsi untuk menampilkan atau memasukkan database yang telah dibuat sebelumnya kedalam project
 
![2](https://user-images.githubusercontent.com/62319506/88627038-e235a780-d0d5-11ea-9726-9b23e84d24b5.jpg)

3.	Kemudian pada file config/config.php lakukan penambahan syntax di baris 26 atau menjadi `$config['base_url']= http://localhost/rest-api/index.php/api/. `
Alamat tersebut berfungsi untuk pemanggilan file pada api.service.ts yang terdapat dalam project angular di tahap berikutnya. Nama rest-api yang tertera pada alamat disesuaikan dengan nama folder rest-api yang dibuat.

![3](https://user-images.githubusercontent.com/62319506/88627045-e5309800-d0d5-11ea-9a3e-64e6ce9a4062.jpg)
 
4.	Buka file **autoload.php** . kemudian tambahkan syntax
 `$autoload['libraries'] = array('database','session','encryption');` berfungsi untuk pemanggilan database yang telah dibuat

![4](https://user-images.githubusercontent.com/62319506/88627050-e6fa5b80-d0d5-11ea-9141-b3646794a213.jpg)
 
5.	Buka **controllers/api.php**. lakukan modifikasi atau penambahan syntax seperti dibawah ini. Syntax tersebut berfungsi agar Ketika kita melakukan perinta CRUD dapat berfungsi. Dan sinkronkan dengan nama table yang telah dibuat pada database
 
![5](https://user-images.githubusercontent.com/62319506/88627057-e8c41f00-d0d5-11ea-8351-361c2057e1a5.jpg)

6.	Kemudian periksa apakah data tersebut berhasil dimasukkan. Caranya yaitu menjalankan _localhost/rest-api._ Jika berhasil maka statusnya “OK” dan data yang dimasukkan akan muncul

![6](https://user-images.githubusercontent.com/62319506/88627073-ee216980-d0d5-11ea-95cf-fc310d659c35.jpg)

![6(1)](https://user-images.githubusercontent.com/62319506/88627061-ea8de280-d0d5-11ea-96aa-fef8672388fb.jpg)
 
![6(2)](https://user-images.githubusercontent.com/62319506/88627070-ecf03c80-d0d5-11ea-8bee-cbe6f3725d1a.jpg)
 

### Membuat CRUD + Login dengan Angular 
1.	Untuk membuat project baru pada angular gunakan perintah 
ng new namaproject. Contohnya `ng new daftar-mahasiswa`
2.	Kemudian tambahkan material pada project . Dengan mengetikkan perintah `ng add @angular/material`
              
![crudno2](https://user-images.githubusercontent.com/62319506/88627112-fb3e5880-d0d5-11ea-9265-ed078aef7385.jpg)

3.	Buatlah file yang diperlukan dengan perintah :
ng g c namafile.
Karena kita ingin membuat aplikasi CRUD + login maka buatlah file-file yang diperlukan seperti :
-	Detail-data
-	Tambah-data
-	Edit-data
-	Dialog-konfirmasi
-	Login
Contohnya pada gambar dibawah ini

![crudno3](https://user-images.githubusercontent.com/62319506/88627115-fd081c00-d0d5-11ea-9419-ad47a280bf0c.jpg)

4.	Kemudian buat file api service dengan perintag = `ng g service api`. File ini sebagai perantara / penghubung project angular dan rest-api . agar CRUD dapat dipakai atau pun pemasukkan database berhasil
Jika telah dibuat maka lakukan penambahan syntax pada file api.service. ts seperti pada gambar dibawah ini
                   
![crudno4](https://user-images.githubusercontent.com/62319506/88627117-fed1df80-d0d5-11ea-9d81-fe42a527deb5.jpg)


### Melakukan Edit tampilan CRUD  dan Login
**LOGIN**

Ini merupakan tampilan dari login yang dibuat. Login ini jika berhasil akses / masuk maka akan mengarah ke halaman CRUD yang dibuat

![login](https://user-images.githubusercontent.com/62319506/88627168-14dfa000-d0d6-11ea-938d-d70f4fc89b48.jpg)

 
**CRUD**
1.	Gambar ini merupakan tampilan dari halaman crud yang telah dibuat

![crud1](https://user-images.githubusercontent.com/62319506/88627108-f9749500-d0d5-11ea-9af8-68a0d93b73f8.jpg)

 
Tampilan awal (Setelah dimasukkan database . jangan lupa untuk menyalakan xampp)
![tampilanwal](https://user-images.githubusercontent.com/62319506/88627203-1f9a3500-d0d6-11ea-9daf-dc7d3e546e4f.jpg)

![tampilanawal2](https://user-images.githubusercontent.com/62319506/88627195-1c9f4480-d0d6-11ea-9362-4c2ef13e8fb3.jpg)

 
Tampilan Detail Data

![tampilandetaildata](https://user-images.githubusercontent.com/62319506/88627197-1d37db00-d0d6-11ea-80c8-0db92c955eec.jpg)

 
Tampilan Edit Data

![tampilaneditdata](https://user-images.githubusercontent.com/62319506/88627198-1e690800-d0d6-11ea-8877-d0fa3c680f6c.jpg)


Tampilan Ketika ingin menghapus data. Atau alert hapus

![tampilanalerthapus](https://user-images.githubusercontent.com/62319506/88627187-1b6e1780-d0d6-11ea-91e7-1b85359758eb.jpg)


Tampilan Tambah-data

![tampilantambahdata](https://user-images.githubusercontent.com/62319506/88627200-1f019e80-d0d6-11ea-854b-6bc636c8ff4c.jpg)



### _**Berikut Codingan Yang diperlukan untuk membuat CRUD dan Login seperti contoh diatas**_ 

2.	Selanjutnya tambah atau modifikasi pada file-file berikut dibawah ini.

File tambah-data.component.html

![File tambah-data component html](https://user-images.githubusercontent.com/62319506/88627155-0d1ffb80-d0d6-11ea-8d22-c7a5d2c8cbed.jpg)
 
File tambah-data.component.ts

![File tambah-data component ts](https://user-images.githubusercontent.com/62319506/88627160-101aec00-d0d6-11ea-902a-3c2882750abd.jpg)

Login.component.html

![Login component html](https://user-images.githubusercontent.com/62319506/88627163-11e4af80-d0d6-11ea-950c-965b8b55e2da.jpg)
 
Login.component.ts

![Login component](https://user-images.githubusercontent.com/62319506/88627164-1315dc80-d0d6-11ea-8135-6fd0a9a2effa.jpg)
 

File dialog-konfirmasi.component.html

![File dialog-konfirmasi componenthtml](https://user-images.githubusercontent.com/62319506/88627140-085b4780-d0d6-11ea-8cf4-eeb3804e9f77.jpg)

File dialog-konfirmasi.component.ts

![File dialog-konfirmasi componentts](https://user-images.githubusercontent.com/62319506/88627143-0a250b00-d0d6-11ea-80a6-b317672377b7.jpg)


File detail-data.component.html

![file detail-datahtml](https://user-images.githubusercontent.com/62319506/88627137-06918400-d0d6-11ea-8481-f57268df16ca.jpg)

File detail-data.component.ts

 ![File detail-data component](https://user-images.githubusercontent.com/62319506/88627132-04c7c080-d0d6-11ea-8263-3ab4dcb921e0.jpg)

File edit-data.component.html

![File edit-data component](https://user-images.githubusercontent.com/62319506/88627149-0c876500-d0d6-11ea-8c72-4c302ab32ba8.jpg)
 

3.   Buka file app.module.ts tambahkan segala syntax yang berelasi dengan folder2 yang telah dibuat seperti dialog-konfirmasi, detail-data, tambah-data, edit-data. Lakukan atau modifikasi seperti syntax yang terdapat pada gambar dibawah ini. 

![file app module ts ](https://user-images.githubusercontent.com/62319506/88627121-009ba300-d0d6-11ea-8c23-d629da5371c9.jpg)

![file app module ts 2](https://user-images.githubusercontent.com/62319506/88627127-02fdfd00-d0d6-11ea-8124-04dc4cb6ca83.jpg)
 

Buatlah folder baru dengan nama material. Dan buat file baru dengan nama material.ts. kemudian modifikasi seperti codingan dibawah ini. 
 
![material](https://user-images.githubusercontent.com/62319506/88627170-1610cd00-d0d6-11ea-8552-c79dffb9d1f4.jpg)

![material ts2](https://user-images.githubusercontent.com/62319506/88627177-190bbd80-d0d6-11ea-9377-1e1f5c1b217c.jpg)

Selesaikan Codingan pada file app.component.ts  

![app component](https://user-images.githubusercontent.com/62319506/88627077-ef529680-d0d5-11ea-8f46-274f969ecfda.jpg)

![app component ts](https://user-images.githubusercontent.com/62319506/88627084-f24d8700-d0d5-11ea-8341-af37f29b5124.jpg)


File app-routing-module.ts berfungsi untuk merouting pemanggilan file pertama dengan nama file login.component

![app-routing-module ts ](https://user-images.githubusercontent.com/62319506/88627096-f5487780-d0d5-11ea-91f6-6752294a1aa1.jpg)

![app-routing-module ts](https://user-images.githubusercontent.com/62319506/88627101-f7123b00-d0d5-11ea-87e9-495612445615.png)


 ٱلْحَمْدُ لِلَّٰهِ رَبِّ ٱلْعَالَمِينَ

Sekian penjelasan mengenai angular dan rest-api. semoga bermanfaat.
Maaf jika banyak kesalahan dalam penulisan. Terima Kasih

Wassalamu’alaikum Warahmatullahi Wabarakaatuh. 


