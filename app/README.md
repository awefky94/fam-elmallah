# تحديثات تطبيق «ري بشبيش»

التطبيق (من 45.0) بيقرا `manifest.json` ده كل ما يتفتح. لو `v` أكبر من النسخة اللي شغالة، بينزّل الملفات من `app/<v>/` ويحفظها على الموبايل ويتحدّث لوحده (على طول لو لسه فاتح، أو الفتحة الجاية).

- `v`: رقم نسخة الصفحات. الصفحات نفسها في فولدر بنفس الرقم (`app/46/main.html` …).
- `minApk`: أقل نسخة APK لازمة. لو التحديث محتاج APK جديد (الإشعارات أو الودجت)، زوّده، والتطبيق هيعرض «نزّلها» ويفتح `RaiBashbish.apk`.
- `note`: سطر بيظهر للناس مع التحديث.
- `RaiBashbish.apk`: آخر APK. رابط تنزيله للمشاركة: https://raw.githubusercontent.com/awefky94/fam-elmallah/main/app/RaiBashbish.apk

**نشر تحديث:** `python3 make_app.py <v> <apk> app/<v>` من مشروع canal-app ← انسخ الملفات الأربعة (من غير index.html) ← زوّد `v` في manifest.json ← commit وpush.
