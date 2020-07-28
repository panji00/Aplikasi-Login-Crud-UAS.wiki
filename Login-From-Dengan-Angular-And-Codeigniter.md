Welcome to the Aplikasi-Login-Crud-UAS wiki!

1. Membuat front end (angular)

Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:

ng newbuat app(ng new nama aplikasi)

ng add material design

ng g c login

maka hasil pada projek yg kita sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/88669160-bdf5bd00-d10d-11ea-97da-9e9bb7dd950a.png)

Dan Membuat buku alamat (ng g c buku-alamat) dan membuat module buku alamat (ng g module buku-alamat)
sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/88669479-22b11780-d10e-11ea-939a-1581cfa38f90.png)

Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.

![image](https://user-images.githubusercontent.com/62321290/88670138-e8944580-d10e-11ea-98c6-b61a5e4df4ed.png)
![image](https://user-images.githubusercontent.com/62321290/88670260-0792d780-d10f-11ea-86bf-51c3ebcb1b91.png)

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

![image](https://user-images.githubusercontent.com/62321290/88670438-43c63800-d10f-11ea-8d5c-eeec50db20dc.png)

2. Mengatur routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.
Buka app-routing.module.ts kemudian import LoginComponent dan TodoComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

![image](https://user-images.githubusercontent.com/62321290/88671028-001ffe00-d110-11ea-8a71-47a6e3c3f4c5.png)

3. Membuat desain UI halaman utama

Nah, dibagian ini saya akan membuat desain tampilan untuk halaman utama, login, dan juga buku-alamat
Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.

![image](https://user-images.githubusercontent.com/62321290/88671310-5a20c380-d110-11ea-86b9-e2b99c451e79.png)

Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.

![image](https://user-images.githubusercontent.com/62321290/88671416-7a508280-d110-11ea-80c2-8fe46719418a.png)

Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.

![image](https://user-images.githubusercontent.com/62321290/88671995-24c8a580-d111-11ea-87e1-39623bde1bab.png)

Selanjutnya buka file login.component.ts tambahkan kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/88672217-68231400-d111-11ea-8cc3-00592f83a01e.png)

Lalu buka browser kemudian akses http://localhost:4200/

![image](https://user-images.githubusercontent.com/62321290/88672830-1f1f8f80-d112-11ea-9d60-3e02d5887edd.png)

Kemudian kita lanjut mengatur tampilan halaman alamat, buka alamat.component.html kemudian tambahkan kode html berikut.

![image](https://user-images.githubusercontent.com/62321290/88673633-0bc0f400-d113-11ea-9d54-9238e38bbb06.png)
![image](https://user-images.githubusercontent.com/62321290/88673836-43c83700-d113-11ea-92cd-9344e5185124.png)

pada alamat.component.ts tambahkan kode berikut.

![image](https://user-images.githubusercontent.com/62321290/88674103-9ace0c00-d113-11ea-8c0e-69feffdb3619.png)

maka hasilnya ketika diklik login seperti ini;

![image](https://user-images.githubusercontent.com/62321290/88674361-ec769680-d113-11ea-8b5c-db29d8342da9.png)
![image](https://user-images.githubusercontent.com/62321290/88674492-1203a000-d114-11ea-880e-abb6840f9d1b.png)

Pada proses back end saya menggunakan ci3 yang pada projek sebelumnya sudah dibuat dan dihubungnkan dengan crud login from,
maka hasilnya seperti ini;

![image](https://user-images.githubusercontent.com/62321290/88674492-1203a000-d114-11ea-880e-abb6840f9d1b.png)
![image](https://user-images.githubusercontent.com/62321290/88674829-7d4d7200-d114-11ea-9d3d-bb65e0e1a461.png)
![image](https://user-images.githubusercontent.com/62321290/88674829-7d4d7200-d114-11ea-9d3d-bb65e0e1a461.png)
![image](https://user-images.githubusercontent.com/62321290/88674989-a7069900-d114-11ea-888f-e58ed6a0a310.png)
![image](https://user-images.githubusercontent.com/62321290/88675046-b8e83c00-d114-11ea-96c5-43eb366761ba.png)


