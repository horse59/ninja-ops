# Ninja Ops - Captain Performance Dashboard

نظام تحليل أداء الكباتن بالذكاء الاصطناعي.

## 📋 خطوات النشر على Vercel

### 1. إنشاء حساب GitHub
- اذهب إلى github.com وسجّل حساب جديد

### 2. رفع المشروع على GitHub
- في صفحة GitHub اضغط زر "+" ثم "New repository"
- اسم المشروع: `ninja-ops`
- اضغط "Create repository"
- ارفع كل ملفات هذا المشروع

### 3. الحصول على مفتاح Anthropic API
- اذهب إلى console.anthropic.com
- سجّل حساب وأنشئ API key
- احفظ المفتاح (يبدأ بـ `sk-ant-...`)

### 4. النشر على Vercel
- اذهب إلى vercel.com
- سجّل دخول بحساب GitHub
- اضغط "Add New" → "Project"
- اختر مشروع `ninja-ops`
- في "Environment Variables" أضف:
  - Name: `ANTHROPIC_API_KEY`
  - Value: مفتاحك من Anthropic
- اضغط "Deploy"

✅ بعد دقيقة راح يطلعلك رابط مثل: `ninja-ops.vercel.app`
