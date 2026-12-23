# BAB I PENDAHULUAN

## 1.1 Latar Belakang

Sektor perkebunan berperan penting dalam perekonomian Indonesia, dan kakao (*Theobroma cacao* L.) merupakan salah satu komoditas ekspor non-migas andalan yang menopang kehidupan jutaan petani pedesaan. Data Badan Pusat Statistik (BPS, 2023) mencatat luas areal perkebunan kakao nasional mencapai 1,42 juta hektare dengan produksi biji kering sekitar 641,7 ribu ton per tahun. Lebih dari 98% areal tersebut dikelola oleh perkebunan rakyat yang tersebar di Sulawesi, Sumatera, Nusa Tenggara, hingga Papua. Di tingkat global, Indonesia bahkan menempati posisi produsen biji kakao terbesar ketiga di dunia setelah Pantai Gading dan Ghana (Novanto et al., 2025; Alvarado et al., 2025). Meski demikian, produktivitas rata-rata kebun kakao nasional masih tertahan di angka 0,5 hingga 0,7 ton per hektare, jauh di bawah potensi klon unggul yang mampu menghasilkan 1,5 hingga 2,0 ton per hektare (BPS, 2023). Rendahnya capaian ini banyak dipicu oleh tingginya serangan hama dan penyakit tanaman di lapangan.

Dua ancaman utama yang paling merugikan pertanaman kakao tropis adalah penyakit Busuk Buah Hitam dan hama Penggerek Buah Kakao (PBK). Tinjauan sistematis Alvarado et al. (2025) melaporkan bahwa Busuk Buah Hitam akibat cendawan *Phytophthora* spp. menjadi penyakit paling merusak pada kakao global dengan potensi kehilangan hasil di atas 40%. Laporan Ferraris et al. (2023) juga mencatat bahwa *Phytophthora* menyumbang hingga 38% kehilangan panen kakao dunia, sehingga pemantauan rutin pada buah sangat diperlukan untuk menjaga mutu biji. Di Indonesia, serangan *Phytophthora palmivora* bersama hama PBK (*Conopomorpha cramerella*) dapat memangkas produktivitas panen antara 50% hingga 80% (Ariawan et al., 2025). Serangan PBK merusak jaringan dalam buah sehingga bobot biji turun dan kualitas rendemen merosot, sementara upaya penanganan petani sering terhambat oleh sulitnya akses ke tenaga ahli serta mahalnya biaya konsultasi (Maylianti et al., 2025).

Selama ini, petani swadaya masih memeriksa kesehatan buah kakao dengan mata telanjang. Cara manual tersebut sangat bergantung pada pengalaman masing-masing petani, menyita waktu, dan rawan subjektif. Novanto et al. (2025) menjelaskan bahwa pemeriksaan mandiri kerap menimbulkan kesalahan identifikasi akibat terbatasnya pengetahuan petani mengenai patologi tanaman, luasnya kebun dibanding jumlah pemeriksa, serta mendesaknya kebutuhan diagnosis cepat sebelum penyakit menyebar. Kondisi ini diperburuk oleh kemiripan gejala visual antarpenyakit buah kakao yang tinggi, sehingga pembedaan jenis serangan sulit dipastikan hanya lewat pengamatan langsung (Ariawan et al., 2025). Akibatnya, penanganan sering terlambat dilakukan karena petani baru menyadari serangan saat pembusukan sudah meluas atau hama telah berpindah ke buah sehat lainnya.

