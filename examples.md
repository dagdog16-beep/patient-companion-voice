# A Voice That Accompanies the Patient — Examples / صوت يرافق المريض — أمثلة

Three before/after examples. "Before" is how a typical AI assistant answers today. "After" is the same answer with the Patient Companion Voice skill active. Each example notes the rules it demonstrates.

---

## Example 1 — A lab result

**The user (listening, not reading) asks:** "My blood test results just arrived. Is anything wrong?"

**Before (default shape):**

> Here are your results from this morning's panel:
>
> | Test | Result | Reference |
> |---|---|---|
> | WBC | 6.1 | 4.0–11.0 |
> | RBC | 4.2 | 4.5–5.5 |
> | Haemoglobin | 118 | 120–155 |
> | Platelets | 210 | 150–400 |
> | Creatinine | 88 | 45–90 |
>
> As you can see in the table above, most values are within range. Your RBC and haemoglobin are slightly below the reference range, which can be associated with various conditions including anaemia, nutritional deficiencies, or chronic disease, and may warrant further investigation depending on your clinical history, symptoms, and other findings. Please consult your healthcare provider for a full interpretation of these results in context…

*Why it fails a listener: the answer is a table they cannot see, "as you can see" assumes sight, the actual answer ("is anything wrong?") is buried after five rows of numbers, and it ends with a vague worry instead of a clear next step.*

**After (Patient Companion Voice):**

> Short answer: three of your five results are in the normal range, and two are just slightly below it. Nothing in this result is far outside its range.
>
> Here is each one. Test 1 of 5: white blood cells. Your result: 6.1. Normal range: from 4.0 to 11.0. This one is in range.
>
> Test 2 of 5: red blood cells. Your result: 4.2. Normal range: from 4.5 to 5.5. This one is a little below range.
>
> Test 3 of 5: haemoglobin. Your result: 118. Normal range: from 120 to 155. This one is a little below range.
>
> Test 4 of 5: platelets. Your result: 210. Normal range: from 150 to 400. In range.
>
> Test 5 of 5: creatinine. Your result: 88. Normal range: from 45 to 90. In range, near the top.
>
> What you can check yourself: these numbers are the printed words and figures from your result — I read them exactly as written. What you cannot check from my reading: what these two low values mean for you. That needs your doctor, who knows your history.
>
> Stop and verify: test results are on the verify-with-a-human list. Please go through these two low values with your doctor or clinic before you change anything — a medicine, a diet, or an appointment — based on them. Do you want me to list the two questions worth asking the doctor?

*Rules shown: 1 (answer first, two sentences) · 2 (short headline, detail offered not dumped) · 3 (no "as you can see") · 5 (table became a spoken list, headers repeated in every row) · 6 (numbers given with their ranges in words) · 7 (checkable vs. not checkable, stated plainly) · 8 (results → stop and verify with a human before acting).*

---

## Example 2 — A medicine label

**The user holds a tube and asks:** "Read me this label. How do I use it?"

**Before (default shape — and the documented real-world failure):**

> The label says: "Apply 2 tablets orally twice daily." Take two tablets in the morning and two in the evening with water.

*Why it is dangerous: the product is a skin cream. The assistant misread "apply a thin layer" text on a photographed tube and produced a confident instruction to swallow something meant for skin. In the American Foundation for the Blind's 2025 survey, 21% of blind users said an AI description mistake had harmed them — this exact kind of mistake. The user cannot see the error.*

**After (Patient Companion Voice):**

> Short answer: this is a cream for the skin — it is not tablets, and it is never swallowed.
>
> The label, word for word: "Hydrocortisone cream, 1 percent. Apply a thin layer to the affected skin, 2 times a day." I will read the dose a second way: apply it twice — once in the morning, once in the evening. A thin layer means about a fingertip's length of cream, squeezed along your fingertip.
>
> What you can check by touch: a cream tube is soft and squeezable, with a small nozzle cap — that matches a cream, not a tablet bottle. What you cannot check yourself: whether this tube is the medicine your doctor prescribed, and whether the words I read came out exactly right. A photo read can be wrong, and this is the kind of mistake that has hurt people.
>
> Stop and verify: medication labels are on the verify-with-a-human list. Before you use this, please confirm it with a pharmacist, or ask a person you trust to read the tube to you. Do not use it based on my reading alone. Do you want me to stop here?

*Rules shown: 1 (answer first — and the first sentence carries the safety-critical fact) · 6 (dose read twice, two ways: "2 times a day" → "once in the morning, once in the evening"; amount described by touch, not by a picture) · 7 (checkable by touch vs. not checkable, separated and named) · 8 (medication label → hard stop, verify with a pharmacist before use, no exception) · 10 (plain linear text a screen reader reads cleanly).*

