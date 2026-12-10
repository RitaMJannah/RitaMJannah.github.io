# Dari Pasir Menjadi AI (Bagian 1): Bagaimana AI Dirancang dan Dibuat?
![AI](images/IMG_4996.jpeg)
*Ilustrasi (Sumber gambar: Rita Mf Jannah & Grok AI).*

<br><br>
***AI bukan satu mesin yang tiba-tiba menjadi cerdas. AI adalah hasil integrasi banyak lapisan teknologi, masing-masing dibangun melalui penemuan ilmiah, rekayasa, dan kerja manusia***
<br><br>

Kali ini kita mundur jauh ke belakang, sebelum ada ChatGPT, sebelum ada model bahasa, bahkan sebelum sebaris kode AI ditulis. 

Kita akan mengikuti perjalanan panjang dari pasir kuarsa menjadi chip, dari chip menjadi mesin komputasi, dari algoritma menjadi kecerdasan buatan, lalu dari laboratorium menjadi produk yang bisa diajak berdiskusi sampai tengah malam. 

Peta Besar Perjalanan:
- Fondasi matematika dan ilmu komputer
(Logika, aljabar linear, probabilitas, algoritma, dan pemrograman.)
- Merancang AI
(Menentukan masalah, memilih arsitektur, dan merancang model.)
- Membuat chip
(Dari silikon, transistor, sirkuit, desain chip, hingga fabrikasi semikonduktor.)
- Membangun infrastruktur komputasi
(GPU, memori, server, jaringan, pusat data, dan sistem penyimpanan.)
- Melatih model AI
(Data, tokenisasi, neural network, optimasi, dan pembelajaran.)
- Menyelaraskan dan menguji AI
(Fine-tuning, evaluasi, keselamatan, dan pengujian kualitas.)
- Mengubah AI menjadi produk
(Aplikasi, antarmuka, API, sistem inferensi, keamanan, dan layanan pengguna.)

Satu hal penting sebelum kita mulai, perusahaan pembuat AI tidak selalu membuat chipnya sendiri. 

Ada perusahaan yang mendesain chip, perusahaan lain yang memproduksinya, perusahaan lain lagi yang membangun server, dan perusahaan AI yang menggunakan seluruh ekosistem tersebut. Ini adalah industri dengan rantai pasok yang sangat kompleks.


## Sebelum Membuat AI, Manusia Harus Memahami Komputer

AI tidak muncul dari ruang hampa. Ia berdiri di atas tiga fondasi utama:

1.  Matematika

AI modern sangat bergantung pada beberapa cabang matematika.

| Cabang | Fungsinya dalam AI |
|:-----|:------:|
|Aljabar linear|Mengolah vektor dan matriks|
|Kalkulus|Menghitung perubahan parameter|
|Probabilitas|Memodelkan ketidakpastian|
|Statistik|Menganalisis data dan hasil|
|Optimasi|Mencari parameter model terbaik|

Contohnya, ketika AI memproses kalimat, representasi kata dan konteksnya dapat diubah menjadi kumpulan angka dalam bentuk vektor.

Misalnya, kata-kata bukan lagi sekadar simbol:
- kucing
- manusia
- makan
- tidur

Dalam sistem numerik, setiap token memiliki representasi matematis yang dapat diproses bersama representasi token lainnya.

Komputer tidak memahami kata seperti manusia memahami kata. Ia mengolah representasi numerik dan hubungan matematis yang dipelajari dari data.

2.  Ilmu komputer

Di sini manusia mengembangkan:
- Algoritma: instruksi untuk menyelesaikan masalah.
- Struktur data: cara menyimpan dan mengatur informasi.
- Arsitektur komputer: bagaimana perangkat keras bekerja.
- Sistem operasi: bagaimana sumber daya komputer dikelola.
- Bahasa pemrograman: cara manusia memberikan instruksi kepada mesin.

3. Ilmu pembelajaran mesin

Inilah titik ketika komputer tidak hanya menjalankan aturan yang ditulis secara eksplisit, tetapi juga mempelajari pola dari data.

Contoh sederhana adalah Program tradisional: Jika suhu di atas 30°C, tampilkan pesan panas.

