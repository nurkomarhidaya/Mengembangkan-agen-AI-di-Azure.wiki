Azure AI Agent Service adalah alat canggih yang memungkinkan pengembang membuat, menyebarkan, dan mengelola agen AI secara efisien. Unit ini mencakup skenario di mana Azure AI Agent Service dapat diterapkan, manfaat menggunakannya, dan cara mengintegrasikannya dengan layanan Azure lainnya.

# Di mana Azure AI Agent Service berlaku

Azure AI Agent Service ideal untuk skenario yang memerlukan model bahasa tingkat lanjut untuk otomatisasi alur kerja. Ini dapat digunakan untuk:

* Jawab pertanyaan menggunakan sumber data real-time atau berpemilik.
* Buat keputusan dan lakukan tindakan berdasarkan input pengguna.
* Otomatiskan alur kerja yang kompleks dengan menggabungkan model AI generatif dengan alat yang berinteraksi dengan data dunia nyata.

Misalnya, agen AI dapat dibuat untuk menghasilkan laporan, menganalisis data, atau bahkan berinteraksi dengan pengguna melalui aplikasi atau chatbot, sehingga cocok untuk dukungan pelanggan, analisis data, dan pelaporan otomatis.

# Manajemen sumber daya

Azure AI Agent Service dikelola sepenuhnya dan dirancang untuk membantu pengembang membangun agen tanpa harus khawatir tentang sumber daya yang mendasarinya. Melalui Azure, AI Foundry dan Layanan Agen akan menyediakan sumber daya cloud yang diperlukan. Jika diinginkan, Anda dapat memilih untuk menghubungkan sumber daya Anda sendiri saat membangun agen, memberi Anda fleksibilitas untuk memanfaatkan Azure namun paling cocok untuk Anda.

