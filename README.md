<p align="center"><img src="media/logo.png" width="150" alt="Al-Bayan"></p>

<h1 align="center">البيان · Al-Bayan</h1>

<p align="center"><a href="#العربية">العربية</a> · <a href="#english">English</a> · <a href="../../releases/latest">تنزيل · Download</a></p>

---

<div dir="rtl">

## العربية

البيان برنامج لويندوز يجمع عدة موديلات ذكاء اصطناعي في فريق واحد. موديل مدير يخطط ويوزّع العمل، وموديلات عاملة تنفّذه، وأنت توافق على ما يمس جهازك.

<a href="https://cdn.jsdelivr.net/gh/alkuser4/albayan@main/media/albayan-ar.mp4"><img src="media/preview-ar.webp" alt="شاهد فيديو التعريف بالبيان" width="100%"></a>

اضغط المعاينة لفتح الفيديو كاملًا مع الصوت (48 ثانية).

### ماذا يستطيع

**اسأل ملفاتك.** أرفق ملف PDF أو Word أو ملفًا نصيًا، واسأل عنه بالعربية. الجواب يأتي مع رقم الصفحة، وتفتح منه نتيجة العامل كاملة. الملفات المصوّرة ضوئيًا دون نص غير مدعومة بعد.

<img src="media/ar-files.jpg" alt="سؤال عن سعر صنف في ملف أسعار، والجواب مع رقم الصفحة" width="100%">

**مدير يخطط، وعمال ينفّذون.** تختار الموديل لكل دور. يمكن أن يكون المدير سحابيًا قويًا والعمال موديلات محلية على جهازك، فيقل ما تدفعه للمزوّد.

<img src="media/ar-team.jpg" alt="غرفة المدير وفيها ثلاثة عمال" width="100%">

**شاهد الدليل.** كل عامل يعرض السطر الذي بنى عليه نتيجته، ويتحقق البرنامج أن السطر موجود فعلًا فيما قرأه.

<img src="media/ar-proof.jpg" alt="ثلاثة عمال، ومع كل نتيجة السطر الذي يثبتها" width="100%">

**القرار لك.** في الوضع الافتراضي، تنتظر الأوامر التي تغيّر جهازك موافقتك قبل التنفيذ.

<img src="media/ar-approve.jpg" alt="البرنامج يطلب الإذن قبل تنفيذ أمر" width="100%">

**علّمه المزيد.** أضف مهارات وإضافات وخوادم أدوات (MCP) من رابط أو مجلد. تراها قبل تثبيتها، وخوادم الأدوات البعيدة التي تأتي معها تبقى متوقفة حتى تفعّلها.

### التثبيت

1. افتح [صفحة الإصدارات](../../releases/latest) ونزّل ملف `Albayan-Setup`.
2. شغّله واتبع الخطوات.
3. أضف موديلًا من صفحة «الموديلات والميزانيات»: محليًا من ملف GGUF، أو سحابيًا بمفتاحك.
4. عيّن المدير والعمال، ثم ابدأ محادثة.

المثبّت غير موقّع بشهادة تجارية، لذلك قد يعرض ويندوز رسالة «Windows protected your PC». تأكد أن الملف من هذه الصفحة، ثم اختر More info وبعدها Run anyway. وبصمة الملف (SHA-256) موجودة في `update.json` مع كل إصدار، لتطابقها.

### ما تحتاجه

- ويندوز 11، وهو النظام الذي اختُبر عليه البرنامج.
- للموديلات المحلية: بطاقة رسومات تسرّع العمل كثيرًا. اختُبر على بطاقة بذاكرة 8 غيغابايت مع موديل Qwen3 8B.
- للموديلات السحابية: اتصال بالإنترنت ومفتاح من المزوّد.

### خصوصيتك

محادثاتك ومفاتيحك تُحفظ على جهازك. الموديل المحلي يعمل على جهازك. أما المزوّد السحابي فيصله ما ترسله إليه في المحادثة.

</div>

---

## English

Al-Bayan is a Windows app that turns several AI models into one team. A manager model plans and shares out the work, worker models do it, and you approve anything that touches your PC.

<a href="https://cdn.jsdelivr.net/gh/alkuser4/albayan@main/media/albayan-en.mp4"><img src="media/preview-en.webp" alt="Watch the Al-Bayan introduction video" width="100%"></a>

Click the preview to open the full video with sound (48 seconds).

### What it can do

**Ask your files.** Attach a PDF, a Word document or a text file and ask about it. The answer comes with the page number, and you can open the worker's full result. Scanned files with no text are not supported yet.

<img src="media/en-files.jpg" alt="A question about a price list, answered with the page number" width="100%">

**One plans, the others deliver.** You choose the model for each role. The manager can be a strong cloud model while the workers run on your own PC, so you pay the provider for less.

<img src="media/en-team.jpg" alt="The manager room with three workers" width="100%">

**See the proof.** Every worker shows the line behind its result, and the app checks that the line really is in what the worker read.

<img src="media/en-proof.jpg" alt="Three workers, each result with the line that proves it" width="100%">

**You decide.** By default, commands that change your PC wait for your approval before they run.

<img src="media/en-approve.jpg" alt="The app asks before it runs a command" width="100%">

**Teach it more.** Add skills, plugins and tool servers (MCP) from a link or a folder. You see them before you install them, and remote tool servers they bring stay off until you turn them on.

### Install

1. Open the [releases page](../../releases/latest) and download `Albayan-Setup`.
2. Run it and follow the steps.
3. Add a model on the "Models & budgets" page: a local GGUF file, or a cloud provider with your key.
4. Assign the manager and the workers, then start a chat.

The installer has no commercial signature, so Windows may show "Windows protected your PC". Make sure the file came from this page, then choose More info and Run anyway. The file's SHA-256 is in `update.json` with every release, so you can compare it.

### What you need

- Windows 11, the system the app was tested on.
- For local models, a graphics card makes a big difference. Tested on an 8 GB card with Qwen3 8B.
- For cloud models, an internet connection and a key from the provider.

### Your privacy

Your chats and keys are stored on your PC. A local model runs on your PC. A cloud provider receives what you send it in the chat.

---

<p align="center">© 2026 البيان للبرمجيات · Al-Bayan Software<br>جميع الحقوق محفوظة · All rights reserved<br><a href="mailto:albayan4p@gmail.com">albayan4p@gmail.com</a></p>
