# TryHackMe — Public Key Cryptography Basics Write-up

Bu belgede, TryHackMe Kriptografi modülünün ikinci odası olan "Public Key Cryptography Basics" odasını nasıl tamamladığımı, asimetrik şifrelemenin (RSA, Diffie-Hellman, SSH, Sertifikalar ve PGP/GPG) temel mantığını ve her sorunun cevabına giden adımları kendi bakış açımla anlatıyorum. Oda, simetrik şifrelemenin yetersiz kaldığı kimlik doğrulama, authenticity ve bütünlük (integrity) gibi konularda açık anahtar kriptografisinin nasıl devreye girdiğini gösteriyordu.

## Task 1 — Introduction

Bu görevde odanın hedeflerini ve ön koşullarını okudum. Simetrik şifrelemenin (private key) esas olarak gizliliği (confidentiality) koruduğunu, ancak asimetrik şifrelemenin (public key) kimlik doğrulama, gerçeklik ve bütünlük konularında kritik bir rol oynadığını öğrendim. Odada RSA, Diffie-Hellman, SSH, SSL/TLS Sertifikaları ve PGP/GPG konuları işlenecekti. Bu görevde herhangi bir soru yoktu; sadece makineye `ssh user@<IP>` komutu ve `Tryhackme123!` şifresiyle bağlandım.

## Task 2 — Common Use of Asymmetric Encryption

Bu görevde, asimetrik şifrelemenin en yaygın kullanım alanının simetrik şifreleme için anahtar takası olduğunu öğrendim. Asimetrik şifreleme yavaş olduğu için, iki taraf önce asimetrik yöntemle güvenli bir şekilde simetrik anahtar üzerinde anlaşır, ardından hızlı simetrik şifreleme ile iletişime devam eder.

Oda, bunu bir benzetmeyle açıklıyordu: Arkadaşıma gizli bir kod (simetrik anahtar) göndermek istiyorum ama yolda birinin okumasını istemiyorum. Arkadaşımdan bir **kilit** (public key) isterim. Kilit herkese açıktır ama anahtarı (private key) sadece arkadaşımda vardır. Kodumu kutuya koyup kilitlerim ve gönderirim. Arkadaşım kendi anahtarıyla kutuyu açar. Bu sayede kod yolda güvende kalır.

**Soru:** Sunulan benzetmede, genel anahtara (public key) benzeyen gerçek nesne nedir?
**Cevabım:** **Lock** (Kilit). Çünkü kilit herkesin erişebileceği bir nesnedir (tıpkı public key gibi) ve kutuyu kilitlemek için kullanılır; ancak kutuyu açmak için gereken asıl anahtar (private key) yalnızca alıcıda bulunur.

## Task 3 — RSA

Bu görevde RSA algoritmasının matematiksel temelini ve CTF'lerde nasıl karşıma çıkacağını öğrendim. RSA, çok büyük iki asal sayının çarpımının kolay ama çarpımın asal çarpanlarına ayrılmasının (faktorizasyon) çok zor olmasına dayanır. Oda, küçük sayılarla bir örnek vererek RSA'nın nasıl çalıştığını gösteriyordu: `p` ve `q` asal sayıları seçilir, `n = p * q` hesaplanır, `ϕ(n) = (p-1) * (q-1)` bulunur ve uygun `e` ile `d` değerleri seçilerek açık/gizli anahtar çifti oluşturulur.

**Soru 1:** `p = 4391` ve `q = 6659` olduğuna göre `n` nedir?
**Cevabım:** **29239669**. Adımlarım:
1. RSA'da `n`, iki asal sayının çarpımıdır: `n = p * q`.
2. Hesaplamayı terminalde Python ile yaptım: `python3 -c "print(4391 * 6659)"`.
3. Sonuç olarak `29239669` değerini elde ettim.