![image](https://github.com/user-attachments/assets/0b093ee0-d7a8-4afb-9a87-164e98fff62f)

# Kode yang disederhanakan

Solusi sebelumnya untuk mencapai pengalaman seperti agen membutuhkan ratusan baris kode untuk melakukan hal-hal seperti mereferensikan data pembumian, atau menghubungkan ke fungsi kustom. Layanan Agen sekarang menyederhanakan semua itu, mendukung pemanggilan fungsi sisi klien hanya dengan beberapa baris kode dan koneksi ke Azure Functions atau alat yang ditentukan OpenAPI.

# Opsi pembuatan agen

Azure AI Agent Service menawarkan beberapa keuntungan untuk membuat agen, tetapi tidak selalu merupakan solusi terbaik untuk kasus penggunaan Anda. Misalnya, jika Anda mencoba membangun integrasi dengan Microsoft 365, Anda dapat memilih pembuat agen Copilot Studio dan jika Anda mencoba mengatur beberapa agen, Anda dapat memilih Kerangka Kerja Agen Kernel Semantik.

[Unit Dasar-dasar Agen AI](https://learn.microsoft.com/en-us/training/modules/ai-agent-fundamentals/3-agent-development) ini mengeksplorasi lebih banyak opsi untuk membangun agen.

# Integrasi dengan layanan Azure lainnya

Mengintegrasikan Azure AI Agent Service dengan layanan Azure lainnya meningkatkan fungsinya. Misalnya, Layanan Agen dapat terhubung ke:

* Azure Functions: Azure AI Agent Service terintegrasi dengan Azure Functions untuk membuat aplikasi cerdas berbasis peristiwa. Pemicu dan pengikatan di Azure Functions memungkinkan agen AI berinteraksi secara dinamis dengan sistem eksternal.
* Azure Storage: Gunakan Azure Storage untuk mengelola file data pembumian yang disediakan pengguna dan menyimpan data dengan aman.
* Azure AI Search: Integrasikan dengan Azure AI Search untuk membumikan agen AI dengan pengetahuan perusahaan yang relevan

Koneksi ke layanan lain dapat dilakukan dalam agen seperti aplikasi terhubung Azure lainnya menggunakan API setiap layanan.

# Latihan - Bangun agen AI

Sekarang kesempatan Anda untuk membangun agen di Azure AI Foundry. Dalam latihan ini, Anda membuat agen dan mengujinya di Taman bermain agen. Anda kemudian akan mengembangkan aplikasi Anda sendiri yang terintegrasi dengan agen melalui Azure AI Agent Service.

## Membuat agen AI (Create an AI agent )

Dalam latihan ini, Anda akan menjelajahi penggunaan alat bawaan di Azure AI Foundry untuk terhubung ke sumber pengetahuan dan menafsirkan kode. Kemudian, Anda akan mengembangkan agen dasar dalam Python atau C# (C# segera hadir).

## Sebelum memulai

Untuk menyelesaikan latihan ini, Anda memerlukan:

* Langganan Azure. Jika Anda belum memilikinya, Anda dapat [mendaftarnya](https://azure.microsoft.com/?azure-portal=true).

## Membuat proyek Azure AI Foundry dan menyebarkan model

Mari kita mulai dengan membuat proyek Azure AI Foundry.

1. Di browser web, buka [portal Azure AI Foundry](https://ai.azure.com/) di dan masuk menggunakan kredensial Azure Anda. Tutup semua tip atau panel mulai cepat yang mungkin terbuka.https://ai.azure.com
2. Di halaman beranda, pilih + Buat proyek.
3. Di wizard Buat proyek, masukkan nama proyek yang sesuai (misalnya, ).my-agent-project
4. Jika Anda belum memiliki hub yang dibuat, Anda akan melihat nama hub baru dan dapat memperluas bagian di bawah ini untuk meninjau sumber daya Azure yang akan dibuat secara otomatis untuk mendukung proyek Anda. Jika Anda menggunakan kembali hub, lewati langkah berikut.
5. Pilih Sesuaikan dan tentukan pengaturan berikut untuk hub Anda

   * Nama hub: Nama unik - misalnya my-ai-hub
   * Langganan: Langganan Azure Anda
   * Grup sumber daya: Buat grup sumber daya baru dengan nama unik (misalnya, ), atau pilih yang sudah adamy-ai-resources
   * Lokasi: Pilih wilayah dari berikut ini:*
      * Eastus
      * Eastus2
      * Swediatengah
      * Westus
      * Westus3

   * Hubungkan Azure AI Services atau Azure OpenAI: Buat sumber daya Layanan AI baru dengan nama yang sesuai (misalnya, ) atau gunakan yang sudah adamy-ai-services
   * Hubungkan Azure AI Search: Lewati koneksi

> Kuota model dibatasi di tingkat penyewa oleh kuota regional. Jika batas kuota tercapai nanti dalam latihan, ada kemungkinan Anda perlu membuat proyek lain di wilayah lain.


6. Pilih Berikutnya dan tinjau konfigurasi Anda. Kemudian pilih Buat dan tunggu proses selesai.
7. Setelah selesai, di bagian Aset saya, pilih Model + titik akhir dan sebarkan model dasar gpt-4 dengan pengaturan berikut:

   * Nama penyebaran: Nama unik untuk penyebaran model Anda - misalnya gpt-4-model
   * Jenis penyebaran: Standar
   * Versi model: turbo-2024-04-09
   * Sumber daya AI yang terhubung: Pilih koneksi sumber daya Azure OpenAI Anda
   * Token per Menit Batas Kurs (ribuan): 5k
   * Filter konten: DefaultV2

8. Pilih Sebarkan dan tunggu penyebaran selesai.

## Membuat agen AI

Sekarang Anda siap untuk membuat agen Anda.

1. Di panel di sebelah kiri untuk proyek Anda, di bagian Build and custom, pilih halaman Agen.
2. Jika diminta untuk memilih sumber daya Azure OpenAI Service, pilih yang dibuat dengan nama hub Anda yang digunakan di atas.
3. Pilih model gpt-4 yang Anda sebarkan di atas.
4. Tunggu hingga daftar agen dimuat, di mana Anda akan melihat agen baru yang dibuat dengan nama default. Pilih, dan ubah nama Agen menjadi MovieTrendAgent.

## Integrasikan alat bawaan

Sekarang setelah Anda membuat agen, Anda siap untuk menyesuaikan perilakunya. Di sini Anda akan menambahkan alat bawaan untuk menemukan informasi terkini dan memvisualisasikan data.

> Tips: Bagian ini menggunakan Pembumian dengan Pencarian Bing, yang memiliki pertimbangan penggunaan dan keamanan tambahan yang tercakup di [halaman gambaran umum](https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/bing-grounding?pivots=overview) dokumentasi.

1. Di panel Pengaturan, perbarui instruksi menjadi:

```
 You are a helpful agent who provides information about movie trends.
 Keep answers concise, but include as much relevant data as possible.
```

2. Pilih tombol Coba di taman bermain untuk melihat perilaku tanpa alat.
3. Di jendela obrolan agen, kirim pertanyaan .What were the 10 most popular movies in 2024?
4. Amati respons, yang akan menunjukkan model dilatih pada tahun 2023 dan tidak memiliki data saat ini.
5. Di panel Pengaturan, gulir ke bawah ke bagian Pengetahuan dan pilih + Tambahkan.
6. Pilih Pembumian dengan Pencarian Bing, lalu pilih tombol + Buat koneksi.
7. Pada halaman portal Microsoft Azure yang muncul, buat sumber daya Pembumian dengan Pencarian Bing dengan pengaturan berikut:

   * Langganan: Langganan Azure Anda
   * Grup sumber daya: Pilih grup sumber daya yang Anda buat dengan proyek Azure AI Foundry Anda
   * Nama: Pilih nama unik secara global (misalnya <your-initials>-bing-search)
   * Wilayah: Global
   * Tingkat harga: Pilih satu-satunya tingkat harga yang tersedia
   * Ketentuan: Pilih kotak centang yang mengonfirmasi bahwa Anda membaca dan memahami pemberitahuan tersebut

8. Navigasikan kembali ke tab Taman bermain Agen dan pilih lagi tombol + Buat koneksi.
9. Di sini Anda akan melihat sumber daya Pencarian Bing Anda. Pilih tombol Tambahkan koneksi, dan setelah terhubung, klik Hubungkan.
10. Di panel Pengaturan, temukan bagian alat Tindakan dan pilih + Tambahkan.
11. Pilih Penerjemah Kode, lalu simpan tanpa mengunggah file apa pun.
12. Di jendela obrolan, kirim prompt 
> What were the 10 most popular movies in 2024? Chart out the total gross revenue for those movies

13. Meskipun respons mungkin memakan waktu sedikit lebih lama, Anda akan melihat agen Anda mengakses sumber daya Pencarian Bing Anda untuk data film saat ini, lalu menggunakan informasi tersebut dalam kode Python untuk menghasilkan bagan.
14. Tinjau hasilnya, yang harus menyertakan bagan dengan 10 film paling populer dari tahun 2024 dengan pendapatan kotor yang dipetakan dalam grafik. Jika Anda mengarahkan kursor ke pesan di atas yang dimulai dengan code_interpreter, Anda dapat melihat kode yang ditulisnya untuk menghasilkan bagan.

Di sini Anda melihat agen Anda mencari informasi yang tepat tentang Bing, menulis kode untuk membuat diagram, dan mengembalikannya kepada Anda semua tanpa Anda mengembangkan kode apa pun untuk koneksi tersebut! Agen dapat menggunakan kekuatan model bahasa untuk memahami apa yang Anda cari dan cara membuatnya, memungkinkannya menyelesaikan tugas yang sebelumnya sangat sulit atau tidak mungkin.

> Penting: Menurut [persyaratan penggunaan dan penggunaan dan tampilan](https://www.microsoft.com/en-us/bing/apis/grounding-legal#use-and-display-requirements) Grounding with Bing, Anda harus menampilkan URL situs web dan URL kueri penelusuran Bing di antarmuka kustom Anda. Jika menggunakan alat ini di aplikasi Anda sendiri, pastikan untuk mengikuti panduan tersebut.

## Mengembangkan agen di aplikasi Anda

Sekarang setelah Anda melihat cara kerja agen dan bagaimana mereka dapat menyelesaikan tugas atas nama Anda, mari kita kembangkan aplikasi yang mengimplementasikan agen menggunakan alat bawaan yang sama.

### Siapkan konfigurasi aplikasi

1. Di portal Azure AI Foundry, lihat halaman Gambaran Umum untuk proyek Anda.
2. Di area Detail proyek, perhatikan string koneksi Proyek. Anda akan menggunakan string koneksi ini untuk menyambungkan ke proyek Anda di aplikasi klien.
3. Buka tab browser baru (menjaga portal Azure AI Foundry tetap terbuka di tab yang ada). Kemudian di tab baru, telusuri [portal Microsoft Azure](https://portal.azure.com/) di ; masuk dengan kredensial Azure Anda jika diminta.https://portal.azure.com

4. Gunakan tombol [>_] di sebelah kanan bilah pencarian di bagian atas halaman untuk membuat Cloud Shell baru di portal Microsoft Azure, memilih lingkungan PowerShell. Shell cloud menyediakan antarmuka baris perintah di panel di bagian bawah portal Microsoft Azure.

> Catatan: Jika sebelumnya Anda telah membuat shell cloud yang menggunakan lingkungan Bash, alihkan ke PowerShell

5. Di toolbar cloud shell, di menu Pengaturan, pilih Buka versi Klasik (ini diperlukan untuk menggunakan editor kode).

> Tips: Saat Anda menempelkan perintah ke cloudshell, ouput mungkin memakan sebagian besar buffer layar. Anda dapat menghapus layar dengan memasukkan perintah untuk memudahkan fokus pada setiap tugas.cls

6. Di panel PowerShell, masukkan perintah berikut untuk mengkloning repositori GitHub untuk latihan ini:

```
 rm -r mslearn-ai-agents -f
 git clone https://github.com/microsoftlearning/mslearn-ai-agents ai-agents
```

7. Setelah repositori dikloning, navigasikan ke folder yang berisi file kode aplikasi:

```
cd ai-agents/Labfiles/02-build-ai-agent/Python
```

8. Di panel baris perintah cloud shell, masukkan perintah berikut untuk menginstal pustaka yang akan Anda gunakan, yaitu:
   * python-dotenv : Digunakan untuk memuat pengaturan dari file konfigurasi aplikasi.
   * azure-identity: Digunakan untuk mengautentikasi dengan kredensial ID Entra.
   * azure-ai-projects: Digunakan untuk bekerja dengan proyek Azure AI Foundry.

```
pip install python-dotenv azure-identity azure-ai-projects
```

9. Masukkan perintah berikut untuk mengedit file konfigurasi yang telah disediakan:

```
code .env
```
File dibuka di editor kode.

10. Dalam file kode, ganti placeholder your_project_endpoint dengan string koneksi untuk proyek Anda (disalin dari halaman Gambaran Umum proyek di portal Azure AI Foundry), dan placeholder your_model_deployment dengan nama yang Anda tetapkan untuk penyebaran model GPT-4 Anda.
11. Di taman bermain Agen, salin nama yang ditampilkan di panel Penyiapan untuk sumber daya Bing Anda dan masukkan di tempat penampung your_bing_connection.
12. Setelah Anda mengganti placeholder, gunakan perintah CTRL+S untuk menyimpan perubahan, lalu gunakan perintah CTRL+Q untuk menutup editor kode sambil menjaga baris perintah cloud shell tetap terbuka.

### Tulis kode untuk terhubung ke proyek Anda dan mengobrol dengan model Anda

> Tips: Saat Anda menambahkan kode, pastikan untuk mempertahankan lekukan yang benar.

1. Masukkan perintah berikut untuk mengedit file kode yang telah disediakan:

```
code basic-agent.py
```

> Tip: Dalam latihan ini, Anda benar-benar membangun seluruh agen sebagian besar dari awal di aplikasi Anda untuk memahami cara melakukannya. Selama pengembangan Anda sendiri, Anda dapat mereferensikan ID agen agen yang Anda buat di portal Foundry untuk menggunakan definisi agen tersebut dengan menggunakan .project_client.agents.get_agent("<agent_id>")

1. Tinjau pustaka yang disertakan, perhatikan pustaka Azure AI Projects untuk klien dan alat.
2. Dalam definisi untuk alat inisialisasi, tambahkan kode berikut untuk membuat definisi alat dan set alat:

```
 def initialize_tools():
     # Create bing grounding tool
     bing_connection = project_client.connections.get(
         connection_name=os.getenv("BING_CONNECTION_NAME")
     )
     conn_id = bing_connection.id
     bing = BingGroundingTool(connection_id=conn_id)
    
     # Create code interpreter tool
     code_interpreter = CodeInterpreterTool()
    
     # Create toolset of tools
     toolset = ToolSet()
     toolset.add(bing)
     toolset.add(code_interpreter)
     return toolset
```

3. Di bawah komentar Buat agen, tambahkan kode berikut untuk membuat agen Anda:
```
 # Create an agent
 agent = project_client.agents.create_agent(
     model=deployed_model,
     name="my-agent",
     instructions="You are a helpful agent who provides information about movie trends. Keep answers concise, but include as much relevant data as possible.",
     toolset=toolset,
 )
 print(f"Created agent, agent ID: {agent.id}")

 # Create a thread
 thread = project_client.agents.create_thread()
 print(f"Created thread, thread ID: {thread.id}")

 # Create a message
 message = project_client.agents.create_message(
     thread_id=thread.id,
     role="user",
     content="What were the 10 most popular movies in 2024? Chart out the total gross revenue for those movies",
 )
 print(f"Created message, message ID: {message.id}")
```

4. Tinjau kode yang baru saja Anda tambahkan, perhatikan pembuatan agen, utas, dan pesan.
5. Di bawah komentar Jalankan agen, tambahkan kode berikut untuk menjalankan agen Anda dan mendapatkan pesan dari utas, mencatat panggilan klien yang diperlukan untuk melakukannya:
```
 # Run the agent
 run = project_client.agents.create_and_process_run(thread_id=thread.id, assistant_id=agent.id)
 print(f"Run finished with status: {run.status}")

 if run.status == "failed":
     # Check if you got "Rate limit is exceeded.", then you want to get more quota
     print(f"Run failed: {run.last_error}")

 # Get messages from the thread
 messages = project_client.agents.list_messages(thread_id=thread.id)
```

6. Gunakan perintah CTRL+S untuk menyimpan perubahan Anda pada file kode, lalu gunakan perintah CTRL+Q untuk menutup editor kode sambil menjaga baris perintah cloud shell tetap terbuka.

### Masuk ke Azure dan jalankan aplikasi

Sekarang setelah kode selesai, saatnya menjalankan aplikasi.

1. Di panel baris perintah cloud shell, masukkan perintah berikut untuk masuk ke Azure.

```
 az login
```

> Anda harus masuk ke Azure - meskipun sesi cloud shell sudah diautentikasi.

2. Saat diminta, ikuti petunjuk untuk membuka halaman masuk di tab baru dan masukkan kode autentikasi yang disediakan dan kredensial Azure Anda. Kemudian selesaikan proses masuk di baris perintah, pilih langganan yang berisi hub Azure AI Foundry Anda jika diminta.

3. Setelah Anda masuk, masukkan perintah berikut untuk menjalankan aplikasi:

```
python basic-agent.py
```

4. Amati output, yang akan menampilkan respons teks agen dan unduh file gambar. Buka file tersebut dengan perintah berikut, dan Anda akan melihat agen Anda telah membuat bagan grafis dengan pendapatan film:

```
download ./<your_image_filename>
```

5. Jangan ragu untuk mengedit konten pesan untuk mencoba pertanyaan lain, seperti film populer dari tahun lain atau genre tertentu.

## Bersihkan

Sekarang setelah Anda menyelesaikan latihan, Anda harus menghapus sumber daya cloud yang telah Anda buat untuk menghindari penggunaan sumber daya yang tidak perlu.

1. Buka [portal Microsoft Azure](https://portal.azure.com/) di dan lihat konten grup sumber daya tempat Anda menyebarkan sumber daya hub yang digunakan dalam latihan ini.https://portal.azure.com
2. Pada toolbar, pilih Hapus grup sumber daya.
3. Masukkan nama grup sumber daya dan konfirmasikan bahwa Anda ingin menghapusnya.

![image](https://github.com/user-attachments/assets/66112a9f-5534-40de-aae0-ea8e83b95e5d)

# Ringkasan

Agen AI mewakili kemajuan yang signifikan di bidang kecerdasan buatan, menawarkan banyak manfaat bagi bisnis dan individu. Dengan mengotomatiskan tugas rutin, meningkatkan pengambilan keputusan, dan memberikan solusi yang dapat diskalakan, agen AI mengubah cara kita bekerja dan berinteraksi dengan teknologi. Seiring dengan terus berkembangnya agen-agen ini, aplikasi potensial mereka hanya akan berkembang, mendorong inovasi dan efisiensi lebih lanjut di berbagai sektor.

Dalam modul ini, Anda belajar tentang tujuan Azure AI Agent Service, fitur utamanya, proses penyiapan, dan kemampuan integrasinya dengan layanan Azure AI lainnya. Kami juga mengatasi tantangan membangun, menerapkan, dan menskalakan agen AI. Azure AI Agent Service memecahkan beberapa tantangan ini, menyediakan lingkungan yang dikelola sepenuhnya untuk membuat agen AI berkualitas tinggi yang dapat diperluas dengan pengkodean dan manajemen infrastruktur minimal.

Teknik yang dibahas dalam modul ini menunjukkan beberapa keunggulan, termasuk pemanggilan alat otomatis, manajemen data yang aman, dan pemilihan model yang fleksibel. Fitur-fitur ini memungkinkan pengembang untuk fokus menciptakan solusi cerdas sambil memastikan keamanan dan kepatuhan tingkat perusahaan. Dampak bisnis mencakup proses pengembangan yang efisien, pengurangan overhead operasional, dan kemampuan AI yang ditingkatkan.

Setelah menyelesaikan modul ini, Anda sekarang dapat:

* Menjelaskan tujuan agen AI
* Menjelaskan fitur utama Azure AI Agent Service
* Membangun agen menggunakan Azure AI Agent Service
* Mengintegrasikan agen di Azure AI Agent Service ke dalam aplikasi Anda sendiri

## Bacaan lebih lanjut:

* [Panduan Mulai Cepat untuk Azure AI Agent Service](https://learn.microsoft.com/en-us/azure/ai-services/agents/quickstart)
* [Apa yang baru di Azure AI Agent Service](https://learn.microsoft.com/en-us/azure/ai-services/agents/whats-new)
* Untuk instruksi terperinci, lihat [panduan mulai cepat](https://learn.microsoft.com/en-us/azure/ai-services/agents/quickstart).