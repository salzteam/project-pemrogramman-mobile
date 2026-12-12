# PRD: Aplikasi Manajemen Aset Perusahaan Berbasis QR Code

*Product Requirements Document — Pencatatan Pemeliharaan dan Depresiasi Aset | Versi 1.1 | Skala: Proyek Mahasiswa | Stack: Flutter (Android) + React (web admin) + Express.js + MySQL*

## 1. Ringkasan dan Tujuan

Aplikasi ini mencatat aset perusahaan lewat label QR Code unik: teknisi memindai QR dengan ponsel Android untuk melihat profil dan riwayat servis aset serta melaporkan pemeliharaan, sedangkan Admin dan Manajer memantau nilai buku, jadwal servis, dan biaya pemeliharaan lewat web admin. Proyek ini berskala tugas perkuliahan untuk satu perusahaan, sehingga hanya fitur yang dibutuhkan oleh deskripsi tema yang dikerjakan.

**Tujuan:**

1. Setiap aset punya QR unik yang dapat dicetak dan dipindai.
2. Teknisi mencatat pemeliharaan dari ponsel dalam waktu kurang dari 1 menit.
3. Sistem menghitung penyusutan bulanan dan mengirim pengingat servis secara otomatis.
4. Manajemen melihat total nilai aset dan biaya pemeliharaan di satu dashboard.

| Metrik untuk demo | Target |
| --- | --- |
| Waktu dari scan QR sampai profil aset tampil | ≤ 3 detik |
| Hasil depresiasi dibanding hitungan manual | Sama persis |
| Notifikasi servis terkirim | H-7 dan H-1 |
| Fitur prioritas Must terimplementasi | 100% |

## 2. Ruang Lingkup dan Keputusan Teknis

Keputusan berikut final dan menjadi acuan semua pengembang maupun agen AI.

| Hal | Keputusan |
| --- | --- |
| Mobile | Satu aplikasi Flutter khusus Android, hanya untuk TEKNISI |
| Web admin | Satu web React sederhana untuk Admin dan Manajer; menu tampil sesuai peran |
| Backend | Express.js (REST API, autentikasi JWT) |
| Database | MySQL |
| Notifikasi | Firebase Cloud Messaging (FCM) |
| Perusahaan | Satu perusahaan (bukan multi-tenant) |
| Depresiasi | Metode garis lurus |

**Dalam lingkup:** manajemen aset, kategori, lokasi, dan pengguna; QR Code dan cetak label; scan dan profil aset; pencatatan pemeliharaan; jadwal dan notifikasi servis; depresiasi otomatis; dashboard dan laporan.

**Di luar lingkup:** iOS, multi-perusahaan, integrasi akuntansi atau ERP, GPS atau RFID, mode offline, import CSV, stock opname, audit log, approval pengadaan, dan metode depresiasi selain garis lurus.

## 3. Peran dan Hak Akses

Ada tiga peran: **ADMIN**, **MANAJER**, dan **TEKNISI**. Aplikasi mobile hanya untuk TEKNISI, sedangkan ADMIN dan MANAJER memantau semuanya lewat web admin. Login mobile oleh ADMIN atau MANAJER ditolak, begitu pula login web oleh TEKNISI. Di web, menu tampil sesuai peran ADMIN atau MANAJER.

| Menu | Platform | ADMIN | MANAJER | TEKNISI |
| --- | --- | --- | --- | --- |
| Dashboard | Web | Ya | Ya | - |
| Daftar dan detail aset | Web | Ya | Ya | - |
| Tambah dan ubah aset | Web | Ya | - | - |
| Cetak label QR | Web | Ya | - | - |
| Kategori dan lokasi | Web | Ya | - | - |
| Atur jadwal servis | Web | Ya | - | - |
| Riwayat pemeliharaan | Web | Ya | Ya | - |
| Laporan dan ekspor | Web | Ya | Ya | - |
| Kelola pengguna | Web | Ya | - | - |
| Profil dan ubah password | Web | Ya | Ya | - |
| Scan QR | Mobile | - | - | Ya |
| Daftar dan detail aset | Mobile | - | - | Ya |
| Lapor pemeliharaan | Mobile | - | - | Ya |
| Notifikasi | Mobile | - | - | Ya |
| Profil dan ubah password | Mobile | - | - | Ya |

