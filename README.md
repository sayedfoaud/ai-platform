# منصة ذكاء اصطناعي متكاملة — All-in-One AI Platform

منصة SaaS بواجهة محادثة (عربي RTL / إنجليزي) تفهم طلب المستخدم وتنفّذه فعليًا: صور، فيديو، موسيقى، سيناريوهات، ملفات ومستندات، ومهام برمجية — مع نظام اشتراكات ونقاط ولوحة أدمن كاملة.

## ما في هذا المستودع

هذا المستودع يحتوي **وثيقة المعمارية وملفات النشر** للمنصة:

- `docs/ai-platform-architecture.md` — وثيقة المعمارية الكاملة (المكونات، قاعدة البيانات، سجل النماذج والتراخيص، خطة الاشتراكات، تقدير التكلفة).
- `docker-compose.yml` — تشغيل كل الخدمات: الواجهة، الـ API، الـ Workers، PostgreSQL، Redis، و ComfyUI (GPU).
- `.env.example` — كل متغيرات البيئة المطلوبة (بقيم مكانية فقط — لا مفاتيح حقيقية هنا أبدًا).

**ملاحظة مهمة:** كود التطبيق نفسه يعمل حاليًا داخل بيئة Muse (نسخة حية مكتملة المراحل الثماني). هذا المستودع يجهّز النشر المستقل؛ تضاف مجلدات الكود (`frontend/` و `api/` و `worker/`) هنا عند نقل التطبيق إلى استضافة خاصة.

## المكونات

| الطبقة | التقنية |
|---|---|
| الواجهة | Next.js 14 + React + Tailwind (RTL) |
| الـ API | Python FastAPI + Pydantic |
| قاعدة البيانات | PostgreSQL 16 |
| قوائم الانتظار | Redis + Celery |
| التخزين | S3-compatible (R2 / S3) |
| محرك GPU | ComfyUI + Diffusers + FFmpeg |
| الدفع | Paymob (مصر) + Stripe (دولي) |

## النماذج (بعد التحقق من التراخيص — ديسمبر 2026)

- الصور: **FLUX.1 [schnell]** (Apache 2.0) افتراضيًا، SDXL و SD 3.5 كبدائل.
- الفيديو: **Wan 2.1 / 2.2** (Apache 2.0) افتراضيًا، LTX-2.5 و CogVideoX-2B كبدائل.
- FLUX.1 [dev] **مستبعد** من الاستخدام التجاري (ترخيص BFL غير تجاري).

## النشر بـ Docker Compose

```bash
cp .env.example .env
# املأ المفاتيح في .env (مفاتيح Paymob/Stripe من حساب التاجر، ومفتاح Gemini/Hugging Face اختياري)
docker compose up -d
```

- الواجهة: `http://localhost:3000`
- الـ API: `http://localhost:8000`
- ComfyUI (مع GPU): `http://localhost:8188` — فعّل الـ profile بالأمر `docker compose --profile gpu up -d`

## حدود صريحة

1. توليد فيديو AI حقيقي بجودة عالية يحتاج GPU أو API مدفوعًا.
2. بوابات الدفع تحتاج حساب تاجر باسم المالك (Paymob/Stripe).
3. بدون GPU، تعمل المنصة بالـ APIs المجانية (Pollinations / Hugging Face / Gemini) + تحريك المتصفح كبديل مضمون.
