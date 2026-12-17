# AgriSense — Jalur B
Gabungan proyek Laravel 12 dasar dan kode AgriSense. React/Inertia, autentikasi sederhana, HMVC nwidart.
## Instalasi (PHP 8.2+, Composer, Node 22+, MySQL)
1. Buat database `agrisense` di phpMyAdmin.
2. `copy .env.example .env` (Windows CMD), sesuaikan DB_USERNAME dan DB_PASSWORD.
3. `composer install`
4. `php artisan key:generate`
5. `php artisan migrate --seed`
6. `php artisan storage:link`
7. `npm install`
8. `npm run build`
9. `php artisan serve` — buka http://127.0.0.1:8000
Akun: admin@agrisense.test / petani@agrisense.test, password keduanya `password`.
Untuk pengembangan jalankan `npm run dev` di terminal terpisah.
Folder vendor dan node_modules tidak disertakan; lockfile dibuat saat instalasi. Autentikasi ditambahkan karena proyek dasar belum memiliki starter kit. Modul sudah dibuat, tidak perlu module:make.
# remidiass2
