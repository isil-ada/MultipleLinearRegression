# 📊 YouTube Reklam Geliri Tahmin Projesi  

## 📌 Proje Hakkında  
Bu proje, Kaggle’da bulunan [YouTube Ad Revenue and Video Performance Metrics](https://www.kaggle.com/datasets/harivpatel/youtube-ad-revenue-and-video-performance-metrics) veri seti kullanılarak geliştirilmiştir.  
Amaç, YouTube kanalına ait performans metriklerini kullanarak **“Your estimated revenue (USD)”** yani reklam gelirini tahmin etmektir.  

## ⚙️ Kullanılan Teknolojiler  
- **Python**  
- **Pandas, NumPy** → Veri işleme  
- **Matplotlib, Seaborn** → Görselleştirme  
- **Scikit-learn** → Makine öğrenmesi (train-test split, Linear Regression)  

## 📂 Veri Seti  
- 2018, 2019 ve 2020 yıllarına ait YouTube kanal metriklerini içerir.  

## 🔧 Veri Ön İşleme Adımları  
1. **CSV birleştirme:** 2018, 2019, 2020 tabloları birleştirildi.  
2. **Eksik değerler:** Sayısal sütunlarda `median` ile dolduruldu.  
3. **Tarih dönüşümü:** `Date` sütunu gün cinsinden sayısal forma çevrildi.  
4. **Süre sütunu dönüşümü:** `Average view duration` saniyeye çevrildi.  
5. **Hedef değişken ayrımı:**  
   - x → Bağımsız değişkenler (tüm metrikler)  
   - y → `Your estimated revenue (USD)`  

## 🤖 Modelleme  
- **Model:** Çoklu Lineer Regresyon  
- **Veri bölme:** %80 eğitim, %20 test  
- **Başarı ölçütü:** `R² (model.score)`  

## 📈 Görselleştirme  
- Korelasyon matrisi ısı haritası ile değişkenler arası ilişkiler incelendi.  
- Gelir ile en güçlü korelasyona sahip değişkenler görselleştirildi.  

## 🚀 Çalıştırma  
1. Gerekli kütüphaneleri yükleyin:  
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Notebook’u açın ve hücreleri sırasıyla çalıştırın.  

## 📊 Sonuçlar  
- Lineer regresyon modeli, YouTube reklam gelirini makul bir doğrulukla tahmin etmektedir.  
- Görselleştirmeler sayesinde hangi metriklerin gelir üzerinde daha etkili olduğu anlaşılmaktadır.  
