# Steam’de bağımsız oyunların başarı tahmini

Bir oyunun fiyatı, desteklediği platformlar ve mağaza özellikleri, oyunculardan nasıl bir karşılık göreceğini tahmin etmeye yardımcı olur mu? Bu çalışmada 19.418 bağımsız Steam oyununu inceledik. **En az 50 değerlendirme alan ve değerlendirmelerinin en az %80’i olumlu olan** oyunları başarılı saydık. Oyunların %19,39’u bu iki koşulu da sağladı.

[Analiz defterini incele](notebooks/steam_indie.ipynb) · [HTML raporunu indir](https://github.com/Yuzun34/steam-indie-success-prediction/raw/refs/heads/main/reports/steam_indie.html) · [Veri kaynağı](data/README.md)

## Model ne kadarını yakaladı?

XGBoost, test kümesinde eşiğe ulaşan **753 oyunun 532’sini** doğru tespit etti. Ancak başarılı olarak işaretlediği 1.332 oyunun 800’ü eşiğin altında kaldı. Bu yüzden modelin önerdiği oyunlar ayrıca incelenmeli.

| 3.884 oyunluk test kümesi | Sonuç |
| --- | ---: |
| Başarılı sınıf için F1 | 0,5103 |
| Kesinlik | %39,94 |
| Duyarlılık | %70,65 |
| ROC-AUC | 0,7919 |
| Ortalama kesinlik (AP) | 0,4711 |

![XGBoost hata matrisi. 2.331 doğru negatif, 800 yanlış pozitif, 221 yanlış negatif ve 532 doğru pozitif.](reports/confusion_matrix.png)

## Yöntem ve sınırlar

Nik Davis’in [Steam Store Games](https://www.kaggle.com/datasets/nikdavis/steam-store-games/versions/3) veri setindeki 27.075 oyundan `Indie` etiketli 19.421 oyunu seçtik. Fiyatı 100 GBP’yi aşan üç oyunu kapsam dışında bıraktık. Değerlendirme sayıları, oynama süreleri, sahiplik aralıkları ve kullanıcı etiketlerini model girdilerinden çıkardık.

Oyunların %20’sini test için ayırdık. Kalan 15.534 oyunda lojistik regresyon, karar ağacı, Random Forest ve XGBoost’u beş katlı tabakalı çapraz doğrulamayla karşılaştırdık. XGBoost için 25 parametre birleşimini denedik. Seçilen modelin ortalama doğrulama F1 skoru **0,5053** oldu.

Steam Cloud desteği olan oyunlarda başarı oranı %33,12, diğerlerinde %14,23’tü. Bu fark tek başına Steam Cloud eklemenin başarıyı artıracağını göstermez. Veriler 2019’daki mağaza durumunu yansıtır. Koleksiyon kartları gibi bazı özellikler oyun yayımlandıktan sonra etkinleşebildiği için sonuçlar çıkış öncesi tahminlerde dikkatle yorumlanmalı.

## Çalıştırma

Python 3.13 ile doğrulandı. Aşağıdaki komutları proje dizininde çalıştırın.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --execute --to html --template classic notebooks/steam_indie.ipynb --output-dir=reports --ExecutePreprocessor.timeout=900
```

macOS ve Linux’ta ilk komutta `python3`, sonraki komutlarda `.venv/bin/python` kullanın. Hücreleri tek tek çalıştırmak için defteri VS Code veya Jupyter’da açıp sanal ortamın Python çekirdeğini seçin.

İlk çalıştırmada KaggleHub veri setinin 3. sürümünü indirir. İnternet bağlantısı olmadan çalışmak için [veri yönergesini](data/README.md) izleyip `data/steam.csv` dosyasını ekleyin. Bellek sınırlıysa 7.1 bölümündeki `N_JOBS` değerini 1’e düşürebilirsiniz.

Komut, analizi baştan çalıştırıp [HTML raporunu](reports/steam_indie.html) yeniler. GitHub sürümündeki tablolar ve grafikler [sabitlenmiş paket sürümleriyle](requirements.txt) alınan çıktılardır. Özgün Colab tesliminde doğrulama F1 skoru 0,5056 ve test F1 skoru 0,5088 idi. Aynı veri ve model ayarlarıyla yapılan yerel çalıştırmada küçük farklar gözlendi.

## Katkıda bulunanlar

**BIL361 Veri Bilimine Giriş · Grup 06**

| Ekip üyesi | GitHub | Sorumluluk |
| --- | --- | --- |
| Efrail Toprak Şengül | [@efrailsengul](https://github.com/efrailsengul) | Veri temizleme ve öznitelik mühendisliği |
| Samet Erilter | [@SametERILTER](https://github.com/SametERILTER) | Keşifsel analiz, görselleştirme ve hipotez testleri |
| Yusuf Uzun | [@Yuzun34](https://github.com/Yuzun34) | Modelleme, çapraz doğrulama ve hiperparametre araması |
| Yiğit Koçak | [@YigitKck](https://github.com/YigitKck) | Etik, sınırlılıklar, öneriler ve kaynakça |
