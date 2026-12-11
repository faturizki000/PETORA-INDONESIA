PETORA INDONESIA

Integrated Petcare & Petshop Management System

<p align="center">
  <strong>One Integrated Platform for Petcare Services and Petshop Operations</strong>
</p>---

1. Project Overview

PETORA INDONESIA adalah aplikasi berbasis web yang dirancang untuk mengintegrasikan pengelolaan layanan petcare dan operasional petshop dalam satu sistem terpusat.

Sistem ini menggabungkan pengelolaan pelanggan, data hewan peliharaan, reservasi layanan, pemeriksaan medis, grooming, transaksi kasir, produk, inventaris, pengadaan barang, pembayaran, serta pelaporan operasional.

PETORA INDONESIA menggunakan satu basis data terintegrasi sehingga aktivitas petcare dan petshop dapat dikelola melalui platform yang sama dengan pembagian hak akses berdasarkan peran pengguna.

Project Identity

Informasi| Keterangan
Project Name| PETORA INDONESIA
Application Type| Web Application
System Category| Integrated Petcare & Petshop Management
Business Model| Single Business
Architecture| Fullstack Monolith
Frontend| Next.js, React, TypeScript
Styling| Tailwind CSS
Backend| Next.js Server Actions & Route Handlers
Database| PostgreSQL
ORM| Prisma
Authentication| Auth.js
UI Language| Bahasa Indonesia
Design Concept| Modern Pet Friendly
Development Status| Planning & Functional Specification

---

2. Background

Pengelolaan bisnis petcare dan petshop melibatkan berbagai aktivitas yang saling berkaitan.

Aktivitas tersebut meliputi:

- Pengelolaan data pelanggan.
- Pendataan hewan peliharaan.
- Pengaturan layanan petcare.
- Reservasi dan penjadwalan layanan.
- Pemeriksaan kesehatan hewan.
- Grooming dan perawatan.
- Penjualan produk melalui kasir.
- Pengelolaan stok barang.
- Pengadaan produk dari supplier.
- Pengelolaan transaksi dan pembayaran.
- Pemantauan aktivitas operasional.
- Pembuatan laporan bisnis.

Apabila aktivitas tersebut dikelola secara terpisah, proses pencatatan dan pemantauan dapat menjadi tidak konsisten.

PETORA INDONESIA dirancang sebagai sistem terintegrasi untuk menyatukan proses tersebut dalam satu aplikasi.

---

3. Project Objectives

Tujuan pengembangan PETORA INDONESIA:

1. Menyediakan platform terpusat untuk operasional petcare dan petshop.
2. Mempermudah pelanggan melakukan reservasi layanan petcare.
3. Menyediakan pengelolaan data hewan peliharaan secara terstruktur.
4. Membantu staf menjalankan aktivitas pelayanan dan transaksi.
5. Menyediakan sistem kasir internal untuk penjualan produk petshop.
6. Mengelola persediaan dan pergerakan stok barang.
7. Mengelola proses pembelian dan penerimaan barang.
8. Mengintegrasikan transaksi dan pembayaran.
9. Menyediakan laporan operasional dan keuangan.
10. Menerapkan pengendalian akses berdasarkan role dan permission.
11. Menyediakan histori aktivitas untuk kebutuhan pemantauan dan audit.

---

4. Business Model

PETORA INDONESIA menggunakan model Single Business, yaitu satu perusahaan yang mengelola seluruh aktivitas petcare dan petshop melalui satu sistem.

4.1 Petcare Business

Petcare merupakan layanan yang dapat diakses oleh pelanggan melalui Customer Portal.

Fitur utamanya:

- Registrasi dan login pelanggan.
- Pengelolaan profil pelanggan.
- Pengelolaan profil hewan.
- Informasi layanan petcare.
- Reservasi layanan.
- Pemantauan status booking.
- Riwayat layanan.
- Riwayat medis yang diizinkan.
- Notifikasi.
- Review dan rating.

4.2 Petshop Business

Petshop digunakan untuk aktivitas penjualan produk melalui sistem kasir internal.

Fitur utamanya:

- Pengelolaan produk.
- Pengelolaan kategori produk.
- Pengelolaan merek dan varian.
- Pencarian produk.
- Pemindaian barcode.
- Transaksi kasir.
- Pengelolaan pelanggan transaksi.
- Pembayaran.
- Pencetakan atau penerbitan struk.
- Pengelolaan stok.
- Retur penjualan.

Batasan Petshop:

Petshop tidak menyediakan katalog belanja online untuk pelanggan. Tidak terdapat shopping cart pelanggan, checkout online, marketplace, maupun akses POS untuk Customer.

Penjualan produk hanya dilakukan melalui POS internal oleh Admin atau Staff yang memiliki izin.

---

5. User Roles & Access Control

Sistem memiliki tiga kelompok pengguna utama.

5.1 Customer

Customer adalah pelanggan yang menggunakan layanan petcare.

Hak akses:

- Registrasi akun.
- Login dan logout.
- Melihat dan memperbarui profil.
- Menambahkan data hewan.
- Memperbarui data hewan.
- Melihat katalog layanan.
- Membuat booking.
- Melihat status booking.
- Melihat riwayat booking.
- Melihat riwayat layanan yang diizinkan.
- Menerima notifikasi.
- Memberikan review dan rating.

Customer tidak memiliki akses ke dashboard internal, manajemen inventaris, laporan, atau POS.

5.2 Admin

Admin bertanggung jawab mengelola keseluruhan sistem.

Hak akses:

- Dashboard administrasi.
- Pengelolaan customer.
- Pengelolaan staff.
- Pengelolaan role dan permission.
- Pengelolaan layanan petcare.
- Pengelolaan booking.
- Pengelolaan data medis sesuai kewenangan.
- Pengelolaan produk.
- Pengelolaan kategori dan merek.
- Pengelolaan POS.
- Pengelolaan inventaris.
- Pengelolaan supplier.
- Pengelolaan procurement.
- Pengelolaan transaksi dan pembayaran.
- Pengelolaan laporan.
- Pengelolaan pengaturan sistem.
- Pemantauan audit log.

5.3 Staff

Staff merupakan pengguna internal yang menjalankan aktivitas operasional sesuai tugas dan izin yang diberikan.

Jenis role Staff yang direncanakan:

Role| Tanggung Jawab
Cashier| Transaksi POS dan pembayaran
Petcare Staff| Booking dan operasional pelayanan
Groomer| Pelaksanaan layanan grooming
Veterinarian| Pemeriksaan dan pencatatan medis
Inventory Staff| Pengelolaan stok dan inventaris

Hak akses Staff dibatasi berdasarkan role dan permission. Tidak semua Staff dapat mengakses seluruh modul.

---

6. System Modules

PETORA INDONESIA terdiri dari beberapa modul utama.

6.1 Customer Portal

Portal pelanggan untuk mengakses layanan petcare.

Dashboard Customer

- Ringkasan data pelanggan.
- Jumlah hewan terdaftar.
- Booking aktif.
- Jadwal layanan berikutnya.
- Notifikasi terbaru.
- Ringkasan riwayat layanan.

Authentication

- Registrasi.
- Login.
- Logout.
- Pengelolaan sesi.
- Lupa password.
- Penggantian password.

Customer Profile

- Nama pelanggan.
- Email.
- Nomor telepon.
- Alamat.
- Foto profil.
- Informasi akun.

Pet Profile

- Nama hewan.
- Jenis hewan.
- Ras.
- Jenis kelamin.
- Tanggal lahir atau estimasi usia.
- Berat badan.
- Warna.
- Foto hewan.
- Catatan khusus.

Pet Medical History

- Riwayat pemeriksaan.
- Riwayat vaksinasi.
- Riwayat perawatan.
- Catatan medis yang dapat diakses pelanggan.
- Informasi resep atau tindakan sesuai izin.

Service Catalog

- Daftar layanan.
- Kategori layanan.
- Deskripsi layanan.
- Harga.
- Durasi.
- Persyaratan layanan.

Booking

- Pemilihan hewan.
- Pemilihan layanan.
- Pemilihan jadwal.
- Pengiriman permintaan booking.
- Status booking.
- Pembatalan sesuai kebijakan.
- Riwayat reservasi.

Notification

- Informasi booking.
- Perubahan status.
- Pengingat jadwal.
- Informasi layanan.

Review & Rating

- Penilaian layanan.
- Komentar pelanggan.
- Histori review.

6.2 Petcare Management

Modul pengelolaan layanan petcare oleh Admin dan Staff berwenang.

Submodul:

Service Category Management

- Tambah kategori.
- Edit kategori.
- Hapus atau nonaktifkan kategori.
- Pengelompokan layanan.

Service Management

- Nama layanan.
- Kategori.
- Deskripsi.
- Harga.
- Durasi.
- Status layanan.
- Persyaratan layanan.

Veterinarian Management

- Data dokter hewan.
- Profil dan informasi kontak.
- Jadwal praktik.
- Status aktif.
- Riwayat penugasan.

Groomer Management

- Data groomer.
- Informasi staff.
- Jadwal kerja.
- Status aktif.
- Riwayat pekerjaan.

Schedule Management

- Jadwal operasional.
- Jadwal dokter.
- Jadwal groomer.
- Ketersediaan slot.
- Pengaturan hari libur.
- Pengaturan kapasitas layanan.

Booking Management

- Daftar booking.
- Detail booking.
- Konfirmasi booking.
- Penolakan booking.
- Perubahan jadwal.
- Pembatalan.
- Check-in.
- Pemantauan status layanan.

Appointment Calendar

- Tampilan kalender.
- Jadwal harian.
- Jadwal mingguan.
- Jadwal bulanan.
- Filter berdasarkan layanan.
- Filter berdasarkan petugas.
- Filter berdasarkan status.

Service Processing

- Pemeriksaan data booking.
- Penugasan petugas.
- Proses pelayanan.
- Catatan pelaksanaan.
- Penyelesaian layanan.

