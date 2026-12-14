# Zero-Trust IAM

Prototipe sistem manajemen akses karyawan (onboarding, pemetaan RBAC, dan offboarding) yang dibangun dengan Node.js, Express, dan SQLite. Proyek ini dibuat sebagai MVP portofolio yang menggabungkan alur administrasi IT, kontrol akses berbasis role, dan validasi keamanan request API.

## Latar Belakang & Alur Kerja

Di banyak tim kecil hingga menengah, proses karyawan masuk dan keluar masih sering dikerjakan manual lewat spreadsheet atau chat. Akibatnya, saat ada karyawan resign, akses ke repositori atau cloud sering lupa dicabut tepat waktu.

Aplikasi ini menyimulasikan alur otomatis tersebut dalam satu portal admin sederhana beserta endpoint webhook untuk integrasi machine-to-machine (M2M):

1. Admin masuk melalui gerbang login (email, password, dan kode MFA 6-digit) untuk mendapatkan session token sementara (berlaku 15 menit di memori server).
2. Saat karyawan baru ditambahkan, sistem otomatis membuat email kantor (`@zerotrust.corp`), memetakan grup akses sesuai role, membuat temporary password acak, dan menyimulasikan pengiriman kredensial ke email pribadi.
3. Saat tombol revoke ditekan (atau event terminasi masuk lewat webhook), status akun langsung diubah menjadi `Revoked`, seluruh grup RBAC dikosongkan, dan jumlah sesi aktif di-reset ke `0`.
4. Setiap perubahan status dan percobaan request mencurigakan dicatat ke tabel `audit_logs` di SQLite.

## Pemetaan RBAC (Mock Identity Provider)

Aturan role didefinisikan di `src/services/identityMock.js`:

| Role | Grup Akses | Kebijakan MFA |
| :--- | :--- | :--- |
| `Developer` | `GitHub-Org-Members`, `AWS-Dev-Role` | Wajib (`true`) |
| `Finance` | `ERP-Finance-System`, `Banking-ReadOnly-Role` | Wajib (`true`) |
| `Staff Umum` | `Google-Workspace-Core`, `HR-Portal-User` | Standar (`false`) |

## Catatan Desain Keamanan

- **Pemisahan jalur UI dan Webhook**: Portal web memakai token sesi Bearer (`/api/auth/login`), sedangkan integrasi sistem eksternal memakai endpoint `/api/webhooks/hr-events` yang divalidasi dengan HMAC-SHA256. Secret key HMAC tidak pernah ditaruh di kode frontend (`public/app.js`).
- **Validasi Webhook (`src/middlewares/hmacAuth.js`)**: Signature dihitung dari `timestamp + JSON.stringify(body)` menggunakan `HMAC_SECRET`. Perbandingan hash memakai `crypto.timingSafeEqual`, dan request dengan selisih waktu lebih dari 5 menit ditolak untuk mencegah replay attack.
- **Akun Break-Glass Admin**: Kredensial admin (`src/routes/auth.js`) sengaja disimpan di memori agar akses manajemen tetap bisa dipakai untuk pemulihan apabila database mengalami gangguan.
- **Penyimpanan SQLite WAL**: Data karyawan dan audit log disimpan di `iam.sqlite` (`src/data/db.js`) dengan mode `WAL` agar tetap persisten saat server dimatikan atau restart.

## Struktur Folder

```text
ZeroTrust_Employ_IAM/
├── public/
│   ├── index.html             # UI portal admin, login gate, modal kredensial, tabel audit
│   └── app.js                 # Logika frontend dan manajemen sessionStorage token
├── src/
│   ├── data/
│   │   ├── db.js              # Koneksi SQLite, skema tabel, dan seed awal (EMP-001)
│   │   └── store.js           # Query helper untuk tabel employees dan audit_logs
│   ├── middlewares/
│   │   └── hmacAuth.js        # Verifikasi signature HMAC-SHA256 & timestamp
│   ├── routes/
│   │   ├── auth.js            # Login/logout admin dan penyimpanan token sementara
│   │   ├── employees.js       # CRUD onboarding & revoke (butuh Bearer token)
│   │   ├── audit.js           # Endpoint read-only audit log
│   │   └── webhooks.js        # Receiver event M2M (EMPLOYEE_HIRED, EMPLOYEE_TERMINATED)
│   └── services/
│       ├── identityMock.js    # Generator email, temp password, dan mapping grup RBAC
│       └── notification.js    # Simulasi pengiriman email kredensial ke console
├── server.js                  # Entrypoint Express
└── test-webhook.js            # Script uji validasi HMAC, tampering, dan request ilegal
```

## Cara Menjalankan di Lokal

Kebutuhan minimum: Node.js versi 20 atau lebih baru (untuk flag `--watch` dan `fetch` bawaan).

1. Masuk ke folder proyek dan instal dependensi:

```bash
cd ZeroTrust_Employ_IAM
npm install
```

2. Buat file `.env` di dalam folder `ZeroTrust_Employ_IAM`:

```env
PORT=3000
HMAC_SECRET=ganti_dengan_secret_key_anda
```

3. Jalankan server:

```bash
npm start
```

4. Buka `http://localhost:3000` di browser. Kredensial default sandbox untuk login portal:
   - Email: `admin@zerotrust.corp`
   - Password: `AdminPassword2026!`
   - MFA Code: `123456`

## Menguji Keamanan Webhook

Saat server berjalan, buka terminal terpisah lalu jalankan:

```bash
node test-webhook.js
```

Script ini menjalankan tiga skenario ke `POST /api/webhooks/hr-events`:
1. Payload valid dengan header `x-timestamp` dan `x-signature-sha256` yang cocok (respons `201`).
2. Payload yang diubah isinya tanpa memperbarui signature untuk menyimulasikan tampering (ditolak `403` dan dicatat sebagai `SECURITY_ALERT_TAMPERING`).
3. Request tanpa header signature dan timestamp (ditolak `401` dan dicatat sebagai `SECURITY_ALERT_UNAUTHORIZED`).

## Batasan MVP

Karena proyek ini ditujukan sebagai simulasi dan portofolio, beberapa komponen sengaja disederhanakan:
- Integrasi ke Microsoft Entra ID, GitHub Org, dan AWS masih berupa mock di `identityMock.js`, belum memanggil API eksternal sungguhan.
- Pengiriman email temporary password masih dicetak ke terminal backend dan ditampilkan lewat modal UI untuk keperluan demo.
- Kredensial admin di `src/routes/auth.js` masih hardcoded untuk lingkungan sandbox lokal dan perlu dipindah ke secret store atau IdP eksternal sebelum dipakai di produksi.