Machine learning: Berikan ribuan contoh kondisi cuaca, lalu latih sistem untuk mempelajari pola yang berkaitan dengan suhu dan kategori cuaca.

Perbedaan mendasarnya adalah sumber aturan. Pada pemrograman tradisional, aturan ditentukan programmer. Pada machine learning, sebagian pola keputusan dipelajari dari data melalui proses pelatihan.


## Bagaimana Manusia Merancang AI?

Sebelum AI dilatih, para peneliti dan insinyur harus menentukan apa yang hendak dibangun.

AI Misalnya:
- AI untuk mengenali wajah.
- AI untuk menerjemahkan bahasa.
- AI untuk mendiagnosis pola pada citra medis.
- AI untuk menghasilkan gambar.
- AI untuk memahami dan menghasilkan bahasa manusia.

Kemudian mereka memilih pendekatan komputasinya.


## Apa itu Neural Network?

Neural network adalah model komputasi yang terinspirasi secara longgar oleh jaringan neuron biologis. Namun, jaringan saraf buatan bukan replika otak manusia. Model ini terdiri atas unit-unit komputasi yang terhubung melalui parameter numerik.

Setiap koneksi memiliki bobot (weight). Model belajar dengan menyesuaikan bobot tersebut agar hasil prediksinya semakin mendekati target pelatihan.

Contohnya, model diberi gambar kucing. Pada awalnya, prediksinya mungkin salah. Setelah banyak contoh dan proses pembaruan parameter, model dapat mempelajari pola visual yang berguna untuk mengenali kucing.


## Lalu Bagaimana dengan Transformer?

Ini bagian yang sangat penting untuk memahami AI.

Pada 2017, peneliti memperkenalkan arsitektur Transformer melalui makalah Attention Is All You Need. Transformer menggunakan mekanisme attention untuk mempelajari hubungan antarbagian dalam suatu urutan data.

Dalam model bahasa, mekanisme ini membantu sistem memperhitungkan konteks. Misalnya: “Bank itu berada di tepi sungai.” Kata bank memiliki makna berbeda dari: “Saya menyimpan uang di bank.” Model harus mempelajari hubungan antarkata agar dapat menghasilkan representasi kontekstual yang sesuai.

Manusia merancang struktur matematis dan komputasional yang akan menjadi mesin pembelajaran. Namun, struktur tersebut belum menjadi AI yang terlatih. Masih dibutuhkan perangkat keras dan data.


## Bagaimana Chip AI Dibuat?

Nah, sekarang kita masuk ke bagian yang paling menarik: bagaimana manusia membuat benda kecil yang memungkinkan komputasi AI berlangsung dalam skala luar biasa besar.

Bayangkan seluruh kecerdasan komputasional AI sebagai sebuah kota. Chip adalah kawasan industri tempat jutaan hingga miliaran operasi matematika dikerjakan.
Tetapi chip tidak dibuat dengan cara menuangkan logam ke dalam cetakan. Prosesnya jauh lebih rumit.

1. Bahan dasarnya: silikon

Silikon merupakan unsur kimia yang banyak digunakan dalam industri semikonduktor. Bahan bakunya dapat diperoleh dari silika, yang terdapat antara lain dalam pasir kuarsa.
Namun, pasir biasa tidak bisa langsung dijadikan chip.

Proses awalnya meliputi:
- Memurnikan silikon hingga tingkat kemurnian sangat tinggi.
- Membentuk silikon menjadi kristal tunggal.
- Memotong kristal menjadi lempengan tipis yang disebut wafer.
- Memoles wafer hingga permukaannya sangat rata.
- Memproses wafer menjadi rangkaian elektronik.

Wafer adalah fondasi fisik tempat banyak chip diproduksi sekaligus.

2. Transistor: sakelar mungil yang membangun komputer

Transistor merupakan komponen elektronik yang dapat mengendalikan aliran listrik. Dalam prosesor modern, transistor menjadi elemen dasar untuk membangun rangkaian logika dan komputasi.

Komputer bekerja dengan sistem biner:
- 0: keadaan logika rendah.
- 1: keadaan logika tinggi.

Kombinasi transistor membentuk gerbang logika, seperti AND, OR, dan NOT. 

