# GitHub Pages yükleme paketi (Tiles Match – Block Puzzle)

Bu klasördeki dosyalar GitHub deponuza yüklenecek hazır sitedir:

```
<depo kökü>/
├── app-ads.txt              ← (opsiyonel) AdMob app-ads.txt — kök alan adında yayınlanmalı
└── oyun/                    ← site klasörü ("oyun" dizini)
    ├── index.html           ← Hakkında / oyun tanıtım sayfası (İngilizce) + indirme & gizlilik bağlantıları
    ├── privacy.html         ← Gizlilik Politikası (İngilizce — birincil)
    ├── gizlilik-politikasi.html ← Gizlilik Politikası (Türkçe)
    └── gorseller/           ← ikon, feature graphic, 3 ekran görüntüsü
```

- E-posta: **hesabilisim@gmail.com** (gizlilik sayfaları ve iletişim bağlantıları bu adrese ayarlandı).
- Dil: Sayfa ve gizlilik politikası **İngilizce birincil** (global yayın); Türkçe sürüm ikincil bağlantı olarak durur.
- GitHub Pages açıldıktan sonra adresler:
  - Oyun sayfası: `https://<kullaniciadi>.github.io/<depo>/oyun/`
  - Gizlilik Politikası (Play Console'a yazılacak URL): `https://<kullaniciadi>.github.io/<depo>/oyun/privacy.html`
  - Türkçe: `https://<kullaniciadi>.github.io/<depo>/oyun/gizlilik-politikasi.html`
- Play Console → Store listing → **Privacy policy URL** alanına İngilizce `privacy.html` adresini yaz.
- `app-ads.txt`: `github.io` alt dizinlerinde app-ads.txt kök alan adında aranır; bu yüzden app-ads.txt'yi
  `https://<kullaniciadi>.github.io/app-ads.txt` (kullanıcı sitesi deposu `<kullaniciadi>.github.io`) veya kendi alan adınızın
  kökünde yayınlamanız gerekir. Play mağaza kaydındaki "Website" alanı ile aynı alan adını kullanın.
