# 🍽️ ResepIn — Aplikasi Resep Masakan Indonesia

> Aplikasi Android berbasis Kotlin untuk menemukan, menyimpan, dan memberi ulasan resep masakan Indonesia.

---

## 👥 Anggota Kelompok

| Nama | NIM |
|------|-----|
| M. Muhaimin Rizqullah | F1D022134 |
| Hilya Fitri | F1D02310009 |
| Muhammad Ridho Aidil Furqon | F1D02310127 |
| Maulida Citra Illiyyin | F1D02310145 |

---

## 📋 Persyaratan Sistem

Sebelum menjalankan project, pastikan sudah terinstall:

| Tool | Versi Minimum | Download |
|------|--------------|---------|
| Android Studio | Ladybug (2024.2.1) | https://developer.android.com/studio |
| JDK | 11 | Sudah termasuk di Android Studio |
| Android SDK | API 26 (Oreo) | Install via SDK Manager |
| Emulator / HP Android | Android 8.0+ | - |

---

## 🔥 Setup Firebase (WAJIB — hanya perlu dilakukan 1 kali)

Project ini menggunakan Firebase. Kamu harus menambahkan file `google-services.json` sendiri karena file ini **tidak disertakan** di dalam ZIP untuk keamanan.

### Langkah-langkah:

**1. Buka Firebase Console**
- Buka browser → https://console.firebase.google.com
- Login dengan akun Google

**2. Buat Project Firebase**
- Klik **"Add project"** → nama project: `ResepIn`
- Ikuti langkah sampai project selesai dibuat

**3. Tambahkan Android App**
- Di dashboard Firebase, klik ikon Android (➕ Add app)
- Isi **Android package name**: `com.example.resepin`
- Isi **App nickname**: `ResepIn`
- Klik **Register app**

**4. Download google-services.json**
- Klik **Download google-services.json**
- Simpan file tersebut ke folder: `ResepIn/app/` (sejajar dengan `build.gradle.kts`)

```
ResepIn/
├── app/
│   ├── google-services.json   ← taruh di sini
│   ├── build.gradle.kts
│   └── src/
```

**5. Enable Authentication**
- Di Firebase Console → klik **Authentication** → **Get started**
- Pilih tab **Sign-in method**
- Klik **Email/Password** → Enable → **Save**

**6. Setup Firestore Database**
- Di Firebase Console → klik **Firestore Database** → **Create database**
- Pilih **Start in test mode** → Next → pilih region terdekat → **Enable**

**7. Set Firestore Security Rules**
- Di Firestore → tab **Rules** → hapus semua isi yang ada
- Paste rules berikut:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /komentar/{id} {
      allow read, create: if request.auth != null;
      allow update, delete: if request.auth != null && (
        resource.data.userId == request.auth.uid ||
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin'
      );
    }

    match /resep/{id} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    match /kategori/{id} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
  }
}
```

- Klik **Publish**

**8. Buat Akun Admin**
- Di Firebase Console → **Authentication** → tab **Users** → **Add user**
- Email: `admin@resepin.com`
- Password: (buat password, minimal 6 karakter, catat!)
- Klik **Add user**
- **Copy UID** dari akun yang baru dibuat (kolom User UID)

**9. Buat Dokumen Admin di Firestore**
- Di Firestore → tab **Data** → klik **Start collection**
- Collection ID: `users` → klik **Next**
- Document ID: **paste UID** yang tadi dicopy
- Tambahkan fields berikut:

| Field | Type | Value |
|-------|------|-------|
| name | string | Admin |
| email | string | admin@resepin.com |
| role | string | admin |

- Klik **Save**

---

## 🚀 Cara Menjalankan Project

### Langkah 1 — Buka Project
1. Extract file ZIP
2. Buka **Android Studio**
3. Klik **File → Open**
4. Pilih folder `ResepIn` (yang berisi `build.gradle.kts`)
5. Tunggu Android Studio selesai sync (bisa 2–5 menit pertama kali)

### Langkah 2 — Pastikan google-services.json sudah ada
Cek di panel kiri Android Studio:
```
app/
└── google-services.json  ← harus ada di sini
```
Jika belum ada → ikuti langkah Setup Firebase di atas.

### Langkah 3 — Sync Gradle
- Klik **File → Sync Project with Gradle Files**
- Atau klik ikon gajah 🐘 di toolbar kanan atas
- Tunggu sampai selesai (lihat progress bar di bawah)

### Langkah 4 — Jalankan di Emulator atau HP

**Menggunakan Emulator:**
1. Klik **Device Manager** (ikon HP di toolbar kanan)
2. Klik **Create Device**
3. Pilih **Pixel 6** → Next
4. Pilih **API 34 (Android 14)** → Download jika belum ada → Next → Finish
5. Klik ▶ tombol Run (atau `Shift + F10`)

**Menggunakan HP Android:**
1. Aktifkan **Developer Options** di HP:
   - Buka Settings → About Phone → ketuk **Build Number** 7 kali
2. Aktifkan **USB Debugging** di Developer Options
3. Sambungkan HP ke laptop via USB
4. Pilih HP kamu di dropdown device
5. Klik ▶ Run

---

## 📱 Cara Menggunakan Aplikasi

### Sebagai User Biasa
1. Buka aplikasi → halaman **Splash** tampil 2,5 detik
2. Klik **Daftar** jika belum punya akun → isi nama, email, password
3. Atau langsung **Login** dengan akun yang sudah ada
4. Di halaman **Home** → scroll untuk melihat resep populer
5. Klik resep → lihat bahan dan cara memasak
6. Scroll ke bawah di detail → beri **Rating** dan tulis **Ulasan**
7. Tekan ikon ❤️ → simpan ke **Favorit**
8. Tab **Cari** → ketik nama masakan untuk mencari
9. Tab **Kategori** → pilih kategori masakan
10. Tab **Profil** → edit nama dan email

### Sebagai Admin
1. Login dengan email: `admin@resepin.com`
2. Buka tab **Profil** → tombol **🛠️ Admin Panel** akan muncul
3. Klik **Admin Panel**
4. Tab **Resep** → tambah, edit, hapus resep custom
5. Tab **Kategori** → tambah, edit, hapus kategori custom
6. Resep yang ditambahkan akan otomatis tampil di Home semua user

---

## 🗂️ Struktur Project

```
ResepIn/
├── app/
│   ├── google-services.json          ← dari Firebase (tambahkan sendiri)
│   ├── build.gradle.kts              ← dependencies
│   └── src/main/
│       ├── java/com/example/resepin/
│       │   ├── api/                  ← Retrofit (TheMealDB)
│       │   ├── firebase/             ← FirebaseManager, KomentarManager
│       │   ├── local/                ← Room Database (Favorit)
│       │   ├── model/                ← Data class
│       │   ├── repository/           ← MealRepository
│       │   ├── ui/                   ← Semua Activity & Fragment
│       │   │   ├── splash/
│       │   │   ├── login/
│       │   │   ├── register/
│       │   │   ├── home/
│       │   │   ├── search/
│       │   │   ├── category/
│       │   │   ├── detail/
│       │   │   ├── favorite/
│       │   │   ├── profile/
│       │   │   └── admin/
│       │   └── util/                 ← Helper, Extensions
│       └── res/
│           ├── layout/               ← File XML tampilan
│           ├── drawable/             ← Icon & shape
│           ├── values/               ← Colors, strings, themes
│           └── anim/                 ← Animasi splash
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
    └── libs.versions.toml            ← Versi semua library
