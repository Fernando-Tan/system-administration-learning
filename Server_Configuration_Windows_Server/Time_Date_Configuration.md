# Time and Date Configuration pada Windows Server 2025

Untuk melakukan konfigurasi tanggal dan waktu pada Windows Server, dapat dilakukan<br>
langkah-langkah berikut:<br><br>

### Timezone Configuration

- Get-TimeZone --> Memperoleh informasi Timezone saat ini<br><br>
![TimeZone Check](/Server_Configuration_Windows_Server/images/time_and_date/1.png)<br><br>

- Get-Timezone -ListAvailable --> Melihat Timezone yang tersedia<br><br>
![TimeZone Check](/Server_Configuration_Windows_Server/images/time_and_date/2.png)<br><br>

- Get-Timezone -ListAvailable | Where-Object {$_.DisplayName -Like "*Jakarta*"} --> Melihat Timezone dengan filter<br><br>
![TimeZone Check](/Server_Configuration_Windows_Server/images/time_and_date/3.png)<br><br>

- Set-Timezone -ID "id_timezone" --> Mengubah timezone<br><br>
![TimeZone Check](/Server_Configuration_Windows_Server/images/time_and_date/4.png)<br><br>

- Get-TimeZone --> Check perubahan timezone<br><br>

### Date Configuration

Dalam Date Configuration pada Windows Server 2025, terdapat 2 metode, yaitu manual dan NTP Server.<br>
Berikut ini cara konfigurasi tanggal:<br><br>

### Manual Setup

- Get-Date --> Mengambil informasi tanggal saat ini<br><br>
![Ambil informasi tanggal](/Server_Configuration_Windows_Server/images/time_and_date/5.png)<br><br>

- Set-Date -Date ([datetime]::new(tahun, bulan, tanggal, jam, menit, detik)) --> Mengatur tanggal baru<br><br>
![Atur tanggal manual](/Server_Configuration_Windows_Server/images/time_and_date/6.png)<br><br>


### NTP Server Connect Setup

- w32tm /query /status --> Check status koneksi ke NTP Server<br><br>
![Check status NTP Connect](/Server_Configuration_Windows_Server/images/time_and_date/7.png)<br><br>

- w32tm /query /source --> Check sumber NTP saat ini atau koneksi terakhir<br><br>
![Check Source NTP Server](/Server_Configuration_Windows_Server/images/time_and_date/8.png)<br><br>

- w32tm /config /manualpeerlist:"domain_ntp_server,0x8"  /syncfromflags:manual /update<br>
--> Mengatur sumber waktu NTP Server<br><br>
![Set NTP Server Source](/Server_Configuration_Windows_Server/images/time_and_date/9.png)<br><br>

- w32tm /resync --> Menyinkronisasi waktu komputer dengan NTP Server<br><br>
![Sinkronisasi waktu NTP](/Server_Configuration_Windows_Server/images/time_and_date/10.png)<br><br>

Ada kondisi di mana muncul error seperti pada gambar di atas, penyebab umumnya adalah karena<br>
selisih waktu antara waktu komputer dan NTP Server melebihi batas koreksi waktu dari NTP Server.<br>
solusi dari masalah ini adalah dengan mengatur waktu dan tanggal secara manual hingga mendekati<br>
waktu pada NTP Server.<br><br> 

- Check Selisih waktu menggunakan perintah "w32tm /stripchart /computer:nama_ntp_server /dataonly /samples:jumlah_sampel"<br><br>
![Cek Selisih Waktu](/Server_Configuration_Windows_Server/images/time_and_date/11.png)<br><br>

- Gunakan perintah "Set-Date -Date ([datetime]:new(tahun, bulan, tanggal, jam, waktu, menit))" untuk mengubah waktu komputer<br>
mendekati waktu NTP Server yang digunakan.<br><br>

- Setelah selesai, gunakan kembali perintah "w32tm /resync" untuk sinkronisasi<br><br>
![Sinkronisasi waktu NTP](/Server_Configuration_Windows_Server/images/time_and_date/12.png)<br><br>


