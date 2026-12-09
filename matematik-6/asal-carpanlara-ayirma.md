# 6. Sınıf Matematik – Asal Sayılar ve Asal Çarpanlara Ayırma

| | |
|---|---|
| **Tema** | MAT.6.1. Sayılar ve Nicelikler (1) – Doğal Sayıların Çarpanları ve Katları |
| **Öğrenme çıktısı** | **MAT.6.1.3.** Bir doğal sayının asal olma durumunu ve asal çarpanlarını çözümleyebilme<br>a) Bir doğal sayının asal olup olmadığını ve asal çarpanlarını belirler.<br>b) Asal sayıların özelliklerini ve bir doğal sayı ile asal çarpanları arasındaki ilişkileri belirler. |
| **Alan becerisi** | MAB1. Matematiksel Muhakeme |
| **Kavramsal beceriler** | KB2.4. Çözümleme, KB2.10. Çıkarım Yapma, KB2.14. Yorumlama |
| **Anahtar kavramlar** | asal sayılar, asal çarpanlar, çarpanlar, katlar, bölünebilme |

*Kaynak: Türkiye Yüzyılı Maarif Modeli Ortaokul Matematik Dersi Öğretim Programı (2026).*

---

## 🔁 Hazırlık – Hatırlayalım

- **Çarpan (bölen):** Bir doğal sayıyı kalansız bölen doğal sayılardır.
  12 = 1 × 12 = 2 × 6 = 3 × 4 → 12'nin çarpanları: **1, 2, 3, 4, 6, 12**
- Bir doğal sayının çarpanlarını bulmak ile bölenlerini bulmak aynı anlama gelir.
- **Bölünebilme kuralları (MAT.6.1.2):**
  - **2:** birler basamağı çift
  - **3:** rakamları toplamı 3'ün katı
  - **5:** birler basamağı 0 veya 5
  - **10:** birler basamağı 0

---

## 1️⃣ Keşfedelim – Dikdörtgen (alan) modeli

Elinde eş kare kartlar var. Kartların hepsini kullanarak **kaç farklı dikdörtgen** oluşturabilirsin?

```
12 kart:                                  7 kart:
1 × 12  ■■■■■■■■■■■■                       1 × 7  ■■■■■■■
2 × 6   ■■■■■■                             (Başka dikdörtgen yok!)
        ■■■■■■
3 × 4   ■■■■
        ■■■■
        ■■■■
```

- 12 kartla **3 farklı** dikdörtgen yapılabiliyor: 12'nin çok sayıda çarpanı var.
- 7 kartla **yalnızca 1** dikdörtgen yapılabiliyor (1 × 7): 7'nin çarpanları yalnızca **1 ve 7**.

> **Tartışalım:** 2, 3, 5, 11, 13 kartla ne olur? 1 kartla?

---

## 2️⃣ Asal Sayı

**1'den büyük olan ve yalnızca 1'e ve kendisine bölünebilen doğal sayılara asal sayı denir.**

### Eratosthenes (Eratosten) Kalburu 🧮

Antik Yunan matematikçisi Eratosthenes'in adıyla bilinen yöntemle 1–100 arasındaki asal sayıları bulalım:

1. **1'i** sil (asal değildir).
2. **2'yi** daire içine al, 2'nin diğer bütün katlarını sil.
3. Silinmemiş ilk sayı **3**: daire içine al, 3'ün katlarını sil.
4. Sonra **5**, sonra **7** için aynısını yap.
5. Silinmeden kalan bütün sayılar **asaldır**.

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| ~~1~~ | **2** | **3** | ~~4~~ | **5** | ~~6~~ | **7** | ~~8~~ | ~~9~~ | ~~10~~ |
| **11** | ~~12~~ | **13** | ~~14~~ | ~~15~~ | ~~16~~ | **17** | ~~18~~ | **19** | ~~20~~ |
| ~~21~~ | ~~22~~ | **23** | ~~24~~ | ~~25~~ | ~~26~~ | ~~27~~ | ~~28~~ | **29** | ~~30~~ |
| **31** | ~~32~~ | ~~33~~ | ~~34~~ | ~~35~~ | ~~36~~ | **37** | ~~38~~ | ~~39~~ | ~~40~~ |
| **41** | ~~42~~ | **43** | ~~44~~ | ~~45~~ | ~~46~~ | **47** | ~~48~~ | ~~49~~ | ~~50~~ |
| ~~51~~ | ~~52~~ | **53** | ~~54~~ | ~~55~~ | ~~56~~ | ~~57~~ | ~~58~~ | **59** | ~~60~~ |
| **61** | ~~62~~ | ~~63~~ | ~~64~~ | ~~65~~ | ~~66~~ | **67** | ~~68~~ | ~~69~~ | ~~70~~ |
| **71** | ~~72~~ | **73** | ~~74~~ | ~~75~~ | ~~76~~ | ~~77~~ | ~~78~~ | **79** | ~~80~~ |
| ~~81~~ | ~~82~~ | **83** | ~~84~~ | ~~85~~ | ~~86~~ | ~~87~~ | ~~88~~ | **89** | ~~90~~ |
| ~~91~~ | ~~92~~ | ~~93~~ | ~~94~~ | ~~95~~ | ~~96~~ | **97** | ~~98~~ | ~~99~~ | ~~100~~ |

