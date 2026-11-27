# PRODUCT REQUIREMENTS DOCUMENT (PRD) & BLUEPRINT PENYUSUNAN BAB III: METODOLOGI PENELITIAN

**Judul Skripsi:** Implementasi YOLOv8 untuk Deteksi Penyakit pada Buah Kakao Berbasis Aplikasi Mobile  
**Program Studi:** Rekayasa Perangkat Lunak — Fakultas Teknologi dan Informatika, Universitas Aisyah Pringsewu  
**Produk Sistem:** **CocoaCare** (`cocoa-detector`) — Aplikasi Mobile Android Deteksi Penyakit Buah Kakao Berbasis *Offline-First On-Device Edge AI* (`yolov8s-cls`)  
**Acuan Struktur & Gaya Penulisan:** [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md) & [template.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/template.md)  
**Acuan Implementasi Sistem:** [cocoa-detector](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector) & [model](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model)  
**Acuan Literatur Ilmiah:** 14 Jurnal Terkurasi (2023–2025) di [jurnal referensi](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi)

---

## 1. Tujuan & Ruang Lingkup Dokumen (Document Purpose & Scope)

Dokumen PRD (*Product Requirements Document*) ini disusun sebagai cetak biru (*blueprint*) standar teknis dan akademis dalam penulisan **BAB III METODOLOGI PENELITIAN**. Seluruh struktur subbab, penomoran tabel, penomoran gambar, pemodelan UML, hingga narasi teknis wajib mengikuti format baku Universitas Aisyah Pringsewu pada [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md), namun **100% datanya didasarkan pada fakta implementasi kode sumber nyata** di repositori [cocoa-detector](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector), log pelatihan Google Colab di [model](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model), dan 14 jurnal terkurasi di [jurnal referensi](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi).

### Aturan Kepatuhan Mutlak (Strict Compliance Rules)
1. **Kepatuhan Struktur Subbab (`contoh bab 3.md`):**
   - `3.1 Metode Pengumpulan Data` (`3.1.1 Observasi`, `3.1.2 Studi Literatur`, `3.1.3 Dokumentasi`)
   - `3.2 Alat dan Bahan` (`3.2.1 Alat` [a. Perangkat Keras, b. Perangkat Lunak], `3.2.2 Bahan`)
   - `3.3 Tahapan Penelitian` (`Gambar 3.1 Alur Tahapan Penelitian` diikuti 9 tahapan terurut: `1. Identifikasi Masalah`, `2. Pengumpulan Dataset`, `3. Preprocessing Data`, `4. Evaluasi Model`, `5. Tahap Analisis Kebutuhan`, `6. Tahap Perancangan Sistem` [UML: Use Case, Activity, Sequence, Class Diagram + UI/UX], `7. Tahap Implementasi`, `8. Tahap Pengujian`, `9. Tahap Pemeliharaan Terbatas (Prototype)`)
   - `3.4 Jadwal Penelitian` (`Tabel 3.4.1 Jadwal Pelaksanaan Penelitian`)
2. **Larangan Sitasi di Luar 14 Jurnal Referensi (2023–2025):**
   - Dilarang menyitir jurnal lama tahun 2016/2017 yang sudah dihapus (*Mohanty et al., 2016*; *Ramcharan et al., 2017*; *Fuentes et al., 2017*).
   - Seluruh sitasi metodologi hanya boleh bersumber dari 14 jurnal resmi di folder [jurnal referensi](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi).
3. **Kesesuaian Paradigma Visi Komputer (*Single-Image Classification*):**
   - Model yang digunakan adalah **`yolov8s-cls`** (*YOLOv8 Small Classification*), **bukan** *Object Detection* (*bounding box*).
   - Metrik evaluasi model wajib menggunakan **Accuracy (Top-1), Precision, Recall, F1-Score, dan Confusion Matrix 3-kelas**. Dilarang mencantumkan *mean Average Precision* (mAP) sebagai metrik evaluasi eksperimen model ini.
4. **Kesesuaian Fakta Kode Sumber (`cocoa-detector`) & Log Colab (`model/`):**
   - Jumlah dataset riil sesuai eksekusi `cel 8.md` & `cel 10 .md`: **4.390 citra** (3.511 *Train*, 438 *Val*, 441 *Test*) dari repositori Kaggle `zaldyjr/cacao-diseases` (sama dengan dataset dasar yang digunakan oleh [Maylianti et al. (2025)](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md)).
   - Skema database lokal sesuai [database/db.ts](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector/database/db.ts): SQLite (`cocoa.db`) dengan 3 tabel (`users`, `scans`, `app_session`).
   - Mesin inferensi lokal sesuai [utils/yolov8Classifier.ts](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector/utils/yolov8Classifier.ts): mengeksekusi bobot `best.pt` / `yolov8s_cls.bin` (Float16 *Conv2D+BatchNorm2d fused* 26 blok konvolusi, 10 *stage* backbone CSPDarknet + C2f, *AdaptiveAvgPool2d*, *Linear Head* $1280 \to 3$, dan *Softmax*) serta integrasi *on-device* TFLite.

---

## 2. Pemetaan Struktur Bab III terhadap Contoh Penulisan

| Subbab di `contoh bab 3.md` (Kopi - DenseNet - PMA) | Adaptasi Spesifik di Bab III Skripsi Ini (Kakao - YOLOv8s-cls - Mobile Offline-First) | Sumber Data Fakta / File Acuan |
| :--- | :--- | :--- |
| **3.1 Metode Pengumpulan Data** | Tiga metode pengumpulan data: Observasi, Studi Literatur, dan Dokumentasi. | [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L3-L87) |
| **3.1.1 Observasi** | Pengamatan permasalahan identifikasi visual penyakit buah kakao (*Black Pod Rot* & *Pod Borer*), keterbatasan akses pakar patologi, kepemilikan smartphone petani, serta kendala titik buta sinyal (*cellular blind spot*) di kebun kakao rakyat. | [Alvarado et al. (2025)](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Alvarado%20et%20al.%20%282025%29.md), [Novanto et al. (2025)](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Novanto%20et%20al.%20%282025%29.md), [Maylianti et al. (2025)](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md) |
| **3.1.2 Studi Literatur** | Penelusuran 14 jurnal terkurasi (2023–2025) yang dikelompokkan ke dalam 7 fokus topik utama sesuai gaya poin-poin (`bullet points`) di `contoh bab 3.md`. | [Matriks_Sintesis_Jurnal_Referensi.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/matrix/Matriks_Sintesis_Jurnal_Referensi.md) |
| **3.1.3 Dokumentasi** | Pengumpulan dataset sekunder publik Kaggle `zaldyjr/cacao-diseases` (4.390 citra buah kakao $1080 \times 1080$ px), pencatatan spesifikasi hardware/software, dokumentasi teknis Ultralytics YOLOv8, Expo React Native, SQLite, dan log pengujian Colab. | [cel 7.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%207.md), [cel 8.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%208.md) |
| **3.2 Alat dan Bahan** | Rincian instrumen perangkat keras (`Tabel 3.2.1`), perangkat lunak (`Tabel 3.2.2`), dan bahan penelitian (`Tabel 3.2.3`). | [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L88-L194), [package.json](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector/package.json), [cel 10 .md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%2010%20.md) |
| **3.3 Tahapan Penelitian** | `Gambar 3.1 Alur Tahapan Penelitian` diikuti penjabaran rinci 9 tahapan penelitian (menggabungkan pipeline ML `yolov8s-cls` & SDLC Waterfall). | [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L195-L499) |
| **3.4 Jadwal Penelitian** | `Tabel 3.4.1 Jadwal Pelaksanaan Penelitian` selama 5 bulan (M1 s/d M9+) dengan 9 aktivitas sesuai tahapan Waterfall & ML. | [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L500-L545) |