Medical Examination

- Data pemeriksaan.
- Keluhan.
- Hasil pemeriksaan.
- Diagnosis.
- Tindakan.
- Catatan dokter hewan.

Vaccination Management

- Jenis vaksin.
- Tanggal vaksinasi.
- Jadwal vaksin berikutnya.
- Petugas pelaksana.
- Catatan vaksinasi.

Treatment Management

- Jenis perawatan.
- Tanggal tindakan.
- Deskripsi tindakan.
- Petugas.
- Catatan hasil.

Prescription Records

- Data resep.
- Nama obat.
- Aturan penggunaan.
- Dosis.
- Catatan dokter.

6.3 Petshop POS

Modul kasir internal untuk transaksi penjualan produk.

POS Dashboard

- Ringkasan penjualan.
- Transaksi hari ini.
- Total transaksi.
- Ringkasan pembayaran.
- Status shift kasir.

Cashier Interface

- Pencarian produk.
- Pencarian berdasarkan nama.
- Pencarian SKU.
- Pencarian barcode.
- Pemilihan produk.
- Pengaturan kuantitas.
- Perhitungan subtotal.
- Diskon.
- Pajak jika dikonfigurasi.
- Total pembayaran.

Customer Selection

POS mendukung dua jenis pelanggan:

1. Walk-in Customer.
2. Registered Customer.

Walk-in Customer dapat melakukan pembelian tanpa memiliki akun atau memberikan identitas pelanggan.

Registered Customer dipilih dari data customer yang telah terdaftar di Customer Portal. Sistem menggunakan data pelanggan yang sama dan tidak membuat akun pelanggan ganda.

Payment Processing

- Pemilihan metode pembayaran.
- Input nominal pembayaran.
- Perhitungan kembalian.
- Penyimpanan transaksi.
- Status pembayaran.
- Penerbitan struk.

Transaction Management

- Riwayat transaksi.
- Detail transaksi.
- Pencarian transaksi.
- Filter tanggal.
- Filter kasir.
- Filter metode pembayaran.
- Status transaksi.

Sales Return

- Pengajuan retur.
- Pemilihan transaksi.
- Pemilihan item.
- Kuantitas retur.
- Alasan retur.
- Proses pengembalian dana atau penyelesaian sesuai kebijakan.

Cashier Shift

- Pembukaan shift.
- Modal awal kas.
- Pencatatan transaksi.
- Cash in.
- Cash out.
- Penutupan shift.
- Rekonsiliasi kas.

6.4 Product Management

Pengelolaan master produk petshop.

Fitur:

- Data produk.
- Kategori produk.
- Merek produk.
- Varian produk.
- SKU.
- Barcode.
- Foto produk.
- Deskripsi.
- Harga beli.
- Harga jual.
- Status produk.
- Informasi satuan.

6.5 Inventory Management

Pengelolaan persediaan produk.

Fitur:

- Daftar stok.
- Stok tersedia.
- Stok minimum.
- Stok masuk.
- Stok keluar.
- Penyesuaian stok.
- Stock opname.
- Stock movement.
- Histori perubahan stok.
- Notifikasi stok minimum.

Setiap perubahan stok harus memiliki catatan pergerakan agar histori persediaan dapat ditelusuri.

6.6 Procurement Management

Pengelolaan pembelian barang dari supplier.

Supplier Management

- Nama supplier.
- Alamat.
- Kontak.
- Email.
- Informasi perusahaan.
- Status supplier.

Purchase Order

- Nomor purchase order.
- Supplier.
- Tanggal pemesanan.
- Daftar barang.
- Kuantitas.
- Harga pembelian.
- Total pesanan.
- Status purchase order.

Goods Receiving

- Penerimaan barang.
- Pemeriksaan barang.
- Kuantitas diterima.
- Barang rusak atau tidak sesuai.
- Verifikasi penerimaan.
- Pembaruan stok.

Purchase History

- Histori pembelian.
- Detail pesanan.
- Detail penerimaan.
- Status pembelian.
- Informasi supplier.

6.7 Payment & Transaction Management

Modul terpusat untuk mengelola pembayaran dan transaksi.

Fitur:

- Transaksi POS.
- Transaksi petcare.
- Metode pembayaran.
- Catatan pembayaran.
- Status pembayaran.
- Verifikasi pembayaran.
- Invoice.
- Receipt.
- Refund.
- Riwayat transaksi.

Transaksi petcare dan POS tetap dibedakan berdasarkan sumber transaksi, tetapi menggunakan sistem pencatatan pembayaran yang terintegrasi.

6.8 Admin Dashboard

Dashboard utama untuk Admin.

Informasi yang dapat ditampilkan:

- Total customer.
- Total hewan terdaftar.
- Booking hari ini.
- Booking aktif.
- Layanan selesai.
- Penjualan produk.
- Pendapatan layanan.
- Total transaksi.
- Ringkasan pembayaran.
- Produk dengan stok minimum.
- Aktivitas operasional terbaru.

6.9 Staff Dashboard

