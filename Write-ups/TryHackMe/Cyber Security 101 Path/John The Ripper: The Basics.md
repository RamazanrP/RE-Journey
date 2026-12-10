# TryHackMe — John the Ripper: The Basics Write-up

Bu belgede, TryHackMe Kriptografi modülünün dördüncü odası olan "John the Ripper: The Basics" odasını nasıl tamamladığımı, John the Ripper (JtR) aracının temel kullanımını, farklı hash türlerini kırma adımlarını ve her sorunun cevabına giden yolu kendi bakış açımla anlatıyorum. Oda; temel hash kırma, Windows kimlik doğrulama hash'leri, `/etc/shadow` dosyası, Single Crack modu, özel kurallar (custom rules) ve parola korumalı ZIP/RAR/SSH dosyalarının kırılması gibi konuları kapsıyordu.

## Task 1 — Introduction

Bu görevde odanın hedeflerini okudum. John the Ripper'ın hızlı kırma hızını geniş bir hash türü yelpazesiyle birleştiren, çok yönlü bir hash kırma aracı olduğunu öğrendim. Oda boyunca `rockyou.txt` kelime listesini kullanacağımızı ve Jumbo John sürümünün `zip2john` ve `rar2john` gibi ek araçlar içerdiğini not ettim.

**Soru:** En popüler genişletilmiş John the Ripper sürümünün adı nedir?
**Cevabım:** **Jumbo John**. Çünkü standart JtR sürümü yalnızca temel hash türlerini desteklerken, topluluk tarafından geliştirilen Jumbo sürümü yüzlerce ek hash formatı ve yardımcı araç içerir.

## Task 2 — Basic Terms

Bu görevde hash, one-way function ve P vs NP gibi temel kavramları gözden geçirdim. Hash'in, herhangi bir uzunluktaki veriyi sabit uzunlukta bir çıktıya dönüştüren tek yönlü bir fonksiyon olduğunu ve orijinal veriye geri dönmenin hesaplama açısından pratik olmadığını hatırladım. Bu görevde soru yoktu.

## Task 3 — Setting Up Your System

Bu görevde `rockyou.txt` kelime listesinin nereden geldiğini öğrendim. 2009 yılında RockYou adlı bir web sitesinde yaşanan veri ihlali sonucunda milyonlarca parolanın açığa çıktığını ve bu listenin sızma testlerinde en yaygın kullanılan kelime listelerinden biri haline geldiğini gördüm.

**Soru:** `rockyou.txt` kelime listesi hangi web sitesinin ihlali sonucu oluşturulmuştur?
**Cevabım:** **rockyou.com**. Çünkü liste, 2009 yılında bu siteden sızdırılan düz metin parolalardan derlenmiştir.

## Task 4 — Cracking Basic Hashes

Bu görevde, farklı algoritmalarla üretilmiş dört adet hash dosyasını (`hash1.txt`–`hash4.txt`) kırdım. Önce `hashid` aracıyla hash türünü tespit ettim, ardından John the Ripper'ın `--format` parametresiyle doğru formatı belirterek `rockyou.txt` kelime listesiyle kırdım.

### hash1.txt

**Soru 1:** `hash1.txt` hangi hash türüdür?
**Cevabım:** **MD5**. Adımlarım:
1. `hashid -j hash1.txt` komutunu çalıştırdım.
2. Çıktıda "MD5 is the most likely format" yazıyordu. 32 karakterlik hexadecimal yapı da MD5'i işaret ediyordu.

**Soru 2:** `hash1.txt`'in kırılmış değeri nedir?
**Cevabım:** **biscuit**. Adımlarım:
1. `john --wordlist=/usr/share/wordlists/rockyou.txt --format=Raw-MD5 hash1.txt` komutunu çalıştırdım.
2. John, hash'i saniyeler içinde kırdı ve parolanın **biscuit** olduğunu gösterdi.

### hash2.txt

**Soru 3:** `hash2.txt` hangi hash türüdür?
**Cevabım:** **sha1**. Adımlarım:
1. `hashid -j hash2.txt` komutunu çalıştırdım.
2. 40 karakterlik hexadecimal yapı ve "SHA-1" çıktısı, bunun bir SHA-1 hash'i olduğunu doğruladı.

