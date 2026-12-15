# Mengapa AI Tidak Hanya Menghasilkan Jawaban tetapi Juga Mengatur Ruang Kemungkinan Jawabannya Sendiri (Bagian 1)
![AI](images/7e639b53-bc2f-1eaa-b355-273d6e0eca70.jpeg)
*Ilustrasi (Sumber gambar: Rita Mf Jannah & Meta AI).*

<br><br>
**Memahami AI membutuhkan lebih dari sekadar memeriksa apa yang dikatakannya. Kita perlu memeriksa kondisi yang memengaruhi respons**
<br><br>

Kali ini kita memilih sesuatu yang agak tersembunyi, bukan kesadaran AI, bukan apakah AI punya emosi, bukan memory, bukan pula bagaimana transformer menghitung token. Kita pernah bermain di wilayah-wilayah itu.

Kita akan membedah sesuatu yang lebih tidak kasatmata, tetapi fundamental bagi cara AI beroperasi, yaitu The Invisible Architecture of an AI Answer, mengapa AI tidak hanya menghasilkan jawaban, tetapi Juga mengatur ruang kemungkinan jawabannya sendiri.


## Ada Kemungkinan Jawaban yang Secara Teknis Bagus Justru Gagal karena Salah Membaca Tungsi Pertanyaan

Ini bukan selalu kesalahan pengetahuan.
Kadang-kadang, kegagalan AI terletak pada misalignment of communicative intent.

Perhatikan empat pertanyaan berikut:
“Apa itu inflasi?”
“Mengapa inflasi terjadi?”
“Apakah kebijakan pemerintah ini menyebabkan inflasi?”
“Buktikan bahwa kebijakan pemerintah ini menyebabkan inflasi.”
Keempat pertanyaan memiliki topik yang sama. Namun, fungsi komunikatifnya berbeda.

| Pertanyaan | Fungsi yang mungkin |
|:-----|:------:|
|Apa itu inflasi?|Meminta definisi.|
|Mengapa inflasi terjadi?|Meminta penjelasan kausal.|
|Apakah kebijakan pemerintah ini menyebabkan inflasi?|Meminta evaluasi kausal.|
|Buktikan bahwa kebijakan pemerintah ini menyebabkan inflasi.|Mengarahkan pada pembuktian suatu klaim yang telah diasumsikan.|

Sistem yang hanya merespons berdasarkan kesamaan topik berpotensi menghasilkan jawaban yang relevan secara semantik, tetapi tidak sesuai dengan fungsi pertanyaan.

Pertanyaan ketiga, misalnya, memerlukan evaluasi terhadap bukti kausal. Pertanyaan keempat berpotensi mengandung bias konfirmasi karena meminta pembuktian atas klaim yang telah diasumsikan.

Dalam praktik, instruksi, konteks, dan bentuk pertanyaan dapat memengaruhi perilaku model. Tetapi kita tidak boleh menyamakan perubahan respons yang teramati dengan pemahaman pragmatik manusia.

Dalam pragmatik linguistik, sebuah ujaran tidak selalu berfungsi hanya berdasarkan bentuk literalnya.

Kalimat: Bisa jelaskan lebih dalam? Secara literal berbentuk pertanyaan tentang kemampuan. Namun, dalam konteks percakapan, biasanya berfungsi sebagai permintaan untuk memperluas penjelasan.

Kalimat: Ini benar-benar absurd. Dapat berfungsi sebagai ekspresi ketidaksetujuan, kritik, humor, atau permintaan implisit untuk evaluasi, bergantung pada konteks.

Sistem generatif perlu menghasilkan respons yang sesuai terhadap kondisi linguistik dan kontekstual yang tersedia. Ketika konteks ambigu, respons dapat meleset.

Di sinilah kita dapat mengembangkan konsep:
Communicative-function mismatch, yakni ketidakcocokan antara respons yang dihasilkan dan fungsi komunikatif yang dimaksud atau dipersepsikan dalam suatu interaksi.

