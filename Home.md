Annisa Fazriny Juanto Putri
D11161004
Teknik Informatika

Sebelum memulai tugas ada syarat syarat tertentu yang harus dipenuhi

Berikut syarat yang harus terpenuhi adalah :

1 Web server apache2 harus sudah terinstall.
2 Database server sudah terinstall.
3 DNS Server sudah terinstall.
4 FTP Server sudah terinstall.
5 PHPMyAdmin sudah terinstall.

*Jika syarat diatas belum terpenuhi, lihat wiki saya yang lain untuk install persyaratan nya.
+Langkah - Langkah
1 Ekstrak project Evoting terlebih dahulu di komputer lokal, dan 
2 lakukan konfigurasi aplikasi web nya sesuai dengan konfigurasi masing-masing. Mulai dari database, install vendor dll. Saya anggap anda sudah berhasil untuk setting web evoting nya. 
3 Remote server menggunakan filezilla atau winSCP. Buat folder dengan nama bem di /var/www/html/. Folder ini untuk project Evoting. Upload dari komputer lokal ke server, project Evoting yang sudah diekstrak tadi ke dalam folder bem yang sudah dibuat di langkah 3. 
4 Setelah selesai diupload, buat database evoting nya menggunakan PHPMyAdmin dan import database yang sudah jadi nya. Setelah semua langkah diatas selesai, sekarang tinggal setting domain nya

+ Setting Virtual Host

touch /etc/apache2/sites-available/bem.conf

Edit file bem.conf

nano /etc/apache2/sites-available/bem.conf

Isi dengan data sebagai berikut.

<VirtualHost *:80> ServerName bem.poltektedc.org ServerALias poltektedc.org ServerAdmin webmaster@poltektedc.org DocumentRoot /var/www/html/bem/public ErrorLog ${APACHE_LOG_DIR}/error.log CustomLog ${APACHE_LOG_DIR}/access.log combined </ VirtualHost> <Directory "var/www/html/bem/public"> AllowOverride All Order allow,deny allow from all </ Directory>

Aktifkan Virtual Host

a2ensite bem.conf

Restart Web server

service apache2 restart

selesai

 