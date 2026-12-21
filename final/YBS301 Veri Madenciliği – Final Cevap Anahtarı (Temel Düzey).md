# YBS301 Veri Madenciliği – Final Cevap Anahtarı (Temel Düzey)

Bu dosya [Final Soru Havuzu (Temel Düzey)](YBS301%20Veri%20Madencili%C4%9Fi%20%E2%80%93%20Final%20Soru%20Havuzu%20%28Temel%20D%C3%BCzey%29.md) için cevapları, kısa açıklamaları ve açık uçlu soruların puanlama ölçütlerini içerir.

## Kısım I – Hızlı cevap tablosu

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **1–10** | B | D | C | E | A | C | A | E | D | B |
| **11–20** | E | A | C | B | D | A | C | E | B | D |
| **21–30** | A | E | C | B | D | E | A | C | B | D |
| **31–40** | E | A | C | B | D | A | E | C | B | D |
| **41–50** | A | E | C | B | D | E | A | B | C | D |
| **51–60** | E | A | B | D | C | A | E | B | D | C |

Cevap dağılımı: A 12 · B 12 · C 12 · D 12 · E 12.

## Kısım I – Kısa açıklamalar

**1. B** — Memnuniyet düzeyleri sıralanabilir ama aralarındaki farklar eşit değildir. Diğerleri isimseldir.

**2. D** — Farklar anlamlıdır (10 °C ile 20 °C arası 10 derece), ama 0 °C "sıcaklık yok" demek değildir; bu yüzden "20 °C, 10 °C'nin iki katı sıcaktır" denemez.

**3. C** — (30 − 10) / (50 − 10) = 20 / 40 = 0,50.

**4. E** — (85 − 70) / 10 = 1,5. Öğrenci ortalamanın 1,5 standart sapma üstündedir.

**5. A** — En büyük mutlak değer 450; 450 / 10³ = 0,45 < 1 olduğundan j = 3.

**6. C** — Çocuğu olmayan birinin "en küçük çocuğunun yaşı" yoktur; bu bir veri hatası değil, anlamlı bir boşluktur. Ortalamayla doldurmak yanlış bilgi üretir.

**7. A** — KDD'nin ilk adımı, işin sorusunu ve başarı ölçütünü tanımlamaktır. Soru belli değilse hangi veriye, hangi yönteme ihtiyaç olduğu da belli olmaz.

**8. E** — Birim tutarsızlığı bir veri kalitesi sorunudur; temizleme/dönüştürme aşamasında tüm değerler tek birime çevrilir.

**9. D** — 800 × 0,25 = 200.

**10. B** — Ölçekleyici tüm veriyle `fit` edildiğinde test verisinin ortalama ve standart sapması eğitime karışır (veri sızıntısı). Önce bölünmeli, ölçekleyici yalnızca eğitim verisiyle `fit` edilmelidir.

**11. E** — `stratify=y`, örneğin %10 pozitif içeren bir veride hem eğitim hem test setinin yaklaşık %10 pozitif içermesini sağlar.

**12. A** — Şehirler arasında sıra yoktur. 1, 2, 3 diye kodlamak "İzmir, İstanbul'un üç katıdır" gibi anlamsız bir sıra/mesafe yaratır.

**13. C** — Test verisi "gelecekte gelecek yeni veri" gibi davranmalıdır; eğitimde öğrenilen ortalama/std ile yalnızca dönüştürülür.

**14. B** — `n_neighbors` KNN'de bizim seçtiğimiz bir ayardır. Sonunda `_` olan özellikler (`coef_`, `intercept_`, `cluster_centers_`, `labels_`) model eğitildikten sonra öğrenilen değerlerdir.

**15. D** — Test seti model seçiminde kullanılırsa artık "görülmemiş veri" olmaz ve iyimser sonuç verir. Seçim çapraz doğrulamayla yapılır, test seti en sonda bir kez kullanılır.

**16. A** — Precision = 40 / (40 + 20) = 40 / 60 ≈ 0,667.

**17. C** — Recall = 40 / (40 + 10) = 40 / 50 = 0,80.

**18. E** — Accuracy = (40 + 130) / 200 = 170 / 200 = 0,85.

**19. B** — F1 = 2 · 0,667 · 0,80 / (0,667 + 0,80) ≈ 1,067 / 1,467 ≈ 0,727. (A şıkkındaki 0,733 aritmetik ortalamadır.)

