---
name: "job-scam-checker"
description: "Check whether a job post, recruiter message or job offer is a scam, from pasted text, a LinkedIn link, any public URL or a screenshot, including Palestinian and Arab job markets."
---

# Job Scam Checker

Investigate a job announcement and give a clear verdict backed by evidence. Reply in the user's language (Arabic if they write in Arabic). Keep the final answer short: verdict first, then evidence.

## Inputs accepted
- Pasted text (job post, recruiter DM, email, WhatsApp/Telegram message, Facebook group post, offer letter)
- A LinkedIn job or post URL, or the poster's profile URL
- Any public URL (job board, company careers page, Google Form, etc.)
- A screenshot or PDF

## Step 1 - Get the content
1. URL given: fetch it with WebFetch.
2. LinkedIn and Facebook often block fetching. If WebFetch fails or returns a login wall:
   - If a browser tool is available (Claude in Chrome or the built-in browser), open the URL there and read the page text. If one browser is not connected, try the other.
   - Otherwise ask the user to paste the post text or a screenshot. Do not guess the content.
3. Screenshot/PDF: read it and transcribe the key details.
4. Never download attachments, run files, or enter any credentials on a linked page.

## Step 2 - Extract the facts
List everything checkable:
- Company name, claimed location, industry
- Recruiter/poster name, title and profile link
- Every email address and its domain
- Every URL/domain (apply link, website, shortened links)
- Phone numbers (note country code) and contact channels (WhatsApp, Telegram, Signal, Gmail, "DM me")
- Job title, duties, salary/pay and currency, hours, remote/onsite
- Application process (interview type, forms, requested documents, any payment)

## Step 2b - Nothing checkable? That is the finding
If the post has NO company name, NO website or apply link, NO official email, and the only contact route is "DM me", "comment interested", WhatsApp or Telegram:
- Do not report this as "could not verify". The absence of any verifiable employer is itself a strong red flag.
- Real employers name themselves and give an official apply route. Anonymous "opportunity" posts are a classic hook for MLM / network marketing, paid "training", task scams and data harvesting.
- Skip steps 3-6 (nothing to check), still run Step 6b (poster profile), Step 7 (search distinctive phrases) and Step 8 (content red flags).
- Combined with vague duties and "anyone can apply" wording, this is enough for "Likely scam".

## Step 3 - Verify the company exists and is real
- Search for the official website. Check it has real content, contact details, and that it predates the post.
- Find the LinkedIn company page: employee count, history, posts.
- Look for app store listings, commercial registration or news coverage where relevant.
- Look for real employees (LinkedIn, Wuzzuf, Bayt profiles listing the company).
- Note impersonation: a real, well-known company or organization name used by someone else is the most common scam pattern.

## Step 4 - Domain and email checks
- Does the recruiter's email domain exactly match the company's official domain? A free-mail address (gmail, outlook, yahoo, proton) for a corporate recruiter is a strong red flag.
- Look-alike domains: extra letters, hyphens, swapped TLD (.co vs .com, -careers, -hr, -jobs), misspellings.
- Domain age: WebFetch `https://rdap.org/domain/<domain>`. If that fails, use the registry's RDAP directly, e.g. `https://rdap.verisign.com/com/v1/domain/<domain>` for .com/.net. Read the registration date. A domain registered in the last few months that claims an established company is a strong red flag.
- Shortened links (bit.ly etc.): note them; do not follow into downloads.
- Apply link: does it go to the company site or a known ATS (Greenhouse, Lever, Workday, SmartRecruiters, Ashby, LinkedIn Easy Apply)? A Google Form, Telegram link or random domain is a red flag.

## Step 4a - Redirecting domains
When a domain in the post (email or link) redirects to another domain:
- Record the full chain (A -> B) and check BOTH domains: RDAP age and registrar for each.
- Legitimate pattern: an older alternate spelling or transliteration of the brand (e.g. rage3fady.com -> rageafady.com) that lands on the official site, which itself lists contact details on the original domain. Both domains are old, and the official site, app store listings or LinkedIn page confirm the brand.
- Red-flag pattern: the email domain redirects to a different company's real site (borrowing its credibility), the redirect target is a generic page, a newly registered domain redirects to an established brand, or the chain passes through link shorteners or tracking domains.
- Confirm that the official site (the final target) uses or mentions the email domain from the post. If it only uses a different domain, treat the post's email as unverified.
- Do not follow redirects into downloads or login pages.