---

## 3. Spesifikasi Detail Isi Per Subbab (Content Requirements)

### 3.1 Metode Pengumpulan Data

Narasi pembuka menjelaskan bahwa pengumpulan data merupakan tahap dasar untuk memperoleh informasi yang relevan, akurat, dan komprehensif melalui tiga metode utama yang saling melengkapi: **Observasi**, **Studi Literatur**, dan **Dokumentasi**.

#### 3.1.1 Observasi
* **Konteks & Tujuan:** Mengamati permasalahan identifikasi penyakit dan hama buah kakao di tingkat petani perkebunan rakyat.
* **Objek Pengamatan Visual:** Gejala morfologis pada 3 kondisi utama buah kakao:
  1. **Buah Sehat (*Healthy*):** Kulit buah mulus, warna hijau/kuning merata tanpa lesi nekrotik maupun lubang gerek.
  2. **Busuk Buah Hitam (*Black Pod Rot* - *Phytophthora palmivora*):** Bercak nekrosis basah cokelat kehitaman yang meluas cepat ke seluruh permukaan kulit buah hingga membusukkan biji ([Alvarado et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Alvarado%20et%20al.%20%282025%29.md); [Ferraris et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ferraris%20et%20al.%20%282023%29.md)).
  3. **Hama Penggerek Buah Kakao (*Pod Borer* / PBK - *Conopomorpha cramerella*):** Gejala masak dini tidak merata (*belang kuning-hijau*), lubang gerek mikro, dan pelekatan biji (*clumping*) ([Ariawan et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ariawan%20et%20al.%20%282025%29.md); [Maylianti et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md)).
* **Temuan Kebutuhan Sistem:**
  - Identifikasi visual manual oleh petani bersifat subjektif dan rentan salah diagnosis (*misidentification*) karena kemiripan gejala awal penyakit ([Novanto et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Novanto%20et%20al.%20%282025%29.md); [Ariawan et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ariawan%20et%20al.%20%282025%29.md)).
  - Keterbatasan akses petani terhadap pakar/penyuluh pertanian dan mahalnya biaya konsultasi ([Maylianti et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md)).
  - Area perkebunan kakao rakyat berada di daerah pedesaan dengan keterbatasan sinyal internet (*cellular blind spot*), sehingga membutuhkan aplikasi mobile Android yang mampu beroperasi **100% secara luring (*offline-first*)** langsung di perangkat smartphone petani.

#### 3.1.2 Studi Literatur
Mengikuti format *bullet points* pada [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L35-L66), studi literatur membedah **14 jurnal referensi (2023–2025)** yang difokuskan pada 7 topik utama:
1. **Patologi Tanaman & Penyakit Buah Kakao:** Karakteristik serangan *Phytophthora palmivora* (*Black Pod Rot*) dan *Conopomorpha cramerella* (*Pod Borer*) serta dampaknya terhadap kehilangan hasil panen 40%–80% ([Alvarado et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Alvarado%20et%20al.%20%282025%29.md); [Ariawan et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ariawan%20et%20al.%20%282025%29.md); [Ferraris et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ferraris%20et%20al.%20%282023%29.md); [Maylianti et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md); [Novanto et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Novanto%20et%20al.%20%282025%29.md)).
2. **Teknik Deep Learning & CNN untuk Klasifikasi Penyakit Tanaman:** Ekstraksi fitur konvolusional dan perbandingan arsitektur CNN pada patologi tanaman ([Ariawan et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ariawan%20et%20al.%20%282025%29.md); [Maylianti et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Maylianti%20et%20al.%20%282025%29.md); [Novanto et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Novanto%20et%20al.%20%282025%29.md); [Octavian et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Octavian%20et%20al.%20%282024%29.md)).
3. **Arsitektur YOLOv8 (`yolov8s-cls`) & Modul C2f:** Struktur *backbone* modified CSPDarknet53, modul *Cross-Stage Partial with 2 Convolutions* (C2f), aktivasi SiLU, dan *Classification Head* ([Terven et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Terven%20et%20al.%20%282023%29.md); [Ghafar et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ghafar%20et%20al.%20%282024%29.md); [Khan et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Khan%20et%20al.%20%282023%29.md); [Siahaan et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Siahaan%20et%20al.%20%282024%29.md)).
4. **Transfer Learning & Pra-pemrosesan Citra Digital:** Pemanfaatan bobot pra-latih (*pre-trained weights*) ImageNet, *resizing* $224 \times 224$ piksel, normalisasi $[0, 1]$, serta augmentasi data untuk meningkatkan generalisasi ([Ariawan et al., 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Ariawan%20et%20al.%20%282025%29.md); [Gado & Primandari, 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Gado%20&%20Primandari%20%282025%29.md); [Octavian et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Octavian%20et%20al.%20%282024%29.md)).
5. **Pengembangan Aplikasi Mobile Android & On-Device Edge AI (TFLite / Bobot Terkuantisasi):** Eksekusi model ringan secara lokal di perangkat Android tanpa ketergantungan server cloud ([Gado & Primandari, 2025](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Gado%20&%20Primandari%20%282025%29.md); [Khan et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Khan%20et%20al.%20%282023%29.md); [Natbais & Umbu, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Natbais%20&%20Umbu%20%282023%29.md); [Siahaan et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Siahaan%20et%20al.%20%282024%29.md)).
6. **Basis Data Lokal SQLite untuk Persistensi Luring (*Offline Storage*):** Pengelolaan autentikasi pengguna dan penyimpanan riwayat transaksi/pemindaian secara lokal di perangkat Android ([Supriyadi & Widiastuti, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Supriyadi%20&%20Widiastuti%20%282023%29.md)).
7. **Rekayasa Perangkat Lunak Metode Waterfall, Pemodelan UML, & Evaluasi Sistem:** Tahapan SDLC Waterfall, pemodelan *Use Case*, *Activity*, *Sequence*, dan *Class Diagram*, pengujian fungsional *Black-Box Testing*, serta evaluasi kegunaan *System Usability Scale* (SUS) ([Supriyadi & Widiastuti, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Supriyadi%20&%20Widiastuti%20%282023%29.md); [Susila & Arsa, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Susila%20&%20Arsa%20%282023%29.md)).

#### 3.1.3 Dokumentasi
Mengikuti format *bullet points* pada [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L67-L87):
* Pengumpulan dataset citra buah kakao dari repositori publik Kaggle (`zaldyjr/cacao-diseases`, lokasi pengambilan Davao City) sejumlah **4.390 citra** beresolusi $1080 \times 1080$ piksel yang dibagi menjadi data latih (*training* 80%: 3.511 citra), data validasi (*validation* 10%: 438 citra), dan data uji (*testing* 10%: 441 citra).
* Pencatatan spesifikasi teknis perangkat keras (*workstation*, GPU cloud Google Colab Tesla T4, dan smartphone uji Android) serta perangkat lunak yang digunakan.
* Pengumpulan dokumentasi teknis resmi Ultralytics YOLOv8, PyTorch, TensorFlow Lite, React Native (Expo SDK 54), dan `expo-sqlite`.
* Pencatatan log artefak hasil pelatihan model (`best.pt`, kurva loss/akurasi 50 epoch) serta log pengujian fungsional aplikasi **CocoaCare**.