## 4. Kebutuhan Fungsional

Prioritas: **M** = Must (wajib), **S** = Should (dikerjakan jika waktu cukup).

| ID | Kebutuhan | Platform | Prioritas |
| --- | --- | --- | --- |
| FR-01 | Login dengan email dan password; token JWT | API, Web, Mobile | M |
| FR-02 | Hak akses per peran: mobile hanya untuk TEKNISI, web hanya untuk ADMIN dan MANAJER, menu web sesuai peran | API, Web, Mobile | M |
| FR-03 | CRUD pengguna dan reset password oleh Admin | Web | M |
| FR-04 | Ubah password sendiri dan logout | Web, Mobile | S |
| FR-10 | CRUD aset: kode, nama, kategori, lokasi, tanggal perolehan, harga perolehan, nilai residu, umur ekonomis (bulan), kondisi, status, foto | Web | M |
| FR-11 | Kode aset otomatis dengan format AST-TAHUN-NOMOR URUT 4 digit | API | M |
| FR-12 | CRUD kategori dan lokasi | Web | M |
| FR-13 | Daftar aset dengan pencarian dan filter (kategori, lokasi, status) | Web, Mobile | M |
| FR-20 | QR unik dibuat otomatis saat aset disimpan; isi QR adalah UUID aset | API | M |
| FR-21 | Cetak label QR berformat PDF untuk satu atau banyak aset terpilih (QR, kode aset, nama aset) | Web | M |
| FR-22 | Scan QR lewat kamera lalu tampilkan profil aset | Mobile | M |
| FR-23 | QR tidak dikenal menampilkan pesan Aset tidak ditemukan | Mobile | M |
| FR-30 | Laporan pemeliharaan: jenis, tanggal, deskripsi, biaya, foto bukti, kondisi akhir aset | Mobile | M |
| FR-31 | Riwayat pemeliharaan per aset | Web, Mobile | M |
| FR-40 | Admin mengatur interval servis rutin (bulan) per aset | Web | M |
| FR-41 | Tanggal servis berikutnya dihitung ulang setelah servis preventif dicatat | API | M |
| FR-42 | Job harian membuat notifikasi servis H-7 dan H-1 | API | M |
| FR-43 | Push notification via FCM ke perangkat Teknisi | API, Mobile | M |
| FR-44 | Daftar notifikasi di aplikasi dan tandai sudah dibaca | Mobile | S |
| FR-50 | Depresiasi metode garis lurus | API | M |
| FR-51 | Job bulanan menyimpan beban, akumulasi, dan nilai buku per periode; aman dijalankan ulang | API | M |
| FR-52 | Nilai buku = harga perolehan dikurangi akumulasi, tidak di bawah nilai residu | API | M |
| FR-53 | Tombol Hitung Depresiasi Sekarang untuk demo (Admin) | Web | S |
| FR-54 | Riwayat depresiasi per aset | Web | S |
| FR-60 | Dashboard: total aset, total harga perolehan, total nilai buku, biaya pemeliharaan bulan ini, servis jatuh tempo | Web | M |
| FR-61 | Laporan rekap nilai aset per kategori dan lokasi | Web | M |
| FR-62 | Laporan biaya pemeliharaan per aset, kategori, dan periode | Web | M |
| FR-63 | Ekspor laporan ke Excel | Web | S |
| FR-64 | Grafik dashboard: biaya pemeliharaan per bulan dan nilai aset per kategori | Web | S |

## 5. Kebutuhan Non-Fungsional

