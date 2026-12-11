# Instruksi Pengembangan Agent - PETORA INDONESIA

## 1. Sumber Kebenaran Mutlak

1. `README.md` adalah sumber kebenaran mutlak untuk:
   - tujuan dan model bisnis,
   - batasan ruang lingkup,
   - role dan permission,
   - modul dan fitur,
   - alur proses bisnis,
   - arsitektur dan teknologi,
   - aturan bisnis,
   - standar keamanan,
   - integritas transaksi,
   - desain UI,
   - struktur proyek,
   - strategi pengujian, dan
   - roadmap pengembangan.
2. Tidak ada instruksi, asumsi, pola lama, atau hasil generasi yang boleh bertentangan dengan `README.md`.
3. Jika kebutuhan bertentangan, ambigu, atau belum ditentukan di README:
   - jangan diam-diam mengambil keputusan,
   - cari seluruh konteks terkait di README,
   - jelaskan ambiguitas dan pilih pendekatan paling konservatif yang tidak melampaui scope, atau
   - hentikan implementasi dan tanyakan kepada pengguna sebelum membuat keputusan signifikan.
4. Status README saat ini adalah `Planning & Functional Specification`. Jangan mengubah status, roadmap, atau batas scope menjadi implementasi final tanpa bukti kode dan pengujian yang benar.

## 2. Hierarki Keputusan

Urutan otoritas berikut berlaku:

1. instruksi eksplisit pengguna untuk tugas saat ini,
2. `README.md`,
3. instruksi repository lain yang tidak bertentangan dengan README,
4. pola implementasi yang sudah ada,
5. keputusan implementasi agent.

Instruksi pengguna tidak boleh digunakan untuk menambah e-commerce pelanggan, checkout online, marketplace, akses POS untuk Customer, atau multi-tenancy karena semuanya berada di luar scope README.

## 3. Prinsip Implementasi

- Gunakan arsitektur **Fullstack Monolith Next.js**.
- Pisahkan Presentation, Application, Data Access, dan Database sesuai README.
- Gunakan TypeScript, Next.js, React, Tailwind CSS, PostgreSQL, Prisma, Auth.js, Zod, dan React Hook Form.
- Gunakan library UI yang telah ditetapkan README, termasuk shadcn/ui, TanStack Table, Recharts, dan Lucide React.
- Versi dependency harus kompatibel; jangan mengubah atau menaikkan stack besar tanpa kebutuhan yang jelas.
- Gunakan organisasi modular berbasis domain/fitur dan struktur yang disarankan README.
- Backend tetap menjadi otoritas validasi dan authorization. Penyembunyian menu frontend bukan pengganti pemeriksaan akses server.
- Semua data sensitif, credential, dan secret harus tetap di environment variables.
- Jangan menyimpan credential asli atau data sensitif dalam source, log, seed yang dapat dijalankan secara umum, atau dokumentasi.
- Gunakan Bahasa Indonesia untuk teks UI, pesan validasi, status, label, dan dokumentasi yang ditujukan kepada pengguna.
- Gunakan penamaan kode yang konsisten dengan pola proyek yang sudah ada.
- Tidak boleh menggunakan service, tabel, entitas, atau fitur baru sebagai pengganti perubahan yang secara eksplisit dibutuhkan README.

## 4. Model Bisnis dan Scope

Sistem adalah **Single Business** dan hanya memiliki tiga kelompok pengguna:

- `Customer`
- `Admin`
- `Staff`

Staff dapat memiliki role khusus seperti `Cashier`, `Petcare Staff`, `Groomer`, `Veterinarian`, dan `Inventory Staff`. Hak akses harus dibatasi oleh role dan permission yang benar-benar berlaku.

Dilarang mengimplementasikan:

- katalog belanja online untuk Customer,
- shopping cart pelanggan,
- checkout online,
- marketplace,
- akses POS untuk Customer,
- multi-company atau multi-tenant,
- fitur di luar modul yang tercantum dalam README.

POS hanya dapat digunakan oleh pengguna internal berizin. Walk-in Customer dan Registered Customer tetap dibedakan; Registered Customer harus berasal dari data customer yang sama dan tidak boleh membuat akun ganda.

## 5. Aturan Bisnis Wajib

Setiap implementasi fitur harus mempertahankan aturan berikut:

