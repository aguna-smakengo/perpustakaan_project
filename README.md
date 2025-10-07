# 📚 Sistem Perpustakaan Microservice dengan Go & Docker

Ini adalah proyek demo sederhana yang menunjukkan arsitektur microservice menggunakan Golang, PostgreSQL, dan Docker Compose.

Aplikasi ini mensimulasikan sistem peminjaman buku dengan dua antarmuka web yang berbeda: satu untuk siswa (meminjam) dan satu untuk admin (mengembalikan). Keduanya terhubung ke satu database yang sama.

## Arsitektur

Sistem ini terdiri dari 3 kontainer Docker yang diatur oleh `docker-compose`:

1.  **`student-app`** (Go): Aplikasi web di port `8080` untuk siswa. Siswa dapat melihat daftar buku dan statusnya, serta melakukan peminjaman.
2.  **`admin-app`** (Go): Aplikasi web di port `8081` untuk admin. Admin dapat melihat daftar buku dan statusnya, serta melakukan pengembalian buku.
3.  **`library-db`** (PostgreSQL): Database utama yang menyimpan semua data buku. Database ini diinisialisasi secara otomatis dengan data buku palsu saat pertama kali dijalankan.

## Prasyarat

Sebelum memulai, pastikan Anda sudah menginstal:
* [Docker](https://www.docker.com/products/docker-desktop/)
* [Docker Compose](https://docs.docker.com/compose/install/) (biasanya sudah termasuk dalam Docker Desktop)

## Cara Menjalankan

1.  Clone repositori ini ke komputer Anda.
2.  Buka terminal atau PowerShell di direktori utama proyek.
3.  Jalankan perintah berikut untuk membangun dan menjalankan semua service:
    ```bash
    docker-compose up --build
    ```
4.  Tunggu hingga semua kontainer berjalan dan database siap.

## Cara Menggunakan

Setelah semua kontainer berjalan, buka browser Anda dan akses:

* **Halaman Siswa**: `http://localhost:8080`
* **Halaman Admin**: `http://localhost:8081`

Anda bisa mencoba skenario berikut:
1.  Pinjam buku melalui halaman siswa.
2.  Lihat status buku berubah di halaman admin.
3.  Kembalikan buku melalui halaman admin.
4.  Lihat status buku kembali tersedia di halaman siswa.

## Teknologi yang Digunakan

* **Backend**: Go
* **Database**: PostgreSQL
* **Containerization**: Docker & Docker Compose