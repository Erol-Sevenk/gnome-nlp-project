# GNOME Türkçe Yerelleştirme ve Terminoloji Çıkarımı (NLP)

Bu proje, açık kaynaklı GNOME masaüstü ortamının İngilizce-Türkçe çeviri belleklerini (Translation Memory) kullanarak, istatistiksel ve derin öğrenme (Deep Learning) tabanlı Doğal Dil İşleme (NLP) yöntemleriyle otomatik bir terminoloji sözlüğü (Glossary) çıkarmayı hedeflemektedir.

## 📊 Proje Gelişim Özeti ve A/B Testi Sonuçları

Geleneksel yöntemlerden yapay zeka tabanlı vektör uzaylarına geçişteki performans artışı, İnsan Denetimi (Human-in-the-loop) ile ölçülmüştür:

| Aşama | Kullanılan Yöntem | Doğruluk (Accuracy) | Durum Analizi |
| :--- | :--- | :--- | :--- |
| **1. Baseline** | Saf İstatistik (Dice & PMI) | **%43.00** | Türkçe'nin eklemeli yapısı veri seyrekliği (data sparsity) yarattı. |
| **2. Lemmatization** | Zeyrek (Kural Tabanlı) | **%32.00** | Arayüz terimlerindeki bağlam koptu, "Aşırı Budama" (Over-stemming) hatası yaşandı. |
| **3. Word Embedding** | fastText + Semantik Kümeleme | **%53.45** | Yapay zeka, n-gram vektörleriyle ek sorununu çözdü ve frekansları birleştirdi. |

---

## 🚀 Haftalık İlerleme Raporları

### Hafta 1 ve 2: Veri Ön İşleme ve Baseline İstatistikleri
* GNOME çeviri bellekleri (PO/TS dosyaları) pandas ile DataFrame'e aktarıldı.
* Regex kullanılarak metinler XML etiketlerinden, noktalama işaretlerinden ve rakamlardan arındırıldı.
* İlk aşamada kelimeler arasında Dice Katsayısı ve PMI (Pointwise Mutual Information) skorları hesaplanarak %43'lük bir taban (baseline) skor elde edildi.

### Hafta 3: fastText Word Embedding ve Semantik Kümeleme
Kural tabanlı lemmatizasyon (Zeyrek) algoritmasının yarattığı "Aşırı Budama" (Over-stemming) problemini çözmek amacıyla Derin Öğrenme tabanlı kelime vektörü mimarisine geçiş yapıldı:
* Google Colab ortamına geçilerek Facebook (Meta) Türkçe fastText vektör modeli (`wiki.tr.bin`) entegre edildi.
* **Semantik Kümeleme (Semantic Clustering):** Cümle içindeki kelimelerin (örn. *uygulama, uygulamada, uygulamanın*) harf öbekleri (n-gram) üzerinden vektörel iz düşümleri çıkarıldı. Kosinüs Benzerliği (Cosine Similarity) metriği ile birbirine %75'ten fazla benzeyen kelimeler tek bir kümede birleştirildi.
* **Frekans Birleştirme:** Kümelenen kelimelerin frekansları toplanarak (Semantic Frequency Merging) zayıf terimler güçlendirildi ve kural tabanlı algoritmaya ihtiyaç duyulmadan veri seyrekliği aşıldı.
* **Sonuç (Özgün Değer):** n-gram tabanlı yapay zeka vektörlerinin, kelimenin morfolojik formunu koruyarak istatistiksel başarıyı %32'den %53.45'e çıkardığı akademik olarak ispatlandı.

### Gelecek Çalışmalar (Future Work)
mBERT (Multilingual BERT) gibi Transformer modellerinin mevcut kısa arayüz metinleri için donanım/fayda maliyetini karşılamadığı tespit edilmiş olup; sonraki fazlarda cümle bağlamı odaklı (contextual) başarı testleri planlanmaktadır.

Hafta 4: Pilot Test ve Nihai Sözlük Üretimi
Tüm GNOME veri seti üzerinden stopword filtreli semantik kümeleme çalıştırılarak veri seyrekliği giderildi. Üretilen elit terminoloji adayları üzerinden yapılan 'İnsan Denetimi (Human-in-the-loop)' pilot testi sonucunda %70.73 Nihai Doğruluk (Accuracy) oranına ulaşılarak açık kaynak ekosistemi için "Altın Standart" bir İngilizce-Türkçe sözlük başarıyla elde edildi.