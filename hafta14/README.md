# 14. Hafta (Son Ders): Boyut İndirgeme (PCA), Topluluk Öğrenmesi ve Sahada Model Yönetimi

Bu klasör, **YBS 301 Veri Madenciliği** dersinin son haftasına (30 Aralık 2026) ait kapsamlı ders sunumunu ve uygulamalı Jupyter Notebook defterini içermektedir. Bu son derste müfredatta ve final soru havuzunda yer alıp sınıf sunumu yapılmayan üç kritik halka tamamlanmakta ve 14 haftalık KDD yolculuğu özetlenmektedir.

---

## 📌 Hafta İçeriği & Materyaller

* 📑 **Ders Sunumu (28 Slayt):** [YBS301_Son_Ders_PCA_Topluluk_ve_Kapanis.pptx](YBS301_Son_Ders_PCA_Topluluk_ve_Kapanis.pptx)
* 📓 **Uygulama Defteri:** [07_pca_ve_topluluk.ipynb](07_pca_ve_topluluk.ipynb)
* 📖 **İlgili Çalışma Notları:**
  * [Calisma_Notlari/06.md](../Calisma_Notlari/06.md) — Boyut İndirgeme ve Temel Bileşenler Analizi (PCA)
  * [Calisma_Notlari/07.md](../Calisma_Notlari/07.md) — Topluluk Öğrenmesi (Random Forest, Gradient Boosting, Voting, Stacking)
* 📝 **Final Hazırlık Bağlantısı:** [Final Soru Havuzu (Temel Düzey)](../final/YBS301%20Veri%20Madencili%C4%9Fi%20%E2%80%93%20Final%20Soru%20Havuzu%20%28Temel%20D%C3%BCzey%29.md) — Bölüm 7 (Soru 51–55 & T9) ve Bölüm 8 (Soru 56–60 & T11)

---

## 🎯 İşlenen Konular

1. **Boyut İndirgeme ve Temel Bileşenler Analizi (PCA):** Boyut laneti, Özellik Seçimi vs. Özellik Çıkarımı, PCA sezgisi ve ortogonallik (`corr(PC1, PC2) = 0`), 4 adımda PCA, ölçekleme zorunluluğu, Scree grafiği ve kümülatif varyans eşikleri, sızıntısız `Pipeline`, bileşen yükleri ve PCA'nın sınırları.
2. **Topluluk Öğrenmesi (Ensemble Learning):** Kalabalığın bilgeliği, Sapma–Varyans Dengesi (Bias–Variance Tradeoff), Bagging (Bootstrap, %36,8 Out-of-Bag, Random Forest), Boosting (AdaBoost, Gradient Boosting artıkları, `learning_rate` ↔ `n_estimators` takası, Early Stopping, XGBoost/LightGBM/CatBoost), Hard vs. Soft Voting, Stacking ve `feature_importances_` vs. `permutation_importance`.
3. **KDD 5. Aşama & YBS Sorumluluğu:** Sahada model izleme (Data Drift & Concept Drift), KVKK, algoritmik yanlılık, açıklanabilirlik (XAI) ve 14 haftanın büyük resmi.
