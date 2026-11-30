# TryHackMe — Tcpdump: The Basics Write-up

Bugün, TryHackMe üzerindeki "Tcpdump: The Basics" odasını nasıl tamamladığımı, her görevde hangi komutları neden çalıştırdığımı ve cevaplara nasıl ulaştığımı adım adım anlatıyorum. Oda, Wireshark gibi grafik arayüzlü araçların aksine, tamamen komut satırından paket yakalama, filtreleme ve okuma becerilerini kazandırmayı hedefliyor.

## Task 1 — Introduction

Bu görevde Tcpdump'ın ne olduğunu ve neden önemli olduğunu öğrendik. Tcpdump, ağ trafiğini komut satırından yakalayıp incelememizi sağlayan bir araçtır. Grafik arayüzü olmadığı için hafif ve hızlıdır;
özellikle uzak sunucularda (SSH ile bağlandığımız makinelerde) ağ sorunlarını teşhis ederken veya şüpheli trafiği kaydederken çok kullanışlıddır.

**Soru:** Tcpdump ile ilişkili kütüphanenin adı nedir?
**Cevabım:** **libpcap**. Tcpdump, paket yakalama işlevini bu C kütüphanesi üzerinden gerçekleştirir.

## Task 2 — Basic Packet Capture

Bu görevde, Tcpdump'ı gerçek anlamda kullanmaya başladık. Parametresiz çalıştırmak sadece kurulu olup olmadığını test etmeye yarar; gerçek bir senaryoda hangi arayüzü dinleyeceğimizi, çıktıyı nereye yazacağımızı ve paketleri nasıl göstereceğimizi belirtmemiz gerekir.

Öne çıkan seçenekler:
- **`-i INTERFACE`:** Dinlenecek ağ arayüzünü seçer (`-i any` ile tüm arayüzler dinlenir).
- **`-w FILE`:** Yakalanan paketleri bir `.pcap` dosyasına yazar; ekranda paket akışı görünmez.
- **`-c COUNT`:** Belirli sayıda paket yakaladıktan sonra durur; aksi halde `CTRL+C` ile durdurana kadar devam eder.
- **`-n`:** IP adreslerini ve port numaralarını isimlere çevirmez; çıktıyı hızlandırır ve okunmasını kolaylaştırır.
- **`-nn`:** Hem DNS hem de port çözümlemesini kapatır.
- **`-v` / `-vv` / `-vvv`:** Daha ayrıntılı çıktı üretir (TTL, toplam uzunluk, seçenekler vb.).

**Soru:** Komutuma yalnızca sayısal formatta adresler göstermesi için hangi seçeneği ekleyebilirim?
**Cevabım:** **`-n`**. Çünkü `-n` seçeneği, Tcpdump'ın IP adreslerini DNS sorgusuyla isimlere çevirmesini engeller; böylece çıktıdaki tüm adresler sayısal olarak kalır.

## Task 3 — Filtering Expressions

Bu görevde, tüm trafiği dinlemek yerine yalnızca ilgilendiğim paketleri nasıl süzeceğimizi öğrendik.
Tcpdump'ta filtreler, yakalama sırasında veya bir dosyayı okurken (`-r`) uygulanabilir. Temel filtreleri üç başlıkta toplarsak:

- **Host filtresi:** `host IP` veya `host HOSTNAME` ile belirli bir cihazla olan tüm trafik. `src host` ve `dst host` ile kaynak/hedef ayrımı yapılabilir.
- **Port filtresi:** `port 53`, `port 80` gibi ifadelerle belirli bir porta ait trafik.
- **Protokol filtresi:** `icmp`, `tcp`, `udp`, `arp` gibi ifadelerle doğrudan protokol bazlı filtreleme.

Bu görevdeki soruları, verilen `traffic.pcap` dosyasını `-r` ile okuyarak ve uygun filtreleri birleştirerek çözmeliyiz.

**Soru 1:** `traffic.pcap` içinde ICMP protokolünü kullanan kaç paket var?
**Cevabım:** **26**. Adımlarım:
1. Dosyayı okumak için `-r traffic.pcap` parametresini kullandım.
2. Filtre olarak `icmp` yazdım.
3. Çıktıyı `wc -l` ile satır satır saydırdım. Komutun tamamı: `tcpdump -r traffic.pcap icmp -n | wc -l`
4. `-n` kullanımı çıktıda gereksiz isim çözümlemesini engelleyip gerçeklemeyi hızlandırıd.

