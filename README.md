# Simulasi Login PHP (Aman)

Project sederhana untuk praktik simulasi login sesuai ketentuan:
- Username = Nama
- Password = NPM

## Cara Menjalankan di Localhost (XAMPP/Laragon)

1. Copy folder ini ke `htdocs` (XAMPP) atau `www` (Laragon).
2. Buka phpMyAdmin, lalu import file `database.sql` (atau jalankan query di dalamnya).
3. Sesuaikan data koneksi di `login.php` jika perlu (`$host`, `$db`, `$user`, `$pass`).
4. Jalankan Apache & MySQL, lalu buka `http://localhost/<nama_folder>/login.php`.

## Alur Halaman

`login.php` → `welcome.php` (layar sambutan, otomatis lanjut setelah 5 detik atau klik tombol) → `dashboard.php`

## Data Login Contoh

- Username: `Muhammad Rifky Risdyawan`
- Password: `202343501000`

## Catatan Keamanan

Query login menggunakan **prepared statement** (`mysqli->prepare` + `bind_param`),
sehingga **aman dari SQL Injection**. Ini cocok untuk simulasi tiga skenario:

1. Tahu password, tidak tahu username → gagal login
2. Tahu username, tidak tahu password → gagal login
3. Tidak tahu keduanya → gagal login

Ketiga skenario akan selalu ditolak oleh sistem karena validasi dilakukan
dengan aman di sisi server.