| Kategori | Kebutuhan |
| --- | --- |
| Performa | Respons API ≤ 1 detik untuk data sampai sekitar 1.000 aset |
| Keamanan | Password di-hash bcrypt, JWT dengan masa berlaku terbatas, validasi input, QR hanya berisi UUID tanpa data sensitif |
| Kompatibilitas | Android 8.0 ke atas dengan kamera; web pada Chrome versi terbaru |
| Usability | Bahasa Indonesia; alur scan sampai lapor maksimal 3 langkah |
| Dokumentasi | Dokumentasi API dengan Swagger |
| Deployment | Berjalan di lokal atau satu server; Docker Compose bersifat opsional |

## 6. Aturan Depresiasi

Depresiasi memakai metode garis lurus per bulan. HP = harga perolehan, NR = nilai residu, UE = umur ekonomis (bulan), n = jumlah bulan sejak penyusutan dimulai.

```latex
\begin{aligned}
\text{Beban per bulan} &= \frac{HP - NR}{UE} \\
\text{Akumulasi} &= \text{Beban per bulan} \times \min(n, UE) \\
\text{Nilai buku} &= HP - \text{Akumulasi}
\end{aligned}
```

**Contoh:** laptop dengan HP Rp12.000.000, NR Rp1.200.000, UE 48 bulan memiliki beban Rp225.000 per bulan. Setelah 12 bulan, akumulasi Rp2.700.000 dan nilai buku Rp9.300.000.

**Aturan:**

- Penyusutan dimulai pada awal bulan setelah tanggal perolehan.
- Aset berstatus NONAKTIF atau DIHAPUSKAN tidak disusutkan.
- Job berjalan setiap tanggal 1 pukul 00:30 dan menghitung semua periode yang belum tercatat.
- Data per periode unik per aset, sehingga menjalankan job dua kali tidak membuat data ganda.
- Biaya pemeliharaan dicatat terpisah dan tidak mengubah harga perolehan atau nilai buku.
- Perubahan harga, residu, atau umur ekonomis hanya berlaku untuk periode berikutnya.

## 7. Alur Utama

### 7.1 Registrasi aset dan cetak QR

1. Admin menambah aset di web; backend membuat kode aset, UUID, dan QR.
2. Admin memilih satu atau beberapa aset lalu menekan Cetak Label untuk mengunduh PDF.
3. Label ditempel pada aset fisik.

### 7.2 Scan dan lapor pemeliharaan

1. Teknisi membuka menu Scan di aplikasi dan mengarahkan kamera ke QR.
2. Aplikasi memanggil API dengan UUID dan menampilkan profil aset: info, kondisi, nilai buku, riwayat servis, dan jadwal berikutnya.
3. Teknisi menekan Lapor Pemeliharaan, mengisi form dan foto, lalu menyimpan.
4. Backend menyimpan log, memperbarui kondisi aset, dan menghitung ulang tanggal servis berikutnya bila jenisnya preventif.

### 7.3 Notifikasi servis

1. Job harian mencari aset dengan jadwal servis H-7 dan H-1.
2. Backend menyimpan notifikasi dan mengirim push via FCM ke Teknisi terkait.
3. Teknisi membuka notifikasi dan langsung menuju detail aset.

### 7.4 Depresiasi bulanan

1. Job bulanan menghitung beban dan akumulasi setiap aset aktif.
2. Hasil disimpan per periode, dan nilai buku terbaru di tabel aset diperbarui.
3. Dashboard web menampilkan total nilai buku terbaru.

## 8. Arsitektur dan Tech Stack

