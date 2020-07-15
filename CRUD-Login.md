# Welcome to the Tutorial CRUD-Login_CI-4 wiki!

1. Buka xampp dan jalankan apache dan mysql. <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/xampp%20jalan.PNG)

2. Buka file kemarin yang telah kita extrax di **xampp/htdocs/ci-4** <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/lokasi%20file.PNG)

3. Buka cmd, pastikan letak cmd di folder ci-4 dan jalankan ci-4 dengan mengetika code berikut dan enter,  `php spark serve` <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/Running%20ci-4.PNG)

4. Buka folder **ci_4-login menggunakan sublimetext**

5. Buka Models UserModel.php -> **app/Models/UserModel** dan ketikan seperti berikut : <br>
   * `function __construct {... }` untuk mengkoneksikan ke database <br>
   * `function tampildata(){....}` untuk menampilkan data dari database. <br>
   * `fuction simpan($data){....}` untuk menyimpan data user yang di tambahkan dari formtambah. <br>
   * `function ambildata($id){....}` untuk mengambil data user yg akan di tampilkan pada formedit. <br>
   * `function update($data, $id){....}` untuk mengupdata data user dari form edit yang kemudian di masukan ke dalam database. <br>
   * `function hapusdata($id){....}` untuk menghapus data yang ada di dalam database yang di arahkan ke function hapus pada controlers, dengan mengambil uri segment dari data. <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/Models-UserModel.PNG)

6. Buka Controllers User.php -> **app/Controllers/User.php** dan ketikan seperti berikut : <br>
   * Controller untuk menampilakan user_view dan fungsi form-tambah serta simpan <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers1-user(formtambah%26simpan).PNG) <br>
   * Controller untuk menampilakan fungsi form-edit dan hapus <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers2-user(formedit%26hapus).PNG) <br>
   * Controller untuk menampilakan fungsi update pada viewformedit <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers3-user(update).PNG)

7. Buka Views user_view -> **app/Views/user_view.php** dan ketikan seperti berikut : <br>
   * `<a href="<?= base_url('user/formtambah'); ?>">Tambah</a>` untuk menambah datauser dan mengarahkan ke controller formtambah & `<tbody>....</tbody>` untuk menampilkan isi row dari database. <br>
   
   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view1-user_view.PNG) <br>

   * `<button>Edit</button> <button>Delete</button>` untuk membuat Aksi edit dan hapus yang mengarah pada controller & `<script type="text/javascript">....</script>`untuk membuat alert saat menghapus data user. <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view2-user_view.PNG)

8. Buka Views viewformtambah -> **app/Views/viewformtambah.php** dan ketikan seperti berikut : <br>
   * `<?= form_open('user/simpan') ?>....<?= form_close(); ?>` untuk membuat form tambah dan mengaharkan ke controller /simpan setelah form berhasil di submit & `<input type="..." name="..." size="30">` untuk menginputkan data user baru kedatabase yang di bawa ke fungsi simpan. <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view1-form_tambah.PNG)<br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view2-form_tambah.PNG)

9. Buka Views viewformedit -> **app/Views/viewformedit.php** dan ketikan seperti berikut : <br>
   * `<?= form_open('user/update') ?>....<?= form_close(); ?>` untuk membuat form edit dan mengaharkan ke controller /update setelah form berhasil di submit & `<input type="..." name="..." size="30" value="<?= $...?>">` untuk mengedit data user kedatabase yang di bawa ke fungsi update. <br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view1-form_edit.PNG)<br>

   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view2-form_edit.PNG)

10. Buka Browser dan jalankan ci-4 `http://localhost:8080/user/`

11. Tampilan awal user `http://localhost:8080/user/` <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/1.%20tampilan%20home%20user.PNG)

12. Tampilan user ketika mengeklik link **Tambah** akan mengarah ke link `http://localhost:8080/user/formtambah` dan **menambah user_id=>1607 sbg berikut** :<br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/3.%20tampilan%20tambah%20user.PNG)

13. Tampilan user/formtamabah ketika mengeklik link **Simapan Data** kemudian data tersimpan dan kembali lagi ke `http://localhost:8080/user/` dan **user_id=>1607 akan bertambah pada table user** <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/2.%20tampilan%20setelah%20user%20bertambah.PNG)

14. Tampilan user ketika mengeklik link **Edit** pada **user_id=>1606** dan akan mengarah ke form `http://localhost:8080/user/formedit` <br>
    * Tampilan sebelum di edit <br>
    ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/4.%20tampilan%20form%20edit.PNG) <br>

    * Tampilan setelah di edit <br>
    ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/5.%20tampilan%20edit%20user%20form%20edit.PNG)

15. Tampilan user/formedit ketika mengeklik link **Update Data** kemudian data tersimpan dan kembali lagi ke `http://localhost:8080/user/` **pada user_id=>1606** <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/6.%20tampilan%20user%20setelah%20di%20update.PNG)

16. Tampilan user ketika mengeklik link **Delete** pada **user_id=>1607** dan akan muncul alert pesan Apakah Anda Yakin Akan menghapus User dan muncul kondisi OK dan Cancel <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/7.%20alert%20delete.PNG)

17. Tampilan user ketika mengeklik link **Cancel** maka alert akan hilang dan kembali ke tampilan awal user <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/6.%20tampilan%20user%20setelah%20di%20update.PNG)

18. Tampilan user ketika mengeklik link **OK** maka row pada **user_id=>1607** akan terhapus <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/8.%20alert%20delete%20ok.PNG)

# 19. Yeahhh, Selesai...!!!