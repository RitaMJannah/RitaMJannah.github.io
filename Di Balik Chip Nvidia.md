# Di Balik Chip Nvidia: Otak Matematis China dan Iran?
![keburukan manusia](images/IMG_5097.jpeg)
*(Sumber gambar: Rita Mf Jannah & ChatGPT)*

<br><br>
***Dari silikon, kecerdasan buatan, penemuan obat, sampai peperangan modern***
<br><br>

Kita sedang membicarakan salah satu paradoks terbesar teknologi modern: chip yang dirancang untuk mempercepat penemuan obat, membantu dokter melihat kanker, meramalkan cuaca, dan mengembangkan kecerdasan buatan, ternyata juga dapat menjadi bagian dari sistem militer.

NVIDIA bukan perusahaan yang membuat satu jenis chip ajaib yang otomatis bisa mengendalikan senjata. NVIDIA mengembangkan prosesor komputasi, terutama GPU, yang mampu mengerjakan perhitungan dalam jumlah sangat besar secara paralel. Kemampuan itulah yang membuatnya luar biasa sekaligus strategis.

Kita akan masuk sampai ke tingkat transistor, silikon, arsitektur komputasi, jaringan AI, lalu bagaimana teknologi tersebut dapat dipakai dalam dunia sipil maupun militer.


## Pertama, Apa Sebenarnya yang Terjadi dengan Iran?

Laporan investigasi CNBC pada 3 Desember 2026. Kasusnya menarik karena melibatkan tiga pihak dan tiga lapisan teknologi yang berbeda:

**Amerika Serikat: NVIDIA**

GPU NVIDIA A800 digunakan untuk melatih model kecerdasan buatan pengenal citra satelit.

**China: Chang Guang Satellite Technology**

Perusahaan ini mengembangkan jaringan satelit Jilin-1 dan model analisis citra bernama CGEarthEye. Makalah penelitiannya menyebut penggunaan 16 GPU A800 untuk melatih model tersebut.

**Iran: Korps Garda Revolusi Islam (IRGC)**

Menurut dokumen militer Iran yang diberitakan Financial Times dan laporan CNBC, Iran memperoleh kendali atas satelit TEE-01B dari jaringan Jilin-1. Citra satelit kemudian dikaitkan dengan pemantauan pangkalan militer Amerika Serikat di Timur Tengah.

Jadi, ada perbedaan yang sangat penting: Yang dilaporkan bukan bahwa NVIDIA memasang chip di dalam rudal atau menjual GPU langsung kepada militer Iran. GPU NVIDIA dipakai untuk melatih sistem AI milik perusahaan satelit China, sedangkan teknologi satelit terkait kemudian diperoleh dan digunakan Iran.

CNBC melaporkan berdasarkan dokumen yang ditinjaunya. Financial Times sebelumnya memberitakan transaksi satelit berdasarkan dokumen militer Iran yang bocor. Pemerintah China membantah laporan Financial Times tersebut. 

Karena itu, kita harus membedakan bukti penggunaan GPU dalam penelitian AI dengan keseluruhan klaim tentang rantai pengadaan dan pemanfaatan militernya.

Inilah paradoks teknologi yang sedang kita bicarakan: perangkat komputasi yang sama dapat membantu seorang ilmuwan mengamati perubahan hutan hujan dan membantu institusi militer menganalisis citra wilayah konflik.

Sekarang kita bedah mesinnya.


## Apa Sebenarnya Chip NVIDIA?

Pertama, kita perlu membedakan tiga istilah:
- Chip: komponen elektronik kecil yang berisi rangkaian sirkuit terintegrasi.
- GPU (Graphics Processing Unit): prosesor yang dirancang untuk menangani banyak operasi komputasi secara paralel.
- NVIDIA: perusahaan teknologi yang merancang GPU, sistem komputasi, dan perangkat lunak pendukungnya.

NVIDIA awalnya terkenal melalui teknologi grafis komputer dan permainan video. Namun GPU kemudian berkembang menjadi prosesor komputasi umum yang sangat penting bagi AI dan superkomputer.

Pada 2006, NVIDIA memperkenalkan CUDA, sebuah platform yang memungkinkan peneliti dan pengembang menggunakan kemampuan GPU untuk pekerjaan komputasi ilmiah, bukan hanya menggambar grafik.

Bayangkan ada dua jenis pekerja:

CPU

Seperti seorang ahli strategi yang sangat fleksibel. Ia menangani berbagai macam instruksi, mengatur alur kerja, dan menyelesaikan banyak tugas secara berurutan.

