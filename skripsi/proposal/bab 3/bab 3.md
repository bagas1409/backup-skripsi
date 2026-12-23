# BAB III METODOLOGI PENELITIAN

## 3.1 Metode Pengumpulan Data

Tahap pengumpulan data bertujuan menghimpun informasi primer maupun sekunder yang dibutuhkan untuk melatih model klasifikasi serta merancang aplikasi Android **CocoaCare**. Pekerjaan ini memadukan eksperimen pelatihan jaringan saraf tiruan dengan rekayasa perangkat lunak model Waterfall.

Agar kebutuhan data di kedua sisi tersebut terpenuhi, pengumpulan data dijalankan melalui tiga teknik yang saling melengkapi, yakni observasi, studi literatur, dan dokumentasi. Masing-masing teknik menghasilkan jenis data berbeda yang langsung dipakai pada tahap analisis serta pemodelan berikutnya.

### 3.1.1 Observasi

Observasi dilakukan sebagai pengumpulan data primer untuk memotret masalah nyata pada pemeriksaan kesehatan buah kakao di perkebunan rakyat. Pengamatan tidak ditujukan untuk memotret ribuan sampel latih secara mandiri, melainkan memetakan alur kerja petani saat mengenali gejala penyakit buah serta melihat kesiapan jaringan komunikasi di area kebun.

Fokus pengamatan pertama diarahkan pada cara petani membedakan buah sehat, buah terserang Busuk Buah Hitam, dan buah yang diserang Penggerek Buah Kakao (PBK) sebagaimana ciri visualnya telah diuraikan pada Subbab 2.2.4. Di lapangan, pemeriksaan kasat mata sering terkecoh saat bercak awal baru muncul di pangkal atau ujung buah (Ariawan et al., 2025; Novanto et al., 2025). Petani juga jarang mendapat pendampingan langsung karena keterbatasan jumlah penyuluh lapangan serta biaya konsultasi yang cukup memberatkan (Maylianti et al., 2025).

Fokus pengamatan kedua menyasar kondisi sinyal seluler di lokasi kebun kakao rakyat yang umumnya berada di pedesaan berbukit. Sebagian besar petak kebun ternyata berada di titik lemah sinyal bahkan tanpa jaringan internet sama sekali. Temuan lapangan ini menghasilkan luaran berupa syarat utama perancangan aplikasi, yakni seluruh proses pemindaian kamera, klasifikasi penyakit, hingga penyimpanan riwayat wajib berjalan penuh secara luring di ponsel Android.

### 3.1.2 Studi Literatur

Studi literatur digunakan untuk mengumpulkan data sekunder berupa landasan teori, acuan parameter pelatihan, serta pembanding metode dari publikasi ilmiah terbaru. Penelusuran pustaka dilakukan melalui basis data Google Scholar, IEEE Xplore, ScienceDirect, dan jurnal nasional terindeks SINTA dengan membatasi rujukan pada 14 artikel jurnal terbitan 2023 hingga 2025.

Kelompok pustaka pertama yang dikaji membahas dampak kerugian panen akibat *Phytophthora palmivora* serta *Conopomorpha cramerella*, sekaligus membandingkan berbagai model CNN yang pernah diuji pada citra buah kakao seperti DenseNet-121, MobileNetV2, Inception-ResNet, EfficientNet-B0, ResNet-50, dan NASNet-Mobile (Alvarado et al., 2025; Ariawan et al., 2025; Ferraris et al., 2023; Gado & Primandari, 2025; Maylianti et al., 2025; Novanto et al., 2025). Dari telaah ini diperoleh acuan ukuran masukan citra 224×224 piksel, rentang normalisasi piksel [0, 1], serta perlunya augmentasi untuk meredam ketimpangan jumlah foto antarkelas (Octavian et al., 2024).

Kelompok pustaka kedua menelaah struktur jaringan YOLOv8 khususnya varian klasifikasi `yolov8s-cls` berblok C2f beserta teknik ekspor model ke TensorFlow Lite agar ringan dijalankan pada ponsel Android (Ghafar et al., 2024; Khan et al., 2023; Natbais & Umbu, 2023; Siahaan et al., 2024; Terven et al., 2023). Adapun kelompok pustaka ketiga dipakai sebagai pedoman penyusunan tahapan Waterfall, diagram UML, penyimpanan lokal SQLite, pengujian fungsional *Black-Box*, serta penilaian kebergunaan memakai *System Usability Scale* (SUS) (Supriyadi & Widiastuti, 2023; Susila & Arsa, 2023).

### 3.1.3 Dokumentasi

Metode dokumentasi dijalankan untuk mengarsipkan bahan data sekunder berbentuk berkas digital, catatan spesifikasi perangkat, panduan resmi pustaka pemrograman, serta rekaman log eksperimen. Bahan utama yang dihimpun lewat teknik ini adalah dataset publik *Cacao Diseases* dari repositori Kaggle (`zaldyjr/cacao-diseases`) yang berisi 4.390 foto buah kakao berukuran asli 1080×1080 piksel dari perkebunan Davao City.

