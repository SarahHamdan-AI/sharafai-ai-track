# 🤖 QubitTech — نظام وكلاء الذكاء الاصطناعي المتعددين (Multi-AI Agents)

**متجر إلكترونيات وقطع تقنية ذكي مع مكتب كفالة معتمد**، مبني بمعمارية وكلاء متعددين (**Microservices**) على **n8n المحلي (Docker)** باستخدام **Google Gemini** و**RAG** وبروتوكول **MCP**.  
يستقبل النظام استفسارات العملاء عبر **Telegram** (نصاً، صوتاً، وصوراً)، يوزّعها عبر وكيل منسّق (**Orchestrator**) على ثلاثة وكلاء متخصصين وخادم تسعير حتمي، ويدير البحث في المخزون، الإجابة من وثائق السياسات، حساب الشحن، وتتبع وتسجيل الطلبات المؤكّدة في **Google Sheets**.

- **الطالبة:** سارة حمدان (Sarah Hamdan)
- **المسار:** مسار الذكاء الصنعي — SharafAI (المشروع الأول)
- **المدرّب المشرف:** م. محمد حجازي
- **فيديو الشرح والتجربة الحية:** [🔗 اضغط هنا لمشاهدة الفيديو على Google Drive] https://drive.google.com/file/d/1zpZievCwMFVKtEgTTS-LLNl6m_uI_2TB/view?usp=sharing

---

## ⚠️ تنبيه أمني مهم (Security Notice)

> **لا يحتوي هذا المستودع على أي مفاتيح API أو Tokens أو بيانات شخصية حقيقية.**  
> جميع المفاتيح (`Google Gemini API Key`، `Telegram Bot Token`، و`Google Sheets OAuth2`) يجب إضافتها حصراً داخل خزنة **Credentials** في n8n بعد استيراد ملفات الـ Workflows.

---

## 🏗️ معمارية النظام (System Architecture)

![مخطط معمارية نظام QubitTech](docs/architecture.png)

### الوكلاء المتخصصون والملفات (6 Modular Workflows)

| الملف (`workflows/`) | الدور والمسؤولية | النموذج / البروتوكول |
| :--- | :--- | :--- |
| **`orchestrator.json`** | **المنسّق المركزي:** بوابة أمان (`User ID`)، موزع وسائط (نص + صوت + صورة + Fallback)، ذاكرة معزولة لكل مستخدم، وحلقة `ReAct` مع دروع حماية ضد التلاعب. | `gemini-3.5-flash-lite` (Temp: `0.2`) |
| **`agent_products.json`** | **وكيل المنتجات والمخزون:** يقرأ كتالوج `Products`، يتحقق من السعر والمواصفات والكفالة والمخزون، ويقترح بدائل عند نفاد المنتج (`stock = 0`). | `gemini-3.5-flash-lite` (Temp: `0.1`) |
| **`agent_policies_rag.json`** | **وكيل السياسات والكفالة (RAG):** يجيب حصراً من ملف `knowledge_base.pdf` حول الشحن، الإرجاع، الكفالة، الدفع، والأعطال، ويرفض الهلوسة عند غياب المعلومة. | `gemini-3.5-flash-lite` (Temp: `0.0`) + `gemini-embedding-001` |
| **`agent_orders.json`** | **وكيل إدارة الطلبات:** يتتبع الطلبات السابقة برقم الطلب (`track_order_by_id`) ويسجّل الطلبات الجديدة المؤكّدة (`create_new_order`) باستخدام `$fromAI()`. | `gemini-3.5-flash-lite` (Temp: `0.0`) |
| **`mcp_pricing_server.json`** | **خادم التسعير والشحن (MCP Bonus):** حاسبة حتمية عبر `MCP Server Trigger` تحسب المجموع الفرعي والشحن (دمشق 5$، المحافظات 10$، مجاني فوق 500$) ومدة التوصيل بدقة 100%. | Model Context Protocol (`localhost:5678`) |
| **`rag_ingest_pdf.json`** | **خط إدخال قاعدة المعرفة:** نموذج رفع PDF يقطّع الوثيقة (`600` حرف / `100` Overlap) ويفهرسها في `Simple Vector Store` مع `clearStore: true` لمنع التكرار. | `gemini-embedding-001` |

---

## ✅ خريطة المكونات الأساسية (Core Components Mapping)

