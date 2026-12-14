# Dengar Rakyat

> **Citizen complaint platform** — residents report public issues (with photos and location), local
> officers handle them inside their own administrative region, and central admins see national aggregates.

**Highlights**

- Four roles with region-scoped access control: Warga (citizen), Petugas Pos, Admin Pemda, Admin Pusat
- Report lifecycle with status history written in DB transactions, opt-in public feed with comments
- Dashboards with charts per role (Recharts) and national/regional aggregation
- Security work across four iterations: argon2 password hashing, CSRF tokens, AES encryption + HMAC
  for personal data, path-traversal-safe photo serving, rate limiting, tamper-evident audit log,
  SAST/DAST reports included in the repo

**Tech:** Next.js 16 (App Router) · React 19 · TypeScript · MySQL 8 · Tailwind CSS 4 · Recharts · sharp

---

Platform pengaduan warga berbasis Next.js dan MySQL. Status ini mencatat pemeriksaan Iterasi 4 per 17 November 2026; aplikasi **belum dinyatakan siap produksi**.

## Menjalankan lokal

### 1. Prasyarat

- **Node.js 20.9 atau lebih baru** (disarankan Node 22 LTS) beserta npm. Cek dengan `node -v`.
- **MySQL 8** (bisa lewat XAMPP/Laragon, Docker, atau instalasi biasa) dan klien `mysql` atau phpMyAdmin.
- Git.
- Koneksi internet saat `npm install` dan saat mengimpor data wilayah.

### 2. Clone dan install dependensi

```bash
git clone https://github.com/seaseaja/dengar-rakyat.git
cd dengar-rakyat
npm install
```

### 3. Siapkan database

Buat database dan user khusus aplikasi (jangan pakai `root` di deployment):

```sql
CREATE DATABASE dengar_rakyat CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dengar'@'localhost' IDENTIFIED BY 'ganti-password-ini';
GRANT ALL PRIVILEGES ON dengar_rakyat.* TO 'dengar'@'localhost';
FLUSH PRIVILEGES;
```

Dari folder project, impor skema dasar lalu jalankan migrasi **satu kali, berurutan**:

```bash
mysql -u dengar -p dengar_rakyat -e "source db/dengar_rakyat.sql"
mysql -u dengar -p dengar_rakyat -e "source db/migrations/004_iteration_4.sql"
mysql -u dengar -p dengar_rakyat -e "source db/migrations/005_application_schema_alignment.sql"
mysql -u dengar -p dengar_rakyat -e "source db/migrations/006_citizen_feed.sql"
mysql -u dengar -p dengar_rakyat -e "source db/migrations/007_audit_payload_hashes.sql"
```

Perintah `-e "source ..."` berjalan sama di PowerShell, CMD, maupun bash. Kalau memakai phpMyAdmin, pilih database `dengar_rakyat` lalu impor file-file di atas lewat tab **Import** dengan urutan yang sama.

### 4. Buat file `.env.local`

Buat file `.env.local` di root project:

```env
DATABASE_URL=mysql://dengar:ganti-password-ini@127.0.0.1:3306/dengar_rakyat
ENCRYPTION_KEY=<64-digit-hex>
HMAC_KEY=<64-digit-hex>
CSRF_SECRET=<random-secret-minimum-32-characters>
TRUST_PROXY_HEADERS=false
```

Buat nilai acak untuk `ENCRYPTION_KEY`, `HMAC_KEY`, dan `CSRF_SECRET`. Jalankan perintah ini tiga kali dan pakai hasil yang berbeda untuk masing-masing:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

- `ENCRYPTION_KEY` dan `HMAC_KEY` wajib tepat 64 karakter hex (32 byte) dan harus berbeda. Jangan ganti key ini setelah ada data, karena data pribadi yang sudah terenkripsi tidak akan bisa dibaca lagi.
- Jika password MySQL mengandung karakter khusus seperti `@`, `#`, atau `/`, tulis dalam bentuk URL-encoded di `DATABASE_URL`.
- File `.env.local` sudah masuk `.gitignore`. Jangan commit file ini.

### 5. Impor data wilayah

Registrasi dan akun demo membutuhkan master wilayah (provinsi, kota/kabupaten, kecamatan):

```bash
npx tsx scripts/seed-wilayah.ts
```

Script ini mengambil data dari wilayah.id, jadi butuh internet. Script ini hanya cocok untuk data pengembangan. Untuk deployment, impor master wilayah resmi.

### 6. (Opsional) Buat akun demo

Seed akun untuk mencoba semua role di database lokal:

```powershell
node scripts/seed-demo-users.js
```

| Role | Email | Password | Wilayah |
|---|---|---|---|
| Admin Pusat | `pusat@dengarrakyat.id` | `pusat123` | Nasional |
| Admin Pemda | `pemda.jakut@dengarrakyat.id` | `pemda123` | Jakarta Utara |
| Petugas Pos | `pos.koja@dengarrakyat.id` | `pos123` | Kecamatan Koja |
| Warga | `budi@example.com` | `warga123` | Kecamatan Koja |
| Warga | `siti@example.com` | `warga123` | Kecamatan Koja |