---

### 3.2 Alat dan Bahan

#### 3.2.1 Alat
##### a. Perangkat Keras (*Hardware*) — `Tabel 3.2.1 Spesifikasi Perangkat Keras`
| No | Komponen | Spesifikasi |
| :---: | :--- | :--- |
| 1 | **Laptop / PC** (Pengembangan Aplikasi & Pra-pemrosesan) | Processor AMD Ryzen 7 / Intel Core i5/i7, RAM 16 GB DDR4, Storage SSD 512 GB NVMe, GPU NVIDIA GeForce RTX (opsional akselerasi lokal) |
| 2 | **Cloud GPU Server** (Pelatihan Model Deep Learning) | Google Colaboratory dengan akselerator GPU NVIDIA Tesla T4 (VRAM 15.360 MiB / ~15 GB, CUDA v12.8/13.0, 2 vCPU, System RAM 12,7 GB, Disk 112,6 GB) — *sesuai log `model/cel 1.md` & `cel 9.md`* |
| 3 | **Smartphone Android** (Pengujian Aplikasi & Inferensi *On-Device*) | OS Android minimal versi 8.0+ (diuji pada Android 12+, Snapdragon Octa-Core, RAM 6 GB, Storage 128 GB, Kamera belakang $\ge 8\text{ MP}$ dengan LED Flash/Torch) |
| 4 | **Router / Akses Internet** | Koneksi internet hanya digunakan pada saat pengunduhan dataset Kaggle, pelatihan di Google Colab, dan instalasi paket dependensi `npm` (aplikasi berjalan 100% *offline* saat digunakan petani) |

##### b. Perangkat Lunak (*Software*) — `Tabel 3.2.2 Perangkat Lunak yang Digunakan`
| No | Perangkat Lunak | Fungsi / Keterangan |
| :---: | :--- | :--- |
| 1 | **Visual Studio Code & Android Studio** | IDE utama penulisan kode sumber TypeScript/React Native serta kompilasi Android SDK & *build* APK native |
| 2 | **Python 3.12 & Google Colaboratory** | Bahasa pemrograman dan lingkungan notebook cloud GPU untuk pengunduhan dataset (`kagglehub`), *data splitting*, serta pelatihan model `yolov8s-cls` |
| 3 | **Ultralytics YOLOv8 (v8.4.121) & PyTorch (v2.11.0+cu128)** | Framework *deep learning* utama untuk memuat bobot pra-latih `yolov8s-cls.pt`, menjalankan *transfer learning* 50 epoch, dan mengevaluasi performa model |
| 4 | **TensorFlow Lite / Bobot Biner Terkuantisasi (`yolov8s_cls.bin` / `.tflite`) & `react-native-fast-tflite` (v3.0.1)** | Format kompresi bobot model Float16 (*Conv+BN fused*) dan pustaka inferensi *on-device* di lingkungan React Native |
| 5 | **Node.js (LTS) & React Native (v0.81.5) dengan Expo SDK 54** | Runtime JavaScript/TypeScript dan framework utama pembangunan aplikasi mobile Android lintas-platform menggunakan arsitektur *file-based routing* `expo-router` (v6.0.24) |
| 6 | **TypeScript (v5.9.2) & NativeWind (v4.2.6 / TailwindCSS v3.4.19)** | Bahasa pemrograman *statically-typed* untuk keamanan tipe tensor/data dan sistem penataan antarmuka (*styling*) modern yang responsif |
| 7 | **Modul Kamera & Manipulasi Citra (`expo-camera`, `react-native-vision-camera` v5.2.2, `expo-image-picker`, `expo-image-manipulator`, `jpeg-js`)** | Akuisisi citra buah kakao dari kamera belakang maupun galeri, *center-cropping*, *resizing* ke dimensi $224 \times 224$ piksel, dan dekode matriks RGB NCHW |
| 8 | **SQLite (`expo-sqlite` v16.0.10)** | Mesin basis data relasional lokal (`cocoa.db`) untuk menyimpan akun pengguna, sesi login luring, dan riwayat hasil pemindaian buah kakao tanpa peladen cloud |
| 9 | **Figma** | Perancangan *wireframe*, *mockup*, dan prototipe antarmuka pengguna (UI/UX) aplikasi **CocoaCare** |
| 10 | **Git & GitHub** | Sistem kendali versi (*version control*) dan repositori manajemen kode sumber |
| 11 | **Microsoft Office Word & Mendeley Cite** | Penyusunan naskah laporan skripsi, pembuatan tabel pengujian, dan manajemen sitasi ilmiah |

#### 3.2.2 Bahan — `Tabel 3.2.3 Bahan Penelitian`
| No | Bahan | Keterangan |
| :---: | :--- | :--- |
| 1 | **Dataset Citra Buah Kakao (`zaldyjr/cacao-diseases`)** | Kumpulan **4.390 citra** buah kakao beresolusi $1080 \times 1080$ piksel dari repositori publik Kaggle yang terbagi dalam 3 kelas: *Healthy* (3.344 citra), *Black Pod Rot* (943 citra), dan *Pod Borer* (103 citra) |
| 2 | **Model Pra-Latih YOLOv8 Klasifikasi (`yolov8s-cls.pt`)** | Bobot model *pre-trained* `yolov8s-cls` (56 layer, 5.084.579 parameter) yang telah dilatih pada dataset ImageNet (1.000 kelas), digunakan sebagai basis *transfer learning* (156/158 blok parameter ditransfer) |
| 3 | **Label Kelas & Standar Operasional Prosedur (SOP) Penanganan** | Definisi 3 label kelas target (`black_pod_rot`, `healthy`, `pod_borer`) sebagai *ground truth* pelatihan beserta basis pengetahuan gejala botani dan rekomendasi SOP sanitasi/penanganan petani |
| 4 | **Referensi Ilmiah Terkurasi** | 14 artikel jurnal ilmiah nasional (terindeks SINTA) dan internasional bereputasi (terindeks Scopus/Q1–Q3) terbitan 2023–2025 sebagai landasan teoretis dan metodologis |

---

### 3.3 Tahapan Penelitian

Bagian ini diawali dengan **`Gambar 3.1 Alur Tahapan Penelitian`** (diagram alir komprehensif yang memadukan tahapan eksperimen *Machine Learning* dan siklus *Software Development Life Cycle* **Waterfall**), diikuti penjabaran 9 sub-tahapan secara berurutan persis seperti struktur di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L195-L499):

