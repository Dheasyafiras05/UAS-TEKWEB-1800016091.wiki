Langkah-langkah dalam membuat aplikasi dengan angular dan rest-api menggunakan code igniter 4. Langkah pertama adalah membuat form untuk login :

1. Membuat form login menggunakan angular, pertama adalah membuat folder untuk login terlebih dahulu dengan menjalankan perintah _ng g c login_ pada cmd, maka akan terbuat folder untuk komponen login. Berikutnya yaitu menambahkan material yang akan digunakan dalam framework dengan menjalankan perintah _ng add @angular material_ dan pilih tema yang diinginkan. Selanjutnya adalah membuat folder untuk material dan file dengan nama _material.ts_ dan isikan kode sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/1#issue-667036144

2. Tambahkan modul material tersebut dalam _app.module.ts _
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/2#issue-667040345

3. Kemudian melakukan routing untuk form login tersebut dalam file _app-routing.module.ts_ tambahkan kode sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/3#issue-667041290


4. Untuk membuat tampilan halaman terlebih dahulu tambahkan kode berikut dalam file _app.component.html_ 
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/4#issue-667043292

5. Untuk tampilan login, tambahkan kode berikut pada _login.component.html_ dan kode untuk _login.component.css_
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/5#issue-667044527

6. Tambahkan juga import untuk form dalam _app.module.ts_
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/6#issue-667045400

7. Terakhir atur pada login.component.ts agar terisi kode sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/7#issue-667046597

8. Maka tampilan utama untuk login sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/8#issue-667047252

9. Kemudian untuk tampilan utama setelah login, tambahkan kode berikut di file todo.component.html dan todo.component.css yang sebelumnya telah dibuat dengan menjalankan perintah ng g c todo dan telah ditambahkan import nya pada bagian module.ts dilangkah sebelumnya 
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/9#issue-667047950

10. Maka tampilnnya sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/10#issue-667048571

11. Kemudian untuk tampilan dalam add activies, terlebih dahulu tambahkan folder untuk tambah data dengan menjalankan perintah ng g c tambah-data, kemudian tambahkan TambahDataComponent dalam entryComponents dalam file module.ts
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/11#issue-667050345

12. Tambahkan kode pada tambah-data.html
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/12#issue-667051104

13. Tambahkan kode pada todo.component.ts 
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/13#issue-667051704

14. Tampilan untuk Add Activities sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/14#issue-667052502

15. Langkah berikutnya adalah membuat rest-api, yang pertama dilakukan adalah membuat data pada database sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/15#issue-667053240

16. Edit pada bagian .env sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/16#issue-667054515

17. Pada folder rest-api/Controller buat file bernama todo.php kemudian isikan kode sebagai berikut, yang berisi berbagai fungsi yang akan digunakan seperti show, delete, create, edit, dan update.
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/17#issue-667061297

18. Kemudian buat file baru pada folder Models dan buat file dengan nama mtodo.php kemudian tambahkan kode sebagai berikut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/18#issue-667062374

19. Untuk memastikan, lakukan testing pada postman untuk melihat hasil dari kode tersebut :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/19#issue-667063916

20. Untuk menghubungkannya dengan angular yang telah dibuat, tambahkan import berikut dalam module.ts :
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/20#issue-667066047


21. Buat folder untuk api servis dengan menjalankan perintah ng g service api. Kemudian jika telah berhasil dibuat maka masukan kode berikut dalam api.service.ts 
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/21#issue-667067623

22. Tambahkan kode untuk click pada todo.componet.html agar dapat terhubung dengan fungsi pada rest api
https://github.com/Dheasyafiras05/UAS-TEKWEB-1800016091/issues/22#issue-667069537


