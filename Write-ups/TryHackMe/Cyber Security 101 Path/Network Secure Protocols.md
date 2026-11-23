# TryHackMe — Networking Secure Protocols Write-up

Bu belgede, TryHackMe üzerindeki "Networking Secure Protocols" odasını nasıl tamamladığımı,
TLS, SSH ve VPN gibi protokollerin nasıl çalıştığını ve Wireshark gibi araçlarla şifreli trafiği nasıl inceleyebileceğimi adım adım anlatıyorum.
Oda, önceki "Networking Core Protocols" odasının devamı niteliğindeydi ve güvenli olmayan protokollerin **TLS** ile nasıl güvenli hale getirildiğini gösteriyordu.

## Task 1 — Introduction

Bu görevde odanın hedeflerini okudum. Önceki odada öğrendiğimiz HTTP, SMTP, POP3 gibi protokollerin gizlilik, bütünlük ve kimlik doğrulama sağlamadığını,
bu odada ise TLS, SSH ve VPN ile bu sorunların nasıl çözüldüğünü öğreneceğimizi gördüm. Herhangi bir soru yoktu.

## Task 2 — TLS

Bu görevde TLS'in (Transport Layer Security) SSL'in ardıl olduğunu ve iletişimi nasıl şifrelediğini öğrendim.
Sunucuların kimliklerini kanıtlamak için sertifikalar kullandığını, bu sertifikaların bir Sertifika Otoritesi (CA) tarafından imzalandığını öğrendik.

**Soru 1:** TLS'in üzerine inşa edildiği, yükselttiği protokolün adı nedir?
**Cevabım:** **SSL**. Çünkü TLS, SSL 3.0'ın yerini alacak şekilde geliştirilmiş bir şifreleme protokolüdür.

**Soru 2:** Bir sunucunun kimliğini doğrulamak için hangi tür sertifika kullanılmamalıdır?
**Cevabım:** **self-signed certificate** Çünkü kendinden imzalı sertifikalar üçüncü bir tarafça onaylanmadığı için sunucunun kimliğini kanıtlayamaz.

## Task 3 — HTTPS

Bu görevde HTTPS'in, HTTP'nin TLS üzerinden çalıştırılmasıyla nasıl oluştuğunu öğrendim. Wireshark ile şifreli trafiği inceledim ve TLS hand-shake'in kaç paket sürdüğünü saydım.

**Soru 1:** Wireshark ekran görüntülerinde TLS uyumu ve oturum kurulumu kaç paket sürdü?
**Cevabım:** **8**. Çünkü TCP bağlantısı için 3 paket ve TLS oturumu için 5 paket olmak üzere toplam 8 paket kullanılmış.

**Soru 2:** HTTPS üzerinden siteye erişirken `GET /login` isteğini içeren paketin numarası kaçtır?
**Cevabım:** **10** şifre çözüldükten sonraki Wireshark ekran görüntüsünde, HTTP GET isteği 10 numaralı pakette yer alıyor.

## Task 4 — SMTPS, POP3S, and IMAPS

Bu görevde SMTP, POP3 ve IMAP protokollerinin TLS eklendiğinde sırasıyla SMTPS, POP3S ve IMAPS'e dönüştüğünü öğrendik.
Şifreli ve şifresiz versiyonların varsayılan portlarını karşılaştırdım.

**Soru:** Ağ trafiğini yakalarsam, aşağıdaki protokollerden hangisinde giriş bilgilerini çıkarabilirim: SMTPS, POP3S veya IMAP?
**Cevabım:** **IMAP**. Çünkü IMAP şifrelenmemiş bir protokoldür ve trafiği yakalandığında kullanıcı adı ve şifre gibi bilgiler düz metin olarak görülebilir. SMTPS ve POP3S ise TLS ile şifrelenmiştir[reference:16][reference:17].

## Task 5 — SSH

Bu görevde SSH'in (Secure Shell) TELNET'in güvensizliğine bir çözüm olarak nasıl geliştirildiğini öğrendik. Açık kaynak implementasyonu olan OpenSSH'i inceledim.

**Soru:** SSH protokolünün açık kaynak implementasyonunun adı nedir?
**Cevabım:** **OpenSSH** 1999 yılında OpenBSD geliştiricileri tarafından yayınlanan OpenSSH, SSH'in açık kaynaklı bir uygulamasıdır.

## Task 6 — SFTP and FTPS

Bu görevde dosya transferi için kullanılan güvenli protokolleri (SFTP ve FTPS) öğrendik. SFTP'nin SSH üzerinden, FTPS'in ise TLS üzerinden çalıştığı farkını gördük. Bu görevde bir eşleştirme sorusu vardı.

**Soru:** Şifresiz TCP portlarını ilgili güvenli TCP portlarıyla eşleştirin.
**Cevabım:** **THM{Protocols_secur3d}**

## Task 7 — VPN

Bu görevde VPN'in (Virtul Private Metwork) güvensiz bir ağ üzerinde güvenli bir tünel oluşturarak uzak ofislerin ana şubedeki kaynaklara erişmesini nasıl sağladığını öğrendik.

**Soru:** Çeşitli şirket sitelerini, uzak ofisteki kullanıcıların ana şubedeki kaynaklara erişebilmesi için ne kullanarak birbirine bağlarsınız?
**Cevabım:** **VPN**

## Task 8 — Closing Notes

Bu görevde bir PCAP dosyasını ve TLS anahtar günlüğünü kullanarak Wireshark'ta şifreli trafiği nasıl çözeceğimizi uyguladık.
Wireshark'a TLS anahtar dosyasını tanıttıktan sonra şifre çözüldü ve giriş bilgilerini içeren paketi buldum.

**Soru:** Paketlerden biri giriş bilgilerini içeriyor. Kullanıcı hangi şifreyi gönderdi?
**Cevabım:** **THM{B8WM6P}**. Adımlarım:
1.  Belgeler klasöründeki `randy-chromium.pcapng` dosyasını Wireshark'ta açtım.
2.  `ssl-key.log` dosyasını Wireshark'a tanıttım (Tercihler > Protokoller > TLS > ssl-key.log ).
3.  Şifre çözüldükten sonra 366 numaralı paketi inceledim ve giriş bilgilerini buldum.
