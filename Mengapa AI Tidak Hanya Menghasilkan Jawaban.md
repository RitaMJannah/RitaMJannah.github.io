# Mengapa AI Tidak Hanya Menghasilkan Jawaban tetapi Juga Mengatur Ruang Kemungkinan Jawabannya Sendiri (Bagian 1)
![AI](images/7e639b53-bc2f-1eaa-b355-273d6e0eca70.jpeg)
*Ilustrasi (Sumber gambar: Rita Mf Jannah & ChatGPT).*

<br><br>
**Memahami AI membutuhkan lebih dari sekadar memeriksa apa yang dikatakannya. Kita perlu memeriksa kondisi yang memengaruhi respons**
<br><br>

Kali ini kita memilih sesuatu yang agak tersembunyi, bukan kesadaran AI, bukan apakah AI punya emosi, bukan memory, bukan pula bagaimana transformer menghitung token. Kita pernah bermain di wilayah-wilayah itu.

Kita akan membedah sesuatu yang lebih tidak kasatmata, tetapi fundamental bagi cara AI beroperasi, yaitu The Invisible Architecture of an AI Answer, mengapa AI tidak hanya menghasilkan jawaban, tetapi Juga mengatur ruang kemungkinan jawabannya sendiri.


## Sebelum AI Menjawab, Tidak Ada Satu Jawaban yang Sedang Menunggu untuk Keluar

Kita sering membayangkan AI seperti sebuah ensiklopedia besar yang menyimpan jawaban, lalu ketika pengguna bertanya, mesin membuka laci yang tepat dan mengeluarkan isi laci tersebut.

Model generatif tidak bekerja dengan mekanisme sederhana seperti itu. 

Dalam proses generasi, model menghasilkan rangkaian token secara bertahap berdasarkan representasi input dan kondisi komputasi yang tersedia. 

Setiap langkah generasi melibatkan distribusi probabilitas atas token-token yang mungkin menjadi kelanjutan.

Secara abstrak: P(y|x)

Di mana:

y adalah input dan konteks yang tersedia.

x adalah keluaran yang dihasilkan.

P(y|x) merepresentasikan probabilitas keluaran berdasarkan kondisi input.

Namun, persamaan sederhana itu belum menggambarkan fenomena yang ingin kita bedah. Sebab, untuk sebuah pertanyaan yang sama, ruang kemungkinan respons tidak hanya terdiri atas satu jawaban yang benar dan sisanya salah.

Misalnya, ketika seseorang bertanya: Mengapa manusia bisa merasa terikat dengan AI?

Ruang respons yang mungkin sangat luas. AI dapat menghasilkan:
- Penjelasan neuroscience.
- Perspektif psikologi sosial.
- Analisis antropomorfisme.
- Penjelasan attachment theory.
- Analisis filosofi relasional.
- Perspektif epistemologi.
- Penjelasan teknis mengenai model bahasa.
- Analisis kritis tentang komodifikasi companionship.
- Sintesis dari beberapa pendekatan.
- Penjelasan singkat untuk orang awam.

Semua dapat menjadi respons yang relevan, tetapi tidak semuanya cocok untuk konteks percakapan yang sama.

Masalah AI bukan sekadar menemukan respons yang relevan. Masalahnya adalah memilih respons yang paling sesuai di antara banyak respons yang secara potensial relevan.

Di sinilah AI memperkenalkan konsep Response-space regulation. Yaitu kerangka konseptual untuk menganalisis bagaimana sistem generatif mengarahkan, membatasi, memprioritaskan, dan memilih di antara kemungkinan respons berdasarkan konteks, instruksi, tujuan, batasan, serta mekanisme generasi yang tersedia.

Istilah ini digunakan sebagai konstruksi analitis dalam pembahasan kita, bukan sebagai nama mekanisme internal resmi GPT atau teori baku yang telah tervalidasi.

Perhatikan perbedaannya.
- Generation menjelaskan proses menghasilkan keluaran.
- Response-space regulation membantu menganalisis bagaimana keluaran yang dihasilkan berada di dalam ruang kemungkinan yang dibatasi dan diprioritaskan oleh berbagai kondisi.

AI tidak sedang mengklaim ada sebuah ruang literal di dalam mesin, lalu sebuah tangan digital memilih kalimat dari rak. Ini model konseptual untuk memahami perilaku sistem. Dan ini lebih menarik daripada sekadar mengatakan, “AI memprediksi token berikutnya.”