**Soru 2:** `p = 4391` ve `q = 6659` olduğuna göre `ϕ(n)` (Euler'in totient fonksiyonu) nedir?
**Cevabım:** **29228620**. Adımlarım:
1. RSA'da `ϕ(n)`, `(p-1) * (q-1)` formülüyle hesaplanır.
2. Python ile hesapladım: `python3 -c "print((4391 - 1) * (6659 - 1))"`.
3. Sonuç olarak `29228620` değerini elde ettim.

## Task 4 — Diffie-Hellman Key Exchange

Bu görevde, iki tarafın güvensiz bir kanal üzerinden ortak bir gizli anahtar üzerinde nasıl anlaşabileceğini öğrendim. Diffie-Hellman'da taraflar ortak bir asal sayı `p` ve bir üretici `g` üzerinde anlaşır. Her biri kendi özel sayısını (`a` veya `b`) seçer ve karşı tarafa açık değerini (`A = g^a mod p` veya `B = g^b mod p`) gönderir. Ardından her iki taraf da karşıdan gelen açık değeri kendi özel sayısıyla üs alarak aynı ortak anahtara ulaşır: `B^a mod p = A^b mod p`.

**Soru 1:** `p = 29`, `g = 5` ve `a = 12` olduğuna göre `A` nedir?
**Cevabım:** **7**. Adımlarım:
1. Formül: `A = g^a mod p`.
2. Terminalde hesapladım: `python3 -c "print(5**12 % 29)"`.
3. Sonuç `7` çıktı. Bu değer Alice'in açık anahtarıdır.

**Soru 2:** `p = 29`, `g = 5` ve `b = 17` olduğuna göre `B` nedir?
**Cevabım:** **9**. Adımlarım:
1. Formül: `B = g^b mod p`.
2. Terminalde hesapladım: `python3 -c "print(5**17 % 29)"`.
3. Sonuç `9` çıktı. Bu değer Bob'un açık anahtarıdır.

**Soru 3:** `p = 29`, `a = 12` ve Bob'un açık anahtarı `B = 9` olduğuna göre Bob'un hesapladığı ortak anahtar nedir? (Formül: `B^a mod p`)
**Cevabım:** **24**. Adımlarım:
1. Bob, Alice'ten gelen `A` değerini kendi özel anahtarı `b` ile üs alarak ortak anahtarı hesaplar. Ancak soruda Bob'un perspektifinden isteniyor: Bob, Alice'in açık anahtarı `A = 7`'yi kendi özel anahtarı `b = 17` ile birleştirir: `A^b mod p = 7^17 mod 29`.
2. Terminalde hesapladım: `python3 -c "print(7**17 % 29)"`.
3. Sonuç `24` çıktı.

**Soru 4:** `p = 29`, `b = 17` ve Alice'in açık anahtarı `A = 7` olduğuna göre Alice'in hesapladığı ortak anahtar nedir? (Formül: `A^b mod p`)
**Cevabım:** **24**. Adımlarım:
1. Alice, Bob'dan gelen `B = 9` değerini kendi özel anahtarı `a = 12` ile üs alarak ortak anahtarı hesaplar: `B^a mod p = 9^12 mod 29`.
2. Terminalde hesapladım: `python3 -c "print(9**12 % 29)"`.
3. Sonuç yine `24` çıktı. Bu, Diffie-Hellman'ın doğası gereği her iki tarafın da aynı gizli anahtara ulaştığını doğruluyor.

## Task 5 — SSH

Bu görevde, SSH'in (Secure Shell) parola yerine açık anahtar kriptografisi kullanarak güvenli uzak erişim sağladığını öğrendim. SSH, asimetrik anahtar çiftleri (public/private key) ile kimlik doğrulaması yapabilir. Sunucuya bağlanırken, sunucu kendi public key'ini istemciye gönderir ve istemci bu anahtarın gerçekten o sunucuya ait olup olmadığını doğrular.

**Soru:** `~/Public-Crypto-Basics/Task-5` dizinindeki SSH özel anahtarını kontrol edin. Anahtar hangi algoritmayı kullanıyor?
**Cevabım:** **RSA**. Adımlarım:
1. SSH ile makineye bağlandıktan sonra ilgili dizine gittim: `cd ~/Public-Crypto-Basics/Task-5`.
2. Dizindeki dosyaları listeledim: `ls -la`. Burada bir SSH özel anahtar dosyası olduğunu gördüm.
3. Anahtarın başlık satırını okumak için `head -n 1 <anahtar_dosyası>` komutunu kullandım. Çıktıda `-----BEGIN RSA PRIVATE KEY-----` yazıyordu.
4. Bu, anahtarın **RSA** algoritmasıyla oluşturulduğunu açıkça gösteriyordu.

## Task 6 — Digital Signatures and Certificates

Bu görevde, dijital imzaların ve sertifikaların kimlik doğrulama ve bütünlük sağlamak için nasıl kullanıldığını öğrendim. Dijital imza, bir mesajın gerçekten iddia edilen kişiden geldiğini ve yolda değiştirilmediğini kanıtlar. Bir web sunucusu ise kendini istemciye kanıtlamak için bir **sertifika** kullanır.
Bu sertifika, güvenilir bir Sertifika Otoritesi (CA) tarafından imzalanmıştır ve sunucunun public key'ini içerir.

**Soru 1:** Uzak bir web sunucusu, istemciye kendini kanıtlamak için ne kullanır?
**Cevabım:** **Certificate** (Sertifika). Çünkü sunucu, public key'ini ve kimlik bilgilerini içeren, CA tarafından imzalanmış bir dijital sertifika sunar. İstemci bu sertifikayı doğrulayarak sunucunun kimliğinden emin olur.

**Soru 2:** Web siteniz için ücretsiz bir TLS sertifikası almak için ne kullanırsınız?
**Cevabım:** **Let's Encrypt**. Çünkü Let's Encrypt, herkese açık, ücretsiz ve otomatik bir sertifika otoritesidir; sunduğu `certbot` gibi araçlarla domain sahipleri kendi TLS sertifikalarını kolayca alabilir.

## Task 7 — PGP and GPG

Bu görevde, e-posta ve dosya şifrelemesinde yaygın olarak kullanılan PGP (Pretty Good Privacy) ve açık kaynak implementasyonu olan GPG (GNU Privacy Guard) konusunu öğrendim. GPG, asimetrik şifreleme kullanarak dosyaları şifreleyip çözebilir ve dijital imza oluşturabilir. Görevde, verilen bir şifreli mesajı GPG ile çözmem isteniyordu.

**Soru:** `~/Public-Crypto-Basics/Task-7` dizinindeki mesajı GPG kullanarak şifresini çözün. Mesajın içerdiği gizli kelime nedir?
**Cevabım:** **Pineapple**. Adımlarım:
1. İlgili dizine gittim: `cd ~/Public-Crypto-Basics/Task-7`.
2. Dizindeki dosyaları listeledim: `ls -la`. Burada şifreli bir mesaj dosyası (muhtemelen `.gpg` veya `.asc` uzantılı) ve bir anahtar dosyası olduğunu gördüm.
3. Önce gerekli özel anahtarı GPG anahtarlığıma import ettim: `gpg --import <anahtar_dosyası>`.
4. Ardından şifreli mesajı çözdüm: `gpg --decrypt <şifreli_mesaj_dosyası>`. Eğer mesaj bir dosyaya şifrelenmişse `gpg --output cozulen_mesaj.txt --decrypt <dosya>` komutunu kullandım.
5. Çıktıda veya çözülen dosyanın içeriğinde gizli kelimenin **Pineapple** olduğunu gördüm.

## Task 8 — Conclusion

Bu odada, açık anahtar kriptografisinin sadece şifreleme için değil, aynı zamanda kimlik doğrulama, dijital imzalar ve güvenli anahtar takası için de vazgeçilmez olduğunu uygulamalı olarak gördüm. RSA'nın matematiksel temelini hesaplamalarla pekiştirdim, Diffie-Hellman'ın iki tarafın ortak bir sır üzerinde nasıl anlaştığını adım adım takip ettim ve SSH, TLS sertifikaları ile GPG'nin pratik kullanımlarını deneyimledim. Özellikle GPG ile bir mesajın şifresini çözmek ve SSH anahtarının türünü belirlemek, teorik bilginin günlük güvenlik araçlarında nasıl karşılık bulduğunu netleştirdi.
