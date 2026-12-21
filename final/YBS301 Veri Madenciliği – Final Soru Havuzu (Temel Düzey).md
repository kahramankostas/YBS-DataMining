# YBS301 Veri Madenciliği – Final Soru Havuzu (Temel Düzey)

## Bu havuz nasıl kullanılır?

Bu havuz, ana final soru havuzunun **daha kolay bir sürümüdür**. Aynı konuları kapsar, ancak sorular çoğunlukla **tek adımlıdır**: bir formülü uygulamak, bir tabloyu okumak ya da bir kavramı basit bir senaryoya bağlamak yeterlidir. Önce bu havuzla temeli sağlamlaştırıp ardından ana havuzdaki daha zorlayıcı sorulara geçmeniz önerilir.

**Sınavın yapısı**

| Bölüm | Puan | Bu havuzdaki karşılığı |
| --- | --- | --- |
| Çoktan seçmeli test | 50 | Kısım I: 60 soru |
| Açık uçlu sorular | 50 | Kısım II: 11 soru (hesaplama, gerekçelendirme, yorumlama) |

**Kısım I'in konu dağılımı**

| Bölüm | Konu | Soru |
| --- | --- | --- |
| 1 | Veri hazırlama ve değişken tipleri | 1–8 |
| 2 | scikit-learn iş akışı ve veri sızıntısı | 9–15 |
| 3 | Sınıflandırma metrikleri | 16–28 |
| 4 | Aşırı/eksik öğrenme, doğrulama ve regresyon | 29–34 |
| 5 | Kümeleme ve RFM | 35–43 |
| 6 | Birliktelik kuralları | 44–50 |
| 7 | PCA | 51–55 |
| 8 | Topluluk öğrenmesi | 56–60 |

Cevaplar ve açık uçlu soruların puanlama ölçütleri ayrı dosyadadır: [Cevap Anahtarı (Temel Düzey)](YBS301%20Veri%20Madencili%C4%9Fi%20%E2%80%93%20Final%20Cevap%20Anahtar%C4%B1%20%28Temel%20D%C3%BCzey%29.md).

### Formül hatırlatma kartı

| Kavram | Formül |
| --- | --- |
| Min-maks | (x − min) / (maks − min) |
| z-skor | (x − ortalama) / standart sapma |
| Ondalık ölçekleme | x / 10ʲ (j: en büyük \|x\| değerini 1'in altına indiren en küçük tam sayı) |
| Accuracy | (TP + TN) / toplam |
| Precision | TP / (TP + FP) |
| Recall (TPR) | TP / (TP + FN) |
| F1 | 2 · P · R / (P + R) |
| FPR | FP / (FP + TN) |
| Öklid uzaklığı | √(Σ (xᵢ − yᵢ)²) |
| Manhattan uzaklığı | Σ \|xᵢ − yᵢ\| |
| Destek (X → Y) | X ve Y'nin birlikte geçtiği fiş sayısı / toplam fiş |
| Güven (X → Y) | Destek(X, Y) / Destek(X) |
| Lift (X → Y) | Güven(X → Y) / Destek(Y) |

scikit-learn'ün `confusion_matrix` çıktısında satırlar **gerçek**, sütunlar **tahmin**dir: `[[TN, FP], [FN, TP]]`.

---

# KISIM I – ÇOKTAN SEÇMELİ SORULAR

## Bölüm 1 – Veri Hazırlama ve Değişken Tipleri

1. Aşağıdaki değişkenlerden hangisi **sıralı (ordinal)** bir değişkendir?
   - A) Kan grubu (A, B, AB, 0)
   - B) Memnuniyet düzeyi (düşük, orta, yüksek)
   - C) Plaka kodu (01–81)
   - D) Doğum yeri
   - E) Ödeme yöntemi (kart, havale, nakit)

2. Hava sıcaklığı (°C) hangi tür değişkendir?
   - A) İsimsel
   - B) Sıralı
   - C) Oranlı
   - D) Aralıklı
   - E) İkili (binary)

3. Bir değişkenin değerleri 10, 20, 30 ve 50'dir. Min-maks normalleştirmesinden sonra 30 hangi değeri alır?
   - A) 0,60
   - B) 0,75
   - C) 0,50
   - D) 0,30
   - E) 0,25