Dashboard internal berdasarkan role.

Contoh:

- Cashier Dashboard.
- Petcare Staff Dashboard.
- Veterinarian Dashboard.
- Groomer Dashboard.
- Inventory Dashboard.

Setiap dashboard hanya menampilkan informasi dan fungsi yang relevan dengan kewenangan pengguna.

6.10 Reporting & Analytics

Modul laporan untuk pemantauan aktivitas bisnis.

Sales Reports

- Laporan penjualan produk.
- Penjualan harian.
- Penjualan bulanan.
- Penjualan berdasarkan produk.
- Penjualan berdasarkan kasir.

Petcare Reports

- Laporan booking.
- Laporan layanan.
- Laporan pendapatan layanan.
- Laporan layanan berdasarkan kategori.
- Laporan aktivitas petugas.

Transaction Reports

- Laporan transaksi.
- Laporan pembayaran.
- Laporan refund.
- Laporan metode pembayaran.

Inventory Reports

- Laporan stok.
- Laporan stok masuk.
- Laporan stok keluar.
- Laporan penyesuaian stok.
- Laporan stock opname.

Procurement Reports

- Laporan pembelian.
- Laporan penerimaan barang.
- Laporan supplier.
- Riwayat pengadaan.

Cashier Reports

- Laporan shift.
- Laporan kas masuk.
- Laporan kas keluar.
- Laporan selisih kas.

6.11 System Management

Pengelolaan konfigurasi dan keamanan sistem.

Fitur:

- User management.
- Role management.
- Permission management.
- System settings.
- Notification settings.
- File management.
- Audit logging.
- Error handling.
- Backup management.

---

7. Main Business Workflows

7.1 Customer Booking Workflow

1. Customer melakukan registrasi atau login.
2. Customer melengkapi profil.
3. Customer menambahkan data hewan.
4. Customer membuka katalog layanan.
5. Customer memilih layanan.
6. Customer memilih hewan.
7. Customer memilih jadwal yang tersedia.
8. Customer mengirim booking.
9. Sistem menyimpan booking.
10. Staff memeriksa permintaan.
11. Staff mengonfirmasi atau menolak booking.
12. Customer menerima notifikasi.
13. Customer datang untuk check-in.
14. Petugas melaksanakan layanan.
15. Staff memperbarui status layanan.
16. Layanan diselesaikan.
17. Riwayat layanan tersimpan.

7.2 Petcare Service Workflow

1. Staff membuka daftar booking.
2. Staff memeriksa detail booking.
3. Staff melakukan check-in.
4. Sistem mencatat waktu kedatangan.
5. Staff melakukan penugasan petugas.
6. Petugas memulai pelayanan.
7. Petugas mencatat hasil pemeriksaan atau tindakan.
8. Data pelayanan disimpan.
9. Status layanan diperbarui.
10. Transaksi layanan diproses.
11. Pembayaran dicatat.
12. Layanan ditandai selesai.

7.3 POS Sales Workflow

1. Cashier login.
2. Cashier membuka shift.
3. Cashier membuka halaman POS.
4. Cashier mencari atau memindai produk.
5. Cashier menambahkan produk ke keranjang internal.
6. Cashier menentukan kuantitas.
7. Cashier memilih jenis pelanggan.
8. Jika registered customer, cashier memilih data pelanggan yang sudah ada.
9. Sistem menghitung subtotal dan total.
10. Cashier memilih metode pembayaran.
11. Pembayaran diproses.
12. Sistem menyimpan transaksi.
13. Stok produk diperbarui.
14. Sistem menerbitkan struk.

7.4 Inventory Workflow

1. Admin atau Inventory Staff membuka modul inventaris.
2. Pengguna memilih aktivitas stok.
3. Pengguna memasukkan data barang.
4. Pengguna menentukan kuantitas.
5. Sistem memvalidasi data.
6. Sistem memperbarui saldo stok.
7. Sistem mencatat stock movement.
8. Histori perubahan stok dapat ditelusuri.

7.5 Procurement Workflow

1. Admin atau Inventory Staff memilih supplier.
2. Pengguna membuat purchase order.
3. Pengguna menambahkan produk.
4. Purchase order disimpan.
5. Barang diterima.
6. Petugas memeriksa barang.
7. Kuantitas penerimaan dicatat.
8. Penerimaan diverifikasi.
9. Sistem memperbarui stok.
10. Histori pengadaan disimpan.

---

8. Application Architecture

PETORA INDONESIA menggunakan arsitektur Fullstack Monolith.

Frontend dan backend berada dalam satu aplikasi Next.js, tetapi tanggung jawab setiap lapisan dipisahkan secara terstruktur.

8.1 Architecture Layers

Presentation Layer

- Customer Portal.
- Admin Dashboard.
- Staff Dashboard.
- POS Interface.
- Reusable UI Components.

Application Layer

- Authentication.
- Authorization.
- Business Logic.
- Validation.
- Server Actions.
- Route Handlers.

Data Access Layer

- Prisma ORM.
- Database Queries.
- Transaction Management.
- Data Mapping.

