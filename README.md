# مقصّ — بناء ملف APK ونشره على GitHub

المشروع يحتوي على موقعك الأصلي (`index.html` المنسوخ من `montage-studio.html`) مع إعداد **Capacitor** وملف **GitHub Actions** لبناء ملف `app-debug.apk` تلقائياً على GitHub.

## خطوات الرفع على GitHub والحصول على APK

1. أنشئ مستودعاً جديداً (Repository) على GitHub باسم مثلاً `maqs-editor`.
2. ارفع محتويات مجلد `maqs-android` بالكامل إلى الفرع `main` (تأكد أن `index.html` و `package.json` و `capacitor.config.ts` و `.github/workflows/build-apk.yml` في الجذر).
3. افتح تبويب **Actions** في المستودع؛ سيبدأ workflow **Build Android APK** تلقائياً (أو اضغط **Run workflow**).
4. بعد انتهاء البناء، ادخل إلى التشغيل المكتمل ونزّل الملف من قسم **Artifacts** باسم `maqs-debug-apk` (`app-debug.apk`).
5. لنشر إصدار رسمي (Release) يحتوي على APK: ارفع وسم (Tag) مثل `v1.0.0` (`git tag v1.0.0 && git push origin v1.0.0`) ليُرفق APK تلقائياً في **Releases**.

## البناء محلياً (اختياري)

```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