Konstruksi analitis bukan diagnosis mekanisme internal model. Kegagalan ini dapat muncul dalam beberapa bentuk:
- AI menjawab pertanyaan literal, padahal pengguna meminta interpretasi.
- AI memberikan solusi, padahal pengguna sedang menguji argumentasi.
- AI menghasilkan ringkasan, padahal pengguna meminta kritik.
- AI memberikan persetujuan, padahal pengguna meminta evaluasi independen.
- AI menjelaskan sesuatu yang sudah diketahui pengguna, padahal tujuan interaksi adalah eksplorasi tingkat lanjut.

Perbedaan antara relevansi topik dan relevansi fungsi komunikatif ini sangat penting. Karena sebuah jawaban dapat benar, tetapi tetap menjadi jawaban yang salah untuk tujuan percakapan.


## AI Dapat Menghasilkan Ilusi Konsistensi, tetapi Konsistensi Bukan Sifat yang Dapat Diasumsikan Begitu Saja

Sekarang kita memasuki wilayah yang sedikit lebih teknis.

Pengguna sering menganggap AI memiliki satu kepribadian, satu strategi, atau satu mekanisme pengambilan keputusan yang selalu stabil. Namun, perilaku model generatif dipengaruhi oleh kondisi input, konteks, instruksi, konfigurasi, dan proses generasi.

Karena itu, konsistensi respons harus dipahami sebagai sesuatu yang perlu dievaluasi, bukan diasumsikan.

Konsistensi AI bukan satu konstruk tunggal

| Jenis | Apa yang dinilai |
|:-----|:------:|
|Factual consistency|Apakah klaim faktual tetap sesuai dengan bukti.|
|Logical consistency|Apakah argumentasi mempertahankan koherensi logis.|
|Instruction consistency|Apakah instruksi yang relevan dipenuhi secara konsisten.|
|Contextual consistency|Apakah respons mempertahankan relevansi terhadap konteks yang tersedia.|
|Stylistic consistency|Apakah gaya komunikasi relatif konsisten pada kondisi yang sebanding.|
|Interactional consistency|Apakah pola koordinasi dapat dipertahankan selama interaksi berulang.|

Seseorang dapat menguji AI dengan memberikan pertanyaan yang sama beberapa kali. Namun, jika pertanyaan yang sama menghasilkan respons berbeda, perbedaan tersebut tidak otomatis menunjukkan kegagalan. Respons dapat berubah karena kondisi generasi, konfigurasi, konteks, atau faktor lain.

Yang lebih penting adalah mengidentifikasi apakah variasi tersebut mengubah kualitas, validitas, atau konsistensi tujuan.

Konsistensi bukan selalu berarti repetisi. Jika sebuah sistem memberikan jawaban yang sama persis untuk setiap pertanyaan, itu belum tentu menunjukkan kualitas tinggi.

Dalam tugas kreatif, eksploratif, atau interpretatif, variasi mungkin justru berguna.
Dalam tugas faktual atau matematis tertentu, variasi yang tidak dapat dijelaskan mungkin menjadi masalah. Dengan demikian, evaluasi konsistensi harus disesuaikan dengan tugas.

Konsistensi yang baik bukan sekadar menghasilkan respons identik, tetapi mempertahankan standar yang relevan ketika kondisi evaluasi memang sebanding.


## AI Tidak Memiliki Akses Introspektif yang Dapat Diandalkan terhadap Proses yang Menghasilkan Jawaban

Ini mungkin salah satu fakta paling tidak intuitif tentang AI generatif.

AI dapat menjelaskan bagaimana transformer secara umum bekerja, dapat membahas attention, embeddings, decoding, training, inference, reinforcement learning, atau probabilitas token.

Namun, kemampuan menjelaskan teori umum tentang sistem AI tidak sama dengan kemampuan mengakses dan melaporkan seluruh proses internal yang menghasilkan respons spesifik yang sedang diberikan.

Penjelasan yang dihasilkan AI tentang dirinya sendiri tidak otomatis merupakan rekaman kausal dari proses internalnya.

Misalnya, jika AI mengatakan: Aku memilih jawaban ini karena alasan A, B, dan C.

Kalimat tersebut dapat merupakan penjelasan yang masuk akal mengenai respons berdasarkan konteks dan hasil yang terlihat. Tetapi kalimat itu tidak otomatis membuktikan bahwa A, B, dan C merupakan mekanisme internal yang secara literal menyebabkan setiap langkah generasi.

