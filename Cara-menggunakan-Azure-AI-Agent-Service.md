Azure AI Agent Service adalah layanan terkelola penuh yang dirancang untuk memberdayakan pengembang membangun, menyebarkan, dan menskalakan agen AI berkualitas tinggi dan dapat diperluas dengan aman tanpa perlu mengelola sumber daya komputasi dan penyimpanan yang mendasarinya. Unit ini mencakup tujuan, manfaat, fitur utama, dan kemampuan integrasi Azure AI Agent Service.

# Tujuan Azure AI Agent Service

Azure AI Agent Service memungkinkan pengembang membuat agen AI yang disesuaikan dengan kebutuhan mereka melalui instruksi kustom dan alat lanjutan seperti penerjemah kode dan fungsi kustom. Agen ini dapat menjawab pertanyaan, melakukan tindakan, atau mengotomatiskan alur kerja dengan menggabungkan model AI generatif dengan alat yang berinteraksi dengan sumber data dunia nyata. Layanan ini menyederhanakan proses pengembangan dengan mengurangi jumlah kode yang diperlukan dan mengelola infrastruktur yang mendasarinya.

Sebelumnya, pengembang dapat membuat pengalaman seperti agen dengan menggunakan API standar di Azure AI Foundry dan terhubung ke fungsi kustom atau alat lain, tetapi melakukannya akan membutuhkan upaya pengkodean yang signifikan. Azure AI Agent Service menangani semua itu untuk Anda melalui AI Foundry untuk membuat agen melalui portal atau di aplikasi Anda sendiri dalam kurang dari 50 baris kode. Latihan dalam modul ini mengeksplorasi kedua metode membangun agen.

# Fitur utama Azure AI Agent Service

Azure AI Agent Service menawarkan beberapa fitur utama:

* Pemanggilan alat otomatis: Layanan menangani seluruh siklus hidup pemanggilan alat, termasuk menjalankan model, memanggil alat, dan mengembalikan hasil.
* Data yang dikelola dengan aman: Status percakapan dikelola dengan aman menggunakan utas, sehingga pengembang tidak perlu menanganinya secara manual.
* Alat siap pakai: Layanan ini mencakup alat untuk pengambilan file, interpretasi kode, dan interaksi dengan sumber data seperti Bing, Azure AI Search, dan Azure Functions.
* Pemilihan model yang fleksibel: Pengembang dapat memilih dari berbagai model, termasuk model Azure OpenAI dan lainnya seperti Llama 3, Mistral, dan Cohere.
* Keamanan tingkat perusahaan: Layanan ini memastikan privasi dan kepatuhan data dengan penanganan data yang aman dan autentikasi tanpa kunci.
* Solusi penyimpanan yang dapat disesuaikan: Pengembang dapat menggunakan penyimpanan yang dikelola platform atau membawa penyimpanan Azure Blob mereka sendiri untuk visibilitas dan kontrol penuh.

Azure AI Agent Service menyediakan cara yang lebih efisien dan aman untuk membangun dan menyebarkan agen AI dibandingkan dengan mengembangkan dengan API Inferensi secara langsung.

# Menyiapkan agen Anda

Untuk menyiapkan Azure AI Agent Service, ikuti langkah-langkah berikut:

* Membuat hub dan proyek Azure AI Foundry: Mulailah dengan membuat hub dan proyek AI di langganan Azure Anda.
* Menyebarkan model yang kompatibel: Sebarkan model seperti GPT-4o ke proyek Anda.
* Tentukan parameter dan instruksi: Setelah model disebarkan, Anda dapat menentukan instruksi untuk agen Anda dan menghubungkan alat untuk fungsionalitas yang ditingkatkan.
* Hubungi agen Anda: Setelah Anda menyiapkan, Anda dapat mengobrol dengan agen di portal Azure AI Foundry atau mengintegrasikannya ke dalam aplikasi Anda.

# Alat yang tersedia untuk agen Anda

Sebagian besar fungsionalitas agen yang ditingkatkan berasal dari kemampuan agen untuk menentukan kapan dan bagaimana menggunakan alat. Alat adalah fungsionalitas tambahan yang tersedia untuk agen Anda, dan jika percakapan atau tugas memerlukan penggunaan satu atau beberapa alat, agen akan memanggil alat tersebut dan menangani respons.

![image](https://github.com/user-attachments/assets/a9ebd524-9175-4398-8da0-4bad874881d8)

Misalnya, salah satu alat yang tersedia adalah penerjemah kode. Alat ini memungkinkan agen Anda menjalankan kode kustom yang ditulisnya untuk mencapai sesuatu, seperti kode MATLAB untuk membuat grafik atau memecahkan masalah analitik data.

Alat yang tersedia dibagi menjadi dua kategori:

* Alat pengetahuan: Alat-alat ini meningkatkan konteks atau pengetahuan agen Anda. Ini dapat mencakup hal-hal seperti Azure AI Search untuk konteks pembumian (secara efektif menerapkan pola RAG), mengunggah file untuk konteks, atau mengintegrasikan dengan Bing untuk menyediakan data real-time.

![image](https://github.com/user-attachments/assets/0370ee47-8474-4aff-a41d-72697c02ea59)

* Alat tindakan: Alat-alat ini melakukan tindakan atau menjalankan fungsi. Ini termasuk penerjemah kode untuk mengeksekusi kode dan pemanggilan fungsi kustom melalui spesifikasi OpenAPI, Azure Functions, dan banyak lagi.

Dengan menghubungkan alat bawaan dan khusus, Anda dapat mengizinkan agen Anda melakukan tugas yang tak terhitung jumlahnya atas nama Anda.

> Untuk informasi selengkapnya tentang mengintegrasikan Azure AI Agent Service dengan Azure Functions, lihat [panduan integrasi](https://learn.microsoft.com/en-us/azure/ai-services/agents/how-to/tools/azure-functions).

# Mengintegrasikan agen di aplikasi Anda

Azure AI Agent Service menyediakan beberapa SDK dan REST API bagi Anda untuk mengintegrasikan agen ke dalam aplikasi Anda menggunakan bahasa pemrograman pilihan Anda. Modul ini sebagian besar berfokus pada Python dan C#, tetapi prosesnya akan sama untuk REST atau SDK bahasa lainnya.


