BAB III 
METODOLOGI PENELITIAN 
3.1  Metode Pengumpulan Data 
Pengumpulan data merupakan tahap dasar dalam proses penelitian 
yang bertujuan untuk memperoleh informasi yang relevan, akurat, dan 
komprehensif sebagai dasar pengembangan sistem. Dalam penelitian ini, data 
dikumpulkan melalui tiga metode utama, yaitu observasi langsung, studi 
literatur, dan dokumentasi. Ketiga metode ini saling melengkapi sehingga 
menghasilkan pemahaman menyeluruh terhadap permasalahan yang diteliti. 
3.1.1  
Observasi 
Observasi merupakan metode pengumpulan data primer yang 
dilakukan secara langsung di lapangan. Kegiatan observasi dilaksanakan di 
area perkebunan kopi yang berlokasi di wilayah penelitian dengan 
melibatkan sebanyak 30 (tiga puluh) petani kopi sebagai responden. Tujuan 
observasi adalah untuk memperoleh gambaran nyata mengenai kondisi 
tanaman kopi, jenis-jenis penyakit yang umum menyerang daun kopi, serta 
permasalahan yang dihadapi petani dalam proses identifikasi penyakit. 
Selama kegiatan observasi, peneliti mengamati secara langsung 
berbagai gejala penyakit yang tampak pada daun kopi, mulai dari 
perubahan warna, bentuk bercak, hingga pola kerusakan daun. Pengamatan 
dilakukan terhadap sampel daun kopi dari berbagai kondisi, yaitu daun 
sehat, daun yang terinfeksi penyakit karat daun (Coffee Leaf Rust), daun 
53 
54 
yang terinfeksi penyakit bercak daun Cercospora (Cercospora Leaf Spot), 
dan kondisi daun yang mengalami gangguan lainnya. 
Selain mengamati kondisi tanaman, peneliti juga melakukan 
wawancara singkat kepada 30 petani kopi mengenai cara mereka 
mengidentifikasi penyakit pada daun kopi selama ini, kendala yang 
dihadapi dalam proses identifikasi penyakit, kebutuhan akan teknologi 
pendukung dalam pengelolaan kebun kopi, dan tingkat kepemilikan dan 
penggunaan smartphone di kalangan petani. Hasil observasi ini menjadi 
dasar dalam analisis kebutuhan sistem yang akan dibangun. 
3.1.2  
Studi Literatur 
Studi literatur dilakukan untuk memperoleh landasan teori dan 
referensi ilmiah yang relevan dengan topik penelitian. Penelusuran literatur 
mencakup berbagai sumber, antara lain jurnal ilmiah nasional dan 
internasional, prosiding seminar, buku teks, tesis, disertasi, serta 
dokumentasi teknis resmi dari platform dan pustaka yang digunakan. Studi 
literatur difokuskan pada beberapa topik utama berikut: 
• Penyakit tanaman kopi, khususnya penyakit yang menyerang daun 
kopi, mencakup gejala, penyebab, dan dampak terhadap hasil panen. 
• Teknik deep learning dan convolutional neural network (CNN) untuk 
klasifikasi citra tanaman, dengan penekanan pada arsitektur DenseNet 
(Densely Connected Convolutional Networks). 
55 
• Transfer learning sebagai pendekatan efisien dalam pemanfaatan 
model pra-latih untuk klasifikasi citra pada dataset berukuran 
terbatas. 
• Progressive Web App (PWA) dan Progressive Mobile App (PMA) 
sebagai paradigma pengembangan aplikasi yang menggabungkan 
fitur web dan native. 
• Pengembangan aplikasi Android berbasis Java menggunakan Android 
Studio sebagai lingkungan pengembangan (IDE). 
• Firebase sebagai platform Backend-as-a-Service (BaaS) untuk 
pengelolaan basis data real-time, autentikasi, dan penyimpanan file. 
• Model pengembangan perangkat lunak Waterfall dalam konteks 
pengembangan sistem skala akademik. 
Studi literatur dilakukan melalui penelusuran pada beberapa basis 
data ilmiah terkemuka, di antaranya Google Scholar, IEEE Xplore, 
ScienceDirect, ResearchGate, dan Mendeley. Hasil studi literatur 
digunakan sebagai acuan dalam perancangan arsitektur model, pemilihan 
teknologi, dan pengambilan keputusan teknis selama proses pengembangan 
sistem. 
3.1.3  
Dokumentasi 
Metode dokumentasi dilakukan untuk mengumpulkan data 
sekunder berupa dokumen, laporan, dan berkas-berkas yang berkaitan 
56 
dengan objek penelitian. Dokumentasi dalam penelitian ini mencakup 
beberapa hal sebagai berikut: 
• Pengumpulan dataset citra daun kopi yang digunakan sebagai data 
latih (training), data validasi (validation), dan data uji (testing) model 
DenseNet. Dataset diperoleh dari sumber terbuka seperti Kaggle, 
PlantVillage Dataset, maupun hasil dokumentasi foto lapangan 
selama kegiatan observasi. 
• Pencatatan spesifikasi teknis perangkat keras dan perangkat lunak 
yang digunakan dalam proses penelitian. 
• Pengumpulan dokumentasi teknis Firebase, TensorFlow Lite, dan 
Android SDK sebagai referensi implementasi. 
• Pencatatan hasil pengujian model dan aplikasi yang digunakan 
sebagai bahan evaluasi dan pelaporan. 
Seluruh data yang dikumpulkan melalui ketiga metode di atas 
diorganisasi secara sistematis untuk memudahkan proses analisis, 
perancangan, dan pengembangan sistem. 
3.2  Alat dan Bahan 
Penelitian ini memerlukan berbagai alat dan bahan yang mendukung 
proses pengembangan aplikasi, pelatihan model machine learning, serta 
pengujian sistem. Alat dan bahan yang digunakan dikelompokkan menjadi 
dua kategori utama, yaitu perangkat keras dan perangkat lunak. 
57 
3.2.1  
Alat 
Alat yang digunakan dalam penelitian ini terdiri dari perangkat keras 
(hardware) dan perangkat lunak (software) dengan rincian sebagai berikut: 
a. Perangkat Keras (Hardware) 
Table 3.2.1 spesifikasi Perangkat Keras 
No 
Komponen 
Spesifikasi 
1 Laptop/PC (Pengembangan 
Model) 
Processor Intel Core i5/i7 atau AMD Ryzen 5/7, RAM 
minimal 8 GB (disarankan 16 GB), Storage SSD 256 GB, 
GPU NVIDIA (opsional untuk akselerasi training) 
2 Smartphone 
Android 
(Pengujian Aplikasi) 
OS Android minimal versi 8.0 (Oreo) API Level 26, RAM 
minimal 3 GB, Kamera belakang minimal 8 MP, Koneksi 
internet aktif 
3 Router/Akses Internet 
Koneksi internet stabil untuk sinkronisasi Firebase dan 
pengunduhan dependensi 
b.  Perangkat Lunak (Software) 
Table 3.2.2 Perangkat Lunak yang Digunakan 
No 
Perangkat Lunak 
Fungsi / Keterangan 
1 Android Studio (Hedgehog / 
terbaru) 
IDE utama untuk pengembangan aplikasi Android 
berbasis Java 
2 Java Development Kit (JDK) 
11/17 
Lingkungan runtime bahasa pemrograman Java untuk 
Android 
3 Python 3.8+ 
Bahasa pemrograman untuk proses pelatihan model 
DenseNet menggunakan TensorFlow/Keras 
4 TensorFlow / Keras 
Framework deep learning untuk pembangunan dan 
pelatihan model DenseNet 
5 TensorFlow Lite (TFLite) 
Konversi model ke format ringan (.tflite) untuk inferensi 
on-device di Android 
58 
No 
Perangkat Lunak 
Fungsi / Keterangan 
6 Google Firebase 
Platform BaaS untuk Realtime Database, Authentication, 
dan Firebase Storage 
7 Google Colab / Jupyter 
Notebook 
Lingkungan pelatihan model DenseNet berbasis cloud 
(GPU gratis) 
8 Git & GitHub 
Version control dan repositori kode sumber 
9 Postman 
Pengujian endpoint REST API 
10 Figma 
Perancangan wireframe dan desain antarmuka pengguna 
(UI/UX) 
11 Microsoft 
LibreOffice 
Office 
/ 
Penyusunan laporan, dokumentasi, dan tabel pengujian 
3.2.2 Bahan 
Bahan penelitian merupakan seluruh data dan sumber daya informasi 
yang digunakan sebagai masukan dalam proses pengembangan model 
maupun sistem aplikasi. Bahan yang digunakan dalam penelitian ini adalah 
sebagai berikut: 
Table 3.23 Bahan Penelitian 
No 
Bahan 
Keterangan 
1 Dataset Citra Daun Kopi 
Kumpulan gambar daun kopi dalam kondisi sehat dan 
terinfeksi berbagai penyakit (karat daun, bercak 
Cercospora, dan kondisi lainnya). Dataset bersumber dari 
Kaggle, PlantVillage, dan dokumentasi lapangan 
2 Model Pra-Latih DenseNet 
(DenseNet121) 
Bobot model DenseNet yang telah dilatih pada dataset 
ImageNet, digunakan sebagai basis transfer learning 
untuk klasifikasi penyakit daun kopi 
59 
No 
Bahan 
Keterangan 
3 Label Kelas Penyakit 
Informasi kategori/kelas penyakit daun kopi yang 
digunakan sebagai ground truth dalam pelatihan model 
4 Data Hasil Observasi 
Lapangan 
Catatan dan foto hasil wawancara serta observasi 
langsung terhadap 30 petani kopi di lokasi penelitian 
5 Referensi Ilmiah 
Jurnal, artikel, dan buku yang digunakan sebagai acuan 
pengembangan sistem dan model 
3.3  Tahapan Penelitian 
Gambar 3.1 Alur Tahapan Penelitian 
60 
1. Identifikasi Masalah 
Dalam tahap ini , penulis melakukan identifikasi masalah yang 
dialami oleh petani kopi, yaitu sulitnya petani kopi untuk mendeteksi 
penyakit pada daun kopi secara cepat dan akurat. Deteksi manual 
memerlukan keahlian khusus dan waktu yang tidak efisien. Oleh karena itu, 
dibutuhkan sebuah solusi berbasis teknologi yang dapat diakses secara 
mobile, yaitu Progressive Mobile App (PMA) yang menggunakan 
kecerdasan buatan berbasis Transfer Learning dengan model DenseNet. 
2. Pengumpulan Dataset 
Data yang digunakan untuk penelitian penyakit pada daun kopi adalah 
citra atau foto daun kopi yang terdiri dari beberapa kelas penyakit yakni : 
• Daun sehat  
• Cercospora (bercak daun) 
• Phoma (bercak coklat) 
• Rust / karat daun (hemileia vastatrix) 
Penulis mendapatkan dataset dari publik seperti ( kaggle , roboflow, atau 
penelitian terdahulu). Berikut dataset yang telah peneliti dapatkan dan 
akan disajikan pada tabel 3.4. 
Table 3.3.1 Dataset 
NO 
Jenis 
Penyakit 
Gambar 
Sumber Dataset 
1 Daun Sehat 
Local = 
https://drive.google.com/drive/folders/ 
1z1N6Ij9l9U5P-Z4ti
GrJ9SWCMZtA5Hq?usp=drive_link 
2 Cercospora 
(bercak 
daun) 
https://www.kaggle.com/datasets 
/restualambagaskara/coffee-disease 
61 
3 Phoma 
(bercak 
coklat) 
https://www.kaggle.com/datasets 
/restualambagaskara/coffee-disease 
4 Rust / karat 
daun 
(hemileia 
vastatrix)  
https://www.kaggle.com/datasets 
/misbahulmakruf/daun-kopi-gc 
3. Preprocesing data 
Pada tahap ini, peneliti melakukan preprocesing data sebelum data citra 
dimasukkan kedalam model yakni : 
• Resize gambar ke ukuran standar (misal: 224×224 px sesuai input 
DenseNet)  
• Normalisasi nilai piksel (0–1)  
• Augmentasi data: rotasi, flip horizontal/vertikal, zoom, 
brightness adjustment — untuk mengatasi keterbatasan data dan 
meningkatkan generalisasi model 
4. Evaluasi Model  
pada tahapan ini, model dilatih menggunakan data training, kemudian 
dievaluasi menggunakan data validasi dan testing, berikut metrix yang 
digunakan untuk mengevaluasi model yakni : 
• Akurasi (Accuracy)  
Akurasi yakni dimana persentase jumlah prediksi yang benar di 
bandingkan dengan total keseluruhan data.  
• Presisi (Precision)  
Presisi yakni dimana semua data yang diprediksi positif oleh 
model, dihitung berapa banyak yang benar-benar positif. Untuk 
Mengukur seberapa tepat model saat memberi label suatu kelas. 
62 
• Recall  
Recall yakni  hasil semua data yang berhasil ditemukan oleh 
model. Untuk mengukur kemampuan model dalam tidak 
melewatkan kasus yang ada. 
• F1-Score  
F1-score yakni nilai rata-rata yang cocok antara Precision dan 
Recall. Digunakan ketika kedua metrik tersebut sama pentingnya, 
terutama saat data tidak seimbang antar kelas. 
• Confusion Matrix 
Confusion matrix yakni sebuah tabel yang merangkum hasil 
prediksi model secara menyeluruh, untuk menunjukkan 
perbandingan antara nilai aktual dan nilai prediksi untuk setiap 
kelas penyakit. 
5. Tahap Analisis Kebutuhan 
Tahap analisis kebutuhan merupakan tahap awal yang bertujuan 
untuk mengidentifikasi dan mendefinisikan seluruh kebutuhan sistem 
secara menyeluruh. Pada tahap ini dilakukan kegiatan pengumpulan data 
melalui observasi langsung kepada 30 petani kopi, studi literatur terkait 
penyakit daun kopi dan teknologi deep learning, serta analisis sistem 
sejenis yang telah ada sebelumnya. 
Kegiatan yang dilaksanakan pada tahap analisis kebutuhan ini meliputi: 
1. Analisis permasalahan pada keresahan petani kopi, yaitu 
mengidentifikasi akar masalah (root cause) terkait penanggulangan 
penyakit pada daun kopi sejak dini, lemahnya pengelolaan dan 
distribusi informasi pertanian, serta minimnya pemanfaatan teknologi 
digital di kalangan petani. 
2. Identifikasi kebutuhan pengguna (user requirement), yang diperoleh 
secara langsung dari hasil observasi lapangan dan wawancara 
mendalam dengan 30 petani kopi. 
63 
3. Analisis kebutuhan fungsional sistem, yaitu mendefinisikan fungsi
fungsi utama yang harus dimiliki oleh aplikasi agar dapat memenuhi 
kebutuhan pengguna secara optimal. 
4. Analisis kebutuhan non-fungsional sistem, mencakup aspek performa 
sistem, kemudahan penggunaan (usability), keamanan data pengguna, 
serta kompatibilitas terhadap perangkat Android yang umum 
digunakan oleh petani kopi. 
Hasil dari tahap ini adalah dokumen Spesifikasi Kebutuhan 
Perangkat Lunak (SKPL) yang mencakup kebutuhan fungsional dan non
fungsional sistem. Kebutuhan fungsional meliputi kemampuan aplikasi 
untuk mengambil atau mengunggah foto daun kopi, melakukan deteksi 
penyakit secara real-time menggunakan model DenseNet yang telah 
dikonversi ke TensorFlow Lite, menampilkan hasil diagnosa beserta 
rekomendasi penanganan, serta menyimpan riwayat deteksi melalui 
Firebase. Kebutuhan non-fungsional mencakup aspek performa, keamanan 
data, kemudahan penggunaan, dan kompatibilitas dengan perangkat 
Android minimal versi 8.0. 
6. Tahap Perancangan Sistem 
Tahap perancangan difokuskan pada penerjemahan hasil analisis 
kebutuhan menjadi blueprint sistem yang komprehensif. Perancangan pada 
penelitian ini mencakup tiga aspek utama: 
1.  Perancangan UML (Unified Modeling Language) 
Perancangan sistem dalam penelitian ini menggunakan 
pendekatan Unified Modeling Language (UML) sebagai alat bantu 
untuk memodelkan sistem secara visual. UML digunakan untuk 
menggambarkan struktur dan perilaku sistem sehingga memudahkan 
dalam proses pengembangan aplikasi berbasis Android. Dengan adanya 
pemodelan UML, pengembang dapat memahami kebutuhan sistem 
secara lebih sistematis sebelum masuk ke tahap implementasi. 
Perancangan UML dalam penelitian ini meliputi: 
64 
1. Use Case Diagram 
Use Case Diagram digunakan untuk menggambarkan hubungan 
antara aktor dengan sistem yang akan dibangun. Dalam sistem 
informasi komunitas petani ini terdapat dua aktor utama, yaitu: 
• Pengguna (Petani) 
Pengguna merupakan aktor utama yang menggunakan aplikasi 
untuk mengakses dan berbagi informasi pertanian.  
Gambar 3.2 use case diagram pengguna 
Use Case Diagram ini menggambarkan bahwa pengguna 
dapat berinteraksi langsung dengan fitur-fitur utama system. 
2. Activity Diagram 
Activity Diagram digunakan untuk menggambarkan alur 
aktivitas atau proses bisnis yang terjadi dalam sistem. Diagram ini 
menunjukkan langkah-langkah yang dilakukan pengguna dalam 
menggunakan aplikasi. 
Beberapa activity diagram yang dirancang dalam sistem ini antara 
lain: 
1. Activity Diagram Login  
• Pengguna membuka aplikasi  
65 
• Sistem menampilkan halaman login  
• Pengguna memasukkan email dan password  
• Sistem melakukan validasi ke database Firebase  
• Jika valid, pengguna masuk ke halaman utama  
• Jika tidak valid, sistem menampilkan pesan error  
Gambar 3.3 Activity Diagram Login 
66 
2. Activity Diagram Registrasi  
• Pengguna membuka menu registrasi  
• Mengisi data diri (nama, email, password)  
• Sistem menyimpan data ke Firebase  
• Pengguna berhasil membuat akun  
Gambar 3.4 Activity Diagram Register 
67 
3. Activity Diagram Pemindaian Daun Kopi  
• Pengguna menekan tombol klik pindai  
• Pemilihan Sumber Gambar 
• Validasi ukuran dan format gambar 
• System mengirim data ke Firebase 
• Menampilkan hasil pindai 
Gambar 3.5 Activity Diagram Pemindai Daun Kopi 
Activity diagram ini membantu dalam memahami alur kerja 
sistem secara lebih rinci dan sistematis. 
68 
3. Sequence Diagram  
Sequence Diagram digunakan untuk menggambarkan interaksi antar 
objek dalam sistem berdasarkan urutan waktu. Diagram ini 
sangat penting untuk memahami bagaimana sistem bekerja 
secara dinamis, terutama dalam proses komunikasi dengan 
database Firebase. 
Beberapa sequence diagram yang dirancang meliputi: 
1. Sequence Diagram Login  
• Pengguna memasukkan data login  
• Aplikasi mengirim request ke Firebase Authentication  
• Firebase memvalidasi data  
• Firebase mengirimkan respon  
• Aplikasi menampilkan hasil login  
Gambar 3.6 Sequence Diagram Login 
69 
2. Sequence Diagram Registrasi  
• Pengguna menginput data  
• Aplikasi mengirim data ke Firebase  
• Firebase menyimpan data pengguna  
• Sistem mengirimkan notifikasi berhasil  
Gambar 3.7 Sequence Diagram Registrasi 
3. Sequence Diagram Tombol Pemindaian  
• Pengguna tekan tombol pindai 
• Menampilkan dialog pilihan sumber gambar 
• Mevalidasi ukuran dan format gambar 
• System memproses gambar  
• Aplikasi mengirim data ke Firebase Database  
• Firebase menyimpan hasil  pindai 
• Sistem menampilkan hasil pindai 
70 
Gambar 3. 8 Sequence Diagram Pemindaian 
Sequence diagram ini menunjukkan bagaimana aliran data 
terjadi antara pengguna, aplikasi, dan database secara berurutan. 
4. Class diagram 
Class Diagram digunakan untuk menggambarkan struktur 
sistem dari segi kelas-kelas yang digunakan beserta atribut dan 
metode yang dimilikinya. Class diagram juga menunjukkan 
hubungan antar kelas dalam sistem. 
Berikut adalah beberapa kelas utama dalam sistem: 
1. Class User  
• Atribut: userId, nama, email, password  
• Method: login(), register(), updateProfile()  
2. Class Admin (extends User)  
• Method: kelolaUser(),  
3. Class Pemindaian 
• Atribut: postId, isi, tanggal, userId  
• Method: createPost(), deletePost(), updatePost()  
4. Class FirebaseService  
• Method: connectDatabase(), getData(), sendData() 
71 
Gambar 3.9 Class Diagram 
Relasi antar kelas: 
• User hanya dapat melakukan pemindaian 1 objek  
• Admin memiliki hak akses tambahan terhadap seluruh data  
• FirebaseService digunakan oleh semua kelas untuk komunikasi 
data  
Class diagram ini memberikan gambaran struktur sistem 
yang akan diimplementasikan dalam aplikasi Android berbasis 
Java dan Firebase. 
72 
2.  Perancangan Antarmuka Pengguna (UI/UX) 
Perancangan 
antarmuka 
pengguna 
dilakukan 
dengan 
mengutamakan prinsip kemudahan penggunaan (ease of use) mengingat 
karakteristik pengguna yang merupakan petani dengan tingkat literasi 
digital yang bervariasi. Desain antarmuka dirancang agar sederhana, 
intuitif, dan tidak membebani pengguna dengan kompleksitas yang tidak 
perlu. Halaman-halaman yang dirancang meliputi halaman Splash Screen, 
Login dan Registrasi, Beranda komunitas, Forum Diskusi beserta fitur 
komentar, Informasi Pertanian, serta halaman Profil Pengguna dengan fitur 
edit profil. 
Hasil dari keseluruhan tahap perancangan ini adalah sebuah 
blueprint mockup sistem yang lengkap, mencakup seluruh aspek teknis dan 
visual sistem, yang siap dijadikan panduan pada tahap implementasi. 
7.  Tahap Implementasi 
Tahap implementasi merupakan tahap pembangunan sistem secara 
nyata berdasarkan rancangan yang telah ditetapkan. Implementasi dalam 
penelitian ini dibagi menjadi dua bagian utama, yaitu: 
• Pembangunan dan Pelatihan Model DenseNet: Model DenseNet121 
diimplementasikan menggunakan framework TensorFlow/Keras 
dengan pendekatan transfer learning. Bobot pra-latih dari ImageNet 
digunakan sebagai titik awal, kemudian lapisan fully-connected 
terakhir diganti dan dilatih ulang (fine-tuning) menggunakan dataset 
citra daun kopi. Proses pelatihan dilaksanakan di Google Colab dengan 
memanfaatkan akselerasi GPU. Setelah model mencapai performa 
yang memuaskan, model dikonversi ke format TensorFlow Lite (.tflite) 
untuk diintegrasikan ke dalam aplikasi Android. 
• Pembangunan Aplikasi Android: Aplikasi dikembangkan 
menggunakan bahasa pemrograman Java pada IDE Android Studio. 
Implementasi mencakup pengembangan modul kamera untuk 
penangkapan citra, integrasi TFLite Interpreter untuk inferensi on
73 
device, koneksi ke Firebase untuk autentikasi pengguna dan 
penyimpanan riwayat deteksi, serta implementasi antarmuka pengguna 
sesuai desain yang telah dibuat. Prinsip Progressive Mobile App 
diterapkan dengan mengimplementasikan mekanisme offline caching 
sehingga proses deteksi dapat tetap berjalan tanpa koneksi internet. 
8.  Tahap Pengujian 
Tahap pengujian dilaksanakan untuk memverifikasi bahwa sistem 
yang dikembangkan telah memenuhi kebutuhan yang telah ditetapkan dan 
berjalan dengan benar. Pengujian dalam penelitian ini meliputi beberapa 
jenis pengujian, yaitu: 
• Pengujian Model (Model Evaluation): Evaluasi kinerja model 
DenseNet menggunakan data uji yang dipisahkan dari data latih. 
Metrik evaluasi yang digunakan meliputi accuracy, precision, recall, 
F1-score, dan confusion matrix. 
• Pengujian Fungsional (Black Box Testing): Pengujian seluruh fitur 
aplikasi untuk memastikan setiap fungsi berjalan sesuai spesifikasi 
kebutuhan yang telah ditetapkan. 
• Pengujian Kegunaan (Usability Testing): Pengujian dilakukan dengan 
melibatkan sejumlah pengguna, termasuk petani kopi, untuk menilai 
kemudahan penggunaan (user-friendliness) dan efektivitas aplikasi di 
lapangan. 
• Pengujian Performa (Performance Testing): Pengujian waktu respons 
(response time) proses deteksi on-device untuk memastikan aplikasi 
dapat memberikan hasil diagnosa secara real-time. 
9.  Tahap Pemeliharaan Terbatas (Prototype) 
Sebagai tahap terakhir dari model Waterfall dalam konteks 
penelitian akademik ini, dilakukan pemeliharaan terbatas yang bersifat 
prototipe. Pada tahap ini dilakukan perbaikan minor berdasarkan temuan 
dari hasil pengujian, penyempurnaan antarmuka pengguna, serta 
dokumentasi teknis sistem secara lengkap. Pemeliharaan terbatas ini tidak 
74 
 
 
mencakup deployment ke pasar aplikasi, namun difokuskan pada 
penyempurnaan prototype yang siap diuji secara akademis. 
3.4  Jadwal Penelitian 
Penelitian ini dilaksanakan selama kurang lebih lima bulan, dimulai 
dari bulan pertama hingga bulan kelima. Jadwal penelitian disusun 
berdasarkan urutan tahapan pada model pengembangan Waterfall, dengan 
alokasi waktu yang disesuaikan dengan kompleksitas setiap tahapan. Rincian 
jadwal penelitian dapat dilihat pada Tabel 3.4 berikut: 
Table 3.4.1 Jadwal Pelaksanaan Penelitian 
No Tahapan Kegiatan Bulan 
1 
Bulan 
1 
Bulan 
2 
Bulan 
2 
Bulan 
3 
Bulan 
3 
Bulan 
4 
Bulan 
5 
  M1 M2 M3 M4 M5 M6 M7-8 M9+ 
1 Pengumpulan Data (Observasi, Studi 
Literatur, Dokumentasi) ✓ ✓       
2 Analisis Kebutuhan Sistem  ✓ ✓      
3 Perancangan Sistem (Arsitektur, 
Database, UI/UX)   ✓ ✓     
4 Pelatihan Model DenseNet & Transfer 
Learning    ✓ ✓    
5 Implementasi Aplikasi Android (Java)     ✓ ✓   
6 Integrasi Model TFLite & Firebase      ✓   
7 Pengujian Sistem (Black Box, 
Usability, Performa)       ✓  
8 Pemeliharaan Terbatas & 
Dokumentasi Akhir       ✓ ✓ 
9 Penyusunan Laporan & Sidang        ✓ 
 
75 
Jadwal penelitian di atas bersifat tentatif dan dapat mengalami 
penyesuaian sesuai dengan perkembangan penelitian di lapangan. Proses 
pelatihan model DenseNet dapat berlangsung lebih lama apabila diperlukan 
penyesuaian hyperparameter untuk mencapai akurasi yang optimal. Seluruh 
tahapan penelitian dilaksanakan dengan memperhatikan target penyelesaian 
skripsi yang telah ditetapkan bersama dosen pembimbing. 