Penggunaan kecerdasan buatan dan visi komputer memang mulai banyak diteliti untuk membantu diagnosis penyakit tanaman, tetapi beberapa celah riset masih terbuka. Berdasarkan tinjauan Alvarado et al. (2025), sebagian besar penelitian masih memusatkan objek pada daun tanaman pangan, sementara studi khusus untuk buah kakao yang berjalan di perangkat seluler masih sangat jarang. Selain itu, model yang dilatih memakai citra berlatar bersih sering mengalami penurunan akurasi tajam ketika diuji di kebun terbuka akibat perubahan cahaya, bayangan daun, dan latar belakang yang rumit (Alvarado et al., 2025). Pada komoditas kakao sendiri, penerapan NASNet-Mobile di Android oleh Gado dan Primandari (2025) baru mencatat presisi lapangan sebesar 57,1% dengan *F1-score* 71,6% karena masih tingginya positif palsu. Sementara itu, studi lain yang menguji DenseNet-121 (Ariawan et al., 2025), Inception-ResNet (Novanto et al., 2025), serta EfficientNet-B0 dan ResNet-50 (Maylianti et al., 2025) masih bergantung pada peladen web atau komputasi awan. Ketergantungan terhadap koneksi internet ini menjadi hambatan besar di lapangan karena mayoritas kebun kakao rakyat berada di daerah pedesaan dengan jangkauan sinyal seluler yang lemah atau tidak tersedia sama sekali.

Kebutuhan lapangan tersebut menuntut arsitektur *deep learning* yang ringan, akurat, dan sanggup berjalan langsung di perangkat seluler. Ultralytics mengembangkan YOLOv8 yang tidak hanya menangani deteksi objek, tetapi juga menyediakan varian klasifikasi citra murni `yolov8-cls` dengan jumlah parameter yang hemat (Terven et al., 2023). Arsitektur ini memakai *backbone* CSPDarknet termodifikasi dengan blok *Cross-Stage Partial with 2 Convolutions* (C2f) sebagai pengganti blok C3 agar aliran gradien lebih lancar dan ekstraksi fitur spasial lebih tajam tanpa memperberat komputasi (Terven et al., 2023). Pada klasifikasi penyakit daun tanaman, Ghafar et al. (2024) melaporkan YOLOv8 meraih *F1-score* sebesar 1,00 pada ambang keyakinan 0,728, mengungguli model pembanding seperti LeNet, AlexNet, DarkNet, SqueezeNet, ResNet, dan ResNet34. Pada pengujian perangkat Android, Siahaan et al. (2024) membuktikan bahwa YOLOv8 dalam format TensorFlow Lite (TFLite) mampu melakukan inferensi waktu nyata yang lebih unggul dibanding VGG16 dan YOLOv5. Temuan ini sejalan dengan studi Khan et al. (2023), yang mencatat akurasi YOLOv8 sebesar 99,04% melampaui YOLOv3-tiny (69,40%), YOLOv4 (97,50%), YOLOv5s (88,23%), dan YOLOv7s (93,30%), sekaligus berhasil dikonversi ke TFLite untuk perangkat bergerak. Kelayakan TFLite pada kamera ponsel Android untuk pemeriksaan penyakit tanaman secara mandiri juga telah dibuktikan oleh Natbais dan Umbu (2023).

Berangkat dari permasalahan tersebut, penelitian ini merancang dan membangun sistem deteksi penyakit buah kakao pada aplikasi Android yang bekerja sepenuhnya secara luring. Istilah deteksi pada penelitian ini direalisasikan secara operasional melalui klasifikasi citra tunggal menggunakan model `yolov8s-cls`. Model dilatih dengan metode *transfer learning* pada dataset sekunder berisi 4.390 citra buah kakao (3.344 *Healthy*, 943 *Black Pod Rot*, dan 103 *Pod Borer*) dengan partisi terpisah untuk data latih, validasi, dan uji guna mencegah kebocoran data serta mengevaluasi ketimpangan kelas minoritas secara akurat. Model hasil pelatihan kemudian dikonversi ke format TensorFlow Lite dan ditanam ke aplikasi Android berbasis React Native (Expo SDK 54) melalui antarmuka native C++ *JavaScript Interface* (`react-native-fast-tflite`). Seluruh proses klasifikasi dijalankan langsung di prosesor ponsel tanpa mengirim data ke peladen luar, dilengkapi penyimpanan riwayat pemindaian lokal menggunakan `expo-sqlite`. Melalui rancangan ini, petani memperoleh alat bantu diagnosis mandiri yang cepat, akurat, dan tetap dapat dipakai di tengah kebun tanpa jaringan internet.

