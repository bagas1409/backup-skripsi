# PROJECT_CONTEXT.md: CocoaCare (Deteksi Penyakit Kakao Berbasis AI)

## 1. Project Overview
* **Nama Proyek:** CocoaCare (cocoa-detector) - Proyek Skripsi / Penelitian Agrikultur AI
* **Judul Skripsi:** "Implementasi YOLOv8 untuk Deteksi Penyakit pada Buah Kakao Berbasis Aplikasi Mobile"
* **Tujuan Proyek:** Membantu petani kakao dan penyuluh pertanian melakukan deteksi dini terhadap penyakit dan hama buah kakao secara *real-time* dan *offline* langsung melalui perangkat seluler pintar (*smartphone*), sehingga penyebaran patogen dapat dicegah sedini mungkin dan kerugian hasil panen dapat diminimalisir.
* **Fokus Klasifikasi (3 Kelas Target):**
  1. `Black Pod Rot` (*Phytophthora palmivora* / Busuk Buah Hitam)
  2. `Pod Borer` (*Conopomorpha cramerella* / Penggerek Buah Kakao - PBK)
  3. `Healthy` (Buah Kakao Sehat Bebas Penyakit)
* **Teknologi Utama:**
  * **Machine Learning:** Ultralytics YOLOv8 (arsitektur `yolov8s-cls`), akurasi pengujian Top-1 98.87%, latensi inferensi ~3.2 ms, model weight: `model/best.pt`.
  * **Mobile Framework:** React Native 0.81.5 dengan Expo SDK 54 (New Architecture ready, Expo Router v6).
  * **Styling:** NativeWind v4 (TailwindCSS v3.4).
  * **Camera & Media:** `expo-camera` (v17.0.10) & `expo-image-picker` (v17.0.11), siap integrasi `react-native-vision-camera` + `react-native-fast-tflite`.
  * **Penyimpanan Lokal:** `expo-sqlite` (v16.0.10) database `cocoa.db` dengan tabel `users`, `scans`, dan `app_session`.

---

## 2. Features Status (100% End-to-End Dynamic)

### Fitur Utama (Core)
* **Scan AI (Deteksi Cepat Buah Kakao):** Antarmuka kamera live (`CameraView`) dengan overlay visual pembidik buah kakao, tombol jepret, tombol flash, tombol pilih foto galeri, modal hasil diagnosis 3 kelas berserta akurasi (%), dan tombol simpan otomatis ke SQLite.
* **Autentikasi & Sesi Pengguna:** Registrasi dan login akun petani tersimpan di database lokal SQLite dengan manajemen sesi otomatis (`app_session`).
* **Dashboard Interaktif Dinamis:** Memuat statistik kebun *real-time* dari SQLite (`getGardenStats()`) yang menampilkan jumlah buah sehat, terinfeksi, persentase kesehatan, dan kartu pemindaian terakhir.
* **Riwayat Diagnosis Lengkap:** Log riwayat pemindaian berbasis SQLite dinamis (`getScanHistory()`) dilengkapi filter kategori (*Semua*, *Sehat*, *Black Pod Rot*, *Pod Borer*), modal detail diagnosis & rekomendasi SOP, serta fitur hapus riwayat.

### Fitur Pendukung
* **Ensiklopedia Penyakit (3 Kelas):** Ulasan botani lengkap 3 kelas target (*Black Pod Rot*, *Pod Borer*, dan *Kakao Sehat*) dengan kartu accordion interaktif, daftar gejala visual, dan SOP rekomendasi penanganan.
* **Warta Pertanian (Berita Interaktif):** Artikel edukasi budidaya kakao di musim hujan, tren harga pasar, dan riset Edge AI dengan modal baca artikel lengkap.
* **Profil Pengguna:** Tampilan profil dinamis pengguna yang sedang login, total scan kebun, modal spesifikasi teknis model AI (`YOLOv8s-cls`), info penelitian skripsi, dan tombol logout aman.

---

## 3. Database Architecture (SQLite `cocoa.db`)

* **File Database:** `cocoa.db` (diinisialisasi otomatis via `database/db.ts`).
* **Tabel `users`:**
  * `id` INTEGER PRIMARY KEY AUTOINCREMENT
  * `name` TEXT NOT NULL
  * `email` TEXT UNIQUE NOT NULL
  * `password` TEXT NOT NULL
* **Tabel `scans`:**
  * `id` INTEGER PRIMARY KEY AUTOINCREMENT
  * `user_id` INTEGER NOT NULL (Foreign Key ke `users(id)`)
  * `status` TEXT NOT NULL
  * `confidence` REAL NOT NULL
  * `date_time` TEXT NOT NULL
  * `image_uri` TEXT NULLABLE
* **Tabel `app_session`:**
  * `id` INTEGER PRIMARY KEY
  * `user_id` INTEGER NOT NULL (Foreign Key ke `users(id)`)
  * `login_at` TEXT NOT NULL

---

## 4. Cara Menjalankan Aplikasi
```powershell
cd "D:\backup\proyek-kerja\proyek ku\skripsi\cocoa-detector"
npx expo start -c
```
Tekan `a` untuk membuka di Android atau scan QR code menggunakan aplikasi Expo Go.
