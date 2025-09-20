# دليل نشر تطبيق Open Lovable

## نظرة عامة
Open Lovable هو تطبيق Next.js يسمح بإنشاء تطبيقات React باستخدام الذكاء الاصطناعي. يمكن نشره على منصات متعددة.

## متطلبات النشر

### 1. حسابات الخدمات المطلوبة:
- **E2B**: للبيئات المعزولة لتنفيذ الكود - [التسجيل هنا](https://e2b.dev)
- **Firecrawl**: لاستخراج المحتوى من المواقع - [التسجيل هنا](https://firecrawl.dev)

### 2. مقدمي الذكاء الاصطناعي (مطلوب واحد على الأقل):
- **Anthropic Claude**: [الحصول على مفتاح API](https://console.anthropic.com)
- **OpenAI GPT**: [الحصول على مفتاح API](https://platform.openai.com)
- **Google Gemini**: [الحصول على مفتاح API](https://aistudio.google.com/app/apikey)
- **Groq**: [الحصول على مفتاح API](https://console.groq.com)

## النشر على Vercel (موصى به)

### 1. إعداد المشروع:
```bash
# استنساخ المشروع
git clone https://github.com/your-repo/open-lovable44
cd open-lovable44

# تثبيت التبعيات
npm install

# إنشاء ملف البيئة
cp .env.example .env.local
```

### 2. تكوين متغيرات البيئة:
قم بتحرير `.env.local` وأدخل مفاتيح API الخاصة بك:

```env
# مطلوب
E2B_API_KEY=your_e2b_api_key_here
FIRECRAWL_API_KEY=your_firecrawl_api_key_here

# اختياري (مطلوب واحد على الأقل)
ANTHROPIC_API_KEY=your_anthropic_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here

# اختياري - URL التطبيق للإنتاج
NEXT_PUBLIC_APP_URL=https://your-domain.vercel.app
```

### 3. اختبار محلي:
```bash
npm run build
npm run start
```

### 4. النشر على Vercel:

#### الطريقة الأولى: GitHub Integration
1. ادفع الكود إلى GitHub
2. اربط مستودع GitHub بـ Vercel
3. قم بتكوين متغيرات البيئة في لوحة تحكم Vercel
4. انشر

#### الطريقة الثانية: Vercel CLI
```bash
# تثبيت Vercel CLI
npm i -g vercel

# تسجيل الدخول
vercel login

# النشر
vercel --prod
```

## النشر على منصات أخرى

### Netlify:
1. أنشئ `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = ".next"

[build.environment]
  NODE_VERSION = "18"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Railway:
1. قم بالربط مع GitHub
2. اختر المستودع
3. قم بتكوين متغيرات البيئة
4. انشر

### DigitalOcean App Platform:
1. أنشئ `app.yaml`:
```yaml
name: open-lovable
services:
- name: web
  source_dir: /
  github:
    repo: your-username/open-lovable44
    branch: main
  run_command: npm start
  build_command: npm run build
  environment_slug: node-js
  instance_count: 1
  instance_size_slug: basic-xxs
  routes:
  - path: /
  envs:
  - key: NODE_ENV
    value: production
```

## تكوين النطاق المخصص

### 1. في Vercel:
- اذهب إلى Project Settings → Domains
- أضف نطاقك المخصص
- قم بتحديث DNS records

### 2. تحديث متغيرات البيئة:
```env
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

## استكشاف الأخطاء

### مشاكل البناء الشائعة:
1. **خطأ TypeScript**: تأكد من تثبيت جميع التبعيات
2. **خطأ مفاتيح API**: تحقق من صحة متغيرات البيئة
3. **خطأ الذاكرة**: زد حجم instance أو استخدم edge functions

### مراقبة الأداء:
- استخدم Vercel Analytics
- راقب استهلاك API limits
- تحقق من logs للأخطاء

## الأمان

### حماية مفاتيح API:
- لا تكشف مفاتيح API في الكود
- استخدم متغيرات البيئة فقط
- قم بتدوير المفاتيح دورياً

### CORS Settings:
قد تحتاج لتكوين CORS للـ APIs الخارجية حسب النطاق.

## الدعم والمساعدة

للحصول على المساعدة:
1. راجع [وثائق Next.js](https://nextjs.org/docs)
2. راجع [وثائق Vercel](https://vercel.com/docs)
3. تحقق من GitHub Issues للمشروع

---

تم إعداد هذا الدليل للمساعدة في نشر تطبيق Open Lovable بنجاح. تأكد من اتباع جميع الخطوات بعناية.