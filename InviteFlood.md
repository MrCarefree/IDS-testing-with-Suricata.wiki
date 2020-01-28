# Inviteflood
Alat untuk melakukan banjir pesan SIP / SDP INVITE melalui UDP / IP. Itu diuji pada platform Linux Red Hat Fedora Core 4 (Pentium IV, 2,5 GHz), tetapi diharapkan alat ini akan berhasil membangun dan mengeksekusi pada berbagai distribusi Linux.

# Inviteflood DDoS
Menggunakan antarmuka eth0 (eth0) dan pengguna yang disediakan (5000), banjir domain target (139.180.219.239) dan target banjir (139.180.219.239) menggunakan 1000 paket (1000):

![inviteflood kali](https://user-images.githubusercontent.com/14372597/73269229-04299c80-420f-11ea-8792-632266f3c51d.PNG)

Setelah proses banjir selesai di server Suricata, periksa log dengan perintah berikut:
`tail -f /var/log/suricata/fast.log`

![inviteflood test](https://user-images.githubusercontent.com/14372597/73269228-04299c80-420f-11ea-8045-b7f20c9de6d8.PNG)