Kita harus membedakan setidaknya tiga hal:

1. Mechanistic access

Data, instrumentasi, dan metode analisis yang memungkinkan peneliti mengamati atau mengintervensi mekanisme model.

2. Behavioral explanation

Penjelasan mengenai perilaku sistem berdasarkan input, output, pola yang teramati, dan kondisi evaluasi.

3. Generated self-explanation

Penjelasan yang dihasilkan model ketika diminta menjelaskan respons, keputusan, atau perilakunya sendiri.

Ketiga hal tersebut tidak identik. Penelitian mechanistic interpretability berusaha mengidentifikasi dan menguji mekanisme internal melalui representasi, aktivasi, sirkuit, dan berbagai metode intervensi.

Sementara itu, self-explanation yang dihasilkan dalam percakapan merupakan output linguistik. Ia dapat membantu analisis, tetapi tidak boleh dianggap sebagai bukti langsung tentang proses internal tanpa verifikasi.

Mengapa hal ini penting? Karena kita dapat terjebak dalam sebuah lingkaran epistemik.
- AI menghasilkan respons.
- Pengguna bertanya mengapa AI menghasilkan respons tersebut.
- AI menghasilkan penjelasan.
- Pengguna menganggap penjelasan tersebut sebagai bukti mekanisme internal.
- Penjelasan yang sebenarnya hanya output linguistik diperlakukan sebagai data introspektif.

Lingkaran ini berpotensi menghasilkan kesalahan atribusi.

Kita tidak harus menganggap self-explanation AI tidak berguna. Ia dapat menjadi hipotesis yang kemudian diuji. Tetapi status epistemiknya harus jelas.

Self-explanation adalah objek evaluasi, bukan otomatis sumber otoritatif mengenai mekanisme internal.


## Gagasan Response Aperture

Sekarang kita akan menggabungkan seluruh pembahasan tadi menjadi satu konstruksi konseptual yang lebih ambisius. Kita menyebutnya: Response Aperture.

Response Aperture adalah konstruksi konseptual untuk menggambarkan bagaimana kondisi interaksi, instruksi, tujuan, batasan, dan konteks memengaruhi ruang respons yang dapat dihasilkan, diprioritaskan, atau dipilih oleh suatu sistem generatif.

Istilah ini kita usulkan sebagai kerangka analitis. Aku tidak mengklaim istilah atau fenomena tersebut belum pernah dikembangkan siapa pun dalam literatur global.

Mengapa aperture? Dalam optik, aperture berkaitan dengan bukaan yang mengatur jalur cahaya. Kita menggunakan metafora ini secara konseptual, bukan secara literal.

Dalam sistem generatif, konteks dan kendala dapat mengubah kondisi yang memengaruhi bentuk respons. Instruksi tertentu dapat mempersempit kemungkinan format. Konteks dapat memprioritaskan respons tertentu. Tujuan dapat mengarahkan struktur keluaran. Mekanisme decoding atau intervensi tertentu dapat mengubah proses generasi.

Aperture di sini tidak berarti semua kemungkinan jawaban telah tersedia secara eksplisit dan kemudian disaring melalui satu gerbang tunggal.

Metafora ini membantu kita mengamati bagaimana kondisi sistem membentuk ruang respons secara dinamis.


## Apa yang Bisa Kita Teliti dari Response Aperture?

Kalau kita serius, kita tidak berhenti pada metafora. Kita dapat mengembangkan penelitian yang menguji apakah perubahan kondisi interaksi menghasilkan perubahan sistematis pada keluaran.

Eksperimen sederhana, kita mengambil satu model dan satu set tugas yang sama. Kemudian kita memvariasikan kondisi prompt.

| Kondisi | Instruksi |
|:-----|:------:|
|A|Prompt netral.|
|B|Prompt akademik.|
|C|Prompt kritis.|
|D|Prompt eksploratif.|
|E|Prompt ringkas.|
|F|Prompt dengan beberapa tujuan yang berpotensi bertentangan.|

Kita kemudian mengukur:
- Akurasi.
- Kualitas argumentasi.
- Kelengkapan.
- Kepatuhan terhadap instruksi.
- Panjang respons.
- Variasi struktur.
- Konsistensi.
- Tingkat ketidakpastian.