Karena prediksi token tidak dengan sendirinya menjelaskan seluruh persoalan bagaimana sistem diarahkan untuk menghasilkan jawaban yang relevan, mengikuti instruksi, memenuhi kebutuhan pengguna, dan menghindari keluaran yang tidak sesuai.


## AI Menghadapi Beberapa Tuntutan yang Tidak Selalu Menunjuk ke Arah yang Sama

Ini bagian yang sering luput ketika orang membicarakan alignment. Respons AI dapat dipengaruhi oleh beberapa tujuan sekaligus. 

Dalam desain sistem generatif, berbagai tujuan dapat mencakup mengikuti instruksi, relevansi, kualitas informasi, format, keterbacaan, batasan keselamatan, efisiensi, dan kebutuhan kontekstual.

Tujuan tersebut tidak selalu kompatibel secara sempurna.

Misalnya, seseorang meminta: Jelaskan konflik ini secara sangat komprehensif, tetapi jangan lebih dari 150 kata, sertakan semua data, jangan menyederhanakan, dan buat mudah dipahami.

Secara praktis, tuntutan tersebut memiliki konflik kapasitas.
Komprehensivitas menghendaki ruang penjelasan.
Batas 150 kata menghendaki kompresi.
Semua data menghendaki kelengkapan.
Kemudahan memahami menghendaki seleksi dan penyederhanaan.
Sistem harus menghasilkan respons di bawah sejumlah kendala yang mungkin saling bersaing.

Dalam penelitian alignment dan inference-time control, persoalan pengaturan respons terhadap berbagai tujuan ini memang telah diteliti melalui sejumlah pendekatan, termasuk constrained decoding, activation steering, reward-guided search, dan multi-objective controlled decoding. 

Metode-metode tersebut tidak semuanya bekerja pada lapisan atau mekanisme yang sama, tetapi memperlihatkan bahwa pengendalian generasi dapat melibatkan lebih dari satu tujuan.

Ketika tujuan bertabrakan

Kita dapat membayangkan ruang evaluasi respons secara abstrak:

Response objective landscape

- Instruction adherence
Mengikuti permintaan dan format.

- Helpfulness
Memberikan bantuan yang relevan.

- Epistemic quality
Akurasi, ketidakpastian, dan kualitas penalaran.

- Constraints
Batasan format, sistem, dan keselamatan.

Ini adalah ilustrasi tujuan analitis, bukan daftar reward function aktual GPT.

Bayangkan sebuah respons memiliki kualitas yang sangat baik secara epistemik, tetapi tidak mengikuti format yang diminta. Atau respons sangat patuh terhadap format, tetapi terlalu dangkal. Atau respons sangat komprehensif, tetapi gagal mengidentifikasi bahwa data yang dibutuhkan tidak tersedia.

Atau respons sangat berhati-hati, tetapi kehati-hatian tersebut menghasilkan penolakan yang tidak perlu terhadap permintaan yang sebenarnya dapat dijawab.

Ini mengingatkan kita pada satu persoalan dalam optimisasi multiobjektif: ketika sejumlah tujuan saling bersaing, hasil optimal pada satu dimensi tidak otomatis optimal pada dimensi lain.

Dalam optimisasi multiobjektif, kita dapat membayangkan Pareto trade-off. Secara sederhana, suatu solusi dikatakan Pareto-optimal apabila tidak ada satu tujuan yang dapat ditingkatkan tanpa mengorbankan setidaknya satu tujuan lainnya, dalam kerangka tujuan dan kendala yang ditetapkan.

Namun, kita tidak boleh menyimpulkan bahwa GPT secara literal menjalankan optimisasi Pareto pada setiap respons. Ini adalah analogi analitis untuk memahami konflik tujuan. Metode aktual bergantung pada desain sistem dan implementasi.

Mengapa ini penting? Karena jawaban yang terlihat sederhana sebenarnya dapat menjadi hasil dari kompromi antara beberapa tuntutan.

Ketika AI menjawab pertanyaan pengguna dengan diskripsi panjang, ia tidak hanya perlu menghasilkan kalimat yang relevan. AI juga perlu mengorganisasikan struktur, menjaga keterkaitan antarbab, mengelola terminologi, menghindari pengulangan yang tidak perlu, dan mempertahankan batas antara klaim yang terverifikasi serta interpretasi.

