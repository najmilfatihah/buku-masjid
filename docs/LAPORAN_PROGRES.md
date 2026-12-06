# Laporan Progres Implementasi Buku Masjid
**Masjid Al Ikhlas Kotomandakek, Pariaman**

| Informasi | Keterangan |
| :--- | :--- |
| **Mahasiswa / Pelaksana** | Najmil (UPI YPTK Padang) |
| **Akun GitHub** | [@najmilfatihah](https://github.com/najmilfatihah) |
| **Repositori** | [najmilfatihah/buku-masjid](https://github.com/najmilfatihah/buku-masjid) |
| **Tanggal Pembaruan** | 6 Desember 2026 |
| **Status Saat Ini** | Tahap Pengembangan & Pengujian Lokal (~50%) |

---

## 1. Ringkasan Progres

### ✅ Yang Sudah Selesai
1. **Dokumen Perencanaan Sistem (PRD & Roadmap Teknis):**  
   Dokumen perencanaan lengkap telah disusun pada berkas [`PRD_Buku_Masjid_Al_Ikhlas.md`](./PRD_Buku_Masjid_Al_Ikhlas.md).
2. **Akun GitHub & Fork Repositori:**  
   Akun GitHub `@najmilfatihah` aktif dan repositori sumber terbuka `buku-masjid/buku-masjid` telah di-fork ke `https://github.com/najmilfatihah/buku-masjid`.
3. **Instalasi & Pengujian Lokal (Laptop):**  
   - Lingkungan server lokal (Laragon: PHP, MySQL, Composer, Git) telah terpasang.
   - Kode aplikasi di-clone dan dependensi Laravel diinstal.
   - Database `buku_masjid` dibuat, dimigrasikan, dan diisi data awal (`4` struktur pengguna bawaan: Admin, Ketua, Sekretaris, Bendahara).
   - Aplikasi berhasil dijalankan di `http://127.0.0.1:8000` dan Admin berhasil login.
4. **Kustomisasi Profil Masjid:**  
   Identitas awal aplikasi telah diubah dari data contoh menjadi **Masjid Al Ikhlas Kotomandakek**.

---

### ⏳ Yang Belum Selesai / Tahap Selanjutnya
1. **Uji Coba Fitur Operasional di Lokal:**
   - Simulasi input transaksi kas masuk dan kas keluar.
   - Pengujian tampilan laporan buku kas dan cetak laporan.
   - Pengisian jadwal khatib Jumat terdekat.
   - Penyesuaian kredensial (email & password) untuk akun Ketua, Bendahara, dan Sekretaris DKM.
2. **Pengadaan Server (VPS) & Nama Domain:**  
   Akun Sumopod telah dibuat, namun pemesanan VPS dan domain belum dilakukan karena menunggu ketersediaan anggaran/saldo (saat ini aplikasi baru dapat diakses secara lokal di laptop).
3. **Deployment Produksi & Keamanan:**  
   Instalasi stack di Ubuntu 24.04 (Nginx, PHP-FPM, MySQL), aktivasi HTTPS/SSL (Certbot), dan konfigurasi auto-backup database harian.
4. **Pelatihan & Serah Terima ke DKM Masjid:**  
   Pendampingan penggunaan langsung untuk pengurus DKM Masjid Al Ikhlas Kotomandakek, penyerahan panduan ringkas (cheat sheet), dan berita acara serah terima.

---

## 2. Referensi Dokumen
- [Product Requirements Document (PRD) & Roadmap Teknis](./PRD_Buku_Masjid_Al_Ikhlas.md)
