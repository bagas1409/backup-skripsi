1.2	Rumusan Masalah
Berdasarkan uraian latar belakang di atas, rumusan masalah dalam penelitian ini meliputi empat hal berikut:
1.	Bagaimana menerapkan model yolov8s-cls dengan pendekatan transfer learning serta pembagian data latih, validasi, dan uji tanpa kebocoran data untuk mengklasifikasikan tiga kondisi buah kakao (Healthy, Black Pod Rot, dan Pod Borer)?
2.	Bagaimana kinerja keseluruhan dan kinerja per kelas model yolov8s-cls pada data uji independen berdasarkan metrik Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix, khususnya pada kelas minoritas Pod Borer?
3.	Bagaimana mengonversi model yolov8s-cls ke format TensorFlow Lite (.tflite) dan mengintegrasikannya ke aplikasi Android React Native melalui antarmuka native C++ JSI agar berjalan langsung di perangkat tanpa koneksi internet?
4.	Bagaimana merancang dan membangun aplikasi mobile Android luring menggunakan metode Waterfall serta membuktikan kinerja waktu inferensi dan keberhasilan pemindaian lokal dengan penyimpanan riwayat pada SQLite?

1.3	Batasan Masalah
Agar penelitian tetap terarah, ruang lingkup pengerjaan dibatasi pada enam poin berikut:
1.	Objek klasifikasi terbatas pada organ buah kakao yang dibagi ke dalam tiga kelas, yaitu Healthy, Black Pod Rot (Phytophthora palmivora), dan Pod Borer (Conopomorpha cramerella). Penyakit pada daun, batang, dan akar tidak dibahas.
2.	Dataset yang digunakan bersumber dari repositori publik Kaggle oleh Zaldy Jr (cacao-diseases) sebanyak 4.390 citra buah kakao (3.344 Healthy, 943 Black Pod Rot, dan 103 Pod Borer) beresolusi asli 1080×1080 piksel yang dipartisi terpisah ke data latih, validasi, dan uji.
3.	Meskipun judul penelitian memakai istilah deteksi, metode visi komputer yang diterapkan secara konsisten adalah klasifikasi citra tunggal (yolov8s-cls) dengan dimensi masukan 224×224 piksel, bukan deteksi objek berbasis bounding box sehingga tidak menggunakan metrik mean Average Precision (mAP).
4.	Evaluasi model diukur memakai Accuracy keseluruhan serta Precision, Recall, dan F1-Score per kelas beserta Confusion Matrix tiga kelas.
5.	Aplikasi mobile dibangun khusus untuk sistem operasi Android menggunakan kerangka kerja React Native (Expo SDK 54).
6.	Proses inferensi model dan penyimpanan riwayat berjalan 100% secara lokal di perangkat Android tanpa koneksi internet, disertai pengujian waktu inferensi langsung pada perangkat.

1.4	Tujuan Penelitian
Tujuan yang ingin dicapai dalam penelitian ini disusun selaras dengan rumusan masalah, yaitu:
1.	Melatih model yolov8s-cls menggunakan bobot pra-latih ImageNet dengan partisi data latih, validasi, dan uji yang terpisah untuk mengklasifikasikan citra buah kakao ke dalam kelas Healthy, Black Pod Rot, dan Pod Borer.
2.	Mengevaluasi performa keseluruhan dan performa per kelas model pada data uji independen menggunakan metrik Accuracy, Precision, Recall, F1-Score, serta Confusion Matrix.
3.	Mengonversi model terlatih ke format TensorFlow Lite dan mengintegrasikannya ke aplikasi React Native melalui pustaka react-native-fast-tflite agar dapat dijalankan secara luring.
4.	Membangun aplikasi Android luring menggunakan metode Waterfall yang dilengkapi fitur pemindaian kamera, penyajian hasil diagnosis, penyimpanan riwayat pada expo-sqlite, serta menguji waktu inferensi langsung di perangkat tanpa koneksi internet.

1.5	Manfaat Penelitian
1.5.1	Manfaat Teoretis
1.	Menambah rujukan empiris di bidang visi komputer pertanian terkait penerapan varian klasifikasi yolov8s-cls pada penyakit organ buah kakao.
2.	Memberikan referensi teknis di bidang Rekayasa Perangkat Lunak mengenai integrasi model deep learning luring pada aplikasi React Native menggunakan antarmuka C++ JSI.
1.5.2	Manfaat Praktis
1.	Bagi Petani Kakao: Menyediakan alat bantu diagnosis penyakit buah kakao yang cepat, gratis, dan dapat digunakan langsung di kebun tanpa sinyal internet untuk mendukung tindakan penanganan dini.
2.	Bagi Petugas Penyuluh Lapangan: Membantu verifikasi hasil pengamatan visual penyakit buah kakao di kebun rakyat agar penilaian lebih objektif dan terukur.
3.	Bagi Industri dan Pemangku Kepentingan: Mendukung upaya menjaga stabilitas pasokan serta mutu biji kakao nasional melalui pengendalian serangan penyakit sejak tingkat budidaya.

1.6	Metode Penelitian
Penelitian ini memadukan eksperimen pelatihan model deep learning dengan pengembangan perangkat lunak model Waterfall. Rincian operasional setiap tahap dijabarkan pada Bab III, sedangkan gambaran umumnya mencakup empat kegiatan berikut:
1.6.1	Pengumpulan Data
Pengumpulan data terdiri atas studi literatur terhadap 14 artikel jurnal ilmiah (2023–2025), observasi kondisi identifikasi penyakit serta keterbatasan sinyal di perkebunan rakyat, dan dokumentasi dataset sekunder Kaggle (cacao-diseases) sejumlah 4.390 citra yang dibagi ke subset latih, validasi, dan uji secara terpisah.
1.6.2	Analisis Kebutuhan
Tahap ini memetakan karakteristik dataset citra, kebutuhan fungsional dan non-fungsional aplikasi, serta kelayakan eksekusi model TFLite pada perangkat Android tanpa koneksi internet.
1.6.3	Perancangan dan Implementasi
Tahap ini meliputi pelatihan model yolov8s-cls di Google Colaboratory, konversi model ke format TFLite, perancangan antarmuka serta diagram sistem, hingga pembangunan aplikasi Android dengan React Native dan basis data lokal SQLite.
1.6.4	Pengujian dan Evaluasi
Kinerja model diuji pada data uji independen melalui Confusion Matrix serta metrik per kelas, sementara aplikasi diuji langsung pada perangkat Android tanpa koneksi internet untuk memverifikasi fungsi (Black-Box Testing), waktu inferensi, dan kebergunaan.

1.7	Sistematika Penulisan
Penulisan naskah proposal skripsi ini disusun dalam tiga bab utama sebagai berikut:
BAB I PENDAHULUAN
Berisi latar belakang masalah, rumusan masalah, batasan masalah, tujuan penelitian, manfaat penelitian, gambaran umum metode penelitian, dan sistematika penulisan.
BAB II LANDASAN TEORI
Menguraikan kajian pustaka penelitian terdahulu, analisis kesenjangan riset, landasan teori yang mendukung topik kakao, visi komputer, serta pengembangan aplikasi mobile, lalu ditutup dengan hipotesis penelitian.
BAB III METODOLOGI PENELITIAN
Menjelaskan secara rinci metode pengumpulan data, alat dan bahan penelitian, alur tahapan penelitian berbasis Waterfall dan pelatihan model, rancangan sistem, serta skenario pengujian.
