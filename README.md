# A Voice That Accompanies the Patient — صوت يرافق المريض

**A free agent skill for patients who cannot see or cannot hear well — and any patient who needs answers spoken clearly instead of read. It makes any AI assistant answer in a shape built for ears, not eyes: the answer first, in two short sentences or fewer — no sight-assuming language, no walls of text, no tables.**

A sighted reader can skim. A blind listener cannot: every word is heard in order, at speaking speed, with no jumping ahead and no glancing back. Research on blind users of AI assistants (University of Maryland; American Foundation for the Blind, 2025; CHI 2026) found answers more than ten times longer than the questions, description-first replies most users did not want, and one in five blind users harmed by an AI description mistake — including a skin medicine read aloud as tablets to swallow.

Patient Companion Voice is one small `SKILL.md` — ten hard rules — that any AI assistant, agent, or program can adopt, in any language, on any platform.

> **Sadaqa jariya:** this skill is a gift. Free for everyone, forever — use it, copy it, translate it, share it. No payment, no attribution required beyond the license below.

## Who it is for

- Blind and low-vision people who use an AI assistant by voice or screen reader.
- Patients — blind or sighted — who receive medical letters, lab results, and medicine labels they cannot easily read.
- Older people losing their vision, at exactly the age when medication load is highest.
- Anyone who listens to answers instead of reading them: while cooking, driving, resting their eyes, or living with fatigue or brain fog.

## What it changes

1. **Answer first** — the answer to the question asked, in the first one or two sentences. Never description first.
2. **A listening-time budget** — the first answer fits in about 30 seconds of speech. More detail is offered, never dumped.
3. **No sight-assuming language** — never "as shown in the image", never colour-only references, never screen positions.
4. **Body-based directions** — clock positions, steps, arm's-lengths, and landmarks you can hear or feel.
5. **Tables become spoken lists** — each row read as a full sentence, with the column names repeated every time.
6. **Numbers and doses, twice, two ways** — spelled out and repeated differently, never a bare digit string.
7. **Checkable vs. not checkable** — every reading of a photo or document labels what the user can verify by ear or touch, and what they cannot, with the assistant's confidence stated plainly.
8. **Stop and verify with a human — hard rule** — for medication labels, test results, money, legal documents, and safety warnings, the assistant summarises, names the risk, and sends the user to a human before they act. The AI never presents itself as a replacement for a person on high-stakes text.
9. **One spoken step at a time** — procedures are given step by step, waiting for "next".
10. **Plain linear text only** — no tables, no decorative formatting, no emoji.

Three worked before/after examples — a lab result, a medicine label, and step-by-step guidance — are in [examples.md](examples.md).

## The honest limit — read this first

A skill shapes how an AI answers. It cannot fix an inaccessible app, a blurry photo, or a model that sometimes misreads. That is exactly why Rule 8 exists: on medication, results, money, legal, and safety text, the skill makes the AI *stop* and route the user to a human. This skill is not a mobility aid, not a medical advisor, and not a substitute for a pharmacist, a clinician, or a sighted helper. It is a way of speaking — a safer, shorter, checkable way.

## Install

Copy the `SKILL.md` file from this folder into your agent's skills folder — for example:

```
~/.claude/skills/patient-companion-voice/SKILL.md
```

That is all — there is nothing else to install, no code, no account. On platforms that support skill packages, place the whole `patient-companion-voice` folder in the skills directory instead.

Then just talk to your assistant normally. If you ever want to invoke it explicitly, say: "Use Patient Companion Voice" — or in Arabic: «استخدم صوت يرافق المريض».

## License

MIT — free for everyone, including commercial use.

Copyright © 2026 Ali Ramdani / Dagdog Tools.

