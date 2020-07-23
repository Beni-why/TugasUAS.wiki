# Sedikit penjelasan tentang angular dan codeigniter
Angular adalah AngularJS adalah open source web application framework. Ini awalnya dikembangkan tahun 2009 oleh Misko Hevery dan Adam Abrons. dan sekarang dikelola oleh Google. Sedangkan codeigniter adalah aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal.

# Langkah-Langkah Membuat Aplikasi Buku Alamat
Melakukan Instalasi Angular di PC Untuk langkah instalasi sudah dijelaskan di praktikum sebelumnya pada repositori tekweb_1800016017.

Membuat Project Baru Melalui Command Prompt
Buka command prompt lalu masuk ke direktori yang diinginkan tempat meletakkan project, lalu masukkan perintah : ng new Data Customer

1.

Perintah ng new Data Customer akan menghasilkan folder baru bernama Data Customer. setelah folder Data Customer berhasil dibuat, kemudian masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut,apabila proses sukses maka akn muncul compiled succerssfully

2

Buka browser lalu akses localhost:4200 untuk melihat halaman awal aplikasi web yang telah dibuat

3

Memasang framework untuk desain UI

Ada beberapa framework yang bisa digunakan, namun pada kesempatan kali ini kita menggunakan framework Material Desain (MD). Untuk memasang framework Material Desain dapat dilakukan dengan membuka CMD, buka folder lokal tempat project, lalu masukkan perintah : ng add @angular/material.pada saat proses installasi, MD akan memberikan pilihan tema source code. Pilih salah satu lalu tekan enter

4

Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan tambahkan import {MatToolbarModule} from '@angular/material/toolbar'; dan MatToolbarModule seperti pada kode program berikut:

5

selanjutnya membuat toolbar yaitu kita akan menambahkan tombol buat alamat.pertama buka app.component.css kemudian tambahkan kode program berikut: