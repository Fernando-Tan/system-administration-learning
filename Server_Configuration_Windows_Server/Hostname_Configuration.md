# Hostname Configuration pada Windows Server

- Untuk melakukan konfigurasi hostname, pertama-tama buka windows PowerShell dengan menekan<br>
tombol start dan ketikkan "PowerShell" pilih "Run As Administrator"<br><br>
![Start](/Server_Configuration_Windows_Server/images/hostname/1.png)<br>

- Ketikkan perintah "Get-ComputerInfo | Select-Object CsName"  --> mengecek hostname saat ini<br><br>
![Change Hostname](/Server_Configuration_Windows_Server/images/hostname/2.png)<br>

- Rename-Computer -NewName "hostname_baru" --> Mengganti Hostname<br><br>
![Change Hostname](/Server_Configuration_Windows_Server/images/hostname/3.png)<br>

- Restart-Computer --> Restart Sistem Operasi Windows<br><br>
![Change Hostname](/Server_Configuration_Windows_Server/images/hostname/4.png)<br>

- Lakukan pengecekan dengan perintah "Get-ComputerInfo | Select-Object CsName"<br>
pastikan bahwa perubahan berhasil<br>
![Change Hostname](/Server_Configuration_Windows_Server/images/hostname/5.png)<br>