# Online Shoppers Intention - End-to-End ML Projesi

**GitHub Repo Linki: https://github.com/Irmaksuvari/SaleScope ** 

Bu proje, e-ticaret ziyaretcilerinin bir oturum sonunda satin alma yapip yapmayacagini tahmin eden uctan uca bir makine ogrenmesi calismasidir. Proje; veri analizi (EDA), veri hazirlama, model egitimi, recall odakli optimizasyon ve Streamlit ile deployment katmanlarini birlikte icerir.

## 1) Proje Ozeti

- Problem tipi: Binary Classification
- Hedef degisken: Revenue (0 = satin alma yok, 1 = satin alma var)
- Ana hedef: Ozellikle satin alma ihtimali olan kullanicilari kacirmamaya odaklanmak (Recall iyilestirmesi)
- Final model ailesi: Gradient Boosting tabanli yaklasim
- Deployment: Streamlit arayuzu + model/pipeline artifact yukleme + tahmin gecmisi kaydi

## 2) Is Problemi

E-ticaret sitelerinde yuksek trafik olmasina ragmen tum kullanicilar donusume gitmez. Bu projede amac, kullanici davranis metriklerinden hareketle satin alma niyetini erken asamada tahmin ederek:

- Dogru kullaniciya dogru anda aksiyon almak
- Kampanya hedeflemesini guclendirmek
- Potansiyel gelir kaybini (False Negative) azaltmak

## 3) Kullanimda Olan Veri ve Ozellikler

Kaynak veri seti: Online Shoppers Intention

Temel sinyaller:
- Gezinme metrikleri: Administrative, Informational, ProductRelated ve ilgili sureler
- Davranis metrikleri: BounceRates, ExitRates, PageValues
- Baglam metrikleri: Month, VisitorType, TrafficType, Weekend, SpecialDay vb.

Feature engineering tarafinda uretilen kritik degiskenler:
- Total_Duration
- Engagement_Score
- Bounce_Exit_Ratio
- Returning_Visitor_Flag

Ayrica multicollinearity azaltimi icin bazi kolonlar pipeline asamasinda dusurulmustur.

## 4) Proje Akisi (End-to-End)

1. Data Understanding ve EDA
2. Data Preparation (pipeline + train/test split)
3. Coklu model egitimi ve karsilastirmasi
4. Recall odakli optimizasyon (SMOTE + threshold tuning)
5. Model artifactlerinin kaydi
6. Streamlit ile canli tahmin ve analiz gecmisi takibi

## 5) Klasor Yapisi

Ana calisma klasoru: final_makine

One cikan dizinler:
- final_makine/app.py: Streamlit uygulamasi
- final_makine/data/raw: Ham veri
- final_makine/data/processed: Temizlenmis veri
- final_makine/data/model_ready: Modele hazir train/test setleri
- final_makine/scripts: EDA, dataprep, model training ve optimizasyon scriptleri
- final_makine/models: Kaydedilmis model ve pipeline dosyalari
- final_makine/figures: Uretilen grafikler ve degerlendirme ciktlari
- final_makine/reports/markdown: Faz raporlari ve handoff dokumanlari
- final_makine/analysis_history: Streamlit tahmin gecmisi (CSV/SQLite)

## 6) Onemli Scriptler

- scripts/dataprep_pipeline.py
  - Feature engineering uygular
  - Train/test ayirir
  - Preprocessing pipeline olusturur ve kaydeder
  - Model-ready csv ciktisi uretir

- scripts/model_training.py
  - Coklu modeli egitir ve karsilastirir
  - En iyi modeli secer
  - final_model.pkl ve karsilastirma raporlarini yazar

- scripts/run_optimization.py (+ notebookler)
  - Recall odakli optimizasyon adimlari
  - SMOTE ve threshold denemeleri

## 7) Model Artifactleri

models klasorunde one cikan dosyalar:
- preprocessing_pipeline.pkl
- final_model.pkl
- optimized_production_model.pkl
- optimized_scaler.pkl
- threshold_config.json
- all_model_results.csv

Uygulama calisirken app.py tarafinda aktif olarak:
- model: models/final_model.pkl
- pipeline: models/preprocessing_pipeline.pkl
- threshold: models/threshold_config.json

## 8) Streamlit Uygulamasi (Deployment)

Uygulama ozellikleri:
- Tekil kullanici davranis metrikleri ile canli tahmin
- Ayarlanabilir threshold ile class karari
- Tahmin gecmisini CSV + SQLite olarak tutma
- Yonetici ozeti ve karar destek odakli arayuz

## 9) Kurulum

Not: Projede requirements.txt bulunmadigi icin asagidaki paketler manuel yuklenmelidir.

Onerilen temel paketler:
- pandas
- numpy
- scikit-learn
- imbalanced-learn
- joblib
- streamlit
- plotly
- matplotlib
- seaborn
- statsmodels
- prettytable
- nbformat
- ipython

Ornek kurulum:

```bash
pip install pandas numpy scikit-learn imbalanced-learn joblib streamlit plotly matplotlib seaborn statsmodels prettytable nbformat ipython
```

## 10) Nasil Calistirilir

### A) DataPrep

```bash
cd final_makine/scripts
python dataprep_pipeline.py
```

### B) Model Egitimi

```bash
cd final_makine/scripts
python model_training.py
```

### C) Uygulamayi Baslatma

```bash
cd final_makine
streamlit run app.py
```

## 11) Ciktilar ve Raporlar

- figures klasorunde model karsilastirma, confusion matrix, ROC/PR gibi grafikler
- reports/markdown klasorunde faz bazli analiz raporlari
- models klasorunde deploy edilebilir model/pipeline artifactleri

## 12) Is Etkisi

Proje sonucunda satin alma yapabilecek kullanicilari yakalama kapasitesi artirilmis, false negative riski azaltilmaya odaklanilmistir. Bu da retargeting, kampanya zamanlamasi ve gelir optimizasyonu gibi is hedeflerine dogrudan katkida bulunur.

## 13) Gelecek Gelistirmeler

- XGBoost/LightGBM ile ileri model karsilastirmasi
- Threshold secimini is maliyeti fonksiyonuna gore dinamiklestirme
- FastAPI tabanli REST servis deployment
- CI/CD ve otomatik model versiyonlama