| Lapisan | Teknologi | Catatan |
| --- | --- | --- |
| Mobile | Flutter (Dart) | Provider untuk state, dio untuk HTTP, mobile\_scanner untuk scan, firebase\_messaging untuk FCM, flutter\_secure\_storage untuk token |
| Web admin | React (Vite) | Ant Design untuk tabel dan form, axios, react-router, Recharts untuk grafik |
| Backend | Express.js | Sequelize, jsonwebtoken, bcrypt, multer, joi, swagger-ui-express |
| QR dan PDF | qrcode, pdfkit | Pembuatan QR dan label PDF |
| Ekspor Excel | exceljs | Laporan |
| Scheduler | node-cron | Notifikasi servis dan depresiasi bulanan |
| Notifikasi | Firebase Cloud Messaging | firebase-admin di backend |
| Database | MySQL 8 | Satu skema untuk satu perusahaan |

```
[Flutter Android] --HTTPS/JSON--> [Express.js API] --> [MySQL]
[React Web Admin] --HTTPS/JSON-->      |  |--> [Folder uploads]
                                       |  |--> [node-cron: servis + depresiasi]
[Flutter Android] <---- push (FCM) ----+
```

### 8.1 Struktur repositori (monorepo)

Satu repositori Git berisi empat folder utama. Setiap folder dapat dijalankan sendiri.

```
asset-qr/
  README.md               # cara menjalankan seluruh proyek
  .gitignore
  docker-compose.yml      # opsional: MySQL + backend
  backend/                # Express.js REST API
  web-admin/              # React, untuk ADMIN dan MANAJER
  mobile/                 # Flutter Android, untuk TEKNISI
  docs/
    PRD.md                # salinan PRD ini
    AGENT_LOG.md          # catatan perubahan agen AI (bagian 15)
    ERD.png               # diagram relasi tabel
    wireframe/            # sketsa layar web dan mobile
    postman/              # collection Postman
```

### 8.2 backend (Express.js)

```
backend/
  package.json
  .env.example            # PORT, DB_*, JWT_SECRET, JWT_EXPIRES_IN, FCM_KEY_PATH, UPLOAD_DIR
  Dockerfile              # opsional
  migrations/             # skema tabel (sequelize-cli)
  seeders/                # akun ADMIN awal, kategori, lokasi, data dummy
  uploads/                # foto aset dan bukti servis (tidak di-commit)
  tests/
    unit/
      depreciation.test.js
      schedule.test.js
  src/
    server.js             # entry point: jalankan server dan daftarkan job
    app.js                # Express app, middleware, mount routes
    config/
      env.js              # baca dan validasi .env
      database.js         # koneksi Sequelize ke MySQL
      firebase.js         # inisialisasi firebase-admin (FCM)
      swagger.js          # dokumentasi API di /api-docs
    constants/
      enums.js            # ROLE, STATUS_ASET, KONDISI, JENIS_PEMELIHARAAN, TIPE_NOTIFIKASI
    models/
      index.js            # relasi antar model
      user.model.js
      category.model.js
      location.model.js
      asset.model.js
      maintenanceLog.model.js
      depreciationRecord.model.js
      notification.model.js
    routes/
      index.js            # prefix /api/v1
      auth.routes.js
      user.routes.js
      master.routes.js    # categories dan locations
      asset.routes.js     # termasuk maintenance, depreciation, labels, schedule
      notification.routes.js
      dashboard.routes.js
      report.routes.js
      job.routes.js
    controllers/          # satu file per routes, namanya *.controller.js
    services/
      auth.service.js
      asset.service.js        # kode aset otomatis dan CRUD
      qr.service.js           # buat QR dan PDF label
      maintenance.service.js
      depreciation.service.js # rumus garis lurus dan simpan per periode
      schedule.service.js     # hitung tanggal servis berikutnya
      notification.service.js # simpan notifikasi dan kirim FCM
      report.service.js       # rekap dan ekspor Excel
    jobs/
      index.js                # daftar cron
      depreciation.job.js     # tanggal 1 pukul 00:30
      serviceReminder.job.js  # harian, H-7 dan H-1
    middlewares/
      auth.js             # verifikasi JWT
      role.js             # batasi akses per peran
      validate.js         # validasi input (joi)
      upload.js           # multer untuk foto
      errorHandler.js
    validators/           # skema joi per modul
    utils/
      response.js         # format respons standar
      assetCode.js        # AST-TAHUN-NOMOR URUT
      date.js
      money.js
```