## 1.2 Rumusan Masalah

Berdasarkan uraian latar belakang di atas, rumusan masalah dalam penelitian ini meliputi empat hal berikut:

1. Bagaimana menerapkan model `yolov8s-cls` dengan pendekatan *transfer learning* serta pembagian data latih, validasi, dan uji tanpa kebocoran data untuk mengklasifikasikan tiga kondisi buah kakao (*Healthy*, *Black Pod Rot*, dan *Pod Borer*)?
2. Bagaimana kinerja keseluruhan dan kinerja per kelas model `yolov8s-cls` pada data uji independen berdasarkan metrik *Accuracy*, *Precision*, *Recall*, *F1-Score*, dan *Confusion Matrix*, khususnya pada kelas minoritas *Pod Borer*?
3. Bagaimana mengonversi model `yolov8s-cls` ke format TensorFlow Lite (`.tflite`) dan mengintegrasikannya ke aplikasi Android React Native melalui antarmuka native C++ JSI agar berjalan langsung di perangkat tanpa koneksi internet?
4. Bagaimana merancang dan membangun aplikasi mobile Android luring menggunakan metode Waterfall serta membuktikan kinerja waktu inferensi dan keberhasilan pemindaian lokal dengan penyimpanan riwayat pada SQLite?

## 1.3 Batasan Masalah

Agar penelitian tetap terarah, ruang lingkup pengerjaan dibatasi pada enam poin berikut:

1. Objek klasifikasi terbatas pada organ buah kakao yang dibagi ke dalam tiga kelas, yaitu *Healthy*, *Black Pod Rot* (*Phytophthora palmivora*), dan *Pod Borer* (*Conopomorpha cramerella*). Penyakit pada daun, batang, dan akar tidak dibahas.
2. Dataset yang digunakan bersumber dari repositori publik Kaggle oleh Zaldy Jr (`cacao-diseases`) sebanyak 4.390 citra buah kakao (3.344 *Healthy*, 943 *Black Pod Rot*, dan 103 *Pod Borer*) beresolusi asli 1080×1080 piksel yang dipartisi terpisah ke data latih, validasi, dan uji.
3. Meskipun judul penelitian memakai istilah deteksi, metode visi komputer yang diterapkan secara konsisten adalah klasifikasi citra tunggal (`yolov8s-cls`) dengan dimensi masukan 224×224 piksel, bukan deteksi objek berbasis *bounding box* sehingga tidak menggunakan metrik *mean Average Precision* (mAP).
4. Evaluasi model diukur memakai *Accuracy* keseluruhan serta *Precision*, *Recall*, dan *F1-Score* per kelas beserta *Confusion Matrix* tiga kelas.
5. Aplikasi mobile dibangun khusus untuk sistem operasi Android menggunakan kerangka kerja React Native (Expo SDK 54).
6. Proses inferensi model dan penyimpanan riwayat berjalan 100% secara lokal di perangkat Android tanpa koneksi internet, disertai pengujian waktu inferensi langsung pada perangkat.

## 1.4 Tujuan Penelitian

Tujuan yang ingin dicapai dalam penelitian ini disusun selaras dengan rumusan masalah, yaitu:

1. Melatih model `yolov8s-cls` menggunakan bobot pra-latih ImageNet dengan partisi data latih, validasi, dan uji yang terpisah untuk mengklasifikasikan citra buah kakao ke dalam kelas *Healthy*, *Black Pod Rot*, dan *Pod Borer*.
2. Mengevaluasi performa keseluruhan dan performa per kelas model pada data uji independen menggunakan metrik *Accuracy*, *Precision*, *Recall*, *F1-Score*, serta *Confusion Matrix*.
3. Mengonversi model terlatih ke format TensorFlow Lite dan mengintegrasikannya ke aplikasi React Native melalui pustaka `react-native-fast-tflite` agar dapat dijalankan secara luring.
4. Membangun aplikasi Android luring menggunakan metode Waterfall yang dilengkapi fitur pemindaian kamera, penyajian hasil diagnosis, penyimpanan riwayat pada `expo-sqlite`, serta menguji waktu inferensi langsung di perangkat tanpa koneksi internet.

