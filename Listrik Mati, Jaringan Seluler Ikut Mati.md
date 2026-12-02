# Listrik Mati, Jaringan Seluler Ikut Mati: Di mana Tanggung Jawab Operator?
![listrik padam](images/IMG_4911.jpeg)
*Ilustrasi (Pic: Rita Mf Jannah & Meta AI).*

<br><br>
***Jangan sampai masyarakat membayar layanan digital abad ke-21, tetapi setiap listrik padam dipaksa menjalani kehidupan komunikasi abad ke-19***
<br><br>

Listrik padam bukan alasan untuk membenarkan komunikasi seluler ikut mati. Itu justru menguji apakah operator benar-benar merancang jaringan untuk menghadapi gangguan, atau hanya merancang jaringan agar berfungsi ketika semua fasilitas pendukung sedang sehat.

Ada persoalan yang lebih besar daripada baterai BTS, yaitu ketahanan infrastruktur telekomunikasi sebagai layanan publik yang sangat vital.

Wi-Fi rumah mati ketika listrik padam, tetapi ponsel seharusnya masih bisa menggunakan jaringan seluler. Keduanya merupakan infrastruktur yang berbeda. Namun, jaringan seluler juga membutuhkan listrik. Dan di sinilah persoalan teknis serta tanggung jawab operator bertemu.

Kalau benar-benar tidak ada sinyal, kita perlu menyelidiki kegagalan radio access network atau site BTS. Kalau sinyal ada tetapi internet mati, penyelidikannya bisa bergeser ke transmisi, core network, atau kapasitas jaringan.

Kita bedah sampai ke ruang mesin, ya. 


## Wi-Fi Mati, Sinyal Seluler Ikut Mati?

Bayangkan jaringan komunikasi sebagai sebuah sistem bertingkat: ponsel pengguna (menerima dan mengirim sinyal radio) BTS / Base Transceiver Station (pemancar dan penerima sinyal seluler), jaringan transmisi (fiber optik, microwave, dan perangkat agregasi),  Core Network dan pusat data (mengatur autentikasi, panggilan, SMS, dan koneksi internet). Seluruh rantai itu membutuhkan pasokan energi.

Sementara Wi-Fi rumah bergantung pada router dan ONT/modem yang biasanya memperoleh listrik langsung dari rumah. Kalau listrik padam dan perangkat itu tidak punya UPS, Wi-Fi langsung berhenti.

Tetapi ponsel memiliki baterai sendiri. Ia tetap bisa beroperasi selama BTS dan jaringan operator di belakangnya masih aktif.  Jadi, padamnya listrik rumah tidak semestinya otomatis berarti hilangnya sinyal seluler.


## Mengapa BTS Tidak Cukup Diberi Baterai?

BTS lazimnya mempunyai beberapa lapisan pasokan daya:

| Komponen | Fungsi |
|:-----|:------:|
|PLN|Sumber listrik utama|
|Baterai/UPS|Menjembatani gangguan listrik sementara|
|Genset|Menyediakan daya dalam durasi lebih panjang|
|ATS|Mengalihkan sumber daya secara otomatis|
|Panel surya dan baterai|Alternatif atau pelengkap di lokasi tertentu|

Dokumen teknis proyek telekomunikasi di Indonesia yang dipublikasikan melalui Japan Credit Mechanism menjelaskan bahwa BTS di area dengan jaringan listrik tidak andal menggunakan baterai dan genset. 

Bahkan, untuk lokasi off-grid tertentu, digunakan dua genset secara bergantian sebagai redundansi. Artinya, teknologi untuk menghadapi pemadaman sebenarnya sudah dikenal dan diterapkan.

Tetapi ada masalah: baterai bukan sumber listrik tanpa batas. Daya tahan baterai ditentukan oleh:
- Kapasitas baterai dalam kWh atau Ah.
- Beban perangkat BTS.
- Usia dan kondisi kesehatan baterai.
- Suhu lingkungan.
- Efisiensi sistem kelistrikan.
- Jumlah perangkat yang beroperasi.