**Soru 2:** `192.168.124.137` IP adresinin MAC adresini soran ana bilgisayarın IP adresi nedir?
**Cevabım:** **192.168.124.148**. Bu soru için ARP trafiğine odaklanmamız gerekiyordu. ARP, IP adreslerini MAC adresleriyle eşleştiren protokoldür.
Daha fazla bilgi için [Adres Çözümleme Protokolü](https://tr.wikipedia.org/wiki/Adres_Çözümleme_Protokolü) sayfasını inceleyebilirsiniz.

1. `tcpdump -r traffic.pcap arp -e -n` komutunu çalıştırdım.
2. Buradaki **`-e`** seçeneği, Ethernet başlığındaki MAC adreslerini de çıktıya dahil etti; böylece ARP isteğini yapan cihazın MAC'ini görebildik.
3. Çıktıda `192.168.124.137` için yapılan ARP isteğini inceledim ve isteği gönderen kaynak IP'nin `192.168.124.148` olduğunu gördüm.

**Soru 3:** İlk DNS sorgusunda görünen ana bilgisayar adı (alt alan adı) nedir?
**Cevabım:** **mirrors.rockylinux.org**. DNS sorguları varsayılan olarak 53 numaralı portu kullanır.

1. `tcpdump -r traffic.pcap port 53 -n -c 1` komutunu çalıştırdım.
2. **`-c 1`** parametresi, filtreye uyan ilk paketi yakaladıktan sonra okumayı durdurdu; böylece yalnızca ilk DNS sorgusunu görebildik.
3. Çıktıda `A?` kaydı için sorgulanan ismin `mirrors.rockylinux.org` olduğunu okudum.

## Task 4 — Advanced Filtering

Bu görevde, paket başlıklarının içindeki flaglere ve paket boyutlarına göre filtreleme yapmayı öğrendik.
Tcpdump, `tcp[tcpflags]` gibi ifadelerle TCP bayraklarını doğrudan kontrol edebilir; `greater` ve `less` gibi karşılaştırmalarla da paket boyutuna göre süzme yapabilir olduğunu okuduk.

**Soru 1:** Yalnızca TCP Reset (RST) bayrağı set edilmiş kaç paket var?
**Cevabım:** **57**. Bu soruda, yalnızca RST bayrağının aktif olduğu paketleri bulmam gerekiyor.
1. `tcpdump -r traffic.pcap 'tcp[tcpflags] == tcp-rst' -n | wc -l` komutunu çalıştıralım.
2. Buradaki **`tcp[tcpflags] == tcp-rst`** ifadesi, TCP başlığındaki bayrak alanını kontrol ederek yalnızca RST bayrağı set edilmiş paketleri seçti.
3. Çıktıyı `wc -l` ile saydırdım ve 57 sonucunu elde ettim.

**Soru 2:** 15000 bayttan büyük paketleri gönderen ana bilgisayarın IP adresi nedir?
**Cevabım:** **185.117.80.53**. Bu soruda, paket boyutuna göre filtreleme yapmam gerekiyordu.
1. `tcpdump -r traffic.pcap 'greater 15000' -n` komutuyla 15000 bayttan büyük paketleri listeledim.
2. Çıktıda kaynak IP adreslerini ayıklamak için `awk '{print $3}'` kullandım ve ardından `sort | uniq` ile tekrar edenleri temizleyebilriz 
3. Geriye kalan tek IP adresi: `185.117.80.53`

**Soru 3:** ARP isteği gönderen ana bilgisayarın MAC adresi nedir?
**Cevabım:** **52:54:00:7c:d3:5b**. ARP isteğini gönderen cihazın MAC adresini görmek için Ethernet başlığını da çıktıya dahil etmemiz gerekiyordu.
1. `tcpdump -r traffic.pcap arp -e -n` komutunu çalıştırdım.
2. `-e` seçeneği sayesinde çıktıda hem kaynak hem de hedef MAC adresleri görünür hale geldi.
3. ARP isteğini (who-has) içeren satırda kaynak MAC adresinin `52:54:00:7c:d3:5b` olduğunu tespit ettim.

## Task 5 — Conclusion

Bu odada Tcpdump'ı sıfırdan öğrenmenin, grafik arayüzlü araçlara bağımlı kalmadan ağ trafiğini analiz edebilme yeteneği kazandırdığını gördük.
`-r` ile bir PCAP dosyasını okuyup `-n`, `-e`, `-c` ve `tcp[tcpflags]` gibi seçeneklerle filtreleme yapmak, bir olay müdahale (incident response) sürecinde veya ağ sorunlarını teşhis ederken çok pratik bir yaklaşım.
