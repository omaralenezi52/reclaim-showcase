# 🔎 ReClaim · منصة المفقودات الذكية

> نظام ذكي للمفقودات والموجودات في الحرم الجامعي، بُني بطبقتين: **Agentic AI Workflow** على **Make.com**، و**باك إند حقيقي (Node.js)** يستخدم **Claude** بمخرجات منظمة لتصنيف البلاغات ومطابقتها تلقائيًا مع المعثورات.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 المشكلة

في أي جامعة، الأغراض المفقودة تُدار بطريقة بدائية: ورقة على لوحة إعلانات، أو رسالة في قروب، أو سؤال لحارس المبنى. ما فيه تصنيف ولا مطابقة ولا متابعة. ReClaim يحوّل كل بلاغ إلى **تذكرة ذكية**: يفهمها الذكاء الاصطناعي، ويقيّم استعجالها، ويبحث لها عن تطابق، ويتواصل مع الطالب تلقائيًا.

---

## 🏗️ المعمارية: مساران مستقلان

### المسار الأول: Agentic Workflow على Make.com

```
┌─────────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────┐
│ Google Form │ → │ Google Sheets │ → │  AI Agent    │ → │ Parse JSON │
│ (البلاغ)     │   │ Watch New Rows│   │ (Make AI)    │   │            │
└─────────────┘   └──────────────┘   └──────────────┘   └─────┬──────┘
                                                              │
                         ┌────────────── Router ──────────────┤
                         ▼                ▼                   ▼
                  ┌────────────┐   ┌────────────┐     ┌────────────┐
                  │ المسار 1    │   │ المسار 2    │     │ المسار 3    │
                  │ Gmail + Sheet│  │ Gmail + Sheet│    │ Gmail + Sheet│
                  └────────────┘   └────────────┘     └────────────┘
                                                              │
                         Error Handler ──► "Manual Review Required"
```

### المسار الثاني: باك إند حقيقي (Node.js + Express + Claude)

```
المتصفح (reclaim.html) ──POST /api/report──► ReClaim API (server.js)
                                              ├─ Claude: تصنيف + استخراج (JSON منظم)
                                              ├─ تقييم الاستعجال
                                              ├─ مطابقة مع سجل المعثورات
                                              └─ حفظ التذكرة (Supabase / ملف)
              ◄──────────── JSON التذكرة ──────┘
```

**لماذا باك إند؟** لأن **مفتاح الذكاء الاصطناعي لا يجوز أن يكون في المتصفح**. أي مفتاح في كود JavaScript الأمامي يقدر أي زائر يسحبه. لذلك المفتاح يعيش في السيرفر فقط، والصفحة تكلّم السيرفر.

---

## 🧠 1) وكيل الذكاء الاصطناعي

**المدخلات:** نوع البلاغ (فقدت أو وجدت)، اسم الطالب، البريد، وصف الغرض، المكان، التاريخ.

**المخرجات (JSON منظم):**

| الحقل | الوصف |
|---|---|
| `category` | المسار من الثلاثة |
| `priority` | الأولوية |
| `risk_score` | درجة الاستعجال، أعلى للأغراض الحساسة مثل الهوية والمحفظة والمفاتيح |
| `item_type` | نوع الغرض |
| `attributes` | الصفات المستخرجة: اللون، الماركة، المادة، العلامات المميزة |
| `match_id` | معرّف المعثور المطابق إن وُجد |
| `summary` | ملخص البلاغ |
| `email_subject` / `email_body` | بريد مصاغ ومخصص للطالب |

**Structured Outputs:** في الباك إند، Claude مقيّد بـ **مخطط JSON صارم**، فالرد يكون دائمًا صالحًا وقابلًا للمعالجة بدون تخمين.

---

## 🔀 2) الموجّه والمسارات الثلاثة

بعد التحليل، الـ **Router** يوجّه كل تذكرة لمسار واحد من ثلاثة بفلتر محدد، وكل مسار:
1. **يرسل بريدًا** مخصصًا للطالب عبر Gmail بالموضوع والنص اللذين صاغهما الذكاء الاصطناعي.
2. **يحدّث صف التذكرة** في Google Sheets: الفئة، الأولوية، الدرجة، الصفات، المطابقة، الملخص، الحالة، ووقت المعالجة.

---

## 🛡️ 3) الموثوقية

### معالج الأخطاء
إذا رجع الذكاء الاصطناعي JSON غير صالح، **ما ينهار السيناريو**. معالج الأخطاء على وحدة Parse JSON يحدّث التذكرة إلى `Manual Review Required` مع سبب واضح، ويرسل تنبيهًا للمسؤول. فالنظام مصمم لكامل دورة الحياة، لا للمسار السعيد فقط.

### Idempotency
عمود `Processed` في الجدول، والسيناريو يعالج **فقط** الصفوف اللي هذا العمود فاضي فيها، فما تُعالج تذكرة مرتين حتى لو أُعيد تشغيل السيناريو.

### معرّف التذكرة
لكل بلاغ `Ticket ID` فريد للمتابعة والمطابقة.

---

## 🔍 4) المطابقة

الباك إند يحتفظ بـ **سجل المعثورات**. أي بلاغ "فقدت" يُقارن بصفاته المستخرجة مع المعثورات المسجلة، وعند وجود تطابق يُربط البلاغان (`match_id`) ويُبلّغ الطالب.

---

## 🖥️ 5) الواجهة

**كونسول ويب بهوية ReClaim** (`reclaim.html`):
- **وضعان:**
  - **Offline Demo:** مصنّف محلي داخل الصفحة للعرض بدون سيرفر.
  - **Connected:** كل بلاغ يُرسل للباك إند الحقيقي ويُحلل بـ Claude.
- التبديل بينهما بإعداد واحد (`API_BASE`).
- **لوحة إدارة** (`admin.html`) لمتابعة التذاكر.

---

## 🗄️ التخزين

- **Google Sheets** في مسار Make.com: الجدول نفسه هو لوحة المتابعة.
- **Supabase (PostgreSQL)** في الباك إند، مع مخطط جاهز (`supabase-schema.sql`)، أو تخزين ملفي محلي للتطوير.

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Automation | Make.com · Make AI Agent · Router · Error Handlers |
| Google | Forms · Sheets · Gmail |
| Backend | Node.js 20 · Express |
| AI | Anthropic Claude (Structured Outputs) |
| Database | Supabase PostgreSQL |
| Frontend | HTML · CSS · JavaScript |

🏛️ مشروع ضمن مقرر **Agentic AI** في نادي **NBU Tech Creators Club**، جامعة الحدود الشمالية.

---

## 🇬🇧 English Summary

**ReClaim** is an intelligent campus lost-and-found system with two independent paths.

**Make.com agentic workflow:** Google Form → Sheets trigger → Make AI Agent → JSON parse → a three-route Router, where each route sends a tailored Gmail and updates the sheet row. An error handler flags invalid AI output as "Manual Review Required" instead of crashing. A `Processed` column makes runs idempotent.

**Real backend:** Node.js and Express calling Claude with Structured Outputs to classify each report, extract attributes (color, brand, distinguishing marks), score urgency and match lost reports against a found-items registry. Tickets are stored in Supabase. The API key lives only on the server and never reaches the browser.

**Console:** a branded web UI that switches between an offline demo classifier and the connected backend, plus an admin view.

**Stack:** Make.com · Google Forms/Sheets/Gmail · Node.js · Express · Claude · Supabase

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