*Kalın yazılanlar asal, üstü çizili olanlar silinen sayılardır.*

**1–100 arasında 25 asal sayı vardır:**
2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97

### Asal sayıların özellikleri – keşfettiklerimiz

- En küçük asal sayı **2**'dir.
- **2, tek çift asal sayıdır.** (Diğer çift sayıların hepsi 2'ye bölünür.)
- **1 asal sayı değildir**; yalnızca bir böleni vardır.
- Asal sayılar sonsuza kadar devam eder.
- Asal olmayan (1'den büyük) bir sayının **en az üç** böleni vardır.

> ⚠️ **Şüphe duy!** "Bütün tek sayılar asaldır." → Yanlış! 9 = 3 × 3, 15 = 3 × 5, 21 = 3 × 7

---

## 3️⃣ Bir Sayı Asal mı?

Sayıyı küçük asal sayılara (2, 3, 5, 7, …) sırayla bölmeyi dene. Hiçbirine bölünmüyorsa asaldır.

| Sayı | Deneme | Sonuç |
|---|---|---|
| 51 | 5 + 1 = 6 → 3'e bölünür (51 = 3 × 17) | Asal **değil** |
| 53 | 2, 3, 5, 7'ye bölünmez | **Asal** |
| 91 | 2, 3, 5'e bölünmez ama 91 = 7 × 13 | Asal **değil** |

---

## 4️⃣ Asal Çarpanlar ve Asal Çarpanlara Ayırma

**Asal çarpan:** Bir sayının çarpanlarından asal olanlarıdır.
12'nin çarpanları: 1, 2, 3, 4, 6, 12 → **asal çarpanları: 2 ve 3**

**Asal çarpanlara ayırma:** Bir sayıyı **yalnızca asal sayıların çarpımı** olarak yazmaktır.

### Yöntem 1 – Asal çarpan ağacı 🌳

Sayıyı iki çarpana ayır; asal olmayan dalları ayırmaya devam et. Asal sayıya ulaşınca dal biter.

```
        60                       60
       /  \                     /  \
      6    10                  4    15
     / \   / \                / \   / \
    2   3 2   5              2   2 3   5
```

İki ağaç farklı başladı ama sonuç aynı: **60 = 2 × 2 × 3 × 5**

> 💡 Hangi çarpanlarla başlarsan başla, bir sayının asal çarpanlarına ayrılmış hâli **hep aynıdır**.

### Yöntem 2 – Asal çarpan algoritması

Sayıyı **en küçük asal sayıdan** başlayarak bölmeye devam et; bölüm 1 olunca dur.

```
72 | 2              180 | 2
36 | 2               90 | 2
18 | 2               45 | 3
 9 | 3               15 | 3
 3 | 3                5 | 5
 1 |                  1 |
```

- 72 = 2 × 2 × 2 × 3 × 3 = **2³ × 3²** → asal çarpanları: **2 ve 3**
- 180 = 2 × 2 × 3 × 3 × 5 = **2² × 3² × 5** → asal çarpanları: **2, 3 ve 5**

> 📝 Tekrar eden çarpanlar, 5. sınıfta öğrendiğin **kare** ve **küp** gösterimiyle kısaca yazılabilir: 2 × 2 = 2², 2 × 2 × 2 = 2³

### Bir sayı ile asal çarpanları arasındaki ilişki

- **1'den büyük her doğal sayı ya asaldır ya da asal sayıların çarpımı şeklinde yazılabilir.**
- Bir sayının asal çarpanlarının çarpımı **sayının kendisini** verir (kontrol: 2³ × 3² = 8 × 9 = 72 ✔).
- Asal bir sayının tek asal çarpanı **kendisidir** (13 = 13).

### Dikkat! İki farklı soru

| Soru | 72 için cevap |
|---|---|
| 72'yi asal çarpanlarına ayırınız. | 2 × 2 × 2 × 3 × 3 (= 2³ × 3²) |
| 72'nin asal çarpanları nelerdir? | 2 ve 3 (her asal **bir kez** yazılır) |

---

## 5️⃣ Çözümlü Örnekler

1. **84** → 84 = 2 × 42 = 2 × 2 × 21 = **2 × 2 × 3 × 7** → asal çarpanları: 2, 3, 7
2. **126** → 126 = 2 × 63 = 2 × 3 × 21 = **2 × 3 × 3 × 7**
3. **Ters soru:** Asal çarpanlarına ayrılmış hâli 2 × 2 × 3 × 5 × 5 olan sayı kaçtır?
   → 4 × 3 × 25 = **300**
4. **Muhakeme:** "Bir sayının asal çarpanları 2 ve 5 ise bu sayı 10'a bölünür." Doğru mu?
   → **Doğru.** Sayının içinde hem 2 hem 5 çarpanı vardır; 2 × 5 = 10 da çarpanıdır.
5. **Günlük hayat:** 30 öğrenci, her grupta eşit sayıda öğrenci olacak şekilde gruplara ayrılacak. Grup sayısı ve gruptaki öğrenci sayısı 1'den farklı olacaksa kaç farklı şekilde gruplanabilir?
   → 30 = 2 × 3 × 5 → çarpan çiftleri: 2 × 15, 3 × 10, 5 × 6, 6 × 5, 10 × 3, 15 × 2 → **6 farklı şekilde**

---

## 6️⃣ Alıştırmalar

**A. Asal mı, değil mi?** 27 · 29 · 39 · 41 · 57 · 61 · 87 · 89

**B. Asal çarpanlarına ayırınız:**

1. 48
2. 90
3. 100
4. 210
5. 1001

**C. Düşün ve açıkla:**

6. 2 × 2 × 2 × 5 × 7 sayısı kaçtır?
7. 360 sayısının kaç farklı asal çarpanı vardır?
8. Ece: "Asal sayıların hepsi tektir." Ece'ye katılıyor musun? Neden?
9. Hem 2'ye hem 3'e bölünen bir sayının asal çarpanları arasında hangi sayılar mutlaka bulunur?

<details>
<summary>Cevaplar</summary>

**A.** Asal olanlar: 29, 41, 61, 89. Asal olmayanlar: 27 = 3 × 9, 39 = 3 × 13, 57 = 3 × 19, 87 = 3 × 29

**B.**
1. 48 = 2 × 2 × 2 × 2 × 3
2. 90 = 2 × 3 × 3 × 5
3. 100 = 2 × 2 × 5 × 5 (= 2² × 5²)
4. 210 = 2 × 3 × 5 × 7
5. 1001 = 7 × 11 × 13

**C.**

6. 8 × 5 × 7 = 280
7. 360 = 2 × 2 × 2 × 3 × 3 × 5 → 3 farklı asal çarpan (2, 3, 5)
8. Katılmıyorum. 2 asal sayıdır ve çifttir.
9. 2 ve 3

</details>

---

## 🔬 Araştıralım (Performans görevi önerisi)

Aşağıdaki konulardan birini seçerek araştır ve bir **poster** ya da **sunum** hazırla:

- **İshango (İşango) kemiği** nedir? Matematikte ne amaçla kullanılmıştır?
- **Eratosthenes** kimdir? Matematikte hangi keşifleri yapmıştır?
- **Asal sayılar günlük hayatta** hangi alanlarda kullanılır? (İpucu: şifreleme)

**Meraklısına:** İkiz asallar (3 ve 5, 11 ve 13…), Goldbach varsayımı, arkadaş sayılar (220 ve 284 – Sabit bin Kurre)

---

## 📋 Kendimi Değerlendiriyorum

| Yapabiliyorum | 😀 | 😐 | 😟 |
|---|---|---|---|
| Bir sayının asal olup olmadığını belirleyebiliyorum | | | |
| Eratosten kalburu ile asal sayıları bulabiliyorum | | | |
| Asal sayıların özelliklerini açıklayabiliyorum | | | |
| Asal çarpan ağacı ile bir sayıyı asal çarpanlarına ayırabiliyorum | | | |
| Asal çarpan algoritması ile bir sayıyı asal çarpanlarına ayırabiliyorum | | | |
| Bir sayı ile asal çarpanları arasındaki ilişkiyi açıklayabiliyorum | | | |

---

## 📝 Özet

> - **Asal sayı:** 1'den büyük, yalnızca 1'e ve kendisine bölünen sayı. En küçüğü ve tek çift olanı **2**; **1 asal değildir.**
> - **Asal çarpanlara ayırma:** Sayıyı yalnızca asal sayıların çarpımı olarak yazmak. Asal çarpan ağacı veya asal çarpan algoritması kullanılır; sonuç her zaman aynıdır.
> - **1'den büyük her doğal sayı ya asaldır ya da asal sayıların çarpımıdır.**
> - Bu bilgiler bir sonraki adımda **iki sayının ortak bölen ve ortak katlarını** (MAT.6.1.4) incelerken işine yarayacak.
