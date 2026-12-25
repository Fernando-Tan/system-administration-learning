Windows Server 2025 Installation pada VMWare Workstation Pro 26H2

Dalam menginstall sistem operasi Windows Server 2025, kita perlu mengetahui terlebih dahulu spesifikasi Hardware<br>
yang dibutuhkan oleh sistem operasi Windows Server 2025. Berikut ini spefisikasi minimum Hardware Windows Server 2025:<br>
- 1.4-GHz 64-bit processor
- RAM 2 GB for Server Core, 4 GB for Desktop Experience
- Storage 32 GB
- An Ethernet adapter that can achieve a throughput of at least 1 gigabit per second

Setelah mengetahui dan memahami kebutuhan minimum perangkat keras dari Windows Server 2025, selanjutnya kita bisa memulai<br>
proses instalasi sistem operasinya.<br><br>


Pertama pastikan telah mengunduh file ISO windows server 2025 melalui sumber resmi berikut:<br>
https://go.microsoft.com/fwlink/?linkid=2345730&clcid=0x409&culture=en-us&country=us<br>

Setelah mempersiapkan ISO, buka software VMWare Workstation Pro, klik "create new virtual machine" atau bisa gunakan short cut "ctrl + N"<br><br>
![Buka_software](/Windows_Server_2025_Installation/1.png)<br>

Pada menu wizard yang muncul, pilih "Typical (Recommended)" dan klik "Next"<br><br>
![Wizard1](/Windows_Server_2025_Installation/2.png)<br>

Kemudian pilih "I will install the operating system later" dan klik "Next"<br><br>
![Wizard2](/Windows_Server_2025_Installation/3.png)<br>

Selanjutnya pilih Microsoft Windows dan cari versi Windows Server 2025 dan klik "Next"<br><br>
![Wizard3](/Windows_Server_2025_Installation/4.png)<br>

Berikan nama virtual machine sesuai keinginan dan tentukan lokasi penyimpanan file virtual machine<br><br>
![Wizard4](/Windows_Server_2025_Installation/5.png)<br>

Pada kapasitas penyimpanan, atur sesuai kebutuhan, dalam kondisi saya, saya akan mengatur kapasitas penyimpanannya dengan ukuran 80 GB<br><br>
![Wizard5](/Windows_Server_2025_Installation/6.png)<br>

Pada wizard terakhir, klik "Costumize Hardware"<br><br>
![Wizard6](/Windows_Server_2025_Installation/7.png)<br>

Pada bagian pengaturan kapasitas Ram, atur ke 4096 MB atau 4 GB<br><br>
![Wizard7](/Windows_Server_2025_Installation/8.png)<br>

Kemudian pada pengaturan processor atur agar menjadi 3 total processor core<br><br>
![Wizard8](/Windows_Server_2025_Installation/9.png)<br>

Selanjutnya pada menu "New CD/DVD (SATA)" pilih 'Use ISO image file" dan pilih ISO Windows Server 2025<br><br>
![Wizard9](/Windows_Server_2025_Installation/10.png)<br>

Akhiri dengan klik "Close" dan "Finish"<br><br>

Setelah pengaturan awal sistem operasi selesai dilakukan, klik "Power On This Virtual Machine"<br><br>
![Installation1](/Windows_Server_2025_Installation/11.png)<br>

Pada tampilan di bawah ini, tekan tombol "Enter"<br><br>
![Installation2](/Windows_Server_2025_Installation/12.png)<br>

Pada menu languange setting, atur sesuai kebutuhan kalian, dalam kasus saya, saya langsung klik "Next"<br><br>
![Installation1](/Windows_Server_2025_Installation/13.png)<br>

Pada keyboard setting, sesuaikan dengan keyboard yang kalian gunakan saat ini, jika kalian menggunakan keyboard standar<br>
langsung saja klik "Next"<br><br>
![Installation1](/Windows_Server_2025_Installation/14.png)<br>

Centang kotak checkbox dan pilih Install Windows Server<br><br>
![Installation1](/Windows_Server_2025_Installation/15.png)<br>

Pada menu "Select Image" pilih tipe Windows Server 2025 yang kalian inginkan, dalam kasus saya, saya akan memilih<br>
Windows Server 2025 Datacenter evaluation (Desktop Experience)<br><br>
![Installation1](/Windows_Server_2025_Installation/16.png)<br>

Pada menu software License, klik "Accept"<br><br>
![Installation1](/Windows_Server_2025_Installation/17.png)<br>

Pada menu pengaturan penyimpanan, atur sesuai kebutuhan kalian, dalam kasus saya, saya langsung klik "Next"<br><br>
![Installation1](/Windows_Server_2025_Installation/18.png)<br>

Pada menu "Ready to Install" klik "Install" dan tunggu hingga proses instalasi selesai<br><br>
![Installation1](/Windows_Server_2025_Installation/19.png)<br>

Setelah proses instalasi selesai, buat password untuk akun administrator<br><br>
![Installation1](/Windows_Server_2025_Installation/20.png)<br>

Tampilan Windows Server 2025 setelah instalasi<br><br>
![Installation1](/Windows_Server_2025_Installation/21.png)