Database Layer

- PostgreSQL.
- Relational Tables.
- Constraints.
- Indexes.
- Foreign Keys.

8.2 Architecture Diagram

                    PETORA INDONESIA
                            |
                    Next.js Application
                            |
          +-----------------+-----------------+
          |                 |                 |
     Customer Portal   Admin Dashboard   Staff Dashboard
          |                 |                 |
          +-----------------+-----------------+
                            |
                     Application Layer
                            |
          +-----------------+-----------------+
          |                 |                 |
      Server Actions   Route Handlers    Auth.js
          |                 |                 |
          +-----------------+-----------------+
                            |
                     Business Logic
                            |
                       Prisma ORM
                            |
                       PostgreSQL
                            |
          +-----------------+-----------------+
          |                 |                 |
       Petcare          Petshop POS       Inventory
          |                 |                 |
          +-----------------+-----------------+
                            |
                    Integrated Database

8.3 Architecture Principles

- Single application deployment.
- Single business database.
- Modular code organization.
- Separation of concerns.
- Centralized authentication.
- Role-based authorization.
- Reusable components.
- Server-side validation.
- Database transaction integrity.
- Consistent error handling.

---

9. Technology Stack

Technology| Purpose
Next.js| Fullstack web framework
React| User interface
TypeScript| Type safety
Tailwind CSS| Styling
PostgreSQL| Relational database
Prisma ORM| Database access
Auth.js| Authentication
Zod| Schema validation
React Hook Form| Form management
shadcn/ui| UI components
TanStack Table| Data table
Recharts| Data visualization
Lucide React| Icon library

Versi dependency akan ditentukan dan dikunci pada saat implementasi berdasarkan kompatibilitas antar-library.

---

10. Database Design

PETORA INDONESIA menggunakan PostgreSQL sebagai satu database terintegrasi.

Rancangan entitas awal dibagi menjadi beberapa domain.

10.1 Authentication & Authorization

Entity| Description
users| Data akun pengguna
accounts| Akun autentikasi eksternal
sessions| Sesi pengguna
roles| Daftar role
permissions| Daftar permission
user_roles| Relasi user dan role
role_permissions| Relasi role dan permission

10.2 Customer Management

Entity| Description
customers| Profil pelanggan
customer_addresses| Alamat pelanggan

10.3 Pet Management

Entity| Description
pets| Data hewan peliharaan
pet_types| Jenis hewan
pet_breeds| Ras hewan
medical_records| Riwayat medis
vaccinations| Data vaksinasi
treatments| Data perawatan
prescriptions| Data resep

10.4 Petcare Management

Entity| Description
service_categories| Kategori layanan
services| Master layanan
service_prices| Histori atau konfigurasi harga
schedules| Jadwal pelayanan
bookings| Data booking
booking_details| Detail layanan booking
veterinarians| Data dokter hewan
groomers| Data groomer

10.5 Product Management

Entity| Description
products| Master produk
product_categories| Kategori produk
brands| Merek produk
product_variants| Varian produk

10.6 Inventory Management

Entity| Description
inventories| Saldo stok
stock_movements| Histori pergerakan stok
stock_adjustments| Penyesuaian stok
stock_opnames| Data stock opname

10.7 Procurement Management

Entity| Description
suppliers| Data supplier
purchase_orders| Data purchase order
purchase_order_items| Detail purchase order
goods_receipts| Data penerimaan barang
goods_receipt_items| Detail penerimaan barang

10.8 POS Management

Entity| Description
pos_transactions| Transaksi POS
pos_transaction_items| Detail item transaksi
sales_returns| Data retur
sales_return_items| Detail retur
cashier_shifts| Shift kasir
cash_movements| Pergerakan kas

10.9 Payment Management

Entity| Description
payments| Data pembayaran
payment_methods| Metode pembayaran
refunds| Data pengembalian dana

10.10 System Management

Entity| Description
notifications| Data notifikasi
reviews| Review pelanggan
settings| Konfigurasi sistem
audit_logs| Catatan aktivitas sistem

Catatan desain database:

Daftar tersebut merupakan rancangan entitas awal, bukan skema final. Struktur tabel, foreign key, relasi, indeks, constraint, dan normalisasi akan ditetapkan pada tahap perancangan ERD dan implementasi Prisma Schema.

---

11. Core Business Rules

Aturan bisnis berikut menjadi dasar implementasi sistem.

11.1 Customer Rules

- Customer hanya dapat mengakses data miliknya sendiri.
- Customer dapat memiliki lebih dari satu hewan.
- Data hewan terhubung dengan customer pemilik.
- Customer tidak dapat mengakses halaman internal.
- Customer tidak dapat melakukan transaksi POS.

11.2 Booking Rules

- Booking harus memiliki customer.
- Booking harus terhubung dengan hewan.
- Booking harus memiliki layanan.
- Booking harus memiliki jadwal.
- Booking hanya dapat menggunakan jadwal yang tersedia.
- Perubahan status booking harus tercatat.
- Booking yang dibatalkan tidak boleh diproses sebagai layanan aktif.

