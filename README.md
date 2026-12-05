"Bu çalışma bir Google Colab makine öğrenmesi defteri (musteri_ayrilma_tahmini.ipynb) olarak hazırlanmıştır; canlı web yayını yerine GitHub üzerindeki notebook çıktıları ve Colab bağlantısı üzerinden incelenebilir."
# Müşteri Ayrılma (Churn) Tahmini — ML Sınıflandırma Projesi

Bu proje, Google Colab üzerinde `pandas`, `numpy`, `scikit-learn` ve `matplotlib` kullanılarak hazırlanmış uçtan uca bir ikili sınıflandırma (churn tahmini) çalışmasıdır.

## Proje Adımları
* **Keşifçi Veri Analizi (EDA):** 805 satır ve 6 sütundan oluşan veri setinin tipleri, eksik değerleri (`sehir`, `aylik_ucret_tl`), tekrar eden satırları ve hedef değişken (`ayrildi`) dağılımı incelendi.
* **Veri Ön İşleme ve Sızıntısız Bölme:** Tekrar eden satırlar temizlendikten sonra `train_test_split` (`stratify=y`) ile %80 eğitim / %20 test ayrımı yapıldı; eksik değer doldurma (`median` / `mode`) ve `StandardScaler` işlemleri veri sızıntısını önlemek için yalnızca eğitim verisine `fit` edilerek uygulandı.
* **Modelleme ve Karşılaştırma:** Lojistik Regresyon ve Random Forest modelleri eğitilerek `Accuracy`, `Precision`, `Recall`, `F1-Score`, `Confusion Matrix` ve özellik önem düzeyleri karşılaştırıldı.
* **Yeni Profil Tahmini:** Örnek bir müşteri profili için her iki modelden ayrılma tahmini ve olasılık çıktısı alındı.

## Öne Çıkan Bulgular
* Her iki model test setinde `0.7438` doğruluk elde ederken, ayrılan (`1`) müşterileri yakalama açısından Lojistik Regresyon (`Recall: 0.6721`, `F1: 0.6667`) bu veri setinde Random Forest'a (`Recall: 0.5738`, `F1: 0.6306`) kıyasla daha dengeli bir profil sergiledi.
* Özellik önem sıralamasında `destek_kaydi`, `aylik_sure_ay` ve `aylik_ucret_tl` model kararında en etkili değişkenler olarak öne çıktı.

## Yapay Zeka Kullanımı Notu
Kod iskeletinin oluşturulması, adım adım akışın yapılandırılması ve çıktıların yorumlanmasında yapay zeka destekli rehberlikten yararlanılmış; tüm hücreler Colab üzerinde çalıştırılarak çıktıları manuel olarak doğrulanmıştır.
