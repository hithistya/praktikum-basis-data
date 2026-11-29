<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" height="90">
  &nbsp;&nbsp;&nbsp;➜&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original-wordmark.svg" alt="Redis" height="90">
</p>

<h1 align="center">Praktikum Basis Data - Modul 13<br>Polyglot Persistence (MySQL → Redis)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

Kelompok Zorin, Program Studi TRPL, Politeknik Negeri Madiun.

**Proyek:** Sistem Informasi Pelaporan dan Deteksi Kerusakan Jalan Berbasis AI.

MySQL tetap menjadi **sumber data utama**. Redis dipakai sebagai **salinan untuk baca cepat**
(detail laporan, daftar menurut status, dashboard, antrean prioritas, pencarian lokasi) dan dapat
dibangun ulang kapan saja dari MySQL dengan menjalankan ulang proses migrasi.

## Struktur Repositori

```
praktikum-basis-data/
├── mysql/
│   └── source-schema-and-data/
│       └── db_laporan_kerusakan_jalan.sql   struktur dan data sumber (MySQL)
├── migration/
│   ├── extraction/
│   │   ├── extract_queries.sql              empat query ekstraksi
│   │   └── extract.py                       tahap 1: baca data dari MySQL / file dump
│   ├── transformation/
│   │   └── transform.py                     tahap 2: pemetaan tabel -> perintah Redis
│   └── loading/
│       └── load_to_redis.py                 tahap 3: jalankan ETL + verifikasi jumlah
├── target-dbms/
│   ├── structure/
│   │   ├── key-design.md                    desain key Redis (penjelasan)
│   │   └── key_design.png                   gambar desain key
│   ├── crud/
│   │   ├── create.redis
│   │   ├── read.redis
│   │   ├── update.redis
│   │   └── delete.redis
│   └── workload-query/                      query sesuai kebutuhan aplikasi (dilayani Redis)
├── evidence/
│   └── screenshots/                         bukti gambar untuk laporan
├── requirements.txt
├── .env.example
└── .gitignore
```

## Alur Migrasi (ETL)

| Tahap | Berkas | Keterangan |
|---|---|---|
| Extract | `migration/extraction/extract.py` | Membaca data dari server MySQL (`mysql`) atau dari file `.sql` hasil ekspor phpMyAdmin (`dump`). |
| Transform | `migration/transformation/transform.py` | Memetakan baris tabel menjadi perintah Redis (HASH, LIST, ZSET, GEO, STRING). |
| Load | `migration/loading/load_to_redis.py` | Menjalankan ketiga tahap, menulis ke Redis, lalu memeriksa jumlah key. |

Ringkasan desain key Redis ada di `target-dbms/structure/key-design.md`.

## Prasyarat

- Python 3.10 atau lebih baru
- Server **MySQL** (XAMPP/MariaDB) untuk mode `mysql`
- Server **Redis** 6.2 atau lebih baru (query `GEOSEARCH` butuh versi ini)
  - Redis tidak berjalan native di Windows. Gunakan Docker, WSL, atau Memurai, contoh dengan Docker:
    ```bash
    docker run -d --name redis-praktikum -p 6379:6379 redis:7
    ```

## Cara Menjalankan

### 1. Siapkan database sumber di MySQL

Impor `mysql/source-schema-and-data/db_laporan_kerusakan_jalan.sql` lewat phpMyAdmin (tab *Import*),
atau lewat terminal:

```bash
mysql -u root -p < mysql/source-schema-and-data/db_laporan_kerusakan_jalan.sql
```

### 2. Uji tahap ekstraksi saja

```bash
python migration/extraction/extract.py dump
python migration/extraction/extract.py mysql
```

Mode `dump` tidak butuh server MySQL. Keluarannya jumlah baris tiap tabel.

### 3. Migrasi MySQL → Redis

```bash
# Lihat dulu perintah Redis yang akan dibuat (tidak menulis apa pun)
python migration/loading/load_to_redis.py --source dump --dry-run

# Migrasi sungguhan
python migration/loading/load_to_redis.py --source mysql
python migration/loading/load_to_redis.py --source dump     # tanpa server MySQL
```

Opsi:

| Opsi | Fungsi |
|---|---|
| `--source {mysql,dump}` | Sumber data. Bawaan: `mysql`. |
| `--dump PATH` | Lokasi file `.sql` untuk mode `dump`. |
| `--dry-run` | Cetak perintah Redis, tidak menulis ke Redis. |
| `--no-reset` | Jangan hapus key migrasi lama sebelum memuat. |

> **Perhatian:** tanpa `--no-reset`, program menghapus key berpola `laporan:*`, `hasil_deteksi:*`,
> `pengguna:*`, `riwayat:*`, `idx:*`, `stats:status`, dan `seq:riwayat` pada database Redis yang dipakai.

### 4. Uji CRUD dan workload

Linux/macOS/Git Bash:

```bash
redis-cli < target-dbms/crud/create.redis
redis-cli < target-dbms/crud/read.redis
redis-cli < target-dbms/crud/update.redis
redis-cli < target-dbms/crud/delete.redis
```

PowerShell (operator `<` tidak tersedia):

```powershell
Get-Content target-dbms\crud\create.redis | redis-cli
```

Jika Redis berjalan di Docker:

```bash
docker exec -i redis-praktikum redis-cli < target-dbms/crud/read.redis
```

## Hasil Migrasi

Setelah migrasi berhasil, loader memeriksa sendiri jumlah key di Redis dan keluar dengan kode `1`
jika ada yang berbeda dari yang diharapkan.

| Pemeriksaan | Jumlah |
|---|---|
| HASH `laporan` | 12 |
| HASH `hasil_deteksi` (terbaru per laporan) | 11 |
| HASH `pengguna` | 5 |
| HASH `riwayat` | 21 |
| LIST `riwayat:laporan` | 12 |
| ZSET status (total anggota) | 12 |
| ZSET prioritas | 9 |
| GEO lokasi | 12 |
| `seq:riwayat` | 21 |

## Catatan

- Data sensitif (`email`, `password`) dan file foto **tidak** dimigrasikan ke Redis.
- Aplikasi menulis ke MySQL terlebih dahulu, lalu memperbarui Redis. Jika data keduanya berbeda,
  jalankan ulang `load_to_redis.py` untuk menyamakan.