### Customer

- Customer hanya dapat mengakses data miliknya sendiri.
- Customer dapat memiliki banyak pet yang terhubung dengan pemiliknya.
- Customer tidak memiliki akses dashboard internal, inventaris, laporan, atau POS.

### Booking

- Booking harus memiliki customer, pet, layanan, dan jadwal yang tersedia.
- Perubahan status booking harus dapat ditelusuri.
- Booking yang dibatalkan tidak boleh diproses sebagai layanan aktif.
- Booking hanya menggunakan jadwal yang tersedia dan menghormati kapasitas/hari libur.

### POS

- Setiap transaksi memiliki detail item dan status pembayaran.
- Transaksi berhasil harus memperbarui stok dan mencatat stock movement.
- Transaksi dapat menggunakan Walk-in Customer atau Registered Customer.
- Pembayaran dan refund harus tercatat melalui sistem terintegrasi.

### Inventaris

- Tidak ada perubahan stok tanpa stock movement.
- Penyesuaian stok harus memiliki alasan.
- Stock opname harus menyimpan hasil pemeriksaan.
- Penjualan, penerimaan barang, retur, dan penyesuaian harus konsisten memengaruhi stok.

### Procurement

- Penerimaan barang yang diverifikasi harus memperbarui stok.
- Dokumen purchase order, penerimaan, supplier, dan histori harus tetap dapat ditelusuri.

### Audit dan Data Penting

- Data penting memiliki identifier dan timestamp sesuai rancangan database.
- Aktivitas penting dicatat dalam audit log.
- Transaksi dan histori data penting tidak boleh dihapus sembarangan.

## 6. Keamanan dan Otorisasi

- Gunakan Auth.js untuk authentication.
- Hash password menggunakan mekanisme yang aman.
- Gunakan role dan permission untuk authorization.
- Validasi semua input server dengan Zod.
- Lakukan pemeriksaan role/permission pada server untuk setiap action dan route yang dilindungi.
- Batasi akses riwayat medis berdasarkan kewenangan.
- Gunakan Prisma sebagai access layer dan pertimbangkan parameterized/query-safe behavior bawaan Prisma.
- Jangan menampilkan stack trace, detail query, credential, atau informasi internal dalam response error.
- Validasi upload berdasarkan tipe dan ukuran file.
- Jangan mencatat data sensitif pada log umum.
- Gunakan protected route, middleware, Server Action, dan Route Handler secara konsisten sesuai lapisan yang tepat.

## 7. Integritas Transaksi

Gunakan database transaction untuk operasi yang mengubah lebih dari satu data atau satu saldo.

Contoh wajib:

- POS: transaksi, item, validasi stok, perubahan inventaris, stock movement, payment, dan status payment/transaction.
- Penerimaan barang: goods receipt, item penerimaan, verifikasi, stok, dan stock movement.
- Pembayaran, refund, retur, stock adjustment, stock opname, dan booking yang menghasilkan transaksi.

Jika satu langkah gagal, seluruh perubahan terkait harus dibatalkan atau mempertahankan konsistensi yang dapat diuji.

## 8. Database

- PostgreSQL adalah database tunggal dan terintegrasi.
- Gunakan Prisma ORM dan migration.
- Daftar entitas di README adalah rancangan awal, bukan skema final.
- Sebelum mengubah skema:
  - identifikasi domain yang terdampak,
  - tentukan relasi, foreign key, indeks, dan constraint yang benar,
  - gunakan migration yang dapat ditinjau,
  - pertimbangkan backward compatibility,
  - tambahkan seed hanya untuk data yang memang perlu dan aman.
- Jangan menjalankan perubahan database destruktif tanpa kebutuhan dan persetujuan pengguna.
- Jangan meng-hardcode harga, status, permission, atau nilai bisnis yang seharusnya dikonfigurasi atau berasal dari master data.

## 9. UI dan Aksesibilitas

Ikuti konsep `Modern Pet Friendly`, Bahasa Indonesia, dan prinsip:

- modern, clean, responsive, consistent, accessible, user-friendly,
- mendukung desktop, laptop, tablet, dan smartphone,
- navigasi disesuaikan dengan role,
- gunakan card, table, form, dialog, badge, toast, loading, empty, dan error state secara konsisten,
- jaga kontras, label, fokus keyboard, nama elemen, dan urutan navigasi.

