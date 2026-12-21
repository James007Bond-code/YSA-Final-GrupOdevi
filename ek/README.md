# Ek analiz defterleri (yönergenin eksik maddeleri)

Ana defter (`YSA_Final_Sifirdan_Hizli.ipynb`) çalıştıktan sonra çalıştırılır. Ana defterin ağırlıkları, bölünmesi ve
80 inceleme örneği kullanılır; ana defterin test sonuçları ilk sonuç olarak korunur, hiçbir eski dosyanın üzerine yazılmaz.

| Defter | Sorumlu | Ne yapar | Çıktı | Süre (L4, yaklaşık) |
|---|---|---|---|---|
| `Ek_Soru1.ipynb` | Seda | Kosinüs matrisi, 1B–1C farkı, 28×28 kapatma haritası, doğru/yanlış örnekler, GPU belleği | `Soru1/results` | 5 dk |
| `Ek_Soru2_tespit.ipynb` | İlkin | 2B Faster R-CNN (3 tohum), 2A/2B ortak ölçüm, kilit `Soru2_tespit`, test, D-RISE, dayanıklılık (AP50), sentetik sahneler, maliyet | `Soru2_tam` | 30–40 dk |
| `Ek_Soru2_segmentasyon.ipynb` | Aslıhan | 2D Mask R-CNN (3 tohum), 2C YOLO + SAM 2.1, maske ölçümleri, X1–X5, D-RISE ortak eşleşme, birleşik Soru 2 tablosu | `Soru2_tam` | 35–45 dk |
| `Ek_Soru3.ipynb` | Aslıhan / Süleyman | TabPFN v2, TabICL v2, Chronos-2, özellik deneyleri, blok kapatma, IG, TreeSHAP, zamansal kararlılık; kilit `Soru3_tam` | `Soru3_tam` | 30–40 dk |

**Sıra:** `Ek_Soru2_segmentasyon`, 2C eşiğini `Ek_Soru2_tespit` kilidinden okur; tespit defteri kilit hücresine gelmeden
segmentasyon defteri doğrulama hücresinde durur (2D eğitimi o arada tamamlanır, yeniden çalıştırınca eğitilmez).
Diğer defterler aynı anda ayrı Colab oturumlarında çalışabilir.

**TabPFN v2:** https://ux.priorlabs.ai üzerinden v2 lisansını kabul edip anahtarı Colab *Secrets* içine `TABPFN_TOKEN` adıyla ekleyin.