Alur satu request: `routes` memanggil `middlewares` (auth, role, validate), lalu `controllers`, lalu `services`, lalu `models`. Logika bisnis hanya ada di `services`.

### 8.3 web-admin (React)

React dengan Vite dan JavaScript (file .jsx).

```
web-admin/
  package.json
  vite.config.js
  index.html
  .env.example            # VITE_API_URL
  public/
  src/
    main.jsx
    App.jsx               # router dan layout
    config/
      menu.js             # daftar menu beserta peran yang boleh (ADMIN, MANAJER)
      constants.js        # enum yang sama dengan PRD bagian 9
    api/
      client.js           # axios, pasang token, tangani 401
      auth.api.js
      asset.api.js
      master.api.js
      maintenance.api.js
      user.api.js
      report.api.js
      dashboard.api.js
    context/
      AuthContext.jsx     # user, token, login, logout
    routes/
      ProtectedRoute.jsx  # cek login dan peran
    layouts/
      MainLayout.jsx      # sidebar, menu sesuai peran
    pages/
      Login/
      Dashboard/
      Assets/             # AssetList, AssetForm, AssetDetail
      Labels/             # PrintLabels
      Master/             # Categories, Locations
      Schedule/
      Maintenance/
      Reports/            # AssetValueReport, MaintenanceCostReport
      Users/
      Profile/
    components/
      DataTable.jsx
      StatCard.jsx
      ChartCard.jsx
      ConfirmDialog.jsx
    utils/
      format.js           # format rupiah dan tanggal
```

### 8.4 mobile (Flutter)

```
mobile/
  pubspec.yaml
  analysis_options.yaml
  android/
    app/google-services.json   # dari Firebase (tidak di-commit)
  assets/
    images/
  test/
  lib/
    main.dart
    app.dart                   # MaterialApp dan tema
    router/
      app_router.dart
    core/
      config/app_config.dart       # base URL API
      constants/enums.dart         # enum yang sama dengan PRD bagian 9
      network/api_client.dart      # dio, pasang token, tangani 401
      storage/secure_storage.dart  # simpan token
      services/fcm_service.dart    # izin, ambil token FCM, handler notifikasi
      theme/app_theme.dart
      utils/formatters.dart
    models/
      user.dart
      asset.dart
      maintenance_log.dart
      notification_item.dart
    repositories/
      auth_repository.dart
      asset_repository.dart
      maintenance_repository.dart
      notification_repository.dart
    providers/
      auth_provider.dart
      asset_provider.dart
      maintenance_provider.dart
      notification_provider.dart
    screens/
      login/login_screen.dart
      home/home_screen.dart
      scan/scan_screen.dart
      assets/asset_list_screen.dart
      assets/asset_detail_screen.dart
      maintenance/maintenance_form_screen.dart
      notifications/notification_screen.dart
      profile/profile_screen.dart
    widgets/
      asset_card.dart
      condition_chip.dart
      loading_view.dart
      error_view.dart
```

Alur data: `screens` memakai `providers`, lalu `repositories`, lalu `api_client`. Layar tidak memanggil API secara langsung.

### 8.5 Aturan lintas folder

| Hal | Aturan |
| --- | --- |
| Nama field JSON | snake\_case, sama dengan nama kolom di bagian 9 (misalnya kode\_aset); model Dart dan objek React memakai nama yang sama dari JSON |
| Enum | Nilai sama persis di enums.js (backend), constants.js (web), dan enums.dart (mobile), mengikuti bagian 9 |
| Login per platform | Body login menyertakan client dengan nilai web atau mobile; backend menolak bila peran tidak sesuai platform |
| Environment | File .env, google-services.json, dan kunci Firebase tidak di-commit; sediakan .env.example |
| Port default | Backend 3000, web-admin 5173, MySQL 3306 |
| Perintah backend | npm run dev, npm run migrate, npm run seed, npm test |
| Perintah web dan mobile | npm run dev (web), flutter run (mobile) |
| Dokumentasi API | Swagger di /api-docs |
| Git | Branch main dan dev, cabang fitur dengan awalan feature/; pesan commit berawalan feat, fix, atau docs |

