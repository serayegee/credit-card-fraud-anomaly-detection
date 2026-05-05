# Credit Card Fraud Detection (Anomali Tespiti)

Bu proje, kredi kartı işlemleri üzerinde anomali tespiti yaparak dolandırıcılık (fraud) işlemlerini belirlemeyi amaçlayan bir makine öğrenmesi çalışmasıdır.

## 📌 Proje Amacı
- Dolandırıcılık işlemlerini erken aşamada tespit etmek
- Finansal kayıpları minimize etmek
- Anomali tespiti algoritmalarını karşılaştırmak

## 📊 Veri Seti
- Credit Card Fraud Detection Dataset
- Gerçek işlemlerden türetilmiş anonimleştirilmiş veriler (V1–V28 PCA bileşenleri)

## ⚙️ Kullanılan Teknolojiler
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Imbalanced-learn

## 🔍 Proje Adımları

### 1. Veri Analizi (EDA)
- Veri seti incelendi
- Eksik veri ve duplikat kontrolü yapıldı
- Sınıf dağılımı analiz edildi (yüksek dengesizlik)

### 2. Veri Temizleme
- Duplikat kayıtlar kaldırıldı
- Aykırı değerler analiz edildi (silinmedi)

### 3. Feature Engineering
- Log ve sqrt dönüşümleri
- Feature interaction (çarpım özellikleri)
- İstatistiksel özellikler (mean, std, skew)
- Zaman bazlı özellikler (sin, cos dönüşümleri)

### 4. Veri Ön İşleme
- StandardScaler ile normalizasyon
- Stratified Train-Test Split

### 5. Anomali Tespiti Yaklaşımı
Bu proje supervised değil, **unsupervised anomaly detection** yaklaşımı kullanır:
- Model sadece normal verilerle eğitilir
- Tüm veri üzerinde test edilir

### 6. Kullanılan Modeller
- Isolation Forest
- Local Outlier Factor (LOF)
- One-Class SVM

### 7. Model Değerlendirme
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

### 8. Model Analizi
- Contamination parametresi analizi
- Cross-validation (stabilite analizi)
- Anomali skor dağılımı

## 💰 İş Değeri (Business Impact)
Model:
- Dolandırıcılık işlemlerinin önemli bir kısmını tespit eder
- Finansal kaybı azaltır
- Yanlış alarm maliyeti analiz edilmiştir

## 🚀 Nasıl Çalıştırılır
- pip install pandas numpy seaborn matplotlib scikit-learn imbalanced-learn
- jupyter notebook

📌 Notlar
-Veri seti yüksek derecede dengesizdir
-Anomali tespiti için özel yaklaşım uygulanmıştır
-SMOTE bu projede kullanılmamıştır (unsupervised yaklaşım nedeniyle)
- Dolandırıcılık işlemlerinin önemli bir kısmını tespit eder
- Finansal kaybı azaltır
- Yanlış alarm maliyeti analiz edilmiştir