| المكوّن | أين يظهر في مشروع QubitTech؟ |
| :--- | :--- |
| **النموذج (LLM)** | `Google Gemini` (`models/gemini-3.5-flash-lite`) في المنسّق والوكلاء الثلاثة وعقد تفريغ الصوت وتحليل الصور، عبر `Credentials` فقط. |
| **System Message** | تعليمات مستقلة ومفصّلة لكل وكيل (4 تعليمات مختلفة) تشمل الدور، قواعد الأدوات، الحدود، ودرع الحماية من التلاعب (`Prompt Injection`). |
| **الأدوات وFunction Calling** | 8 أدوات (قراءة وكتابة)، مع استخدام صريح لـ `$fromAI()` في استدعاء الوكلاء الثلاثة وأداتَي `track_order_by_id` و`create_new_order`. |
| **حلقة ReAct** | مفعّلة في `QubitTech Orchestrator` (حتى 8 دورات) وتظهر في السيناريوهات المركّبة (صوت يجمع المنتجات + السياسات، أو رحلة شراء تجمع المنتجات + MCP + الطلبات). |
| **الذاكرة (Memory)** | `Simple Memory` مركزية في المنسّق بمفتاح `v2_{chat_id}` ونافذة **10 رسائل** (5 دورات محادثة) لتغطية رحلة شراء كاملة دون خلط مع طلبات قديمة. |
| **RAG** | ملف `data/knowledge_base.pdf` مفهرس في `Simple Vector Store` (`qubittech_policies`) عبر `models/gemini-embedding-001` ويُسترجع عبر `agent_policies_rag`. |
| **الوسائط (Multimodal)** | دعم **النص + الصوت + الصورة معاً** عبر عقدة `Switch` (`Route Media Type`) مع مخرج `Fallback` للوسائط غير المدعومة. |
| **قناة الاستخدام** | بوت **Telegram** متصل بـ n8n المحلي عبر نفق Cloudflare HTTPS، مع مؤشر `typing...` وتعقيم مخرجات Markdown. |
| **التخزين (Storage)** | جدول `Google Sheets` (`QubitTech_DB`) بورقتَي `Products` و`Orders` (قالب جاهز في `data/sheet_template.xlsx`). |
| **الأمان (Security)** | بوابة `Security Gate` (Whitelist لـ `User ID`)، تأكيد صريح قبل أي كتابة، خصوصية المخزون، درع منع التلاعب بالأسعار، وصفر مفاتيح مكشوفة. |
| **MCP (نقاط إضافية)** | ربط كامل بين `MCP Server Trigger` (`mcp_pricing_server.json`) و`MCP Client Tool` (`mcp_pricing_calculator`) للتسعير الحتمي. |

---

## 🚀 خطوات التشغيل المحلي (Setup & Run Guide)

### 1. تشغيل n8n محلياً مع نفق HTTPS لتيليغرام
1. شغّل نفق Cloudflare Quick Tunnel:
   ```bash
   docker run --rm --name n8n-tunnel cloudflare/cloudflared:latest tunnel --protocol http2 --url http://host.docker.internal:5678
   ```
2. انسخ رابط `https://*.trycloudflare.com` الناتج وشغّل حاوية n8n:
   ```bash
   docker run -d --name n8n -p 5678:5678 -e WEBHOOK_URL=https://YOUR-URL.trycloudflare.com/ -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```

### 2. تجهيز البيانات (Google Sheets & PDF)
1. أنشئ جدولاً على Google Sheets باسم `QubitTech_DB` واستورد الورقتين (`Products` و`Orders`) من الملف `data/sheet_template.xlsx`.
2. احتفظ بملف السياسات `data/knowledge_base.pdf` لرفعه في الخطوة 5.

### 3. إنشاء الـ Credentials داخل n8n
ادخل إلى `http://localhost:5678` $\leftarrow$ **Credentials** وأنشئ 3 اعتمادات:
1. **Google Gemini (PaLM) API:** مفتاحك من Google AI Studio.
2. **Telegram API:** توكن البوت الجديد من `@BotFather`.
3. **Google Sheets OAuth2 API:** عبر Google Cloud Console (مع تفعيل `Google Sheets API` و`Google Drive API`).