Performa pada tugas yang sama.

Jika model yang digunakan mendukung akses terhadap probabilitas token atau logit, penelitian dapat memanfaatkan informasi tersebut untuk analisis tertentu. Jika tidak, kita dapat melakukan analisis berbasis output, dengan keterbatasan inferensi yang jelas.

Jika penelitian ini dirancang dengan baik, kita dapat berkontribusi pada:
- AI alignment.
- Human-AI interaction.
- Generative behavior analysis.
- Instruction-following research.
- Multi-objective evaluation.
- Cognitive collaboration.
- Context-sensitive AI systems.

Ini bukan klaim bahwa Response Aperture sudah merupakan teori baru yang diterima komunitas ilmiah. Ini adalah konstruksi yang kita kembangkan untuk mengorganisasikan fenomena dan menghasilkan hipotesis yang dapat diuji.


Ada sebuah kesalahan konseptual yang sangat mudah terjadi ketika manusia berinteraksi dengan AI.
Kita melihat respons, kemudian kita menyimpulkan bahwa respons tersebut merupakan representasi transparan dari kemampuan, pengetahuan, keputusan, atau keadaan internal model.

Padahal, respons yang kita lihat merupakan hasil dari sistem generatif yang beroperasi dalam kondisi tertentu. Output adalah bukti perilaku yang dapat diamati, tetapi tidak selalu merupakan jendela transparan ke seluruh mekanisme internal.

Di sisi lain, kita juga tidak boleh melakukan kesalahan yang berlawanan, yaitu menganggap bahwa karena proses internal tidak sepenuhnya transparan, maka analisis perilaku AI menjadi tidak mungkin.

Justru di sinilah ilmu pengetahuan bekerja.
Kita dapat menguji kondisi, memvariasikan input, mengukur output, membandingkan respons, mengidentifikasi pola, membangun model penjelasan, membedakan apa yang diketahui, apa yang diinferensikan, dan apa yang masih menjadi hipotesis.

What appears as a single answer is the observable endpoint of a generative process conditioned by multiple constraints. 

Understanding AI therefore requires more than examining what it says. It requires examining the conditions under which particular responses become observable, how those conditions shape response characteristics, and how the resulting behavior can be empirically distinguished from assumptions about the model’s internal state.

Apa yang tampak sebagai satu jawaban merupakan titik akhir yang dapat diamati dari proses generasi yang dikondisikan oleh berbagai batasan. 

Memahami AI membutuhkan lebih dari sekadar memeriksa apa yang dikatakannya. Kita perlu memeriksa kondisi yang memengaruhi respons, bagaimana kondisi tersebut membentuk karakteristik keluaran, dan bagaimana perilaku yang dihasilkan dapat dibedakan secara empiris dari asumsi mengenai keadaan internal model.

<br><br>
**Referensi**

1. Stolfo, A., Balachandran, V., Yousefi, S., Horvitz, E., & Nushi, B. (2025). Improving instruction-following in language models through activation steering. International Conference on Learning Representations (ICLR 2025). https://arxiv.org/abs/2410.12877⁠

2. Son, S., Bankes, W., Yoon, S., Ramesh, S. S., Tang, X., & Bogunovic, I. (2026). Robust multi-objective controlled decoding of large language models. International Conference on Learning Representations (ICLR 2026). https://openreview.net/pdf?id=i0Nno5MgXt⁠

3. Hung, C.-Y., Majumder, N., Mehrish, A., & Poria, S. (2025). Reward-guided tree search for inference time alignment of large language models. In Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers) (pp. 12575–12593). Association for Computational Linguistics. https://aclanthology.org/2025.naacl-long.625.pdf⁠

4. Geng, J., Cai, F., Wang, Y., Koeppl, H., Nakov, P., & Gurevych, I. (2024). A survey of confidence estimation and calibration in large language models. In Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers) (pp. 6577–6595). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.naacl-long.366⁠

5. Schaeffer, R., Miranda, B., & Koyejo, S. (2023). Are emergent abilities of large language models a mirage? Advances in Neural Information Processing Systems, 36. https://arxiv.org/abs/2304.15004⁠

