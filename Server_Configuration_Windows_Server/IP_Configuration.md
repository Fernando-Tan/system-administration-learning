# IP Configuration Pada Windows Server 2025 via Powershell

Untuk melakukan konfigurasi IP Address pada Windows Server 2025 via Powershell,<br>
kita dapat menggunakan beberapa perintah terminal sebagai berikut:<br><br>

## Konfigurasi Static IP

<br><br>
- Ketikkan perintah "Get-NetAdapter" --> Mencari informasi adapter<br>
![Check Adapter](/Server_Configuration_Windows_Server/images/ipconfig/1.png)<br><br>

- Set-NetIPInterface -InterfaceAlias "nama adapter" -AddressFamily IPv4 -Dhcp Disable --> Mematikan dhcp client<br><br>
![Change Mode IP](/Server_Configuration_Windows_Server/images/ipconfig/2.png)<br><br>

- New-NetIPAddress -InterfaceAlias "nama adapter" -IPAddress "IP_Anda" -PrefixLength 24 -DefaultGateway "IP_Gateway"<br>
--> Mengatur IP Komputer<br><br>
![New IP Config](/Server_Configuration_Windows_Server/images/ipconfig/3.png)<br><br>

- Set-DnsClientServerAddress -InterfaceAlias "nama adapter" -ServerAddresses ("IP_DNS_Utama", "IP_DNS_Alternatif")<br>
--> Mengatur IP DNS Server<br><br>
![DNS Server IP](/Server_Configuration_Windows_Server/images/ipconfig/4.png)<br><br>

- Get-NetIPConfiguration --> Mengecek hasil konfigurasi IP<br><br>
![Check IP Configuration](/Server_Configuration_Windows_Server/images/ipconfig/5.png)<br><br>


### Jika ingin mengubah IP atau Prefix dapat menggunakan perintah berikut:<br><br>

- Remove-NetIPAddress -InterfaceAlias "nama adapter" -IPAddress "IP_Lama" -Confirm:$false --> Hapus IP saat ini<br><br>
![Remove IP](/Server_Configuration_Windows_Server/images/ipconfig/6.png)<br><br>

- New-NetIPAddress -InterfaceAlias "nama adapter" -IPAddress "IP_Baru" -PrefixLength 24 --> Konfigurasi IP baru<br><br>
![New IP](/Server_Configuration_Windows_Server/images/ipconfig/7.png)<br><br>

- Get-NetIPConfiguration --> Check Hasil Konfigurasi IP<br><br>


### Jika ingin mengubah Default Gateway dapat menggunakan perintah berikut:<br><br>

- Remove-NetRoute -InterfaceAlias "nama adapter" -DestinationPrefix "0.0.0.0/0" -NextHop "IP_Gateway_Lama" -Confirm:$False<br>
--> Hapus gateway saat ini<br><br>
![Remove Gateway](/Server_Configuration_Windows_Server/images/ipconfig/8.png)<br><br>

- New-NetRoute -InterfaceAlias "nama adapter" -DestinationPrefix "0.0.0.0/0" -NextHop "IP_Gateway_Baru"<br>
--> Buat gateway baru<br><br>
![New Gateway](/Server_Configuration_Windows_Server/images/ipconfig/9.png)<br><br>

### Jika ingin mengubah IP DNS Server dapat menggunakan perintah berikut:<br><br>

- Set-DnsCLientServerAddress -InterfaceAlias "Nama adapter" -ServerAddresses ("IP_DNS_Baru", "IP_DNS_Baru")<br>
--> Konfigurasi IP DNS Baru<br><br>
![New DNS](/Server_Configuration_Windows_Server/images/ipconfig/10.png)<br><br>

- Get-NetIPConfiguration --> Check hasil konfigurasi IP<br><br>

## Konfigurasi IP DHCP

- Remove-NetRoute -InterfaceAlias "nama adapter" -DestinationPrefix "0.0.0.0/0" -NextHop "IP_Gateway_Lama" -Confirm:$False<br>
--> Hapus gateway saat ini<br><br>

- Set-NetIPInterface -InterfaceAlias "nama adapter" -AddressFamily IPv4 -Dhcp Enabled --> Ubah konfigurasi Static ke DHCP<br><br>
![Enable DHCP](/Server_Configuration_Windows_Server/images/ipconfig/11.png)<br><br>

- Set-DnsCLientServerAddress -InterfaceAlias "nama adapter" -ResetServerAddresses --> Ubah DNS menjadi mode DHCP<br><br>
![DHCP DNS](/Server_Configuration_Windows_Server/images/ipconfig/12.png)<br><br>

- Get-NetIPConfiguration --> Check hasil konfigurasi IP<br><br>