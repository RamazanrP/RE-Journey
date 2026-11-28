# TryHackMe — Wireshark: The Basics Write-up

Bu belgede, TryHackMe üzerindeki "Wireshark: The Basics" odasını nasıl tamamladığımı, her görevde hangi adımları izlediğimi ve cevaplara nasıl ulaştığımı adım adım anlatıyorum.
Oda, Wireshark arayüzünü tanımak, paketleri incelemek ve filtreleme yapmak gibi temel becerileri kapsıyordu. Sadece cevapları değil, o cevaplara giden yolu da not ettim.

## Task 1 — Introduction

Bu görevde odanın amacını ve kullanılacak dosyaları öğrendim. Wireshark'ın açık kaynaklı, çapraz platform bir ağ paket analiz aracı olduğunu ve canlı trafiği dinleyebildiğini veya PCAP dosyalarını inceleyebildiğini gördüm.
Sanal makinede `http1.pcapng` ve `Exercise.pcapng` olmak üzere iki dosya vardı.

**Soru 1:** Ekran görüntülerini simüle etmek için hangi dosya kullanılır? **Cevabım:** **http1.pcapng**.

**Soru 2:** Soruları cevaplamak için hangi dosya kullanılır? **Cevabım:** **Exercise.pcapng**

## Task 2 — Tool Overview

Bu görevde Wireshark'ın arayüzünü ve temel özelliklerini tanıdım.
Araç çubuğu, görüntüleme filtresi çubuğu, yakın zamanda açılan dosyalar, yakalama filtreleri ve durum çubuğu gibi bölümleri inceledim.
Ayrıca bir PCAP dosyasını nasıl açacağımı ve dosya ayrıntılarını (hash, yorumlar vb.) nasıl göreceğimi öğrendim.

**Soru 1:** "Capture file comments" (yakalama dosyası yorumları) kısmını okuyun. Bayrak nedir?
**Cevabım:** **TryHackMe_Wireshark_Demo**. Çözüm Adımları:
1.  `Exercise.pcapng` dosyasını Wireshark'ta açtım.
2.  Üst menüden **Statistics → Capture File Properties** dedim.
3.  Açılan pencerede "Capture file comments" bölümündeki flag'i buldum.

**Soru 2:** Toplam paket sayısı nedir?
**Cevabım:** **58620** Wireshark penceresinin en altta durum çubuğunun sağında "Packets: 58620" yazıyordu.

**Soru 3:** Yakalama dosyasının SHA256 hash değeri nedir?
**Cevabım:** **f446de335565fb0b0ee5e5a3266703c778b2f3dfad7efeaeccb2da5641a6d6eb**. Yine "Capture File Properties" penceresinde, "Hash" bölümünde bu değer yazıyordu.
Bu hash değeri, dosyanın bütünlüğünü doğrulamak için kullanılır!

## Task 3 — Packet Dissection

Bu görevde tek bir paketin içini, OSI modelinin katmanlarına göre nasıl inceleyeceğimizi öğrendik.
Bir pakete tıkladığımda, üstteki panelde paketin katmanları (Frame, Ethernet, IP, TCP, HTTP) listeleniyordu. Her katmanı genişleterek detayları görebiliriz.

**Soru 1:** 38 numaralı paketi görüntüleyin. HTTP protokolü altında hangi işaretleme dili kullanılıyor?
**Cevabım:** **eXtensible Markup Language** 38 numaralı paketi seçip "Hypertext Transfer Protocol" katmanını genişlettiğimde, "eXtensible Markup Language" ifadesini gördüm.

**Soru 2:** Paketin varış tarihi nedir?
**Cevabım:** **05/13/2004**. Paket detaylarında "Frame" katmanını genişlettiğimde "Arrival Time" alanında bu tarih yazıyordu.

**Soru 3:** TTL değeri nedir?
**Cevabım:** **47**. "Internet Protocol Version 4" katmanını genişlettiğimde "Time to Live" alanında 47 değerini gördüm.

**Soru 4:** TCP yük (payload) boyutu nedir?
**Cevabım:** **424**. "Transmission Control Protocol" katmanının en altında "TCP payload" boyutu olarak 424 bayt yazıyordu.

**Soru 5:** e-tag değeri nedir?
**Cevabım:** **9a01a-4696-7e354b00**. "Hypertext Transfer Protocol" katmanını genişlettiğimde "e-tag" alanında bu değeri buldum.

## Task 4 — Packet Navigation