Misalnya, baterai dengan kapasitas efektif 10 kWh dan beban 2 kW secara teoritis hanya dapat menyuplai beban selama lima jam. Dalam praktik, durasinya bisa lebih pendek karena rugi daya dan batas pengosongan baterai.

Maka, kalau operator hanya mengandalkan baterai untuk menghadapi pemadaman panjang, itu bukan strategi ketahanan jangka panjang. Itu sekadar membeli waktu.


## Gangguan Listrik Pernah Melumpuhkan Jaringan Seluler Indonesia Secara Luas

Kita tidak perlu berteori terlalu jauh. Ada catatan historis yang menarik.

Pada pemadaman listrik besar 4 Agustus 2019 di Jabodetabek, Banten, dan sebagian Jawa Barat, Menkominfo saat itu menyampaikan bahwa hanya sekitar 25% BTS yang masih beroperasi setelah gangguan berlangsung.

Sebagian BTS yang memiliki UPS hanya mampu bertahan sekitar tiga sampai empat jam. BTS yang masih beroperasi antara lain berada di lokasi dengan dukungan genset.

Kemudian, pada banjir Jabodetabek Januari 2020, Kominfo menjelaskan bahwa sejumlah BTS sempat bertahan menggunakan backup power. Namun, layanan kembali terganggu ketika daya cadangan habis dan tim teknis mengalami kesulitan mengakses lokasi yang terendam banjir.

Ada pula contoh yang lebih baru. Pada 2 Mei 2025, pemadaman listrik luas di Bali berdampak terhadap jaringan Telkomsel. Operator menyatakan mengerahkan mobile backup power ke 480 BTS. Gangguan juga mencakup infrastruktur Sistem Komunikasi Kabel Laut (SKKL).

Perhatikan satu detail penting: gangguan tidak hanya terjadi pada BTS, tetapi juga dapat menyentuh infrastruktur transmisi. Inilah alasan mengapa memasang baterai di setiap menara saja tidak otomatis menyelesaikan persoalan.


## Masalah yang Lebih Serius: BTS Hidup Belum Tentu Jaringan Berfungsi

Misalkan sebuah BTS memiliki genset dan baterainya penuh. BTS itu masih menyala ketika PLN padam, itu bagus.

Namun, bagaimana jika perangkat fiber optik yang menghubungkan BTS tersebut dengan jaringan utama kehilangan listrik? Atau perangkat agregasi di wilayah tersebut mati?
Atau jalur transmisi mengalami kerusakan?

Hasilnya: BTS bisa tetap memancarkan sinyal radio, tetapi tidak mampu meneruskan komunikasi ke jaringan operator. Ada istilah teknis untuk ini: backhaul failure.

Kita juga perlu memahami beberapa jenis kegagalan:

| Titik kegagalan | Dampak |
|:-----|:------:|
|BTS kehilangan daya|Ponsel kehilangan sinyal dari site tersebut|
|Perangkat transmisi mati|BTS mungkin hidup, tetapi tidak terhubung ke jaringan utama|
|Node agregasi mati|Banyak BTS dapat kehilangan koneksi sekaligus|
|Core network terganggu|Layanan dapat terganggu secara luas|
|Kapasitas jaringan penuh|Sinyal ada, tetapi internet sangat lambat atau gagal|

Jadi, ketika ponsel menunjukkan tidak ada sinyal, penyebabnya tidak selalu baterai BTS habis. Bisa jadi ada kegagalan pada komponen lain dalam rantai jaringan. 

Dan operator seharusnya memiliki kemampuan untuk mengetahui titik kegagalan tersebut melalui sistem pemantauan jaringan.


## Apakah Telkomsel Memang Punya Kewajiban untuk Mengantisipasi Gangguan?

Peraturan Menteri Komunikasi dan Informatika Nomor 5 Tahun 2021 tentang Penyelenggaraan Telekomunikasi mengatur kewajiban penyelenggara telekomunikasi, termasuk pelaporan gangguan layanan secara near real-time.