**20. D** — `[[TN, FP], [FN, TP]]` düzeninde TN = 90, FP = 10, FN = 5, TP = 45.

**21. A** — Pahalı hata FN (hastayı kaçırmak) olduğu için recall öncelikli olmalıdır.

**22. E** — Pahalı hata FP (normal e-postaya "spam" demek) olduğu için precision öncelikli olmalıdır.

**23. C** — Eşik düşünce model daha çok örneğe "pozitif" der: daha çok gerçek pozitif yakalanır (recall artar), ama yanlış alarmlar da artar (precision genellikle düşer).

**24. B** — Negatiflerin hepsi doğru bilinir (%95 accuracy), ama hiçbir pozitif yakalanmaz (recall = 0). Bu yüzden dengesiz veride accuracy tek başına yanıltıcıdır.

**25. D** — AUC = 0,5, modelin pozitifleri negatiflerden ayırma başarısının rastgele tahminle aynı olduğu anlamına gelir.

**26. E** — "Yanlış pozitif": model "pozitif" (hasta) demiş, ama bu yanlış (kişi sağlıklı).

**27. A** — FPR = 20 / (20 + 180) = 0,10. (D şıkkındaki 0,11, FP / TN hatasıdır.)

**28. C** — F1 = 2PR / (P + R), precision ile recall'un harmonik ortalamasıdır.

**29. B** — Eğitimde çok yüksek, testte belirgin biçimde düşük skor aşırı öğrenmenin (ezberlemenin) tipik işaretidir.

**30. D** — Eğitim ve test skorlarının ikisi de düşük ve birbirine yakın: model örüntüyü yeterince öğrenememiştir. Daha karmaşık bir model veya daha iyi özellikler denenebilir.

**31. E** — MAE = (|2| + |−4| + |6|) / 3 = 12 / 3 = 4.

**32. A** — R² = 0 olan bir model, her gözleme hedefin ortalamasını söyleyen basit modelden daha iyi değildir.

**33. C** — Hedef iki kategorili (evet/hayır) olduğu için sınıflandırmadır. A, B ve E sayısal tahmindir (regresyon); D etiketsiz gruplamadır (kümeleme).

**34. B** — Veri 5 kata bölünür; her turda 4 kat eğitim, 1 kat doğrulama olur. Model 5 kez eğitilir ve 5 skorun ortalaması alınır.

**35. D** — √((4 − 1)² + (6 − 2)²) = √(9 + 16) = √25 = 5.

**36. A** — |4 − 1| + |6 − 2| = 3 + 4 = 7.

**37. E** — Kümeleme denetimsiz öğrenmedir: hedef değişken yoktur, benzer gözlemler gruplanır. Sınıflandırma ise etiketli veriyle öğrenir.

**38. C** — K-Means'te küme sayısı kullanıcı tarafından verilir; dirsek ve silhouette yöntemleri bu seçime yardımcı olur.

**39. B** — Gelirdeki farklar yüz binlerce TL, yaştaki farklar onlarca yıldır. Ölçeklenmezse uzaklığı neredeyse yalnızca gelir belirler.

**40. D** — Inertia 1'den 3'e hızla düşer (900 → 400 → 180), 3'ten sonra düşüş çok yavaşlar (180 → 160 → 150). Dirsek k = 3'tedir.

**41. A** — Silhouette −1 ile 1 arasındadır; 1'e yakın değer, noktanın kendi kümesine yakın, diğer kümelere uzak olduğunu gösterir.

**42. E** — DBSCAN, hiçbir çekirdek noktanın komşuluğunda olmayan noktaları gürültü olarak işaretler ve −1 etiketini verir.

**43. C** — Recency, son alışverişten bu yana geçen gün sayısıdır; değerin küçük olması müşterinin yakın zamanda geldiğini gösterir.

**44. B** — Ekmek ve Süt birlikte 1, 3 ve 5. fişlerde geçer: 3 / 5 = 0,6.

**45. D** — Ekmek 4 fişte geçer (1, 2, 3, 5). Güven = 0,6 / 0,8 = 0,75.

**46. E** — Yumurta 2 fişte (2, 3) geçer ve ikisinde de Ekmek vardır: güven = 1. Lift = 1 / P(Ekmek) = 1 / 0,8 = 1,25.

