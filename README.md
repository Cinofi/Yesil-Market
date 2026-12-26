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

## Sunucu ve Yayına Alma Özeti (`/opt/yesil-market`)
Proje, Netcup sunucusu üzerinde **Docker Compose** ile diğer servislerden ayrı ve güvenli şekilde yayına alınmıştır:

- **Web Sunucusu (PHP 8.3 & Apache):** Siteyi çalıştıran ana bölümdür. Yalnızca çalışması gereken PHP, CSS ve görsel dosyaları siteye açılır; `.sql`, `.md` ve şifre içeren `.env` dosyaları dışarıya tamamen kapalıdır.
- **Veritabanı (MariaDB 11):** İnternete doğrudan açık değildir, sadece web sitesi arka plandan güvenli şekilde erişir. İlk kurulumda tablolar ve 15 ürün otomatik olarak yüklenir.
- **Otomatik HTTPS (Traefik v3):** Gelen istekleri güvenli şekilde siteye yönlendirir ve Let's Encrypt ile ücretsiz SSL sertifikası sağlar.
- **DNS ve Koruma (Cloudflare):** `yesilmarket.xdeapp.com` adresi Cloudflare üzerinden yönlendirilir; sunucunun gerçek IP adresi gizlenir ve bağlantı uçtan uca şifrelenir (**Full strict**).
- **Ek Güvenlik Önlemleri:**
  - Klasör içeriğinin dışarıdan listelenmesi kapalıdır.
  - Kullanıcıların/yöneticinin görsel yüklediği `yuklemeler/` klasöründe kod (PHP) çalıştırılması engellenmiştir.
  - Şifreler ve veritabanı ayarları GitHub'a gönderilmez, yalnızca sunucuda tutulur.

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