**Soru 4:** `hash2.txt`'in kırılmış değeri nedir?
**Cevabım:** **kangeroo**. Adımlarım:
1. `john --wordlist=/usr/share/wordlists/rockyou.txt --format=Raw-SHA1 hash2.txt` komutunu çalıştırdım.
2. Sonuç olarak **kangeroo** parolasını elde ettim. (Not: Doğru yazım "kangaroo" olsa da, kelime listesinde bu şekilde yer aldığı için John bu değeri buldu.)

### hash3.txt

**Soru 5:** `hash3.txt` hangi hash türüdür?
**Cevabım:** **SHA256**. Adımlarım:
1. `hashid -j hash3.txt` komutunu çalıştırdım.
2. 64 karakterlik hexadecimal yapı ve "SHA-256" çıktısı, bunun bir SHA-256 hash'i olduğunu gösterdi.

**Soru 6:** `hash3.txt`'in kırılmış değeri nedir?
**Cevabım:** **microphone**. Adımlarım:
1. `john --wordlist=/usr/share/wordlists/rockyou.txt --format=Raw-SHA256 hash3.txt` komutunu çalıştırdım.
2. John, hash'i kırdı ve parolanın **microphone** olduğunu gösterdi.

### hash4.txt

**Soru 7:** `hash4.txt` hangi hash türüdür?
**Cevabım:** **whirlpool**. Adımlarım:
1. `hashid -j hash4.txt` komutunu çalıştırdım.
2. Çıktıda SHA-512 ve Whirlpool gibi birden çok olasılık listelendi; ancak hash'in uzunluğu (128 karakter) ve JtR'nin whirlpool formatını desteklemesi nedeniyle doğru türün Whirlpool olduğunu belirledim.

**Soru 8:** `hash4.txt`'in kırılmış değeri nedir?
**Cevabım:** **colossal**. Adımlarım:
1. `john --wordlist=/usr/share/wordlists/rockyou.txt --format=whirlpool hash4.txt` komutunu çalıştırdım.
2. Sonuç olarak **colossal** parolasını elde ettim.

## Task 5 — Cracking Windows Authentication Hashes

Bu görevde, Windows sistemlerde kullanılan **NTLM** hash'lerini kırmayı öğrendim. NTLM, Windows SAM veritabanında saklanan ve MD4 tabanlı bir algoritmayla üretilen bir hash türüdür. John the Ripper'da bu hash türü için `--format=NT` kullanılır.

**Soru 1:** Bu hash'i kırmak için `--format` parametresine ne ayarlamamız gerekir?
**Cevabım:** **NT**. Çünkü John the Ripper, Windows NTLM hash'lerini "NT" formatı altında tanır; `--format=NT` komutu bu hash türünü hedeflediğimi belirtir.

**Soru 2:** Bu parolanın kırılmış değeri nedir?
**Cevabım:** **mushroom**. Adımlarım:
1. `ntlm.txt` dosyasını `cat` ile okudum ve bir NTLM hash'i olduğunu doğruladım.
2. `john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt ntlm.txt` komutunu çalıştırdım.
3. John, hash'i kırdı ve parolanın **mushroom** olduğunu gösterdi.

## Task 6 — Cracking /etc/shadow Hashes

Bu görevde, Linux sistemlerde kullanıcı parolalarının hash'lerini içeren `/etc/shadow` dosyasını kırmayı öğrendim. `unshadow` aracı, `/etc/passwd` ve `/etc/shadow` dosyalarını birleştirerek John'un okuyabileceği tek bir dosya oluşturur.

**Soru:** Root parolası nedir?
**Cevabım:** **1234**. Adımlarım:
1. `unshadow /etc/passwd /etc/shadow > shadow.txt` komutuyla iki dosyayı birleştirdim.
2. `john --wordlist=/usr/share/wordlists/rockyou.txt shadow.txt` komutunu çalıştırdım.
3. John, root kullanıcısının parolasını kırdı ve sonuç **1234** olarak göründü.

## Task 7 — Single Crack Mode

Bu görevde, John the Ripper'ın **Single Crack** modunu öğrendim. Bu mod, yalnızca kelime listesi kullanmak yerine kullanıcı adı, ev dizini ve GECOS alanı gibi bilgilerden yola çıkarak parola tahminleri üretir. Örneğin `joker` kullanıcısı için `jok3r`, `joker123` gibi varyasyonlar dener. Bu modu etkinleştirmek için `--single` seçeneği kullanılır.