**47. A** — Lift = 0,75 / P(Süt) = 0,75 / 0,8 ≈ 0,94 < 1. Ekmek alanların süt alma oranı (%75), genel süt alma oranından (%80) biraz düşüktür; pozitif bir ilişki yoktur.

**48. B** — Lift = 1 olduğunda birlikte görülme, iki ürün bağımsız olsaydı beklenecek düzeydedir.

**49. C** — Apriori ilkesi: seyrek bir kümenin her üst kümesi de seyrektir. Bu yüzden {Ekmek, Süt, Yumurta} fişlerde sayılmadan elenir.

**50. D** — {Süt, Yumurta} desteği 1/5 = 0,2. Süt → Yumurta: 0,2 / 0,8 = 0,25. Yumurta → Süt: 0,2 / 0,4 = 0,50. Güven simetrik değildir.

**51. E** — PCA, birbiriyle ilişkili çok sayıda değişkeni, varyansın büyük kısmını taşıyan daha az sayıda yeni bileşene dönüştürür.

**52. A** — Kümülatif: 0,50 → 0,80 → 0,90. Üç bileşen %90'a ulaşır.

**53. B** — PCA varyansa bakar. TL gibi büyük birimli bir değişkenin varyansı çok büyük olduğu için ölçekleme yapılmazsa ilk bileşen neredeyse yalnızca o değişkeni temsil eder.

**54. D** — Bileşenler birbirine diktir (ilişkisizdir); korelasyonları 0'dır.

**55. C** — PCA denetimsiz bir yöntemdir; yalnızca X'teki varyans yapısını kullanır, hedef değişkene bakmaz.

**56. A** — Rastgele orman, bootstrap örneklemleriyle bağımsız (paralel) eğitilen çok sayıda ağacın oylamasına dayanır; buna ek olarak her bölünmede özellikler rastgele seçilir.

**57. E** — Boosting'de modeller sırayla eğitilir; her yeni model, öncekilerin hata yaptığı örneklere (veya artıklara) odaklanır.

**58. B** — Hard voting'de her model bir oy verir; 2 "evet" oyu, 1 "hayır" oyunu yener.

**59. D** — (0,60 + 0,30 + 0,40) / 3 = 1,30 / 3 ≈ 0,43 < 0,5 → hayır.

**60. C** — Tek ağaç veriye çok duyarlıdır (yüksek varyans). Farklı ağaçların ortalaması bu oynaklığı azaltır; karşılığında yorumlanabilirlik azalır.

---

## Kısım II – Model cevaplar ve puanlama

Genel kural: Doğru formül + doğru yerine koyma, sonuç hatalı olsa bile puanın yarısını alır. Sonucu yorumlayan cümle istenen sorularda yorum yoksa o maddenin en fazla yarısı verilir.

### T1. Kredi kartı sahtekârlığı (15 puan)

a) TP = 45, FN = 15, FP = 30, TN = 210. **(2 p)**

b) **(8 p, her metrik 2 p)**
- Accuracy = (45 + 210) / 300 = 255 / 300 = **0,85**
- Precision = 45 / (45 + 30) = 45 / 75 = **0,60**
- Recall = 45 / (45 + 15) = 45 / 60 = **0,75**
- F1 = 2 · 0,60 · 0,75 / (0,60 + 0,75) = 0,90 / 1,35 ≈ **0,667**

c) **(5 p)** Model gerçek sahte işlemlerin %75'ini yakalıyor (recall), %25'ini kaçırıyor. "Sahte" dediği her 100 işlemden yaklaşık 60'ı gerçekten sahte (precision); 40'ı yanlış alarm.

### T2. scikit-learn çıktısını okuma (10 puan)

a) TN = 160, FP = 40, FN = 10, TP = 90. **(2 p)**

b) **(8 p, her metrik 2 p)**
- Accuracy = (160 + 90) / 300 = 250 / 300 ≈ **0,833**
- Precision = 90 / (90 + 40) = 90 / 130 ≈ **0,692**
- Recall = 90 / (90 + 10) = **0,90**
- F1 = 2 · 0,692 · 0,90 / (0,692 + 0,90) ≈ **0,783**

Matris düzeni yanlış okunup (ör. TP = 160 alınıp) hesaplar tutarlı yapılmışsa b) şıkkından en fazla 4 puan verilir.