## Step 5 - Cross-check the job itself
- Search the company's official careers page / ATS / LinkedIn Jobs tab for the same title.
- Search the exact job title + company, and a distinctive sentence from the post, to spot copied or recycled scam text.
- Compare the pay to the market for that role and location. Pay far above market for low-skill remote work is a red flag.

## Step 6 - Verify the recruiter (professional identity only)
- Does a LinkedIn profile exist, list this company, and look established (history, connections, activity)?
- Does the company's page list them as an employee?
- Limit this to confirming professional affiliation. Do not dig into personal life, home address or family.

## Step 6a - Poster is not the employer (reshared posts)
Often the post is shared by someone who does not work at the company: a job seeker, a career coach, a community page or a "job alerts" account.
- Work out the poster's role first: employee/recruiter of the company, or third-party resharer (headline says "open to work", "seeking role", "career coach", "job alerts", or lists another employer).
- If the poster is a third party, judge the job on the company, domain, email, apply route and content, not on the poster. A resharer's profile is neither proof of legitimacy nor a red flag by itself.
- What matters then: is the apply route the company's own (official-domain email, careers page, ATS, LinkedIn Jobs)? If yes, the poster drops out of the verdict.
- It becomes a red flag only if the resharer inserts themselves into the process: "send your CV to me", "DM me for the link", their personal gmail or WhatsApp instead of the company's, a fee to "refer" you, or a link to their paid course/service.
- Comments with outside links (career coaches, paid CV services) under the post are noise; do not treat them as part of the job.
- In the output, mark the poster row as "third party - not used in verdict" when that applies.

## Step 6b - Check the poster's account behaviour
Use when the poster IS the claimed recruiter or the post is anonymous (ask the user for the profile link if needed). Look only at the public professional profile and its public posts:
- Account age and completeness: new account, few connections, no real work history, stock or AI-generated photo, generic headline ("HR Recruiter", "Hiring Manager", "Helping people earn from home").
- Employer listed: none, a vague one ("Self-employed", "Online business"), or a company that does not list them.
- Posting pattern: the same or near-identical "opportunity" post repeated many times, only hiring posts and no other activity, heavy hashtag stuffing.
- Engagement: lots of "interested" comments being answered with "check DM".
- Each of these is a warning; several together is a red flag.
- Stay within professional identity: no personal-life research, home address or family.

## Step 7 - Search for scam reports
Run searches in English and, for Arab-region posts, in Arabic too:
- "<company> recruitment scam", "<company> fake job offer", "<company> احتيال", "<company> نصب"
- "<email address>" and "<domain> scam"
- "<phone number>" if given
- A distinctive sentence from the post in quotes, to find the same template posted by other accounts
- The company's own fraud warning page (many companies publish "we never ask for payment" notices)
- Reddit, scam-report sites, consumer-protection warnings, local police/cybercrime unit warnings

## Step 8 - Content red flags
Check the text against these patterns:
- Asks for any payment: training, equipment, visa, background check, "registration fee"
- Sends a check or money to buy equipment and forward the rest
- Interview only by text chat (Telegram, Signal, WhatsApp, Google Chat) with no video or call
- Offer without an interview, or "you're hired" within hours
- Asks early for ID, passport, national ID, bank details or card numbers
- Urgency and pressure ("reply in 24 hours", "limited spots")
- Vague duties: "data entry", "payment processing", "reshipping", "product reviewing", "task-based app work", "liking videos"
- Crypto, USDT, wallets, deposits to "unlock" tasks or earnings
- Motivational wording instead of a job description ("be financially independent", "your growth starts today", "be your own boss")
- Open to literally everyone: students, homemakers, "10th pass", "no experience", "part time or full time"
- Poor grammar, generic greeting, mismatched names/titles
- Asks to move off LinkedIn/job board to a private messaging app

