<div align="center">

# Sistem Informasi Akademik (SISFO Akademik)

![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-db__sisfo-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)
![SB Admin 2](https://img.shields.io/badge/Template-SB%20Admin%202-4e73df)

Aplikasi web **Sistem Informasi Akademik** berbasis **CodeIgniter 4 (arsitektur MVC)** untuk mengelola data akademik perguruan tinggi: master data, data mahasiswa dan dosen, Kartu Rencana Studi (KRS), input nilai, Kartu Hasil Studi (KHS), serta Transkrip Nilai. Akses fitur diatur dengan **Role-Based Access Control** untuk tiga peran: **Admin**, **Dosen**, dan **Mahasiswa**.

</div>

---

## 1. Fitur Utama

### Ringkasan Hak Akses

| Modul | URL | Admin | Dosen | Mahasiswa |
|---|---|:---:|:---:|:---:|
| Login / Logout | `/login`, `/logout` | ✔ | ✔ | ✔ |
| Dashboard | `/dashboard` | ✔ | ✔ | ✔ |
| Master Data (Jurusan, Prodi, Tahun Akademik, Mata Kuliah) | `/admin/...` | ✔ | — | — |
| Data Mahasiswa dan Data Dosen | `/admin/mahasiswa`, `/admin/dosen` | ✔ | — | — |
| Mahasiswa Perwalian | `/perwalian` | — | ✔ | — |
| KRS | `/krs` | — | ✔ (mahasiswa perwalian) | ✔ (milik sendiri) |
| Input Nilai | `/nilai` | — | ✔ (mata kuliah yang diampu) | — |
| KHS | `/khs` | — | — | ✔ |
| Transkrip Nilai | `/transkrip` | — | — | ✔ |

Pembatasan role dijalankan di sisi server oleh `AuthFilter` pada routes, dan diperiksa ulang di dalam controller untuk data sensitif (misalnya dosen hanya dapat memproses KRS mahasiswa perwaliannya).

### Admin

- **Dashboard statistik**: jumlah mahasiswa aktif, dosen, program studi, jurusan, mata kuliah, pengguna aktif, KRS semester aktif, dan KRS yang menunggu persetujuan, ditambah tabel mahasiswa per program studi dan pengguna per role.
- **Master Data** (CRUD lengkap dengan validasi, alert notifikasi, dan konfirmasi hapus):
  - Jurusan
  - Program Studi (relasi ke jurusan, jenjang D3/D4/S1/S2/S3)
  - Tahun Akademik (kode dibuat otomatis, hanya satu yang boleh berstatus aktif)
  - Mata Kuliah (relasi ke prodi, SKS, semester, dosen pengampu opsional)
- **Manajemen Pengguna: Data Mahasiswa dan Data Dosen**
  - CRUD lengkap dengan halaman detail.
  - **Upload foto profil** (JPG/PNG/WebP, maksimal 2 MB) yang disimpan di `public/uploads/`.
  - **Akun login dibuat otomatis** saat data ditambahkan (username = NIM/NIDN, password awal sama dengan username).
  - Saat foto diganti atau data dihapus, file foto lama ikut dibersihkan dengan aman.
  - Penetapan **dosen wali** pada data mahasiswa.
  - Penghapusan dilindungi: mahasiswa yang sudah punya KRS/nilai dan dosen yang masih mengampu mata kuliah atau menjadi dosen wali tidak dapat dihapus.

### Dosen

- **Dashboard**: mata kuliah diampu, mahasiswa perwalian, peserta kelas, nilai yang belum diinput, dan KRS yang menunggu persetujuan.
- **Mahasiswa Perwalian**: daftar mahasiswa bimbingan beserta status, SKS lulus, IPK, dan jumlah KRS yang menunggu.
- **KRS Mahasiswa (sebagai dosen wali)**: melihat KRS mahasiswa perwalian per tahun akademik, menyetujui atau menolak pengajuan, menambahkan mata kuliah (langsung disetujui), dan membatalkan mata kuliah yang belum bernilai.
- **Input dan Update Nilai**: memilih tahun akademik dan mata kuliah yang diampu, lalu mengisi nilai huruf seluruh peserta sekaligus. Bobot terisi otomatis dari nilai huruf (lihat tabel konversi di bawah).

### Mahasiswa

- **Dashboard**: IPK, SKS lulus, jumlah mata kuliah dan SKS semester berjalan, serta daftar KRS semester aktif.
- **KRS**: mengajukan mata kuliah sesuai program studi pada tahun akademik aktif. Ada pemeriksaan batas SKS dan indikator total SKS secara langsung.
- **KHS**: nilai per semester beserta **IPS** (Indeks Prestasi Semester) dan IPK sampai semester tersebut, dengan tombol cetak.
- **Transkrip Nilai**: seluruh riwayat mata kuliah, **total SKS kumulatif**, SKS lulus, dan **IPK**, dengan tombol **cetak** (`window.print()` dengan tata letak cetak A4 yang rapi).

### Aturan Akademik

| Aturan | Keterangan |
|---|---|
| Konversi nilai | A = 4,00; AB = 3,50; B = 3,00; BC = 2,50; C = 2,00; D = 1,00; E = 0,00 (ditetapkan server, bukan dari input browser) |
| IPS | Σ(SKS × bobot) / Σ SKS, dari mata kuliah yang sudah bernilai pada satu semester |
| IPK | Σ(SKS × bobot) / Σ SKS seluruh semester. Jika mata kuliah diulang, hanya **nilai terbaik** yang dihitung |
| Lulus | Bobot ≥ 1,00 (nilai D atau lebih) |
| Batas KRS | Maksimal **24 SKS** per semester |
| Syarat KRS | Hanya pada tahun akademik **aktif**, mata kuliah sesuai prodi mahasiswa, tidak boleh ganda, dan mahasiswa berstatus aktif |
| Mengulang | Mata kuliah yang sudah lulus dengan nilai **C atau lebih** tidak dapat diambil lagi |
| Alur status KRS | Diajukan mahasiswa (`diajukan`), lalu disetujui atau ditolak dosen wali. Jika ditambahkan dosen wali, langsung `disetujui` |
| Sumber nilai | Hanya KRS berstatus `disetujui` yang tampil di input nilai, KHS, dan transkrip |

### Fitur Keamanan

- Password disimpan dengan hash (`password_hash`, bcrypt) dan diverifikasi dengan `password_verify`.
- Proteksi **CSRF** pada seluruh form; aksi hapus dan logout memakai metode `POST`.
- Regenerasi ID sesi saat login dan logout (mencegah *session fixation*), serta pembatasan percobaan login (10 kali per menit per IP).
- Seluruh output view di-escape (`esc()`), dan seluruh query memakai Query Builder dengan parameter terikat.
- Validasi upload berdasarkan isi file (bukan hanya ekstensi), nama file diacak, dan folder upload dilindungi `.htaccess` agar skrip tidak dapat dieksekusi.
- Operasi yang melibatkan beberapa tabel (membuat akun dan profil, hapus data, simpan KRS dan nilai) memakai **transaksi database**.

---

## 2. Arsitektur dan Struktur Database

Aplikasi memakai pola **MVC** CodeIgniter 4:

- **Model** (`app/Models`): akses data dan query berelasi.
- **View** (`app/Views`): tampilan memakai template SB Admin 2 dengan layout modular (`layout/main`, `header`, `sidebar`, `topbar`, `footer`).
- **Controller** (`app/Controllers`): logika alur, validasi, dan hak akses. Modul CRUD memakai kerangka bersama (`CrudController` dan `PersonController`).
- **Library** (`app/Libraries/Akademik.php`): satu sumber perhitungan IPS, IPK, dan konversi nilai agar hasilnya konsisten di semua halaman.

Database **`db_sisfo`** (InnoDB, `utf8mb4`) terdiri dari **8 tabel utama**:

| Tabel | Fungsi | Relasi utama |
|---|---|---|
| `users` | Akun login (`admin` / `dosen` / `mahasiswa`), password ter-hash | Dirujuk oleh `dosen.user_id` dan `mahasiswa.user_id` |
| `jurusan` | Data jurusan | Memiliki banyak `prodi` |
| `prodi` | Program studi dan jenjang | `jurusan_id` mengarah ke `jurusan` |
| `dosen` | Data dosen (NIDN, foto, dan lainnya) | `user_id` mengarah ke `users`, `prodi_id` mengarah ke `prodi` (homebase, opsional) |
| `mahasiswa` | Data mahasiswa (NIM, foto, status, dan lainnya) | `user_id` mengarah ke `users`, `prodi_id` mengarah ke `prodi`, `dosen_wali_id` mengarah ke `dosen` |
| `mata_kuliah` | Mata kuliah, SKS, dan semester | `prodi_id` mengarah ke `prodi`, `dosen_id` mengarah ke `dosen` (pengampu, opsional) |
| `tahun_akademik` | Tahun ajaran, semester Ganjil/Genap, dan status aktif | Dirujuk oleh `krs` |
| `krs` | KRS **sekaligus menyimpan nilai** (`nilai_huruf`, `bobot`) | `mahasiswa_id`, `mata_kuliah_id`, `tahun_akademik_id`. Kombinasi ketiganya **unik** |

### Diagram Relasi

```mermaid
erDiagram
    JURUSAN ||--o{ PRODI : memiliki
    PRODI ||--o{ MAHASISWA : mendaftar
    PRODI ||--o{ MATA_KULIAH : memiliki
    PRODI ||--o{ DOSEN : homebase
    USERS ||--o| MAHASISWA : akun
    USERS ||--o| DOSEN : akun
    DOSEN ||--o{ MAHASISWA : dosen_wali
    DOSEN ||--o{ MATA_KULIAH : mengampu
    MAHASISWA ||--o{ KRS : mengambil
    MATA_KULIAH ||--o{ KRS : diambil
    TAHUN_AKADEMIK ||--o{ KRS : periode
```

### Perilaku Foreign Key

| Relasi | Saat induk dihapus |
|---|---|
| `prodi` → `jurusan`, `mahasiswa` → `prodi`, `mata_kuliah` → `prodi`, `krs` → `mata_kuliah` / `tahun_akademik` | `RESTRICT` (ditolak selama masih dipakai) |
| `krs` → `mahasiswa` | `CASCADE` (aplikasi memblokir penghapusan mahasiswa yang punya KRS agar nilai tidak hilang) |
| `dosen.user_id`, `mahasiswa.user_id`, `mahasiswa.dosen_wali_id`, `mata_kuliah.dosen_id`, `dosen.prodi_id` | `SET NULL` |

---

## 3. Akun Demo / Testing

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Dosen (juga dosen wali) | `dosen01` | `dosen123` |
| Mahasiswa | `2501001` | `mhs123` |

### Alur Uji Cepat

1. **Mahasiswa** (`2501001`) membuka menu **KRS**, memilih mata kuliah semester 2, lalu mengajukan.
2. **Dosen** (`dosen01`) membuka **Mahasiswa Perwalian**, klik **Kelola KRS**, lalu menyetujui pengajuan.
3. **Dosen** membuka **Input Nilai**, memilih tahun akademik dan mata kuliah, lalu mengisi nilai.
4. **Mahasiswa** membuka **KHS** dan **Transkrip** untuk melihat IPS dan IPK, lalu mencetaknya.
5. **Admin** mengelola data master, mahasiswa, dan dosen (termasuk upload foto).

---

## 4. Tangkapan Layar

### Autentikasi dan Dashboard

Halaman Login 
<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/e728f439-a966-4ea5-b15d-455612657952" />

Dashboard Admin 
<img width="1897" height="911" alt="image" src="https://github.com/user-attachments/assets/4cb12160-c2ff-4a45-bd66-9cde9e2ec850" />

### Master Data (Admin)

Data Mahasiswa
<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/329598c5-ed8b-4a25-9735-15abaf65bc49" />

Data Dosen 
<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/3ea8d6ed-c289-4628-8f22-0998b8c69f38" />

### Transaksi Akademik

Pengisian KRS
<img width="1902" height="907" alt="image" src="https://github.com/user-attachments/assets/0c454c1a-e121-4283-b051-dbfd7873cc23" />

Input Nilai (Dosen) 
<img width="1916" height="911" alt="image" src="https://github.com/user-attachments/assets/74d8ec9b-f297-48a3-a3f8-fbd4f2213e30" />

Kartu Hasil Studi (KHS)
<img width="1900" height="912" alt="image" src="https://github.com/user-attachments/assets/57d78057-0cf3-4540-ad58-fc0c9305d629" />

Cetak Transkrip Nilai
<img width="1896" height="911" alt="image" src="https://github.com/user-attachments/assets/033430f2-23ea-4ffb-a31b-8d687bdeafac" />

---

## 5. Catatan Pengembangan

Batasan versi saat ini dan ide pengembangan lanjutan:

- Belum ada fitur ubah atau reset password dan halaman manajemen akun pengguna. Password awal akun baru sama dengan NIM/NIDN.
- Dosen wali belum dapat melihat KHS dan Transkrip mahasiswa perwaliannya.
- Nilai diinput dalam huruf. Komponen nilai angka (tugas, UTS, UAS) belum dipakai.
- Belum tersedia pengujian otomatis (PHPUnit).
- Ide lanjutan: ekspor KHS/Transkrip ke PDF, jadwal kuliah, presensi, dan notifikasi.