### T3. Dört senaryo (10 puan, her biri 2,5 p: 1 p metrik + 1,5 p gerekçe)

a) **Recall.** Yasaklı maddeyi kaçırmak (FN) çok tehlikeli; yanlış alarmın bedeli yalnızca elle kontrol.
b) **Precision.** Her yanlış alarm (FP) 2.000 TL'lik boşa giden paket demek; gönderilen kişilerin gerçekten alıcı olması önemli.
c) **Recall.** SMS ucuz ve müşteriye zarar vermiyor; sahte işlemi kaçırmak (FN) ise para kaybı.
d) **Precision.** E-posta kullanıcıya gösterilmeden silindiği için normal bir e-postaya "spam" demek (FP) geri dönüşü olmayan bir kayıp.

### T4. Eşik seçimi (10 puan)

a) **0,3.** Hastalığı kaçırmak (FN) çok pahalı; recall en yüksek (0,90). Yanlış alarmlar ek testle elenebilir. **(4 p)**
b) **0,7.** Kampanya pahalı olduğu için yanlış kişilere harcama (FP) azaltılmalı; precision en yüksek (0,80). **(4 p)**
c) Eşik düşünce model daha çok örneğe "pozitif" der. Daha çok gerçek pozitif yakalanır (recall ↑), ama daha çok negatif de yanlışlıkla pozitif sayılır (FP ↑, precision ↓). **(2 p)**

Öğrenci a) için 0,5'i "dengeli" diye seçer ve senaryoya bağlı makul bir gerekçe yazarsa en fazla 2 puan.

### T5. Accuracy tuzağı (10 puan)

a) TP = 0, FN = 20, FP = 0, TN = 980. Accuracy = 980 / 1.000 = **0,98**; Recall = 0 / 20 = **0**. **(4 p)**
b) Model tek bir sahte işlemi bile yakalamıyor; amacı sahtekârlığı bulmak olan bir model için işe yaramaz. Yüksek accuracy yalnızca normal işlemlerin çok fazla olmasından geliyor. **(3 p)**
c) Herhangi ikisi: recall, precision, F1, ROC-AUC, karışıklık matrisi, (macro) ortalama F1. **(3 p)**

### T6. Elle K-Means (10 puan)

a) Merkez 4'e: 2, 4, 6 (uzaklıklar 2, 0, 2). Merkez 14'e: 14, 16, 18. (6 → 4'e uzaklık 2, 14'e uzaklık 8.) **(4 p)**
b) Yeni merkezler: (2 + 4 + 6) / 3 = **4**; (14 + 16 + 18) / 3 = **16**. **(4 p)**
c) Merkezler 4 ve 16 ile yeniden atama yapılırsa hiçbir nokta küme değiştirmez; atamalar değişmediği için algoritma durur (yakınsar). **(2 p)**

### T7. Çay ocağı fişleri (15 puan)

a) **(3 p)** Çay: 6/8 = **0,75** (1, 2, 3, 5, 7, 8) · Şeker: 5/8 = **0,625** (1, 2, 4, 5, 8) · Limon: 2/8 = **0,25** (2, 7) · Bisküvi: 3/8 = **0,375** (3, 6, 8).

b) **(4 p)** Şeker ve Çay birlikte: 1, 2, 5, 8 → destek = 4/8 = **0,50**. Güven = 0,50 / 0,625 = **0,80**. Lift = 0,80 / 0,75 ≈ **1,07**.

c) **(4 p)**
- Limon → Çay: birlikte 2, 7 → destek 0,25; güven = 0,25 / 0,25 = **1,00**; lift = 1 / 0,75 ≈ **1,33**.
- Bisküvi → Çay: birlikte 3, 8 → destek 0,25; güven = 0,25 / 0,375 ≈ **0,67**; lift = 0,67 / 0,75 ≈ **0,89**.

d) **(4 p)** En ilgi çekici kural **Limon → Çay**'dır (lift ≈ 1,33 en yüksek; limon alan herkes çay da almış). Ancak yalnızca **2 fişe** dayandığı için şans eseri olabilir; daha fazla veriyle doğrulanmalıdır. Şeker → Çay'ın desteği yüksektir ama lift'i 1'e çok yakındır (zayıf ilişki). Bisküvi → Çay'ın lift'i 1'in altındadır (pozitif ilişki yok). Fiş sayısı uyarısı yoksa en fazla 2 puan.

