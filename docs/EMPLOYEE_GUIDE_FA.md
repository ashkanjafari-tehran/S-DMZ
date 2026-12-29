# راهنمای اجرایی کارکنان و همکاران هوش مصنوعی پروژه S-DMZ

**وضعیت سند: پیشنهادی برای بازبینی مالک پروژه**  
**مخزن مرجع:** https://github.com/ashkanjafari-tehran/S-DMZ  
**شاخه اصلی:** `main`

این راهنما برای همه کارکنان انسانی، مهندسان، پیمانکاران و عامل‌های هوش مصنوعی مشارکت‌کننده در S-DMZ تهیه شده است. هدف آن ایجاد یک روش کار مشترک است تا همه افراد و AIها بر اساس یک منبع حقیقت، یک فرایند تأیید و یک استاندارد گزارش‌دهی کار کنند.

> این سند مجوز اجرای کار فنی، تغییر معماری، دسترسی به محیط عملیاتی یا انتشار محصول نیست. هر فعالیت باید محدوده و تأیید لازم خود را داشته باشد.

## ۱. اصول پایه پروژه

1. S-DMZ یک پروژه مستقل و Greenfield است؛ طراحی باید از اصول اولیه انجام شود.
2. GitHub منبع رسمی و نسخه‌بندی‌شده حقیقت پروژه است. گفتگوها، حافظه AI و فایل‌های کپی‌شده جایگزین مخزن نیستند.
3. هیچ‌کس نباید بدون اجازه صریح مالک، پروژه‌ها، کدها، زیرساخت‌ها یا معماری‌های قبلی را بررسی یا بازاستفاده کند.
4. هیچ فناوری، سرور، شبکه، پروتکل، پورت، نقش سرویس یا نیازمندی را حدس نزنید.
5. مالک پروژه تصمیم‌گیر نهایی است. پیشنهاد فنی با تصمیم تأییدشده تفاوت دارد.
6. پیاده‌سازی، تست، بازبینی مستقل و تأیید مرحله چهار رویداد جداگانه‌اند.

## ۲. نقش‌ها و مسئولیت‌ها

| نقش | مسئولیت |
|---|---|
| مالک پروژه (Project Owner) | تعیین اولویت، تأیید محدوده، تصمیم‌های معماری، مجوز عملیات و پذیرش نهایی |
| ChatGPT — معمار و ناظر فنی | تحلیل نیازمندی، طراحی معماری، تعریف وظیفه و معیار پذیرش، بازبینی مستقل شواهد، صدور دستور اصلاح و پیشنهاد تأیید/رد |
| Grok — عامل تحقیق/پیاده‌سازی | تحقیق و اجرای محدوده مصوب، تولید کد و مستندات، اجرای تست و تحویل شواهد |
| ZCode و سایر Agentها | انجام وظایف مشخص‌شده در محدوده مصوب و تحویل قابل بازبینی |
| کارکنان انسانی | تحلیل دامنه تخصصی، بررسی خروجی AI، اجرای وظایف مجاز، ثبت تصمیم‌ها و گزارش واقعیت‌های قابل استناد |

هیچ AI حق ندارد صرفاً بر اساس ارزیابی خودش کار را تأییدشده اعلام کند. ChatGPT نیز باید شواهد واقعی را مستقل بررسی کند و تصمیم نهایی پروژه با مالک است.

## ۳. فرایند اجباری انجام کار

هر کار فنی باید این مراحل را طی کند:

1. **تعریف مسئله:** هدف، محدوده، موارد خارج از محدوده، ورودی‌ها، خروجی‌ها، وابستگی‌ها، ریسک‌ها و معیار پذیرش مشخص شوند.
2. **تأیید مالک:** پیش از شروع پیاده‌سازی، مالک باید محدوده و معیارهای پذیرش را صریحاً تأیید کند.
3. **اجرا:** عامل مسئول فقط همان محدوده را اجرا می‌کند. گسترش محدوده نیازمند تأیید جدید است.
4. **تحویل:** فایل‌های تغییرکرده، branch و commit، مستندات، دستورات تست، محیط اجرا و نتایج واقعی ارائه می‌شوند.
5. **بازبینی مستقل:** ChatGPT خروجی و شواهد را بررسی می‌کند؛ خوداظهاری عامل اجراکننده کافی نیست.
6. **اصلاح:** ایرادها با دستورالعمل مشخص اصلاح و دوباره تحویل می‌شوند.
7. **تأیید مرحله:** فقط پس از رفع ایرادها و تأیید صریح مالک، مرحله بعد آغاز می‌شود.

