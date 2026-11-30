# Modül 3: QR Kod Tuzağı (Quishing)

> **İGÜ Genç Yazılımcılar Kulübü • ÜNİDES Projesi** — “Güvenli Dijital Gelecek: Gençler İçin Siber Güvenlik ve Yapay Zekâ Okuryazarlığı Atölyesi” 2. hafta uygulamalı atölye (8–12 Şubat 2027) için eğitim simülasyonu.

⚠️ **Bu bir eğitim simülasyonudur.** Hiçbir gerçek kurumu taklit etmez, hiçbir veri toplamaz veya kaydetmez.

| | |
|---|---|
| **Tür** | Fiziksel + Dijital Hibrit |
| **Süre** | 5–7 dakika |
| **Zorluk** | Orta |
| **Hedeflenen kazanım** | Kamuya açık alanlardaki yapıştırma/sahte QR kodların tehlikeleri ve yönlendirilen alan adını açmadan kontrol etme alışkanlığı. |
| **Sorumlu** | _(doldurulacak)_ |
| **Son teslim** | 15 Ocak 2027 |

Detaylı görev tanımı: [docs/gorev-tanimi.pdf](docs/gorev-tanimi.pdf)

## Amaç
Katılımcının QR kodun da bir link olduğunu, okutmadan ve açmadan önce hedef adresi kontrol etmesi gerektiğini kavraması hedeflenir.

Ana mesaj: “QR kod, üzerine etiket yapıştırılabilen bir linktir. Açmadan önce adrese bak; gereksiz izin isteyen sayfayı kapat.”

## Kullanıcı akışı (3 adım)
1. **Senaryo Ekranı:** Katılımcı kendi telefonuyla iki QR kodu okutur. Modülün ilk ekranı, telefon kamerasının gösterdiği “adres önizlemesini” simüle eder (ör. kampus-wifi-free.net) ve “Bu sayfayı açmalı mısın?” diye sorar.
2. **Karar / Etkileşim:** Sayfa açılırsa, tarayıcı izin penceresine benzeyen sahte izin istekleri (konum, rehber) ve giriş formu gelir. Kullanıcı “İzin ver / Reddet / Sayfayı kapat” seçimlerini yapar.
3. **Anında Geri Bildirim:** Afişteki fiziksel ipuçları (yapıştırma etiket, yazım hatası), adres önizlemesi ve gereksiz izinler kırmızı/yeşil işaretlerle açıklanır.

## Tuzak noktaları
| Tuzak | Nasıl fark edilir? |
|---|---|
| Üstüne yapıştırılmış QR etiketi | Orijinal afişin üzerine sonradan yapıştırılmış QR kod, saldırganın yerleştirdiği kod olabilir. Kenarları, kabarıklık ve farklı baskı kalitesi kontrol edilmeli. |
| Adres önizlemesi | Telefon kamerası QR’ı okutunca adresi önizleme olarak gösterir. Bu adres kurumun resmi alan adı değilse açılmamalı. |
| Gereksiz izin istekleri | Wi-Fi bağlantısı veya yoklama için konum ya da rehber erişimi gerekmez. Konuyla ilgisiz izin isteği tehlike işaretidir. |
| Hesap girişi istemesi | Ücretsiz Wi-Fi için kurum şifresi isteyen sayfa kimlik avı yapıyor olabilir. |
| Resmi iletişim bilgisi yokluğu | Afişte kurum logosu, birim adı veya resmi iletişim bilgisi olmaması şüphe nedenidir. |

## Teknoloji
- **HTML + CSS + JavaScript**

## Klasör yapısı
```
index.html
css/style.css
js/script.js
assets/        → görseller, ses dosyaları, logolar
docs/          → görev tanımı PDF
```

## KVKK kuralları (zorunlu)
- ❌ Hiçbir veri bir yere gönderilmez veya kaydedilmez (isim, numara, e-posta, şifre, IP…).
- ❌ Harici bağlantı yok: analitik, Google Fonts, CDN.
- ❌ Gerçek kurum/banka/marka logosu veya tasarımı kopyalanmaz; kurgusal isimler kullanılır.
- ❌ Gerçek tarayıcı izinleri (konum, kamera, rehber) istenmez.
- ✅ Her ekranın altında: “Bu ekran İGÜ Genç Yazılımcılar Kulübü ÜNİDES Projesi kapsamında eğitim simülasyonu amacıyla hazırlanmıştır. Hiçbir veriniz kaydedilmemektedir.”
- ✅ Teslimden önce DevTools → **Network** sekmesinde dışarı giden istek olmadığı kontrol edilir.

## Kontrol noktaları
| Tarih | Beklenen |
|---|---|
| 7 Aralık 2026 | Geliştirmeye başlama |
| 18 Aralık 2026 | 1. kontrol: 3 adımlı akış çalışıyor |
| 8 Ocak 2027 | 2. kontrol: içerik ve tasarım tamam |
| 15 Ocak 2027 | Son teslim + KVKK denetimi |
| 29 Ocak 2027 | 100 telefonla saha testi |

## Teslim kriterleri
- [ ] 3 adımlı akış uçtan uca çalışıyor
- [ ] Tüm tuzak noktaları geri bildirim ekranında doğru gösteriliyor
- [ ] Android + iOS telefonda ve 1 dizüstünde test edildi
- [ ] Network sekmesinde dışarı giden istek yok (ekran görüntüsü)
- [ ] KVKK alt bilgisi tüm ekranlarda görünüyor