### T8. Normalleştirme (10 puan)

a) **(4 p)** (x − 20) / 40 → 20: **0** · 30: **0,25** · 40: **0,50** · 50: **0,75** · 60: **1**.
b) **(3 p)** z(20) = (20 − 40) / 14,14 ≈ **−1,41** · z(40) = **0** · z(60) ≈ **+1,41**.
c) **(3 p)** KNN ve K-Means uzaklığa dayanır. Değişkenlerin ölçekleri farklıysa (ör. yaş ve TL cinsinden gelir) büyük ölçekli değişken uzaklığı tek başına belirler. Ölçekleme her değişkene eşit söz hakkı verir.

### T9. PCA ile boyut indirgeme (10 puan)

a) **(3 p)** Kümülatif: 0,45 · 0,70 · 0,85 · 0,93 · 0,98 · 1,00.
b) **(3 p)** %80 için **3** bileşen (0,85); %90 için **4** bileşen (0,93).
c) **(4 p)** Ölçekleme: PCA varyansa bakar; büyük birimli değişkenler ölçeklenmezse bileşenleri ele geçirir (2 p). Dezavantaj (herhangi biri, 2 p): bileşenler yorumlanması zor yapay değişkenlerdir; hedef değişkene bakmadığı için sınıfları ayıran bilgiyi atabilir; atılan bileşenlerle bir miktar bilgi kaybolur.

### T10. Model karşılaştırma (10 puan)

a) **(4 p)** A aşırı öğrenmiş: eğitim (0,98) ile test (0,72) arasında büyük fark var, eğitim verisini ezberlemiş. C eksik öğrenmiş: hem eğitim hem test düşük ve birbirine yakın.
b) **(3 p)** **B**: test skoru en yüksek (0,83) ve eğitimle arasındaki fark küçük; iyi genelleme yapıyor.
c) **(3 p)** Herhangi ikisi: `max_depth` sınırlamak, `min_samples_leaf` / `min_samples_split` artırmak, budama yapmak, rastgele orman gibi bir topluluk yöntemi kullanmak, daha fazla veri toplamak.

### T11. Bagging ve boosting (10 puan)

a) **(6 p, her satır 2 p)**

| | Bagging | Boosting |
| --- | --- | --- |
| Eğitim sırası | Paralel, birbirinden bağımsız | Ardışık, her model öncekinden sonra |
| Odak | Her model farklı bir bootstrap örneklemiyle eğitilir | Her model öncekilerin hata yaptığı örneklere / artıklara odaklanır |
| Azalttığı hata | Varyans | Sapma (bias) |

b) **(2 p)** Bagging: rastgele orman (veya `BaggingClassifier`). Boosting: AdaBoost, gradient boosting, XGBoost.

c) **(2 p)** Hard voting: 0,55 ve 0,52 eşiğin üstünde → 2'ye 1 **churn**. Soft voting: (0,55 + 0,52 + 0,10) / 3 = 1,17 / 3 = 0,39 < 0,5 → **churn yok**. İki model kararsız sınırdayken üçüncü model çok emin olduğu için soft voting farklı sonuç verir.

---

## Örnek sınav formları

**Çoktan seçmeli (25 soru, her biri 2 puan)**

- **Form 1:** 1, 3, 6, 10, 13, 16, 17, 18, 19, 21, 24, 27, 29, 31, 35, 37, 40, 43, 44, 45, 46, 49, 52, 56, 59
- **Form 2:** 2, 4, 7, 9, 11, 14, 20, 22, 23, 25, 26, 28, 30, 32, 36, 38, 39, 41, 47, 48, 50, 53, 55, 57, 58
- **Form 3:** 5, 8, 12, 15, 16, 17, 19, 21, 22, 24, 33, 34, 35, 40, 42, 43, 44, 45, 47, 50, 51, 54, 59, 60, 1

**Açık uçlu (toplam 50 puan)**

- **Set A:** T1 (15) + T3 (10) + T6 (10) + T7 (15)
- **Set B:** T2 (10) + T4 (10) + T5 (10) + T8 (10) + T10 (10)
- **Set C:** T1 (15) + T7 (15) + T9 (10) + T11 (10)