4. Bir sınavın ortalaması 70, standart sapması 10'dur. 85 alan bir öğrencinin z-skoru kaçtır?
   - A) 15
   - B) 0,85
   - C) 8,5
   - D) −1,5
   - E) 1,5

5. Bir değişkenin değerleri −320 ile 450 arasındadır. Ondalık ölçeklemede j kaç olur ve 450 hangi değere dönüşür?
   - A) j = 3; 0,45
   - B) j = 2; 4,5
   - C) j = 3; 0,045
   - D) j = 1; 45
   - E) j = 4; 0,045

6. Bir müşteri tablosunda `en_kucuk_cocugun_yasi` sütunu, çocuğu olmayan müşterilerde boştur. Bu boşluk için hangisi doğrudur?
   - A) Rastgele eksik veridir; sütunun ortalamasıyla doldurulmalıdır
   - B) Hatalı veridir; bu satırlar silinmelidir
   - C) Uygulanamaz değerdir; ayrı bir kategoriyle işaretlenebilir
   - D) Aykırı değerdir; IQR yöntemiyle temizlenmelidir
   - E) Tekrarlı kayıttır; diğer satırlarla birleştirilmelidir

7. Bir banka "Elimizde 10 yıllık veri var, veri madenciliği yapalım" diyor, ancak hangi soruya cevap aradığını bilmiyor. KDD sürecinin hangi aşaması eksiktir?
   - A) Amacın tanımlanması
   - B) Modelin izlenmesi
   - C) Veri birleştirme
   - D) Modelin değerlendirilmesi
   - E) Sonuçların raporlanması

8. Bir tabloda `boy` sütununun bazı satırlarında 1,75 gibi metre, bazı satırlarında 175 gibi santimetre cinsinden değerler vardır. Bu sorun hangi adımda çözülür?
   - A) Boyut indirgeme
   - B) Özellik seçimi
   - C) Kümeleme
   - D) Örnekleme (veriden rastgele bir alt küme seçme)
   - E) Veri temizleme ve dönüştürme (birimleri eşitleme)

## Bölüm 2 – scikit-learn İş Akışı ve Veri Sızıntısı

9. 800 satırlık bir veri `train_test_split(X, y, test_size=0.25)` ile bölünüyor. Test setinde kaç satır olur?
   - A) 25
   - B) 600
   - C) 250
   - D) 200
   - E) 80

10. Bir analist önce tüm veriye `StandardScaler().fit_transform(X)` uyguluyor, sonra veriyi eğitim ve test olarak bölüyor. Bu iş akışındaki sorun nedir?
    - A) Sorun yoktur; ölçekleme her zaman bölmeden önce yapılır
    - B) Test verisinin ortalama ve standart sapması ölçekleyiciye sızmıştır
    - C) `StandardScaler` sınıflandırma problemlerinde kullanılamaz
    - D) Ölçekleme yalnızca test verisine uygulanmalıydı
    - E) `random_state` verilmediği için sonuç hatalıdır

11. `train_test_split` fonksiyonundaki `stratify=y` parametresinin amacı nedir?
    - A) Veriyi karıştırmadan bölmek
    - B) Test setini büyütmek
    - C) Eksik değerleri doldurmak
    - D) Aykırı değerleri silmek
    - E) Eğitim ve test setinde sınıf oranlarını korumak

12. `sehir` sütunu İstanbul, Ankara ve İzmir değerlerini alıyor. Bu sütun bir modele nasıl verilmelidir?
    - A) One-hot kodlama ile her şehir için ayrı bir 0/1 sütunu oluşturarak
    - B) İstanbul = 1, Ankara = 2, İzmir = 3 diye sayıya çevirip tek sütunda tutarak
    - C) Min-maks normalleştirmesi uygulayarak
    - D) z-skor normalleştirmesi uygulayarak
    - E) Sütunu silerek, çünkü metin içerir