GPU

Seperti ribuan pekerja spesialis yang mengerjakan bagian-bagian kecil dari persoalan besar secara bersamaan.
Misalnya, komputer harus menghitung nilai jutaan piksel dalam sebuah gambar.

CPU dapat mengerjakan tugas itu dengan kemampuan serial dan sejumlah inti pemrosesan. GPU dirancang agar banyak operasi serupa bisa dilakukan secara bersamaan.

Ini disebut parallel computing atau komputasi paralel. Dan AI sangat menyukai pekerjaan semacam ini.


## Apa Isi Chip Itu? Apakah Ada Komputer Mini di Dalamnya?

Jawabannya: ada rangkaian elektronik yang sangat kompleks, tetapi bukan komputer mini lengkap dengan layar, keyboard, atau sistem operasi.

Chip modern dibuat terutama dari silikon yang diproses dengan teknik fabrikasi semikonduktor. Di atas keping silikon itu dibangun miliaran komponen elektronik mikroskopis yang saling terhubung.

Mari kita lihat bagian-bagian utamanya:

A. Transistor: sakelar elektronik yang menjadi fondasi

Transistor adalah komponen elektronik yang dapat mengendalikan aliran listrik. Dalam sirkuit digital, transistor digunakan untuk merepresentasikan dan memproses keadaan biner: 0 dan 1.

Satu transistor bukanlah AI. Bahkan satu juta transistor belum otomatis menjadi kecerdasan buatan. Namun, miliaran transistor yang dirangkai dengan susunan sangat presisi dapat membentuk sistem logika yang luar biasa kompleks.

Transistor dapat disusun menjadi:
- Gerbang logika, seperti AND, OR, dan NOT.
- Rangkaian aritmetika untuk penjumlahan dan perkalian.
- Memori untuk menyimpan data sementara.
- Unit kendali untuk mengatur urutan operasi.
- Jalur komunikasi untuk memindahkan data antarkomponen.

Dengan kata lain, transistor adalah bahan dasar bangunan komputasi digital.

B. Processing cores: tempat perhitungan dilakukan

GPU NVIDIA memiliki banyak unit pemrosesan yang bekerja secara paralel. Dalam arsitektur NVIDIA terdapat kelompok yang disebut Streaming Multiprocessors atau SM.

Di dalamnya terdapat unit pemrosesan yang menjalankan instruksi, termasuk CUDA cores dan, pada GPU tertentu, Tensor Cores.

Tensor Cores dirancang untuk mempercepat operasi matematika berbentuk matriks, yang sangat penting dalam deep learning.

C. Memory: tempat data menunggu dan bergerak

GPU membutuhkan memori berkecepatan tinggi karena prosesor yang sangat cepat akan menjadi tidak efisien apabila terus menunggu data.

Beberapa lapisan memorinya antara lain:
- Register: penyimpanan sangat cepat untuk data yang sedang dihitung.
- Cache: penyimpanan sementara untuk data yang sering digunakan.
- HBM atau GDDR: memori berkapasitas besar dengan bandwidth tinggi, tergantung jenis GPU.

D. Interkoneksi dan pengendali

Bagian ini mengatur bagaimana data bergerak di antara unit pemrosesan, memori, dan perangkat lain.

Sebuah GPU modern bukan hanya kumpulan kalkulator. Ia merupakan sistem komputasi terintegrasi yang harus mengatur aliran data secara efisien.

Dokumentasi arsitektur NVIDIA menjelaskan bahwa GPU terdiri dari unit pemrosesan, hierarki memori, cache, dan sistem eksekusi paralel.


## Bagaimana Chip Itu Bisa Membuat AI Menjadi Pintar?

Ini bagian yang paling menarik. AI modern seperti model bahasa, pengenal wajah, sistem prediksi cuaca, dan pengenal objek menggunakan jaringan matematika yang disebut neural network.

Namanya memang terinspirasi dari jaringan saraf biologis, tetapi cara kerjanya bukan replika otak manusia. Ia merupakan model komputasi matematis.

Mari kita gunakan contoh sederhana. Katakanlah kita ingin mengajari komputer mengenali gambar kucing.

Prosesnya kira-kira seperti ini:
- Komputer menerima gambar yang diubah menjadi angka.
- Angka-angka itu masuk ke jaringan neural.
- Jaringan melakukan serangkaian operasi matematika.
- Hasilnya dibandingkan dengan label yang benar.
- Sistem menghitung kesalahan prediksi.
- Bobot matematis dalam jaringan diperbarui agar prediksi berikutnya lebih baik.
- Proses diulang berkali-kali menggunakan banyak contoh.

