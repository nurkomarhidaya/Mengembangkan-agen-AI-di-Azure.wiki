Welcome to the Mengembangkan-agen-AI-di-Azure wiki!

Azure AI Agent Service adalah layanan terkelola penuh yang dirancang untuk memberdayakan pengembang membangun, menyebarkan, dan menskalakan agen AI berkualitas tinggi dan dapat diperluas dengan aman tanpa perlu mengelola sumber daya komputasi dan penyimpanan yang mendasarinya.

Bayangkan Anda bekerja di industri perawatan kesehatan, di mana ada kebutuhan untuk mengotomatiskan interaksi pasien dan merampingkan tugas administrasi. Organisasi Anda ingin mengembangkan agen AI yang dapat menangani pertanyaan pasien, menjadwalkan janji temu, dan memberikan informasi medis berdasarkan data real-time. Namun, mengelola infrastruktur dan memastikan keamanan data merupakan tantangan yang signifikan. Azure AI Agent Service menawarkan solusi dengan memungkinkan Anda membuat agen AI yang disesuaikan dengan kebutuhan Anda melalui instruksi kustom dan alat canggih. Layanan ini menyederhanakan proses pengembangan, mengurangi jumlah kode yang diperlukan, dan mengelola infrastruktur yang mendasarinya, memungkinkan Anda untuk fokus membangun solusi AI berkualitas tinggi.

Dalam modul ini, Anda akan mempelajari tentang tujuan, fitur utama, proses penyiapan, dan kemampuan integrasi Azure AI Agent Service.

Setelah menyelesaikan modul ini, Anda akan dapat:

* Menjelaskan tujuan agen AI
* Menjelaskan fitur utama Azure AI Agent Service
* Membangun agen menggunakan Azure AI Agent Service
* Mengintegrasikan agen di Azure AI Agent Service ke dalam aplikasi Anda sendiri

# Apa itu agen AI

Agen AI adalah layanan perangkat lunak yang menggunakan AI generatif untuk memahami dan melakukan tugas atas nama pengguna atau program lain. Agen ini memanfaatkan model AI canggih untuk memahami konteks, membuat keputusan, memanfaatkan data pembumian, dan mengambil tindakan untuk mencapai tujuan tertentu. Tidak seperti aplikasi tradisional, agen AI dapat beroperasi secara mandiri, menjalankan alur kerja yang kompleks dan mengotomatiskan proses tanpa memerlukan campur tangan manusia yang konstan. Evolusi AI generatif memungkinkan agen untuk berperilaku cerdas atas nama kita, mengubah cara kita dapat memanfaatkan dan mengintegrasikan agen ini.

Memahami apa itu agen AI dan cara memanfaatkannya sangat penting untuk menggunakan AI secara efektif untuk mengotomatiskan tugas, membuat keputusan yang tepat, dan meningkatkan pengalaman pengguna. Pengetahuan ini memungkinkan organisasi untuk menerapkan agen AI secara strategis, memaksimalkan potensi mereka untuk mendorong inovasi, meningkatkan efisiensi, dan mencapai tujuan bisnis.

# Mengapa agen AI berguna?

Agen AI sangat berguna karena beberapa alasan:

