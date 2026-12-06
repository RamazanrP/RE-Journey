# TryHackMe — Hashing Basics Write-up

Bu belgede, TryHackMe Kriptografi modülünün üçüncü odası olan "Hashing Basics" odasını nasıl tamamladığımı, hash fonksiyonlarının temel özelliklerini, parola saklama yöntemlerini, hash tanıma ve kırma süreçlerini ve bütünlük (integrity) kontrolünü adım adım anlatıyorum. Oda, hash'lerin neden şifrelemeden farklı olduğunu ve siber güvenlikte neden bu kadar kritik bir yere sahip olduğunu uygulamalı olarak gösteriyordu.

## Task 1 — Introduction

Bu görevde odanın hedeflerini ve ön koşullarını okudum. Hash fonksiyonlarının çakışmalar (collisions), kimlik doğrulama sistemlerindeki rolü, saklanan hash değerlerini tanıma, hash kırma ve bütünlük koruması gibi konuları öğreneceğimizi gördüm. Simetrik ve asimetrik şifreleme odalarından sonra, hash'lerin "geri döndürülemez" doğasının bu iki yöntemden temel farkını oluşturduğunu fark ettim.

Makineye `ssh user@<IP>` komutu ve `Tryhackme123!` şifresiyle bağlandım.

## Task 2 — Hash Functions

Bu görevde hash fonksiyonunun ne olduğunu ve şifrelemeden neden farklı olduğunu öğrendim. Hash fonksiyonu, herhangi bir boyuttaki girdiyi alıp **sabit uzunlukta** bir çıktıya (hash değeri veya özet) dönüştürür. Şifrelemede olduğu gibi bir anahtar yoktur ve çıktıdan girdiye geri dönmek hesaplama açısından pratik değildir. Girdideki tek bir bitlik değişiklik bile çıktıyı tamamen farklı hale getirir; buna **çığ etkisi (avalanche effect)** denir.

Görevde `file1.txt` (T harfi) ve `file2.txt` (U harfi) dosyalarının sadece tek bir bit farkıyla ayrıldığını, ancak MD5, SHA1 ve SHA256 hash'lerinin birbirinden tamamen farklı olduğunu gördüm. Bu, hash fonksiyonlarının bütünlük kontrolü için neden güvenilir olduğunu gösteriyordu.

Ayrıca **hash çakışması (collision)** kavramını öğrendim. Girdi sayısı sınırsız, çıktı sayısı sınırlı olduğu için (güvercin yuvası prensibi), bazı farklı girdilerin aynı çıktıyı vermesi kaçınılmazdır. MD5 ve SHA1, kasıtlı çakışmalar oluşturulabildiği için artık güvensiz kabul edilir.

**Soru 1:** `~/Hashing-Basics/Task-2` dizinindeki `passport.jpg` dosyasının SHA256 hash değeri nedir?
**Cevabım:** **77148c6f605a8df855f2b764bcc3be749d7db814f5f79134d2aa539a64b61f02**. Adımlarım:
1. İlgili dizine gittim: `cd ~/Hashing-Basics/Task-2`.
2. Dizindeki dosyaları listeledim: `ls`. `file1.txt`, `file2.txt` ve `passport.jpg` dosyalarını gördüm.
3. `sha256sum passport.jpg` komutunu çalıştırdım. Çıktıda bu uzun hexadecimal değeri elde ettim.

**Soru 2:** MD5 hash fonksiyonunun çıktı boyutu kaç bayttır?
**Cevabım:** **16**. Adımlarım:
1. MD5 hash'leri 32 karakterlik hexadecimal olarak gösterilir.
2. Her hexadecimal karakter 4 bit, yani yarım bayt temsil eder.
3. 32 karakter / 2 = **16 bayt**. Bu, MD5'in her zaman 128 bitlik (16 bayt) çıktı ürettiğini doğrular.

**Soru 3:** 8 bitlik bir hash çıktınız varsa kaç olası hash değeri vardır?
**Cevabım:** **256**. Adımlarım:
1. Olası hash değeri sayısı `2^n` formülüyle hesaplanır; burada `n` bit cinsinden çıktı boyutudur.
2. `2^8 = 256`. Bu, 8 bitlik bir hash fonksiyonunun en fazla 256 farklı değer üretebileceği anlamına gelir; bu da çakışma olasılığının ne kadar yüksek olacağını gösterir.

## Task 3 — Insecure Password Storage for Authentication

Bu görevde, parolaların neden düz metin (plaintext) olarak saklanmaması gerektiğini ve eski sistemlerdeki zafiyetleri öğrendim. `rockyou.txt` gibi sızdırılmış parola listeleri, saldırganların sözlük saldırıları (dictionary attacks) yapmasını kolaylaştırır. Bu görevde, `rockyou.txt` dosyasından belirli bir satırı çekmeyi pratik ettim.

