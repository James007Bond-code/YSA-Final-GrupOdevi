# 254312022_Soru3 — Saatlik bisiklet talebi tahmini (Bike Sharing, 3A/3B/3C)

Sorumlu: Aslıhan Semiz Varlı

## Çalıştırma
Kod tek bir ortak defterdedir: depo kökündeki [`main.ipynb`](../main.ipynb). Colab'da açın, GPU seçin ve hücreleri sırayla çalıştırın. Drive izni yalnız başta bir kez istenir. Veri arşivleri defter tarafından resmî kaynaklardan indirilir; depoya konmamıştır.

Paketler: bu klasördeki `requirements.txt` (kökteki ile aynı). Tohumlar: 42, 123, 2026. Test verisi yalnız kilit dosyası yazıldıktan sonra açılır (`../kilitler/`).

Defterdeki bölümler: **Bölüm 3** (ilk çalıştırma) ve **Bölüm 8** (klasik, sinir ağı ve güncel modellerle tam çalışma: KAN, TabPFN v2, TabICL v2, Chronos-2; blok kapatma, IG, TreeSHAP, permütasyon, zamansal kararlılık). Donanım: A100.

## Klasörler
| Yol | İçerik |
|---|---|
| `Rapor.pdf` | Raporun Soru 3 bölümü (tam rapor: `../Rapor.pdf`) |
| `config/` | Ayarlar ve test planı |
| `results/` | Tam çalışmanın sonuçları: doğrulama, test koşuları, tohum kararlılığı, ortak hedef MAE, mevsimsel karşılaştırma, blok kapatma, IG, SHAP, permütasyon, sızıntı kontrolleri, en büyük 5 hata, maliyet, test tahminleri |
| `results/ilk_calistirma/` | Bölüm 3'teki ilk çalıştırma |
| `figures/` | Rapordaki şekiller |
| `models/` | Ağırlık bağlantıları |