11.3 POS Rules

- POS hanya dapat diakses oleh pengguna internal berizin.
- Transaksi dapat menggunakan Walk-in Customer.
- Transaksi dapat menggunakan Registered Customer.
- Registered Customer harus berasal dari data customer yang sudah ada.
- Setiap transaksi harus memiliki detail item.
- Transaksi yang berhasil harus memperbarui stok.
- Perubahan stok harus dicatat.
- Transaksi harus memiliki status pembayaran.

11.4 Inventory Rules

- Stok tidak boleh berubah tanpa pencatatan pergerakan.
- Penyesuaian stok harus memiliki alasan.
- Stock opname harus menyimpan hasil pemeriksaan.
- Transaksi penjualan harus memengaruhi stok.
- Penerimaan barang yang sudah diverifikasi harus memperbarui stok.

11.5 Authorization Rules

- Setiap pengguna harus terautentikasi untuk mengakses halaman yang dilindungi.
- Hak akses ditentukan oleh role dan permission.
- Pemeriksaan permission dilakukan di server.
- Menyembunyikan menu di frontend bukan pengganti validasi akses backend.
- Aktivitas penting harus dicatat dalam audit log.

---

12. Security Standards

Keamanan merupakan bagian dari desain sistem.

Standar yang direncanakan:

1. Authentication menggunakan Auth.js.
2. Password disimpan dalam bentuk hash melalui mekanisme yang aman.
3. Authorization menggunakan role dan permission.
4. Validasi input menggunakan Zod.
5. Validasi akses dilakukan pada server.
6. Database menggunakan Prisma ORM.
7. Query harus mengikuti prinsip keamanan database.
8. Secret dan credential disimpan dalam environment variables.
9. Data sensitif tidak ditampilkan pada log umum.
10. Akses terhadap data medis dibatasi berdasarkan kewenangan.
11. Audit log digunakan untuk mencatat aktivitas penting.
12. Error response tidak boleh membocorkan informasi internal.
13. Operasi transaksi penting menggunakan database transaction.
14. File upload harus divalidasi berdasarkan tipe dan ukuran file.

---

13. Transaction Integrity

Transaksi yang melibatkan lebih dari satu perubahan data harus dikelola secara konsisten.

Contoh transaksi POS:

BEGIN TRANSACTION

1. Create POS Transaction
2. Create Transaction Items
3. Validate Product Stock
4. Update Inventory
5. Create Stock Movement
6. Create Payment Record
7. Update Transaction Status

COMMIT

Apabila salah satu proses gagal, perubahan terkait harus dibatalkan melalui mekanisme database transaction.

Prinsip serupa diterapkan pada penerimaan barang dan proses pembayaran lainnya.

---

14. User Interface & Design Guidelines

Konsep desain: Modern Pet Friendly.

14.1 Design Principles

- Modern.
- Clean.
- Responsive.
- Consistent.
- Accessible.
- Easy to navigate.
- User-friendly.

14.2 Visual Direction

- Tampilan ramah terhadap pengguna.
- Warna visual yang sesuai dengan identitas petcare.
- Layout dashboard yang terstruktur.
- Penggunaan card dan data table secara konsisten.
- Navigasi berdasarkan role.
- Form yang memiliki validasi jelas.
- Status menggunakan indikator visual yang konsisten.

14.3 Responsive Design

Aplikasi harus mendukung:

- Desktop.
- Laptop.
- Tablet.
- Smartphone.

14.4 UI Components

Komponen yang direncanakan:

- Sidebar.
- Navbar.
- Dashboard cards.
- Data tables.
- Search input.
- Filter.
- Pagination.
- Dialog.
- Modal.
- Dropdown.
- Date picker.
- Select input.
- Form components.
- Toast notification.
- Status badge.
- Loading state.
- Empty state.
- Error state.

---

15. Proposed Project Structure

Struktur direktori yang direncanakan:

petora-indonesia/
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
│
├── public/
│   ├── images/
│   ├── icons/
│   └── uploads/
│
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   │   └── page.tsx
│   │   │
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   │
│   │   ├── customer/
│   │   │   ├── dashboard/
│   │   │   ├── profile/
│   │   │   ├── pets/
│   │   │   ├── services/
│   │   │   ├── bookings/
│   │   │   ├── medical-history/
│   │   │   └── notifications/
│   │   │
│   │   ├── admin/
│   │   │   ├── dashboard/
│   │   │   ├── users/
│   │   │   ├── roles/
│   │   │   ├── customers/
│   │   │   ├── staff/
│   │   │   ├── petcare/
│   │   │   ├── products/
│   │   │   ├── inventory/
│   │   │   ├── procurement/
│   │   │   ├── transactions/
│   │   │   ├── reports/
│   │   │   └── settings/
│   │   │
│   │   ├── staff/
│   │   │   ├── dashboard/
│   │   │   ├── petcare/
│   │   │   ├── medical/
│   │   │   ├── grooming/
│   │   │   └── inventory/
│   │   │
│   │   ├── pos/
│   │   │   ├── page.tsx
│   │   │   ├── transactions/
│   │   │   └── shifts/
│   │   │
│   │   ├── api/
│   │   ├── layout.tsx
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── layouts/
│   │   ├── forms/
│   │   ├── tables/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── customer/
│   │   ├── pets/
│   │   ├── petcare/
│   │   ├── booking/
│   │   ├── pos/
│   │   ├── products/
│   │   ├── inventory/
│   │   ├── procurement/
│   │   ├── payments/
│   │   ├── reports/
│   │   └── notifications/
│   │
│   ├── lib/
│   │   ├── auth/
│   │   ├── db/
│   │   ├── permissions/
│   │   ├── validations/
│   │   ├── utils/
│   │   └── constants/
│   │
│   ├── actions/
│   ├── hooks/
│   ├── types/
│   └── middleware.ts
│
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
├── next.config.ts
├── postcss.config.mjs
├── eslint.config.mjs
└── README.md

