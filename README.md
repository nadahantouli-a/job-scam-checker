# Job Scam Checker - Claude Skill

**[English](#english) · [العربية](#العربية)**

A Claude skill that checks whether a job post, recruiter message or job offer is a scam. Give it a LinkedIn link, a Facebook post, any public URL, pasted text or a screenshot, and it returns a short, evidence-based report with a verdict and a 0-100 risk score.

Built with extra checks for the **Palestinian and Arab job markets**: NGO and UN impersonation, Gulf visa-fee scams, Facebook and WhatsApp job groups, and Arabic red-flag phrasing.

---

## English

### What it checks

| Area | Checks |
|---|---|
| Employer | Company exists, official website, LinkedIn page, real employees, impersonation of known brands |
| Domain & email | Email domain matches the company, look-alike domains, domain age (RDAP), redirect chains |
| Application route | Official careers page or known ATS vs. Google Forms, Telegram, "DM me" |
| Poster | Recruiter's professional profile, or a third-party resharer (judged separately) |
| Post content | Payment requests, chat-only interviews, early ID/bank requests, vague duties, urgency |
| Known templates | MLM, Telegram task scams, fake checks, reshipping, South Asian "work from home" posts |
| Regional | Jobs.ps, Bayt, Wuzzuf, UN/NGO portals, Gulf agency licensing, Arabic scam phrases |

### What you get

- A verdict: 🟢 Likely legitimate · 🟡 Suspicious · 🔴 Likely scam
- A risk score from 0 to 100, with a confidence level
- A grouped evidence table with ✅ ⚠️ ❌ status icons
- Key findings with sources, clear next steps, and what could not be checked

The report is written in the user's language (Arabic or English, and others).

See real reports in [`examples/`](examples/).

### Install

1. Download `job-scam-checker.skill` from this repo (or from the Releases page).
2. In Claude, open the Skills section of your settings and upload the file.
3. Make sure **web search** is turned on.

Then just paste a job post or a link and ask: *"Is this job a scam?"*

### Requirements and limits

- **Web search and web fetch** are needed for company, domain and scam-report checks.
- **LinkedIn and Facebook** usually block direct fetching. The skill uses a browser tool when one is connected (Claude in Chrome or the built-in browser). Otherwise, paste the post text or a screenshot.
- It checks only a recruiter's **professional** identity. It does not research anyone's personal life.

### Disclaimer

This skill gives an evidence-based assessment, not a guarantee. A clean report does not prove a job is real, and "no scam reports found" is not proof of safety. Never pay to get a job, and never share ID or bank details before you have verified the employer through its official website.

### Contributing

Found a post the skill got wrong? Open an issue with the post text (remove personal details) and what the right answer should have been.

### License

MIT. See [LICENSE](LICENSE).

---

## العربية

سكيل لـ Claude بتفحص إعلانات الوظايف ورسائل الريكروترز وعروض الشغل، وبتحكي إذا هي نصب ولا لأ. ابعتلها لينك لينكد إن أو بوست فيسبوك أو أي لينك عام، أو الصق النص، أو ابعت سكرين شوت. بتطلعلك تقرير قصير مبني على أدلة، فيه حكم ومؤشر خطر من 100.

فيها فحوصات خاصة بسوق الشغل **بفلسطين والعالم العربي**:

- انتحال اسم الأمم المتحدة والمؤسسات الدولية
- نصب رسوم الفيزا لوظايف الخليج
- جروبات الوظايف على فيسبوك وواتساب
- العبارات التحذيرية بالعربي، زي "رسوم ملف" و"تفعيل حساب" و"التفاصيل بالخاص"

### شو بتفحص
- **الجهة الموظِّفة:** هل الشركة موجودة، وإلها موقع وصفحة وموظفين حقيقيين.
- **الدومين والإيميل:** هل الإيميل من دومين الشركة، وكم عمر الدومين، وهل في دومين شبيه أو تحويل لموقع تاني.
- **طريقة التقديم:** موقع رسمي أو نظام توظيف معروف، ولا Google Form وتلغرام و"ابعتلي DM".
- **المحتوى:** طلب فلوس، مقابلة بالشات بس، طلب الهوية أو حساب البنك بدري، مهام مش واضحة.
- **الأنماط المعروفة:** التسويق الشبكي، نصب المهام على تلغرام، الشيكات المزيفة.

### النتيجة
- 🟢 شرعية غالباً · 🟡 مشكوك فيها · 🔴 احتيال غالباً
- مؤشر خطر من 100، مع درجة الثقة
- جدول مقسوم لأربع مجموعات بأيقونات ✅ ⚠️ ❌
- ملاحظات مع مصادرها، وتوصيات، والأشياء اللي ما قدرت تتحقق منها

### التنزيل
1. نزّل ملف `job-scam-checker.skill` من هون.
2. ارفعه من قسم Skills بإعدادات Claude.
3. تأكد إنه البحث على الويب مفعّل.

بعدها الصق إعلان أو لينك واسأل: *"هاي الوظيفة نصب؟"*

### تنبيه
السكيل بتعطي تقييم مبني على الأدلة، مش ضمان. "ما لقينا بلاغات" ما بتعني إنه الوظيفة أكيد حقيقية. ما في وظيفة حقيقية بتطلب منك تدفع فلوس عشان تتوظف، وما تبعت هويتك ولا معلومات البنك قبل ما تتأكد من الشركة من موقعها الرسمي.

---

Made by Nada Hantouli - Senior QA Engineer. https://www.linkedin.com/in/nada-hantouli-9b759965/