Gerbang-gerbang ini kemudian disusun menjadi rangkaian yang dapat melakukan operasi aritmetika, menyimpan informasi, dan mengendalikan proses komputasi.

Inilah salah satu keajaiban rekayasa manusia: operasi matematika yang sangat kompleks dapat dibangun dari komponen elektronik yang sangat kecil.

3. Bagaimana transistor dibuat di atas wafer?

Salah satu proses utamanya adalah fotolitografi (photolithography).

Secara sederhana, prosesnya seperti ini:
- Wafer diberi lapisan bahan peka cahaya bernama photoresist.
- Cahaya dengan pola tertentu diarahkan melalui sistem optik atau sistem litografi.
- Pola tersebut dipindahkan ke lapisan bahan pada wafer.
- Bagian tertentu dihilangkan melalui proses pengembangan dan etsa (etching).
- Material ditambahkan atau dimodifikasi untuk membentuk struktur transistor.
- Proses berulang berkali-kali untuk membangun berbagai lapisan sirkuit.

Litografi EUV (extreme ultraviolet) menggunakan cahaya dengan panjang gelombang sekitar 13,5 nanometer untuk membantu membentuk pola yang sangat kecil.

Ini bukan sekadar soal membuat transistor sekecil mungkin. Insinyur juga harus mengendalikan kebocoran arus, panas, kecepatan, konsumsi energi, dan tingkat kegagalan produksi.

4. Siapa yang mendesain dan siapa yang memproduksi chip?

Ini perbedaan penting dalam industri semikonduktor.

| Perusahaan | Peran utama |
|:-----|:------:|
|NVIDIA|Mendesain GPU dan sistem komputasi AI|
|AMD|Mendesain CPU dan GPU|
|Intel|Mendesain serta memproduksi berbagai chip|
|TSMC|Memproduksi chip untuk banyak perusahaan|
|ASML|Membuat mesin litografi canggih|

Model bisnisnya bisa berbeda:
- Fabless: perusahaan mendesain chip, tetapi tidak memiliki pabrik fabrikasi sendiri.
- Foundry: perusahaan memproduksi chip berdasarkan desain pelanggan.
- Integrated Device Manufacturer (IDM): perusahaan yang mengintegrasikan kegiatan desain dan manufaktur dalam bisnisnya.

Contohnya, NVIDIA mendesain GPU, sementara fabrikasi chip canggihnya banyak bergantung pada foundry seperti TSMC.

5. Setelah wafer selesai, apakah chip langsung bisa dipakai?

Belum! Wafer harus melalui pengujian, pemotongan menjadi keping-keping chip (dicing), pemasangan ke dalam kemasan (packaging), lalu pengujian kembali.

Pada produk AI kelas atas, advanced packaging menjadi sangat penting. GPU dapat dipadukan dengan memori berkecepatan tinggi seperti HBM (High Bandwidth Memory).

Mengapa? Karena GPU bukan hanya membutuhkan kemampuan menghitung. Ia juga harus menerima dan mengirim data dalam jumlah sangat besar dengan cepat.
Di sinilah persoalan memory bandwidth menjadi krusial.

Chip AI bukan sekadar prosesor yang lebih cepat. Ia adalah hasil rekayasa terpadu antara transistor, sirkuit, memori, pengemasan, dan sistem pendinginan.


(BERSAMBUNG BAGIAN 2…)

<br><br>
**Referensi**

Vaswani, A., et al. (2017). Attention Is All You Need. Advances in Neural Information Processing Systems, 30.

Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press.

Hennessy, J. L., & Patterson, D. A. (2019). Computer Architecture: A Quantitative Approach (6th ed.). Morgan Kaufmann.

Sze, S. M., Li, Y., & Ng, K. K. (2021). Physics of Semiconductor Devices (4th ed.). Wiley.

Plummer, J. D., Deal, M. D., & Griffin, P. B. (2000). Silicon VLSI Technology: Fundamentals, Practice and Modeling. Prentice Hall.

Patterson, D., & Hennessy, J. (2021). Computer Organization and Design RISC-V Edition (2nd ed.). Morgan Kaufmann.
