Bu sayfada proje ile ilgili genel gereksinimlerii proje mimarisini ve projenin çözdüğü sorunları ele alacağız.

Menu Management Integration projesinin gereksinimleri

Mevcut durum: Restoran menülerinin yönetimi hali hazırda agentlar tarafından pilaki isimli uygulama ile lokal sunucularla gerçekleştirilmektedir. Restoranlar mail ve arayüzler gibi çeşitli yöntemler ile talepler oluşturmaktadır. Agentlar bu talepleri değerlendirerek uygun olması durumunda talepler onaylanır ve menü güncellemesi gerçekleştirilir.

Ulaşılmak istenen durum: Restoranların lokal uygulamalar yerine, global ürün olan vendor portal isimli uygulamadan tüm restoran yönetimleri gibi menü yönetimlerini de sağlamaları beklenmektedir.

Çözüm: Pilaki isimli uygulamanın vendor portal isimli uygulamadan beslenmesi ve network vb kesintilerden etkilenmemesi sağlanmalıdır. Günlük talep sayıları günden güne değişmekte olup gün başına ortalama 10 000 talep düzeyindedir. Bu taleplerin kesintisiz şekilde pilaki uygulamasına aktarılması için, aws üzerinde kuyruklu bir yapı kurulması hedeflenmiştir.

Proje mimarisi:
![MMS Integration Archtitecture](https://github.com/zaferacikgoz/MenuManagementIntegration/blob/main/wiki_images/MMSIntegrationArchitect.jpeg)