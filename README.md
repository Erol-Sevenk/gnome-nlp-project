# GNOME Türkçe Yerelleştirme ve Terminoloji Çıkarımı (NLP)

Bu proje, açık kaynaklı GNOME masaüstü ortamının İngilizce-Türkçe çeviri belleklerini (OPUS-GNOME Translation Memory) kullanarak istatistiksel ve derin öğrenme tabanlı Doğal Dil İşleme (NLP) yöntemleriyle otomatik bir terminoloji sözlüğü (Glossary) çıkarmayı amaçlamaktadır.

## Proje Gelişim Özeti ve Performans Karşılaştırması

Geleneksel istatistiksel yöntemlerden kelime gömme (word embedding) ve Transformer mimarilerine geçişteki performans değişimi, İnsan Denetimi (Human-in-the-loop) ile ölçülmüştür:

| Aşama | Kullanılan Yöntem | Doğruluk (Accuracy) | Durum Analizi |
| :--- | :--- | :---: | :--- |
| **1. Baseline** | Saf İstatistik (Dice & PMI) | **%43.00** | Türkçenin eklemeli yapısı veri seyrekliği (data sparsity) yarattı. |
| **2. Lemmatization** | Zeyrek (Kural Tabanlı) | **%32.00** | Arayüz terimlerindeki bağlam koptu, aşırı budama (over-stemming) hatası oluştu. |
| **3. Word Embedding** | fastText (`wiki.tr.bin`) + Semantik Kümeleme | **%53.45** | Karakter n-gram vektörleriyle ek sorunu çözüldü ve frekanslar birleştirildi. |
| **4. Pilot Doğrulama** | Stopword Filtreli Semantik Kümeleme | **%70.73** | Gürültü temizliği sonrası 41 elit adaydan 29'u doğrulandı. |
| **5. Tam Liste Analizi** | mBERT vs. fastText + Hata Analizi | **%69.05** | 42 terimlik tam aday havuzunun tamamı (29/42) manuel olarak doğrulandı. |

---

## Haftalık İlerleme Raporları

### Hafta 1 ve 2: Veri Ön İşleme ve Baseline İstatistikleri
* GNOME çeviri bellekleri `pandas` ile DataFrame yapısına aktarıldı.
* Düzenli ifadeler (Regex) kullanılarak metinler XML etiketlerinden, noktalama işaretlerinden ve rakamlardan arındırıldı.
* Kelimeler arasında Dice Katsayısı ve PMI (Pointwise Mutual Information) skorları hesaplanarak %43.00 seviyesinde bir taban (baseline) skoru elde edildi.

### Hafta 3: fastText Word Embedding ve Semantik Kümeleme
Kural tabanlı lemmatizasyon (Zeyrek) algoritmasının yarattığı aşırı budama problemini çözmek amacıyla kelime vektörü mimarisine geçiş yapıldı:
* Google Colab ortamında Türkçe fastText vektör modeli (`wiki.tr.bin`) entegre edildi.
* **Semantik Kümeleme (Semantic Clustering):** Kelimelerin (ör. *uygulama, uygulamada, uygulamanın*) harf öbekleri (n-gram) üzerinden vektörel iz düşümleri çıkarıldı ve Kosinüs Benzerliği (Cosine Similarity) metriği ile `0.75` eşiğinin üzerindeki formlar tek kümede birleştirildi.
* **Frekans Birleştirme:** Kümelenen kelimelerin frekansları toplanarak (Semantic Frequency Merging) kural tabanlı köke indirgeme olmadan veri seyrekliği aşıldı ve doğruluk %32.00'den %53.45'e yükseltildi.

### Hafta 4: Tam Veri Seti Entegrasyonu ve Pilot Test
* OPUS-GNOME tam veri seti doğrudan Colab ortamına çekilerek Regex ön işleme hattından geçirildi.
* Bağlaçlar (`and`, `not`, `ve`, `için`) ve tek harfli Regex kalıntıları için özel bir NLP stopword filtresi eklendi ve ortak geçiş frekansı limitleri optimize edildi.
* Üretilen aday listesi üzerinde yapılan manuel pilot testte 41 terimden 29'u geçerli eşleşme olarak onaylandı (**%70.73 Accuracy**).

