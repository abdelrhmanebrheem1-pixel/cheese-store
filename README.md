# CHEESE Restaurant & Food Store

متجر ومطعم عربي RTL على **Cloudflare Workers + D1** فقط (بدون Supabase/Firebase/R2). الصور تُضغط في المتصفح إلى WebP (حتى 1400–2200px) وتُخزَّن كـ BLOB في D1 وتُخدَم من `/img/:id` مع كاش طويل.

## 1) التثبيت
```bash
npm install
npx wrangler login
npx wrangler d1 create cheese-db      # انسخ database_id إلى wrangler.jsonc
npm run db:remote                     # تطبيق migrations/0001_init.sql (أو schema.sql)
```
## 2) الأسرار
```bash
npx wrangler secret put SESSION_SECRET   # نص عشوائي طويل (32+ حرفاً)
npx wrangler secret put SETUP_TOKEN      # رمز لمرة واحدة لإنشاء المدير
```
للتطوير المحلي: انسخ `.dev.vars.example` إلى `.dev.vars` ثم `npm run db:local && npm run dev`.

## 3) كلمة مرور المدير لأول مرة
افتح `/admin` ← تظهر خانة "رمز الإعداد": أدخل `SETUP_TOKEN` + اسم مستخدم + كلمة مرور (10+ أحرف). يعمل مرة واحدة فقط (عند عدم وجود أي مدير). كلمات المرور تُخزَّن PBKDF2-SHA256 + salt، والجلسة كوكي HttpOnly/Secure/SameSite=Strict موقّع HMAC.

## 4) النشر
```bash
npm run deploy
```
## 5) GitHub
```bash
git init && git add . && git commit -m "CHEESE" && git branch -M main
git remote add origin <repo-url> && git push -u origin main
```
ثم اربط المستودع بـ Cloudflare Workers Builds (أو انشر بـ `npm run deploy`).

## ابدأ بتهيئة المحتوى
من لوحة التحكم: إعدادات الموقع (الاسم، واتساب، صورة الواجهة، الارتفاع وطريقة العرض) ← الأقسام ← المنتجات ← مناطق التوصيل ← العروض. لا توجد بيانات تجريبية.

## قيود معروفة
- حد D1 للصف 2MB: الخادم يرفض صوراً > 1.5MB برسالة واضحة (والمتصفح يضغط تلقائياً قبلها).
- متصفحات لا تدعم ترميز WebP في canvas ترجع لـ PNG/JPEG.
- لا يوجد Rate limiting على الدخول/الطلبات: فعّل Cloudflare WAF Rate Limiting على `/api/admin/login` و`/api/orders`.
- "الأكثر طلباً" يُحسب من عدد الوحدات المطلوبة (يشمل الملغاة).