Pasal 220 mengatur pelaporan gangguan, termasuk critical alarm dan major alarm. Peraturan itu juga mendefinisikan gangguan pada core network dan perangkat pengendali jaringan yang dapat menyebabkan terputusnya layanan pelanggan.

Namun, kita harus cermat membedakan dua hal:
- Kewajiban memantau dan melaporkan gangguan.
- Standar teknis ketahanan daya cadangan yang harus dipenuhi setiap BTS.
- Keduanya bukan hal yang sama.

Dari ketentuan yang ditelusuri, kita tidak akan mengklaim bahwa peraturan tersebut mewajibkan setiap BTS Telkomsel memiliki baterai yang mampu bertahan, misalnya, 12 atau 24 jam. Angka semacam itu perlu dibuktikan melalui standar teknis yang memang berlaku.

Tetapi tidak adanya angka yang dapat kita tunjukkan di sini juga tidak berarti operator bebas mengabaikan ketahanan jaringan. Operator tetap harus mempertanggungjawabkan kualitas layanan sesuai ketentuan penyelenggaraan telekomunikasi.


## Kalau Telkomsel Merupakan Pemain Besar, Apa yang Semestinya Dituntut?

Kapasitas operator besar bukan sekadar jumlah BTS, jumlah pelanggan, luas cakupan, atau kecepatan internet ketika kondisi normal.

Kapasitas operator juga harus diukur dari kemampuannya mempertahankan layanan ketika infrastruktur lain mengalami kegagalan.
Dalam rekayasa jaringan, ini disebut resilience.

Ada beberapa pendekatan yang seharusnya menjadi perhatian:

1. Backup power berlapis

Baterai, genset otomatis, cadangan bahan bakar, dan sistem pemantauan kondisi baterai. Bukan sekadar menunggu baterai habis.

2. Diversifikasi sumber energi

Menggabungkan listrik PLN, genset, baterai, dan energi surya sesuai karakteristik lokasi.

3. Redundansi transmisi

Jalur fiber alternatif, microwave backup, serta perangkat jaringan yang tidak bergantung pada satu titik kegagalan.

4. Mobile backup power dan mobile BTS

Genset bergerak dan unit BTS portabel harus tersedia untuk memulihkan layanan ketika lokasi permanen mengalami kerusakan.

5. Pemantauan dan transparansi

Operator harus mampu menunjukkan lokasi terdampak, durasi gangguan, penyebab teknis, waktu pemulihan, dan langkah pencegahan.

Satu hal lagi, operator perlu memperhitungkan bahwa saat listrik padam, masyarakat berbondong-bondong beralih dari Wi-Fi ke jaringan seluler. Akibatnya, jumlah pengguna yang mengakses BTS yang masih hidup bisa melonjak drastis.

BTS yang secara teknis masih berfungsi belum tentu sanggup menampung seluruh trafik. Jadi, ketahanan energi harus berjalan bersama ketahanan kapasitas jaringan.


## Ketergantungan Masyarakat terhadap Komunikasi Sudah Terlalu Besar untuk Diperlakukan sebagai Layanan Biasa

Coba kita hitung apa yang terputus ketika listrik dan jaringan seluler mati bersamaan.
- Masyarakat tidak dapat menghubungi keluarga.
- Komunikasi darurat terhambat.
- Pengemudi transportasi daring kehilangan konektivitas.
- Transaksi digital dan perbankan terganggu.
- Pelaku usaha kehilangan saluran komunikasi dengan pelanggan.
- Informasi bencana dan keadaan darurat sulit disebarkan.
- Pelayanan kesehatan yang bergantung pada sistem digital dapat mengalami hambatan.

Dalam konteks ini, jaringan telekomunikasi bukan sekadar fasilitas hiburan untuk membuka Instagram atau menonton video. Ia telah menjadi infrastruktur sosial dan ekonomi.

Bahkan, ketika terjadi bencana, komunikasi merupakan salah satu komponen penting dalam koordinasi penyelamatan manusia. Karena itu, ketahanan telekomunikasi seharusnya dirancang berdasarkan skenario terburuk yang masuk akal, bukan hanya berdasarkan kondisi operasional sehari-hari.