Selain berkas foto, peneliti mendokumentasikan rincian perangkat keras pelatihan di Google Colaboratory (GPU NVIDIA Tesla T4), spesifikasi ponsel Android uji, serta dokumentasi teknis resmi Ultralytics YOLOv8, PyTorch, TensorFlow Lite, React Native Expo SDK 54, `react-native-fast-tflite`, dan `expo-sqlite`. Seluruh keluaran latihan model selama 50 *epoch* seperti berkas bobot `best.pt`, grafik penurunan *loss*, matriks evaluasi, berkas biner Float16, hingga lembar hasil uji aplikasi ikut diarsipkan sebagai bahan verifikasi penelitian.

## 3.2 Alat dan Bahan

Pelaksanaan eksperimen pelatihan model dan pembangunan aplikasi Android membutuhkan dukungan perangkat keras, perangkat lunak, serta bahan data yang jelas fungsinya. Sesuai pedoman metodologi penelitian, setiap instrumen di bawah ini dijabarkan spesifikasi teknisnya beserta keterkaitannya terhadap pengolahan data penelitian.

### 3.2.1 Alat

Perangkat keras yang dipakai terbagi menjadi komputer pengembang lokal, peladen GPU awan untuk melatih jaringan `yolov8s-cls`, ponsel fisik Android untuk menguji inferensi luring, serta sambungan internet pada tahap pra-pengembangan. Rincian spesifikasi dan perannya terhadap data disajikan pada Tabel III.1.

**Tabel III.1 Spesifikasi Perangkat Keras Penelitian**

| No | Perangkat Keras | Spesifikasi Teknis | Fungsi dan Kaitan dengan Pengolahan Data |
| --- | --- | --- | --- |
| 1 | Laptop / PC Pengembang | Prosesor AMD Ryzen 7 / Intel Core i5-i7, RAM 16 GB DDR4, SSD NVMe 512 GB, Layar FHD 15,6 inci | Menjalankan penulisan kode TypeScript React Native, perancangan layar di Figma, kompilasi proyek Expo Android, dan pengelolaan berkas dataset lokal. |
| 2 | Server GPU Awan (Google Colaboratory) | GPU NVIDIA Tesla T4 (VRAM 15.360 MiB), CUDA v12.8, CPU Intel Xeon 2 vCPU, RAM Sistem 12,7 GB, Disk 112,6 GB | Mempercepat pelatihan *transfer learning* `yolov8s-cls` pada 4.390 foto ukuran 224×224 piksel selama 50 *epoch* serta mengekspor bobot terbaik ke format biner Float16. |
| 3 | Ponsel Pintar Android Uji | Android 12+ (API Level 31+), Chipset Snapdragon Octa-Core ARM64, RAM 6 GB, Memori 128 GB, Kamera 48 MP + LED Flash | Memasang paket APK **CocoaCare**, memotret objek buah kakao, menjalankan inferensi lokal tanpa sinyal, mengukur waktu hitung (ms), dan menguji baca-tulis SQLite. |
| 4 | Perangkat Jaringan Internet | Koneksi WiFi / Seluler stabil ≥ 20 Mbps | Dipakai khusus sewaktu mengunduh dataset Kaggle, memasang paket `npm`, dan menjalankan sesi Colab. Aplikasi akhir berjalan 100% tanpa internet. |

Di sisi perangkat lunak, penelitian ini memadukan kakas sains data berbasis Python di lingkungan awan dengan kakas pengembangan aplikasi seluler lintas-platform berbasis TypeScript. Daftar perangkat lunak beserta fungsinya terhadap alur data dirangkum pada Tabel III.2.

**Tabel III.2 Spesifikasi Perangkat Lunak Penelitian**

| No | Perangkat Lunak / Pustaka | Versi | Fungsi dalam Pengolahan Data dan Sistem |
| --- | --- | --- | --- |
| 1 | Visual Studio Code | v1.95+ | Editor utama penulisan kode aplikasi React Native, logika pengolah piksel citra, dan modul kueri SQLite. |
| 2 | Android Studio & SDK | 2024.x (Koala+) | Menyediakan Android SDK, NDK, dan Gradle untuk membangun paket aplikasi Android (`.apk`) siap pasang. |
| 3 | Python & Google Colab | Python v3.12 | Lingkungan eksekusi skrip unduh dataset via `kagglehub`, pembagian partisi 80:10:10, dan pelatihan model di GPU. |
| 4 | Ultralytics YOLOv8 & PyTorch | v8.4.121 / PyTorch v2.11+cu128 | Memuat arsitektur `yolov8s-cls.pt`, menjalankan latihan 50 *epoch*, menghitung metrik uji, dan menghasilkan `best.pt`. |
| 5 | Pustaka Konversi & Inferensi Tepi | TFLite / Float16 Exporter & `react-native-fast-tflite` v3.0.1 | Menggabungkan lapisan konvolusi-*batchnorm*, meringkas bobot ke Float16 (`yolov8s_cls.bin` / `.tflite`), dan mengeksekusi inferensi lokal di ponsel. |
| 6 | Node.js, React Native & Expo | Node v20 LTS, RN v0.81.5, Expo SDK 54, `expo-router` v6.0.24 | Kerangka kerja utama aplikasi Android **CocoaCare** dengan navigasi antartab berbasis berkas. |
| 7 | TypeScript & NativeWind | TS v5.9.2, NativeWind v4.2.6 (Tailwind v3.4.19) | Menjaga keamanan tipe data larik tensor maupun kueri tabel, serta menata tampilan antarmuka responsif. |
| 8 | Modul Kamera & Manipulasi Citra | `expo-camera`, `expo-image-picker`, `expo-image-manipulator`, `jpeg-js` | Menangkap foto buah kakao dari kamera atau galeri, memotong rasio 1:1, mengubah ukuran ke 224×224 piksel, dan mengurai kanal RGB. |
| 9 | SQLite Lokal (`expo-sqlite`) | v16.0.10 | Mengelola basis data lokal `cocoa.db` di memori ponsel untuk tabel akun, sesi masuk, dan riwayat pindai luring. |
| 10 | Figma, Git/GitHub, Word & Mendeley | Versi Desktop / Web | Merancang prototipe layar UI/UX, mencatat versi kode sumber, serta menyusun naskah dan sitasi ilmiah. |