Bu görevde paketler arasında gezinmeyi, belirli bir dizeyi aramayı ve dosya çıkarmayı öğrendim.
"Go to Packet" (Pakete Git) özelliğini, arama çubuğunu ve "Export Objects" (Nesneleri Dışa Aktar) menüsünü kullandım.

**Soru 1:** Paket detaylarında "r4w" dizesini arayın. artist 1'in adı nedir?
**Cevabım:** **r4w8173**. Arama çubuğuna "r4w" yazıp arama yaptığımda, ilgili pakette sanatçı adı olarak bu değeri gördüm.

**Soru 2:** 12 numaralı pakete gidin ve paket yorumlarını okuyun. Cevap nedir? (Not: MD5 hash'ini almak için terminalde `md5sum <dosya_adı>` komutunu kullanın)
**Cevabım:** **911cd574a42865a956ccde2d04495ebf**. Adımlarım:
1.  "Go to Packet" ile 12 numaralı pakete gittim.
2.  Paket detaylarında "Packet comments" bölümünü okudum. Yorumda, 39765 numaralı paketteki JPEG baytlarını dışa aktarıp MD5 hash'ini hesaplamam söyleniyordu.
3.  İlgili pakete gidip JPEG verisini dışa aktardım.
4.  Terminalde `md5sum` komutunu kullanarak dosyanın hash'ini hesapladım ve bu değeri elde ettim.

**Soru 3:** Yakalama dosyasının içinde bir ".txt" dosyası var. Dosyayı bulun ve okuyun; uzaylının adı nedir?
**Cevabım:** **PACKETMASTER**. "File → Export Objects → HTTP" yolunu izleyerek, HTTP üzerinden taşınan dosyaları listeledim.
Bir metin dosyası buldum, dışa aktardım ve içeriğini okuduğumda uzaylının adının "PACKETMASTER" olduğunu gördüm.

**Soru 4:** "Expert Info" bölümüne bakın. Kaç uyarı (warning) var?
**Cevabım:** **1636**. Wireshark penceresinin sol alt köşesindeki kırmızı daireye (Expert Information) tıkladım. Açılan pencerede "Warnings" sekmesinde 1636 uyarı olduğunu gördüm.

## Task 5 — Packet Filtering

Bu görevde, büyük bir yakalama dosyasındaki belirli paketleri bulmak için görüntüleme filtrelerini (display filters) kullanmayı öğrendik.
Bir protokolü filtrelemek için o protokolün adını yazmak veya belirli bir pakete sağ tıklayıp "Apply as Filter" (Filtre Olarak Uygula) seçeneğini kullanmak gibi yöntemleri denetti.

**Soru 1:** 4 numaralı pakete gidin. "Hypertext Transfer Protocol" üzerine sağ tıklayıp filtre olarak uygulayın. Filtre çubuğundaki sorgu nedir?
**Cevabım:** **http**. Çünkü sağ tıklayıp "Apply as Filter → Selected" dediğimde, filtre çubuğuna otomatik olarak `http` yazıldı.

**Soru 2:** Görüntülenen paket sayısı kaçtır?
**Cevabım:** **1089**. `http` filtresini uyguladıktan sonra, durum çubuğunda "Displayed: 1089" yazıyordu.

**Soru 3:** 33790 numaralı pakete gidin, HTTP akışını takip edin ve yanıtlara dikkatlice bakın. Web sunucusunun yanıtına göre toplam sanatçı sayısı kaçtır?
**Cevabım:** **3**. İlgili pakete gidip "Follow → HTTP Stream" (Takip Et → HTTP Akışı) dedim.
Açılan pencerede sunucunun yanıtını incelediğimde, toplam 3 sanatçıdan bahsedildiğini gördüm:
```js
<div id="content">
	<div class='story'><a href='artists.php?artist=1'><h3>r4w8173</h3></a><p><a href='#' onClick="window.open('./comment.php?aid=1','comment','width=500,height=400')">
    comment on this artist</a></p></div><div class='story'><a href='artists.php?artist=2'><h3>Blad3</h3></a><p><a href='#'
    onClick="window.open('./comment.php?aid=2','comment','width=500,height=400')">comment on this artist</a></p></div>
  <div class='story'><a href='artists.php?artist=3'><h3>lyzae</h3></a><p><a href='#' onClick="window.open('./comment.php?aid=3','comment','width=500,height=400')">comment on this artist</a></p></div>	
</div>
<!-- InstanceEndEditable -->
<!--end content -->
```

**Soru 4:** 2. sanatçının adı nedir?
**Cevabım:** **Blad3**. Aynı HTTP akışı penceresinde, sanatçı listesindeki ikinci ismin "Blad3" olduğunu gördüm.
