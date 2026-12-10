# TryHackMe — DarkMatter Write-up

Bu belgede, TryHackMe üzerindeki "DarkMatter" odasını nasıl tamamladığımı, zayıf bir RSA uygulamasını nasıl tespit edip istismar ettiğimi ve şifrelenmiş dosyaları nasıl kurtardığımı adım adım anlatıyorum. Oda, Hackfinity lisesine yapılan bir fidye yazılımı (ransomware) saldırısını simüle ediyordu. Görev, DarkInjector fidye yazılımının kullandığı RSA özel anahtarını (private key) bulup şifrelenmiş dosyaları açmaktı.

## Task 1 — Cryprosystem (Ransomware Saldırısı)

Bu görevde, sanal makineyi başlattığımda ekranda bir fidye notu belirdi. Not, dosyaların şifrelendiğini ve çözmek için bir şifre girilmesi gerektiğini söylüyordu. Oda metninde, fidye yazılımının hata ayıklama (debugging) kodunu kaldırmayı unuttuğu ve bu verileri `/tmp` dizinine kaydettiği belirtiliyordu.

### Adım 1: Fidye Notunu İnceleme ve `/tmp` Dizini

1.  Öncelikle fidye notunu kapattım (not: kapattıktan sonra tekrar açmak gerekirse VM'i yeniden başlatmam gerekebilirdi).
2.  Bir terminal açtım ve `/tmp` dizininin içeriğini listeledim:
    ```bash
    ls -la /tmp
    ```
3.  Dizinde, fidye yazılımının hata ayıklama amacıyla bıraktığı `public_key.txt` dosyasını buldum.

### Adım 2: Zayıf RSA Açık Anahtarını Okuma

1.  `public_key.txt` dosyasını `cat` ile açtım:
    ```bash
    cat /tmp/public_key.txt
    ```
2.  Dosyanın içeriği şu şekildeydi:
    ```
    n=340282366920938460843936948965011886881
    e=65537
    ```
    Buradaki `n` değerinin yalnızca 128 bit uzunluğunda olduğunu fark ettim. Modern RSA uygulamalarında `n` değeri en az 2048 bit olmalıdır. 128 bitlik bir `n`, mevcut hesaplama gücüyle kolayca asal çarpanlarına ayrılabilir. Bu, odanın ana zayıflığıydı.

### Adım 3: `n` Değerini Asal Çarpanlarına Ayırma

RSA'da `n = p * q` olduğundan, `n`'yi çarpanlarına ayırarak `p` ve `q` asal sayılarını elde ettim. Bunun için Python'un `sympy` kütüphanesindeki `factorint` fonksiyonunu kullandım:

```python
from sympy import factorint

n = 340282366920938460843936948965011886881
factors = factorint(n)
p, q = list(factors.keys())

print("p:", p)
print("q:", q)
```

Bu işlem sonucunda:
-   **p = 18446744073709551533**
-   **q = 18446744073709551557**

değerlerini elde ettim. Bu iki asal sayı, `n`'yi oluşturuyordu.

### Adım 4: Özel Anahtarı (`d`) Hesaplama

RSA'da özel anahtar `d`, `e` ve `ϕ(n)` kullanılarak hesaplanır. `ϕ(n) = (p - 1) * (q - 1)` olduğundan, aşağıdaki Python koduyla `d` değerini buldum:

```python
from sympy import mod_inverse

e = 65537
phi = (p - 1) * (q - 1)
d = mod_inverse(e, phi)

print("d:", d)
```

Hesaplama sonucunda özel anahtar:
-   **d = 196442361873243903843228745541797845217**

olarak bulundu. Bu değer, fidye yazılımının şifrelediği dosyaları çözmek için gereken anahtardı.

### Adım 5: Şifre Çözme ve Flag'i Bulma

1.  Fidye yazılımının penceresine, hesapladığım `d` değerini (196442361873243903843228745541797845217) girdim.
2.  Şifre çözme işlemi başarılı oldu ve masaüstünde iki adet `.docx` dosyası belirdi: `school_report.docx` ve `student_grades.docx`.
3.  `student_grades.docx` dosyasını açtım. Dosyanın içinde, not çizelgesinin arasında gizlenmiş bayrağı buldum.

**Soru 1.1:** Flag nedir?
**Cevabım:** **THM{d0nt_l34k_y0ur_w34k_m0dulu5}**. Çünkü `student_grades.docx` dosyasının içeriğinde bu bayrak yazıyordu. Bu bayrak, aynı zamanda odanın bize öğrettiği dersi de özetliyordu: "zayıf modülünü (weak modulus) sızdırma."

## Task 2 — Sonuç ve Değerlendirme

Bu odada, RSA şifrelemesinin yalnızca doğru matematiksel formüllerle değil, aynı zamanda yeterince büyük anahtar boyutlarıyla da güvenli olabileceğini uygulamalı olarak gördüm. 128 bitlik bir `n` değerinin ne kadar hızlı çarpanlarına ayrılabildiğini ve bunun fidye yazılımı gibi gerçek dünya senaryolarında nasıl bir çöküşe yol açtığını deneyimledim. Fidye yazılımının `/tmp` dizininde hata ayıklama verisi bırakması, savunmasız bir uygulamanın yalnızca kriptografik zayıflıkla değil, aynı zamanda operasyonel hatalarla da nasıl istismar edilebileceğini gösteriyordu.