## 1.5 Manfaat Penelitian

### 1.5.1 Manfaat Teoretis

1. Menambah rujukan empiris di bidang visi komputer pertanian terkait penerapan varian klasifikasi `yolov8s-cls` pada penyakit organ buah kakao.
2. Memberikan referensi teknis di bidang Rekayasa Perangkat Lunak mengenai integrasi model *deep learning* luring pada aplikasi React Native menggunakan antarmuka C++ JSI.

### 1.5.2 Manfaat Praktis

1. **Bagi Petani Kakao:** Menyediakan alat bantu diagnosis penyakit buah kakao yang cepat, gratis, dan dapat digunakan langsung di kebun tanpa sinyal internet untuk mendukung tindakan penanganan dini.
2. **Bagi Petugas Penyuluh Lapangan:** Membantu verifikasi hasil pengamatan visual penyakit buah kakao di kebun rakyat agar penilaian lebih objektif dan terukur.
3. **Bagi Industri dan Pemangku Kepentingan:** Mendukung upaya menjaga stabilitas pasokan serta mutu biji kakao nasional melalui pengendalian serangan penyakit sejak tingkat budidaya.

## 1.6 Metode Penelitian

Penelitian ini memadukan eksperimen pelatihan model *deep learning* dengan pengembangan perangkat lunak model Waterfall. Rincian operasional setiap tahap dijabarkan pada Bab III, sedangkan gambaran umumnya mencakup empat kegiatan berikut:

### 1.6.1 Pengumpulan Data
Pengumpulan data terdiri atas studi literatur terhadap 14 artikel jurnal ilmiah (2023–2025), observasi kondisi identifikasi penyakit serta keterbatasan sinyal di perkebunan rakyat, dan dokumentasi dataset sekunder Kaggle (`cacao-diseases`) sejumlah 4.390 citra yang dibagi ke subset latih, validasi, dan uji secara terpisah.

### 1.6.2 Analisis Kebutuhan
Tahap ini memetakan karakteristik dataset citra, kebutuhan fungsional dan non-fungsional aplikasi, serta kelayakan eksekusi model TFLite pada perangkat Android tanpa koneksi internet.

### 1.6.3 Perancangan dan Implementasi
Tahap ini meliputi pelatihan model `yolov8s-cls` di Google Colaboratory, konversi model ke format TFLite, perancangan antarmuka serta diagram sistem, hingga pembangunan aplikasi Android dengan React Native dan basis data lokal SQLite.

### 1.6.4 Pengujian dan Evaluasi
Kinerja model diuji pada data uji independen melalui *Confusion Matrix* serta metrik per kelas, sementara aplikasi diuji langsung pada perangkat Android tanpa koneksi internet untuk memverifikasi fungsi (*Black-Box Testing*), waktu inferensi, dan kebergunaan.

## 1.7 Sistematika Penulisan

Penulisan naskah proposal skripsi ini disusun dalam tiga bab utama sebagai berikut:

1. **BAB I PENDAHULUAN:** Berisi latar belakang masalah, rumusan masalah, batasan masalah, tujuan penelitian, manfaat penelitian, gambaran umum metode penelitian, dan sistematika penulisan.
2. **BAB II LANDASAN TEORI:** Menguraikan kajian pustaka penelitian terdahulu, analisis kesenjangan riset, landasan teori yang mendukung topik kakao, visi komputer, serta pengembangan aplikasi mobile, lalu ditutup dengan hipotesis penelitian.
3. **BAB III METODOLOGI PENELITIAN:** Menjelaskan secara rinci metode pengumpulan data, alat dan bahan penelitian, alur tahapan penelitian berbasis Waterfall dan pelatihan model, rancangan sistem, serta skenario pengujian.