```mermaid
flowchart TD
    A["1. Identifikasi Masalah<br/>(Keterbatasan diagnosis manual petani kakao & kendala sinyal di kebun)"] --> B["2. Pengumpulan Dataset<br/>(Akuisisi Kaggle zaldyjr/cacao-diseases: 4.390 citra buah kakao 3 kelas)"]
    B --> C["3. Preprocessing & Splitting Data<br/>(Partisi 80:10:10, Center-Crop & Resize 224x224, Normalisasi 0-1, Augmentasi)"]
    C --> D["4. Pelatihan & Evaluasi Model YOLOv8s-cls<br/>(Transfer Learning 50 Epoch, AdamW, Evaluasi Accuracy, Precision, Recall, F1, Confusion Matrix)"]
    D --> E["5. Tahap Analisis Kebutuhan Sistem (Waterfall)<br/>(Analisis Masalah, User Requirement, Kebutuhan Fungsional & Non-Fungsional / SKPL)"]
    E --> F["6. Tahap Perancangan Sistem<br/>(Pemodelan UML: Use Case, Activity, Sequence, Class Diagram + Skema SQLite + UI/UX Figma)"]
    F --> G["7. Tahap Implementasi Sistem<br/>(Konversi Bobot Fused Float16 & Pembangunan Aplikasi Android CocoaCare dengan React Native Expo + SQLite)"]
    G --> H["8. Tahap Pengujian Sistem<br/>(Model Evaluation 441 Data Uji, Black-Box Testing, Usability & On-Device Performance Testing)"]
    H --> I["9. Tahap Pemeliharaan Terbatas (Prototype)<br/>(Refinement UI/UX, Optimasi Memori Inferensi Lokal, & Dokumentasi Akhir)"]
```

#### Rincian 9 Tahapan di Subbab 3.3:

##### 1. Identifikasi Masalah
* Merumuskan permasalahan utama petani kakao rakyat: tingginya kerugian panen (40%–80%) akibat keterlambatan mendeteksi *Black Pod Rot* (*Phytophthora palmivora*) dan *Pod Borer* (*Conopomorpha cramerella*), subjektivitas pengamatan visual manual, serta tidak tersedianya sinyal internet stabil di lokasi perkebunan.
* Menetapkan solusi berupa pengembangan aplikasi mobile Android **CocoaCare** yang mengintegrasikan model *Transfer Learning* **`yolov8s-cls`** untuk inferensi *on-device* secara luring penuh (*offline-first*).

##### 2. Pengumpulan Dataset (`Tabel 3.3.1 Dataset` & `Tabel 3.3.2 Distribusi Partisi Dataset`)
* Menyajikan rincian 3 kelas citra buah kakao dari repositori publik Kaggle (`zaldyjr/cacao-diseases`):
  - **Kelas 1 — Buah Sehat (`healthy`):** 3.344 citra
  - **Kelas 2 — Busuk Buah Hitam (`black_pod_rot`):** 943 citra
  - **Kelas 3 — Penggerek Buah Kakao (`pod_borer`):** 103 citra