**Soru:** Joker'in parolası nedir?
**Cevabım:** **jok3r**. Adımlarım:
1. `john --single joker.txt` komutunu çalıştırdım. (`joker.txt` dosyası, kullanıcı adı ve hash'i içeren bir `/etc/shadow` benzeri dosyaydı.)
2. Single Crack modu, `joker` kullanıcı adından yola çıkarak `jok3r` varyasyonunu üretti ve hash ile eşleştirdi.

## Task 8 — Custom Rules

Bu görevde, John the Ripper'ın `john.conf` dosyasına yazılan **özel kurallar (custom rules)** ile kelime listesindeki kelimeleri nasıl değiştirebileceğimi öğrendim. Kurallar, parola karmaşıklığı tahmin edilebilirliğini (password complexity predictability) istismar etmek için kullanılır. Örneğin `Az"[A-Z]"` kuralı, kelimenin sonuna bir büyük harf ekler.

**Soru 1:** Özel kurallar neyi istismar etmemizi sağlar?
**Cevabım:** **Password complexity predictability**. Çünkü kullanıcılar genellikle parolalarını benzer desenlerle (örneğin sonuna büyük harf veya sayı ekleyerek) oluşturur; özel kurallar bu öngörülebilirliği otomatik olarak dener.

**Soru 2:** Bir kelimenin sonuna tüm büyük harfleri eklemek için hangi kuralı kullanırız?
**Cevabım:** **Az"[A-Z]"**. Çünkü `Az` kelimenin sonuna ekleme yapılacağını belirtir ve `"[A-Z]"` tüm büyük harf aralığını temsil eder.

**Soru 3:** `THMRules` adlı özel bir kuralı çağırmak için hangi parametreyi kullanırız?
**Cevabım:** **--rule=THMRules**. Çünkü `--rule` parametresi, John'a `john.conf` dosyasındaki belirtilen isimli kural setini uygulamasını söyler.

## Task 9 — Cracking Password-Protected Zip Files

Bu görevde, parola korumalı bir ZIP dosyasının hash'ini çıkarmak için `zip2john` aracını ve ardından John the Ripper'ı kullandım.

**Soru 1:** `secure.zip` dosyasının parolası nedir?
**Cevabım:** **pass123**. Adımlarım:
1. `zip2john secure.zip > zip_hash.txt` komutuyla ZIP dosyasının hash'ini çıkardım.
2. `john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt` komutunu çalıştırdım.
3. John, parolanın **pass123** olduğunu buldu.

**Soru 2:** ZIP dosyasının içindeki bayrağın içeriği nedir?
**Cevabım:** **THM{w3ll_d0n3_h4sh_r0y4l}**. Adımlarım:
1. `unzip secure.zip` komutuyla arşivi açtım ve parola olarak `pass123` girdim.
2. Arşivden çıkan dosyayı `cat` ile okuduğumda bu bayrağı gördüm.

## Task 10 — Cracking Password-Protected RAR Archives

Bu görevde, parola korumalı bir RAR arşivini `rar2john` aracıyla çıkardım ve John ile kırdım. `rar2john` komutu, `zip2john` ile aynı mantıkla çalışır ancak RAR formatına özgüdür.

**Soru 1:** `secure.rar` dosyasının parolası nedir?
**Cevabım:** **password**. Adımlarım:
1. `rar2john secure.rar > rar_hash.txt` komutuyla RAR dosyasının hash'ini çıkardım.
2. `john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt` komutunu çalıştırdım.
3. John, parolanın **password** olduğunu buldu.

**Soru 2:** ZIP dosyasının içindeki bayrağın içeriği nedir?
**Cevabım:** **THM{r4r_4rch1ve5_th15_t1m3}**. Adımlarım:
1. `unrar x secure.rar` komutuyla arşivi açtım ve parola olarak `password` girdim.
2. Arşivden çıkan dosyayı okuduğumda bu bayrağı gördüm.

## Task 11 — Cracking SSH Keys with John

Bu görevde, parola korumalı bir SSH özel anahtarını (`id_rsa`) kırmayı öğrendim. `ssh2john` aracı, SSH anahtarını John'un okuyabileceği bir hash formatına dönüştürür.

**Soru:** `id_rsa` dosyasının parolası nedir?
**Cevabım:** **mango**. Adımlarım:
1. `ssh2john id_rsa > ssh_hash.txt` komutuyla SSH anahtarının hash'ini çıkardım.
2. `john --wordlist=/usr/share/wordlists/rockyou.txt ssh_hash.txt` komutunu çalıştırdım.
3. John, anahtarın parolasının **mango** olduğunu buldu.
