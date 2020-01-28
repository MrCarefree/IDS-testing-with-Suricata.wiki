# NMAP
Nmap ("Network Mapper") adalah utilitas (lisensi) sumber gratis dan terbuka untuk penemuan jaringan dan audit keamanan. Banyak sistem dan administrator jaringan juga merasa berguna untuk tugas-tugas seperti inventaris jaringan, mengelola jadwal peningkatan layanan, dan memantau waktu aktif host atau layanan. Nmap menggunakan paket IP mentah dengan cara baru untuk menentukan host apa yang tersedia di jaringan, layanan apa (nama aplikasi dan versi) yang ditawarkan host tersebut, sistem operasi apa (dan versi OS) yang mereka jalankan, jenis paket filter / firewall apa sedang digunakan, dan puluhan karakteristik lainnya. Itu dirancang untuk secara cepat memindai jaringan besar, tetapi berfungsi dengan baik terhadap host tunggal. Nmap berjalan pada semua sistem operasi komputer utama, dan paket-paket biner resmi tersedia untuk Linux, Windows, dan Mac OS X. Selain garis perintah klasik yang dapat dieksekusi Nmap, paket Nmap mencakup GUI canggih dan penampil hasil (Zenmap), sebuah transfer data yang fleksibel, pengalihan, dan alat debugging (Ncat), sebuah utilitas untuk membandingkan hasil pemindaian (Ndiff), dan sebuah generasi paket dan alat analisis respons (Nping).

# NMAP Port Scanning
Memindai dalam mode verbose (-v), mengaktifkan deteksi OS, deteksi versi, pemindaian skrip, dan traceroute (-A), dengan deteksi versi (-sV) terhadap IP target (139.180.219.239):

![nmap kali](https://user-images.githubusercontent.com/14372597/73268649-ea3b8a00-420d-11ea-966b-755c292bb5fc.PNG)

![nmap kali 2](https://user-images.githubusercontent.com/14372597/73268697-04756800-420e-11ea-8b65-0d0edac95a01.PNG)

Setelah proses nmap selesai di server Suricata, periksa log dengan perintah berikut:
`tail -f /var/log/suricata/fast.log`

![nmap test](https://user-images.githubusercontent.com/14372597/73268705-06d7c200-420e-11ea-8e32-51c0b80c1c45.PNG)

![nmap test 2](https://user-images.githubusercontent.com/14372597/73268709-0808ef00-420e-11ea-97e6-7cade2935570.PNG)