* Menyajikan **`Tabel 3.3.1 Dataset`** (No, Jenis Kondisi/Penyakit, Contoh Gambar/Deskripsi Visual, Jumlah Citra, Sumber Dataset: `https://www.kaggle.com/datasets/zaldyjr/cacao-diseases`).
* Menyajikan **`Tabel 3.3.2 Distribusi Partisi Dataset (80:10:10)`** sesuai log eksekusi riil [cel 8.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%208.md#L66-L72) dan [cel 10 .md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%2010%20.md#L19-L21):

| No | Kelas Kondisi Buah Kakao | Folder Label | Data Latih (*Train* 80%) | Data Validasi (*Val* 10%) | Data Uji (*Test* 10%) | Total Citra |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | Buah Kakao Sehat (*Healthy*) | `healthy` | 2.675 | 334 | 335 | **3.344** |
| 2 | Busuk Buah Hitam (*Black Pod Rot*) | `black_pod_rot` | 754 | 94 | 95 | **943** |
| 3 | Penggerek Buah Kakao (*Pod Borer* / PBK) | `pod_borer` | 82 | 10 | 11 | **103** |
| **Total** | **3 Kelas Klasifikasi** | — | **3.511** | **438** | **441** | **4.390** |

##### 3. Preprocessing Data
Merinci tahapan pra-pemrosesan citra sebelum masuk ke arsitektur `yolov8s-cls` (baik pada pipeline pelatihan Google Colab maupun pipeline inferensi mobile di [utils/yolov8Classifier.ts](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector/utils/yolov8Classifier.ts#L472-L519)):
* **Pengacakan & Partisi Terstratifikasi (*Random Shuffle & Stratified Split*):** Pengacakan urutan berkas per kelas sebelum dibagi 80:10:10 untuk mencegah *order bias* dan *data leakage*.
* **Pemotongan Tengah & Penyesuaian Resolusi (*Center-Crop & Image Resizing*):** Pemotongan rasio aspek persegi $1:1$ (*center crop*) dan *resizing* dari dimensi asli $1080 \times 1080$ piksel menjadi **$224 \times 224$ piksel** sesuai dimensi tensor input `yolov8s-cls`.
* **Konversi Kanal & Normalisasi Piksel (*Channel Reordering & Normalization*):** Dekode bitmap JPEG menjadi matriks piksel RGB, transformasi susunan tensor dari `NHWC` ($224 \times 224 \times 3$) menjadi `NCHW` ($1 \times 3 \times 224 \times 224$), dan normalisasi nilai intensitas piksel dari rentang integer $[0, 255]$ ke rentang *floating-point* $[0.0, 1.0]$ melalui pembagian dengan $255.0$.
* **Augmentasi Data Pelatihan (*Data Augmentation*):** Sesuai konfigurasi `engine/trainer` pada [cel 10 .md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%2010%20.md#L18), diterapkan augmentasi otomatis selama pelatihan: `auto_augment=randaugment`, *horizontal flip* (`fliplr=0.5`), *random erasing* (`erasing=0.4`), *scaling* (`scale=0.5`), translasi (`translate=0.1`), serta augmentasi ruang warna HSV (`hsv_h=0.015`, `hsv_s=0.7`, `hsv_v=0.4`) guna mengatasi ketimpangan jumlah sampel antar-kelas (*class imbalance*) dan mencegah *overfitting*.

##### 4. Evaluasi Model
Menjelaskan skema pelatihan dan rumus metrik evaluasi model klasifikasi multi-kelas:
* **Konfigurasi Hyperparameter Pelatihan (`cel 10 .md`):**
  - Arsitektur: `yolov8s-cls.pt` (*Overriding* `nc=1000` menjadi `nc=3`, 56 layer, 5.084.579 parameter; 30 layer *fused*, 5.079.043 parameter).
  - *Epochs*: 50 siklus penuh.
  - *Batch Size*: 32 citra per iterasi.
  - *Input Image Size*: $224 \times 224$ piksel.
  - *Optimizer*: `AdamW` otomatis (`lr0=0.001429`, `momentum=0.9`, `weight_decay=0.0005`, `warmup_epochs=3.0`).
  - *Loss Function*: *Categorical Cross-Entropy Loss*.
* **Metrik Evaluasi Klasifikasi:**
  - **Akurasi (*Top-1 Accuracy*):** Persentase total citra uji yang diklasifikasikan dengan benar dari keseluruhan sampel uji.
  - **Presisi (*Precision*):** $\frac{TP}{TP + FP}$, ketepatan prediksi positif model pada tiap kelas penyakit.
  - **Sensitivitas (*Recall*):** $\frac{TP}{TP + FN}$, kemampuan model menemukan seluruh sampel aktual pada tiap kelas penyakit.
  - **F1-Score:** $2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$, rata-rata harmonik presisi dan recall (sangat krusial karena adanya perbedaan jumlah sampel pada kelas `pod_borer`).
  - **Confusion Matrix (Matriks Konfusi $3 \times 3$):** Tabel pemetaan nilai aktual vs nilai prediksi untuk kelas `black_pod_rot`, `healthy`, dan `pod_borer`.

##### 5. Tahap Analisis Kebutuhan
Mengikuti struktur nomor 5 di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L278-L311):
1. **Analisis Permasalahan Petani Kakao:** Mengidentifikasi akar masalah (*root cause*) keterlambatan diagnosis *Black Pod Rot* & *Pod Borer*, ketiadaan sinyal internet di kebun, dan kebutuhan panduan SOP penanganan pasca-diagnosis.
2. **Identifikasi Kebutuhan Pengguna (*User Requirement*):** Petani dan penyuluh membutuhkan aplikasi yang dapat memindai buah kakao langsung lewat kamera maupun galeri foto, bekerja tanpa internet, menampilkan skor keyakinan & distribusi probabilitas 3 kelas, memberikan SOP penanganan praktis, menyimpan riwayat pemindaian, serta menyediakan ensiklopedia penyakit dan artikel budidaya.
3. **Analisis Kebutuhan Fungsional Sistem (SKPL Fungsional):**
   - **KF-01 (Autentikasi Lokal):** Registrasi akun baru (`registerUser`), masuk akun (`loginUser`), manajemen sesi otomatis (`app_session`), dan keluar akun (`clearActiveUser`) secara luring di SQLite.
   - **KF-02 (Dashboard Statistik Kebun):** Menampilkan sapaan waktu, informasi mikroklimat kebun, persentase kesehatan kebun (`healthyPercent`), jumlah buah sehat vs terinfeksi (*Black Pod Rot* & *Pod Borer*), serta kartu pemindaian terakhir (`latestScan`).
   - **KF-03 (Pemindaian Citra Kamera & Galeri):** Menangkap foto buah kakao menggunakan kamera belakang dengan *bounding guide overlay* & kontrol lampu kilat (*flash/torch*) (`expo-camera`), atau memilih foto dari galeri penyimpanan perangkat (`expo-image-picker`).
   - **KF-04 (Inferensi AI Lokal `yolov8s-cls`):** Melakukan pra-pemrosesan citra ke tensor $224 \times 224$ RGB dan mengeksekusi forward pass model `yolov8s-cls` secara *on-device* untuk menghasilkan status kelas tertinggi (*Top-1*), persentase keyakinan (*confidence*), waktu komputasi (ms), distribusi probabilitas 3 kelas (`blackPodRot`, `healthy`, `podBorer`), temuan visi komputer, dan rekomendasi SOP petani.
   - **KF-05 (Manajemen Riwayat Deteksi SQLite):** Menyimpan hasil pemindaian ke tabel `scans` (`addScanRecord`), menampilkan daftar riwayat terurut terbaru, memfilter riwayat berdasarkan kategori (`Semua`, `Sehat`, `Black Pod Rot`, `Pod Borer`), melihat detail modal riwayat, dan menghapus riwayat (`deleteScanRecord`).
   - **KF-06 (Ensiklopedia Penyakit Kakao):** Menampilkan katalog edukasi interaktif (*accordion*) untuk 3 kelas target (*Busuk Buah Hitam*, *Penggerek Buah Kakao*, *Buah Kakao Sehat*) lengkap dengan nama ilmiah, gejala lapangan, SOP pengendalian, dan pencegahan.
   - **KF-07 (Warta Pertanian / Berita):** Menyajikan artikel edukasi sanitasi kebun, informasi standar mutu biji kakao (SNI 01-2323-2008), dan inovasi teknologi AI pertanian.
   - **KF-08 (Profil & Informasi Spesifikasi Model):** Menampilkan profil petani, ringkasan statistik akun, pengaturan bahasa, modal spesifikasi teknis model `yolov8s-cls` (Akurasi 98,87%, latensi ~3,2 ms), dan modal informasi penelitian skripsi.
4. **Analisis Kebutuhan Non-Fungsional Sistem (SKPL Non-Fungsional):**
   - **KNF-01 (Ketersediaan Luring / *Offline-First Availability*):** 100% fitur autentikasi, inferensi AI, riwayat SQLite, ensiklopedia, dan berita wajib berjalan tanpa koneksi internet (*Airplane Mode ready*).
   - **KNF-02 (Performa & Ukuran Model):** Ukuran bobot model terkompresi ringan (~10,3 MB pada `best.pt` / Float16 binary) sehingga tidak membebani memori RAM perangkat Android kelas menengah ke bawah.
   - **KNF-03 (Kemudahan Penggunaan / *Usability*):** Antarmuka berbahasa Indonesia dengan kontras warna ergonomis (hijau emerald `#059669`, merah indikator infeksi `#dc2626`, oranye indikator PBK `#ea580c`) yang ramah bagi petani.
   - **KNF-04 (Kompatibilitas):** Kompatibel dengan sistem operasi Android minimal versi 8.0 (Oreo / API Level 26) ke atas.

##### 6. Tahap Perancangan Sistem
Mengikuti struktur nomor 6 di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L312-L446), namun disesuaikan sepenuhnya dengan arsitektur nyata **CocoaCare** (menggantikan *Firebase* pada contoh kopi menjadi **SQLite Lokal (`cocoa.db`) + On-Device YOLOv8s-cls Engine**):

###### A. Perancangan UML (*Unified Modeling Language*)
1. **Use Case Diagram (`Gambar 3.2 Use Case Diagram Pengguna`)**
   - **Aktor:** Pengguna (Petani Kakao / Penyuluh).
   - **Use Cases:**
     1. Melakukan Registrasi Akun Lokal
     2. Melakukan Login & Manajemen Sesi
     3. Melihat Dashboard & Statistik Kesehatan Kebun
     4. Memindai Buah Kakao (Kamera Real-Time / Galeri) $\xrightarrow{\text{<<include>>}}$ Menjalankan Inferensi Lokal `yolov8s-cls` $\xrightarrow{\text{<<include>>}}$ Menampilkan Modal Diagnosis, Distribusi Probabilitas 3 Kelas & SOP
     5. Menyimpan & Mengelola Riwayat Deteksi (Filter & Hapus di SQLite)
     6. Membaca Ensiklopedia Penyakit Kakao & SOP
     7. Membaca Warta Pertanian (Berita)
     8. Melihat Profil, Spesifikasi Model AI & Logout
2. **Activity Diagram** (Disajikan lengkap sesuai urutan di `contoh bab 3.md`):
   - **`Gambar 3.3 Activity Diagram Login`**: Pengguna membuka aplikasi $\to$ Sistem memeriksa sesi aktif di tabel `app_session` SQLite $\to$ Jika belum login, tampilkan halaman Login $\to$ Pengguna menginput `email` dan `password` $\to$ Sistem mengeksekusi query validasi `SELECT id, name, email FROM users WHERE email = ? AND password = ?` pada database lokal `cocoa.db` $\to$ Jika valid, simpan sesi ke `app_session` dan arahkan ke halaman utama (`/(tabs)`); jika tidak valid, tampilkan peringatan *"Email atau password salah!"*.
   - **`Gambar 3.4 Activity Diagram Registrasi`**: Pengguna membuka menu *Daftar Sekarang* $\to$ Mengisi `Nama Lengkap`, `Email`, dan `Password` $\to$ Sistem memvalidasi kelengkapan input $\to$ Sistem menyimpan data pengguna baru ke tabel `users` di SQLite (`INSERT INTO users`) dan mengaktifkan sesi di `app_session` $\to$ Tampilkan notifikasi *"Registrasi Berhasil!"* dan masuk ke Dashboard.
   - **`Gambar 3.5 Activity Diagram Pemindaian Buah Kakao`**: Pengguna membuka tab *Scan AI* $\to$ Sistem melakukan *preload* bobot model `yolov8s-cls` (`yolov8s_cls.bin`) ke memori RAM dan melakukan *Conv+BN fusion* 26 layer $\to$ Pengguna memilih sumber citra (Jepret Kamera `CameraView` dengan pembidik atau Pilih dari Galeri `ImagePicker`) $\to$ Sistem melakukan pra-pemrosesan (`preprocessImageToCHW224`: *center-crop*, *resize* $224 \times 224$, dekode JPEG, normalisasi RGB NCHW $[0, 1]$) $\to$ Sistem mengeksekusi *forward pass* 10 *stage* `yolov8s-cls` + *AdaptiveAvgPool2d* + *Linear* + *Softmax* $\to$ Sistem menampilkan Modal Hasil Diagnosis (Status kelas, Keyakinan Top-1 %, Waktu komputasi ms, Distribusi probabilitas 3 kelas, dan SOP rekomendasi) $\to$ Pengguna menekan *Simpan ke Riwayat* $\to$ Sistem menyimpan data ke tabel `scans` di SQLite (`cocoa.db`).
3. **Sequence Diagram** (Disajikan lengkap sesuai urutan di `contoh bab 3.md`):
   - **`Gambar 3.6 Sequence Diagram Login`**: Interaksi berurutan antara `Petani (User)` $\to$ `LoginScreen (UI)` $\to$ `DatabaseService (db.ts)` $\to$ `SQLite (cocoa.db: tabel users & app_session)`.
   - **`Gambar 3.7 Sequence Diagram Registrasi`**: Interaksi berurutan antara `Petani (User)` $\to$ `RegisterScreen (UI)` $\to$ `DatabaseService (db.ts)` $\to$ `SQLite (cocoa.db: tabel users & app_session)`.
   - **`Gambar 3.8 Sequence Diagram Pemindaian Buah Kakao`**: Interaksi berurutan antara `Petani (User)` $\to$ `ScanScreen (UI)` $\to$ `CameraView / ImagePicker` $\to$ `Yolov8Classifier (yolov8Classifier.ts)` (`preloadYoloModel()`, `preprocessImageToCHW224()`, `classifyCocoaImage()`) $\to$ `DatabaseService (db.ts: addScanRecord())` $\to$ `SQLite (cocoa.db: tabel scans)`.
4. **Class Diagram (`Gambar 3.9 Class Diagram`)**
   Merepresentasikan struktur kelas dan modul aktual pada `cocoa-detector`:
   - **`User` (Entity / Interface):** `+id: number`, `+name: string`, `+email: string`, `+password?: string`.
   - **`ScanRecord` (Entity / Interface):** `+id: number`, `+user_id: number`, `+status: CocoaClass`, `+confidence: number`, `+date_time: string`, `+image_uri: string | null`.
   - **`AppSession` (Entity):** `+id: number`, `+user_id: number`, `+login_at: string`.
   - **`GardenStats` (Value Object):** `+total: number`, `+healthy: number`, `+infected: number`, `+blackPodRot: number`, `+podBorer: number`, `+healthyPercent: number`, `+latestScan: ScanRecord | null`.
   - **`DatabaseService` (`database/db.ts`):** `+initDatabase()`, `+loginUser(email, password)`, `+registerUser(name, email, password)`, `+getActiveUser()`, `+setActiveUser(userId)`, `+clearActiveUser()`, `+addScanRecord(status, confidence, imageUri, userId)`, `+getScanHistory(userId)`, `+deleteScanRecord(id)`, `+getGardenStats(userId)`.
   - **`Yolov8Classifier` (`utils/yolov8Classifier.ts`):** `-cachedModel: LoadedYoloModel`, `-BLOCK_SPECS: [number, number][]`, `+preloadYoloModel()`, `-loadModelWeightsBinary()`, `-preprocessImageToCHW224(uri, w, h)`, `-conv1x1()`, `-conv3x3()`, `-c2f()`, `+classifyCocoaImage(uri, w, h): Promise<YoloPrediction>`.
   - **`YoloPrediction` (Value Object):** `+status: CocoaClass`, `+rawClass: string`, `+confidence: number`, `+probabilities: {blackPodRot, healthy, podBorer}`, `+inferenceTimeMs: number`, `+description: string`, `+sop: string[]`.

###### B. Perancangan Skema Basis Data Lokal (`Tabel 3.3.3`, `Tabel 3.3.4`, `Tabel 3.3.5`)
Merinci struktur tabel relasional SQLite (`cocoa.db`) dari [database/db.ts](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/cocoa-detector/database/db.ts#L44-L75):
1. **Tabel `users`:** `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`), `name` (`TEXT NOT NULL`), `email` (`TEXT UNIQUE NOT NULL`), `password` (`TEXT NOT NULL`).
2. **Tabel `scans`:** `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`), `user_id` (`INTEGER NOT NULL, FOREIGN KEY REFERENCES users(id)`), `status` (`TEXT NOT NULL`), `confidence` (`REAL NOT NULL`), `date_time` (`TEXT NOT NULL`), `image_uri` (`TEXT`).
3. **Tabel `app_session`:** `id` (`INTEGER PRIMARY KEY`), `user_id` (`INTEGER NOT NULL, FOREIGN KEY REFERENCES users(id)`), `login_at` (`TEXT NOT NULL`).

###### C. Perancangan Antarmuka Pengguna (UI/UX)
Menjelaskan prinsip desain *ease of use* di Figma dan rincian struktur visual dari **8 halaman utama aplikasi CocoaCare**:
1. Halaman Login (`app/(auth)/login.tsx`)
2. Halaman Registrasi Akun (`app/(auth)/register.tsx`)
3. Halaman Dashboard / Beranda Kebun (`app/(tabs)/index.tsx`)
4. Halaman Pemindai Kamera AI & Modal Hasil Diagnosis (`app/(tabs)/scan.tsx`)
5. Halaman Riwayat Deteksi & Modal Detail Riwayat (`app/(tabs)/riwayat.tsx`)
6. Halaman Ensiklopedia Penyakit Kakao (`app/(tabs)/ensiklopedia.tsx`)
7. Halaman Warta Pertanian / Berita (`app/(tabs)/berita.tsx`)
8. Halaman Profil Pengguna & Modal Spesifikasi Model AI (`app/(tabs)/profil.tsx`)

##### 7. Tahap Implementasi
Mengikuti struktur nomor 7 di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L447-L469), dibagi menjadi dua bagian utama:
1. **Pembangunan, Pelatihan, dan Optimasi Model `yolov8s-cls`:**
   - Implementasi pipeline pelatihan di Google Colab menggunakan GPU NVIDIA Tesla T4 (`dokumentasi_penelitian_colab.md` & `model/cel 1.md`–`cel 12.md`).
   - Pemanfaatan bobot pra-latih `yolov8s-cls.pt` (ImageNet) dengan *transfer learning* ke 3 kelas penyakit buah kakao selama 50 epoch (`batch=32`, `imgsz=224`, optimizer `AdamW`).
   - Proses ekstraksi, *layer fusion* (*Conv2D + BatchNorm2d* menjadi 26 blok konvolusi terfusi: $w_{\text{fused}} = w \cdot \frac{\gamma}{\sqrt{\sigma^2 + \epsilon}}$ dan $b_{\text{fused}} = \beta - \mu \cdot \frac{\gamma}{\sqrt{\sigma^2 + \epsilon}}$), serta kuantisasi bobot dari Float32 ke **IEEE 754 Float16** (`yolov8s_cls.bin` / `.tflite`) untuk memangkas ukuran file hingga 50% dan mempercepat eksekusi *on-device*.
