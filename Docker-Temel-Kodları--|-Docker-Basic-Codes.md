_Docker temel kodlarının ne işlemler yaptığını anlatan sayfadır._

# _docker pull ..._
Docker hub dan bir image çekmemize yardımcı olacaktır. Image dosyasını indirir.

# _docker images_
Docker üzerinde bulunan tüm image'leri listeler.

# _docker run ..._
İndirilecek olan image dosyasını önce localde arar varsa çalıştırır yoksa indirme işlemi yapar sonra çalıştırır.
Bir konteynara isim verip çalıştırana dek her çalıştırmada, farklı isimler atayacaktır.

# _docker run -it ubuntu_
Bu kod ubuntuyu ayağa kaldırır ve ubuntu sistemine giriş yaparız. Konsoldan ubuntu üzerinde çalışabiliriz.

# _docker ps / docker container ls_
Ayakta olan konteynerları listeler.

#_ docker ps -a / docker ps --all_
Yapmış olduğumuz konteynar geçmiş hareketlerini gösterir.
