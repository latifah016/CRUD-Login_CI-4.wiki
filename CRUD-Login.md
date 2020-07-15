# Welcome to the Tutorial CRUD-Login_CI-4 wiki!

1. Buka xampp dan jalankan apache dan mysql. <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/xampp%20jalan.PNG)

2. Buka file kemarin yang telah kita extrax di **xampp/htdocs/ci-4** <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/lokasi%20file.PNG)

3. Buka cmd, pastikan letak cmd di folder ci-4 dan jalankan ci-4 dengan mengetika code berikut dan enter,  `php spark serve` <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/Running%20ci-4.PNG)

4. Buka folder **ci_4-login menggunakan sublimetext**

5. Buka Models UserModel.php -> **app/Models/UserModel** dan ketikan seperti berikut : <br><br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/Models-UserModel.PNG)

6. Buka Controllers User.php -> **app/Controllers/User.php** dan ketikan seperti berikut : <br>
   ### * Controller untuk menampilakan user_view dan fungsi form-tambah serta simpan <br>
   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers1-user(formtambah%26simpan).PNG) <br>
   ### * Controller untuk menampilakan fungsi form-edit dan hapus <br>
   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers2-user(formedit%26hapus).PNG) <br>
   ### * Controller untuk menampilakan fungsi update pada viewformedit <br>
   ![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/controllers3-user(update).PNG)

7. Buka Views user_view -> **app/Views/user_view.php** dan ketikan seperti berikut : <br>
   * `<a href="<?= base_url('user/formtambah'); ?>">Tambah</a>` untuk menambah datauser dan mengarahkan ke controller formtambah & `<tbody>
			<?php
			$nomor =0;
			foreach ($tampildata as $row):
				$nomor++;
			?>
			<tr>
				<th><?= $nomor; ?></th>
				<td><?= $row->user_id ?></td>
				<td><?= $row->user_nama ?></td>
				<td><?= $row->user_email ?></td>
				<td><?= $row->user_pass ?></td>
				<td align="center">
					<button type="button" onclick="window.location='<?php echo site_url('user/formedit/'.$row->user_id) ?>'">Edit</button>

					<button type="button" onclick="hapus('<?= $row->user_id ?>')">Delete</button>
				</td>
			</tr>

			<?php 
			endforeach;
			?>
		</tbody>`

untuk menampilkan isi row dari database. <br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view1-user_view.PNG) <br>
![](https://github.com/latifah016/CRUD-Login_CI-4/blob/master/view2-user_view.PNG)

8. 