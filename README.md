# MLproject
Machine learning for predicting e-commerce delivery delays and improving logistics performance.

# پیش‌بینی تأخیر در تحویل سفارش‌های تجارت الکترونیک با استفاده از یادگیری ماشین

معرفی پروژه

این پروژه با استفاده از روش‌های یادگیری ماشین و تحلیل داده، به پیش‌بینی تأخیر در تحویل سفارش‌ها، شناسایی مشکلات عملیاتی و ارائه راهکارهایی برای بهبود فرایند تحویل سفارش‌های تجارت الکترونیک می‌پردازد.

اهداف پروژه و روش‌های استفاده‌شده

# ۱. شناسایی زودهنگام سفارش‌های پرریسک

(Early Identification of High-Risk Orders)

* پاک‌سازی و پیش‌پردازش داده‌ها
* مهندسی و انتخاب ویژگی‌ها
* تقسیم زمانی داده‌ها (Temporal Data Split)
* یادگیری نظارت‌شده (Supervised Learning)
* طبقه‌بندی دودویی (Binary Classification)
* رگرسیون لجستیک (Logistic Regression)
* درخت تصمیم (Decision Tree)
* جنگل تصادفی (Random Forest)
* مدیریت عدم توازن کلاس‌ها (Class Weighting)
* تنظیم ابرپارامترها (Hyperparameter Tuning)
* بهینه‌سازی آستانه تصمیم‌گیری (Threshold Optimization)
* ارزیابی و مقایسه مدل‌ها
* شناسایی و اولویت‌بندی سفارش‌های پرریسک

# ۲. شناسایی مشکلات عملکرد فروشندگان و شرکت‌های حمل‌ونقل

(Identification of Seller and Carrier Performance Issues)

* تحلیل توصیفی (Descriptive Analysis)
* تحلیل تشخیصی (Diagnostic Analysis)
* تحلیل شاخص‌های کلیدی عملکرد (KPI Analysis)
* مقایسه با معیار مرجع (Benchmark Analysis)
* تحلیل مقایسه‌ای (Comparative Analysis)
* تحلیل جغرافیایی (Geographical Analysis)
* تحلیل گلوگاه‌های فرایند تحویل (Bottleneck Analysis)

# ۳. اطلاع‌رسانی پیشگیرانه به مشتریان درباره تأخیر احتمالی سفارش‌ها

(Proactive Customer Notification of Potential Delays)

* استفاده مجدد از مدل آموزش‌دیده
* تولید هشدار براساس امتیاز ریسک
* تولید خودکار پیام هشدار
* شبیه‌سازی سیستم اطلاع‌رسانی
* ارزیابی عملکرد هشدارها

# ۴. بهبود فرایند تحویل سفارش‌ها

(Order Delivery Process Improvement)

* تفسیرپذیری مدل (Model Interpretability)
* تحلیل اهمیت ویژگی‌ها (Permutation Feature Importance)
* تحلیل مشکلات و گلوگاه‌های عملیاتی
* ارائه راهکارهای بهبود مبتنی بر داده
* تعیین شاخص‌های ارزیابی راهکارهای پیشنهادی

مجموعه داده (Dataset)

در این پروژه از مجموعه داده عمومی تجارت الکترونیک برزیل استفاده شده است:

Brazilian E-Commerce Public Dataset by Olist

این مجموعه داده شامل ۹ فایل CSV حاوی اطلاعات سفارش‌ها، مشتریان، فروشندگان، محصولات، پرداخت‌ها، نظرات مشتریان و موقعیت‌های جغرافیایی است.

ابزارها و کتابخانه‌های استفاده‌شده

* Python
* Jupyter Notebook
* Visual Studio Code
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

معیارهای ارزیابی مدل

* Accuracy
* Precision
* Recall
* F1-Score
* F2-Score
* ROC-AUC
* Average Precision
* Confusion Matrix

ساختار پروژه

* data/ : مجموعه داده‌های اصلی
* outputs/ : نتایج و خروجی‌های پروژه
* project.ipynb : کدها، تحلیل‌ها و پیاده‌سازی پروژه
* README.md : مستندات و معرفی پروژه
* requirements.txt : کتابخانه‌های مورد نیاز

نحوه اجرای پروژه

۱. دریافت یا دانلود Repository پروژه.

۲. نصب کتابخانه‌های مورد نیاز از طریق فایل requirements.txt.

۳. باز کردن فایل project.ipynb در Jupyter Notebook یا Visual Studio Code.

۴. اجرای سلول‌های نوت‌بوک به ترتیب.

محدودیت‌های پروژه

* به دلیل نبود شناسه مستقل شرکت‌های حمل‌ونقل در مجموعه داده، تحلیل عملکرد حمل‌ونقل در سطح فرایند انجام شده است.
* سیستم اطلاع‌رسانی به مشتریان در سطح شبیه‌سازی پیاده‌سازی شده است.
* راهکارهای بهبود فرایند تحویل براساس تحلیل داده‌ها ارائه شده‌اند و اثربخشی آن‌ها در محیط عملیاتی ارزیابی نشده است.

هدف دانشگاهی

این پروژه در مقطع کارشناسی ارشد و در حوزه یادگیری ماشین، با تمرکز بر تحلیل پیش‌بینانه، مدیریت ریسک و بهبود فرایندهای لجستیک تجارت الکترونیک انجام شده است.
