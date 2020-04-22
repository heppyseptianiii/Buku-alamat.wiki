**Langkat pembuatan Aplikasi Buku-Alamat**
1. Pertama kita buat folder **Buku-Alamat**, dengan angular dan menggunakan perintah seperti di bawah :
![1](https://user-images.githubusercontent.com/62324524/79960564-bd66de00-84af-11ea-9924-5540c6f745b0.jpeg)

2. Kemudian agar bisa di akses,kita ketikkan perintah di foldernya  seperti di bawah : 
![2](https://user-images.githubusercontent.com/62324524/79961539-1125f700-84b1-11ea-957f-f0172e20b620.jpeg)

3.  Pada file **app.modul.ts** kita tambahkan link, seperti di bawah :
![3](https://user-images.githubusercontent.com/62324524/79961936-94dfe380-84b1-11ea-8ca9-3f9bc113d7ef.PNG)
![4](https://user-images.githubusercontent.com/62324524/79961978-a2956900-84b1-11ea-8bf1-95c031b323c7.PNG)

4. Pada file  **app.component.ts** kita masukan link, seperti dibawah :
![5](https://user-images.githubusercontent.com/62324524/79962150-e8eac800-84b1-11ea-90d1-05bd0b9e7184.PNG)
![6](https://user-images.githubusercontent.com/62324524/79962186-f56f2080-84b1-11ea-8f70-f2cab8d24f5c.PNG)

5. Pada file **app.component.html**, seperti di bawah : 
![7](https://user-images.githubusercontent.com/62324524/79962635-7d552a80-84b2-11ea-938d-2201b8a3013f.PNG)

6. Pada file **app.component.css** ,seperti dibawah : 
![8](https://user-images.githubusercontent.com/62324524/79962742-a675bb00-84b2-11ea-8840-3aec789b103a.PNG)

7.  Kemudian buat folder **tambah-alamat** dengan perintah **ng g c tambah-alamat**  
Pada file **tambah-alamat.component.ts** kita tambahkan link, seperti dibawah : 
![9](https://user-images.githubusercontent.com/62324524/79963370-81ce1300-84b3-11ea-8293-c88e6f3dd8ef.PNG)

8. kemudian pada  file **tambah-alamat.component.html** kita tambahkan link  seperti berikut : 
![10](https://user-images.githubusercontent.com/62324524/79963642-da9dab80-84b3-11ea-8d6d-09b095a0f15e.PNG)
![11](https://user-images.githubusercontent.com/62324524/79963690-e5584080-84b3-11ea-8733-c2cc02b40b1b.PNG)

9. Kemudian kita buat folder **datail-alamat** dengan mengetikan perintah di terminal **ng  g c detail-alamat**
lalu pada file **datail-alamat.component.ts** kita tambahkan link seperti berikut : 
![12](https://user-images.githubusercontent.com/62324524/79964105-6e6f7780-84b4-11ea-81e2-6eca3341c546.PNG)

10. Pada file **detail-alamat.component.html** kita tambahkan link, seperti dibawah : 
![13](https://user-images.githubusercontent.com/62324524/79964368-ca3a0080-84b4-11ea-8337-a8fc414bf0a5.PNG)

11. Kemudian kita membuat folder **dioalog-konfirmasi** dengen mengetikan perintah di terminal **ng g c dialog-konfirmasi**
lalu pada file **dialog-konfirmasi.comonent.ts** kita ketikan link seperti berikut : 
![14](https://user-images.githubusercontent.com/62324524/79964836-754aba00-84b5-11ea-832a-ab4e660e1d6f.PNG)

12. Pada file **dialog-konfirmasi.html** kita ketikan seperti berikut : 
![15](https://user-images.githubusercontent.com/62324524/79964947-9d3a1d80-84b5-11ea-98c4-3adad53c8296.PNG)

13. Kemudian kita download folder di  https://github.com/faridsurya/restapi_codeigniter3 
setelah kita download, kita extract folder tersebut pada file **xampp/htdocs** dan kita ganti namanya folder tersebut dengan nama **rest-api** seperti dibawah : 
![16](https://user-images.githubusercontent.com/62324524/79965950-e76fce80-84b6-11ea-87bf-423895f211bb.jpeg)

14. Kemudian kita membuat folder **api-servise.ts** dengen mengetikan perintah di terminal **ng g service api** 
lalu pada file **api.service.ts** kita ketikan link seperti berikut :
![17](https://user-images.githubusercontent.com/62324524/79966357-85fc2f80-84b7-11ea-976f-a821f39f2b36.PNG)

15. Lalu kita tambahkan link pada file xampp\htdocs\rest-api\application\config\database.php seperti berikut  : 
![18](https://user-images.githubusercontent.com/62324524/79966661-f1de9800-84b7-11ea-91c9-d97c87c3dbcb.PNG)

16. Lalu kita tambahkan link pada file xampp\htdocs\rest-api\application\controllers\api.php seperti dibawah : 
![19](https://user-images.githubusercontent.com/62324524/79966863-4124c880-84b8-11ea-9ddf-2dd174d8680c.PNG)
![20](https://user-images.githubusercontent.com/62324524/79966938-5c8fd380-84b8-11ea-9814-8585ce2e678a.PNG)

17. Lalu kita buat database buku_alamat dengan tabel alamat dan sesuaikan kolomnya seperti berikut : 
![21](https://user-images.githubusercontent.com/62324524/79967095-99f46100-84b8-11ea-9e1a-3f675d0ede16.PNG)
 Lalu kita jalankan perintah ng build --base-href./ dan pindahkan folder dist ke xampp/htdocs, ubsah nama folder dist menjadi buku-alamat agar bisa dijalankan di browser 
**Hasil pencarian network pada browser ** seperti berikut : 
![1 1](https://user-images.githubusercontent.com/62324524/79967463-125b2200-84b9-11ea-9a57-1a0948047105.PNG)
**hasil pembuatan aplikasi buku - alamat  sebagat berikut : **

- **Tambah Alamat** : 

![1 2](https://user-images.githubusercontent.com/62324524/79967864-96150e80-84b9-11ea-85eb-8502644b43af.PNG)

- **Detail Alamat** : 
![1 3](https://user-images.githubusercontent.com/62324524/79967955-b513a080-84b9-11ea-8345-87551751da5b.PNG)

- **Edit Alamat** : 
![1 4](https://user-images.githubusercontent.com/62324524/79968023-c9f03400-84b9-11ea-9d36-7c081dd67fd4.PNG)

- **Hapus Alamat** : 
![1 5](https://user-images.githubusercontent.com/62324524/79968081-dd030400-84b9-11ea-91c4-311015f75d83.PNG)

yeeee selesaiii....
