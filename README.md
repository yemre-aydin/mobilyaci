# Mobilyacı — web sitesi

Statik tanıtım sitesi: tek sayfalık, derlemesiz (build adımı yok). Ana sayfa,
ürün kategorilerini eğimli bir 3B halka üzerinde döndüren bir arşiv görünümüdür;
yanında aynı içeriği düz listeleyen bir ızgara görünümü bulunur.

> **Durum: taslak.** İçerikteki köşeli parantezli (`[...]`) her metin ve adı
> `ph-` ile başlayan her görsel yer tutucudur. Site, müşteri onayına kadar arama
> motorlarına kapalıdır (`robots.txt` + `index.html` içindeki `noindex`).

## Yerelde çalıştırma

Dosyaları doğrudan açmak yerine bir sunucu üzerinden açın — içerik dosyası
(`projects.json`) `fetch` ile okunuyor, `file://` altında tarayıcı buna izin
vermez.

```bash
python -m http.server 5179
# http://localhost:5179
```

## Dosyalar

| Dosya | Ne işe yarar |
| --- | --- |
| `index.html` | Sayfa iskeleti, meta etiketleri, menü |
| `styles.css` | Tüm görsel dil: palet, tipografi, halka ve ızgara düzeni |
| `script.js` | Halkanın motoru: geometri, kaydırma/parmakla döndürme, dil değişimi |
| `projects.json` | **İçeriğin tamamı**: kategoriler, ürün adları, görsel adları |
| `detail.css` / `detail.js` | Ürün detay sayfalarının stili ve davranışı. Sayfaların kendisi (`proje/<slug>.html`) henüz üretilmedi; ürün listesi kesinleşince `projects.json`'dan üretilecek. Bu yüzden şu an kartlar detaya bağlanmıyor. |
| `kvkk.html` | KVKK aydınlatma metni (taslak) |
| `public/` | Büyük boy görseller · `public/thumb/` halka kartlarının küçük kopyaları |

Tek uzak bağımlılık GSAP 3.12.5 + ScrollTrigger'dır (cdnjs). Görseller yereldir,
web fontu yoktur, paket yöneticisi gerekmez.

## İçerik nasıl değiştirilir

Kategori, ürün adı ve görsel eklemek/çıkarmak için yalnızca `projects.json`
düzenlenir; koda dokunmak gerekmez.

```json
{
  "categories": [{ "id": "koltuk", "label": { "tr": "Koltuk Takımları", "en": "Sofa Sets" } }],
  "projects": [
    {
      "category": "koltuk",
      "title": { "tr": "Köşe Koltuk", "en": "Corner Sofa" },
      "images": ["kose-koltuk-01.webp", "kose-koltuk-02.webp"]
    }
  ]
}
```

- `category`, `categories` listesindeki bir `id` ile birebir eşleşmeli.
- `images` listesinin **ilk** öğesi kapak görselidir; halka ve ızgara onu gösterir.
- Her görselin hem `public/` hem `public/thumb/` altında aynı adla durması
  gerekir. Küçük kopya yoksa kart büyük görsele düşer, ama sayfa ağırlaşır.
- Halka her zaman 136 karttan oluşur; kartlar kategorilere ürün sayılarıyla
  orantılı paylaştırılır. Yani az sayıda ürünle de halka dolu görünür.

## Davranış

- **Masaüstü (>768px):** sayfa kaydırması halkayı döndürür, imlecin altındaki
  kart dışa doğru çekilir, halkanın ortasında marka yazısı durur ve kart
  üzerine gelindiğinde ürün önizlemesine geçer.
- **Telefon (≤768px):** aynı halka sağ alttan giren kırpılmış bir yay olur;
  parmakla sürüklenir, odak açısına en yakın kart seçili sayılır ve üstteki
  önizleme güncellenir.
- **Izgara görünümü:** sağ üstteki düğmeyle açılır. Hareket azaltma tercihi
  (`prefers-reduced-motion`) açık olan ziyaretçi siteye doğrudan bu görünümle
  girer.

## Yayına almadan önce

- [ ] `[...]` yer tutucu metinlerin tamamı doldurulacak (marka adı, şehir,
      tanıtım cümlesi, meta açıklamaları)
- [ ] `ph-*` görseller gerçek ürün fotoğraflarıyla değiştirilecek, `public/thumb/`
      kopyaları üretilecek
- [ ] Logo (vektör) yerleştirilecek; `favicon.svg`, `public/og.jpg`,
      `public/apple-touch-icon.png` logodan yeniden üretilecek
- [ ] `index.html` içindeki `noindex` meta etiketleri ve `robots.txt` içindeki
      `Disallow: /` kaldırılacak
- [ ] `sitemap.xml`, `canonical` ve `og:url` gerçek alan adıyla güncellenecek
- [ ] `kvkk.html` işletme bilgileriyle tamamlanacak ve hukuki kontrolden geçecek
- [ ] İletişim/teklif formu ve gideceği yer kurulacak
- [ ] Analitik kurulacaksa ölçüm kimlikleri eklenecek
- [ ] 360px genişlikte mobil taşma kontrolü yapılacak

## Lisans / kullanım

Bu depodaki kod ve tasarım, bu site için hazırlanmıştır. Ürün fotoğrafları ve
marka varlıkları işletmeye aittir.
