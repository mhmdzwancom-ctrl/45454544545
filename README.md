# آلة حاسبة برشلونة (مشروع APK)

هذا مشروع Android Studio جاهز يبني APK لتطبيق الآلة الحاسبة (WebView) باستخدام ملف `app/src/main/assets/calculator.html`.

## المتطلبات (على جهازك)
- Android Studio (أو Android SDK + JDK 17)
- اتصال إنترنت لأول مرة لتنزيل Gradle dependencies

## طريقة بناء APK (الأسهل عبر Android Studio)
1. افتح Android Studio
2. اختر **Open** وافتح المجلد:
   `calculator-apk`
3. انتظر حتى يخلص Gradle Sync
4. من القائمة: **Build > Build Bundle(s) / APK(s) > Build APK(s)**
5. بعد البناء، ستجد APK هنا:
   `app/build/outputs/apk/debug/app-debug.apk`

## تثبيت APK على الجوال
- انسخ ملف `app-debug.apk` إلى الهاتف وثبّته (فعّل "Install unknown apps" إذا طلب).

## ملاحظة
- هذا المشروع يستخدم WebView لعرض `calculator.html`.
- الصور مضمّنة داخل HTML (base64) لذلك التطبيق يعمل بدون إنترنت.