## Step 8a - Scam templates from other markets
Many templates are written for one country and reposted everywhere, including to Arab job seekers. Recognise them by pattern, whatever the language:
- **South Asian (India/Pakistan/Bangladesh), often in Hinglish/Urdu-English:** "Work from home", "10th/12th pass", "students, housewives, freshers", "daily payout", "typing / copy-paste / form filling / captcha work", "part-time job, earn Rs X daily", "connect through DM". Usually lead to registration fees, "ID activation" fees, MLM, or Telegram task scams paid via UPI.
- **Telegram/WhatsApp task scams (global):** pay per like, review or rating; small first payouts to build trust; then deposits to unlock "premium tasks" or withdraw earnings.
- **Western-style:** fake check / equipment reimbursement, reshipping "package handling", "payment processing agent", mystery shopper.
- **Southeast Asia / crypto:** "trading assistant", "order booster", recruiting into investment platforms.
- **Chinese / Southeast Asian "agent" jobs in Arabic translation:** high pay for e-commerce "order boosting" (رفع الطلبات), Telegram onboarding.
When the post matches one of these templates, say which one and what usually comes next (the fee, the deposit, the data request) so the user knows what to expect.

## Step 8b - Palestinian and Arab job market checks
Apply when the post targets Palestine, Jordan, Egypt, the Gulf or other Arab countries, or is written in Arabic.

**Where to cross-check the job:**
- Palestinian boards: Jobs.ps, Ritaj, and the employer's own site
- Regional boards: Bayt, Akhtaboot, Wuzzuf, Tanqeeb, NaukriGulf, GulfTalent
- A real employer usually posts on its own site or a known board, not only in a Facebook or WhatsApp group

**NGO and UN impersonation (very common):**
- UN agencies (UNRWA, UNDP, UNICEF, WFP, etc.) and international NGOs never charge fees at any stage. Any fee = scam.
- Check the vacancy exists on the official portal (e.g. careers.un.org, the agency's own careers page, or the NGO's official site).
- Official emails end in the organization's own domain (e.g. un.org, unrwa.org, undp.org). A gmail address or look-alike domain claiming a UN/NGO job is a red flag.

**Gulf and overseas job scams:**
- Payment for visa, work permit, medical exam, "ticket" or "guarantee/insurance" before travel = red flag.
- Recruitment or manpower agencies: check they are licensed in their country and that the employer named in the offer is real.
- Offer letters with no real company address, or salaries far above market for the role.

**Social-media job posts:**
- Facebook groups, Instagram and WhatsApp/Telegram channels are where many local scams spread. Treat posts with only a phone number and no company name as unverified.
- "Work from home, earn per task", "تسويق إلكتروني بالعمولة" with a deposit, or app-based task jobs are typical scams.

**Arabic brand transliterations:**
- Arab brands often use several Latin spellings (3 for ع, 7 for ح, 2 for ء, "a" or "e" variants). Several domains for one brand is normal when they redirect to the official site; see Step 4a.

**Arabic red-flag phrasing to look for:**
- رسوم تسجيل، رسوم ملف، تأمين مسترد، دورة تدريبية إلزامية مدفوعة، تفعيل حساب، إيداع، سحب أرباح، فرصة محدودة، تواصل واتساب فقط، التفاصيل بالخاص

**Local company checks:**
- Look for commercial registration through the relevant official registry where it is publicly searchable, a physical address, and a landline or official contact.

## Step 9 - Verdict
Score the evidence and pick one:
- Likely legitimate - key facts verified, no serious red flags
- Suspicious - needs verification - unverified items or mild red flags
- Likely scam - payment request, impersonation, free-mail recruiter, brand-new look-alike domain, a redirect to someone else's brand, matching scam reports, or an anonymous "DM me" post with no employer (Step 2b)

Any request for money, any impersonated company/organization domain, or an anonymous post with no employer plus vague duties is enough on its own for "Likely scam".