## 9. Model Data MySQL

Jadwal servis disimpan langsung pada tabel aset agar skema tetap sederhana. Nilai uang memakai DECIMAL(15,2).

| Tabel | Kolom utama |
| --- | --- |
| users | id, nama, email (unik), password\_hash, role, fcm\_token, is\_active, created\_at |
| categories | id, nama |
| locations | id, nama, keterangan |
| assets | id (UUID), kode\_aset (unik), nama, category\_id, location\_id, tanggal\_perolehan, harga\_perolehan, nilai\_residu, umur\_ekonomis\_bulan, akumulasi\_penyusutan, nilai\_buku, kondisi, status, foto\_url, interval\_servis\_bulan, tanggal\_servis\_berikutnya, created\_at, updated\_at |
| maintenance\_logs | id, asset\_id, jenis, tanggal, deskripsi, biaya, foto\_url, kondisi\_akhir, created\_by, created\_at |
| depreciation\_records | id, asset\_id, periode (YYYY-MM), beban\_penyusutan, akumulasi, nilai\_buku; unik pada asset\_id dan periode |
| notifications | id, user\_id, asset\_id, tipe, jadwal\_tanggal, judul, pesan, dibaca, created\_at; unik pada user\_id, asset\_id, tipe, jadwal\_tanggal agar tidak terkirim ganda |

**Enum baku** (nama dan nilai ini dipakai sama di backend, web, dan mobile):

| Enum | Nilai |
| --- | --- |
| role | ADMIN, MANAJER, TEKNISI |
| status aset | AKTIF, DALAM\_PERBAIKAN, NONAKTIF, DIHAPUSKAN |
| kondisi aset | BAIK, RUSAK\_RINGAN, RUSAK\_BERAT |
| jenis pemeliharaan | PREVENTIF, KOREKTIF |
| tipe notifikasi | SERVIS\_H7, SERVIS\_H1 |

## 10. Endpoint API

Prefix `/api/v1`. Semua endpoint selain login memakai header `Authorization: Bearer TOKEN`.

| Method | Endpoint | Deskripsi | Peran |
| --- | --- | --- | --- |
| POST | /auth/login | Login (body menyertakan client: web atau mobile), mengembalikan token dan data pengguna | Semua |
| GET | /auth/me | Profil pengguna yang login | Semua |
| PUT | /auth/password | Ubah password sendiri | Semua |
| GET, POST | /users | Daftar dan tambah pengguna | ADMIN |
| PUT | /users/:id | Ubah pengguna, reset password, nonaktifkan | ADMIN |
| GET | /categories, /locations | Daftar master data | Semua |
| POST, PUT, DELETE | /categories, /locations | Kelola master data | ADMIN |
| GET | /assets | Daftar aset (search, filter, halaman) | Semua |
| POST | /assets | Tambah aset dan buat QR | ADMIN |
| GET | /assets/:id | Detail aset; dipakai juga setelah scan QR | Semua |
| PUT | /assets/:id | Ubah aset | ADMIN |
| PATCH | /assets/:id/schedule | Atur interval servis | ADMIN |
| POST | /assets/labels | Body berisi daftar id aset; mengembalikan PDF label | ADMIN |
| GET | /assets/:id/maintenance | Riwayat pemeliharaan | Semua |
| POST | /assets/:id/maintenance | Lapor pemeliharaan (multipart dengan foto) | TEKNISI |
| GET | /assets/:id/depreciation | Riwayat depresiasi | Semua |
| GET | /notifications | Notifikasi pengguna | TEKNISI |
| PATCH | /notifications/:id/read | Tandai sudah dibaca | TEKNISI |
| PUT | /devices/fcm-token | Simpan token FCM perangkat | TEKNISI |
| GET | /dashboard/summary | Data ringkasan dashboard | ADMIN, MANAJER |
| GET | /reports/asset-value | Rekap nilai aset; tambah ?format=xlsx untuk ekspor | ADMIN, MANAJER |
| GET | /reports/maintenance-cost | Rekap biaya pemeliharaan; tambah ?format=xlsx untuk ekspor | ADMIN, MANAJER |
| POST | /jobs/depreciation/run | Jalankan depresiasi manual untuk demo | ADMIN |

