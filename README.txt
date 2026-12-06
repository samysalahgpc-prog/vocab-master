مشروع Android Studio — متقن الكلمات الإنجليزية (2,263 كلمة)

=== الطريقة 1: بناء ملف APK أونلاين عبر GitHub (بدون أي برامج) ===
1. أنشئ مستودعاً جديداً (New Repository) على حسابك في GitHub.
2. فك ضغط هذا الملف، وارفع كل الملفات والمجلدات الموجودة بداخل VocabMasterAndroid (تأكد من وجود مجلد .github المخفي معها) إلى المستودع.
3. ادخل على تبويب Actions في صفحتك على GitHub، ستجد عملية البناء "Build Android APK" بدأت تلقائياً (أو اضغط Run workflow).
4. بعد دقيقتين ستظهر علامة صح خضراء؛ ادخل عليها وانزل للأسفل عند Artifacts واضغط على VocabMaster-APK لتحميل ملف app-debug.apk وتثبيته على موبايلك.

=== الطريقة 2: عبر Android Studio على الكمبيوتر ===
افتح مجلد VocabMasterAndroid في Android Studio ثم اختر Build -> Build APK(s).