Struktur ini merupakan usulan organisasi kode. Penyesuaian dapat dilakukan selama pemisahan domain, tanggung jawab, dan keamanan tetap terjaga.

---

16. Development Environment

16.1 Prerequisites

Perangkat lunak yang diperlukan:

- Node.js versi LTS yang kompatibel dengan versi Next.js yang digunakan.
- npm atau package manager lain yang dipilih.
- PostgreSQL.
- Git.
- Code editor seperti Visual Studio Code.

16.2 Installation

Clone repository:

git clone <repository-url>
cd petora-indonesia

Install dependencies:

npm install

16.3 Environment Configuration

Buat file ".env":

DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/petora_indonesia"

AUTH_SECRET="your-auth-secret"
AUTH_URL="http://localhost:3000"

Nilai environment harus disesuaikan dengan konfigurasi database dan lingkungan aplikasi.

Jangan memasukkan file ".env" yang berisi credential asli ke repository.

16.4 Prisma Setup

Generate Prisma Client:

npx prisma generate

Jalankan migration:

npx prisma migrate dev

Jalankan seed apabila seed script telah disediakan:

npx prisma db seed

16.5 Run Development Server

npm run dev

Buka aplikasi melalui:

http://localhost:3000

---

17. Environment Variables

Variable| Description
DATABASE_URL| Koneksi PostgreSQL
AUTH_SECRET| Secret untuk autentikasi
AUTH_URL| URL aplikasi

Environment variable tambahan dapat ditambahkan ketika integrasi layanan eksternal atau kebutuhan deployment telah ditentukan.

---

18. Recommended Development Scripts

Contoh script yang dapat digunakan dalam "package.json":

{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:deploy": "prisma migrate deploy",
    "db:seed": "prisma db seed",
    "db:studio": "prisma studio"
  }
}

Perintah tersebut merupakan contoh konfigurasi dan perlu disesuaikan dengan versi dependency serta konfigurasi proyek.

---

19. Testing Strategy

Pengujian direncanakan pada beberapa tingkat.

Unit Testing

Menguji fungsi dan business logic secara terpisah.

Contoh:

- Perhitungan subtotal.
- Perhitungan diskon.
- Validasi booking.
- Validasi stok.
- Perhitungan pembayaran.

Integration Testing

Menguji integrasi antarbagian sistem.

Contoh:

- Registrasi dan login.
- Booking dan jadwal.
- POS dan inventory.
- Procurement dan inventory.
- Payment dan transaction.

End-to-End Testing

Menguji alur penggunaan dari awal sampai akhir.

Contoh:

- Customer melakukan booking.
- Staff memproses layanan.
- Cashier menyelesaikan transaksi.
- Inventory Staff menerima barang.

Authorization Testing

Menguji batasan hak akses.

Contoh:

- Customer tidak dapat membuka dashboard Admin.
- Cashier tidak dapat mengubah konfigurasi sistem.
- Groomer tidak dapat mengubah data yang berada di luar kewenangannya.

---

20. Data Management & Audit Trail

Data sistem harus dikelola secara konsisten dan dapat ditelusuri.

Prinsip yang diterapkan:

- Setiap data memiliki identifier.
- Relasi antarentitas menggunakan foreign key.
- Data penting memiliki timestamp.
- Perubahan data penting dapat dicatat.
- Data transaksi tidak dihapus sembarangan.
- Histori stok harus dapat ditelusuri.
- Histori pembayaran harus dapat diperiksa.
- Aktivitas administratif dicatat dalam audit log.

Audit log dapat mencatat:

- Pengguna yang melakukan aktivitas.
- Jenis aktivitas.
- Entitas yang berubah.
- Identifier data.
- Waktu aktivitas.
- Ringkasan perubahan yang relevan.

---

21. Backup & Recovery

Pengelolaan database harus mempertimbangkan:

- Backup database berkala.
- Penyimpanan backup secara aman.
- Pembatasan akses backup.
- Prosedur pemulihan database.
- Pengujian pemulihan backup.
- Perlindungan credential dan file konfigurasi.