Format respons standar:

```json
{ "success": true, "data": {}, "message": "OK" }
{ "success": false, "error": { "code": "ASSET_NOT_FOUND", "message": "Aset tidak ditemukan" } }
```

## 11. Layar dan Menu

**Aplikasi Flutter (Android)**, khusus untuk TEKNISI:

| Layar | Isi utama |
| --- | --- |
| Login | Form email dan password |
| Beranda | Ringkasan singkat dan daftar servis yang akan jatuh tempo |
| Scan QR | Kamera, senter, dan input kode manual sebagai cadangan |
| Daftar Aset | Pencarian dan filter |
| Detail Aset | Info aset, kondisi, nilai buku, tab Riwayat Servis, tombol Lapor |
| Form Lapor Pemeliharaan | Jenis, tanggal, deskripsi, biaya, foto, kondisi akhir |
| Notifikasi | Daftar notifikasi dan tandai dibaca |
| Profil | Data akun, ubah password, logout |

**Web admin React** untuk ADMIN dan MANAJER:

| Halaman | Isi utama | Peran |
| --- | --- | --- |
| Login | Form login | Semua |
| Dashboard | Kartu ringkasan, grafik, daftar servis jatuh tempo | ADMIN, MANAJER |
| Aset | Tabel aset, form tambah dan ubah, detail dengan riwayat servis dan depresiasi | ADMIN, MANAJER (lihat saja) |
| Cetak Label QR | Pilih aset lalu unduh PDF | ADMIN |
| Kategori dan Lokasi | CRUD sederhana | ADMIN |
| Jadwal Servis | Atur interval dan lihat aset yang jatuh tempo | ADMIN |
| Pemeliharaan | Riwayat pemeliharaan semua aset | ADMIN, MANAJER |
| Laporan | Rekap nilai aset dan biaya pemeliharaan, ekspor Excel | ADMIN, MANAJER |
| Pengguna | CRUD pengguna dan peran | ADMIN |

## 12. Pengujian dan Acceptance Criteria

| Level | Cakupan | Alat |
| --- | --- | --- |
| Unit test | Fungsi hitung depresiasi dan penghitungan tanggal servis | Jest |
| Uji API | Endpoint auth, aset, pemeliharaan, laporan | Postman collection |
| UAT | Skenario pada bagian 7 dengan tiga peran | Checklist manual |

- **AC-01 Scan:** QR valid menampilkan profil aset dalam ≤ 3 detik; QR tidak dikenal menampilkan Aset tidak ditemukan.
- **AC-02 Lapor:** setelah laporan disimpan, log muncul paling atas pada riwayat dan kondisi aset ikut diperbarui.
- **AC-03 Depresiasi:** contoh pada bagian 6 menghasilkan nilai buku Rp9.300.000 setelah 12 bulan, dan job yang dijalankan dua kali tidak membuat data ganda.
- **AC-04 Notifikasi:** aset dengan servis 7 hari lagi menghasilkan satu notifikasi SERVIS\_H7 dan push diterima perangkat Teknisi.
- **AC-05 Hak akses:** TEKNISI yang memanggil POST /assets menerima 403; login TEKNISI di web dan login ADMIN atau MANAJER di mobile ditolak.