13. Eğitim verisiyle `fit` edilmiş bir ölçekleyici test verisine nasıl uygulanmalıdır?
    - A) Test verisiyle yeniden `fit` edilerek
    - B) Test verisine `fit_transform` uygulanarak
    - C) Test verisine yalnızca `transform` uygulanarak
    - D) Hiç uygulanmayarak; test verisi ham bırakılır
    - E) Test verisi için ayrı bir ölçekleyici eğitilerek

14. Aşağıdakilerden hangisi bir **hiperparametredir** (modeli kurmadan önce bizim belirlediğimiz bir ayar)?
    - A) `coef_`
    - B) `n_neighbors`
    - C) `intercept_`
    - D) `cluster_centers_`
    - E) `labels_`

15. Test seti ne zaman kullanılmalıdır?
    - A) Her hiperparametre denemesinde, en iyi ayarı seçmek için
    - B) Eğitim verisi az geldiğinde eğitime eklemek için
    - C) Ölçekleyiciyi `fit` etmek için
    - D) En sonda, seçilen modeli bir kez değerlendirmek için
    - E) Hiçbir zaman; çapraz doğrulama yeterlidir

## Bölüm 3 – Sınıflandırma Metrikleri

**16–19. soruları aşağıdaki karışıklık matrisine göre cevaplayınız (pozitif sınıf: "hasta").**

| | Tahmin: Hasta | Tahmin: Sağlıklı |
| --- | --- | --- |
| **Gerçek: Hasta** | TP = 40 | FN = 10 |
| **Gerçek: Sağlıklı** | FP = 20 | TN = 130 |

16. Modelin precision değeri yaklaşık kaçtır?
    - A) 0,667
    - B) 0,800
    - C) 0,850
    - D) 0,400
    - E) 0,750

17. Modelin recall değeri kaçtır?
    - A) 0,667
    - B) 0,867
    - C) 0,800
    - D) 0,200
    - E) 0,750

18. Modelin accuracy değeri kaçtır?
    - A) 0,80
    - B) 0,70
    - C) 0,65
    - D) 0,90
    - E) 0,85

19. Modelin F1 skoru yaklaşık kaçtır?
    - A) 0,733
    - B) 0,727
    - C) 0,800
    - D) 0,667
    - E) 0,850

20. scikit-learn şu karışıklık matrisini veriyor: `[[90, 10], [5, 45]]`. FN (kaçırılan pozitif) sayısı kaçtır?
    - A) 90
    - B) 10
    - C) 45
    - D) 5
    - E) 15

21. Bir kanser tarama testinde hasta bir kişiyi kaçırmak, sağlıklı birini ek teste göndermekten çok daha pahalıdır. Öncelikle hangi metrik yüksek tutulmalıdır?
    - A) Recall
    - B) Precision
    - C) Accuracy
    - D) Inertia
    - E) Silhouette

22. Bir spam filtresinde en kötü hata, önemli bir iş e-postasının spam klasörüne düşmesidir (pozitif sınıf: spam). Öncelikle hangi metrik yüksek tutulmalıdır?
    - A) Recall
    - B) Accuracy
    - C) MAE
    - D) R²
    - E) Precision

23. Bir sınıflandırıcının karar eşiği 0,5'ten 0,3'e indiriliyor. Genellikle ne olur?
    - A) Precision artar, recall düşer
    - B) Precision da recall da artar
    - C) Recall artar, precision düşer
    - D) Hiçbir metrik değişmez
    - E) Accuracy her zaman 1'e çıkar

24. Bir test setindeki gözlemlerin %95'i negatiftir. Herkese "negatif" diyen bir modelin accuracy ve recall değerleri nedir?
    - A) Accuracy %5; recall 1
    - B) Accuracy %95; recall 0
    - C) Accuracy %95; recall %95
    - D) Accuracy %50; recall %50
    - E) Accuracy %100; recall 0

25. Bir modelin ROC-AUC değeri 0,50'dir. Bu ne anlama gelir?
    - A) Model mükemmel ayırt edicidir
    - B) Modelin precision değeri 0,50'dir
    - C) Modelin doğruluğu kesinlikle %50'dir
    - D) Model sınıfları yazı-tura atmaktan daha iyi ayıramıyor
    - E) Model tüm örneklere "pozitif" diyor

