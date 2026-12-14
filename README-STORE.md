# ZCargo — حزمة مصدر التطبيق لنشر Google Play

نسخة المصدر الكاملة لتطبيق ZCargo (Flutter) كما بُنيت في **build-25** (الكوميت `aac3ace`)، من غير مجلدات `.dart_tool` و`build` و`android/.gradle`، ومن غير أي ملف تاني اتشال.

## المتطلبات

- Flutter SDK (Dart `^3.14.0`)
- Java 17 و Android SDK (compileSdk حسب `android/app/build.gradle.kts`)
- اتصال إنترنت لأول `flutter pub get`

## خطوات البناء

```bash
flutter pub get
flutter build appbundle --release     # ملف AAB للنشر على Google Play
# أو
flutter build apk --release           # ملف APK للتجربة
```

المخرجات: `build/app/outputs/bundle/release/app-release.aab` و `build/app/outputs/flutter-apk/app-release.apk`.

## مفاتيح التوقيع

- الملف: `android/app/zcargo-release.jks` (alias: `zcargo`).
- كلمة السر داخل `android/app/build.gradle.kts` في `signingConfigs`.
- **مهم:** مفتاح الرفع (upload key) لازم يفضل محفوظ عندكم. لو ضاع، مش هتقدروا ترفعوا تحديثات لنفس التطبيق على Google Play.

## Firebase

- ملف `android/app/google-services.json` الموجود لسه بإعداد المشروع القديم (z-speed-test). الباكدج بقى `com.zcargo.app`، فمحتاج ملف google-services.json جديد مسجّل على الباكدج ده قبل أي build، وإلا الـGoogle Services plugin هيرفض البناء.
- مشروع Firebase: `z-speed-test`.
- محتاجين إضافة `nour.drmosh@gmail.com` بصفة **Editor** على المشروع من Firebase Console ← Project settings ← Users and permissions.

## حساب المراجعين (Google Play Console)

- الإيميل: `umaressayed+playreview@gmail.com`
- الباسورد: في Play Console ← App content ← App access، ومحفوظ في الخزنة عندنا.
- الحساب مفعّل على البرودكشن وجاهز للدخول مباشرة من غير أي رمز تحقق.

## سياسة الخصوصية

https://umar-essayed.github.io/zcargo-privacy/ (المصدر: `umar-essayed/zcargo-privacy`)

## معلومات عامة

- API: `https://zcargo-api.vercel.app`
- Supabase: `https://ckkyxqctcsbjknuxhobn.supabase.co` (المفتاح العام داخل `assets/config/app_config.json`)
- اسم التطبيق على المتجر: **ZCargo**
- اللغات: عربي وإنجليزي

---

## English (short)

Clean Flutter source of the ZCargo app at build-25 (`aac3ace`), without `.dart_tool`, `build` and `android/.gradle`. Build with `flutter pub get` then `flutter build appbundle --release`. The release keystore and its password live in `android/app/` — keep them safe, they are the upload key for this Play listing. Reviewer account: `umaressayed+playreview@gmail.com` (password in the Play Console listing).