Proses belajar tersebut disebut training atau pelatihan model. Ketika model sudah dilatih, ia dapat menerima gambar baru dan membuat prediksi. Ini disebut inference atau inferensi.

Perhatikan perbedaan berikut:

| Training | Inference |
|:-----|:------:|
|Mengajarkan model mengenali pola|Menggunakan pola yang sudah dipelajari|
|Biasanya membutuhkan komputasi besar|Bisa dilakukan dengan perangkat lebih kecil|
|Memperbarui bobot model|Menggunakan bobot yang sudah tersedia|
|Misalnya belajar mengenali kendaraan|Misalnya mengidentifikasi kendaraan dalam gambar baru|

GPU sangat berguna karena operasi matriks dan vektor yang berulang dalam jaringan neural bisa diparalelkan.

Salah satu operasi dasarnya adalah perkalian matriks. Bayangkan jutaan angka harus dikalikan dan dijumlahkan dalam susunan tertentu. GPU dapat membagi pekerjaan itu ke banyak unit pemrosesan.

AI tidak berada di dalam chip sebagai makhluk kecil yang berpikir. Model AI adalah struktur matematika dan parameter yang disimpan dalam memori atau media penyimpanan, lalu dijalankan oleh prosesor.
Chip menyediakan kemampuan untuk menghitungnya.

Ini perbedaan mendasar antara perangkat keras dan perangkat lunak.


## Mengapa Kemampuan Ini Berguna untuk Membaca Citra Satelit?

Sekarang kita kembali ke kasus Iran. Sebuah citra satelit bukan sekadar foto biasa. Ia dapat berisi jutaan piksel, informasi geografis, waktu pengambilan, karakteristik spektral, dan perubahan objek dari satu waktu ke waktu lain.

AI pengenal citra dapat mempelajari pola visual untuk mengelompokkan objek dan mendeteksi perubahan.

Contoh penggunaan sipil:
- Memetakan perubahan tutupan hutan.
- Mengidentifikasi wilayah yang terdampak banjir.
- Memantau pertumbuhan kota.
- Mengamati perubahan garis pantai.
- Memperkirakan kerusakan akibat gempa.
- Membantu pemantauan pertanian.

Dalam konteks militer, teknologi pengenal citra yang sama dapat digunakan untuk analisis pengawasan wilayah dan pengenalan objek yang dianggap relevan secara militer.

Di sinilah dual-use technology muncul: teknologi dengan kegunaan sipil sekaligus potensi penggunaan militer.

Ada batas penting yang perlu kita pahami: AI bisa mengidentifikasi pola visual, tetapi tidak otomatis memahami konteks manusia, status hukum suatu objek, atau apakah suatu tindakan militer dibenarkan.

Sebuah bangunan yang dikenali sebagai objek tertentu tidak otomatis menjadi sasaran militer yang sah. Dan sistem pengenal citra bisa keliru karena resolusi, bayangan, cuaca, perubahan lingkungan, data pelatihan yang bias, atau objek yang tampak mirip.

Kemampuan mengenali objek bukan kemampuan menentukan kebenaran moral.


## Mengapa NVIDIA Begitu Berpengaruh dalam Iilmu Pengetahuan dan Kehidupan Manusia?

Sekarang kita tinggalkan medan perang sebentar. Kita melihat sisi yang membuat teknologi ini begitu berharga bagi peradaban.

A. Kedokteran dan diagnosis penyakit

GPU membantu memproses citra CT scan, MRI, dan mikroskopis. AI dapat membantu dokter menemukan pola yang sulit terlihat, melakukan segmentasi jaringan, dan menganalisis data medis dalam skala besar.

Dalam riset biologi, AI juga membantu mempelajari struktur protein dan merancang kandidat molekul obat.

B. Penemuan obat dan bioteknologi

Peneliti dapat menggunakan komputasi GPU untuk simulasi molekul, penyaringan kandidat senyawa, prediksi struktur protein, dan penelitian interaksi biologis.

Ini membantu mempercepat tahapan penelitian, meskipun kandidat obat tetap harus melalui pengujian laboratorium dan uji klinis.

C. Cuaca, iklim, dan bencana

GPU membantu menjalankan simulasi atmosfer, arus laut, badai, dan perubahan iklim. Model AI juga dapat membantu memperkirakan pola cuaca dengan menganalisis data historis dan pengamatan baru.

