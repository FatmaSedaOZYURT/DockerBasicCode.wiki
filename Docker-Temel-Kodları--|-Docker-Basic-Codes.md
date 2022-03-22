_Docker temel kodlarının ne işlemler yaptığını anlatan sayfadır._

# docker pull ...
Docker hub dan bir image çekmemize yardımcı olacaktır. Image dosyasını indirir.

# docker images
Docker üzerinde bulunan tüm image'leri listeler.

# docker run ...
İndirilecek olan image dosyasını önce localde arar varsa çalıştırır yoksa indirme işlemi yapar sonra çalıştırır.
Bir konteynara isim verip çalıştırana dek her çalıştırmada, farklı isimler atayacaktır.

# docker run -it ubuntu
Bu kod ubuntuyu ayağa kaldırır ve ubuntu sistemine giriş yaparız. Konsoldan ubuntu üzerinde çalışabiliriz.

# docker ps / docker container ls
Ayakta olan konteynerları listeler.

# docker ps -a / docker ps --all
Yapmış olduğumuz konteynar geçmiş hareketlerini gösterir.