2. **Pembangunan Aplikasi Mobile Android (`CocoaCare`):**
   - Implementasi menggunakan framework React Native 0.81.5 (Expo SDK 54) dengan bahasa TypeScript dan penataan gaya NativeWind v4 (TailwindCSS).
   - Pengembangan modul akuisisi citra (`expo-camera` & `expo-image-picker`), pra-pemrosesan citra $224 \times 224$ RGB (`expo-image-manipulator` & `jpeg-js`), mesin inferensi lokal `yolov8Classifier.ts` & `react-native-fast-tflite`, serta modul manajemen database luring `expo-sqlite` (`database/db.ts`).

##### 8. Tahap Pengujian
Mengikuti struktur nomor 8 di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L470-L488):
1. **Pengujian Model (*Model Evaluation*):** Evaluasi kinerja model `yolov8s-cls` (`best.pt`) pada data validasi (438 citra) dan data uji independen (441 citra) yang terpisah dari data latih menggunakan metrik *Accuracy*, *Precision*, *Recall*, *F1-Score*, dan *Confusion Matrix*.
2. **Pengujian Fungsional (*Black-Box Testing*):** Menyajikan **`Tabel 3.3.6 Rencana Pengujian Fungsional (Black-Box Testing)`** yang menguji 10 skenario fitur aplikasi **CocoaCare** (Login, Registrasi, Dashboard, Izin Kamera, Scan Kamera Real-Time, Scan via Galeri, Modal Hasil Diagnosis & SOP, Simpan/Filter/Hapus Riwayat SQLite, Ensiklopedia & Warta Pertanian, serta Pengujian Mode Luring / *Airplane Mode*) ([Supriyadi & Widiastuti, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Supriyadi%20&%20Widiastuti%20%282023%29.md)).
3. **Pengujian Kegunaan (*Usability Testing*):** Evaluasi kemudahan penggunaan antarmuka aplikasi oleh pengguna dengan acuan kerangka *System Usability Scale* (SUS) ([Susila & Arsa, 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Susila%20&%20Arsa%20%282023%29.md)).
4. **Pengujian Performa (*Performance Testing*):** Pengukuran waktu respons (*response time* / latensi inferensi dalam milidetik) pemrosesan citra $224 \times 224$ pada perangkat smartphone Android secara *on-device* ([Khan et al., 2023](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Khan%20et%20al.%20%282023%29.md); [Siahaan et al., 2024](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi/Siahaan%20et%20al.%20%282024%29.md)).

