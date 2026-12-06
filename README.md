# تطبيق مذاكرتي (Flutter + Firebase)

## محتويات المشروع
- `lib/screens/login_screen.dart`: شاشة الدخول (طالب / مدرس مشرف بكود تجريبي 2026).
- `lib/screens/student_home_screen.dart`: رسائل المدرس + مؤقت بومودورو + قائمة مهام يومية.
- `lib/screens/teacher_admin_screen.dart`: لوحة تحكم المدرس لإرسال رسائل جماعية.
- `lib/services/notification_service.dart`: إعداد إشعارات Firebase واشتراك الجهاز في قناة `all_students`.
- `functions/index.js`: دالة Firebase Cloud Function لإرسال الإشعار لحظياً حتى والهاتف مغلق.
