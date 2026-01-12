# İnsan Kaynakları Analitiği – Çalışan Kayıp (Attrition) Tahmini


Bu proje, **Tech Istanbul Makine Öğrenmesi Bootcamp** kapsamında hazırlanmış bir İnsan Kaynakları analitiği çalışmasıdır. Amacı, çalışanların işten ayrılma riskini (Attrition) tahmin eden bir makine öğrenmesi modelini geliştirmek ve İnsan Kaynakları (İK) departmanlarına veri odaklı aksiyon önerileri sunmaktır.

---

<div align="center">
  <a href="rapor.pdf" target="_blank">
    <img src="https://img.shields.io/badge/PROJE%20RAPORUNU%20GÖRÜNTÜLE-KIRMIZI?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" height="60">
  </a>
</div>

## 📄 Proje Özeti

İşten ayrılacak çalışanların erken tespiti, şirketler için kritik öneme sahiptir. Bu proje kapsamında:

- Çalışanların demografik, maaş ve iş memnuniyeti verileri kullanılarak ikili sınıflandırma modeli geliştirildi.
- **Logistic Regression, Random Forest ve Gradient Boosting** algoritmaları karşılaştırıldı.
- Model çıktıları, **SHAP ile açıklanabilir hale getirilerek** İK departmanının karar süreçlerine entegre edildi.

---

## 📂 Veri Seti

- **Kaynak:** [IBM HR Analytics Attrition Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset?resource=download)
- **Gözlem Sayısı:** 1470
- **Toplam Değişken Sayısı:** 35
- **Hedef Değişken:** Attrition (Yes = İşten ayrıldı, No = Şirkette kalmaya devam ediyor)

Veri seti, demografik bilgiler, maaş verileri, iş tatmini, iş–yaşam dengesi ve kariyer geçmişi gibi birçok faktörü içermektedir.

---

## 🧰 Kullanılan Teknolojiler

- Python 3.x
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn (EDA ve görselleştirme)
- SHAP (Açıklanabilir Yapay Zeka)
- Jupyter Notebook

---

## 🔧 Veri Ön İşleme

1. **Hedef değişken dönüşümü:** `Yes → 1`, `No → 0`
2. **Kategorik değişkenlerin işlenmesi:**
   - Nominal kategorik: One-Hot Encoding
   - İkili kategorik: 0/1 dönüşümü
3. **Sayısal değişkenlerin ölçeklenmesi:** StandardScaler ile standartlaştırma

---

## 🏗️ Modelleme Yaklaşımı

1. **Logistic Regression** – class_weight="balanced" ile azınlık sınıfına ağırlık verildi.
2. **Random Forest** – ensemble yöntemi ile yüksek doğruluk sağlandı.
3. **Gradient Boosting** – hataları ardışık olarak minimize ederek yüksek recall elde edildi.

Veri seti %80 eğitim, %20 test olarak bölündü.

---

## 📊 Model Değerlendirme

- **Metrikler:** Accuracy, Precision, Recall, F1-Score
- İşten ayrılacak çalışanların gözden kaçmaması için **Recall** öncelikli olarak kullanıldı.
- Optimal eşik değeri: **0.4**

---

## 🔍 Açıklanabilir Yapay Zeka (XAI)

- SHAP ile modelde en etkili faktörler belirlendi:
  - Fazla mesai (OverTime)
  - Düşük iş tatmini (JobSatisfaction)
  - Düşük iş–yaşam dengesi (Work-Life Balance)
  - Uzun süredir terfi almamak (YearsSinceLastPromotion)
  - Düşük maaş ve job level

---

## 📈 İK İçin Aksiyon Önerileri

- Yüksek riskli çalışanlarla birebir görüşmeler
- Maaş ve yan hakların gözden geçirilmesi
- Kariyer ve terfi planlarının oluşturulması
- Fazla mesainin azaltılması
- İş–yaşam dengesi uygulamalarının artırılması

---


