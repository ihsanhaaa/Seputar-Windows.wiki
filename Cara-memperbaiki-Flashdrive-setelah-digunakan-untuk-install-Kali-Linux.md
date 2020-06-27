Fenomena setelah install kali linux menggunakan flashdrive yang dibuat bootable adalah flashdrive menjadi tidak terbaca pada windows explorer. Bagaimana Solusinya?

Berikut solusinya:
1. Buka CMD, caranya Tekan "WINDOW + R" lalu ketikkan CMD..
2. Ketikkan `diskpart` pada CMD, maka akan muncul permission ketik yes untuk melanjutkan maka akan terbuka jendela baru yang bernama diskpart.exe.
3. Selanjutnta gunakan perintah `list volume` untuk melihat daftar penyimpanan yang ada di laptop kita.
4. Pilih volume yang akan kita eksekusi, misalnya disini flashdrive saya berada pada volume 4, cukup ketikkan perintah `select volume 4`.
5. Gunakan perintan `clean` untuk menghapus atau memformat ulang flashdrive.
6. Lalu gunakan perintah `create partition primary` untuk membuat partisi baru pada flashdrive.
7. Selanjutnta gunakan perintah `select partition 1` untuk memilih partisi yang telah kita buat tadi.
8. Gunakan perintah `active`.
9. Gunakan perintah `format fs=fat32`, pada proses ini akan memakan sedikit waktu, kasus pada laptop saya sekitar 15 menit.
10. Lalu gunakan perintah `assign`, selamat kini flashdrive anda dapat digunakan kembali :)


Berikut adalah Screenshoot dari cara diatas

![7](https://user-images.githubusercontent.com/64933556/85031803-4f861c80-b1a9-11ea-8528-f5492425c48e.PNG)



Itu dia cara memperbaiki flashdrive setelah digunakan untuk install kali linux, semoga berhasil.