```

---

## ❗ Troubleshooting

### Build gagal / Gradle sync error
```
File → Invalidate Caches → Invalidate and Restart
```
Kemudian tunggu Android Studio restart dan sync ulang.

### Error "google-services.json not found"
Pastikan file `google-services.json` sudah ada di folder `app/` dan sudah sync Gradle.

### Error "PERMISSION_DENIED" di Firestore
Firestore Rules belum diset atau belum dipublish. Ulangi langkah **Setup Firebase bagian 7**.

### Aplikasi crash saat buka detail resep
Pastikan koneksi internet aktif. Aplikasi membutuhkan internet untuk mengambil data dari TheMealDB API.

### Tidak bisa login sebagai admin
Pastikan:
1. Akun `admin@resepin.com` sudah dibuat di Firebase Authentication
2. Dokumen di Firestore collection `users` sudah ada dengan field `role: "admin"`
3. UID dokumen sama persis dengan UID di Authentication

### Emulator sangat lambat
- Pastikan **Hardware Acceleration (HAXM/Hypervisor)** aktif di BIOS
- Gunakan API 33 atau 34 (lebih stabil dari API 35+)
- Atau gunakan HP fisik yang lebih cepat

---

## 🔑 Informasi Akun Default

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@resepin.com | *(password yang kamu buat saat setup)* |
| User | daftar sendiri via Register | - |

> **Catatan:** Password admin dibuat sendiri saat setup Firebase. Catat dan bagikan ke anggota kelompok yang membutuhkan akses admin.

---

## 📡 API yang Digunakan

| API | URL | Kegunaan |
|-----|-----|---------|
| TheMealDB | https://www.themealdb.com/api/json/v1/1/ | Data resep, kategori, pencarian |
| Firebase Auth | (otomatis) | Login & registrasi user |
| Firestore | (otomatis) | Komentar, rating, profil, resep admin |

---

## 📦 Dependensi Utama

| Library | Versi | Kegunaan |
|---------|-------|---------|
| Kotlin | 2.1.0 | Bahasa pemrograman |
| Retrofit | 2.9.0 | HTTP client untuk API |
| Glide | 4.16.0 | Load gambar dari URL |
| Room | 2.7.0 | Database lokal (favorit) |
| Firebase BOM | 33.1.0 | Auth + Firestore |
| Coroutines | 1.7.3 | Operasi async |
| Navigation | 2.7.6 | Navigasi Fragment |
| Shimmer | 0.5.0 | Loading effect |

---

*ResepIn — Pemrograman Bergerak 2026 — Universitas Mataram*