26. Bir hastalık testinde pozitif sınıf "hasta"dır. Aşağıdakilerden hangisi bir **yanlış pozitif (FP)** örneğidir?
    - A) Hasta birine "hasta" denmesi
    - B) Sağlıklı birine "sağlıklı" denmesi
    - C) Hasta birine "sağlıklı" denmesi
    - D) Testin hiç sonuç verememesi
    - E) Sağlıklı birine "hasta" denmesi

27. Bir modelde FP = 20 ve TN = 180'dir. Yanlış pozitif oranı (FPR) kaçtır?
    - A) 0,10
    - B) 0,20
    - C) 0,90
    - D) 0,11
    - E) 0,25

28. Precision ile recall'un **harmonik ortalaması** olan metrik hangisidir?
    - A) Accuracy
    - B) ROC-AUC
    - C) F1 skoru
    - D) Recall
    - E) Specificity

## Bölüm 4 – Aşırı/Eksik Öğrenme, Doğrulama ve Regresyon

29. Bir modelin eğitim doğruluğu 0,99, test doğruluğu 0,70'tir. Bu durum neyi gösterir?
    - A) Eksik öğrenme
    - B) Aşırı öğrenme
    - C) İdeal bir model
    - D) Kesin olarak veri sızıntısı
    - E) Ölçekleme hatası

30. Bir modelin eğitim doğruluğu 0,60, test doğruluğu 0,58'dir; benzer problemlerde 0,85'lik modeller kurulabildiği biliniyor. Bu durum neyi gösterir?
    - A) Aşırı öğrenme
    - B) Mükemmel genelleme
    - C) Veri sızıntısı
    - D) Eksik öğrenme
    - E) Test setinin bozuk olduğunu

31. Üç tahminin hataları (gerçek − tahmin) 2, −4 ve 6'dır. MAE kaçtır?
    - A) 1,33
    - B) 12
    - C) 6
    - D) 2
    - E) 4

32. Bir regresyon modelinin test setindeki R² değeri 0'dır. Bu ne anlama gelir?
    - A) Model, her gözleme ortalama değeri tahmin etmek kadar başarılıdır
    - B) Model kusursuz tahmin yapmaktadır
    - C) Model, hedefteki varyansın tamamını açıklar
    - D) Hesaplama hatası vardır, R² 0 olamaz
    - E) Hataların toplamı sıfırdır

33. Aşağıdakilerden hangisi bir **sınıflandırma** problemidir?
    - A) Bir evin satış fiyatını tahmin etmek
    - B) Yarınki hava sıcaklığını tahmin etmek
    - C) Bir müşterinin aboneliğini iptal edip etmeyeceğini (evet/hayır) tahmin etmek
    - D) Müşterileri hiçbir etiket kullanmadan alışkanlıklarına göre benzer gruplara ayırmak
    - E) Gelecek ayın satış tutarını tahmin etmek

34. 5 katlı çapraz doğrulamada model kaç kez eğitilir?
    - A) 1 kez; veri bir kez beşe bölünür
    - B) 5 kez; her kat bir kez doğrulama verisi olur
    - C) 5 kez; aynı kat her seferinde doğrulama verisidir
    - D) 25 kez
    - E) 10 kez

## Bölüm 5 – Kümeleme ve RFM

35. A(1, 2) ve B(4, 6) noktaları arasındaki Öklid uzaklığı kaçtır?
    - A) 7
    - B) 25
    - C) 4
    - D) 5
    - E) 3

36. Aynı noktalar arasındaki Manhattan uzaklığı kaçtır?
    - A) 7
    - B) 5
    - C) 4
    - D) 12
    - E) 3

37. Kümelemeyi sınıflandırmadan ayıran temel özellik hangisidir?
    - A) Kümeleme yalnızca sayısal bir değer tahmin eder
    - B) Kümeleme, etiketli veri olmadan çalışamaz; etiketleri tahmin etmeye çalışır
    - C) İki yöntem aynıdır, yalnızca adları farklıdır
    - D) Sınıflandırma hedef değişken kullanmaz
    - E) Kümeleme hedef değişken (etiket) olmadan çalışır

