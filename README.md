# 📊 Regresyon Analizleri ve Makine Öğrenmesi Modelleri

Bu proje, Python ve popüler veri bilimi kütüphaneleri kullanılarak geliştirilmiş kapsamlı regresyon analizi çalışmalarını içermektedir. Projede, farklı veri tipleri üzerinde doğrusal, çoklu doğrusal ve polinomsal regresyon modelleri kurularak başarım metrikleri ($R^2$) üzerinden model karşılaştırmaları yapılmıştır.

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

* **Programlama Dili:** Python 3.13
* **Veri İşleme & Analiz:** `pandas`, `numpy`
* **Görselleştirme:** `matplotlib`, `seaborn`
* **Makine Öğrenmesi (Machine Learning):** `scikit-learn` (`LinearRegression`, `PolynomialFeatures`, `r2_score`)

---

## 📂 Proje İçeriği ve Çalışmalar

| Dosya / Çalışma | Açıklama |
| :--- | :--- |
| **`dogrusal_regresyon_analizi.ipynb`** | Tek değişkenli basit doğrusal regresyon analizi ve görselleştirmesi. |
| **`coklu_dogrusal_regresyon_analizi.ipynb`** | Birden fazla bağımsız değişkenin bağımlı değişken üzerindeki etkisinin modellenmesi. |
| **`polinom_regresyon.ipynb`** | Doğrusal olmayan ilişkileri yakalamak için derece (degree) ayarlamalı polinomsal regresyon modelleri. |
| **`regresyon_metrikleri.ipynb`** | Modellerin tahmin başarısını ölçmek adına $R^2$ (R-Kare) skorlarının hesaplanması ve performans kıyası. |

---

## 📈 Öne Çıkan Bulgular ve Metrik Karşılaştırmaları

Çalışmalar kapsamında doğrusal ve polinomsal modeller aynı veri seti üzerinde eğitilmiş ve başarımları değerlendirilmiştir:

* **Doğrusal Regresyon $R^2$ Skoru:** `~0.9775` (%97.75 açıklanabilirlik)
* **Polinomsal Regresyon $R^2$ Skoru:** `~0.9854` (%98.54 açıklanabilirlik)

> **Sonuç:** Verideki doyuma ulaşma ve kavisli yapıyı daha iyi yakalaması nedeniyle **Polinomsal Regresyon** modeli bu veri setinde daha yüksek bir doğruluk sunmuştur.

---

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için:

1. Bu depoyu klonlayın:
   ```bash
   git clone [https://github.com/seymamrd/regresyon-analizleri.git](https://github.com/seymamrd/regresyon-analizleri.git)