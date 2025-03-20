Pelajari cara menggunakan Azure AI Document Intelligence untuk membangun solusi yang menganalisis formulir dan output data untuk penyimpanan atau pemrosesan lebih lanjut.

# Tujuan pembelajaran

* Jelaskan komponen solusi Azure AI Document Intelligence.
* Buat dan sambungkan ke sumber daya Azure AI Document Intelligence di Azure.
* Pilih apakah akan menggunakan model bawaan, kustom, atau susunan.

Azure AI Document Intelligence menggunakan Azure AI Services untuk menganalisis konten formulir yang dipindai dan mengubahnya menjadi data. Itu dapat mengenali nilai teks dalam bentuk umum dan bentuk yang unik untuk bisnis Anda.

Dalam modul ini, kami mempertimbangkan skenario ini: Anda bekerja untuk perusahaan yang melakukan jajak pendapat untuk perusahaan swasta dan partai politik. Peserta mengirimkan tanggapan mereka sebagai formulir kertas atau sebagai PDF online. Saat ini Anda menghabiskan banyak waktu dan uang untuk memasukkan respons ini ke dalam database. Anda ingin menilai Azure AI Document Intelligence untuk mengetahui apakah Anda dapat menggunakannya untuk merampingkan proses ini.

Dalam modul ini, Anda akan belajar tentang arsitektur Azure AI Document Intelligence dan cara merancang solusi yang dapat menyerap data dari formulir ke dalam penyimpanan data.

# Pahami Kecerdasan Dokumen AI

Azure AI Document Intelligence mudah digunakan, tetapi untuk membuat solusi yang andal, Anda harus memahami objeknya seperti model, API, dan alat.

Di perusahaan jajak pendapat Anda, Anda menilai Azure AI Document Intelligence untuk melihat apakah itu dapat menyederhanakan alur kerja entri data Anda. Anda perlu memahami data apa yang dapat diperoleh Azure AI Document Intelligence dari berbagai formulir polling yang Anda gunakan dan bagaimana tim pengembangan Anda akan membangun sistem entri data AI dan mengintegrasikannya dengan aplikasi dan database seluler dan desktop Anda.

Dalam unit ini, Anda akan mempelajari apa yang dilakukan Azure AI Document Intelligence dan bagaimana pengembang dapat mengonfigurasinya untuk mendukung formulir dan dokumen mereka.

# Apa itu Azure AI Document Intelligence?

Sampai saat ini, mendapatkan data dari formulir yang telah diisi ke database atau penyimpanan data lainnya mengharuskan seseorang untuk memasukkannya secara manual. Entri data manual adalah tugas yang lambat dan intensif dan bisa mahal, terutama jika Anda memiliki ribuan formulir untuk dimasukkan. Operator sering membuat kesalahan membaca atau mengetik yang mengurangi akurasi data Anda.

Entri data manual adalah satu-satunya pilihan karena sulit bagi komputer untuk mengenali teks cetak atau tulisan tangan. Sekarang, AI telah menjadi hal biasa dan memungkinkan komputer untuk mengenali pola, seperti bentuk huruf dalam selembar teks, dengan tingkat akurasi yang tinggi. Kita dapat menggunakan AI sebagai alternatif entri data manual dengan biaya lebih rendah dan lebih sedikit kesalahan pada data yang diekstraksi.

Azure AI Document Intelligence adalah layanan Azure yang dapat Anda gunakan untuk menganalisis formulir yang diisi oleh pelanggan, mitra, pemberi kerja, atau orang lain dan mengekstrak data yang dikandungnya.