### 3.2.2 Bahan

Bahan penelitian mencakup kumpulan data citra, bobot awal jaringan, label kelas, pedoman perawatan kebun, serta pustaka rujukan yang diolah selama penelitian berlangsung. Rincian kelima bahan tersebut tercantum pada Tabel III.3.

**Tabel III.3 Bahan Penelitian**

| No | Bahan Penelitian | Sumber / Spesifikasi | Peran dalam Penelitian |
| --- | --- | --- | --- |
| 1 | Dataset Citra Buah Kakao | Kaggle (`zaldyjr/cacao-diseases`), Davao City, 4.390 foto JPG/PNG ukuran 1080×1080 piksel | Bahan utama pelatihan (80%), validasi (10%), dan pengujian (10%) model pada tiga kelas kondisi buah kakao. |
| 2 | Bobot Pra-Latih `yolov8s-cls.pt` | Rilis resmi Ultralytics (dilatih pada ImageNet-1k, 56 lapisan, 5.084.579 parameter) | Titik awal *transfer learning* (156 dari 158 blok parameter disalin) agar ekstraksi ciri visual cepat konvergen. |
| 3 | Label Kelas Target | Tiga label direktori: `healthy`, `black_pod_rot`, dan `pod_borer` | Acuan kebenaran dasar (*ground truth*) sewaktu menghitung fungsi kerugian dan menyusun *confusion matrix*. |
| 4 | SOP Penanganan Penyakit Kakao | Pedoman teknis sanitasi dan pengendalian hama-penyakit tanaman kakao | Materi informasi gejala serta saran tindakan perawatan yang ditampilkan pada kartu hasil pindai dan menu Ensiklopedia. |
| 5 | Artikel Jurnal Referensi | 14 paper nasional (SINTA) dan internasional (Scopus) terbitan 2023–2025 | Dasar rujukan pemilihan metode, ukuran pra-pemrosesan citra, perancangan sistem, dan skema evaluasi. |

## 3.3 Tahapan Penelitian

Pelaksanaan penelitian ini disusun ke dalam sembilan tahapan berurutan yang memadukan alur eksperimen *deep learning* dengan siklus pengembangan perangkat lunak Waterfall. Setiap tahapan memiliki masukan data, proses pengolahan, serta rencana luaran yang jelas sebelum melangkah ke tahapan berikutnya. Urutan keseluruhan tahapan tersebut digambarkan pada Gambar 3.1.

```mermaid
flowchart TD
    A["1. Identifikasi Masalah"] --> B["2. Pengumpulan & Pembagian Dataset Kaggle (4.390 Citra, 80:10:10)"]
    B --> C["3. Pra-pemrosesan Citra (Center-Crop, Resize 224x224, Normalisasi 0-1, Augmentasi)"]
    C --> D["4. Pelatihan & Evaluasi Model YOLOv8s-cls (Transfer Learning 50 Epoch, AdamW)"]
    D --> E["5. Analisis Kebutuhan Sistem Waterfall (Fungsional, Non-Fungsional, SKPL)"]
    E --> F["6. Perancangan Sistem (Diagram UML, Skema SQLite cocoa.db, UI/UX Figma)"]
    F --> G["7. Implementasi Sistem (Kuantisasi Float16/TFLite & Aplikasi Android React Native Expo)"]
    G --> H["8. Pengujian & Verifikasi (441 Data Uji, Black-Box 10 Skenario, Latensi, SUS)"]
    H --> I["9. Pemeliharaan Terbatas Prototipe & Dokumentasi Akhir"]
```

*Gambar 3.1 Diagram Alir Tahapan Penelitian*

#### 1. Identifikasi Masalah

Tahap pembuka ini merumuskan akar persoalan yang dihadapi petani kakao rakyat berdasarkan temuan observasi dan kajian pustaka. Dua kendala utama yang ditetapkan adalah tingginya risiko salah kenali gejala awal *Black Pod Rot* maupun *Pod Borer* lewat pengamatan mata biasa, serta ketiadaan sinyal internet di banyak lokasi kebun yang membuat aplikasi berbasis server awan gagal dipakai. Rencana luaran dari tahap ini berupa rumusan masalah operasional beserta penetapan solusi aplikasi Android **CocoaCare** berbasis model klasifikasi luring `yolov8s-cls`.

