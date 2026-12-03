# ملف الوركفلو: موظف ذكاء اصطناعي (n8n + Ollama + Telegram)

الملف: `zakabyte-ep01-workflow.json` (n8n 2.49.8). هاد نفس الوركفلو اللي بنيناه بالفيديو، بعد ما شلنا منو كل الأسرار.

## تحذير مهم
بس تحط التوكن بعقدة **HTTP Request**، الوركفلو بيصير فيه سر. **لا تشارك الوركفلو ولا تصدّره ولا تنشره** وهو فيه التوكن. وإذا شاركتو بالغلط: روح لـ BotFather وسوّي توكن جديد (Revoke).

## قبل الاستيراد: جهّز جدولين (Data tables)
من n8n: Data tables > Create data table.

1. جدول **messages** بخمس أعمدة: `time` (date/time)، `message` (string)، `label` (string)، `priority` (string)، `reply` (string).
2. جدول **state** بعمودين: `name` (string)، `value` (number). ضيف سطر واحد بإيدك: `name` = `offset`.
   - قيمة البداية (seed): آخر `update_id` شفتو + 1. إذا البوت جديد وما في شي: حط `0`.
   - ما تتركو فاضي ولا تمسح السطر: إذا ما في سطر، الوركفلو بيوقف بصمت.

## خطوات الاستيراد
1. n8n > Workflows > Create workflow.
2. قائمة النقاط الثلاث فوق > **Import from file...** واختار `zakabyte-ep01-workflow.json`.
3. الوركفلو بيجي غير منشور (unpublished). خليه هيك لحد ما تخلّص الإعدادات.
4. بالإعدادات (Settings) تأكد إنو **Execution order = v1** (موجود بالملف). مهم: ترتيب "خزّن الأوفست قبل الفلتر" مبني عليه.

## وين بتحط التوكن (من BotFather)
- **عقدة HTTP Request**: بالـ URL بدّل `YOUR_BOT_TOKEN` بالتوكن، يعني `https://api.telegram.org/bot<التوكن>/getUpdates`.
- **عقدتين Send a text message و Send a text message1**: اعمل credential جديد من نوع **Telegram API** (Access Token = نفس التوكن) واختارو بالعقدتين.
- **عقدتين Ollama Chat Model**: اعمل credential من نوع **Ollama** (Base URL لسيرفر Ollama عندك) واختارو. الموديل `qwen3:8b`، نزّلو أول شي: `ollama pull qwen3:8b`.

## رقم الشات (chat id)
- بعقدة **Only me** (الفلتر) القيمة اليمين هي `123456789`: رقم مزيّف. بدّلو برقمك (Number، مو نص).
- بعقدة **Send a text message** (فرع Execute workflow) نفس الشي: بدّل `123456789` برقمك.
- رقمك بتعرفو لما ترسل رسالة للبوت وتفتح `getUpdates`: بتلاقيه بـ `message.chat.id`.

## ربط الجداول
بكل عقدة Data table (**Insert row**، **Insert row1**، **Get row(s)**، **Save offset**) اختار جدولك من القائمة: `messages` للأولين، `state` للتانيين.

## البنية (للتأكد بعد الاستيراد)
- مسار الدردشة: When chat message received > Basic LLM Chain (Ollama Chat Model + Structured Output Parser) > Insert row > Chat.
- مسار تيليغرام: Schedule Trigger > Get row(s) > HTTP Request > Split Out، وبعدين فرعين: فوق **Save offset**، تحت **Only me** > Basic LLM Chain1 > Insert row1 > Send a text message1.
- عقدة Send a text message (مع When clicking 'Execute workflow') هي اختبار الفصل التامن.