* Otomatisasi Tugas Rutin: Agen AI dapat menangani tugas-tugas berulang dan biasa, membebaskan pekerja manusia untuk fokus pada aktivitas yang lebih strategis dan kreatif. Hal ini mengarah pada peningkatan produktivitas dan efisiensi.
* Pengambilan Keputusan yang Ditingkatkan: Dengan memproses data dalam jumlah besar dan memberikan wawasan, agen AI mendukung pengambilan keputusan yang lebih baik. Mereka dapat menganalisis tren, memprediksi hasil, dan menawarkan rekomendasi berdasarkan data real-time.
* Kemampuan Pengambilan Keputusan: Agen AI dapat menggunakan algoritme pengambilan keputusan canggih dan model pembelajaran mesin untuk menganalisis data dan membuat keputusan yang tepat. Hal ini memungkinkan mereka untuk menangani skenario kompleks dan memberikan wawasan yang dapat ditindaklanjuti, sedangkan model obrolan AI generatif terutama berfokus pada menghasilkan respons berbasis teks.
* Skalabilitas: Agen AI dapat menskalakan operasi tanpa memerlukan peningkatan sumber daya manusia yang proporsional. Ini sangat bermanfaat bagi bisnis yang ingin tumbuh tanpa meningkatkan biaya operasional secara signifikan.
* Ketersediaan 24/7: Seperti semua perangkat lunak, agen AI dapat beroperasi terus menerus tanpa jeda, memastikan bahwa tugas diselesaikan dengan segera dan layanan pelanggan tersedia sepanjang waktu.

Agen dibuat untuk mensimulasikan kecerdasan seperti manusia dan dapat diterapkan di berbagai domain seperti layanan pelanggan, analisis data, otomatisasi, dan banyak lagi.

# Contoh Kasus penggunaan agen AIC

Agen AI memiliki berbagai aplikasi di berbagai industri. Berikut adalah beberapa contoh penting:

## Agen produktivitas pribadi

Agen produktivitas pribadi membantu individu dengan tugas sehari-hari seperti menjadwalkan rapat, mengirim email, dan mengelola daftar tugas. Misalnya, Microsoft 365 Copilot dapat membantu pengguna menyusun dokumen, membuat presentasi, dan menganalisis data dalam rangkaian Microsoft Office.

## Agen penelitian

Agen riset terus memantau tren pasar, mengumpulkan data, dan menghasilkan laporan. Agen ini dapat digunakan dalam layanan keuangan untuk melacak kinerja saham, dalam perawatan kesehatan untuk tetap diperbarui dengan penelitian medis terbaru, atau dalam pemasaran untuk menganalisis perilaku konsumen.

## Agen penjualan

Agen penjualan mengotomatiskan proses perolehan prospek dan kualifikasi. Mereka dapat meneliti prospek potensial, mengirim pesan tindak lanjut yang dipersonalisasi, dan bahkan menjadwalkan panggilan penjualan. Otomatisasi ini membantu tim penjualan fokus pada penutupan transaksi daripada tugas administratif.

## Agen layanan pelanggan

Agen layanan pelanggan menangani pertanyaan rutin, memberikan informasi, dan menyelesaikan masalah umum. Mereka dapat diintegrasikan ke dalam chatbot di situs web atau platform perpesanan, menawarkan dukungan instan kepada pelanggan. Misalnya, Cineplex menggunakan agen AI untuk memproses permintaan pengembalian dana, secara signifikan mengurangi waktu penanganan dan meningkatkan kepuasan pelanggan.

## Agen pengembang

Agen pengembang membantu dalam tugas pengembangan perangkat lunak seperti tinjauan kode, perbaikan bug, dan manajemen repositori. Mereka dapat secara otomatis memperbarui basis kode, menyarankan peningkatan, dan memastikan bahwa standar pengkodean dipertahankan. GitHub Copilot adalah contoh yang bagus dari agen pengembang.

> Untuk mempelajari selengkapnya tentang GitHub Copilot, jelajahi jalur pembelajaran [dasar-dasar GitHub Copilot](https://learn.microsoft.com/en-us/training/paths/copilot/).


# Cara membangun agen

Agen dapat dibangun dengan berbagai layanan dan platform, termasuk Microsoft 365, Semantic Kernel, dan Azure AI Agent Service. Sisa modul ini akan berfokus pada Layanan Agen AI, namun ada jalur pembelajaran independen di Microsoft Learn untuk layanan lainnya.

> Anda dapat menjelajahi lebih lanjut tentang agen secara umum dengan modul [Dasar-dasar agen AI](https://learn.microsoft.com/en-us/training/modules/ai-agent-fundamentals).