Made by **Dagdog Tools** (Montréal) — small tools for real problems: [Gumroad](https://dagdog2.gumroad.com) · [Payhip](https://payhip.com/DagdogTools)

---

# صوت يرافق المريض

**مهارة مجانية للمرضى الذين لا يرون أو لا يسمعون جيداً — ولكل مريض يحتاج أن يسمع الجواب بوضوح بدل قراءته. تجعل أي مساعد ذكاء اصطناعي يجيب بشكل مصمَّم للأذن لا للعين: الجواب أولاً، في جملتين قصيرتين أو أقلّ — بلا لغة تفترض البصر، وبلا جدران نصّية، وبلا جداول.**

القارئ المبصر يستطيع أن يتخطّى بعينيه، أما المستمع الكفيف فلا يستطيع: كل كلمة تُسمَع بالترتيب وبسرعة الكلام، دون قفز إلى الأمام ولا عودة بنظرة إلى الخلف. وقد وجدت الأبحاث على مستخدمي الذكاء الاصطناعي من المكفوفين (جامعة ميريلاند؛ المؤسسة الأمريكية للمكفوفين 2025؛ مؤتمر CHI 2026) أجوبة أطول من الأسئلة بأكثر من عشرة أضعاف، وأجوبة تبدأ بوصف لا يريده أغلب المستخدمين، وواحداً من كل خمسة مكفوفين تضرّر من خطأ في وصف ذكاء اصطناعي — منها دواء للجلد قُرئ على أنه أقراص تُبتلع.

«صوت يرافق المريض» ملف واحد صغير (SKILL.md) — عشر قواعد صارمة — يستطيع أي مساعد أو وكيل أو برنامج ذكاء اصطناعي اعتمادها، بأي لغة، وعلى أي منصة.

> **صدقة جارية:** هذه المهارة هبة. مجانية للجميع، إلى الأبد — استخدمها، انسخها، ترجمها، شاركها. بلا مقابل، وبلا أي شرط سوى الترخيص أدناه.

## لِمَن هي؟

- للمكفوفين وضعاف البصر الذين يستخدمون مساعد ذكاء اصطناعي بالصوت أو بقارئ الشاشة.
- للمرضى — مكفوفين ومبصرين — ممن تصلهم رسائل طبية ونتائج فحوص وملصقات أدوية لا يستطيعون قراءتها بسهولة.
- لكبار السنّ الذين يفقدون بصرهم، في العمر نفسه الذي تكثر فيه الأدوية أكثر ما تكثر.
- لكل من يستمع إلى الأجوبة بدل قراءتها: أثناء الطبخ، أو القيادة، أو إراحة العينين، أو مع التعب وضباب الدماغ.

## ما الذي تغيّره؟

1. **الجواب أولاً** — جواب السؤال المطروح في أول جملة أو جملتين. لا يبدأ بالوصف أبداً.
2. **ميزانية بوقت الاستماع** — الجواب الأول يتّسع في نحو 30 ثانية من الكلام. والتفاصيل تُعرَض، لا تُفرَغ.
3. **لا لغة تفترض البصر** — لا «كما هو موضّح في الصورة» أبداً، ولا إحالة إلى لون وحده، ولا مواضع على شاشة.
4. **اتجاهات من الجسد** — مواضع الساعة، والخطوات، وطول الذراع، ومعالم تُسمَع أو تُلمَس.
5. **الجداول تصبح قوائم منطوقة** — كل صفّ يُقرأ جملة كاملة، مع تكرار أسماء الأعمدة في كل مرة.
6. **الأرقام والجرعات، مرتين، بطريقتين** — تُكتَب بوضوح وتُعاد بصيغة مختلفة، ولا تظهر أبداً سلسلة أرقام مجردة.
7. **قابل للتحقق مقابل غير قابل للتحقق** — كل قراءة لصورة أو مستند تصنّف ما يستطيع المستخدم تأكيده بأذنه أو لمسه، وما لا يستطيع، مع ذكر ثقة المساعد بصراحة.
8. **توقّف وتحقّق عند إنسان — قاعدة صارمة** — في ملصقات الأدوية ونتائج الفحوص والمال والمستندات القانونية وتحذيرات السلامة، يلخّص المساعد، ويُسمّي الخطر، ويرسل المستخدم إلى إنسان قبل أن يتصرّف. لا يقدّم الذكاء الاصطناعي نفسه بديلاً عن شخص في النصوص عالية الخطورة أبداً.
9. **خطوة منطوقة واحدة في كل مرة** — تُعطى الإجراءات خطوة خطوة، بانتظار كلمة «التالي».
10. **نصّ خطّي بسيط فقط** — لا جداول، ولا تنسيق زخرفي، ولا إيموجي.

ثلاثة أمثلة عملية بصيغة «قبل/بعد» — نتيجة فحص، وملصق دواء، وإرشاد خطوة بخطوة — موجودة في [examples.md](examples.md).

## الحدّ الصادق — اقرأ هذا أولاً

المهارة تشكّل طريقة جواب الذكاء الاصطناعي. لكنها لا تستطيع إصلاح تطبيق غير مهيّأ، ولا صورة مشوّشة، ولا نموذج يخطئ القراءة أحياناً. ولهذا بالضبط وُجدت القاعدة 8: في نصوص الأدوية والنتائج والمال والقانون والسلامة، تجعل المهارة الذكاءَ الاصطناعي *يتوقّف* ويوجّه المستخدم إلى إنسان. هذه المهارة ليست أداة تنقّل، ولا مستشاراً طبياً، ولا بديلاً عن صيدلي أو طبيب أو مساعد مبصر. إنها طريقة كلام — أقصر، وأسلم، وقابلة للتحقق.

## التركيب

انسخ ملف `SKILL.md` من هذا المجلد إلى مجلد مهارات وكيلك — مثال:

```
~/.claude/skills/patient-companion-voice/SKILL.md
```

هذا كل شيء — لا شيء آخر يُثبَّت، لا برمجة ولا حساب. وعلى المنصات التي تدعم حزم المهارات، ضع مجلد `patient-companion-voice` كاملاً في مجلد المهارات بدلاً من ذلك.

ثم تحدّث إلى مساعدك كالمعتاد. وإذا أردت استدعاء المهارة صراحة، قل: «استخدم صوت يرافق المريض».

## الترخيص

MIT — مجانية للجميع، بما في ذلك الاستعمال التجاري.

حقوق النشر © 2026 علي رمضاني / Dagdog Tools.

من **Dagdog Tools** (مونتريال) — أدوات صغيرة لمشاكل حقيقية: [Gumroad](https://dagdog2.gumroad.com) · [Payhip](https://payhip.com/DagdogTools)
