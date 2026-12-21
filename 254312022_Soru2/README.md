# 254312022_Soru2 — Tespit ve örnek segmentasyonu (2A–2D)

Sorumlular: İlkin Urcan (2A YOLO11n, 2B Faster R-CNN, D-RISE, dayanıklılık, sentetik) · Aslıhan Semiz Varlı (2C YOLO+SAM 2.1, 2D Mask R-CNN, X1–X5)

## Çalıştırma
Kod tek bir ortak defterdedir: depo kökündeki [`main.ipynb`](../main.ipynb). Colab'da açın, GPU seçin ve hücreleri sırayla çalıştırın. Drive izni yalnız başta bir kez istenir. Veri arşivleri defter tarafından resmî kaynaklardan indirilir; depoya konmamıştır.

Paketler: bu klasördeki `requirements.txt` (kökteki ile aynı). Tohumlar: 42, 123, 2026. Test verisi yalnız kilit dosyası yazıldıktan sonra açılır (`../kilitler/`).

Defterdeki bölümler: **Bölüm 2** (ilk 2A çalıştırması) ve **Bölüm 6–7** (dört modelin ortak ölçümle tam çalışması). Donanım: A100. Ek bölümlerin süresi yaklaşık 2,5 saattir.

Not: İlk çalıştırmadaki 2A kutu mAP50-95 değeri 0,730, Ultralytics'in kendi doğrulama koduyla ölçülmüştür. Raporda dört model aynı kodla (torchmetrics) ölçüldüğü için 2A değeri 0,703'tür.

## Klasörler
| Yol | İçerik |
|---|---|
| `Rapor.pdf` | Raporun Soru 2 bölümü (tam rapor: `../Rapor.pdf`) |
| `config/` | Tespit ve segmentasyon ayarları, test planları, YOLO veri dosyaları |
| `results/` | Tam çalışmanın sonuçları: test koşuları, tohum kararlılığı, eşik taraması, D-RISE, X1–X5, sentetik sahneler, dayanıklılık, maliyet, test tahminleri |
| `results/ilk_calistirma_2A/` | Bölüm 2'deki ilk YOLO11n çalıştırması |
| `figures/` | Rapordaki şekiller |
| `models/` | Ağırlık bağlantıları |

Drive'da kalan büyük dosyalar: `tahmin_test_2A_seed2026.json` ve `tahmin_test_2C_seed*.json` (her biri 10 MB'tan büyük; aynı değerler `test_*_kosu.csv` içinde özetlenmiştir), `drise_haritalari_tespit.npz` ve `sentetik_sahneler.npz` (görüntü verisi içerdiği için açık depoya konmadı). Hepsi Drive'da `YSA_Final_Projesi/Soru2_tam/results/` altındadır.