#### 2. Pengumpulan dan Pembagian Dataset

Sesudah sasaran kelas ditetapkan, peneliti mengunduh dataset publik *Cacao Diseases* (`zaldyjr/cacao-diseases`) dari Kaggle sebanyak 4.390 citra buah kakao beresolusi 1080×1080 piksel. Seluruh berkas foto diperiksa kelengkapan pembacaannya lalu dikelompokkan ke dalam tiga kelas kondisi buah sebagaimana dirinci pada Tabel III.4.

**Tabel III.4 Rincian Komposisi Kelas Dataset Buah Kakao**

| No | Kelas Kondisi Buah | Nama Folder Label | Jumlah Citra | Sumber Repositori |
| --- | --- | --- | --- | --- |
| 1 | Buah Kakao Sehat (*Healthy*) | `healthy` | 3.344 | Kaggle (`zaldyjr/cacao-diseases`) |
| 2 | Busuk Buah Hitam (*Black Pod Rot*) | `black_pod_rot` | 943 | Kaggle (`zaldyjr/cacao-diseases`) |
| 3 | Penggerek Buah Kakao (*Pod Borer*) | `pod_borer` | 103 | Kaggle (`zaldyjr/cacao-diseases`) |
| Total | Tiga Kelas Klasifikasi | - | 4.390 | Resolusi asli 1080×1080 piksel |

Kumpulan 4.390 citra tersebut selanjutnya diacak secara bertingkat per kelas (*stratified shuffle*) lalu dibagi ke tiga folder terpisah memakai rasio 80% data latih, 10% data validasi, dan 10% data uji (Novanto et al., 2025). Pemisahan sejak awal ini mencegah kebocoran data uji ke dalam proses pelatihan. Rencana luaran tahap ini adalah struktur direktori dataset terpartisi dengan sebaran jumlah berkas persis seperti Tabel III.5.

**Tabel III.5 Distribusi Partisi Dataset Buah Kakao (80:10:10)**

| No | Kelas Kondisi Buah | Data Latih (80%) | Data Validasi (10%) | Data Uji (10%) | Total |
| --- | --- | --- | --- | --- | --- |
| 1 | Buah Sehat (`healthy`) | 2.675 | 334 | 335 | 3.344 |
| 2 | Busuk Buah Hitam (`black_pod_rot`) | 754 | 94 | 95 | 943 |
| 3 | Penggerek Buah Kakao (`pod_borer`) | 82 | 10 | 11 | 103 |
| Total | Seluruh Kelas | 3.511 | 438 | 441 | 4.390 |

#### 3. Pra-pemrosesan Data Citra

Sebelum diumpankan ke jaringan `yolov8s-cls`, seluruh foto melewati penyeragaman format baik pada pipa pelatihan di Google Colab maupun pada pipa inferensi ponsel (`yolov8Classifier.ts`). Setiap citra dipotong simetris di bagian tengah berasio 1:1 (*center-crop*) lalu diperkecil dari 1080×1080 piksel menjadi 224×224 piksel (Ariawan et al., 2025). Berkas JPEG kemudian diurai menjadi larik warna RGB, disusun ulang urutannya dari `NHWC` (224×224×3) ke format tensor `NCHW` (1×3×224×224), lalu setiap nilai pikselnya dibagi 255,0 sehingga berada di rentang pecahan `[0,0, 1,0]` (Maylianti et al., 2025).

Khusus pada kelompok data latih (3.511 foto), diterapkan pula augmentasi otomatis di setiap *epoch* untuk meredam ketimpangan sampel kelas `pod_borer` yang hanya berjumlah 82 foto latih (Octavian et al., 2024). Parameter augmentasi yang diaktifkan mengikuti konfigurasi pelatih Ultralytics, meliputi `randaugment`, balik mendatar (`fliplr=0,5`), penghapusan bidang acak (`erasing=0,4`), penggeseran (`translate=0,1`), penskalaan (`scale=0,5`), serta variasi warna HSV (`hsv_h=0,015`, `hsv_s=0,7`, `hsv_v=0,4`). Rencana luaran tahap ini adalah pipa masukan tensor 224×224 piksel yang siap dilatih tanpa bias urutan maupun ukuran.

#### 4. Pelatihan dan Evaluasi Model Klasifikasi

Tahap keempat menjalankan eksperimen pelatihan *transfer learning* menggunakan bobot awal `yolov8s-cls.pt`. Lapisan keluaran aslinya yang berjumlah 1.000 kelas ImageNet disesuaikan menjadi tiga kelas target (`nc=3`), menghasilkan susunan 56 lapisan dengan 5.084.579 parameter latih. Pelatihan dijalankan di GPU NVIDIA Tesla T4 selama 50 *epoch* penuh memakai ukuran *batch* 32 citra, fungsi kerugian *Categorical Cross-Entropy*, serta pengoptimal `AdamW` otomatis (`lr0=0,001429`, `momentum=0,9`, `weight_decay=0,0005`, dan pemanasan awal 3 *epoch*) (Ghafar et al., 2024; Terven et al., 2023).

