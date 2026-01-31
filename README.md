# Social Network Ads Analysis - Veri Analizi Projesi

Bu proje, bir sosyal medya reklam veri seti üzerinde **Keşifçi Veri Analizi (EDA)**, **Lineer Regresyon** ve çeşitli **Sınıflandırma** algoritmaları uygulayarak, kullanıcıların satın alma davranışlarını tahmin etmeyi amaçlar.

**Öğrenci No Sonu:** 29  
**Veri Seti:** Social Network Ads

## Veri Seti

Kullanılan veri seti şunları içerir:

- **Age**: Kullanıcının yaşı.
- **EstimatedSalary**: Kullanıcının tahmini maaşı.
- **Purchased**: Kullanıcının ürünü satın alıp almadığı (0: Hayır, 1: Evet).

## Dosya İçeriği

- `analysis.ipynb`: Tüm analizlerin, görselleştirmelerin ve modelleme adımlarının bulunduğu ana Jupyter Notebook dosyası.
- `Proje_Raporu.pdf`: Projenin amacı, yöntemleri ve bulgularını içeren akademik dille yazılmış sonuç raporu.
- `datasets/Social_Network_Ads.csv`: Kullanılan veri seti.
- `requirements.txt`: Projenin çalışması için gerekli kütüphaneler.

## Kurulum ve Çalıştırma

1. Repoyu klonlayın veya indirin.
2. Gerekli kütüphaneleri yükleyin:

   ```bash
   pip install -r requirements.txt
   ```

3. Jupyter Notebook'u çalıştırın:

   ```bash
   jupyter notebook analysis.ipynb
   ```

## Özet Sonuçlar

### 1. Lineer İlişki

- **Yaş vs Tahmini Maaş**: Bu iki değişken arasındaki ilişki Lineer Regresyon ile incelenmiş ve R² değeri hesaplanmıştır.

### 2. Sınıflandırma Modelleri

Aşağıdaki modeller kullanılarak "Satın Alma" durumu tahmin edilmiştir:

- **Logistic Regression**
- **K-Nearest Neighbors (KNN)** (En iyi k değeri optimize edilmiştir)
- **Support Vector Machines (SVM)**
- **Decision Tree**

Modeller **Accuracy, Precision, Recall ve F1-Score** metriklerine göre kıyaslanmış ve sonuçlar raporda sunulmuştur.
