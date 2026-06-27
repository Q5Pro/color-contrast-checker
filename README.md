# 🎨 Renk Kontrastı Kontrolcüsü

İki rengin WCAG erişilebilirlik kontrast oranını hesaplayan, tek
dosyalık tarayıcı aracı. Web sitenizin metin/arka plan renk
kombinasyonlarının erişilebilirlik standartlarını karşılayıp
karşılamadığını kontrol edin.

## Özellikler

- 🎯 Resmi **WCAG 2.1 formülü** ile kesin kontrast oranı hesaplama
- 🎨 Renk seçici (color picker) veya hex kod girişi
- 👁️ Canlı önizleme (gerçek metin/arka plan kombinasyonunu gösterir)
- ✅ WCAG AA ve AAA standartlarına (normal ve büyük metin için) karşı
  otomatik geçti/geçmedi kontrolü
- ⇄ Tek tıkla renkleri değiştirme

## Kullanım

Kurulum gerekmez:

```bash
open index.html        # macOS
xdg-open index.html     # Linux
```

İki rengi (metin ve arka plan) seçin veya hex kodlarını girin. Kontrast
oranı ve WCAG standartlarına uygunluk anında hesaplanır.

## WCAG standartları

| Standart | Normal metin | Büyük metin (18pt+/14pt+ kalın) |
|---|---|---|
| **AA** (minimum) | 4.5:1 | 3.0:1 |
| **AAA** (geliştirilmiş) | 7.0:1 | 4.5:1 |

## Doğruluk doğrulaması

Formül, WCAG'ın kendi referans değerleriyle test edilmiştir:
- **Siyah-Beyaz**: tam olarak **21.00:1** (maksimum olası kontrast)
- **Aynı renk**: tam olarak **1.00:1** (hiç kontrast yok)
- **#767676 / Beyaz**: **4.54:1** (WCAG dokümantasyonunda yaygın
  referans verilen bir değer)

## Lisans

MIT


---

> Made in [discord.gg/codeshare](https://discord.gg/codeshare) · [astra-dev.com.tr](https://astra-dev.com.tr)