Setiap kali satu *epoch* selesai, jaringan diuji pada 438 foto validasi untuk menyimpan titik bobot terbaik (`best.pt`). Sesudah seluruh putaran tuntas, bobot `best.pt` diuji secara objektif menggunakan 441 foto data uji yang sama sekali belum pernah dipakai berlatih. Ketepatan model dihitung melalui tabel *confusion matrix* ukuran 3×3 beserta nilai *Accuracy*, *Precision*, *Recall*, dan *F1-Score* sesuai persamaan pada Subbab 2.2.8. Rencana luaran tahap ini adalah berkas bobot terlatih `best.pt`, grafik riwayat *loss*, serta tabel capaian metrik evaluasi model.

#### 5. Tahap Analisis Kebutuhan Sistem

Memasuki siklus rekayasa perangkat lunak Waterfall, peneliti menyusun daftar kebutuhan perangkat lunak agar model yang sudah dilatih dapat dipakai dengan mudah oleh petani maupun penyuluh lapangan (Supriyadi & Widiastuti, 2023). Pengguna membutuhkan aplikasi yang sanggup memotret buah kakao atau mengambil foto galeri, menjalankan tebakan penyakit tanpa sinyal, menampilkan rincian peluang tiga kelas beserta saran perawatan SOP, mencatat riwayat hasil cek, serta memuat bacaan edukasi penyakit kakao. Seluruh kebutuhan fungsional tersebut dipetakan ke dalam delapan kode spesifikasi pada Tabel III.6.

**Tabel III.6 Spesifikasi Kebutuhan Fungsional Aplikasi CocoaCare**

| Kode | Fitur Sistem | Deskripsi Fungsional |
| --- | --- | --- |
| KF-01 | Autentikasi Pengguna Lokal | Menyediakan pendaftaran akun baru, masuk akun, penyimpanan sesi otomatis (`app_session`), dan keluar akun secara luring di SQLite. |
| KF-02 | Beranda Statistik Kebun | Menampilkan ringkasan jumlah pemindaian, persentase buah sehat, hitungan buah terinfeksi, serta kartu pemindaian terakhir. |
| KF-03 | Akuisisi Citra Kamera & Galeri | Menangkap foto buah memakai kamera belakang berbingkai bantu dan tombol lampu kilat, atau mengambil foto dari galeri ponsel. |
| KF-04 | Inferensi Lokal `yolov8s-cls` | Mengubah foto ke tensor 224×224 RGB, menjalankan model di memori ponsel, lalu menampilkan kelas tertinggi, skor keyakinan, waktu hitung (ms), sebaran peluang tiga kelas, dan saran SOP. |
| KF-05 | Manajemen Riwayat SQLite | Menyimpan hasil pindai ke tabel `scans`, memfilter daftar riwayat per jenis kondisi buah, menampilkan detail riwayat, dan menghapus data. |
| KF-06 | Ensiklopedia Penyakit Kakao | Menyajikan katalog interaktif tiga kondisi buah kakao lengkap dengan nama ilmiah patogen, ciri serangan, dan langkah pengendalian. |
| KF-07 | Warta Pertanian | Menampilkan artikel praktis seputar sanitasi kebun kakao, standar mutu biji kering (SNI 01-2323-2008), dan penerapan teknologi kebun. |
| KF-08 | Profil & Info Model AI | Menampilkan profil pengguna, ringkasan aktivitas akun, rincian spesifikasi teknis model `yolov8s-cls`, serta informasi penelitian. |

Di samping fungsi-fungsi di atas, ditetapkan pula empat syarat non-fungsional. Pertama, seluruh fitur wajib berjalan 100% tanpa sambungan internet (*airplane mode*). Kedua, berkas bobot model yang dibundel ke aplikasi harus berukuran ringkas (sekitar 10 MB dalam format Float16) agar ringan di RAM ponsel kelas menengah. Ketiga, antarmuka memakai bahasa Indonesia dengan pembeda warna status yang tegas (hijau sehat, merah busuk buah, dan oranye PBK). Keempat, aplikasi mendukung sistem operasi Android minimal versi 8.0 (API Level 26) ke atas. Rencana luaran tahap ini adalah dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL).

#### 6. Tahap Perancangan Sistem

Berdasarkan dokumen SKPL, peneliti menyusun cetak biru sistem yang mencakup pemodelan visual UML, perancangan skema tabel basis data lokal SQLite (`cocoa.db`), serta perancangan tampilan antarmuka aplikasi di Figma (Supriyadi & Widiastuti, 2023; Susila & Arsa, 2023).

Pemodelan perilaku sistem diawali dengan *Use Case Diagram* pada Gambar 3.2 yang menghubungkan aktor Pengguna (petani atau penyuluh) terhadap delapan layanan utama aplikasi, di mana aksi memindai buah kakao secara otomatis menyertakan (*include*) proses inferensi lokal `yolov8s-cls` dan penayangan kartu hasil diagnosis beserta SOP perawatan.

> **[Gambar 3.2 Use Case Diagram Sistem CocoaCare]**