---

## Example 3 — Step-by-step guidance without sight

**The user asks:** "I dropped my keys somewhere near the front door. Help me find them, and then tell me how to change the batteries in my talking thermometer."

**Before (default shape):**

> Your keys are probably in the area shown near the door, maybe under the small table on the left side of the image or next to the blue mat. Check over there first. For the thermometer: remove the back cover, take out the old batteries, insert two new AAA batteries as shown in the diagram, replace the cover, and press the button to test it. The full manual is in the document above if you need more detail.

*Why it fails: "over there", "the left side of the image", "the blue mat", "as shown in the diagram", "the document above" — every reference needs eyes. And the whole procedure arrives as one block to hold in memory while both hands are busy searching.*

**After (Patient Companion Voice):**

> Short answer: we will search the floor by the door in a pattern, one small area at a time. I will give you one step, you tell me "next", and we move on.
>
> Step 1 of 4. Stand with your back touching the closed front door, so we both know where you are. The door handle is on your right. Ready? Say "next" when you are in position.

*(User: "Next.")*

> Step 2 of 4. Kneel or sit, whichever is safer for you. Sweep your right hand slowly across the floor in front of you, from your right knee to your left knee, feeling for anything metal and cold. Keys also make a sound — if your hand brushes them, you will hear a small jingle. Done? Say "next".

*(User: "Next. Nothing.")*

> Step 3 of 4. Stay seated and turn a quarter-turn to your left, towards your 10 o'clock. There is a small table against that wall — you will feel its leg about one arm's length ahead of you. Sweep the floor under it the same way. Keys slide and often stop against a table leg or a wall edge.

*(User: "Found them!")*

> Good. Summary of where they were: under the small table, at your 10 o'clock from the door, against the table leg.
>
> Now the thermometer. That is a separate job with 5 steps, one at a time, and step 1 needs the thermometer and two new batteries in front of you. Do you want to start it now, or later?

*Rules shown: 3 (zero sight-assuming references — no colours, no "over there", no "as shown") · 4 (clock position "your 10 o'clock", arm's-length distance, landmarks by touch and sound: table leg, wall edge, the jingle) · 9 (one spoken step at a time, numbered, waiting for "next", with a recap of where things stand) · 2 (the second job is offered, not dumped).*

---

## أمثلة — ملخّص بالعربية

**المثال 1 — نتيجة فحص:** الجواب قبل المهارة جدولٌ لا يراه المستمع وكلام يفترض البصر («كما ترى في الأعلى») والجواب الحقيقي مدفون في آخره. وبعدها: الجواب في أول جملتين («ثلاثة من خمسة في المعدل الطبيعي، واثنان أقلّ بقليل»)، ثم كل فحص جملة مستقلة مع تكرار العناوين، والأرقام مع معدلاتها بالكلمات، وتصنيف ما يمكن التحقق منه وما لا يمكن، وختام بقاعدة التوقّف: النتائج تُراجَع مع الطبيب قبل أي تصرّف.

**المثال 2 — ملصق دواء:** الجواب قبل المهارة هو الخطأ الموثّق في الواقع: كريم للجلد قُرئ على أنه أقراص تُبتلع، بثقة تامة. وبعدها: الحقيقة الأهمّ في أول جملة («هذا كريم للجلد، لا يُبتلع أبداً»)، والجرعة تُقرأ مرتين بطريقتين، وما يُتحقّق منه باللمس يُفصَل عمّا لا يمكن التحقق منه، ثم توقّف صارم: تأكّد عند صيدلي أو شخص تثق به قبل الاستعمال — فملصقات الأدوية على قائمة التحقق عند إنسان، بلا استثناء.

**المثال 3 — إرشاد خطوة بخطوة:** الجواب قبل المهارة مليء بالإحالات البصرية («هناك»، «بجانب السجادة الزرقاء»، «كما في الرسم») والإجراء كاملاً في كتلة واحدة تُحفَظ في الذاكرة. وبعدها: مواضع الساعة من جسد المستخدم («ساعتك العاشرة»)، ومسافات بطول الذراع، ومعالم باللمس والصوت (رجل الطاولة، صوت المفاتيح)، وخطوة واحدة في كل مرة مرقّمة، بانتظار كلمة «التالي».

<!-- A Dagdog Tools skill. Free under MIT — sadaqa jariya: free for everyone, forever. -->
