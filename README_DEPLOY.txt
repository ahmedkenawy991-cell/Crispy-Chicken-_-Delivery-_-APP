CRISPY CHICKEN - نشر على مستودع جديد
=====================================
الاسم المقترح للمستودع:  Crispy-Chicken-_-Delivery-_-APP   (Public)

الروابط بعد النشر
- العملاء : https://ahmedkenawy991-cell.github.io/Crispy-Chicken-_-Delivery-_-APP/
- الإدارة : https://ahmedkenawy991-cell.github.io/Crispy-Chicken-_-Delivery-_-APP/admin.html
- استعادة كلمة المرور: https://ahmedkenawy991-cell.github.io/Crispy-Chicken-_-Delivery-_-APP/reset-password.html

الخطوات بالترتيب
1) GitHub > New repository > الاسم Crispy-Chicken-_-Delivery-_-APP > Public > Create.
2) ارفع هذه الملفات الأربعة إلى جذر المستودع (Add file > Upload files):
   index.html, admin.html, reset-password.html  (ولا حاجة لرفع ملفات SQL و README هنا).
3) Settings > Pages > Source: Deploy from a branch > Branch: main / (root) > Save.
   انتظر دقيقة حتى تظهر الصفحة، ثم افتحها بنافذة خاصة.
4) Supabase > Authentication > URL Configuration:
   - Site URL:  https://ahmedkenawy991-cell.github.io/Crispy-Chicken-_-Delivery-_-APP/
   - Redirect URLs: أضف  https://ahmedkenawy991-cell.github.io/Crispy-Chicken-_-Delivery-_-APP/reset-password.html
   (بدونها لن تصل رسالة استعادة كلمة المرور إلى الصفحة الصحيحة).
5) قاعدة البيانات لم تتغير: لا تعيد تشغيل ملفات SQL. تأكد فقط من وجود مشغّلين على الجدول:
   select tgname from pg_trigger where tgrelid='public.orders'::regclass and not tgisinternal;
6) اختبر: طلب تجريبي من الجوال > الأدمن يسمع التنبيه > تأكيد الطلب > تغيير الحالات.
7) بعد نجاح الاختبار، عطّل الموقع القديم: في المستودع القديم CRISPY-CHICKEN_
   Settings > Pages > Unpublish site (أو Settings > Danger Zone > Change visibility > Private).
   وحدّث أي باركود أو رسالة أو إعلان يحمل الرابط القديم.

ملاحظة: لا تضع رابط الإدارة في أي صفحة أو رسالة للعملاء.