Frekuensi backup dan periode retensi ditentukan pada tahap implementasi dan operasional.

---

22. Deployment Considerations

Aplikasi dirancang agar dapat dijalankan pada lingkungan deployment yang mendukung Next.js dan PostgreSQL.

Komponen deployment:

1. Next.js application.
2. PostgreSQL database.
3. Environment configuration.
4. Database migration.
5. File storage.
6. Logging dan monitoring.
7. Backup database.

Sebelum deployment:

- Pastikan environment production telah dikonfigurasi.
- Pastikan migration telah diuji.
- Pastikan secret tidak terekspos.
- Pastikan validasi akses berjalan di server.
- Pastikan alur transaksi telah diuji.
- Pastikan backup tersedia.

---

23. Development Roadmap

Pengembangan dilakukan secara bertahap.

Phase| Scope| Status
Phase 1| Project Planning & Specification| Planned
Phase 2| Database Design & ERD| Planned
Phase 3| Project Initialization| Planned
Phase 4| Authentication & Authorization| Planned
Phase 5| Customer & Pet Management| Planned
Phase 6| Petcare Management| Planned
Phase 7| Petshop Product Management| Planned
Phase 8| POS & Transaction Management| Planned
Phase 9| Inventory & Procurement| Planned
Phase 10| Payment Integration| Planned
Phase 11| Reporting & Analytics| Planned
Phase 12| Testing & Security Review| Planned
Phase 13| Deployment| Planned

---

24. Scope & System Boundaries

Untuk menjaga konsistensi kebutuhan sistem, ruang lingkup PETORA INDONESIA ditetapkan sebagai berikut.

Included

- Customer Portal untuk layanan petcare.
- Customer and Pet Management.
- Petcare Service Management.
- Booking and Appointment Management.
- Medical Record Management.
- Grooming Management.
- Internal Petshop POS.
- Product Management.
- Inventory Management.
- Procurement Management.
- Payment and Transaction Management.
- Admin Dashboard.
- Staff Dashboard.
- Role-Based Access Control.
- Reporting and Analytics.
- Audit Logging.

Excluded

- Customer-facing Petshop e-commerce.
- Online shopping cart.
- Online product checkout.
- Marketplace.
- Customer access to POS.
- Multi-company management.
- Multi-tenant architecture.

Batasan tersebut menjadi acuan agar pengembangan tetap sesuai model bisnis Single Business.

---

25. Design & Engineering Principles

Pengembangan PETORA INDONESIA mengikuti prinsip:

Maintainability
Kode disusun secara modular dan mudah dipelihara.

Scalability
Struktur aplikasi memungkinkan penambahan fitur tanpa mengubah keseluruhan sistem.

Consistency
Format data, validasi, komponen UI, dan pola implementasi dibuat konsisten.

Security
Autentikasi, otorisasi, validasi, dan perlindungan data diterapkan pada setiap modul yang relevan.

Data Integrity
Relasi dan transaksi database harus menjaga konsistensi data.

Usability
Antarmuka disusun agar mudah digunakan oleh Customer, Admin, dan Staff.

Traceability
Aktivitas penting dan perubahan data dapat ditelusuri.

---

26. Project Status

Current Status: Planning & Functional Specification

Pada tahap ini, PETORA INDONESIA telah memiliki:

- Identitas proyek.
- Model bisnis.
- Jenis pengguna.
- Batasan akses Customer, Admin, dan Staff.
- Konsep desain.
- Pilihan teknologi.
- Arsitektur aplikasi.
- Pembagian modul.
- Alur bisnis utama.
- Rancangan awal entitas database.
- Struktur direktori usulan.
- Roadmap pengembangan.

Komponen yang belum dianggap selesai:

- ERD final.
- Prisma Schema final.
- Implementasi frontend.
- Implementasi backend.
- Authentication dan authorization.
- Business logic.
- Integrasi database.
- Testing.
- Deployment.

Status proyek akan diperbarui sesuai progres implementasi aktual.

---

27. License

Informasi lisensi belum ditentukan.

Penggunaan, distribusi, dan modifikasi kode mengikuti ketentuan lisensi yang akan ditetapkan oleh pemilik proyek.

---

28. Project Summary

PETORA INDONESIA merupakan sistem manajemen terintegrasi untuk mengelola layanan petcare dan operasional petshop dalam satu aplikasi.

Sistem memiliki tiga kelompok pengguna utama: Customer, Admin, dan Staff.

Customer menggunakan portal untuk mengakses layanan petcare. Admin mengelola keseluruhan sistem. Staff menjalankan aktivitas operasional berdasarkan kewenangannya.

Petshop beroperasi melalui POS internal dengan dukungan Walk-in Customer dan Registered Customer. Data pelanggan terdaftar terhubung dengan Customer Portal sehingga tidak terjadi duplikasi akun.

Seluruh modul menggunakan satu database PostgreSQL yang dikelola melalui Prisma ORM dengan arsitektur Fullstack Monolith berbasis Next.js.

PETORA INDONESIA — Integrated Petcare & Petshop Management System.
