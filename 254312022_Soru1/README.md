# 254312022_Soru1 — CNN nasıl öğreniyor? (ResNet-18, Oxford-IIIT Pet)

Sorumlular: Süleyman Balsak (veri, EDA, eğitim, test kilidi) · Seda Erten (temsil, Grad-CAM, kapatma, bozulma, maliyet)

## Çalıştırma
Kod tek bir ortak defterdedir: depo kökündeki [`main.ipynb`](../main.ipynb). Colab'da açın, GPU seçin ve hücreleri sırayla çalıştırın. Drive izni yalnız başta bir kez istenir. Veri arşivleri defter tarafından resmî kaynaklardan indirilir; depoya konmamıştır.

Paketler: bu klasördeki `requirements.txt` (kökteki ile aynı). Tohumlar: 42, 123, 2026. Test verisi yalnız kilit dosyası yazıldıktan sonra açılır (`../kilitler/`).

Defterdeki bölümler: **Bölüm 1** (1A/1B/1C/1D eğitimi, test, Grad-CAM, PCA/t-SNE, bozulma) ve **Bölüm 5** (kosinüs matrisi, 28×28 kapatma haritası, doğru/yanlış örnekler, bellek ölçümü). Donanım: Bölüm 1 L4, Bölüm 5 A100.

## Klasörler
| Yol | İçerik |
|---|---|
| `Rapor.pdf` | Raporun Soru 1 bölümü (tam rapor: `../Rapor.pdf`) |
| `config/` | Her koşunun ayarları (`kosu_<deney>_seed<tohum>.json`) |
| `results/` | Test tahminleri (görüntü kimliği, deney, tohum, gerçek sınıf, 8 sınıf olasılığı: `tahminler_test.csv`), model özeti (`soru1_model_ozeti.csv`), 512 boyutlu test temsilleri (`soru1_temsil_512_test.npz`), doğrulama, bozulma, maliyet, kosinüs, kapatma ve doğru/yanlış örnek tabloları (CSV/JSON/NPZ) |
| `figures/` | Rapordaki şekiller |
| `models/` | Ağırlık bağlantısı |