##### 9. Tahap Pemeliharaan Terbatas (*Prototype*)
Mengikuti struktur nomor 9 di [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L489-L499):
* Melakukan perbaikan minor berdasarkan temuan pengujian fungsional dan pengujian lapangan, penyempurnaan responsivitas UI/UX, optimasi pembacaan aset biner bobot model dengan 4 strategi *fallback* (`expo-asset`, `expo-file-system`, `fetch`, `XHR`), serta penyusunan dokumentasi teknis sistem secara menyeluruh untuk pengujian akademis sidang skripsi.

---

### 3.4 Jadwal Penelitian

Mengikuti format matriks 5 bulan (M1 s/d M9+) pada [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md#L500-L545):

**`Tabel 3.4.1 Jadwal Pelaksanaan Penelitian`**

| No | Tahapan Kegiatan | Bulan 1 (M1) | Bulan 1 (M2) | Bulan 2 (M3) | Bulan 2 (M4) | Bulan 3 (M5) | Bulan 3 (M6) | Bulan 4 (M7-8) | Bulan 5 (M9+) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Pengumpulan Data (Observasi, Studi Literatur 14 Jurnal, Dokumentasi Dataset Kaggle) | ✓ | ✓ | | | | | | |
| 2 | Analisis Kebutuhan Sistem (Fungsional, Non-Fungsional & SKPL) | | ✓ | ✓ | | | | | |
| 3 | Perancangan Sistem (UML, Skema SQLite `cocoa.db`, & UI/UX Figma) | | | ✓ | ✓ | | | | |
| 4 | Pra-pemrosesan Dataset & Pelatihan Model `yolov8s-cls` (*Transfer Learning* 50 Epoch) | | | | ✓ | ✓ | | | |
| 5 | Implementasi Aplikasi Mobile Android **CocoaCare** (React Native Expo & TypeScript) | | | | | ✓ | ✓ | | |
| 6 | Ekspor Bobot Terkuantisasi Float16/TFLite & Integrasi Inferensi Lokal + SQLite | | | | | | ✓ | | |
| 7 | Pengujian Sistem (Evaluasi Model, *Black-Box Testing*, *Usability*, & Performa *On-Device*) | | | | | | | ✓ | |
| 8 | Pemeliharaan Terbatas (*Prototype*) & Dokumentasi Teknis Akhir | | | | | | | ✓ | ✓ |
| 9 | Penyusunan Laporan Skripsi & Sidang Akhir | | | | | | | | ✓ |

---

## 4. Matriks Pemetaan Sitasi 14 Jurnal Referensi pada Bab III

Untuk menjamin konsistensi dengan Mendeley Cite dan matriks sintesis, berikut daftar 14 jurnal di [jurnal referensi](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi) beserta subbab pemanggilannya di Bab III:

| No | Jurnal Referensi (2023–2025) | Peran & Subbab Sitasi di Bab III |
| :---: | :--- | :--- |
| 1 | **Alvarado et al. (2025)** — *Agriculture (MDPI)* | `3.1.1 Observasi`, `3.1.2 Studi Literatur` (Tantangan deteksi penyakit kakao di lingkungan kebun terbuka & urgensi aplikasi mobile) |
| 2 | **Ariawan et al. (2025)** — *IJODAS* | `3.1.1 Observasi`, `3.1.2 Studi Literatur`, `3.3 (3. Preprocessing)` (Kemiripan gejala visual penyakit buah kakao & standarisasi *resize* citra $224 \times 224$ px) |
| 3 | **Ferraris et al. (2023)** — *Sensors (MDPI)* | `3.1.1 Observasi`, `3.1.2 Studi Literatur` (Dampak *Phytophthora* terhadap kerusakan buah kakao & pemanfaatan kamera ponsel petani) |
| 4 | **Gado & Primandari (2025)** — *Jurnal Teknologi Terpadu* | `3.1.2 Studi Literatur`, `3.3 (7. Implementasi)` (Penerapan *transfer learning* penyakit buah kakao pada aplikasi Android luring) |
| 5 | **Ghafar et al. (2024)** — *Pathogens (MDPI)* | `3.1.2 Studi Literatur`, `3.3 (4. Evaluasi Model)` (Konfigurasi pelatihan YOLOv8 50 epoch, optimizer AdamW, & evaluasi *confusion matrix*) |
| 6 | **Khan et al. (2023)** — *Frontiers in Plant Science* | `3.1.2 Studi Literatur`, `3.3 (7. Implementasi & 8. Pengujian)` (Keunggulan bobot ringan YOLOv8 & efisiensi waktu inferensi *on-device* di Android) |
| 7 | **Maylianti et al. (2025)** — *JAIC (SINTA)* | `3.1.1 Observasi`, `3.1.2 Studi Literatur`, `3.1.3 Dokumentasi`, `3.3 (2. Pengumpulan Dataset & 3. Preprocessing)` (Acuan komposisi dataset 4.390 citra buah kakao: 3.344 *healthy*, 943 *black pod rot*, 103 *pod borer*, serta normalisasi piksel $[0, 1]$) |
| 8 | **Natbais & Umbu (2023)** — *Teknotan (SINTA)* | `3.1.2 Studi Literatur`, `3.3 (7. Implementasi & 8. Pengujian)` (Integrasi model terlatih `.tflite` pada aplikasi Android untuk deteksi penyakit via kamera & galeri) |
| 9 | **Novanto et al. (2025)** — *JUTIF (SINTA)* | `3.1.1 Observasi`, `3.1.2 Studi Literatur`, `3.3 (2. Pengumpulan Dataset & 4. Evaluasi Model)` (Rasio pembagian data 80:10:10 pada klasifikasi 3 kelas penyakit buah kakao & metrik evaluasi *Accuracy, Precision, Recall, F1-Score*) |
| 10 | **Octavian et al. (2024)** — *Jurnal RESTI (SINTA)* | `3.1.2 Studi Literatur`, `3.3 (3. Preprocessing & 4. Evaluasi Model)` (Teknik augmentasi citra untuk menyeimbangkan distribusi fitur & evaluasi *F1-Score* multi-kelas) |
| 11 | **Siahaan et al. (2024)** — *Journal of Information Systems and Informatics* | `3.1.2 Studi Literatur`, `3.3 (7. Implementasi & 8. Pengujian)` (Penerapan YOLOv8 pada aplikasi mobile Android untuk deteksi tanaman secara *real-time* beserta fitur ensiklopedia) |
| 12 | **Supriyadi & Widiastuti (2023)** — *JATISI (SINTA)* | `3.1.2 Studi Literatur`, `3.3 (5. Analisis Kebutuhan, 6. Perancangan UML & SQLite, 8. Black-Box Testing)` (Acuan utama tahapan SDLC Waterfall, pemodelan *Use Case*, *Activity*, *Sequence*, & *Class Diagram*, basis data lokal SQLite, dan pengujian *Black-Box*) |
| 13 | **Susila & Arsa (2023)** — *Majalah Ilmiah UNIKOM (SINTA)* | `3.1.2 Studi Literatur`, `3.3 (6. Perancangan UI/UX & 8. Pengujian Usability)` (Acuan metodologi Waterfall, perancangan antarmuka ramah pengguna, dan evaluasi kegunaan sistem / *Usability Testing*) |
| 14 | **Terven et al. (2023)** — *MAKE (MDPI)* | `3.1.2 Studi Literatur`, `3.3 (4. Evaluasi Model & 7. Implementasi)` (Acuan arsitektur fundamental YOLOv8, *backbone* CSPDarknet53, modul C2f, aktivasi SiLU, dan *Classification Head*) |

---

## 5. Rencana Organisasi Berkas Naskah Bab III (`proposal/bab 3/`)

Agar modular dan selaras dengan struktur folder `proposal/bab 1/` dan `proposal/bab 2/`, penyusunan naskah Bab III di dalam direktori [d:\backup\proyek-kerja\proyek ku\skripsi\skripsi\proposal\bab 3](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/proposal/bab%203) dapat dibagi menjadi berkas-berkas berikut (atau digabung dalam satu berkas utuh `bab 3.md`):

1. `3.1 Metode Pengumpulan Data.md` (Memuat `3.1.1 Observasi`, `3.1.2 Studi Literatur`, `3.1.3 Dokumentasi`)
2. `3.2 Alat dan Bahan.md` (Memuat `3.2.1 Alat` [`Tabel 3.2.1 Hardware`, `Tabel 3.2.2 Software`] dan `3.2.2 Bahan` [`Tabel 3.2.3 Bahan Penelitian`])
3. `3.3 Tahapan Penelitian.md` (Memuat `Gambar 3.1 Alur Tahapan Penelitian` serta penjabaran lengkap Tahap 1 s/d Tahap 9 termasuk UML, Skema SQLite, UI/UX, dan Tabel *Black-Box Testing*)
4. `3.4 Jadwal Penelitian.md` (Memuat `Tabel 3.4.1 Jadwal Pelaksanaan Penelitian` beserta narasi penjelasannya)
5. `bab 3.md` (Naskah gabungan utuh BAB III METODOLOGI PENELITIAN siap tempel ke dokumen Word Skripsi & sinkronisasi Mendeley Cite)

---

## 6. Checklist Kriteria Penerimaan (Acceptance Criteria) Penyusunan Bab III

- [ ] **Format & Urutan Subbab** identik 100% dengan [contoh bab 3.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/contoh%20penulisan/contoh%20bab%203.md) (`3.1`, `3.1.1`, `3.1.2`, `3.1.3`, `3.2`, `3.2.1`, `3.2.2`, `3.3` [Tahap 1–9], `3.4`).
- [ ] **Angka Dataset Akurat:** Total **4.390 citra** (`healthy`: 3.344, `black_pod_rot`: 943, `pod_borer`: 103) dengan partisi **3.511 Train (80%)**, **438 Val (10%)**, dan **441 Test (10%)** sesuai output Google Colab [cel 8.md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%208.md) & [cel 10 .md](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/model/cel%2010%20.md).
- [ ] **Spesifikasi Arsitektur Model Akurat:** `yolov8s-cls` (56 layer $\to$ 30 layer *fused*, 5.084.579 parameter $\to$ 5.079.043 parameter *fused*, 26 blok *Conv2D+BatchNorm2d*, *Linear Head* $1280 \to 3$, input $224 \times 224$ RGB, 50 epoch, batch size 32, optimizer AdamW).
- [ ] **Arsitektur Aplikasi Akurat:** Aplikasi Android **CocoaCare** berbasis React Native 0.81.5 (Expo SDK 54, TypeScript, NativeWind v4), penyimpanan lokal **SQLite (`cocoa.db`: tabel `users`, `scans`, `app_session`)** — tanpa kesalahan penyebutan Firebase/Cloud DB.
- [ ] **Sitasi 100% Valid:** Hanya menggunakan 14 jurnal terkurasi (2023–2025) dari folder [jurnal referensi](file:///d:/backup/proyek-kerja/proyek%20ku/skripsi/skripsi/jurnal%20referensi).
