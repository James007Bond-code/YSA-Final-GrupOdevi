# Yapay Sinir Ağları Final Projesi (2026–2027): Grup Teslimi

Üsküdar Üniversitesi, Yapay Zeka Mühendisliği (Tezli YL) · Ders sorumlusu: Gökalp Tulum

| Ad Soyad | Öğrenci No | Sorumluluk | Defterdeki bölüm |
|---|---|---|---|
| Süleyman Balsak | 254312022 | Koordinasyon, Soru 1 veri, EDA, eğitim ve test kilidi | 0, 1.1–1.2 |
| Seda Erten | 254312008 | Soru 1 test, temsil, Grad-CAM, müdahale, kapatma haritası, bozulma, maliyet; tartışma | 1.3–1.4, 5 |
| İlkin Urcan | 244329078 | Soru 2 tespit: 2A YOLO11n, 2B Faster R-CNN, D-RISE, dayanıklılık | 2, 6 |
| Aslıhan Semiz Varlı | 254329024 | Soru 2 segmentasyon (2C YOLO + SAM 2.1, 2D Mask R-CNN) ve Soru 3 | 3, 7, 8 |

## Sonuçların özeti

| Proje | Ana ölçüt (test) | Sonuç |
|---|---|---|
| Soru 1 · ResNet-18 | Makro F1, 3 tohum | 1A 0,338 ± 0,071 · 1B 0,993 · 1C 0,984 ± 0,003 · 1D 0,978 ± 0,001 |
| Soru 2 · 2A–2D | Kutu / maske mAP50-95, 3 tohum | 2A kutu 0,703 ± 0,006 · 2B 0,682 · 2D kutu 0,701, maske 0,794 · 2C maske 0,774 |
| Soru 3 · Bike Sharing | MAE, ortak test hedefleri | TabICL v2: 3A 25,6 · 3B 23,4 · 3C 46,9 (mevsimsel referans 75,0) |


### Ek analizler (Bölüm 5–8)
Yönergenin ilk çalıştırmada eksik kalan maddeleri aynı defterin sonundaki Bölüm 5–8'dedir: Soru 1 ekleri, 2B Faster R-CNN,
2C YOLO + SAM 2.1, 2D Mask R-CNN, Soru 3'te TabPFN v2 / TabICL v2 / Chronos-2 ve açıklanabilirlik. Bölüm 1–3'ün sonuçları ilk sonuç
olarak korunur (çıktıları varsa atlanır). Ek bölümler testten önce kendi kilitlerini oluşturur (`Soru2_tespit`, `Soru2_segm`,
`Soru3_tam`) ve `Soru2_tam/`, `Soru3_tam/` klasörlerine yazar. TabPFN v2 için Colab *Secrets* içinde `TABPFN_TOKEN` gerekir.
Ek bölümler A100'de çalıştırıldı (yaklaşık 2,5 saat).

Raporun tamamı: `Rapor.pdf`. Defter (`main.ipynb`) tüm bölümlerin çıktılarıyla birlikte eklenmiştir (Bölüm 1–3 L4, Bölüm 5–8 A100). Soru 2 için ilk çalıştırmanın 0,730 değeri Ultralytics'in kendi doğrulama koduyla bulunmuştu; raporda dört model ortak kodla ölçüldüğü için 2A 0,703'tür.

## Çalıştırma

1. `main.ipynb` dosyasını Google Colab'da açın. Çalışma zamanı olarak GPU seçin; bu çalışmada L4 kullanıldı.
2. **Tümünü çalıştır**'a basın. Drive izni bir kez sorulur. Çıktılar `MyDrive/YSA_Final_Projesi/` altına yazılır.
3. Veri her oturumda resmî kaynaklardan indirilir:
   - [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/)
   - [UCI Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
4. Bölüm 1–3 L4'te yaklaşık 30–40 dakika, Bölüm 5–8 A100'de yaklaşık 2,5 saat sürer. Var olan ağırlıklar yeniden eğitilmez.

Bölümler birbirinden bağımsızdır: 0 + 1, 0 + 2 ve 3 ayrı oturumlarda paralel çalıştırılabilir.

## Test disiplini (yönerge kural 5)

Her soruda akış aynıdır:

1. Önce yalnız eğitim ve doğrulama çalışır.
2. Seçilen ayarlar, ortanca koşular ve ağırlıklar SHA-256 ile `kilitler/` altındaki kilit dosyalarına yazılır: `kilit_Soru1/2/3.json` (ilk çalıştırma), `kilit_Soru2_tespit.json`, `kilit_Soru2_segm.json`, `kilit_Soru3_tam.json` (ek bölümler).
3. Test ancak kilit doğrulandıktan sonra açılır.
4. İlk test tahminleri bir kez kaydedilir, üzerine yazılmaz.

Tohumlar 42, 123 ve 2026'dır. XAI ve bozulma analizlerinde doğrulama puanı ortanca olan koşu kullanılır.

## Dosyalar

Teslim düzeni yönergeye göredir: her soru `OgrenciNo_SoruX` klasöründe, kendi README, Rapor.pdf, requirements, config, results ve models bağlantısıyla. Üç soru tek ortak defteri paylaştığı için kod kökte durur.

| Yol | İçerik |
|---|---|
| `main.ipynb` | Tek başlangıç noktası: veri, eğitim, çıkarım, değerlendirme (tüm çıktılarıyla) |
| `Rapor.pdf` | Tam rapor (üç soru) |
| `254312022_Soru1/` | Soru 1: ResNet-18 (Bölüm 1 ve 5) |
| `254312022_Soru2/` | Soru 2: 2A–2D tespit ve segmentasyon (Bölüm 2, 6, 7) |
| `254312022_Soru3/` | Soru 3: Bike Sharing (Bölüm 3 ve 8) |
| `kilitler/` | Test öncesi kilit dosyaları |
| `requirements.txt` | Paketler (sürümler defterin ilk hücre çıktısında) |

Her soru klasöründe: `README.md`, `Rapor.pdf` (raporun o sorunun bölümü), `requirements.txt`, `config/`, `results/` (CSV/JSON), `figures/`, `models/README.md` (ağırlık bağlantıları).

Klasör adlarındaki öğrenci numarası grup koordinatörünündür (Süleyman Balsak). Grup üyeleri ve görevler yukarıdaki tabloda.

**Model ağırlıkları:** Ağırlıklar boyut nedeniyle depoya konmadı; Drive bağlantıları her sorunun `models/README.md` dosyasındadır. Veri arşivleri de depoya konmadı (yönerge).

## Kaynaklar ve yardım beyanı

- **Veri:** Oxford-IIIT Pet (Parkhi vd., 2012) ve UCI Bike Sharing (Fanaee-T ve Gama, 2014).
- **Ön eğitimli ağırlıklar:** TorchVision ve Ultralytics.
- **Kod:** Kod iskeleti yapay zekâ desteğiyle (Claude) hazırlanmış, grup tarafından çalıştırılıp incelenmiştir. KAN katmanı, efficient-KAN'daki B-spline fikrinden uyarlanmış kendi uygulamamızdır.
