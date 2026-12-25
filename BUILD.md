# hyundai-guide — بناء التطبيق

تطبيق أندرويد أوفلاين بالعربي: أعطال هيونداي الشائعة وإصلاحها، علب الفيوزات لكل موديل، وأماكن الحساسات ووحدات التحكم.
كل جدول وصورة وموقع حساس في التطبيق معاه **المصدر ورقم الصفحة ونوع المصدر** (رسمي / منتدى / يوتيوب / تيليجرام / تيك توك / غيره) ظاهرين على الشاشة.

## الملفات في الريبو
- `hyundai-guide-src-a.tar.gz` — كود التطبيق كامل (`app/`: `assets/www` الويب أوفلاين + الصور + `AndroidManifest.xml` + `MainActivity`).
- `hyundai-guide-src-b.tar.gz` — البيانات والسكربتات: `data/` (مصدر البيانات JSON)، `tools/` (سكربتات البناء والاستخراج)، `build_apk.sh`، `STATUS.md` (سجل كل إصدار منشور بالـsha256).

## البناء في ٥ خطوات
```bash
# ١. فك الأرشيفين في مجلد واحد
mkdir -p ~/hyundai && cd ~/hyundai
tar xzf hyundai-guide-src-a.tar.gz && tar xzf hyundai-guide-src-b.tar.gz

# ٢. أدوات أندرويد: build-tools (aapt2/d8/zipalign/apksigner) + android.jar (API 34) + JDK 17
#    المكان المتوقع في build_apk.sh:  /workspace/sdk/android-14 (build-tools)  و  /workspace/sdk/android-34/android.jar  و  /tmp/jdk/jdk-17.0.9+9
#    (أي مسار تاني: عدّل SDK/BT/AJ في أول build_apk.sh)

# ٣. (لو البيانات اتغيرت) أعد توليد data.js من data/
python3 tools/build_app_data.py

# ٤. ابني ووقّع
export KS_PASS='<كلمة سر الـkeystore>'   # مطلوبة للتوقيع
bash build_apk.sh                        # الناتج: dist/hyundai-guide-1.0.apk

# ٥. غيّر رقم الإصدار قبل كل بناء
#    app/assets/www/app.js  →  var VER = '5.xxx'
#    app/AndroidManifest.xml →  versionCode="NNN" و versionName="5.xxx"
```

## إضافة موديل جديد
1. افتح `data/sensors_by_model.json` — كل موديل فيه: `title`, `source_url`, `images[]` (`{src,cap,srctype,label}`), `items[{en,ar,loc,src}]`، واختياري `note`.
2. حط الصور في `app/assets/www/img/sens/` واكتب مسارها النسبي في `src`.
3. `srctype` لازم يكون واحد من: `official` / `forum` / `youtube` / `telegram` / `tiktok` / `other` — بيظهر كشيب على الشاشة.
4. أضف صفوف الجدول في `items` بنفس الشكل، وكل صف لازم `src` فيه اسم الدليل ورقم الصفحة.
5. `python3 tools/build_app_data.py` ثم `bash build_apk.sh`.

## قواعد ثابتة
- ممنوع رقم على الشاشة مش محسوب من الداتا. العدادات بتتحسب من الملفات وقت البناء.
- ممنوع جدول من غير مصدر ورقم صفحة. لو الدليل مش ناشر الجدول، يتكتب ده صريح مع رقم الصفحة.
- الجداول المستخرجة آليًا لازم تتراجع بصريًا من صورة الصفحة قبل النشر (السكربتات بتسقط صفوف).
- النسخ الأمريكية من الأدلة تختلف عن الفئات المصرية — لازم تحذير ظاهر.
- **مفتاح التوقيع (`keys/ks.jks`) مش في الريبو ومش هينفع يتحط هنا.** من غيره التطبيق الجديد مش هيتثبت فوق القديم (أندرويد يرفض تحديث بتوقيع مختلف) — لازم ياخده الوكيل الجديد من صاحب الجهاز بشكل خاص.

## اللينك الدائم للتحميل
https://github.com/rafiq-almuslim-app/hyundai-guide/releases/latest/download/hyundai-guide.apk
(كل إصدار بيتنشر كـtag جديد واسم الأصل ثابت `hyundai-guide.apk` — عشان اللينك يفضل شغال)

## من وين أدوات أندرويد (لو البيئة اتغيرت)
- build-tools 34: من مستودع جوجل `https://dl.google.com/android/repository/build-tools_r34-linux.zip` (فك الضغط → فيه `aapt2`, `d8`, `zipalign`, `apksigner`).
- `android.jar` (API 34): من `platform-34` في نفس المستودع (`platform-34_r03.zip` → `android.jar`).
- JDK 17 (Adoptium/Temurin) — مطلوب لـ `javac` و `keytool`.
- السكربت `build_apk.sh` بيفترض: `/workspace/sdk/android-14` = build-tools، `/workspace/sdk/android-34/android.jar`، `/tmp/jdk/jdk-17.0.9+9`. عدّل المسارات لو مختلفة.
