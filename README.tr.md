# Tedarik Zinciri Teslimat Analizi (KNIME)

🇬🇧 [English version](README.md)

## Amaç

Tedarik zincirinde siparişlerin önemli bir kısmı geç teslim ediliyor. Bu projede iki soruya cevap arıyorum:

- Siparişlerin ne kadarı geç teslim ediliyor?
- Geç teslimatın sebebi ne: bölge mi, ürün kategorisi mi, teslimat yöntemi mi?

Ayrıca Excel'de aylık bir rapor hazırlıyorum. Workflow tekrar kullanılabilir: yeni veri geldiğinde tekrar çalıştırınca rapor güncelleniyor.

**Araç:** KNIME Analytics Platform 5.12 (LTS)

![Workflow](images/workflow.png)

## Veri Seti

- **Adı:** DataCo Smart Supply Chain for Big Data Analysis
- **Kaynak:** [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (orijinali: [Mendeley Data](https://data.mendeley.com/datasets/8gx2fvg2k6))
- **Yazarlar:** Fabian Constante, Fernando Silva, António Pereira (2019)
- **Lisans:** Kaggle'da CC0. Mendeley Data'daki orijinal veri seti CC BY 4.0 lisanslı olduğu için yazarları kaynak olarak belirtiyorum.
- **Boyut:** 180.519 satır, 53 kolon. Her satır bir sipariş kalemi (bir siparişte birden fazla ürün olabilir).

CSV dosyası bu repoda yok. Kaggle'dan indirip `data/` klasörüne koymak gerekiyor.

## Workflow Adımları

1. **Veriyi okuma:** CSV'yi doğru encoding ile (ISO-8859-1) okudum, Statistics ile ilk incelemeyi yaptım.
2. **Veri temizleme:**
   - Analiz için gerekli 21 kolonu tuttum. Boş kolonları ve kişisel bilgileri (isim, e-posta, şifre) çıkardım.
   - İptal edilen ve şüpheli 7.754 siparişi çıkardım. Bu siparişler hiç teslim edilmemişti ama `Late_delivery_risk = 0` görünüyordu. Teslim edilmeyen ürünlerin 0 olarak görünmesi geç teslim oranını düşürüyor, yani değeri çarpıtıyordu.
   - Tarih metinlerini (`1/31/2018 22:56`) `M/d/yyyy H:mm` formatıyla gerçek tarihe çevirdim.
3. **Yeni kolonlar:**
   - `delay_days` = gerçek teslim günü − planlanan teslim günü
   - `is_late` = `delay_days` > 0 ise "Yes"
   - `order_month` = sipariş ayı, örneğin `2017-03`
4. **Analiz:** Teslimat yöntemi, bölge ve kategoriye göre ortalama gecikme ve geç teslim oranı (GroupBy). Bölge × teslimat yöntemi tablosu (Pivot).
5. **Aylık rapor:** Her ay için sipariş sayısı, ciro ve geç teslim oranı (37 ay, 2015-01 → 2018-01).
6. **Grafikler ve Excel:** Çizgi grafik, çubuk grafikler ve 6 sayfalık bir Excel dosyası.

## Temel Bulgular

**1. Siparişlerin %57,3'ü geç teslim ediliyor.**
Temizlemeden önce oran %54,8 görünüyordu. İptal edilen siparişler "zamanında" gibi sayıldığı için oranı düşürüyordu. Onları çıkarınca daha gerçekçi sonucu görüyoruz.

**2. Geç teslimatın asıl sebebi teslimat yöntemi, bölge değil.**

![Teslimat yöntemine göre geç teslim oranı](images/late_rate_by_shipping_mode.png)

| Teslimat Yöntemi | Geç Teslim Oranı |
|---|---|
| First Class | %100 |
| Second Class | %79,8 |
| Same Day | %47,9 |
| Standard Class | %39,8 |

Bölgeye göre geç teslim oranı neredeyse değişmiyor (%52–60):

![Bölgeye göre geç teslim oranı](images/late_rate_by_region.png)

**3. First Class 1 gün söz veriyor ama hep 2 günde teslim ediliyor.**
Bu yüzden First Class siparişlerin %100'ü geç görünüyor. Aslında 2 gün iyi bir süre: Standard Class ortalama 4 gün sürüyor. Ama verilen söz tutulmadığı için hep geç teslimat olarak görünüyor. Sorun operasyonda değil, verilen sözde. Söz 2 gün olsaydı geç teslim oranı sıfır olurdu.

Ayrıca Second Class ve Standard Class'ın gerçek teslim süresi aynı (2–6 gün). Sadece verilen söz farklı (2 gün ve 4 gün). Standard Class'ın daha iyi görünmesinin sebebi bu.

**4. Geç teslim oranı zaman içinde sabit (her ay yaklaşık %57).**

![Aylık geç teslim oranı](images/late_rate_trend.png)

## Veri Kalitesi Notu

Ekim 2017'den itibaren her siparişte sadece 1 ürün var. Öncesinde her siparişte ortalama 3 ürün vardı. Bu yüzden son 4 ayda sipariş sayısı artarken ciro yaklaşık %70 düşüyor. Bu gerçek bir iş sorunu değil, bir veri sorunu. Bu ayları silmedim, Excel raporuna not olarak ekledim. Geç teslim oranı bu durumdan etkilenmiyor.

## Sınırlamalar

- Veri simüle edilmiş gibi görünüyor. Örneğin gerçek teslim günleri 2 ile 6 arasında tam eşit dağılmış.
- Veride depo konumu veya mesafe bilgisi yok. Bu yüzden First Class'ın *neden* hep 2 gün sürdüğünü açıklayamıyorum. Bu sadece bir hipotez.
- Bu veri setinde stok bilgisi yok.

## Nasıl Çalıştırılır

1. [KNIME Analytics Platform](https://www.knime.com/downloads)'u kur (5.12 veya üstü).
2. Bu repoyu indir, ya da sadece `supply_chain_delivery_analysis.knwf` dosyasını indirip KNIME'a aktar (File → Import KNIME Workflow).
3. CSV'yi Kaggle'dan indirip `data/` klasörüne koy.
4. Workflow'u aç ve **Execute all** (Shift+F10) ile çalıştır.
5. Excel raporu `output/supply_chain_report.xlsx` olarak kaydedilir.

## Proje Yapısı

```
supply-chain-delivery-analysis/
├── data/                               # CSV buraya (repoda yok)
├── images/                             # grafikler ve workflow ekran görüntüsü
├── output/supply_chain_report.xlsx     # Excel raporu (6 sayfa)
├── supply_chain_delivery_analysis/     # KNIME workflow
└── supply_chain_delivery_analysis.knwf # workflow dışa aktarma dosyası
```
