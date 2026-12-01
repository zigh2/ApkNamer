# APK Namer (نسخة عربية مختصرة)

[English](README.md) · **العربية**

تطبيق أندرويد يعيد تسمية ملفات **APK و XAPK و APKM و APKS** بناءً على **محتواها الحقيقي**:
اسم التطبيق، اسم الحزمة، رقم الإصدار. مثال: `download (3).xapk` ← `Telegram v10.14.5 (5034).xapk`.

## المميزات
- يدعم APK وXAPK وAPKM وAPKS (وامتدادات APKX وASPK).
- **فحص عميق**: يكتشف الحزم حتى لو كان امتدادها `.zip` أو بلا امتداد.
- قالب تسمية قابل للتخصيص مع معاينة فورية، مثل `{name}< v{version}>< ({code})>`.
- لا يستبدل أي ملف موجود، ويحل تعارض الأسماء تلقائياً، ويدعم **التراجع** عن آخر دفعة.
- **لا يستخدم الإنترنت إطلاقاً**، وواجهته عربية وإنجليزية مع دعم كامل لاتجاه RTL.

## النشر التلقائي
رقم الإصدار في الملف [`VERSION`](VERSION). عند وصول إصدار جديد إلى `main` (مثلًا بمزامنة GitHub Zip Sync) يشغّل GitHub Actions الاختبارات،
ثم يبني APK مُصغَّراً (release) وينشره في صفحة Releases باسم يحمل الإصدار، مثل `ApkNamer-v1.12.apk`. يمكن أيضاً تشغيله يدوياً
من تبويب Actions، أو برفع ملف `ApkNamer-vX.Y.zip` إلى مجلد `incoming/`. آخر نسخة: `releases/latest`.
التفاصيل وإعداد التوقيع في [incoming/README.md](incoming/README.md).

## البناء
```bash
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## الصلاحيات
يطلب التطبيق صلاحية «الوصول إلى جميع الملفات» ليبحث في المجلدات ويعيد التسمية في مكانها.
لذلك يُوزَّع عبر GitHub وF-Droid وليس عبر Google Play.

للتفاصيل التقنية والمساهمة راجع [README.md](README.md) و[CONTRIBUTING.md](CONTRIBUTING.md).