## 13. Rencana Pengerjaan

| Minggu | Fokus | Keluaran |
| --- | --- | --- |
| 1 | Analisis, PRD, ERD, wireframe, setup repositori | Dokumen dan kerangka proyek |
| 2 | Database MySQL, autentikasi, hak akses, CRUD pengguna | Login berjalan di web dan mobile |
| 3 | CRUD aset, kategori, lokasi, QR, cetak label PDF | Modul aset di web |
| 4 | Scan QR, daftar dan detail aset di Flutter | Alur scan sampai profil aset |
| 5 | Laporan pemeliharaan dan jadwal servis | Alur lapor dan riwayat |
| 6 | Job depresiasi, notifikasi servis, FCM | Otomatisasi berjalan |
| 7 | Dashboard, laporan, ekspor Excel | Modul laporan |
| 8 | Pengujian, perbaikan, Swagger, laporan akhir, demo | Aplikasi siap demo |

## 14. Risiko dan Mitigasi

| Risiko | Mitigasi |
| --- | --- |
| Scan QR gagal pada label rusak atau cahaya buruk | Gunakan QR dengan error correction tinggi, sediakan senter dan input kode manual |
| Server mati saat job terjadwal | Job menghitung periode yang belum tercatat dan data per periode unik |
| Konfigurasi FCM memakan waktu | Kerjakan lebih awal pada minggu 6; notifikasi tetap tersimpan dan tampil di menu Notifikasi |
| Waktu terbatas | Kerjakan prioritas Must lebih dulu, Should hanya jika waktu cukup |

## 15. Panduan untuk Agen AI

Beberapa agen AI dapat mengerjakan proyek ini bergantian. Agar hasilnya konsisten dan selaras, **setiap perubahan wajib dicatat di file `docs/AGENT_LOG.md`** (format Markdown) sehingga agen lain dapat melacak pembaruan.

**Aturan wajib:**

1. Sebelum mulai, baca `docs/PRD.md` (terutama bagian 2, 9, dan 10) dan entri terbaru di `docs/AGENT_LOG.md`.
2. Setelah setiap perubahan selesai (kode, skema database, endpoint, enum, keputusan, atau dokumentasi), tambahkan satu entri baru di bagian paling atas log. Jangan menghapus atau menulis ulang entri agen lain.
3. Jika perubahan mengubah kontrak (nama endpoint, bentuk request atau respons, kolom tabel, nilai enum, aturan peran), perbarui juga bagian PRD terkait dan Swagger dalam tugas yang sama, lalu tulis Mengubah kontrak: Ya pada entri.
4. Ikuti keputusan final di bagian 2, enum baku di bagian 9, dan format respons di bagian 10. Jika harus menyimpang, catat alasannya di log sebelum mengubah.
5. Jangan mengubah hal di luar tugas. Bila menemukan konflik dengan entri agen lain, hentikan perubahan terkait dan catat di bagian Konflik dan Pertanyaan.
6. Tulis status apa adanya: SELESAI, SEBAGIAN, atau TERBLOKIR, beserta langkah lanjutan.
7. Commit `docs/AGENT_LOG.md` dan `docs/PRD.md` bersama perubahan kodenya.

Nilai area pada entri: backend, web-admin, mobile, database, docs. Template file log:

```markdown
# AGENT_LOG

## Konflik dan Pertanyaan
- (kosong)

## Entri (terbaru di atas)

### 2026-12-12 14:30 | agen: nama-agen | area: backend
- Ringkasan: Menambah endpoint POST /assets beserta pembuatan QR.
- File diubah: backend/src/routes/assets.js, backend/src/services/assetService.js
- Mengubah kontrak: Ya (endpoint baru POST /assets; PRD bagian 10 diperbarui)
- Status: SELESAI
- Langkah lanjut: Form tambah aset di web-admin
```