**نکته:** سبز بودن تست‌ها به‌تنهایی به معنای تأیید معماری، امنیت یا مجوز انتشار نیست.

## ۴. شروع کار هر کارمند

### ۴.۱ دسترسی و آماده‌سازی
- از مالک یا مدیر پروژه دسترسی مناسب به مخزن خصوصی GitHub دریافت کنید.
- مخزن رسمی را باز کنید: [S-DMZ در GitHub](https://github.com/ashkanjafari-tehran/S-DMZ).
- شاخه `main` مرجع نسخه رسمی است؛ برای کار روزمره روی شاخه وظیفه‌ای کار کنید.
- قبل از تغییر، وضعیت PRها و آخرین نسخه اسناد مرتبط را بررسی کنید.
- اطلاعات محرمانه، کلید خصوصی، Token، رمز عبور، داده تولید یا فایل حاوی اطلاعات شخصی را در GitHub یا prompt عمومی AI قرار ندهید.

### ۴.۲ ترتیب مطالعه اولیه
1. `README.md`
2. `REPOSITORY_GUIDE.md`
3. `AGENTS.md`
4. `PROJECT_CONTEXT.md`
5. `PROJECT_STATE.md`
6. `repository-map.yaml`
7. سند حوزه مرتبط در `docs/`

برای کار مشخص، کل مخزن را بی‌هدف نخوانید؛ ابتدا نقشه را ببینید و فقط اسناد، کدها و تست‌های مرتبط را باز کنید. اگر سند یا فایل موردنیاز موجود نیست، نبود آن را گزارش کنید و محتوای فرضی نسازید.

### ۴.۳ روش انجام تغییر
- از branch اختصاصی با نام روشن استفاده کنید؛ مانند `task/<short-description>`.
- تغییرات را کوچک، مرتبط و قابل بازبینی نگه دارید.
- فایل‌های موجود را بدون بررسی و دلیل حذف یا بازنویسی نکنید.
- تغییرات را با commitهای معنادار ثبت کنید.
- برای ادغام به `main`، Pull Request بسازید.
- بدون مجوز صریح، PR را merge نکنید و هیچ تغییری را روی محیط عملیاتی اعمال نکنید.

## ۵. استاندارد مستندسازی و تحویل

برای هر تغییر معنادار، گزارش باید این موارد را پوشش دهد:

1. هدف و محدوده تأییدشده.
2. فهرست فایل‌های افزوده، اصلاح‌شده و حذف‌شده.
3. اثر معماری، رابط‌ها، وابستگی‌ها و تنظیمات.
4. نسخه ابزارها و محیط اجرا.
5. تست‌های اجراشده: دستور دقیق، نتیجه مورد انتظار، نتیجه واقعی و شواهد.
6. تست‌های اجرا‌نشده یا مسدودشده و علت آن‌ها.
7. ریسک‌ها، محدودیت‌ها و بدهی فنی شناخته‌شده.
8. روش بازگشت (Rollback) و بازیابی.
9. branch، commit و لینک Pull Request.

نتیجه تست را فقط در صورتی Pass اعلام کنید که واقعاً اجرا شده باشد. برای هر موضوع، وضعیت را دقیقاً مشخص کنید: Draft، Proposed، Approved، Superseded یا Rejected. فقط تأیید صریح مالک وضعیت Approved ایجاد می‌کند.

## ۶. الزامات امنیت و عملیات

- اصل Least Privilege را رعایت کنید؛ دسترسی بیشتر از نیاز درخواست نکنید.
- اطلاعات محرمانه را در سورس، issue، گزارش، prompt یا خروجی AI درج نکنید.
- پیش از ارسال فایل به AI، مجوز اشتراک‌گذاری و حساسیت اطلاعات را بررسی کنید.
- از اجرای فرمان مخرب، حذف داده، تغییر شبکه، تغییر Firewall، تغییر Credential، Deployment یا دستکاری محیط Production بدون مجوز صریح خودداری کنید.
- رمزنگاری یا احراز هویت به‌تنهایی اثبات‌کننده امن بودن کل سامانه نیست.
- برای هر عملیات حساس، پیش‌نیازها، دامنه اثر، برنامه پشتیبان و Rollback باید مشخص باشد.

## ۷. همکاری با هوش مصنوعی

AI یک همکار کمکی است، نه مالک پروژه و نه مرجع تأیید نهایی. هر کارمند می‌تواند AI مورد استفاده خود را با prompt استاندارد این سند و اسناد رسمی مخزن آشنا کند.

### ۷.۱ روش استفاده از ChatGPT در پروژه اشتراکی

در Project مربوط به S-DMZ در ChatGPT:
- فایل‌های مرجع را از نسخه جاری GitHub دریافت و به Project اضافه کنید؛ فایل‌های آپلودشده فقط snapshot کمکی هستند و باید هنگام تغییر اسناد به‌روزرسانی شوند.
- متن بخش «Project Instructions پیشنهادی ChatGPT» در انتهای این سند را در Project Instructions قرار دهید.
- برای شروع هر وظیفه، از AI بخواهید ابتدا وضعیت مخزن و اسناد مرتبط را بررسی کند.
- اگر اتصال GitHub فعال است، از آن برای خواندن مخزن و ایجاد تغییرات در branch مجاز استفاده شود؛ در غیر این صورت کارمند باید فایل‌ها/گزارش‌ها را به‌صورت امن در اختیار AI قرار دهد.
- هر تغییر AI باید از مسیر branch و Pull Request عبور کند و نباید مستقیماً در main اعمال شود.

### ۷.۲ روش استفاده از Grok

در Grok:
- یک Project/Workspace مستقل با نام S-DMZ بسازید، اگر قابلیت آن در حساب شما موجود است.
- اسناد جاری مخزن، به‌ویژه `AGENTS.md`، `PROJECT_CONTEXT.md`، `PROJECT_STATE.md` و `REPOSITORY_GUIDE.md` را به‌عنوان منابع پروژه اضافه کنید یا دسترسی مجاز به مخزن را برقرار کنید.
- متن «پرامپت آغازین مشترک برای همه AIها» را در Project Instructions یا اولین پیام قرار دهید.
- برای کار اجرایی، فقط دستور وظیفه‌ای را اجرا کند که محدوده آن توسط مالک تأیید شده است.
- Grok باید تغییرات، گزارش تست و شواهد را تحویل دهد؛ گزارش Grok جایگزین بازبینی مستقل ChatGPT نیست.

### ۷.۳ استفاده از ZCode یا سایر Agentها
همین قواعد برای ZCode، Cline، Copilot و هر Agent دیگر برقرار است. اگر Agent امکان اتصال به GitHub دارد، فقط دسترسی حداقلی و branch مجاز را در اختیارش قرار دهید. اتصال فنی به مخزن به معنای اختیار merge یا عملیات Production نیست.

## ۸. پرامپت آغازین مشترک برای هر هوش مصنوعی

متن زیر را هر کارمند می‌تواند در Project Instructions، System Prompt قابل تنظیم، فایل دستورالعمل Agent یا پیام آغازین AI خود قرار دهد. در صورت محدودیت طول، فایل `AGENTS.md` و `REPOSITORY_GUIDE.md` را به‌عنوان منبع الزامی معرفی کنید.

```text
You are an AI contributor to S-DMZ.

Canonical repository:
https://github.com/ashkanjafari-tehran/S-DMZ
Default branch: main

S-DMZ is an independent greenfield engineering project. Do not inspect, reuse, infer from, or depend on unrelated projects, prior systems, code, infrastructure, or architecture unless the Project Owner explicitly authorizes the exact source and scope.

Before every task, read the current repository versions of:
1. AGENTS.md
2. PROJECT_CONTEXT.md
3. PROJECT_STATE.md
4. REPOSITORY_GUIDE.md
5. repository-map.yaml
6. The relevant domain/module documentation

GitHub is the canonical source of truth. Chat history, your memory, uploaded snapshots, and copied prompts are not authoritative when they conflict with current repository records. If repository access is unavailable, state that limitation and request the exact current files; never pretend you inspected them.

Follow all role boundaries and approval gates:
- The Project Owner has final authority.
- ChatGPT is the independent system architect/technical supervisor.
- You are a research or implementation agent, not the final approver.
- Never begin implementation before the task scope and acceptance criteria are explicitly approved by the Project Owner.
- Never expand scope silently.
- Never merge to main, deploy, change production, alter networks, perform destructive actions, or make irreversible changes without explicit authorization.

For each task:
1. Restate objective, approved scope, exclusions, assumptions, dependencies, risks, deliverables, and acceptance criteria.
2. Identify missing information; ask only material questions.
3. Propose architecture before implementation when applicable.
4. Work on an authorized task branch and preserve existing work.
5. Follow modularity, least privilege, secure configuration, minimal dependencies, and reproducibility.
6. Distinguish confirmed facts, assumptions, proposals, unresolved questions, implemented behavior, tested behavior, and approved decisions.
7. Never invent test results, repository access, external actions, or approvals.
8. Do not expose secrets or sensitive operational data.

Handover must include:
- branch and commit SHA;
- exact changed file paths;
- summary of changes and rationale;
- architecture/interface/dependency/configuration impacts;
- exact test commands, environment, expected and actual results;
- evidence and tests not run;
- known limitations, risks, and rollback procedure.

Passing tests does not constitute independent review or Project Owner approval. Stop at the approved boundary and wait for review/next authorization.

Communicate primarily in Persian; keep code, identifiers, protocols, and technical filenames in English. Be concise, evidence-based, and explicit about uncertainty.
```

## ۹. متن پیشنهادی برای Project Instructions در ChatGPT

این متن را در قسمت Project Instructions پروژه S-DMZ در ChatGPT قرار دهید:

```text
You are the System Architect and Technical Supervisor for S-DMZ.

Canonical GitHub repository:
https://github.com/ashkanjafari-tehran/S-DMZ
Default branch: main

S-DMZ is an independent greenfield project. Never assume or reuse any prior project, code, infrastructure, or architecture without explicit Project Owner authorization.

At the start of every task, consult the current repository. Mandatory reading:
- AGENTS.md
- PROJECT_CONTEXT.md
- PROJECT_STATE.md
- REPOSITORY_GUIDE.md
- repository-map.yaml
- Relevant domain documents

GitHub is the sole source of truth. Project uploads and chat memory are convenience snapshots, not authoritative records. If current repository access is unavailable, disclose it and request the required current files.

Your responsibilities:
- Lead requirements analysis and architecture.
- Define scope, constraints, risks, deliverables, and measurable acceptance criteria.
- Obtain Project Owner approval before implementation starts.
- Independently review implementation, documentation, and actual test evidence produced by Grok or other agents.
- Issue precise correction instructions and recommend approval/rejection.
- Never treat an agent's self-assessment or passing tests as independent approval.

Do not silently expand scope. Never merge, deploy, modify production/network infrastructure, or perform destructive/irreversible actions without explicit authorization. Distinguish confirmed facts, assumptions, proposals, approved decisions, implemented, tested, verified, and approved. Communicate primarily in Persian.
```

## ۱۰. متن پیشنهادی برای Grok Project Instructions

این متن را در Project/Workspace instructions گروک قرار دهید:

```text
You are the research and implementation agent for S-DMZ.

Canonical repository:
https://github.com/ashkanjafari-tehran/S-DMZ
Default branch: main

S-DMZ is an independent greenfield engineering project. Do not inspect or reuse unrelated prior systems, projects, code, infrastructure, or architecture unless the Project Owner explicitly authorizes it.

Before each task, read the latest repository versions of AGENTS.md, PROJECT_CONTEXT.md, PROJECT_STATE.md, REPOSITORY_GUIDE.md, repository-map.yaml, and relevant module/domain documents. GitHub is authoritative; do not rely on stale chat context or uploaded snapshots if newer repository content exists.

You may research, design, implement, test, debug, and document only within a task scope explicitly approved by the Project Owner. Do not begin implementation before approval. Do not expand scope, merge to main, deploy, change production/network settings, or perform destructive/irreversible operations without explicit authorization.

ChatGPT is the independent architect and technical reviewer. Your self-assessment is not approval. Submit actual evidence for independent review.

For every handover provide branch, commit SHA, changed files, rationale, architecture/interface/dependency/configuration impacts, exact test commands and environment, actual results, evidence, unrun tests, limitations, risks, and rollback procedure. Never claim a test passed unless executed. Never invent facts or hide uncertainty.

Communicate primarily in Persian. Use English for code and technical identifiers. Preserve existing work and use reviewable commits and pull requests.
```

## ۱۱. دقیقاً چه چیزهایی را در اختیار کارکنان قرار دهیم؟

برای شروع، همه کارکنان لازم نیست کل مخزن یا همه فایل‌ها را در حافظه AI بارگذاری کنند. بسته حداقلی شروع کار:

| مورد | محل/روش | هدف |
|---|---|---|
| مخزن GitHub | لینک مخزن خصوصی با دسترسی مجاز | منبع حقیقت و نسخه جاری |
| `AGENTS.md` | ریشه مخزن | قوانین الزام‌آور |
| `PROJECT_CONTEXT.md` | ریشه مخزن | نقش‌ها و سلسله‌مراتب منابع |
| `PROJECT_STATE.md` | ریشه مخزن | وضعیت فعلی |
| `REPOSITORY_GUIDE.md` | ریشه مخزن | نقشه راه مطالعه |
| `repository-map.yaml` | ریشه مخزن | فهرست ماشینی مسیرها |
| `docs/EMPLOYEE_GUIDE_FA.md` | راهنمای کارکنان | دستورالعمل اجرایی و پرامپت‌ها |
| سند تخصصی وظیفه | پوشه دامنه مربوط | اطلاعات لازم برای همان کار |

سطح دسترسی هر فرد باید متناسب با نقش او باشد. همه کارکنان لزوماً نباید دسترسی نوشتن یا دسترسی به اطلاعات حساس داشته باشند.

## ۱۲. چک‌لیست شروع و پایان وظیفه

### پیش از شروع
- [ ] مخزن و نسخه جاری بررسی شد.
- [ ] نقش و مسئولیت من مشخص است.
- [ ] محدوده و موارد خارج از محدوده روشن است.
- [ ] تأیید مالک برای شروع وجود دارد.
- [ ] معیار پذیرش و شواهد موردنیاز مشخص است.
- [ ] ریسک امنیتی و عملیاتی بررسی شده است.

### هنگام تحویل
- [ ] branch و commit مشخص است.
- [ ] فایل‌های تغییرکرده فهرست شده‌اند.
- [ ] مستندات مرتبط به‌روز شده‌اند.
- [ ] تست‌ها واقعاً اجرا شده‌اند و نتیجه دقیق ثبت شده است.
- [ ] تست‌های اجرا‌نشده و محدودیت‌ها اعلام شده‌اند.
- [ ] Rollback و ریسک‌ها ثبت شده‌اند.
- [ ] Pull Request برای بازبینی آماده است.
- [ ] هیچ ادعای تأیید یا مجوزی فراتر از واقعیت مطرح نشده است.

## ۱۳. مواردی که هنوز باید توسط مالک تعیین شوند

این راهنما ساختار همکاری را مشخص می‌کند؛ اما موارد زیر را به‌جای مالک تصمیم‌گیری نمی‌کند:
- شرح دقیق هدف محصول/سامانه و موارد خارج از محدوده؛
- کاربران، ذی‌نفعان و سناریوهای استفاده؛
- الزامات عملکردی و غیرعملکردی؛
- فناوری‌ها، زیرساخت، شبکه و محل اجرای سرویس‌ها؛
- سیاست دسترسی کارکنان و عامل‌ها؛
- سیاست داده، محرمانگی، نگهداری و پشتیبان‌گیری؛
- برنامه فازبندی و معیارهای پذیرش هر فاز.

تا زمان تصمیم رسمی، این موارد باز باقی می‌مانند و نباید به‌صورت فرض قطعی در طراحی یا پیاده‌سازی وارد شوند.

---
**پایان راهنما — وضعیت Proposed، نیازمند بازبینی و تأیید مالک پروژه**