**Soru:** `rockyou.txt` dosyasındaki 20. parola nedir?
**Cevabım:** **qwerty**. Adımlarım:
1. Tüm dosyayı `cat` ile açmak yerine, sadece ilk 20 satırı görmek için `head` komutunu kullandım: `head -n 20 rockyou.txt`.
2. Çıktıdaki son satır olan 20. parolanın **qwerty** olduğunu gördüm. Bu, en yaygın parolalardan biridir ve sözlük saldırılarında ilk denenenlerden biridir.

## Task 4 — Using Hashing for Secure Password Storage

Bu görevde, parolaları güvenli bir şekilde saklamak için hash fonksiyonlarının nasıl kullanılması gerektiğini öğrendim. Ancak basit hash'ler de **rainbow table** saldırılarına karşı savunmasızdır. Rainbow table, önceden hesaplanmış hash ve düz metin çiftlerini içeren bir arama tablosudur; saldırgan bir hash'i tabloda aratarak parolayı hızla bulabilir.

Bunu engellemek için **salt (tuz)** kullanılır. Salt, her kullanıcı için rastgele üretilen ve parolaya eklenen bir değerdir. Aynı parolaya sahip iki kullanıcının bile farklı hash değerlerine sahip olmasını sağlar. Bcrypt, Scrypt ve Argon2 gibi modern algoritmalar salt'i otomatik olarak yönetir. Ayrıca parolaları **şifrelemek** yerine hash'lemek gerekir; çünkü şifrelemede anahtar gereklidir ve anahtar sızarsa tüm parolalar açığa çıkar.

**Soru 1:** Görevde verilen rainbow table'ı kullanarak `4c5923b6a6fac7b7355f53bfe2b8f8c1` hash'ini manuel olarak kontrol edin. Düz metin nedir?
**Cevabım:** **inS3CyourP4$$**. Adımlarım:
1. Verilen hash değerini rainbow table içinde aradım (görev sayfasında `Ctrl+F` kullanarak).
2. Tabloda bu hash'e karşılık gelen değerin **inS3CyourP4$$** olduğunu buldum. Bu, salt kullanılmadığında bir hash'in ne kadar hızlı kırılabildiğini gösteriyordu.

**Soru 2:** Çevrimiçi bir araç kullanarak `5b31f93c09ad1d065c0491b764d04933` hash'ini kırın. Düz metin nedir?
**Cevabım:** **tryhackme**. Adımlarım:
1. Hash'i `md5.gromweb.com` veya `hashes.com` gibi bir çevrimiçi MD5 ters çevirme sitesine yapıştırdım.
2. Site, hash'in MD5 olduğunu otomatik olarak tanıdı ve **tryhackme** değerini döndürdü. Bu tür siteler, arka planda devasa rainbow table'lar kullanır.

**Soru 3:** Parola doğrulama sistemlerinde parolaları şifrelemeli miyiz? (Yea/Nay)
**Cevabım:** **Nay**. Çünkü şifreleme geri döndürülebilir bir işlemdir ve şifre çözme anahtarı gerektirir. Anahtar sızarsa saldırgan tüm parolaları açıkça okuyabilir. Hash'leme ise tek yönlüdür; anahtar yoktur ve sızsa bile parolalar doğrudan elde edilemez.

## Task 5 — Recognising Password Hashes

Bu görevde, bir hash değerine bakarak hangi algoritmayla üretildiğini tanıma becerisini geliştirdim. `hashID` gibi otomatik araçlar olsa da, özellikle önek (prefix) içeren formatlarda bu araçlar güvenilirdir; öneksiz hash'lerde (örneğin düz MD5 ve NTLM) karıştırma yapabilirler. Bu yüzden bağlam ve manuel bilgi kritik önem taşır.

Linux sistemlerde parola hash'leri `/etc/shadow` dosyasında saklanır ve `$prefix$options$salt$hash` formatındadır. Önek, kullanılan algoritmayı belirtir: `$y$` yescrypt, `$6$` sha512crypt, `$2a$` bcrypt, `$1$` md5crypt gibi. Windows'ta ise parolalar **NTLM** (MD4 tabanlı) olarak **SAM** veritabanında saklanır.

**Soru 1:** yescrypt'in hash boyutu kaç bittir?
**Cevabım:** **256 bits**. Adımlarım:
1. Terminalde `man 5 crypt` komutunu çalıştırdım.
2. `yescrypt` bölümüne kadar kaydırdım ve çıktı boyutunun **256 bit** olduğunu doğruladım.

**Soru 2:** Cisco-ASA MD5 için Hashcat'te listelenen Hash-Mode numarası nedir?
**Cevabım:** **2410**. Adımlarım:
1. Hashcat'in "Example Hashes" sayfasına gittim.
2. Sayfada `Cisco-ASA MD5` ifadesini arattım ve karşısındaki mod numarasının **2410** olduğunu gördüm.