Alur langkah tiap fitur inti selanjutnya dijabarkan melalui tiga *Activity Diagram*. Gambar 3.3 memetakan alur masuk akun (*login*), dimulai saat aplikasi mengecek sesi aktif di tabel `app_session`, memvalidasi masukan pos-el dan kata sandi ke tabel `users` pada `cocoa.db`, hingga mengarahkan pengguna ke halaman beranda atau menampilkan peringatan jika data tidak cocok. Gambar 3.4 menggambarkan alur pendaftaran akun baru sejak pengisian nama, pos-el, dan kata sandi hingga penyimpanan baris baru ke tabel `users`.

> **[Gambar 3.3 Activity Diagram Login Pengguna]**

> **[Gambar 3.4 Activity Diagram Registrasi Akun]**

Adapun alur kerja utama pemindaian penyakit buah kakao disajikan pada Gambar 3.5. Begitu pengguna membuka tab kamera pindai, sistem memuat berkas bobot biner ke memori RAM. Setelah pengguna menjepret foto kamera atau memilih berkas galeri, aplikasi memotong dan mengecilkan gambar ke 224×224 piksel, mengeksekusi perhitungan jaringan konvolusi hingga lapisan Softmax, menampilkan jendela hasil diagnosis beserta rekomendasi SOP, lalu menyimpan catatan pindai ke tabel `scans` saat pengguna menekan tombol simpan.

> **[Gambar 3.5 Activity Diagram Pemindaian Buah Kakao]**

Urutan pertukaran pesan antarkomponen kode dalam garis waktu digambarkan melalui tiga *Sequence Diagram*. Gambar 3.6 dan Gambar 3.7 memperlihatkan urutan pemanggilan fungsi antara layar `LoginScreen` maupun `RegisterScreen`, modul `DatabaseService` (`db.ts`), serta berkas SQLite `cocoa.db`. Sementara itu, Gambar 3.8 merinci urutan pesan sewaktu `ScanScreen` memanggil komponen kamera/galeri, meneruskan URI gambar ke `Yolov8Classifier` (`preloadYoloModel`, `preprocessImageToCHW224`, dan `classifyCocoaImage`), hingga memanggil `addScanRecord` ke tabel `scans`.

> **[Gambar 3.6 Sequence Diagram Login]**

> **[Gambar 3.7 Sequence Diagram Registrasi]**

> **[Gambar 3.8 Sequence Diagram Pemindaian Buah Kakao]**

Struktur statis antarkelas program dan entitas data dirangkum ke dalam *Class Diagram* pada Gambar 3.9. Rancangan kelas ini terdiri atas entitas data `User`, `ScanRecord`, `AppSession`, objek nilai `GardenStats` serta `YoloPrediction`, layanan basis data `DatabaseService` yang membungkus operasi CRUD SQLite, dan kelas `Yolov8Classifier` yang menangani pemuatan bobot beserta inferensi citra.

> **[Gambar 3.9 Class Diagram Sistem CocoaCare]**

Untuk mendukung penyimpanan luring sepenuhnya tanpa peladen eksternal, basis data lokal `cocoa.db` dirancang memakai mesin SQLite dengan tiga tabel berelasi, yakni tabel `users`, tabel `scans`, dan tabel `app_session`. Struktur kolom, tipe data, dan keterangan kunci pada masing-masing tabel dirinci pada Tabel III.7, Tabel III.8, dan Tabel III.9.

**Tabel III.7 Struktur Tabel users pada SQLite (cocoa.db)**

| Nama Kolom | Tipe Data | Keterangan / Batasan Kunci |
| --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT`, penanda unik akun pengguna. |
| `name` | `TEXT` | `NOT NULL`, nama lengkap petani atau pengguna aplikasi. |
| `email` | `TEXT` | `UNIQUE NOT NULL`, alamat pos-el untuk masuk akun lokal. |
| `password` | `TEXT` | `NOT NULL`, kata sandi akun pengguna di perangkat. |

**Tabel III.8 Struktur Tabel scans pada SQLite (cocoa.db)**

| Nama Kolom | Tipe Data | Keterangan / Batasan Kunci |
| --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT`, nomor urut catatan pemindaian. |
| `user_id` | `INTEGER` | `NOT NULL`, kunci tamu (`FOREIGN KEY`) merujuk ke `users(id)`. |
| `status` | `TEXT` | `NOT NULL`, label hasil klasifikasi (`Sehat`, `Black Pod Rot`, `Pod Borer`). |
| `confidence` | `REAL` | `NOT NULL`, persentase keyakinan prediksi tertinggi (0–100). |
| `date_time` | `TEXT` | `NOT NULL`, stempel tanggal dan jam pemindaian dilakukan. |
| `image_uri` | `TEXT` | Jalur lokasi berkas foto buah kakao di penyimpanan internal ponsel. |

**Tabel III.9 Struktur Tabel app_session pada SQLite (cocoa.db)**