Akun ini hanya untuk pengembangan lokal. Script aman dijalankan ulang: hanya akun demo pada daftar tersebut yang diperbaiki, dan ia menolak database selain `dengar_rakyat` di localhost.

### 7. Jalankan aplikasi

```bash
npm run dev
```

Buka `http://localhost:3000`, lalu login dengan salah satu akun demo di atas atau daftar akun warga baru.

Untuk mode produksi di lokal:

```bash
npm run build
npm start
```

### Masalah umum

| Gejala | Penyebab dan solusi |
|---|---|
| `ENCRYPTION_KEY harus 64 karakter hex` / `HMAC_KEY harus 64 karakter hex` | Key di `.env.local` kosong atau panjangnya salah. Buat ulang dengan perintah di langkah 4. |
| `ECONNREFUSED 127.0.0.1:3306` | MySQL belum jalan, atau host/port di `DATABASE_URL` salah. |
| `Access denied for user` | User/password di `DATABASE_URL` salah atau belum diberi `GRANT` ke `dengar_rakyat`. |
| `Table ... doesn't exist` / `Unknown column` | Skema dasar atau salah satu migrasi belum dijalankan. Ulangi langkah 3 sesuai urutan. |
| Pilihan wilayah kosong saat registrasi | Data wilayah belum diimpor. Jalankan langkah 5. |
| `npm install` gagal di `argon2` atau `sharp` | Versi Node terlalu lama, atau build tools belum ada. Pakai Node 20.9+ lalu ulangi `npm install`. |
| `.env.local belum tersedia` saat menjalankan script | Jalankan script dari root project, di folder yang sama dengan `.env.local`. |

Di deployment belakang reverse proxy, set `TRUST_PROXY_HEADERS=true` hanya jika proxy membuang header forwarding dari klien dan menulis nilainya sendiri. Rate limiter masih berada di memori proses dan tidak cukup untuk beberapa instance.

## Alur dan cakupan

- Warga membuat laporan dan melihat laporan sendiri; laporan masuk ke wilayah akun warga. Berbagi ke feed bersifat opt-in dan bisa dicabut.
- Petugas Pos dan Admin Pemda melihat/mengelola laporan dalam pohon wilayah yang menjadi cakupannya. Admin Pusat memiliki cakupan nasional.
- Perubahan status dicatat dalam histori. Perubahan status dan histori memakai transaksi.
- Foto disimpan di `storage/laporan` dan disajikan melalui endpoint dengan pemeriksaan autentikasi/cakupan.
- Feed warga menampilkan laporan yang dibagikan, komentar, dan tidak menampilkan NIK, email, koordinat, atau foto privat.

## Verifikasi yang tersedia

- `npx tsc --noEmit`
- `npm run lint`
- `npm audit --offline` hanya memakai cache lokal; lakukan audit registry terbaru sebelum rilis.
- `npm run build` untuk build produksi. Pastikan proses dev tidak menggunakan direktori build yang sama; dukungan build terisolasi tersedia melalui `NEXT_DIST_DIR=.next-audit`.

Lihat [LAPORAN_ITERASI_4_DAST_PENTEST.md](./LAPORAN_ITERASI_4_DAST_PENTEST.md) untuk temuan, batas verifikasi, dan daftar retest. Pemeriksaan kode, lint, atau typecheck bukan bukti keamanan; jalankan pengujian fungsional, otorisasi lintas akun/wilayah, DAST, dan uji pemulihan sebelum rilis.

## Batas keamanan yang diketahui

- Reset password belum mengirim email/token karena mailer belum dikonfigurasi; jangan menganggap alur lupa password siap digunakan.
- Rate limit per proses dapat diakali dengan beberapa instance/restart; gunakan store bersama dan limit di ingress.
- ID sesi mentah tersimpan di tabel sesi; migrasikan ke hash sesi sebelum menghadapi risiko kebocoran database.
- Verifikasi hash audit baru mencakup payload untuk versi 2. Baris versi 1 belum dapat diverifikasi penuh; hash chain di database bukan anchor eksternal terhadap DBA berhak tinggi.
- Kegagalan penulisan audit dicatat tetapi tidak menghentikan aksi aplikasi; alert operasional belum dijamin.
- CSP masih mengizinkan inline script/style; siapkan nonce/hash yang kompatibel dengan Next sebelum mengencangkannya.
- TLS, rotasi dan backup key, DB least privilege, retensi/penghapusan data, pemantauan, serta pemulihan backup harus dikonfigurasi dan diuji per deployment.
- `eslint-config-next` yang terkunci masih versi 15 sementara Next versi 16. Lint berjalan dengan rule Next core-web-vitals; rule TypeScript khusus Next tidak aktif sampai versi dependensi diselaraskan.

## Data pribadi

Kebijakan privasi aplikasi perlu disesuaikan dengan proses operasional sebenarnya. Endpoint ekspor saat ini bukan ekspor lengkap semua laporan/komentar; permintaan penghapusan belum diimplementasikan. Jangan tampilkan klaim hak/proses yang belum tersedia sebagai fitur aktif.
