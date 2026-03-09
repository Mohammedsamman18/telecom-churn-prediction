# 📊 مشروع التنبؤ بمغادرة العملاء في قطاع الاتصالات
## Telecom Customer Churn Prediction Project

**جامعة الشام الخاصة - كلية الهندسة - قسم المعلوماتية**

---

### 📝 وصف المشروع (Project Description)
يهدف هذا المشروع إلى بناء نموذج تعلم آلي (Machine Learning) قادر على التنبؤ باحتمالية مغادرة العملاء (Churn) لشركة اتصالات بناءً على بياناتهم التاريخية وسلوكهم الشرائي. يعتبر التنبؤ بالمغادرة أمراً حيوياً لشركات الاتصالات لتقليل الخسائر وتحسين استراتيجيات الاحتفاظ بالعملاء.

This project aims to build a Machine Learning model capable of predicting the likelihood of customers leaving (Churn) a telecommunications company based on their historical data and purchasing behavior.

### 🛠️ التقنيات المستخدمة (Technologies Used)
- **اللغة:** Python 3.x
- **المكتبات الأساسية:** 
  - `Pandas` & `NumPy` لمعالجة البيانات.
  - `Matplotlib` & `Seaborn` للتمثيل البياني (EDA).
  - `Scikit-learn` لبناء وتقييم النماذج.
  - `Imbalanced-learn (SMOTE)` للتعامل مع البيانات غير المتوازنة.
  - `XGBoost`, `LightGBM`, `CatBoost` للنماذج المتقدمة.
  - `SHAP` لتفسير قرارات النموذج.

### 📂 هيكلية المشروع (Project Structure)
- `Telecom_Churn_Complete.ipynb`: الملف الأساسي الذي يحتوي على الكود والتحليلات.
- `telecom_churn.csv`: مجموعة البيانات المستخدمة (يجب توفرها لتشغيل الكود).
- `requirements.txt`: المكتبات المطلوبة لتشغيل المشروع.

### 🚀 مراحل العمل (Workflow)
1. **استكشاف البيانات (EDA):** تحليل الخصائص الديموغرافية والخدمات والعقود.
2. **معالجة البيانات (Preprocessing):** التعامل مع القيم المفقودة، وتحويل الميزات الفئوية (Encoding).
3. **موازنة البيانات:** استخدام تقنية **SMOTE** لزيادة عينات الفئة الأقلية.
4. **بناء النماذج:** تجربة 10 نماذج مختلفة (Logistic Regression, Random Forest, SVM, إلخ).
5. **التقييم:** مقارنة النماذج باستخدام Accuracy, Precision, Recall, F1-Score, و ROC-AUC.
6. **التجميع (Clustering):** استخدام K-Means لتقسيم العملاء إلى مجموعات.
7. **التفسير:** استخدام SHAP Values لفهم أهم الميزات المؤثرة على قرار المغادرة.

### 📈 النتائج الرئيسية (Key Results)
- حقق نموذج **SVM** مع تقنية **SMOTE** توازناً ممتازاً بين الدقة والاستدعاء (Recall).
- أظهرت التحليلات أن **نوع العقد (Contract)** و **مدة الاشتراك (tenure)** هما من أهم العوامل المؤثرة في قرار العميل بالمغادرة.

### ⚙️ كيفية التشغيل (How to Run)
1. قم بتحميل المستودع (Clone the repository).
2. قم بتثبيت المكتبات اللازمة:
   ```bash
   pip install -r requirements.txt
   ```
3. افتح ملف `Telecom_Churn_Complete.ipynb` باستخدام Jupyter Notebook أو Google Colab.

---
**إعداد:** طلاب قسم المعلوماتية - جامعة الشام الخاصة
