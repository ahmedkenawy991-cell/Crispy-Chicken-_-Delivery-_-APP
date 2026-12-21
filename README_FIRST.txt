CRISPY CHICKEN - ملف المشروع الكامل
====================================
اسم المستودع المطلوب على GitHub:  crispy-chicken-order

الروابط
- العملاء : https://ahmedkenawy991-cell.github.io/crispy-chicken-order/
- الأدمن  : https://ahmedkenawy991-cell.github.io/crispy-chicken-order/admin.html   (للموظفين فقط، لا تنشره)
- استعادة كلمة المرور: .../crispy-chicken-order/reset-password.html

محتويات الملف
1_UPLOAD_TO_GITHUB  ->  الملفات الأربعة التي تُرفع إلى جذر المستودع (لا تضعها داخل مجلد)
                         index.html, admin.html, reset-password.html, menu-config.json
2_SUPABASE_SQL      ->  لا تُرفع إلى GitHub. تُشغَّل في Supabase > SQL Editor
3_QR_AND_POSTER     ->  للنشر والطباعة. لا تُرفع إلى GitHub

الخطوات بالترتيب
A) GitHub
   1. غيّر اسم المستودع إلى crispy-chicken-order  (Settings > General > Repository name > Rename)
   2. ارفع الملفات الأربعة من 1_UPLOAD_TO_GITHUB إلى جذر المستودع، فوق الموجودة (Commit directly to main)
   3. Settings > Pages > Source: Deploy from a branch > main / (root) > Save
B) Supabase  (المشروع: fqekkciiqjjqleaymqer)
   1. Authentication > URL Configuration
      Site URL: https://ahmedkenawy991-cell.github.io/crispy-chicken-order/
      Redirect URLs: أضف https://ahmedkenawy991-cell.github.io/crispy-chicken-order/reset-password.html
   2. SQL Editor: إن كانت قاعدة البيانات منشأة سابقا (وهذا هو الوضع الحالي) فلا تعد تشغيل 01 و 02.
      - للمشروع الجديد فقط: شغّل 01 ثم 02 بهذا الترتيب.
      - 03_publish_menu_prices.sql : اختياري. الأسعار المعتمدة مدمجة داخل الموقع أصلا، وهذا السكربت ينشرها أيضا في قاعدة البيانات.
      - 04_make_admin_user.sql : غيّر البريد ثم شغّله إن لم يكن حساب الأدمن مضبوطا.
C) الاختبار قبل الإطلاق (من الجوال)
   1. افتح رابط العملاء في نافذة خاصة وتأكد أن Super Meal = 47 و Mega Meal = 105 و Strips Family = 79 و Snack Box = 15.
   2. أرسل طلب توصيل تجريبي: يجب أن يضاف 5 دراهم رسوم توصيل، ويُحفظ الطلب ثم يفتح واتساب.
   3. افتح الأدمن: يظهر الطلب بحالة جديد مع تنبيه صوتي. أكّده ثم حرّكه حتى تم التسليم.
   4. حاول تغيير حالة الطلب المسلَّم: يجب أن يُرفض.
   5. أرسل 6 طلبات متتالية بنفس رقم الجوال: السادس يُرفض.
   6. اطبع البوستر من 3_QR_AND_POSTER بعد نجاح الاختبار وجرّب مسح الكود بكاميرا الهاتف.
D) أوقف الموقع القديم: في المستودعات القديمة Settings > Pages > Unpublish site.

المعتمد في هذه النسخة
- أسعار 82 صنفا معتمدة (ملف menu-config.json) وصنفا Half Chicken مخفيان.
- رسوم التوصيل 5 دراهم للتوصيل فقط، وتظهر في السلة والرسالة والأدمن.
- صور الأصناف والحملات مدمجة داخل index.html، لا حاجة لمجلد صور.
- أمان: CSP، مكتبة Supabase بإصدار ثابت، حدود الإدخال والطلبات من الخادم، والطلب المغلق لا يُعاد فتحه.

ما زال معلّقا قبل الإطلاق النهائي
- التحقق من مجموع الطلب في الخادم (جدول أسعار معتمد).
- رابط تتبع بمعرّف عشوائي بدل بيانات الطلب داخل الرابط.
- تفعيل المصادقة الثنائية لحساب الأدمن، وتثبيت بصمة SRI لمكتبة Supabase.