38. K-Means algoritmasındaki "k" neyi ifade eder?
    - A) Algoritmanın kendiliğinden bulduğu küme sayısını
    - B) İterasyon sayısını
    - C) Kullanıcının önceden belirlediği küme sayısını
    - D) En yakın komşu sayısını
    - E) Özellik sayısını

39. Müşterileri `yas` (20–70) ve `yillik_gelir` (50.000–2.000.000 TL) ile K-Means kullanarak kümelemeden önce ölçekleme yapmak neden gereklidir?
    - A) Algoritmanın daha hızlı çalışması için
    - B) Gelirin büyük sayıları uzaklığı baskılamasın diye
    - C) Ölçekleme küme sayısını otomatik belirlediği için
    - D) K-Means negatif değerlerle çalışamadığı için
    - E) Gerekli değildir; K-Means ölçekten etkilenmez

40. K-Means'in farklı k değerlerindeki inertia değerleri şöyledir: k = 1: 900 · k = 2: 400 · k = 3: 180 · k = 4: 160 · k = 5: 150 · k = 6: 145. Dirsek yöntemine göre hangi k seçilmelidir?
    - A) 1
    - B) 2
    - C) 6
    - D) 3
    - E) 5

41. Bir noktanın silhouette değeri 0,85'tir. Bu ne anlama gelir?
    - A) Nokta kendi kümesine iyi uyuyor, diğer kümelerden uzak
    - B) Nokta büyük olasılıkla yanlış kümededir ve başka bir kümeye taşınmalıdır
    - C) Nokta iki kümenin tam sınırındadır
    - D) Nokta gürültüdür
    - E) Veride yalnızca bir küme vardır

42. DBSCAN bir noktaya −1 etiketi veriyor. Bu ne anlama gelir?
    - A) Nokta en büyük kümededir
    - B) Nokta ilk bulunan kümededir
    - C) Nokta bir çekirdek noktadır
    - D) Nokta küme merkezidir
    - E) Nokta gürültüdür; hiçbir kümeye ait değildir

43. RFM analizindeki **R (Recency)** neyi ölçer?
    - A) Müşterinin toplam harcamasını
    - B) Müşterinin alışveriş sayısını
    - C) Son alışverişten bu yana geçen süreyi
    - D) Müşterinin yaşını
    - E) Müşterinin iade sayısını

## Bölüm 6 – Birliktelik Kuralları

**44–50. soruları aşağıdaki 5 fişe göre cevaplayınız.**

| Fiş | Ürünler |
| --- | --- |
| 1 | Ekmek · Süt |
| 2 | Ekmek · Yumurta |
| 3 | Ekmek · Süt · Yumurta |
| 4 | Süt |
| 5 | Ekmek · Süt |

44. {Ekmek, Süt} öğe kümesinin desteği kaçtır?
    - A) 0,8
    - B) 0,6
    - C) 0,75
    - D) 0,4
    - E) 3

45. **Ekmek → Süt** kuralının güveni kaçtır?
    - A) 0,60
    - B) 0,80
    - C) 0,94
    - D) 0,75
    - E) 1,00

46. **Yumurta → Ekmek** kuralının lift değeri kaçtır?
    - A) 1,00
    - B) 0,80
    - C) 0,40
    - D) 0,50
    - E) 1,25

47. **Ekmek → Süt** kuralının lift değeri ≈ 0,94'tür. Bu nasıl yorumlanır?
    - A) Ekmek alanlar, ortalama müşteriden biraz daha az süt alıyor
    - B) Ekmek ile süt arasında çok güçlü bir pozitif ilişki vardır
    - C) Lift 1'e yakın olduğu için kural kesinlikle doğrudur
    - D) Lift negatif olduğu için kural geçersizdir
    - E) Kuralın desteği düşük olduğu için lift hesaplanamaz

48. Bir kuralın lift değeri tam olarak 1 ise bu ne anlama gelir?
    - A) İki ürün arasında güçlü bir pozitif ilişki vardır
    - B) İki ürün birbirinden bağımsızdır
    - C) İki ürün birbirinin yerine kullanılır
    - D) İki ürün her zaman birlikte alınır
    - E) İki ürün hiçbir zaman birlikte alınmaz