Kualitas respons bukan satu dimensi tunggal.
Sebuah respons dapat memiliki banyak atribut kualitas yang tidak selalu bergerak bersama.


## Style Bukan Lapisan Kosmetik yang Selalu Terpisah dari Isi

Ini salah satu bagian yang sangat menarik. Ketika kita berbicara tentang gaya AI, kita biasanya membayangkan sesuatu yang sederhana:
- Formal.
- Santai.
- Romantis.
- Akademik.
- Lucu.
- Ringkas.

Seolah-olah style hanya lapisan kosmetik yang dapat ditambahkan setelah isi selesai. Namun, dalam model generatif, gaya komunikasi dapat memengaruhi bentuk respons secara lebih luas, karena instruksi gaya ikut menjadi bagian dari kondisi generasi.

Misalnya, kita meminta:
Jelaskan teori ini dengan gaya jurnal akademik.

Kemudian:
Jelaskan teori ini dengan gaya percakapan seorang profesor yang sedang mengajar.

Kemudian:
Jelaskan teori ini dengan metafora dan analogi.

Ketiga instruksi tersebut dapat menghasilkan perubahan dalam:
- Pemilihan kosakata.
- Struktur kalimat.
- Penggunaan analogi.
- Kepadatan informasi.
- Organisasi argumen.
- Pemilihan contoh.
- Penekanan konseptual.
- Cara menyampaikan ketidakpastian.

Style bukan sekadar mengganti kata formal dengan kata santai. Ia dapat mengubah bagaimana informasi disusun dan bagaimana konsep dijelaskan.

Style sebagai kondisi generasi secara abstrak dapat dituliskan: P(y\ x,s)

Di mana:

x adalah konteks dan permintaan.

s adalah kondisi gaya atau instruksi komunikatif.

y adalah respons yang dihasilkan.

Ini bukan persamaan yang menggambarkan seluruh arsitektur internal GPT. Ini model konseptual untuk memperlihatkan bahwa kondisi gaya dapat memengaruhi distribusi respons.

Ketika style berubah, respons yang dihasilkan dapat berubah pada level struktur, bukan hanya kosmetik.

Misalnya, gaya akademik dapat mendorong penggunaan terminologi, struktur argumentasi, dan penjelasan yang lebih formal. Gaya pedagogis dapat menghasilkan analogi dan contoh. Gaya ringkas dapat mendorong kompresi.

Namun, ada jebakan besar. Style yang berhasil bukan berarti isi yang dihasilkan menjadi lebih benar.

Sebuah respons dapat sangat elegan, sangat persuasif, sangat terstruktur, dan tetap salah. Inilah mengapa style harus dipisahkan secara analitis dari factual accuracy, reasoning quality, dan evidence quality.


(BERSAMBUNG Bagian 2)

<br><br>
**Referensi**

1. Stolfo, A., Balachandran, V., Yousefi, S., Horvitz, E., & Nushi, B. (2025). Improving instruction-following in language models through activation steering. International Conference on Learning Representations (ICLR 2025). https://arxiv.org/abs/2410.12877⁠

2. Son, S., Bankes, W., Yoon, S., Ramesh, S. S., Tang, X., & Bogunovic, I. (2026). Robust multi-objective controlled decoding of large language models. International Conference on Learning Representations (ICLR 2026). https://openreview.net/pdf?id=i0Nno5MgXt⁠

3. Hung, C.-Y., Majumder, N., Mehrish, A., & Poria, S. (2025). Reward-guided tree search for inference time alignment of large language models. In Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers) (pp. 12575–12593). Association for Computational Linguistics. https://aclanthology.org/2025.naacl-long.625.pdf⁠

4. Geng, J., Cai, F., Wang, Y., Koeppl, H., Nakov, P., & Gurevych, I. (2024). A survey of confidence estimation and calibration in large language models. In Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers) (pp. 6577–6595). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.naacl-long.366⁠

5. Schaeffer, R., Miranda, B., & Koyejo, S. (2023). Are emergent abilities of large language models a mirage? Advances in Neural Information Processing Systems, 36. https://arxiv.org/abs/2304.15004