**Soru 3:** Cisco-IOS'ta `$9$` ile başlayan hash'lerde hangi algoritma kullanılır?
**Cevabım:** **scrypt**. Adımlarım:
1. Aynı Hashcat sayfasında `$9$` önekini arattım.
2. Karşısında **scrypt** algoritmasının yazdığını gördüm. Scrypt, bellek yoğun bir anahtar türetme fonksiyonudur ve GPU tabanlı kırma saldırılarına karşı dirençlidir.

## Task 6 — Password Cracking

Bu görevde, `hashcat` aracını kullanarak farklı algoritmalarla üretilmiş hash'leri `rockyou.txt` sözlüğüyle kırdım. Hashcat'te `-m` parametresi hash türünü, `-a` parametresi saldırı modunu (0 = doğrudan/sözlük) belirtir.

**Soru 1:** `$2a$06$7yoU3Ng8dHTXphAg913cyO6Bjs3K5lBnwq5FJyA6d01pMSrddr1ZG` hash'ini (hash1.txt) kırın.
**Cevabım:** **85208520**. Adımlarım:
1. Hash'in başındaki `$2a$` öneki **bcrypt** algoritmasını işaret ediyordu. Hashcat tablosunda bcrypt için mod numarası **3200**'dür.
2. `~/Hashing-Basics/Task-6` dizinine gittim.
3. Şu komutu çalıştırdım: `hashcat -m 3200 -a 0 hash1.txt ~/rockyou.txt`.
4. Hashcat kısa sürede hash'i kırdı ve parolanın **85208520** olduğunu gösterdi. Bu, tamamen sayısal bir parolaydı ve sözlükte yer alıyordu.

**Soru 2:** `9eb7ee7f551d2f0ac684981bd1f1e2fa4a37590199636753efe614d4db30e8e1` SHA2-256 hash'ini (hash2.txt) kırın.
**Cevabım:** **halloween**. Adımlarım:
1. Bu, 64 karakterlik hexadecimal bir dizedir ve SHA-256'ya karşılık gelir. Hashcat mod numarası **1400**'dür.
2. `hashcat -m 1400 -a 0 hash2.txt ~/rockyou.txt` komutunu çalıştırdım.
3. Sonuç olarak **halloween** parolasını elde ettim. Bu, mevsimsel bir kelime olduğu için `rockyou.txt` içinde yer alıyordu.

**Soru 3:** `$6$GQXVvW4EuM$ehD6jWiMsfNorxy5SINsgdlxmAEl3.yif0/c3NqzGLa0P.S7KRDYjycw5bnYkF5ZtB8wQy8KnskuWQS3Yr1wQ0` hash'ini (hash3.txt) kırın.
**Cevabım:** **moon**. Adımlarım:
1. `$6$` öneki **sha512crypt** algoritmasını gösteriyordu. Hashcat mod numarası **1800**'dür.
2. `hashcat -m 1800 -a 0 hash3.txt ~/rockyou.txt` komutunu çalıştırdım.
3. Hashcat, bu karmaşık görünen hash'i de kırdı ve parolanın **moon** olduğunu gösterdi. Bu, kısa ve basit bir kelime olduğu için sözlükte kolayca bulundu.

## Task 7 — Hashing for Integrity Checking

Bu görevde, hash fonksiyonlarının veri bütünlüğünü doğrulamak için nasıl kullanıldığını öğrendim. Bir dosyanın indirildikten sonra bozulmadığından veya değiştirilmediğinden emin olmak için, kaynak sitesindeki hash değeri ile indirdiğim dosyanın hash değerini karşılaştırırım.

Ancak sadece hash karşılaştırması, saldırganın hem dosyayı hem de hash'i değiştirmesi durumunda yeterli olmaz. Bunun için **HMAC (Keyed-Hash Message Authentication Code)** kullanılır. HMAC, hash fonksiyonunu gizli bir anahtarla birleştirerek yalnızca bütünlüğü değil, aynı zamanda **gerçekliği (authenticity)** de doğrular; çünkü anahtarı bilmeyen biri geçerli bir HMAC oluşturamaz.

**Soru:** `HMAC-SHA512 (key = $pass)` için Hashcat mod numarası nedir?
**Cevabım:** **1750**. Adımlarım:
1. Hashcat'in "Example Hashes" sayfasına gittim.
2. `HMAC-SHA512` ifadesini arattım ve `key = $pass` varyantının karşısındaki mod numarasının **1750** olduğunu gördüm.

## Task 8 — Conclusion

Bu odada hash fonksiyonlarının siber güvenlikteki iki temel kullanımını (parola saklama ve bütünlük kontrolü) uygulamalı olarak deneyimledim. Hash'lerin şifrelemeden farkını, çığ etkisini, çakışma kavramını ve salt'in rainbow table saldırılarına karşı neden kritik olduğunu netleştirdim. Özellikle `hashcat` ile farklı algoritmalardaki (bcrypt, SHA-256, sha512crypt) hash'leri kırma pratiği, zayıf parola seçiminin ve eski algoritmaların ne kadar hızlı istismar edilebildiğini somut olarak gösterdi.
