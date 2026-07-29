# Hayri Onur Yalısı — Dijital Kültürel Miras Arşivi

Kuzguncuk Mahallesi, Çınar Caddesi (Üsküdar / İstanbul) adresinde bulunan tarihî
**Hayri Onur Yalısı** üzerine hazırlanmış statik web sitesi.

**Yayın adresi:** <https://hayrionur.github.io/>

## Yapı

Derleme aracı, bağımlılık ve harici istek yoktur. Saf HTML + CSS.

```
.
├── index.html              Ana sayfa
├── yali/                   Yalı ve mimarisi
├── tarih/                  Kuzguncuk, Boğaziçi yalı kültürü, kronoloji
├── onur-ailesi/            Hayri Onur, Onur Ailesi, Füsun Onur
├── galeri/                 Görsel arşiv
├── koruma/                 Koruma ilkeleri, dijital arşiv, kaynakça
├── 404.html
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/style.css
    └── img/
```

## SEO

- Her sayfada benzersiz `title`, `meta description` ve `canonical`
- Open Graph + Twitter Card etiketleri
- Schema.org JSON-LD: `WebSite`, `LandmarksOrHistoricalBuildings`, `BreadcrumbList`,
  `ImageGallery`
- `robots.txt` ve `sitemap.xml` kök dizinde
- Uzantısız, Türkçe ve anlamlı URL yapısı (`/onur-ailesi/`)
- Harici font/script isteği yok; görseller WebP, `width`/`height` ve `loading`
  öznitelikleriyle sunuluyor (CLS önlenir)
- `lang="tr"`, atlama bağlantısı, açıklayıcı `alt` metinleri ve görünür odak halkası

## Yerelde çalıştırma

Kök dizinde basit bir statik sunucu yeterlidir:

```bash
python -m http.server 8000
```

Ardından <http://localhost:8000> adresini açın.

> Dosyaları doğrudan `file://` ile açarsanız kök dizin tabanlı bağlantılar (`/yali/`)
> çalışmaz; bir sunucu üzerinden görüntüleyin.

## Yayınlama

GitHub Pages, `main` dalının kök dizininden yayımlanacak şekilde ayarlanır:
**Settings → Pages → Source: Deploy from a branch → main / (root)**

## İçerik notu

Tarihsel olarak doğrulanabilen bilgiler esas alınmış, doğrulanamayan ayrıntılar kesin
bilgi gibi sunulmamıştır. İlgili bölümlerde kaynak notları yer alır. Arşiv belgeleri ve
aile koleksiyonları elde edildikçe bölümler birincil kaynaklara dayalı olarak
genişletilecektir.

Yapı özel mülkiyettedir ve ziyarete açık değildir.