![image](https://github.com/user-attachments/assets/892b871c-2f69-402e-90f4-84c666e1dcd5)

# Penggunaan AI yang bertanggung jawab
Teknologi AI sangat kuat dan berpotensi memberikan dampak besar pada kehidupan masyarakat. Untuk memastikan bahwa dampak tersebut positif, Microsoft menggunakan prinsip-prinsip berikut saat merancang dan membangun solusi AI. Anda harus mempertimbangkan prinsip-prinsip ini setiap kali Anda menggunakan AI:

* Keadilan. Semua sistem AI harus memperlakukan orang secara adil, terlepas dari ras, kepercayaan, jenis kelamin, seksualitas, atau faktor lainnya.
* Keandalan dan keamanan. Semua sistem AI harus memberikan jawaban yang dapat diandalkan dengan tingkat kepercayaan yang dapat diukur.
* Privasi dan keamanan. Semua sistem AI harus mengamankan dan melindungi data sensitif dan beroperasi sesuai dengan undang-undang perlindungan data yang berlaku.
* Inklusivitas. Semua sistem AI harus tersedia untuk semua pengguna, terlepas dari kemampuan mereka.
* Transparansi. Semua sistem AI harus beroperasi secara mudah dipahami dan terbuka.
* Akuntabilitas. Semua sistem AI harus dijalankan oleh orang-orang yang bertanggung jawab atas tindakan sistem tersebut.

Untuk menyesuaikan dengan prinsip-prinsip ini, pertama-tama Anda harus meluangkan waktu untuk memahami sistem AI yang Anda gunakan dan memahami apa yang dapat dilakukannya. Misalnya, saat menggunakan Kecerdasan Dokumen, pastikan Anda menguji solusi Anda secara menyeluruh dengan formulir yang ingin Anda baca untuk memastikannya mengekstrak data yang Anda harapkan. Pastikan Anda hanya mengumpulkan data yang Anda butuhkan dalam formulir dan mendapatkan persetujuan pengguna untuk menyimpan dan menganalisis informasi mereka. Dapatkan nasihat hukum tentang solusi Anda, terutama jika data yang ditanganinya bersifat pribadi atau sensitif. Terus gunakan agen manusia untuk memeriksa sistem yang disebarkan dan memastikan administrator Anda dapat campur tangan dalam solusi untuk mencegah bahaya. Terus periksa keamanan sistem dan ketahanannya terhadap serangan berbahaya dan kehilangan data yang tidak disengaja.


# Menggunakan model dengan Azure AI Document Intelligence

Gunakan model untuk memberi tahu Azure AI Document Intelligence tentang jenis data yang Anda harapkan dalam dokumen yang Anda analisis. Jika formulir Anda memiliki struktur atau tata letak yang sama, Anda dapat meningkatkan akurasi hasil dan mengontrol struktur data output dengan menggunakan model yang paling sesuai. Azure AI Document Intelligence menghasilkan data dalam format JSON, yang secara luas kompatibel dengan banyak database, lokasi penyimpanan lainnya, dan bahasa pemrograman.

Azure AI Document Intelligence menyertakan beberapa model bawaan untuk jenis formulir dan dokumen umum. Jika formulir Anda dari salah satu jenis ini, Anda dapat mengekstrak informasi darinya tanpa melatih model kustom Anda sendiri. Sangat cepat untuk membuat dan menyebarkan solusi Azure AI Document Intelligence saat Anda menggunakan model bawaan.

Di Azure AI Document Intelligence, tiga model bawaan untuk analisis dokumen umum:
* Membaca
* Dokumen umum
* Tata letak

Model bawaan lainnya mengharapkan jenis formulir atau dokumen yang umum:
* Faktur
* Kwitansi
* Deklarasi pajak AS W-2
* Dokumen ID
* Kartu nama
* Kartu asuransi kesehatan

Jika Anda memiliki jenis formulir yang tidak biasa atau unik, Anda dapat menggunakan model bawaan analisis dokumen umum di atas untuk mengekstrak informasi darinya. Namun, jika Anda ingin mengekstrak informasi yang lebih spesifik daripada yang didukung model bawaan, Anda dapat membuat model kustom dan melatihnya dengan menggunakan contoh formulir yang telah dilengkapi.

Anda juga dapat mengaitkan beberapa model kustom, yang dilatih pada berbagai jenis dokumen, menjadi satu model, yang dikenal sebagai model yang disusun. Dengan model yang disusun, pengguna dapat mengirimkan formulir dari berbagai jenis ke satu layanan, yang mengidentifikasinya dan memilih model kustom yang paling tepat untuk digunakan dalam analisis mereka.

# Kecerdasan Dokumen Azure AI dan Visi Azure AI

Sebagai Layanan Azure AI, Azure AI Document Intelligence adalah layanan AI tingkat tinggi yang memungkinkan pengembang mengakses data dalam formulir dengan cepat. Ini dibangun di atas Azure AI Services tingkat bawah, termasuk Azure AI Vision.

Jika Anda menggunakan Azure AI Vision dengan fitur Optical Character Recognition (OCR), Anda dapat mengirimkan dokumen yang difoto atau dipindai dan mengekstrak kata dan teksnya dalam format JSON. Fungsionalitas ini mirip dengan Azure AI Document Intelligence dan dapat menyulitkan untuk memilih dari layanan ini.

Jika Anda ingin mengekstrak kata-kata dan teks sederhana dari gambar formulir atau dokumen, tanpa informasi kontekstual, Azure AI Vision OCR adalah layanan yang tepat untuk dipertimbangkan. Anda mungkin ingin menggunakan layanan ini jika Anda sudah memiliki kode analisis sendiri, misalnya. Namun, Azure AI Document Intelligence menyertakan analisis dokumen yang lebih canggih. Misalnya, dapat mengidentifikasi pasangan kunci/nilai, tabel, dan bidang khusus konteks. Jika Anda ingin menyebarkan solusi analisis dokumen lengkap yang memungkinkan pengguna mengekstrak dan memahami teks, pertimbangkan Azure AI Document Intelligence.

# Alat Azure AI Document Intelligence

Jika Anda ingin mencoba banyak fitur Azure AI Document Intelligence tanpa menulis kode apa pun, Anda dapat menggunakan [Azure AI Document Intelligence Studio](https://formrecognizer.appliedai.azure.com/). Ini menyediakan alat visual untuk menjelajahi dan memahami kemampuan Azure AI Document Intelligence dan dukungannya untuk formulir Anda.

Misalnya, Anda dapat menggunakan Azure AI Document Intelligence Studio untuk mencoba menganalisis faktur penjualan Anda dan menjelajahi data yang dihasilkan oleh model bawaan Faktur. Kemudian Anda dapat memutuskan apakah model bawaan mengekstrak nilai yang Anda butuhkan atau apakah akan membuat model kustom Anda sendiri untuk jenis faktur yang lebih tidak biasa.

Untuk mengintegrasikan Azure AI Document Intelligence ke dalam aplikasi Anda sendiri, Anda harus menulis kode. Misalnya, Anda dapat mengaktifkan pengguna aplikasi seluler penjualan Anda untuk memindai tanda terima dengan kamera perangkat mereka dan memanggil Azure AI Document Intelligence untuk mendapatkan harga, biaya, dan detail kustom. Aplikasi dapat menyimpan informasi ini dalam database manajemen hubungan pelanggan Anda.

Azure AI Document Intelligence menyertakan Antarmuka Pemrograman Aplikasi (API) untuk setiap jenis model yang telah Anda lihat. Bahasa berikut didukung:
* C#/.NET
* Jawa
* Ular sawah
* JavaScript

Jika Anda lebih suka menggunakan bahasa lain, Anda dapat memanggil Azure AI Document Intelligence dengan menggunakan layanan web RESTful-nya.

# Pelajari lebih lanjut

* [Apa itu Azure AI Document Intelligence?](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/overview)
* [Panduan untuk integrasi dan penggunaan yang bertanggung jawab dengan Azure AI Document Intelligence](https://learn.microsoft.com/en-us/legal/cognitive-services/document-intelligence/guidance-integration-responsible-use?toc=%2Fazure%2Fai-services%2Fdocument-intelligence%2Ftoc.json&bc=%2Fazure%2Fai-services%2Fdocument-intelligence%2Fbreadcrumb%2Ftoc.json)
* [Model Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-model-overview)
* [Azure AI Document Intelligence Studio (pratinjau)](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-form-recognizer-studio)


