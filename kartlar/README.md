# İz-ile sağ sütunu

Program her açılışta bu klasörü okur. Burada ne değişirse programda da değişir, yeni paket gerekmez.
Yanlış yazılan dosya programı bozmaz: en son çalışan hali görünmeye devam eder.

## Reklam ya da duyuru eklemek

1. Resmi bu klasöre yükle: yatay, yaklaşık 2:1 (ör. 824x402), `.jpg` ya da `.png`, adında boşluk ve Türkçe harf olmasın.
2. `kartlar.json` içinde `"kartlar": [` satırının hemen altına ekle:

```json
  {
   "baslik": "Duyuru",
   "ad": "Bahar Kupası",
   "yazi": "14 Mart, Belgrad Ormanı. Kayıtlar açık!",
   "resim": "bahar-kupasi.jpg",
   "adres": "https://ornek.com/kupa",
   "bitis": "2027-03-14",
   "magaza": [{"ad": "Kayıt ve bilgi", "alt": "", "adres": "https://ornek.com/kayit"}]
  },
```

- `baslik`: kartın üstündeki başlık; kısa olsun (en çok 10-12 harf). Yazılmazsa dosyanın genel `baslik`ı ("Oyunlarımız") görünür. Ücretliyse "Reklam" yaz.
- `bitis`: son gösterileceği gün. Ertesi gün kart kendiliğinden kalkar. Yazılmazsa hep durur.
- `en`: isteğe bağlı İngilizcesi, ör. `"en": {"baslik": "News", "ad": "Spring Cup", "yazi": "14 March, Belgrad Forest."}`. Yazılmazsa Türkçesi görünür.
- `adres`: resme basınca açılan sayfa; `https://` ile başlamalı.
- Reklam yoksa bir şey yapmaya gerek yok, yalnız oyunlar döner. `kartlar` tamamen boşsa kart hiç görünmez.

## Oyun yayına çıkınca

Oyunun `magaza` satırında boş duran `adres`e mağaza bağlantısını yaz; "yakında" yazısı "aç" olur.

## Kahve düğmesi

`"kahve": null` yerine: `"kahve": {"yazi": "Bana kahve ısmarla", "adres": "https://..."}`