### Hafta 6: Embedding Yöntemlerinin Karşılaştırılması ve Eşik Optimizasyonu
fastText mimarisinin başarısını doğrulamak amacıyla **Word2Vec** ve **Sentence-BERT (`paraphrase-multilingual-MiniLM-L12-v2`)** modelleri aynı GNOME veri seti ve semantik kümeleme hattında test edildi:
* **Word2Vec:** Alt-kelime (n-gram) desteği bulunmadığı için Türkçe ekleri yakalayamadı ve `0.75` eşiğinde **0 birleştirme** (under-clustering) yaparak baseline seviyesinde kaldı.
* **Sentence-BERT (MiniLM):** Cümle düzeyinde eğitilmiş olması nedeniyle tekil kelimelerde vektör uzayı sıkışması (*anisotropy*) yaşadı ve `0.75` eşiğinde **28 gürültülü birleştirme** (over-clustering; ör. *satır, sütun, ve, ile*) üretti.
* **Eşik Duyarlılık Analizi:** Sentence-BERT üzerinde `0.85`, `0.90` ve `0.95` eşikleri test edildi. `0.90` eşiğinde gürültü temizlenip `seçilmiş/seçili` ve `erişilebilirliğini/erişilebilirlik` gibi doğru çiftler yakalansa da toplam birleştirme sayısı 3 ile sınırlı kaldı.
* **Sonuç:** Karakter n-gram tabanlı fastText mimarisinin kısa arayüz metinlerinde maliyet ve kümeleme dengesi açısından en uygun model olduğu doğrulandı.

### Hafta 7: Tam Aday Listesi Üzerinde mBERT vs. fastText Karşılaştırması
42 terimlik filtrelenmiş tam aday listesi üzerinde **mBERT (`bert-base-multilingual-cased`)** ve **fastText (`cc.tr.300.bin`)** modelleri `0.75` kosinüs benzerliği eşiğinde yan yana değerlendirildi:
* **Kümeleme Performansı:** mBERT, Sentence-BERT'teki aşırı birleştirme sorununu yaşamadan `accessibility` (*erişilebilirliğini, erişilebilirlik*) ve `selected` (*seçilmiş, seçili*) terimlerinde **2 isabetli birleştirme** gerçekleştirdi. `cc.tr.300.bin` tabanlı fastText ise aynı eşikte birleştirme yapmadı.
* **Çalışma Süresi Maliyeti:** CPU ortamında mBERT'in kelime vektörlerini üretmesi **24.54 saniye** sürerken, fastText tüm kümeleme işlemini **0.176 saniyede** tamamladı.
* Karşılaştırmalı tam liste `Hafta7_mBERT_vs_fastText_Tam_Liste.xlsx` dosyasında raporlandı.

### Hafta 8: Manuel Doğrulama ve Hata Analizi
7. haftada üretilen 42 terimlik tam aday havuzunun tamamı manuel olarak doğrulandı ve hatalı eşleşmeler dört temel NLP kategorisinde sınıflandırıldı:
* **Genel Doğruluk:** 42 adayın **29'u (%69.05)** doğru, **13'ü (%30.95)** hatalı olarak etiketlendi. mBERT ve fastText'in farklı karar verdiği 2 terimde (`accessibility`, `selected`) **%100.0** doğruluk sağlandı.

| Hata Kategorisi | Hatalı Terim Sayısı | Toplam Hata Payı | Örnek Eşleşmeler |
| :--- | :---: | :---: | :--- |
| **Eş Dizimlilik (Collocation)** | 5 | %38.5 | `border=rengi`, `fill=rengi`, `methods=çeşitli`, `minimum=az` |
| **Anlamsal Kayma** | 5 | %38.5 | `layout=eklenti`, `panel=eklenti`, `monitor=olay`, `accessible=şimdiki` |
| **Özel İsim** | 2 | %15.4 | `accerciser=accerciser`, `dogtail=dogtail` |
| **Stopword Kalıntısı** | 1 | %7.7 | `actionable=değil` |

![Hata Analizi Grafiği](Hafta8_Hata_Analizi_Grafigi.png)

---