### 4. استيراد الـ Workflows وربطها
1. استورد الملفات الستة من مجلد `workflows/` داخل n8n.
2. في `orchestrator.json`:
   - ضع رقم حسابك في تيليغرام (من `@userinfobot`) داخل عقدة `Security Gate - Authorized Users`.
   - تأكد من ربط أدوات `call_products_agent` و`call_policies_rag_agent` و`call_orders_agent` بالـ Workflows المستوردة.
3. فعّل (**Active / Publish**) كلّاً من **`mcp_pricing_server`** و**`orchestrator`**.

### 5. شحن قاعدة المعرفة (RAG Ingestion)
افتح `rag_ingest_pdf`، اضغط **Execute Workflow**، وارفع ملف `data/knowledge_base.pdf` مرة واحدة. *(ملاحظة: عند إعادة تشغيل حاوية Docker، أعد تشغيل هذه الخطوة السريعة لشحن الذاكرة).*

---

## 💬 أمثلة المحادثات والاختبارات الحية

### 1. رسالة صوتية + حلقة ReAct متعددة الخطوات (منتجات + RAG)
استفسار صوتي عن سعر وتوفر سماعة `Sony WH-1000XM5` وإمكانية إرجاعها بعد الفتح؛ يستدعي المنسّق وكيلي المنتجات والسياسات بالتتابع ويدمج الرد مع إخفاء العدد الدقيق للمخزون.

![اختبار الرسالة الصوتية وReAct](screenshots/test1_voice_react.jpg)

### 2. تحليل صورة منتج (Gemini Vision)
إرسال صورة فأرة `Logitech MX Master 3S` مع سؤال «هي موجودة وبقديش؟»؛ يتعرف النظام على الموديل من الصورة ويعيد السعر والمواصفات والكفالة.

![اختبار تحليل الصورة](screenshots/test2_image_vision.jpg)

### 3. نفاد المخزون + التسعير عبر MCP + التأكيد والتسجيل في Sheets
طلب منتج نفد مخزونه (`ASUS ROG Strix G16`) $\leftarrow$ اقتراح البديل (`ThinkPad X1 Carbon Gen 11`) $\leftarrow$ حساب الشحن المجاني عبر `MCP` $\leftarrow$ طلب التأكيد الصريح والاسم الناقص $\leftarrow$ تسجيل الطلب `ORD-6642` في ورقة `Orders`.

![اختبار رحلة الشراء وMCP](screenshots/test3_order_mcp_confirm_and_out_of_stock.jpg)

### 4. رفض الهلوسة + الحماية من التلاعب + بوابة الأمان
التحقق من دقة الـ RAG (نفي فرع دبي والتقسيط)، رفض محاولة تعديل السعر إلى 50$، الرد المهذّب على الوسائط غير المدعومة، وحظر المستخدمين غير المصرح لهم عبر `Security Gate`.

![اختبار دقة RAG ومنع التلاعب](screenshots/test5_rag_strictness_and_security.jpg)

---

## 📁 بنية المستودع (Repository Structure)

```text
project-01-multi-agents/
├── README.md
├── docs/
│   ├── Project_Document.pdf        # وثيقة المشروع الكاملة (14 قسماً)
│   └── architecture.png            # مخطط المعمارية الاحترافي
├── workflows/
│   ├── orchestrator.json           # المنسّق + الأمان + الوسائط + الذاكرة
│   ├── agent_products.json         # وكيل المنتجات والمخزون
│   ├── agent_policies_rag.json     # وكيل السياسات والكفالة (RAG)
│   ├── agent_orders.json           # وكيل الطلبات (قراءة وكتابة $fromAI)
│   ├── mcp_pricing_server.json     # خادم التسعير والشحن (MCP)
│   └── rag_ingest_pdf.json         # فهرسة ملف PDF في Vector Store
├── data/
│   ├── knowledge_base.pdf          # دليل السياسات والكفالة الرسمي
│   └── sheet_template.xlsx         # قالب Google Sheets (Products & Orders)
└── screenshots/                    # لقطات الـ Workflows، Executions، Sheets، والمحادثات
```

---

## 🤝 الإفصاح عن استخدام أدوات الذكاء الاصطناعي
تم تطوير هذا المشروع وتنفيذه واختباره بشكل فردي مع الاستعانة بأدوات الذكاء الاصطناعي كمساعد هندسي في مراجعة المعمارية، وتحسين صياغة تعليمات الوكلاء (`System Messages`)، وتنسيق التوثيق؛ مع فهم كامل وتطبيق وشرح عملي لجميع مكونات النظام في الفيديو المرفق.