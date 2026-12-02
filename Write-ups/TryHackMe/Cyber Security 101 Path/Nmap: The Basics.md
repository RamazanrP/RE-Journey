# TryHackMe — Nmap: The Basics Write-up

Bugün, TryHackMe üzerindeki "Nmap: The Basics" odasını nasıl tamamladığımı, her görevde hangi komutları neden çalıştırdığımı ve cevaplara nasıl ulaştığımı adım adım anlatıyorum.
Oda, ağ keşfi (host discovery), port tarama, servis/sürüm tespiti, zamanlama ve output formatlamayı kapsıyordu.

## Task 1 — Introduction

Bu görevde Nmap'in ne olduğunu ve neden bu kadar önemli olduğunu öğrendim. Nmap (Network Mapper), ağdaki canlı cihazları keşfetmek, açık portları bulmak ve çalışan servisleri tespit etmek için kullanılan açık kaynaklı bir ağ tarayıcısıdır.
Manuel olarak `ping` veya `telnet` gibi araçlarla yüzlerce IP ve binlerce portu tek tek denemek zaman kaybı olurken, Nmap bu süreci saniyeler içinde ve çok daha güvenilir bir şekilde yapmamı sağlar.
Odanın hedefleri arasında canlı ana bilgisayarları keşfetmek, çalışan servisleri bulmak, farklı port tarama türlerini ayırt etmek, servis sürümlerini tespit etmek, zamanlamayı kontrol etmek ve çıktıyı biçimlendirmek vardı.
Bu görevde herhangi bir soru yoktu.

## Task 2 — Host Discovery: Who Is Online

Bu görevde, bir ağda hangi cihazların açık olduğunu bulmayı öğrendim. Nmap'in hedef belirleme yöntemlerini (IP aralığı, CIDR gösterimi, hedef listesi vb.) inceledim.
Canlı ana bilgisayarları keşfetmek için kullanılan temel komut `nmap -sn <target>` şeklindedir. Bu komut, port taraması yapmadan yalnızca hedefin çevrimiçi olup olmadığını kontrol eder.

**Soru:** `192.168.0.1/27` ağını taradığımda taranacak son IP adresi nedir?
**Cevabım:** **192.168.0.31**. Adımlar:
1.  `/27` öneki, son sekizliden 5 bitin ana bilgisayar adreslemesi için ayrıldığını gösterir (`2^5 = 32` adres).
2.  Ağ adresi `192.168.0.0` olduğundan, kullanılabilir aralık `192.168.0.1` ile `192.168.0.30` arasındadır ve `192.168.0.31` yayın adresidir.
3.  Nmap, tarama aralığına yayın adresini de dahil ettiği için son taranan adres `192.168.0.31` olur.

## Task 3 — Port Scanning: Who Is Listening

Bu görevde, canlı bir ana bilgisayardaki açık portları bulmayı öğrendim. Parametresiz `nmap <target>` komutu, en yaygın 1000 portu tarar. Farklı tarama türlerini (TCP Connect, SYN "half-open" vb.) ve port aralıklarını (`-p-` ile tüm portlar) inceledik.

**Soru:** `10.10.235.198` hedef sisteminde kaç TCP portu açık?
**Cevabım:** **6**. Adımlarım:
1.  Hedefe yönelik bir tarama başlattım: `nmap -sV -A 10.10.235.198`.
2.  `-sV` servis sürümlerini tespit ederken, `-A` işletim sistemi ve ek bilgileri topladı.
3.  Tarama sonucunda açık portları listeledik. Toplam **6** adet açık TCP portu varmış.

## Task 4 — Version Detection: Extract More Information

Bu görevde, açık portlarda çalışan servislerin sürümlerini tespit etmeyi öğrendik. `-sV` seçeneği, servis başlıklarına ve yanıtlarına bakarak sürüm bilgisini çıkarır. Bu, eski veya savunmasız yazılımları belirlemek için kritik bir adımdır.

**Soru 1:** `10.10.235.198` üzerinde çalışan web sunucusunun adı ve tespit edilen sürümü nedir?
**Cevabım:** **lighttpd 1.4.74**. Adımlarım:
1.  `nmap -sV 10.10.235.198` komutunu çalıştırdım.
2.  Çıktıda `8008/tcp open http lighttpd 1.4.74` çıktısını gördüm.

**Soru 2:** Tarayıcımdan `http://10.10.235.198:8008` adresine gidersek ana sayfada görünen bayrak nedir?
**Cevabım:** **THM{SECRET_PAGE_38B9P6}**. Adımlarım:
1.  Nmap çıktısındaki bilgiyi kullanarak tarayıcıda `http://10.10.235.198:8008` adresini açtım.
2.  Ana sayfada bayrağı buldum.

## Task 5 — Timing: How Fast is Fast

Bu görevde, tarama hızını kontrol etmeyi öğrendim. Nmap'in zamanlama şablonları (`-T0` ile `-T5` arası), taramanın ne kadar agresif olacağını belirler.
Daha hızlı taramalar daha gürültülü olur ve hatalara yol açabilir; daha yavaş taramalar ise daha gizli kalır.

**Soru 1:** `-T4` seçeneğinin sayısal olmayan karşılığı nedir?
**Cevabım:** **aggressive** (`-T aggressive`). Çünkü `-T4`, Nmap'in "Aggressive" zamanlama şablonuna karşılık gelir.

**Soru 2:** Nmap komutuma hangi seçeneği eklemeliyim ki hata ayıklama (debugging) modu etkinleşsin?
**Cevabım:** **`-d`**. Çünkü `-d` (veya `--debug`) seçeneği, Nmap'in daha ayrıntılı hata ayıklama bilgisi vermesini sağlar.

## Task 6 — Output: Controlling What You See

Bu görevde, tarama sonuçlarını dosyaya kaydetmeyi ve farklı çıktı formatlarını (normal, XML, grepable) öğrendik. `-oN` normal çıktıyı, `-oX` XML çıktısını, `-oG` ise grep ile ayrıştırılabilir çıktıyı kaydeder.

**Soru:** Yerel kullanıcı yetkileriyle `nmap <target>` komutunu çalıştırdığımızda Nmap hangi tarama türünü kullanır?
**Cevabım:** **Connect Scan** (`-sT`). Adımlarım:
1.  Nmap, ham paket gönderme yetkisi gerektiren SYN taraması (`-sS`) için root/administrator yetkisi ister.
2.  Yerel kullanıcı olarak çalıştırdığımda, Nmap otomatik olarak TCP Connect taramasına (`-sT`) geçer. Bu tarama, tam bir TCP üçlü el sıkışması gerçekleştirir.