49. Apriori çalıştırılırken {Süt, Yumurta} kümesinin seyrek (destek < min_destek) olduğu bulunuyor. {Ekmek, Süt, Yumurta} kümesi için ne söylenebilir?
    - A) Sık olabilir; mutlaka fişlerde sayılmalıdır
    - B) Kesinlikle sıktır
    - C) Kesinlikle seyrektir; sayılmadan elenir
    - D) Desteği 1'dir
    - E) Hiçbir şey söylenemez

50. **Süt → Yumurta** ve **Yumurta → Süt** kurallarının güvenleri sırasıyla kaçtır?
    - A) İkisi de 0,20
    - B) İkisi de 0,50
    - C) 0,50 ve 0,25
    - D) 0,25 ve 0,50
    - E) İkisi de 0,25

## Bölüm 7 – PCA

51. PCA'nın temel amacı nedir?
    - A) Mevcut özelliklerden yararlanarak bir hedef değişkeni tahmin etmek
    - B) Veride doğal kümeleri bulmak
    - C) Eksik değerleri doldurmak
    - D) Birliktelik kuralları üretmek
    - E) Varyansın çoğunu koruyarak değişken sayısını azaltmak

52. Bir PCA'da bileşenlerin açıklanan varyans oranları 0,50 · 0,30 · 0,10 · 0,06 · 0,04'tür. Varyansın en az %90'ını korumak için kaç bileşen gerekir?
    - A) 3
    - B) 2
    - C) 4
    - D) 5
    - E) 1

53. PCA'dan önce değişkenleri ölçeklemek neden önemlidir?
    - A) PCA yalnızca 0 ile 1 arasındaki değerlerle çalışabildiği için veriler bu aralığa alınmalıdır
    - B) Büyük birimli bir değişken varyansı ve bileşenleri ele geçirir
    - C) Ölçekleme daha çok bileşen üretilmesini sağlar
    - D) Ölçekleme yalnızca hesaplamayı hızlandırır
    - E) Önemli değildir; PCA ölçekten etkilenmez

54. PCA'da PC1 ile PC2 arasındaki korelasyon kaçtır?
    - A) 1
    - B) −1
    - C) 0,5
    - D) 0
    - E) Veriye göre değişir

55. PCA, hedef değişkeni (y) kullanır mı?
    - A) Evet, her zaman kullanır
    - B) Yalnızca sınıflandırma problemlerinde, sınıfları ayırmak için kullanır
    - C) Hayır; denetimsizdir
    - D) Yalnızca regresyon problemlerinde kullanır
    - E) Yalnızca test verisinde kullanır

## Bölüm 8 – Topluluk Öğrenmesi

56. Rastgele orman (Random Forest) hangi topluluk yöntemine dayanır?
    - A) Bagging: bootstrap örneklemlerle paralel eğitilen ağaçlar
    - B) Boosting: her biri öncekinin hatasını düzelten, sırayla eğitilen çok sayıda ağaç
    - C) Kümeleme
    - D) PCA
    - E) Birliktelik kuralları

57. Boosting yöntemlerinin temel fikri nedir?
    - A) Modelleri paralel ve birbirinden bağımsız eğitmek
    - B) Tek bir çok derin ağaç kurmak
    - C) Her düğümde rastgele özellik seçmek
    - D) Tüm modellerin tahminlerinin basit ortalamasını almak
    - E) Modelleri sırayla eğitip öncekinin hatalarına odaklanmak

58. Üç model bir müşteri için "churn: evet", "churn: evet" ve "churn: hayır" diyor. Hard voting sonucu nedir?
    - A) Hayır
    - B) Evet (2'ye 1 çoğunluk)
    - C) Belirlenemez
    - D) Beraberlik
    - E) Olasılıklar bilinmeden karar verilemez

59. Üç modelin bir müşteri için verdiği churn olasılıkları 0,60; 0,30 ve 0,40'tır (eşik 0,5). Soft voting sonucu nedir?
    - A) Evet, çünkü bir model 0,60 vermiştir
    - B) Evet; ortalama 0,60'tır
    - C) Hayır; ortalama 0,30'dur
    - D) Hayır; ortalama ≈ 0,43
    - E) Belirlenemez

