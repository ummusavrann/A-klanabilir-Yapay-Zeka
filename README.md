# Açıklanabilir Yapay Zeka Çalışmaları

Bu repoda, açıklanabilir yapay zeka (Explainable AI - XAI) kapsamında iki farklı veri seti üzerinde gerçekleştirilen uygulamalı analizler yer almaktadır. Çalışmaların temel amacı, makine öğrenmesi modellerinin yalnızca performansını değil, aynı zamanda karar mekanizmalarının yorumlanabilirliğini incelemektir.

##  1. Steel Plates Faults – LIME & Fidelity Analizi

Bu çalışmada, çelik levha üretiminde oluşan hataların sınıflandırılması amacıyla Random Forest modeli kurulmuştur. Modelin karar yapısını açıklamak için LIME (Local Interpretable Model-Agnostic Explanations) yöntemi kullanılmıştır.

###  İçerik
- Veri seti: Steel Plates Faults (1941 gözlem, 34 değişken)
- Hedef değişken: Stains
- Model: Random Forest
- Açıklanabilirlik yöntemi: LIME
- Ek analiz: Fidelity (R²) değerlendirmesi

###  Bulgular
- Model yüksek doğruluk üretmesine rağmen “kara kutu” yapıdadır.
- LIME açıklamalarının fidelity değerleri çoğunlukla düşüktür.
- Bu durum, yerel açıklamaların her gözlem için güvenilir olmadığını göstermektedir.
- Bazı gözlemlerde daha yüksek fidelity elde edilerek açıklamaların güvenilirliği artmıştır.

##  2. Mammography Veri Seti – Model Karşılaştırma & XAI Analizi

Bu çalışmada, mamografi verileri üzerinde sınıflandırma problemleri ele alınmış ve farklı modellerin performansı ile açıklanabilirliği karşılaştırılmıştır.

###  İçerik
- Veri seti: Mammography (OpenML ID: 310)
- Değişkenler: 6 sayısal özellik
- Hedef değişken: İkili sınıflandırma (0 / 1)

###  Kullanılan Modeller
- Lojistik Regresyon
- Karar Ağacı
- Random Forest

###  Analizler
- Train/Test ayrımı (%80 / %20)
- Confusion Matrix ve performans ölçütleri
- Değişken önemliliği (DALEX – Permutation Feature Importance)
- Kısmi Bağımlılık Grafikleri (PDP)

###  Bulgular
- Random Forest modeli daha dengeli performans göstermiştir.
- Lojistik regresyon daha yorumlanabilir ancak azınlık sınıfta zayıf kalmıştır.
- Karar ağacı modeli sınırlı duyarlılık göstermiştir.
- PDP analizleri, modellerin aynı değişkenlere farklı tepkiler verdiğini ortaya koymuştur.

##  Genel Değerlendirme

- Yüksek performanslı modeller her zaman yüksek açıklanabilirlik sunmamaktadır.
- Açıklanabilirlik yöntemlerinin güvenilirliği veri ve modele bağlı olarak değişmektedir.
- Ağaç tabanlı modeller doğrusal olmayan ilişkileri daha iyi yakalar.
- Lojistik regresyon daha yorumlanabilir sonuçlar sunar.