Terapkan pola komponen yang sudah ada atau shadcn/ui bila proyek sudah disiapkan. Jangan membuat dua sistem visual atau komponen yang sama untuk tujuan yang sama.

## 10. Struktur dan Pemisahan Tanggung Jawab

Gunakan struktur yang disarankan README dan pertahankan pemisahan:

- `app/` untuk route dan layout,
- `components/` untuk reusable UI,
- `features/` untuk domain fitur,
- `lib/` untuk auth, database, permission, validation, utility, dan constants,
- `actions/` untuk server actions,
- `prisma/` untuk schema, migration, dan seed,
- `public/` untuk asset statis.

Penyesuaian struktur diperbolehkan hanya jika tetap mempertahankan separation of concerns dan tidak membuat modul saling bergantung secara acak.

## 11. Alur Kerja Pengembangan

1. Baca bagian README yang relevan sebelum mengubah kode.
2. Petakan fitur ke modul, role, workflow, entity, dan aturan yang sesuai.
3. Periksa pola dan konfigurasi proyek yang sudah ada.
4. Buat rencana kecil yang mencakup dampak database, authorization, UI, dan pengujian.
5. Implementasikan perubahan penuh untuk scope tugas, bukan mock atau placeholder tanpa kebutuhan.
6. Jalankan validasi terkecil yang relevan terlebih dahulu.
7. Perluas pengujian sampai batas yang diperlukan untuk memastikan tidak ada regresi.
8. Laporkan hasil yang terverifikasi dan setiap batasan yang masih belum dapat diuji.

Jangan menganggap README sebagai daftar backlog bebas untuk mengerjakan semua fase sekaligus. Ikuti phase dan scope roadmap sesuai tugas pengguna.

## 12. Testing

Tambahkan atau jalankan pengujian pada tingkat yang paling efektif:

- Unit: kalkulasi harga, diskon, stok, pembayaran, dan validasi business rule.
- Integration: auth, booking, POS-inventaris, procurement-inventaris, dan payment-transaction.
- End-to-end: workflow lengkap Customer, Staff, Cashier, dan Inventory Staff.
- Authorization: deny-by-default untuk route/action yang dilindungi.

Prioritas pengujian minimal untuk perubahan:

- authorization yang relevan,
- data ownership Customer,
- aturan booking dan status,
- konsistensi stok,
- integritas transaksi,
- validasi input,
- state UI untuk loading, empty, dan error.

Jangan menambah test yang hanya menguji konstanta, implementasi tanpa perilaku, atau kode framework bawaan.

## 13. Perintah dan Verifikasi

Gunakan script proyek bila sudah tersedia. Perintah yang direkomendasikan README adalah:

- `npm run dev`
- `npm run build`
- `npm run lint`
- `npm run typecheck`
- `npx prisma generate`
- `npx prisma migrate dev`
- `npx prisma migrate deploy`
- `npx prisma db seed`

Jika script atau dependency belum tersedia, jangan membuat konfigurasi palsu. Periksa manifest/package dan dokumentasi lokal, lalu gunakan pola yang paling sesuai dengan proyek.

Laporan final minimal harus menyebutkan:

- ringkasan perubahan,
- bagian README yang menjadi acuan,
- verifikasi yang dijalankan,
- hasil verifikasi,
- blocker atau risiko yang belum terverifikasi.

## 14. Larangan Implementasi

- Tidak boleh mengambil keputusan scope secara diam-diam.
- Tidak boleh menambahkan fitur yang termasuk excluded scope.
- Tidak boleh mengabaikan authorization pada backend.
- Tidak boleh mengubah stok tanpa stock movement.
- Tidak boleh menghapus atau memperbarui data transaksi penting secara sembarangan.
- Tidak boleh melakukan operasi penting tanpa transaction/rollback bila terdampak beberapa perubahan.
- Tidak boleh membocorkan secret atau data medis.
- Tidak boleh mengubah data milik Customer lain.
- Tidak boleh menyelesaikan tugas dengan mock yang disamarkan sebagai fitur production.
- Tidak boleh memasang dependency yang tidak diperlukan.
- Tidak boleh mengubah keseluruhan arsitektur tanpa instruksi yang eksplisit dan bukti kebutuhan.