## Risk score
Compute a risk score from 0 (clean) to 100 (certain scam) and show it with the verdict.
- Start at 0 and add points per finding:
  - Any payment request, or impersonated company/organization domain: +60
  - Anonymous post with no employer (Step 2b): +40
  - Free-mail recruiter email, or look-alike domain: +30
  - Domain registered in the last 6 months: +25
  - Matching scam reports: +30
  - Known scam template matched (Step 8a): +25
  - Each other content red flag (Step 8): +10
  - Each warning (missing careers page, unverified email, thin poster profile, etc.): +5
- Cap at 100.
- Bands: 0-24 = Likely legitimate, 25-59 = Suspicious, 60-100 = Likely scam. A single +60 item forces Likely scam regardless of other points.
- The score is a summary of the evidence, not a measurement: say so if asked.

## Output format
Write the report in the user's language, with this exact structure and nothing before it. Keep it professional and compact: no exclamation marks, no emoji other than the fixed status icons below, short table cells (max ~10 words) so it reads well on a phone.

**Status icons (use only these, consistently):** ✅ OK, ⚠️ warning, ❌ red flag, ➖ not applicable / not available.
**Verdict badges:** 🟢 Likely legitimate, 🟡 Suspicious - needs verification, 🔴 Likely scam.

### Template (Arabic version shown; translate the labels for other languages)

```
### 🛡️ تقرير فحص إعلان وظيفة

**الوظيفة:** <job title>
**الجهة:** <company or "غير مذكورة">
**المصدر:** <LinkedIn post / email / ...> · **تاريخ الفحص:** <date>

---

## <badge> <verdict>
**مؤشر الخطر:** <score>/100 · **درجة الثقة:** <عالية/متوسطة/منخفضة> · **النمط:** <scam type, or ➖>

> <executive summary: 1-2 sentences, the single most important reason>

---

#### نتائج الفحص

| # | البند | النتيجة | الحالة |
|---|---|---|:---:|
| | **الجهة الموظِّفة** | | |
| 1 | وجود الشركة | ... | ✅ |
| 2 | السمعة وبلاغات الاحتيال | ... | ✅ |
| | **الدومين والإيميل** | | |
| 3 | الدومين الرسمي وعمره | ... | ✅ |
| 4 | إيميل التواصل | ... | ⚠️ |
| | **طريقة التقديم** | | |
| 5 | رابط التقديم | ... | ✅ |
| 6 | الناشر / الريكروتر | ... | ✅ |
| | **محتوى الإعلان** | | |
| 7 | وضوح المهام والمتطلبات | ... | ✅ |
| 8 | طلب فلوس أو بيانات حساسة | ... | ✅ |

**الملخص:** ✅ <n> · ⚠️ <n> · ❌ <n>

---

#### الملاحظات الرئيسية
- <only ⚠️ and ❌ items, one line each with the evidence and its source citation>

#### ما يحدث عادةً بعد ذلك
<one line, only when a known scam template matched; otherwise omit this section>

#### التوصيات
1. <2-4 numbered, concrete actions>

#### حدود الفحص
- <only things that existed but could not be checked, and what the user can send to close the gap; write "لا يوجد" if none>
```

### Rules for filling it
- Group the table rows under the four section headers shown (Employer, Domain & email, Application route, Post content). Add rows for regional checks (Step 8b) or redirect chains (Step 4a) inside the matching group. Drop a row only if it truly does not apply, and renumber.
- "Result" cells hold the short fact only (e.g. "مسجل من 2019", "غير موجود"). Put explanations and citations in "الملاحظات الرئيسية", not in the table.
- Something missing from the post is ❌ with result "غير مذكور", not ➖.
- When Step 6a applies, the poster row result is "طرف ثالث - خارج التقييم" with ➖.
- If the job does not fit the user's own stated profile (e.g. language or location requirement), add one line after the recommendations headed "ملاءمة الوظيفة لك". Keep it factual.
- Recommendations for a scam include reporting: LinkedIn (⋯ > Report > Scam or fraud), Facebook, or the job board.

Cite sources for every finding. Be clear about uncertainty: "no scam reports found" is not proof the job is real.