Apa yang Seharusnya Kita Tuntut dari Telkomsel dan Regulator?

Pertanyaan publik tidak boleh berhenti pada:
Mengapa sinyal hilang ketika listrik padam?

Pertanyaan yang lebih substantif adalah:
Berapa persen BTS yang memiliki baterai cadangan dan berapa lama ketahanan aktualnya?
Berapa persen BTS yang dilengkapi genset otomatis?
Apakah genset memiliki persediaan bahan bakar yang memadai untuk pemadaman panjang?
Apakah jalur transmisi mempunyai rute alternatif?
Berapa lama waktu pemulihan rata-rata setelah gangguan listrik?
Apakah regulator mengaudit ketahanan daya dan transmisi secara independen?
Apakah laporan gangguan dapat diakses masyarakat secara transparan?

Dan yang paling penting: apakah ketahanan jaringan benar-benar menjadi indikator kinerja operator, bukan sekadar materi promosi?

Kita tidak bisa langsung menyimpulkan bahwa setiap kehilangan sinyal ketika listrik padam merupakan kelalaian Telkomsel. Bencana, kerusakan fisik, banjir, dan gangguan pada infrastruktur transmisi bisa menimbulkan kegagalan berantai.

Namun, sebaliknya, operator juga tidak dapat menganggap penjelasan “listrik PLN padam, baterai habis” sebagai jawaban final yang otomatis membebaskan mereka dari pertanggungjawaban.

Penyebab gangguan harus dijelaskan. Kesiapan sistem harus diuji. Kelemahan desain harus diperbaiki.


Konsumen Tidak Sedang Membeli Sinyal yang Hanya Hidup saat PLN Sehat

Dalam rekayasa infrastruktur, pemadaman listrik bukan kejadian yang tidak pernah terpikirkan. Ia merupakan salah satu skenario kegagalan yang seharusnya masuk ke dalam desain sistem.

Baterai adalah lapisan pertama. Genset adalah lapisan berikutnya. Redundansi transmisi dan jaringan adalah lapisan berikutnya lagi.

Kalau satu kegagalan listrik membuat seluruh komunikasi suatu wilayah terputus, pertanyaan yang layak diajukan bukan hanya mengapa PLN padam, tetapi juga mengapa sistem telekomunikasi tidak mampu mempertahankan layanan.

Semakin besar ketergantungan masyarakat kepada sebuah jaringan, semakin besar pula tanggung jawab operator untuk memastikan jaringan tersebut tidak mudah tumbang. Dominasi pasar tidak otomatis membuktikan kualitas ketahanan. Jumlah pelanggan yang besar juga tidak otomatis berarti infrastruktur tahan krisis.

Jangan sampai masyarakat membayar layanan digital abad ke-21, tetapi setiap listrik padam dipaksa menjalani kehidupan komunikasi abad ke-19. 

<br><br>
**Referensi**

1. Kementerian Komunikasi dan Informatika Republik Indonesia. (2021). Peraturan Menteri Komunikasi dan Informatika Nomor 5 Tahun 2021 tentang Penyelenggaraan Telekomunikasi. JDIH Kementerian Komunikasi dan Digital. Dokumen peraturan resmi⁠.

2. Japan Credit Mechanism. (n.d.). Explanatory note about power system configuration of BTS. Dokumen teknis konfigurasi daya BTS⁠.

3. ANTARA News. (2019, August 5). Jaringan seluler melemah, Menkominfo: Semua bergantung pada listrik. Baca laporan⁠.

4. ANTARA News. (2019, August 5). Menkominfo: Hanya 25 persen BTS beroperasi saat listrik PLN padam. Baca laporan⁠.

5. Kementerian Komunikasi dan Informatika Republik Indonesia. (2020, January 3). Siaran Pers No. 01/HM/KOMINFO/01/2020 tentang dampak bencana banjir Jabodetabek terhadap infrastruktur dan layanan telekomunikasi. Baca siaran pers⁠.

6. ANTARA News. (2025, May 3). Telkomsel “backup power” hingga 480 BTS di Bali saat listrik padam. Baca laporan⁠.