| Nama Kolom | Tipe Data | Keterangan / Batasan Kunci |
| --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY`, baris tunggal penanda sesi aktif aplikasi. |
| `user_id` | `INTEGER` | `NOT NULL`, kunci tamu merujuk ke `users(id)` yang sedang masuk. |
| `login_at` | `TEXT` | `NOT NULL`, catatan waktu terakhir pengguna berhasil masuk. |

Pada aspek tampilan visual, antarmuka aplikasi dirancang di Figma dalam delapan layar utama yang disusun sesederhana mungkin bagi petani: layar Masuk Akun (`login.tsx`), Daftar Akun (`register.tsx`), Beranda Kebun (`index.tsx`), Kamera Pindai AI beserta jendela hasil diagnosis (`scan.tsx`), Riwayat Deteksi (`riwayat.tsx`), Ensiklopedia Penyakit (`ensiklopedia.tsx`), Warta Pertanian (`berita.tsx`), serta Profil Pengguna (`profil.tsx`). Rencana luaran keseluruhan tahap perancangan ini adalah dokumen rancangan UML, skema SQLite, dan prototipe layar Figma siap kode.

#### 7. Tahap Implementasi Sistem

Tahap implementasi menerjemahkan seluruh rancangan menjadi model terkompresi dan kode aplikasi Android yang berjalan nyata. Pengerjaannya dibagi ke dalam dua bagian yang saling terhubung.

Bagian pertama adalah optimasi serta ekspor bobot model `yolov8s-cls` hasil pelatihan Google Colab. Agar perhitungan di ponsel berjalan ringan tanpa menguras memori, ke-26 pasangan lapisan konvolusi dan *batch normalization* pada bobot `best.pt` digabung (*layer fusion*) lebih dulu sehingga jumlah lapisan aktif menyusut dari 56 menjadi 30 lapisan terfusi (5.079.043 parameter). Seluruh parameter bobot kemudian dikuantisasi dari presisi Float32 ke format biner Float16 IEEE 754 (`yolov8s_cls.bin` / `.tflite`) yang memangkas ukuran berkas hingga separuhnya (Khan et al., 2023; Siahaan et al., 2024).

Bagian kedua adalah pengodean aplikasi Android **CocoaCare** memakai React Native v0.81.5 (Expo SDK 54), bahasa TypeScript, serta penataan komponen NativeWind v4. Peneliti membangun modul tangkapan gambar (`expo-camera` dan `expo-image-picker`), fungsi pengubah gambar ke tensor 224×224 RGB (`expo-image-manipulator` dan `jpeg-js`), mesin inferensi lokal (`yolov8Classifier.ts` bersama `react-native-fast-tflite`), serta layanan penyimpanan lokal `expo-sqlite` (`db.ts`) (Gado & Primandari, 2025; Natbais & Umbu, 2023). Rencana luaran tahap ini adalah berkas model terkuantisasi beserta paket aplikasi Android (`.apk`) siap uji.

#### 8. Tahap Pengujian dan Verifikasi Sistem

Untuk memastikan sistem layak digunakan dan bebas dari cacat logika sebelum ditarik kesimpulan, pengujian dijalankan dari empat sisi verifikasi sesuai karakteristik penelitian.

Verifikasi pertama menguji ketepatan klasifikasi model `yolov8s-cls` pada 441 citra data uji independen menggunakan tabel *confusion matrix* 3×3 beserta nilai *Accuracy*, *Precision*, *Recall*, dan *F1-Score*. Verifikasi kedua menguji kebenaran seluruh fungsi aplikasi secara langsung di ponsel Android menggunakan metode *Black-Box Testing* (Supriyadi & Widiastuti, 2023). Terdapat sepuluh skenario uji fungsional termasuk pembuktian operasi penuh pada mode pesawat tanpa sinyal sebagaimana dirinci pada Tabel III.10.

**Tabel III.10 Rencana Skenario Pengujian Fungsional (Black-Box Testing)**

| Kode Uji | Fitur yang Diuji | Skenario Masukan Pengujian | Hasil yang Diharapkan |
| --- | --- | --- | --- |
| BB-01 | Registrasi Akun Lokal | Mengisi nama, pos-el baru, dan kata sandi lalu menekan tombol Daftar. | Data tersimpan di tabel `users`, sesi aktif tercatat, dan layar berpindah ke Beranda. |
| BB-02 | Validasi Login Lokal | Memasukkan pos-el dan kata sandi terdaftar (serta uji sandi salah). | Akun valid masuk ke Beranda; sandi salah ditolak dengan pesan peringatan. |
| BB-03 | Beranda Statistik Kebun | Membuka tab Beranda sesudah melakukan beberapa kali pemindaian. | Angka total pindai, persentase sehat, jumlah terinfeksi, dan kartu pindai terakhir tampil akurat. |
| BB-04 | Izin Kamera & Lampu Kilat | Membuka tab Scan AI, menyetujui izin kamera, dan menekan ikon lampu kilat. | Pratinjau kamera belakang beserta bingkai bidik tampil lancar dan lampu kilat menyala/mati. |
| BB-05 | Pemindaian via Kamera | Membidik buah kakao dan menekan tombol ambil foto pemindaian. | Foto berhasil diproses lokal dan jendela hasil diagnosis terbuka tanpa galat. |
| BB-06 | Pemindaian via Galeri | Menekan tombol Galeri lalu memilih foto buah kakao dari memori ponsel. | Foto galeri dipotong ke 224×224 piksel, diklasifikasikan, dan hasilnya tampil di layar. |
| BB-07 | Kartu Diagnosis & SOP | Memeriksa isi jendela hasil sesudah proses inferensi selesai. | Menampilkan label kelas tertinggi, skor keyakinan (%), waktu hitung (ms), peluang 3 kelas, dan daftar SOP. |
| BB-08 | Simpan, Filter & Hapus Riwayat | Menyimpan hasil pindai, memfilter kategori di tab Riwayat, lalu menghapus salah satu item. | Data masuk ke tabel `scans`, daftar terfilter sesuai label kelas, dan item terhapus permanen. |
| BB-09 | Ensiklopedia & Warta Pertanian | Membuka kartu penyakit di Ensiklopedia serta memilih artikel di Warta Pertanian. | Detail gejala/SOP terbuka rapi dan isi bacaan artikel tampil utuh tanpa perlu internet. |
| BB-10 | Uji Operasi Mode Pesawat | Mematikan WiFi serta data seluler (*Airplane Mode*), lalu menjalankan login, pindai foto, dan simpan riwayat. | Seluruh fitur berjalan 100% normal dan cepat tanpa pesan gagal jaringan. |

Verifikasi ketiga mengukur waktu tanggap (*inference latency*) dalam satuan milidetik saat ponsel Android memproses satu citra masukan 224×224 piksel guna membuktikan kriteria kecepatan pada hipotesis penelitian (Khan et al., 2023; Siahaan et al., 2024). Terakhir, verifikasi keempat menilai tingkat kemudahan pemakaian antarmuka menggunakan kerangka kuesioner *System Usability Scale* (SUS) berisi sepuluh pernyataan berskala Likert 1–5 (Susila & Arsa, 2023). Rencana luaran tahap ini adalah laporan lengkap hasil uji metrik model, tabel kelulusan *Black-Box*, catatan kecepatan inferensi perangkat fisik, dan skor kelayakan kebergunaan.

#### 9. Tahap Pemeliharaan Terbatas (Prototipe)

Sebagai penutup tahapan Waterfall pada lingkup penelitian akademik, dilakukan pemeliharaan terbatas terhadap prototipe aplikasi berdasarkan temuan selama sesi pengujian. Kegiatan pada tahap ini meliputi perapian tampilan antarmuka di berbagai ukuran layar Android, pengamanan pemuatan berkas biner model melalui empat jalur pembacaan cadangan (`expo-asset`, `expo-file-system`, `fetch`, dan `XHR`) agar tidak gagal muat di beragam versi Android, serta penyusunan dokumentasi teknis akhir. Rencana luaran tahap kesembilan ini adalah prototipe aplikasi **CocoaCare** versi stabil beserta laporan akhir penelitian skripsi.

## 3.4 Jadwal Penelitian

Seluruh rangkaian kegiatan penelitian direncanakan berlangsung selama lima bulan yang dibagi ke dalam rentang mingguan dan bulanan (M1 hingga M9+). Penjadwalan disusun mengikuti urutan pengerjaan data, pelatihan model `yolov8s-cls`, hingga pembangunan dan pengujian aplikasi Android **CocoaCare** sebagaimana dipetakan pada Tabel III.11.

**Tabel III.11 Jadwal Pelaksanaan Penelitian**

| No | Tahapan Kegiatan | Bln 1 (M1) | Bln 1 (M2) | Bln 2 (M3) | Bln 2 (M4) | Bln 3 (M5) | Bln 3 (M6) | Bln 4 (M7-8) | Bln 5 (M9+) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pengumpulan Data (Observasi, Studi Literatur 14 Jurnal, Dataset Kaggle) | ✓ | ✓ |  |  |  |  |  |  |
| 2 | Analisis Kebutuhan Fungsional & Non-Fungsional (SKPL) |  | ✓ | ✓ |  |  |  |  |  |
| 3 | Perancangan Sistem (Diagram UML, Skema SQLite `cocoa.db`, UI/UX Figma) |  |  | ✓ | ✓ |  |  |  |  |
| 4 | Pra-pemrosesan Citra & Pelatihan Model `yolov8s-cls` (50 Epoch) |  |  |  | ✓ | ✓ |  |  |  |
| 5 | Pembangunan Aplikasi Android CocoaCare (React Native Expo & TypeScript) |  |  |  |  | ✓ | ✓ |  |  |
| 6 | Ekspor Bobot Float16/TFLite & Integrasi Inferensi Lokal + SQLite |  |  |  |  |  | ✓ |  |  |
| 7 | Pengujian Sistem (Evaluasi 441 Data Uji, Black-Box, Performa, & SUS) |  |  |  |  |  |  | ✓ |  |
| 8 | Pemeliharaan Terbatas Prototipe & Penyempurnaan Dokumentasi Teknis |  |  |  |  |  |  | ✓ | ✓ |
| 9 | Penyusunan Naskah Laporan Skripsi & Pelaksanaan Sidang |  |  |  |  |  |  |  | ✓ |

Alokasi waktu pada Tabel III.11 dapat menyesuaikan perkembangan eksperimen di lapangan, khususnya apabila diperlukan penyetelan ulang parameter pelatihan maupun perbaikan kompatibilitas perangkat Android sesuai arahan dosen pembimbing.