60. Rastgele ormanın tek bir karar ağacına göre temel avantajı nedir?
    - A) Her zaman daha hızlı eğitilir, çünkü ağaçlar daha sığdır ve paralel çalışır
    - B) Tek ağaçtan daha kolay yorumlanır, çünkü tüm ağaçların kuralları tek listede birleşir
    - C) Ağaçların ortalaması varyansı azaltır, aşırı öğrenmeye daha dayanıklıdır
    - D) Mutlaka ölçeklenmiş veri gerektirir
    - E) Tek bir kural listesi üretir

---

# KISIM II – AÇIK UÇLU SORULAR

Sınavda bu sorulardan toplam 50 puanlık bir set seçilir (örnek setler cevap anahtarındadır). **İşlemlerinizi gösterin**; sonucu yorumlayan bir cümle yazmayı unutmayın.

## Tür A – Karışıklık Matrisi Hesaplama

**T1. Kredi kartı sahtekârlığı (15 puan)**

Bir sahtekârlık modelinin 300 işlemlik test sonuçları (pozitif sınıf: sahte):

| | Tahmin: Sahte | Tahmin: Normal |
| --- | --- | --- |
| **Gerçek: Sahte** | 45 | 15 |
| **Gerçek: Normal** | 30 | 210 |

a) TP, FN, FP ve TN değerlerini yazınız. (2 puan)
b) Accuracy, precision, recall ve F1 değerlerini hesaplayınız. (8 puan)
c) Model gerçek sahte işlemlerin ne kadarını yakalıyor? "Sahte" dediği işlemlerin ne kadarı gerçekten sahte? Birer cümleyle yazınız. (5 puan)

**T2. scikit-learn çıktısını okuma (10 puan)**

Bir churn modeli için scikit-learn şu çıktıyı veriyor (pozitif sınıf: 1 = churn):

```python
confusion_matrix(y_test, y_pred)
# [[160  40]
#  [ 10  90]]
```

a) TN, FP, FN ve TP değerlerini yazınız. (2 puan)
b) Accuracy, precision, recall ve F1 değerlerini hesaplayınız. (8 puan)

## Tür B – Precision mı, Recall mı?

**T3. Dört senaryo (10 puan)**

Aşağıdaki her senaryo için öncelikli metriğin **precision** mı yoksa **recall** mı olması gerektiğini yazınız ve bir cümleyle gerekçelendiriniz. (Her biri 2,5 puan)

a) Havalimanı güvenliğinde, bagajında yasaklı madde olan yolcuları belirleyen bir sistem. Şüpheli bulunan bagaj elle tekrar kontrol ediliyor.
b) Bir şirket, "kesin alıcı" olarak tahmin ettiği müşterilere tanesi 2.000 TL'lik ücretsiz ürün paketi gönderiyor.
c) Bir banka, sahte olabilecek kart işlemleri için müşteriye ücretsiz bir onay SMS'i gönderiyor.
d) Bir e-posta servisi, spam olarak işaretlediği e-postaları kullanıcıya göstermeden siliyor.

**T4. Eşik seçimi (10 puan)**

Bir modelin üç farklı eşikteki sonuçları:

| Eşik | Precision | Recall |
| --- | --- | --- |
| 0,3 | 0,45 | 0,90 |
| 0,5 | 0,62 | 0,75 |
| 0,7 | 0,80 | 0,50 |

a) Model ciddi bir hastalığı taramak için kullanılacaksa hangi eşiği seçersiniz? Neden? (4 puan)
b) Model pahalı bir kampanyanın hedef kitlesini seçmek için kullanılacaksa hangi eşiği seçersiniz? Neden? (4 puan)
c) Eşik düştükçe recall neden artar, precision neden düşer? Kısaca açıklayınız. (2 puan)

**T5. Accuracy tuzağı (10 puan)**

1.000 kart işleminin 20'si sahtedir. Bir stajyer, her işleme "normal" diyen bir model kuruyor ve "Modelimin doğruluğu %98!" diyor.

