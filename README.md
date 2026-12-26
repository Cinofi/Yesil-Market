# Yeşil Market — Mahalle Manavı Online Sipariş Sistemi

**Takım Leylak** · İnternet Programcılığı I (2026-2027 Güz)

Mahalle manavı Ramazan Bey'in müşterilerinin (özellikle aileler ve yaşlılar) kilo fiyatlarını net görerek sepete ürün ekleyip eve sipariş vermesini sağlayan PHP + MySQL tabanlı web uygulaması.

## Özellikler
- Varsayılan büyük puntolu (`22px`) yaşlı dostu arayüz ve tek tıkla **`A- Yazıyı Küçült`** (`17px`) modu
- Ürün arama, kategori filtresi (`Sebze`, `Meyve`, `Yeşillik`), sıralama ve sayfalama (6'şarlı)
- Oturum (`$_SESSION`) tabanlı sepet ve **500 TL altı 50 TL teslimat ücreti / 500 TL ve üzeri ücretsiz teslimat** hesabı
- Kayıt/giriş sistemi (`password_hash` / `password_verify`), CSRF koruması ve XSS kaçışı (`htmlspecialchars`)
- Yalnızca yönetici hesabına açılan **Manav Paneli** (sipariş durumu güncelleme, ürün ekleme/güncelleme/silme, fotoğraf yükleme)

## Ekran Görüntüsü
![Yeşil Market Ana Sayfa](ekran-goruntuleri/anasayfa.png)

## Ekip ve Görev Dağılımı
- **Sinan Timur** — Proje Yönetimi, Birleştirme ve Yayına Alma
- **Arda Kaçmaz** — Arayüz ve Tasarım (`stil.css`, HTML/JS şablonları)
- **Cemre Dağlı** — Backend ve Veritabanı (PHP, MySQL)
- **Dilara Bakır** — İçerik ve Görseller (`img/`, `icerik/`)

## Kurulum
1. `ayarlar.ornek.php` dosyasını `ayarlar.php` olarak kopyalayıp veritabanı bilgilerini girin.
2. phpMyAdmin veya MySQL üzerinden önce `veritabani.sql`, ardından `icerik/urunler.sql` dosyasını içe aktarın.
3. Yeni ürün görseli yüklemek için `yuklemeler/` klasörüne web sunucusunun yazma izni olduğundan emin olun.
4. Yönetici paneli için siteden normal bir hesap açıp veritabanında `kullanicilar.rol` sütununu `'yonetici'` yapın.
