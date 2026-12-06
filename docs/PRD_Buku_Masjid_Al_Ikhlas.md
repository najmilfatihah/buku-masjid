# Product Requirements Document (PRD)
## Implementasi Sistem Informasi Buku Masjid
**Masjid Al Ikhlas Kotomandakek, Pariaman**

| Informasi Proyek | Keterangan |
| :--- | :--- |
| **Penyusun** | Najmil (Mahasiswa UPI YPTK Padang - [@najmilfatihah](https://github.com/najmilfatihah)) |
| **Repositori Fork** | [najmilfatihah/buku-masjid](https://github.com/najmilfatihah/buku-masjid) |
| **Aplikasi Dasar** | Buku Masjid (Open Source Laravel/PHP) |
| **Target Pengguna** | Pengurus DKM Masjid Al Ikhlas (Admin, Bendahara, Sekretaris, Jamaah) |
| **Infrastruktur** | Sumopod VPS (2 vCPU, 2GB RAM, Ubuntu 24.04 LTS, Region Jakarta) |
| **Target Durasi** | 4 Minggu (1 Bulan) |
| **Status Dokumen** | Draf Final Siap Eksekusi |

---

## 1. Latar Belakang & Masalah

Masjid Al Ikhlas yang berlokasi di Kotomandakek, Pariaman, merupakan pusat ibadah dan kegiatan keagamaan masyarakat setempat. Dalam tata kelola operasional hariannya, masjid ini menghadapi beberapa kendala praktis:
- **Pencatatan Keuangan Konvensional:** Pengelolaan uang kas, infaq shalat Jumat, sedekah subuh, dan dana pembangunan masih dicatat secara manual di buku fisik.
- **Risiko Kehilangan & Kerusakan Data:** Pembukuan fisik rentan hilang, rusak, atau terselip, serta menyulitkan proses rekapitulasi bulanan/tahunan.
- **Transparansi Terbatas:** Jamaah hanya mengetahui saldo kas melalui pengumuman lisan sesaat sebelum khutbah Jumat atau secarik kertas di papan pengumuman.
- **Penyebaran Informasi Jadwal:** Jadwal khatib, imam, dan muadzin shalat Jumat belum terdokumentasi rapi secara digital dan belum bisa diakses sewaktu-waktu oleh jamaah melalui ponsel pintar.

**Solusi:**  
Mengimplementasikan aplikasi open source berbasis web **Buku Masjid** (berbasis PHP/Laravel) yang di-hosting pada VPS Sumopod mandiri dengan domain resmi masjid, sehingga tata kelola kas menjadi transparan, akuntabel, dan informasi jadwal dapat diakses publik secara daring.

---

## 2. Tujuan & Metrik Keberhasilan

### 2.1 Tujuan Proyek
1. Mentransformasi pencatatan kas masjid dari buku fisik ke sistem digital berbasis web.
2. Menyajikan portal informasi keuangan kas yang transparan bagi jamaah Masjid Al Ikhlas.
3. Mempublikasikan jadwal khatib dan imam shalat Jumat secara online.
4. Menyelesaikan proyek nyata implementasi sistem informasi sebagai wujud pengabdian masyarakat mahasiswa UPI YPTK Padang.

### 2.2 Metrik Keberhasilan (Success Metrics)
- **Deployment Status:** Aplikasi 100% online di domain yang dibeli dari Sumopod dengan protokol aman HTTPS (SSL Grade A/B via Let's Encrypt).
- **Adopsi Pengguna:** Minimal 3 pengurus DKM (Ketua/Admin, Bendahara, Sekretaris) berhasil login dan mampu menggunakan modul masing-masing.
- **Data Kas Riil:** Saldo awal kas masjid dan minimal 5 transaksi riil (infaq & operasional) terinput dan tampil pada laporan.
- **Informasi Publik:** Laporan kas dan jadwal khatib Jumat terdekat dapat diakses publik tanpa perlu login.
- **Stabilitas Server:** VPS berjalan stabil dengan konsumsi RAM di bawah 75% pada spesifikasi 2GB RAM.

---

## 3. Ruang Lingkup Proyek (Scope)

> [!IMPORTANT]
> Batasan ruang lingkup ini dirancang agar proyek tetap realistis dan dapat dieksekusi secara tuntas oleh mahasiswa dalam waktu 4 minggu.

### 3.1 In-Scope (Yang Dikerjakan)
- Fork repositori resmi `buku-masjid/buku-masjid` ke akun GitHub pribadi Najmil.
- Provisioning dan konfigurasi server VPS Sumopod (Ubuntu 24.04, Nginx, PHP 8.2/8.3, MySQL, Composer).
- Konfigurasi DNS domain dari Sumopod ke IP VPS dan instalasi SSL gratis via Certbot (Let's Encrypt).
- Konfigurasi aplikasi: pengaturan `.env`, migrasi database, dan seed data dasar.
- Kustomisasi profil masjid: nama (Masjid Al Ikhlas Kotomandakek), alamat, dan kontak DKM.
- Setup kategori kas masjid (Infaq Jumat, Kas Operasional, Sedekah Subuh, Dana Pembangunan).
- Input saldo awal kas masjid per tanggal sistem mulai berjalan.
- Pembuatan 3 akun pengguna DKM dengan kredensial aman.
- Pengujian fungsionalitas sistem (input transaksi, cetak buku kas, update jadwal khatib).
- Konfigurasi auto-backup harian database MySQL menggunakan cron job lokal di VPS.
- Sesi pelatihan langsung tatap muka (1x) kepada pengurus DKM disertai 1 lembar cheat sheet (panduan ringkas).

### 3.2 Out-of-Scope (Yang TIDAK Dikerjakan)
- **[ASUMSI]** Tidak membuat fitur baru di luar kapabilitas bawaan Buku Masjid (menghindari custom coding berlebih).
- Tidak mengintegrasikan payment gateway otomatis (QRIS dinamis / VA Bank) — penerimaan infaq tetap transfer manual rekening atau kotak amal fisik.
- Tidak melakukan migrasi riwayat pembukuan tahun-tahun sebelumnya (hanya menginput Saldo Awal berjalan).
- Tidak menyediakan pengadaan perangkat keras (laptop/HP) untuk DKM.
- Tidak membuat modul absensi jamaah atau pendaftaran anggota masjid.

---

## 4. Persona Pengguna

```mermaid
flowchart TD
    PublicUser["Jamaah / Publik<br>(Tanpa Login)"] -->|Melihat Laporan Kas & Jadwal| WebPublik["Portal Publik Buku Masjid"]
    
    subgraph DKM ["Pengurus DKM Masjid Al Ikhlas"]
        AdminUser["Pak Ketua / Admin DKM<br>(Akses Penuh)"]
        BendaharaUser["Bendahara<br>(Kelola Kas)"]
        SekretarisUser["Sekretaris<br>(Jadwal & Agenda)"]
    end
    
    AdminUser -->|Kelola User, Kategori, Profil| DashboardAdmin["Dashboard Admin"]
    BendaharaUser -->|Input Infaq & Operasional, Cetak Laporan| DashboardAdmin
    SekretarisUser -->|Input Jadwal Khatib & Pengumuman| DashboardAdmin
```

### 1. Pak Ketua / Admin DKM
- **Latar Belakang:** Tokoh masyarakat/ketua pengurus, usia 45–60 tahun, terbiasa menggunakan WhatsApp.
- **Kebutuhan:** Memantau ringkasan saldo kas dan aktivitas pencatatan melalui layar smartphone kapan saja tanpa harus memanggil bendahara.
- **Tanggung Jawab:** Mengawasi tata kelola umum dan validitas laporan.

### 2. Bendahara Masjid
- **Latar Belakang:** Pengurus harian yang menghitung uang kotak amal Jumat dan membayar biaya operasional (listrik, marbot, air, kebersihan).
- **Kebutuhan:** Form pencatatan kas masuk dan kas keluar yang sederhana, mudah dipahami, serta fitur cetak rekap kas bulanan untuk ditempel di papan masjid.
- **Tanggung Jawab:** Menginput semua transaksi kas secara rutin.

### 3. Sekretaris Masjid
- **Latar Belakang:** Pengurus yang mengoordinasikan jadwal penceramah, khatib, dan kegiatan pengajian.
- **Kebutuhan:** Menginput nama khatib, imam, muadzin shalat Jumat, dan agenda pengajian rutin.
- **Tanggung Jawab:** Memastikan jadwal shalat Jumat selalu terbarui minimal H-3 sebelum pelaksanaan.

### 4. Jamaah / Masyarakat Kotomandakek (Publik)
- **Latar Belakang:** Warga sekitar masjid yang menyumbang infaq dan mengikuti kegiatan shalat berjamaah.
- **Kebutuhan:** Membuka website masjid lewat browser HP untuk mengetahui saldo kas masjid dan siapa khatib shalat Jumat minggu ini tanpa perlu registrasi akun.

---

## 5. Kebutuhan Fungsional (Functional Requirements)

Fitur yang diaktifkan murni menggunakan kapabilitas bawaan aplikasi Buku Masjid:

| Kode | Modul | Deskripsi Kebutuhan | Hak Akses |
| :--- | :--- | :--- | :--- |
| **FR-01** | Autentikasi | Login dengan username/email dan password, proteksi CSRF, fitur ganti password mandiri. | Admin, Bendahara, Sekretaris |
| **FR-02** | Profil Masjid | Pengaturan identitas: Nama Masjid Al Ikhlas Kotomandakek, alamat, nomor kontak DKM. | Admin |
| **FR-03** | Manajemen User | Mengelola akun pengurus (tambah/edit/nonaktifkan akun DKM). | Admin |
| **FR-04** | Kategori Transaksi | Membuat dan mengelompokkan kategori kas masuk (Infaq Jumat, Sedekah) dan kas keluar (Listrik, Kebersihan, Honor Khatib). | Admin, Bendahara |
| **FR-05** | Pencatatan Kas Masuk | Form input nominal penerimaan, tanggal, kategori, dan deskripsi singkat. | Bendahara, Admin |
| **FR-06** | Pencatatan Kas Keluar | Form input nominal pengeluaran, tanggal, kategori, dan keterangan peruntukan dana. | Bendahara, Admin |
| **FR-07** | Laporan Keuangan | Rekap kas buku besar per rentang tanggal/bulan, saldo akhir otomatis, dan tampilan siap cetak (*print-friendly view*). | Publik (Lihat), DKM (Kelola/Cetak) |
| **FR-08** | Jadwal Khatib Jumat | Pengelolaan data jadwal khatib: tanggal, nama khatib, nama imam, nama muadzin. | Sekretaris, Admin |
| **FR-09** | Portal Publik | Halaman depan responsif menampilkan ringkasan kas terakhir, grafik ringkas saldo, dan jadwal Jumat terdekat. | Publik |

---

## 6. Kebutuhan Non-Fungsional (Non-Functional Requirements)

### 6.1 Keamanan (Security)
- Akses website terenkripsi penuh menggunakan protokol HTTPS melalui sertifikat SSL Let's Encrypt dengan mekanisme auto-renewal.
- Konfigurasi firewall server (`ufw`) hanya membuka port yang esensial: Port 22 (SSH), Port 80 (HTTP), dan Port 443 (HTTPS).
- File konfigurasi sensitif (`.env`) diproteksi agar tidak bisa diakses langsung via peramban web melalui aturan Nginx.
- Akses SSH VPS menggunakan password acak yang kuat (atau SSH key).

### 6.2 Performa (Performance)
- Waktu muat halaman pertama (*First Contentful Paint*) di bawah 2 detik pada koneksi internet seluler standar (4G).
- Optimalisasi cache Laravel diaktifkan pada lingkungan produksi:
  - `php artisan config:cache`
  - `php artisan route:cache`
  - `php artisan view:cache`

### 6.3 Backup & Pemulihan (Reliability)
- **Automated Backup:** Dibuat cron job Linux terjadwal setiap hari pukul 02:00 WIB untuk melakukan dump database MySQL (`mysqldump`) dan disimpan terkompresi (`.sql.gz`) di folder `/var/backups/masjid/`.
- **Rotasi Backup:** Script retensi otomatis menghapus file backup yang berusia lebih dari 14 hari agar kapasitas disk VPS tetap hemat.
- **Salinan Offline:** Najmil melakukan download arsip backup mingguan ke laptop lokal sebagai redundansi sekunder.

### 6.4 Usability & Desain
- Tampilan antarmuka responsif (*mobile-friendly*) menggunakan framework bawaan Buku Masjid sehingga nyaman dibuka melalui smartphone oleh pengurus maupun jamaah.

---

## 7. Arsitektur & Infrastruktur

```mermaid
flowchart LR
    User([Pengguna / HP Jamaah]) -->|HTTPS:443| Domain[Domain Sumopod]
    Domain -->|A Record DNS| Nginx[Nginx Web Server]
    
    subgraph VPS ["Sumopod VPS (Ubuntu 24.04 LTS | 2 vCPU | 2GB RAM)"]
        Nginx -->|FastCGI / socket| PHP[PHP-FPM 8.2 / 8.3]
        PHP --> LaravelApp["Buku Masjid (Laravel App)"]
        LaravelApp -->|TCP:3306| MySQL[(MySQL Database)]
        Cron[Cron Job Harian] -->|Dump Jam 02:00| Backup[Folder /var/backups/masjid]
    end
    
    GitHub[(GitHub Repo Fork)] -.->|Git Pull Deployment| LaravelApp
```

- **Penyedia Layanan:** Sumopod Cloud.
- **Spesifikasi Server:** 2 Virtual CPU, 2 GB RAM, 20-40 GB NVMe/SSD Storage, Region Jakarta (latensi rendah dari Sumatera Barat).
- **Sistem Operasi:** Ubuntu Server 24.04 LTS (Long Term Support).
- **Web Server:** Nginx (efisien dalam konsumsi memori dibanding Apache).
- **Database Server:** MySQL 8.0 Server (karakter set `utf8mb4`).
- **PHP Environment:** PHP versi 8.2 / 8.3 dengan ekstensi: `php-fpm`, `php-mysql`, `php-mbstring`, `php-xml`, `php-bcmath`, `php-curl`, `php-zip`.
- **Dependency & Package Manager:** Composer v2.x & Git.
- **Domain & DNS:** Domain dibeli melalui Sumopod, DNS Management A-Record diarahkan ke Public IP VPS.

---

## 8. Milestone & Timeline Pelaksanaan (4 Minggu)

| Minggu | Fokus Kerja | Aktivitas Utama | Output / Deliverable |
| :---: | :--- | :--- | :--- |
| **Minggu 1** | Persiapan & Server | - Buat akun GitHub & fork repo Buku Masjid<br>- Order VPS Sumopod & registrasi domain<br>- Setup DNS A Record<br>- Hardening dasar server Ubuntu (UFW, user, update) | - Akun repo siap<br>- VPS & domain aktif dan terhubung |
| **Minggu 2** | Instalasi & Deployment | - Instalasi stack: Nginx, PHP-FPM, MySQL, Composer<br>- Clone repositori ke `/var/www/buku-masjid`<br>- Konfigurasi file `.env` & migrate database<br>- Konfigurasi Nginx Server Block & pasang SSL Certbot | - Web Buku Masjid online dengan HTTPS<br>- Database terhubung |
| **Minggu 3** | Konfigurasi & Uji Coba | - Kustomisasi identitas Masjid Al Ikhlas Kotomandakek<br>- Setup kategori kas & input saldo awal<br>- Pembuatan 3 akun pengurus DKM<br>- Testing mandiri: transaksi, laporan, jadwal khatib, auto-backup cron | - Sistem terisi data awal<br>- Fitur teruji tanpa bug fatal |
| **Minggu 4** | Pelatihan & Serah Terima | - Pertemuan tatap muka dengan DKM Masjid Al Ikhlas<br>- Pendampingan penggunaan sistem untuk Bendahara & Sekretaris<br>- Penyerahan lembar panduan ringkas (cheat sheet)<br>- Penandatanganan berita acara serah terima & dokumentasi | - DKM mandiri mengoperasikan sistem<br>- Berkas laporan untuk kampus lengkap |

---

## 9. Risiko & Mitigasi

| No | Potensi Risiko | Dampak | Peluang | Rencana Mitigasi Praktis |
| :---: | :--- | :---: | :---: | :--- |
| 1 | **Pengurus DKM lupa password login** | Sedang | Tinggi | Najmil menyimpan akun Super Admin darurat untuk mereset password akun DKM jika diminta. |
| 2 | **Server down setelah reboot** | Tinggi | Rendah | Mengaktifkan systemd service auto-start (`systemctl enable nginx mysql php-fpm`). |
| 3 | **Database rusak atau salah hapus** | Kritis | Rendah | Auto-backup setiap malam ke `/var/backups/masjid/` + salinan offline berkala di laptop Najmil. |
| 4 | **Pengurus canggung memakai web (gaptek)** | Sedang | Sedang | Menyusun panduan visual 1 lembar (cheat sheet) langkah demi langkah yang sangat sederhana dan mendampingi input kas di hari Jumat pertama. |
| 5 | **Masa aktif VPS/domain habis** | Kritis | Sedang | Memberikan jadwal perpanjangan dan estimasi biaya tahunan ke bendahara DKM sejak awal serah terima. |

---

## 10. Kriteria Penerimaan (Definition of Done)

Proyek dinyatakan selesai secara resmi apabila memenuhi checklist kriteria berikut:
- [ ] Website Buku Masjid dapat diakses publik melalui domain resmi via protokol HTTPS tanpa peringatan keamanan browser.
- [ ] Profil masjid sudah disesuaikan menjadi "Masjid Al Ikhlas Kotomandakek, Pariaman".
- [ ] Minimal 3 akun pengguna DKM (Ketua, Bendahara, Sekretaris) berhasil dibuat dan dapat login secara independen.
- [ ] Kategori transaksi kas (infaq, sedekah, operasional) dan Saldo Awal kas berhasil diinput ke dalam sistem.
- [ ] Berhasil melakukan minimal 1 simulasi transaksi kas masuk dan 1 kas keluar dengan kalkulasi saldo yang akurat.
- [ ] Laporan buku kas bulanan berhasil ditampilkan dan diuji cetak (*print preview*).
- [ ] Minimal 1 data jadwal khatib shalat Jumat terdekat berhasil diinput dan tampil di portal publik.
- [ ] Script auto-backup database harian terverifikasi aktif pada crontab server.
- [ ] Pelatihan tatap muka bersama pengurus DKM telah terlaksana.
- [ ] Lembar panduan singkat (cheat sheet) dan berita acara serah terima telah diserahkan dan ditandatangani DKM.

---

# TAHAP 3: ROADMAP TEKNIS & CHECKLIST EKSEKUSI

Berikut adalah panduan langkah demi langkah teknis yang dapat Najmil jadikan panduan eksekusi di terminal dan browser:

### Fase 1: Persiapan Repositori & Akun (Lokal)
- [ ] Buat akun GitHub (jika belum ada) dan pastikan profil rapi.
- [ ] Buka repositori `https://github.com/buku-masjid/buku-masjid` lalu klik tombol **Fork** ke akun GitHub pribadimu.
- [ ] Clone fork repositori ke laptop lokal untuk inspeksi struktur kode dan dependensi Laravel.

### Fase 2: Pengadaan Infrastruktur di Sumopod
- [ ] Registrasi akun di Sumopod dan top up saldo/metode pembayaran.
- [ ] Deploy instance VPS baru:
  - **OS:** Ubuntu 24.04 LTS (64-bit)
  - **Spesifikasi:** 2 vCPU, 2GB RAM
  - **Region:** Jakarta
- [ ] Beli nama domain masjid di Sumopod (atau provider domain pilihan).
- [ ] Masuk ke menu DNS Management domain, buat **A Record**:
  - `Host: @` ➔ `Value: <Public-IP-VPS>`
  - `Host: www` ➔ `Value: <Public-IP-VPS>`
- [ ] Tunggu propagasi DNS (dapat dicek berkala lewat situs `dnschecker.org`).

### Fase 3: Server Provisioning & Hardening (SSH VPS)
- [ ] Login ke server via terminal: `ssh root@<IP_VPS>`.
- [ ] Update repositori dan paket OS:
  ```bash
  apt update && apt upgrade -y
  ```
- [ ] Buat user non-root dengan hak sudo:
  ```bash
  adduser najmil
  usermod -aG sudo najmil
  ```
- [ ] Konfigurasi Firewall UFW:
  ```bash
  ufw allow OpenSSH
  ufw allow 'Nginx Full'
  ufw enable
  ```
- [ ] Install Web Server Nginx:
  ```bash
  apt install nginx -y
  systemctl enable nginx && systemctl start nginx
  ```
- [ ] Install Database MySQL Server:
  ```bash
  apt install mysql-server -y
  systemctl enable mysql && systemctl start mysql
  mysql_secure_installation
  ```
- [ ] Install PHP & Ekstensi yang dibutuhkan:
  ```bash
  apt install php-fpm php-mysql php-mbstring php-xml php-bcmath php-curl php-zip unzip git curl -y
  ```
- [ ] Install Composer secara global:
  ```bash
  curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
  php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
  ```

### Fase 4: Konfigurasi Database & Deployment Aplikasi
- [ ] Masuk ke MySQL shell dan siapkan database khusus:
  ```sql
  CREATE DATABASE buku_masjid CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  CREATE USER 'masjid_user'@'localhost' IDENTIFIED BY 'PasswordKuat123!';
  GRANT ALL PRIVILEGES ON buku_masjid.* TO 'masjid_user'@'localhost';
  FLUSH PRIVILEGES;
  EXIT;
  ```
- [ ] Clone fork repositori ke direktori web server:
  ```bash
  cd /var/www
  git clone https://github.com/najmilfatihah/buku-masjid.git buku-masjid
  cd /var/www/buku-masjid
  ```
- [ ] Install dependensi PHP:
  ```bash
  composer install --no-dev --optimize-autoloader
  ```
- [ ] Salin dan konfigurasi file environment:
  ```bash
  cp .env.example .env
  nano .env
  ```
  *(Sesuaikan `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://namadomainmasjid.com`, serta parameter DB: `DB_DATABASE=buku_masjid`, `DB_USERNAME=masjid_user`, `DB_PASSWORD=PasswordKuat123!`)*.
- [ ] Generate Application Key & Jalankan Migrasi:
  ```bash
  php artisan key:generate
  php artisan migrate --seed --force
  php artisan storage:link
  ```
- [ ] Atur kepemilikan dan permission direktori:
  ```bash
  chown -R www-data:www-data /var/www/buku-masjid
  chmod -R 775 /var/www/buku-masjid/storage /var/www/buku-masjid/bootstrap/cache
  ```

### Fase 5: Konfigurasi Nginx & Penerbitan SSL
- [ ] Buat file konfigurasi virtual host Nginx:
  ```bash
  nano /etc/nginx/sites-available/buku-masjid
  ```
  *(Arahkan `root` ke `/var/www/buku-masjid/public`, atur `index index.php`, konfigurasi blok `location /` dan `location ~ \.php$` yang mengarah ke socket `php-fpm`)*.
- [ ] Aktifkan site dan reload Nginx:
  ```bash
  ln -s /etc/nginx/sites-available/buku-masjid /etc/nginx/sites-enabled/
  rm /etc/nginx/sites-enabled/default
  nginx -t && systemctl reload nginx
  ```
- [ ] Pasang Certbot dan terbitkan sertifikat SSL Let's Encrypt:
  ```bash
  apt install certbot python3-certbot-nginx -y
  certbot --nginx -d namadomainmasjid.com -d www.namadomainmasjid.com
  ```

### Fase 6: Optimasi Produksi & Auto-Backup
- [ ] Jalankan caching konfigurasi Laravel:
  ```bash
  php artisan config:cache
  php artisan route:cache
  php artisan view:cache
  ```
- [ ] Buat direktori dan script backup:
  ```bash
  mkdir -p /var/backups/masjid
  nano /usr/local/bin/backup-masjid.sh
  ```
  *(Isi script dengan perintah `mysqldump` terkompresi dengan format tanggal `backup-$(date +\%F).sql.gz` dan hapus backup > 14 hari)*.
- [ ] Pasang script di crontab sistem (`crontab -e`):
  ```bash
  0 2 * * * /usr/local/bin/backup-masjid.sh > /dev/null 2>&1
  ```

### Fase 7: Uji Coba, Data Setup & Serah Terima
- [ ] Login ke aplikasi via browser menggunakan akun admin default bawaan seed.
- [ ] Ubah nama masjid, alamat, dan ganti password admin default dengan password aman.
- [ ] Input data saldo awal dan buat kategori kas operasional serta infaq.
- [ ] Buat akun khusus Bendahara dan Sekretaris.
- [ ] Datangi pengurus DKM Masjid Al Ikhlas Kotomandakek untuk sesi pelatihan langsung.
- [ ] Serahkan cheat sheet 1 lembar dan minta tanda tangan berita acara serah terima.