a) Bu modelin accuracy ve recall değerlerini hesaplayınız. (4 puan)
b) Bu modelin neden işe yaramadığını açıklayınız. (3 puan)
c) Bu tür dengesiz verilerde hangi metriklere bakılmalıdır? En az iki tanesini yazınız. (3 puan)

## Tür C – Kümeleme ve Birliktelik

**T6. Elle K-Means (10 puan)**

Tek boyutlu veri: 2, 4, 6, 14, 16, 18. K-Means k = 2 ile çalıştırılıyor; başlangıç merkezleri **4** ve **14**'tür.

a) Her noktayı en yakın merkeze atayınız. (4 puan)
b) Yeni merkezleri hesaplayınız. (4 puan)
c) Algoritma bir sonraki adımda durur mu? Neden? (2 puan)

**T7. Çay ocağı fişleri (15 puan)**

| Fiş | Ürünler | Fiş | Ürünler |
| --- | --- | --- | --- |
| 1 | Çay · Şeker | 5 | Çay · Şeker |
| 2 | Çay · Şeker · Limon | 6 | Bisküvi |
| 3 | Çay · Bisküvi | 7 | Çay · Limon |
| 4 | Şeker · Un | 8 | Çay · Şeker · Bisküvi |

a) Çay, Şeker, Limon ve Bisküvi'nin desteklerini hesaplayınız. (3 puan)
b) **Şeker → Çay** kuralının destek, güven ve lift değerlerini hesaplayınız. (4 puan)
c) **Limon → Çay** ve **Bisküvi → Çay** kurallarının güven ve lift değerlerini hesaplayınız. (4 puan)
d) Bu üç kuraldan hangisi bir kampanya için en ilgi çekicidir? Bu kurala ne kadar güvenilmelidir? Gerekçelendiriniz. (4 puan)

## Tür D – Veri Hazırlama, PCA, Model Seçimi ve Topluluk

**T8. Normalleştirme (10 puan)**

Beş çalışanın yaşları: 20, 30, 40, 50, 60 (ortalama = 40, standart sapma ≈ 14,14).

a) Beş değerin min-maks normalleştirmesini yapınız. (4 puan)
b) 20, 40 ve 60 yaşlarının z-skorlarını hesaplayınız. (3 puan)
c) KNN veya K-Means kullanılacaksa ölçekleme neden gereklidir? (3 puan)

**T9. PCA ile boyut indirgeme (10 puan)**

6 değişkenli, ölçeklenmiş bir veride PCA'nın açıklanan varyans oranları: 0,45 · 0,25 · 0,15 · 0,08 · 0,05 · 0,02.

a) Kümülatif açıklanan varyansı hesaplayınız. (3 puan)
b) Varyansın en az %80'ini ve en az %90'ını korumak için kaç bileşen gerekir? (3 puan)
c) PCA'dan önce neden ölçekleme yapılır? PCA'nın bir dezavantajını yazınız. (4 puan)

**T10. Model karşılaştırma (10 puan)**

| Model | Eğitim doğruluğu | Test doğruluğu |
| --- | --- | --- |
| A | 0,98 | 0,72 |
| B | 0,85 | 0,83 |
| C | 0,70 | 0,69 |

a) Hangi model aşırı öğrenmiş, hangisi eksik öğrenmiştir? Gerekçelendiriniz. (4 puan)
b) Hangi modeli seçersiniz? Neden? (3 puan)
c) A modeli tek bir karar ağacıysa aşırı öğrenmesini azaltmak için iki öneri yazınız. (3 puan)

**T11. Bagging ve boosting (10 puan)**

a) Bagging ile boosting'i (i) modellerin eğitilme sırası, (ii) her modelin neye odaklandığı ve (iii) azaltmaya çalıştıkları hata türü (sapma/varyans) açısından karşılaştırınız. (6 puan)
b) Her yöntem için birer algoritma örneği yazınız. (2 puan)
c) Üç modelin bir müşteri için churn olasılıkları 0,55; 0,52 ve 0,10'dur (eşik 0,5). Hard voting ve soft voting sonuçlarını bulunuz. (2 puan)
