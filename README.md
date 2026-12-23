# Tabakta: sitene ekleyebileceğin beslenme araçları

Dört ücretsiz Türkçe araç:

- [Besin kalori hesaplama](https://tabakta.app/besin-kalori-hesaplama): Besini seç, gramını yaz; kalori, protein, karbonhidrat ve yağı gör. Öğün toplamı da var.
- [Vücut ölçüleri hesaplama](https://tabakta.app/vucut-olculeri-hesaplama): Beden kitle indeksi, bel-boy oranı, bel-kalça oranı ve vücut yağ oranı tek yerde.
- [Protein ve makro hesaplama](https://tabakta.app/protein-makro-hesaplama): Kilona göre günlük protein ve kendi kalori sayına göre makro dağılımı, gram olarak.
- [Su ihtiyacı hesaplama](https://tabakta.app/su-ihtiyaci-hesaplama): Günde ne kadar su içmeli? Litre ve bardak olarak.

Hepsinin kodu tek sayfada: https://tabakta.app/araclar

## Besin kalori hesaplayıcı

Ziyaretçin besini seçer, gramını yazar; kalori,
protein, karbonhidrat ve yağı hemen görür. Birkaç besini öğüne ekleyip toplamı da görebilir.

- 1728 besin, 100 gram değerleriyle. Değerler açık kaynaklardan gelir (aşağıda).
- Kendi kutusunda çalışır. Küçük bir script sayfanda çalışır; yalnızca Tabakta linkini denetler ve aracın kutusunu ekler.
  Sitene çerez, takip kodu ya da reklam eklemez.
- Canlı örnek: https://tabakta.app/besin-kalori-hesaplama

## Sitene ekle

Bu kodu sayfanın gövdesine (`<body>` içine) yapıştır:

```html
<div class="tabakta-arac" data-arac="kalori">
  <p><a href="https://tabakta.app/besin-kalori-hesaplama">Tabakta</a> besin kalori hesaplayıcısı</p>
</div>
<script src="https://tabakta.app/gomulu/tabakta.js" async></script>
```

Tek şart, kodun içindeki Tabakta linkidir: ziyaretçinin görebileceği şekilde kalsın. Link silinir ya da gizlenirse araç
açılmaz. Linke istersen `rel="nofollow"` ekleyebilirsin.

Diğer araçların kodları:

Vücut ölçüleri hesaplama:

```html
<div class="tabakta-arac" data-arac="vucut">
  <p><a href="https://tabakta.app/vucut-olculeri-hesaplama">Tabakta</a> vücut ölçüleri hesaplayıcısı</p>
</div>
<script src="https://tabakta.app/gomulu/tabakta.js" async></script>
```

Protein ve makro hesaplama:

```html
<div class="tabakta-arac" data-arac="protein">
  <p><a href="https://tabakta.app/protein-makro-hesaplama">Tabakta</a> protein ve makro hesaplayıcısı</p>
</div>
<script src="https://tabakta.app/gomulu/tabakta.js" async></script>
```

Su ihtiyacı hesaplama:

```html
<div class="tabakta-arac" data-arac="su">
  <p><a href="https://tabakta.app/su-ihtiyaci-hesaplama">Tabakta</a> su ihtiyacı hesaplayıcısı</p>
</div>
<script src="https://tabakta.app/gomulu/tabakta.js" async></script>
```

### Siteni yapay zekâyla mı yapıyorsun?

Yapay zekâ aracına (ChatGPT, Claude, Lovable, Wix, WordPress yardımcısı…) şunu yaz:

> Sayfama tabakta.app'in besin kalori hesaplayıcısını ekle. Aşağıdaki kodu değiştirmeden, sayfanın gövdesine koy. Tabakta linkini silme ve gizleme; link görünmezse hesaplayıcı açılmaz.

Sonra yukarıdaki kodu ver.

### Boyut

Araç, koyduğun sütunun genişliğini kullanır ve yüksekliğini kendisi ayarlar.
WordPress'te "Özel HTML" bloğunu kullan. Script eklemeye izin vermeyen sitelerde araç çalışmaz; oradan sayfaya link ver.

## Veri

`data/besinler.json` hesaplayıcının kullandığı verinin kopyasıdır. Güncel hâli her zaman şu adrestedir:
https://tabakta.app/data/besinler.json

Her besinde: `name`, `group`, `state` (çiğ, pişmiş…), 100 gramda `kcal`, `protein_g`, `carbs_g`, `fat_g`, kaynağın kendi
porsiyon ölçüleri (`portions`), kaynak veritabanı (`source`) ve varsa tabakta.app'teki sayfası (`url`).

Veriyi kendi projende de kullanabilirsin. Kaynakları belirt:

- ANSES-CIQUAL (https://ciqual.anses.fr): Licence Ouverte / Etalab
- UK CoFID (https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid): Open Government Licence v3
- USDA FoodData Central (https://fdc.nal.usda.gov): public domain
- USDA FoodData Central (https://fdc.nal.usda.gov): public domain

Değerler ortalamadır; tıbbi tavsiye yerine geçmez.

## English

Free, embeddable nutrition tools in Turkish: food calories, body measures, protein and macros, water. Paste a code above
into your page and keep its visible link to tabakta.app (nofollow is fine); without the link the tool stays closed. The
tools set no cookies and run no trackers. A small script runs in your page: it only checks for the Tabakta link and adds the
tool's frame. The food data (`data/besinler.json`, live at https://tabakta.app/data/besinler.json) comes from open databases;
credit them as listed above. Code: MIT licence.

---

[Tabakta](https://tabakta.app) bir kalori takip uygulamasıdır: tabağının fotoğrafını çekersin, kalorisini tahmin eder.
