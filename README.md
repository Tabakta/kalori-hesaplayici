# Tabakta besin kalori hesaplayıcı

Sitene ekleyebileceğin ücretsiz bir besin kalori hesaplayıcı. Ziyaretçin besini seçer, gramını yazar; kalori,
protein, karbonhidrat ve yağı hemen görür. Birkaç besini öğüne ekleyip toplamı da görebilir.

- 1728 besin, 100 gram değerleriyle. Değerler açık kaynaklardan gelir (aşağıda).
- Kendi kutusunda (iframe) çalışır. Sitene çerez, takip kodu ya da reklam eklemez.
- Canlı örnek: https://tabakta.app/besin-kalori-hesaplama

## Sitene ekle

Bu kodu sayfanın gövdesine (`<body>` içine) yapıştır:

```html
<iframe src="https://tabakta.app/gomulu/kalori" title="Besin kalori hesaplayıcı" width="100%" height="560" loading="lazy" frameborder="0"></iframe>
<p><a href="https://tabakta.app/besin-kalori-hesaplama">Besin kalori hesaplayıcı</a> · Tabakta</p>
```

Altındaki link hesaplayıcının kaynağını gösterir; lütfen silme.

### Siteni yapay zekâyla mı yapıyorsun?

Yapay zekâ aracına (ChatGPT, Claude, Lovable, Wix, WordPress yardımcısı…) şunu yaz:

> Sayfama tabakta.app'in besin kalori hesaplayıcısını ekle. Aşağıdaki kodu değiştirmeden, sayfanın gövdesine koy.
> Altındaki linki silme.

Sonra yukarıdaki kodu ver.

### Boyut

- Genişlik: `width="100%"`, kutu en çok 520 piksele kadar güzel görünür. Dar bir sütun için `width="360"` yazabilirsin.
- Yükseklik: `height="560"` öğün listesine yer bırakır. Daha kısa bir kutu için `height="420"` yaz.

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

A free, embeddable food calorie calculator in Turkish. Paste the iframe code above into your page. It sets no
cookies and runs no trackers. The food data (`data/besinler.json`, live at https://tabakta.app/data/besinler.json) comes from open databases;
credit them as listed above. Code: MIT licence.

---

[Tabakta](https://tabakta.app) bir kalori takip uygulamasıdır: tabağının fotoğrafını çekersin, kalorisini tahmin eder.
