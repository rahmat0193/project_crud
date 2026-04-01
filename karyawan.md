# Karyawan CRUD

Aplikasi CRUD `Karyawan` menyediakan pengelolaan data karyawan lengkap dengan fitur:

- `index` untuk melihat daftar semua karyawan
- `create` untuk menambahkan karyawan baru
- `edit` untuk memperbarui data karyawan
- `show` untuk melihat detail karyawan
- `destroy` untuk menghapus karyawan

## Model

- `App\Models\Karyawan`
- `$fillable`: `nik`, `nama_karyawan`, `tanggal_lahir`, `jenis_kelamin`, `jabatan`
- `$casts['tanggal_lahir'] = 'date'`

## Migration

- `database/migrations/*_create_karyawans_table.php`
- kolom: `nik`, `nama_karyawan`, `tanggal_lahir`, `jenis_kelamin`, `jabatan`, `timestamps`

## Routes

- `Route::resource('karyawan', KaryawanController::class)`
- semua route dijaga oleh middleware `auth`

## Views

- `resources/views/karyawan/index.blade.php`
- `resources/views/karyawan/create.blade.php`
- `resources/views/karyawan/edit.blade.php`
- `resources/views/karyawan/show.blade.php`

## Dashboard & Navigation

- `resources/views/dashboard.blade.php` menampilkan ringkasan jumlah karyawan
- `resources/views/layouts/navigation.blade.php` menambahkan menu `Karyawan`

## Migrasi

Jalankan:

```bash
php artisan migrate
```
