# TryHackMe — Networking Core Protocols Write-up

Bugün, TryHackMe üzerindeki "Networking Core Protocols" odasını nasıl tamamladığımı, her görevde hangi komutları çalıştırdığımı ve cevaplara nasıl ulaştığımı adım adım anlatıyorum.
Oda, WHOIS, DNS, HTTP, FTP, SMTP, POP3 ve IMAP gibi internetin temel yapı taşlarını kapsıyordu. Sadece cevapları değil, o cevaplara giden yolu da not ettim.

## Task 1 — DNS: Remembering Addresses

Bu görevde DNS'in domain adlarını IP adreslerine nasıl çevirdiğini öğrendim. `nslookup` aracını kullanarak sorgular yapabilirmişiz.
DNS kayıt türlerinden **A (IPv4)**, **AAAA (IPv6)**, **CNAME (takma ad)** ve **MX (posta sunucusu)** kayıtlarını inceledim.

**Soru 1:** Hangi DNS kayıt türü IPv6 ile ilgilidir?
**Cevabım:** **AAAA**. A kaydı IPv4 için, AAAA kaydı ise IPv6 adresleri için kullanılır.

**Soru 2:** Hangi DNS kayıt türü e-posta sunucusunu belirtir?
**Cevabım:** **MX**. Çünkü MX (Mail Exchange) kaydı, bir domain adına gelen e-postaları hangi sunucunun işleyeceğini gösterir.

## Task 2 — WHOIS: Domain Information Lookup

Bu görevde `whois` komutunu kullanarak bir domainin kayıt bilgilerini sorguladık. Domain'in oluşturulma tarihini, kayıt kuruluşunu ve son güncelleme tarihini buldum.

**Soru:** Alan adı ilk kez ne zaman tescil edilmiştir?
**Cevabım:** **2000-01-21**.  `whois` çıktısındaki "Creation Date" alanında bu tarih yazıyordu.

## Task 3 — HTTP(S): Accessing the Web

Bu görevde HTTP protokolünü ve `telnet` aracını kullanarak bir web sunucusuna doğrudan istek göndermeyi öğrendik. `GET` ve `POST` gibi metotları inceledim.

**Soru:** `10.xxx.xxx.xxx` adresindeki `flag.html` dosyasını `telnet` ile açtığımda gizli bayrak nedir?
**Cevabım:** **THM{TELNET-HTTP}**. Adım adım yaptığım işlem şuydu:
1.  Terminalde `telnet 10.10.24.38 80` komutunu çalıştırdım.
2.  Bağlantı kurulduktan sonra `GET /flag.html HTTP/1.1` ve `Host: anything` satırlarını gönderdim.
3.  Sunucudan gelen yanıtın içinde gizli bir div içinde bayrağı buldum. Çıktıda `THM{TELNET-HTTP}` yazıyordu.

## Task 4 — FTP: Transferring Files

Bu görevde `ftp` istemcisini kullanarak bir FTP sunucusuna bağlandık. Anonim (anonymous) giriş yaparak dosya listeledim ve istenen dosyayı indirdim.

**Soru:** FTP sunucusundan `flag.txt` dosyasını indirdiğimde bayrak nedir?
**Cevabım:** **THM{FAST-FTP}**. Adımlarım:
1.  `ftp 10.x.x.x` komutuyla sunucuya bağlandım.
2.  Kullanıcı adı olarak `anonymous` girdim ve şifre sormadı.
3.  `ls` komutuyla dosyaları listeledim, `flag.txt` dosyasını gördüm.
4.  `get flag.txt` komutuyla dosyayı indirdim ve içeriğini okuduğumda bayrağı buldum( quit dedikten sonra okuyabilirsiniz).

## Task 5 — SMTP: Sending Email

Bu görevde SMTP protokolünü `telnet` ile kullanarak e-posta gönderme adımlarını uyguladık. `HELO`, `MAIL FROM`, `RCPT TO` ve `DATA` komutlarını sırasıyla kullanımını gördük.

**Soru 1:** İstemcinin e-posta içeriğini göndermeye başlayacağını belirten SMTP komutu hangisidir?
**Cevabım:** **DATA**. `DATA` komutu, e-posta gövdesinin başlayacağını sunucuya bildirir.

**Soru 2:** E-posta istemcisi, e-posta mesajının tamamen girildiğini belirtmek için ne gönderir?
**Cevabım:** **.** (nokta). Çünkü tek başına bir satırdaki nokta karakteri, mesajın bittiğini gösterir.

## Task 6 — POP3: Receiving Email

Bu görevde POP3 protokolünü kullanarak e-postaları nasıl indireceğimi öğrendik. `USER`, `PASS`, `LIST` ve `RETR` komutlarını inceletti.

**Soru:** POP3'te e-postaları listelemek için hangi komut kullanılır?
**Cevabım:** **LIST**. `LIST` komutu, sunucudaki e-postaları ve boyutlarını listeler.

## Task 7 — IMAP: Retrieving Email

Bu görevde IMAP protokolünü öğrendik. POP3'ten farklı olarak IMAP'in e-postaları sunucuda tuttuğunu ve birden çok cihazdan senkronize erişim sağladığını gördüm.

**Soru:** IMAP'in varsayılan TCP portu nedir?
**Cevabım:** **143**. IMAP, şifrelenmemiş haliyle 143 numaralı portu kullanır.
