# SAM Calc – سجل التعديلات

- نقل رمز الجلسة من SharedPreferences إلى flutter_secure_storage مع ترحيل آمن للرمز القديم عند أول تشغيل.
- إزالة عرض أجسام أخطاء API الخام للمستخدم لتقليل تسرب تفاصيل الخادم.
- إضافة Idempotency-Key لطلبات الفواتير، مع الاحتفاظ بمعرف الطلب عند إعادة المحاولة داخل الشاشة نفسها.
- تعطيل Mixed Content في إعداد Capacitor.
- إضافة اعتماد flutter_secure_storage إلى pubspec.yaml.

ملاحظة: لم تتم مراجعة واعتماد المعادلات الهندسية بمقارنة مرجعية مستقلة، ولم يتم تشغيل Flutter analyzer أو بناء APK في هذه البيئة لعدم توفر Flutter SDK. يجب تنفيذ `flutter pub get`, `flutter analyze`, `flutter test` وبناء Debug/Staging قبل اعتماد الإصدار.
