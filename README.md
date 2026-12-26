# Yeşil Market — Mahalle Manavı Online Sipariş Sistemi

**Takım Leylak** · İnternet Programcılığı I (2026-2027 Güz)  
**Canlı Yayın:** `https://yesilmarket.xdeapp.com`

Mahalle manavı Ramazan Bey'in müşterilerinin (özellikle aileler ve yaşlılar) ürünlerin kilo fiyatlarını net görerek sepete ekleyip eve sipariş vermesini sağlayan PHP + MariaDB/MySQL tabanlı web uygulaması.

## Müşteri İstekleri ve Karşılıkları
- **Kilo fiyatıyla listeleme:** 15 ürün `TL/kg` fiyatıyla listelenir; arama, kategori filtresi (`Sebze`, `Meyve`, `Yeşillik`), sıralama ve 6'şarlı sayfalama bulunur.
- **Online sipariş ve sepet (`$_SESSION`):** Sepet oturumda tutulur; müşteri siparişi onayladığında veritabanına kaydedilir.
- **Teslimat ücreti kuralı:** **500 TL altı** siparişlere **50 TL** teslimat ücreti eklenir; **500 TL ve üzeri** ücretsizdir.
  - *Örnek kontrol:* 2 kg Domates (90 TL) + 1 kg Elma (60 TL) = 150 TL + 50 TL teslimat = **200 TL**
- **Büyük puntolu arayüz:** Hedef kitle için varsayılan `22px` büyük yazı kullanılır; isteyen kullanıcı tek tıkla `A- Yazıyı Küçült` (`17px`) moduna geçebilir.
- **Yönetim (Manav Paneli):** Sadece `yonetici` rolündeki hesaba açılır; sipariş durumu güncelleme, ürün ekleme/düzenleme/silme ve görsel yükleme işlemleri yapılır.

## Ekran Görüntüsü
![Yeşil Market Ana Sayfa](ekran-goruntuleri/anasayfa.png)

## Proje Klasör Yapısı (Neyi Nereye Koyduk?)
```text
Yesil-Market/
├── index.php               # Ürün listeleme, arama, kategori filtresi, sayfalama
├── sepet.php               # Oturum tabanlı sepet, 500 TL / 50 TL teslimat hesabı, sipariş
├── giris-kayit.php         # Üye girişi ve kayıt (password_hash / password_verify)
├── yonetim.php             # Manav Paneli (yalnızca yonetici rolü erişir)
├── fonksiyonlar.php        # Ortak yardımcılar, CSRF ve XSS (htmlspecialchars) koruması
├── ayarlar.ornek.php       # Şifresiz örnek veritabanı bağlantı ayarları
├── stil.css                # Yaşlı dostu büyük puntolu arayüz stilleri
├── veritabani.sql          # Tablo şemaları (kullanicilar, urunler, siparisler vb.)
├── img/                    # 15 ürün fotoğrafı
├── icerik/
│   ├── urunler.sql         # Başlangıç 15 ürün verisi
│   ├── metinler.md         # Ürün ve arayüz metinleri
│   └── gorsel-kaynaklari.md
├── ekran-goruntuleri/
│   └── anasayfa.png        # Proje ekran görüntüsü
├── .gitignore              # Gizli dosyaları (ayarlar.php, .env, yuklemeler/) hariç tutar
└── README.md               # Proje dokümantasyonu
```

## Sunucu ve Yayına Alma Mimarisi (`/opt/yesil-market`)
Proje, Netcup VPS üzerinde **Docker Compose** ile izole edilerek yayınlanmıştır. GitHub reposu sunucuya klonlandıktan sonra yayına özel dosyalar yalnızca sunucuda tutulur (`.env` ve `ayarlar.php` Git'e gönderilmez):

- **`web` (`php:8.3-apache`):** `Dockerfile` ile `pdo_mysql`, `rewrite` ve `headers` modülleri etkinleştirilmiştir. Konteyner içine yalnızca çalışması gereken PHP/CSS/görsel dosyaları **salt okunur (`:ro`)** bağlanır; `.sql`, `.md` ve `.env` dosyaları web dizinine hiç alınmaz.
- **`db` (`mariadb:11`):** Dışarıya port açılmamıştır (yalnızca Docker iç ağı `yesil_net` üzerinden `web` erişir). İlk açılışta `veritabani.sql` ve `icerik/urunler.sql` otomatik içe aktarılır.
- **Reverse Proxy & HTTPS (`Traefik v3`):** `web` konteyneri `runtipi_tipi_main_network` ağına bağlanır ve Let's Encrypt (`myresolver`) ile otomatik SSL sertifikası alır. HTTP istekleri HTTPS'e yönlendirilir.
- **DNS & Koruma (`Cloudflare`):** `yesilmarket.xdeapp.com` A kaydı sunucuya yönlendirilmiştir; SSL/TLS modu **Full (strict)** ve Proxy (**turuncu bulut**) aktiftir.
- **Ek Güvenlik:**
  - Ana dizin `.htaccess`: Dizin listeleme kapalı, güvenlik başlıkları (`nosniff`, `SAMEORIGIN`, `Referrer-Policy`) aktif.
  - `yuklemeler/.htaccess`: Yüklenen görsel klasöründe PHP çalıştırma (`php_flag engine off`) engellidir.
  - Konteyner bellek sınırları: `web` 256 MB, `db` 512 MB.

## Kurulum (Yerel / Geliştirme)
1. `ayarlar.ornek.php` dosyasını `ayarlar.php` olarak kopyalayıp veritabanı bilgilerini girin.
2. MySQL/MariaDB üzerinde önce `veritabani.sql`, ardından `icerik/urunler.sql` dosyasını içe aktarın.
3. Yeni ürün görseli yüklemek için `yuklemeler/` klasörüne web sunucusunun yazma izni olduğundan emin olun.
4. Yönetici paneli için siteden normal bir hesap açıp veritabanında `kullanicilar.rol` sütununu `'yonetici'` yapın.

## Ekip ve Görev Dağılımı
- **Sinan Timur** — Proje Yönetimi, Birleştirme ve Yayına Alma (Docker, Traefik, Cloudflare, GitHub)
- **Arda Kaçmaz** — Arayüz ve Tasarım (`stil.css`, HTML/JS şablonları)
- **Cemre Dağlı** — Backend ve Veritabanı (PHP, MySQL)
- **Dilara Bakır** — İçerik ve Görseller (`img/`, `icerik/`)
