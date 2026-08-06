# تحويل تطبيق "حصن المسلم" إلى APK عبر Cordova

## 🚀 الطريقة الأسهل: بناء سحابي عبر GitHub (بدون تثبيت أي حاجة على جهازك)

المشروع فيه ملف جاهز `.github/workflows/build-apk.yml` بيخلي GitHub يبني الـ APK نيابة عنك مجانًا.

1. اعمل حساب مجاني على github.com لو معندكش.
2. اعمل Repository جديد (زر "+" فوق يمين الصفحة > New repository)، سمّيه مثلاً `hisn-almuslim`، واختار Public أو Private، واضغط Create.
3. من صفحة الـ Repository الجديد، دوس على "uploading an existing file" وارفع كل ملفات المشروع (أو اسحبهم بالماوس) بما فيهم مجلد `.github` بالكامل، واضغط Commit.
4. روح لتبويب **Actions** فوق الصفحة — هتلاقي عملية بناء بدأت تلقائيًا (اسمها "بناء تطبيق حصن المسلم").
5. استنى لحد ما تخلص (علامة ✔ خضرا)، بعدين دوس عليها، وهتلاقي تحت "Artifacts" ملف اسمه `hisn-almuslim-apk` — حمّله، هيكون ملف مضغوط جواه الـ APK جاهز.

مفيش أي تثبيت مطلوب على جهازك في الطريقة دي خالص — كل حاجة بتتم على سيرفرات GitHub المجانية.

---

## الطريقة التقليدية: البناء محليًا على جهازك

المشروع ده جاهز بالكامل (config.xml + www/index.html + package.json). محتاج بس تبنيه على جهازك، لأن بناء APK بيحتاج Android SDK و Java و Gradle، ودي مكوّنات تتثبت على جهازك مش ممكن تتحمّل من بيئتي هنا.

## المتطلبات (تتثبت مرة واحدة على جهازك)

1. **Node.js** (نسخة LTS): من nodejs.org
2. **Java JDK 17**: من adoptium.net
3. **Android Studio** (بيجيب معاه Android SDK و Gradle تلقائيًا): من developer.android.com/studio
   - بعد التثبيت، افتحه مرة واحدة عشان يحمّل الـ SDK، وسجّل مسار الـ SDK (Settings > Languages & Frameworks > Android SDK).
4. **متغيرات البيئة** (على ويندوز أو ماك/لينكس، حسب نظامك):
   ```
   ANDROID_HOME=<مسار SDK اللي سجلته فوق>
   JAVA_HOME=<مسار تثبيت JDK>
   ```
   وأضف `%ANDROID_HOME%\platform-tools` و `%ANDROID_HOME%\tools` إلى PATH.

## خطوات البناء

افتح Terminal/CMD في مجلد المشروع (اللي فيه هذا الملف) ونفّذ بالترتيب:

```bash
# 1) ثبّت Cordova CLI عالميًا (مرة واحدة بس على جهازك)
npm install -g cordova

# 2) ثبّت مكتبات المشروع
npm install

# 3) أضف منصّة أندرويد
cordova platform add android

# 4) ابنِ نسخة تجريبية (Debug) — تقدر تنصّبها على موبايلك مباشرة للتجربة
cordova build android

# الملف الناتج هيكون هنا:
# platforms/android/app/build/outputs/apk/debug/app-debug.apk
```

## لو عايز نسخة Release (موقّعة، جاهزة للنشر على Google Play)

```bash
cordova build android --release
```

بعدها هتحتاج توقّع الملف بمفتاح توقيع (keystore) خاص بيك:

```bash
# أنشئ مفتاح توقيع (مرة واحدة، واحفظه في مكان آمن)
keytool -genkey -v -keystore hisn-almuslim.keystore -alias hisn -keyalg RSA -keysize 2048 -validity 10000

# وقّع الملف
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore hisn-almuslim.keystore platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk hisn

# حاذي حجم الملف وحسّنه (اختياري لكن مستحسن)
zipalign -v 4 platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk hisn-almuslim.apk
```

## ملاحظات

- الأيقونة الافتراضية لسه مش متضافة؛ لو عايز أيقونة مخصصة، حط صورك في `res/android/icon/` بنفس الأسماء المذكورة في `config.xml` (drawable-ldpi-icon.png إلخ)، أو استخدم أداة زي https://icon.kitchen لتوليدها بكل الأحجام دفعة واحدة.
- ملف `www/index.html` هو تطبيقك بالكامل (حصن المسلم + القرآن الكريم + دعاء أدهم صابر) بدون أي تعديل.
- التطبيق شغال بالكامل أوفلاين، فمفيش داعي لصلاحيات إنترنت زيادة عن الافتراضي.
