# CNC Plotter

مشروع جامعي مصغر، تصميم وتنفيذ جهاز CNC Plotter من الصفر للتحكم في الرسم باستخدام G-code.  
تم عرضه في المعرض الهندسي الخامس بجامعة تعز.

A small university project: Design and implementation of a CNC Plotter from scratch to draw using G-code.  
Presented at the 5th Engineering Exhibition, Taiz University.

## لقطات
- صورة الغلاف في `docs/images/hero.jpg`
- فيديو قصير للديمو (ضع رابط YouTube هنا)

## المزايا
- إطار ميكانيكي بسيط وسهل التصنيع من الخشب.
- محاور X و Y مدعومة بمحركات خطوة DVD/CD ودرايفرات L293D.
- حامل قلم قابل للتعديل مع تعويض ارتفاع القلم.
- دعم ملفات G-code للرسم التلقائي.
- القدرة على معايرة المحاور بدقة عالية.
- استخدام Arduino UNO كمتحكم مركزي بسيط.

## المواصفات
- مساحة العمل: 297 × 210 مم (A4)
- دقة الحركة: 0.1 مم
- سرعة قصوى: 50 مم/ثانية
- محركات خطوة: DVD/CD ×2
- محركات درايفر: L293D 
- متحكم: Arduino UNO
- حامل قلم مع زنبرك لتثبيت القلم
- الهيكل مصنوع من خشب وبقاية DVD/CD

## المكونات
- Arduino UNO
- L293D Motor Driver
- DVD/CD Stepper motors
- Servo motor
- Pen and spring
- Foam board / Cardboard 

## التوصيلات الكهربائية
- مخطط التوصيل في `docs/wiring/wiring.png`
- ترتيب دبابيس المتحكم في `docs/wiring/pins.pdf`

## البرمجيات
- برنامج GRBL 1.1f على Arduino UNO للتحكم بمحركات الخطوة.
- سكريبت إرسال ملفات G-code إلى CNC Plotter (Processing3.5.4).
- أمثلة ملفات G-code للرسم في مجلد `software/gcode_examples`.
- أدوات مساعدة لتحويل الصور أو الرسومات إلى G-code باستخدام Inkscape مع ملحق G-code.

## المعايرة والاختبارات
- Steps/mm: X=80، Y=80
- التسارع: 300 mm/s²
- السرعة القصوى: 50 mm/s
- اختبار مربع 100 مم في `tests/results/square_100mm.png`

## طريقة الاستخدام
1. توصيل الطاقة واليو اس بي.
2. فتح برنامج إرسال G-code.
3. تحميل ملف G-code.
4. بدء التشغيل ومراقبة المسار.

## النتائج في المعرض
- جناح قسم الميكاترونكس في جامعة تعز
- تفاعل كبير من الطلاب والزوار

## خارطة الطريق
- إضافة حامل ليزر منخفض القدرة
- إضافة مستشعر حد للمحاور
- تحسين حامل القلم

## الترخيص
MIT License

## تواصل
- LinkedIn: [https://www.linkedin.com/in/imran-ibrahim-alqadi-626572357?utm_source=share&utm+campaign=share_via&utm_content=profile&utm_medium=android_app]
- Email: imran.alqadi.mecha@gmail.com
