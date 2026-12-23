# Mobilyacı — web sitesi

Statik tanıtım sitesi: derlemesiz, üç dosya. Ana sayfa, 136 ince kartın kenarı
dönük biçimde eğik bir halka üzerinde dizildiği kapalı bir elips; sayfa
kaydırıldıkça halka dönüyor, telefonda aynı halka sağ alttan giren bir yay
olarak parmakla çevriliyor.

> **Durum: taslak.** İçerikteki köşeli parantezli (`[...]`) her metin ve adı
> `ph-` ile başlayan her görsel yer tutucudur. Site, müşteri onayına kadar arama
> motorlarına kapalıdır (`robots.txt` + `index.html` içindeki `noindex`).

## Yerelde çalıştırma

```bash
python -m http.server 5179
# http://localhost:5179
```

## Dosyalar

| Dosya | Ne işe yarar |
| --- | --- |
| `index.html` | Sayfa iskeleti, meta etiketleri, yükleme ekranı |
| `styles.css` | Palet, tipografi, kart ve halka geometrisinin CSS tarafı |
| `script.js` | Halkanın motoru: geometri, kaydırma/sürükleme, hover, açılış dönüşü. Üst kısmındaki `CATALOG` dizisi sitenin tüm içeriği. |
| `kvkk.html` | KVKK aydınlatma metni (taslak) |
| `public/` | Kategori görselleri |

Tek uzak bağımlılık GSAP 3.12.5 + ScrollTrigger (cdnjs). Görseller yerel, web
fontu yok, paket yöneticisi gerekmez.

## İçerik nasıl değiştirilir

`script.js` başındaki `CATALOG` dizisi düzenlenir; `IMAGES`, `PROJECTS` ve
`CATEGORIES` ondan türüyor.

```js
const CATALOG = [
  { slug:"koltuk", category:"Koltuk Takımları", title:"Köşe Koltuk" },
  …
];
```

- `slug`, görselin adını belirler: `public/ph-<slug>.webp`.
- `category`, halkanın çevresinde görünen ad.
- `title`, karta gelindiğinde ortada (telefonda üstte) görünen ürün adı.
- 15 girdi, 136 karta tekrarlanarak dağıtılır ve karıştırılır. Kartın fotoğrafı
  ile adı hep aynı girdiden gelir.

## Halkanın kuralları (değiştirmeyin)

Geometri `studio-3d-archive`'ın ilk hâlinden birebir alınmıştır. Aşağıdakiler
yük taşıyan değerlerdir; tahminle değiştirilirse halka yarım ay ya da spirale
döner:

- `PERSPECTIVE 1600`, `ITEM_COUNT 136`, `TILT 58`, `ROT_Y 86`, `RING_SCALE 0.88`
- Kartlarda `backface-visibility:hidden` **olmamalı** (yarısı kaybolur)
- Kart iki parçadır: `.item` yörüngeyi taşır (yalnızca `rotationZ` değişir),
  `.item-card` görünen yüzdür ve yalnızca hover/seçim hareketini yapar
- Kartlar tam 360°'ye dağılır; sonuç kapalı bir elips olmalıdır

## Yayına almadan önce

- [ ] `[...]` yer tutucu metinler doldurulacak (marka adı, şehir, tanıtım cümlesi)
- [ ] `ph-*` görseller gerçek ürün fotoğraflarıyla değiştirilecek
- [ ] Logo yerleştirilecek; `favicon.svg`, `public/og.jpg`,
      `public/apple-touch-icon.png` logodan üretilecek
- [ ] `noindex` meta etiketleri ve `robots.txt` içindeki `Disallow: /` kaldırılacak
- [ ] `sitemap.xml`, `canonical`, `og:url` gerçek alan adıyla güncellenecek
- [ ] `kvkk.html` işletme bilgileriyle tamamlanacak
- [ ] Teklif/ölçü formu, iletişim ve adres bölümü eklenecek
- [ ] Üstteki menü bağlantıları ve sol alttaki "Kategoriler" düğmesi ya
      bağlanacak ya kaldırılacak (şu an işlevsiz)
- [ ] Analitik kurulacaksa ölçüm kimlikleri eklenecek