Ini berpotensi membantu peringatan dini banjir, badai, dan cuaca ekstrem.

D. Industri dan robotika

GPU memungkinkan robot memproses informasi dari kamera dan sensor, mengenali lingkungan, serta menjalankan model kendali yang kompleks.

Manfaatnya mencakup pemeriksaan kualitas produk, otomasi pabrik, dan robot pendamping di rumah sakit.

E. Fisika dan astronomi

Komputasi GPU membantu simulasi plasma, dinamika fluida, fenomena astrofisika, dan analisis data teleskop. Peneliti dapat menguji model matematis yang sebelumnya terlalu mahal atau lambat untuk dihitung.

NVIDIA sendiri mendokumentasikan penggunaan platform GPU dan AI untuk penelitian kesehatan, kimia, ilmu material, fisika, serta pemodelan atmosfer. Tentu, klaim manfaat dari produsen tetap perlu dibaca bersama hasil penelitian independen.

Bayangkan, teknologi komputasi yang membantu peneliti menemukan kandidat obat baru juga dapat digunakan untuk menganalisis citra wilayah konflik. Bukan karena chip itu mempunyai niat, melainkan karena kemampuan matematisnya dapat diterapkan pada banyak persoalan.


Mengapa Chip Nvidia Sampai Menjadi Persoalan Geopolitik?

Di sinilah kita perlu mengenal A800, chip yang disebut dalam laporan mengenai Iran.

A800 merupakan GPU NVIDIA berbasis arsitektur Ampere yang dikembangkan untuk pasar komputasi pusat data. GPU ini dirancang untuk pekerjaan komputasi intensif, termasuk AI.

Mengapa Amerika Serikat mengatur ekspor chip semacam itu? Karena kemampuan komputasi berkaitan langsung dengan sejumlah kapasitas strategis negara:
- Mengembangkan model AI dalam skala besar.
- Memproses data intelijen dan penginderaan jauh.
- Menjalankan simulasi ilmiah dan militer.
- Mengembangkan teknologi otonom.
-,Mempercepat riset teknologi yang memiliki penggunaan ganda.

Chip berkemampuan tinggi dapat menjadi infrastruktur strategis, bukan sekadar komponen komputer.

Amerika Serikat menerapkan pembatasan ekspor semikonduktor canggih ke China sejak 2022, dengan pengetatan berikutnya. A800 termasuk produk yang kemudian terkena pembatasan ekspor pada 2023.

Namun, jangan salah memahami persoalannya: pembatasan ekspor tidak berarti setiap GPU NVIDIA yang pernah dijual ke China otomatis ilegal. Status legal bergantung pada waktu, spesifikasi produk, tujuan akhir, pihak penerima, dan aturan yang berlaku ketika transaksi berlangsung.

Kasus ini memperlihatkan persoalan end-use dan end-user: barang yang dijual untuk kebutuhan komersial bisa saja akhirnya mendukung sistem dengan penggunaan militer.

Ada satu hal yang sangat penting: GPU tidak harus berada di negara yang menggunakan hasil AI-nya. Model dapat dilatih di pusat data suatu negara, kemudian perangkat lunak atau hasil pemrosesannya digunakan oleh organisasi lain. Inilah sebabnya pengawasan rantai pasok teknologi menjadi begitu rumit.


## Apakah Chip Bisa Berpikir Sendiri dan Membunuh Manusia?

Tidak. Chip bukan entitas yang memiliki kesadaran, kehendak, atau pertimbangan moral.

Namun, ketika GPU menjalankan AI dan AI dihubungkan dengan sensor, jaringan komunikasi, perangkat robotik, atau sistem persenjataan, muncul kemampuan yang jauh lebih serius.

Kita harus membedakan tiga tingkatan:

| Tingkat | Kemampuan |
|:-----|:------:|
|Analisis|Mengolah informasi dan mengenali pola|
|Rekomendasi|Mengusulkan klasifikasi, prediksi, atau tindakan|
|Kendali otomatis|Mengirim perintah kepada sistem fisik sesuai desain dan kewenangannya|

Ketiganya tidak identik.

Sistem pengenal citra satelit yang mengidentifikasi sebuah objek tidak otomatis memiliki kewenangan untuk memutuskan serangan. Keputusan itu bergantung pada manusia, prosedur, dan arsitektur sistem yang menghubungkannya.

Tetapi, semakin banyak tahapan yang diotomatisasi, semakin besar risiko kesalahan dipercepat dan diperluas.

Bayangkan sistem membuat kesalahan klasifikasi. Jika kesalahan itu hanya muncul dalam laporan analitis, dampaknya mungkin masih bisa diperiksa. Jika hasilnya langsung diteruskan ke sistem operasional tanpa verifikasi manusia yang memadai, konsekuensinya bisa jauh lebih berat.

Dalam hukum humaniter internasional, prinsip pembedaan antara kombatan dan warga sipil, proporsionalitas, serta tindakan pencegahan tetap berlaku. Teknologi tidak menghapus tanggung jawab manusia dan negara.


## Apa Sebenarnya yang Membuat Chip Ini Begitu Hebat?

Keunggulan GPU bukan terletak pada kemampuannya memahami dunia seperti manusia, melainkan pada kemampuannya mengolah representasi matematis dunia dalam skala dan kecepatan yang sangat besar.

Perhatikan tiga lapisan kecerdasan komputasi ini:

1. Perangkat keras

Transistor, sirkuit, unit pemrosesan, memori, dan interkoneksi.
Inilah fondasi fisiknya.

2. Perangkat lunak dan model AI

Algoritma, jaringan neural, parameter, data, dan instruksi.
Inilah struktur matematis yang dijalankan.

3. Tujuan dan keputusan manusia

Kedokteran, pendidikan, penelitian, industri, pengawasan, atau operasi militer.
Inilah yang menentukan bagaimana kemampuan itu digunakan.

Jika salah satu lapisan berubah, hasil akhirnya dapat berubah drastis. GPU yang sama dapat menjalankan simulasi molekul untuk membantu penelitian kanker atau menjalankan model pengenalan citra yang digunakan dalam sistem pengawasan militer.

Chip tidak memilih tujuan tersebut. Manusia dan institusi yang menentukan penggunaannya.


## Masa Depan Manusia Tidak Hanya Ditentukan oleh Kecanggihan Chip, tetapi Juga oleh Tata Kelola Teknologi

Ada tiga paradoks besar yang layak kita renungkan. Pertama, paradoks pengetahuan. Semakin besar kemampuan manusia mengolah informasi, semakin besar pula kapasitasnya untuk menghasilkan pengetahuan maupun menyalahgunakannya.

Kedua, paradoks efisiensi. Otomatisasi dapat mengurangi waktu yang dibutuhkan untuk penelitian dan pekerjaan manusia, tetapi dalam konteks militer, otomatisasi juga dapat mempercepat proses kekerasan.

Ketiga, paradoks kendali. Manusia menciptakan mesin untuk memperluas kemampuan manusia, tetapi ketika sistem semakin kompleks, manusia dapat kesulitan memahami, mengawasi, dan mempertanggungjawabkan seluruh prosesnya.

Pertanyaan paling penting bukan sekadar apakah NVIDIA akan membuat chip yang semakin cepat. Pertanyaan yang lebih mendasar adalah: siapa yang menguasai kapasitas komputasi itu, untuk tujuan apa, dengan pengawasan seperti apa, dan siapa yang bertanggung jawab ketika penggunaannya mencelakakan manusia?


Kemajuan teknologi seharusnya memperluas kemungkinan hidup, bukan mempersempit nilai kehidupan manusia menjadi sekadar data, koordinat, dan objek yang dapat diklasifikasikan.

Dan itu,  adalah alasan mengapa pembicaraan tentang semikonduktor sesungguhnya bukan hanya pembicaraan tentang elektronika. Ini juga pembicaraan tentang filsafat ilmu, etika, ekonomi politik, keamanan internasional, dan masa depan peradaban. 

Silikon tidak memiliki moralitas. Tetapi peradaban yang menciptakan dan menggunakan silikon wajib memilikinya. 

<br><br>
**Referensi**

NVIDIA. (n.d.). CUDA C++ Programming Guide. Dokumentasi CUDA NVIDIA⁠.

NVIDIA. (n.d.). GPU Performance Background User’s Guide. Arsitektur dan kinerja GPU⁠.

NVIDIA. (n.d.). AI for Science. Penerapan AI dalam ilmu pengetahuan⁠.

NVIDIA. (n.d.). AI Platforms for Healthcare and Life Sciences. AI untuk kesehatan dan biologi⁠.

CNBC. (2026, December 3). Nvidia’s chips helped train a Chinese satellite’s AI. Then Iran used it to attack the U.S. Laporan investigasi CNBC⁠.

Anadolu Agency. (2026, December 3). Nvidia chips trained AI for Chinese satellite network linked to Iranian strikes on US bases: Report. Laporan Anadolu Agency⁠.
