# Lucy & Yak — استخراج بيانات المنتجات

## المشكلة والحل

يحتاج فريق العميل إلى بيانات منتجات المتجر بصيغة منظمة تسهّل مراجعتها وتحليلها وإعادة استخدامها. جمعها يدويًا يستغرق وقتًا، كما أن الاعتماد على صفحات HTML يجعل الاستخراج حساسًا لتغييرات التصميم.

يوفر هذا المشروع أداة Python تقرأ كتالوج المنتجات من واجهة Shopify العامة بصيغة JSON، تنظّف حقول المنتجات والمتغيرات والصور، ثم تحفظ كل منتج كسطر JSON مستقل. يدعم التشغيل المتكرر مع منع تكرار المنتجات الموجودة، ويطبق تأخيرًا بين الطلبات وإعادة المحاولة عند أخطاء الشبكة أو حدود الطلبات.

> الأداة تقرأ البيانات العامة المتاحة من متجر Lucy & Yak. نجاح التشغيل وحجم النتائج يعتمدان على إتاحة واجهة المتجر والاتصال بالشبكة وقت التنفيذ.

## التشغيل بأمر واحد على Windows

بعد تثبيت Python 3.10 أو أحدث وفتح PowerShell داخل مجلد المشروع، شغّل:

```powershell
powershell -ExecutionPolicy Bypass -File .\run.ps1
```

ينشئ `run.ps1` بيئة `.venv` عند الحاجة، يثبت الاعتمادية المحددة في `requirements.txt`، ثم يشغّل جلب الكتالوج. لا يحتاج العميل إلى تنفيذ خطوات إعداد منفصلة.

## أين توجد النتائج؟

- `data/processed/products_cleaned.jsonl` — المنتجات المنظّفة، منتج واحد في كل سطر.
- `logs/scraper.log` — سجل التشغيل والأخطاء.

التشغيل الافتراضي يضيف المنتجات الجديدة ويتجاوز المعرّفات الموجودة. لإعادة بناء الملف من البداية، شغّل يدويًا:

```powershell
.\.venv\Scripts\python.exe -m src.main --overwrite
```

للتجربة المحدودة (صفحتان كحد أقصى):

```powershell
.\.venv\Scripts\python.exe -m src.main --max-pages 2
```

## لقطات توضيحية

اللقطات التالية تعرض نتيجة تشغيل فعلية بتاريخ 13 ديسمبر 2026: جُلبت صفحة واحدة (حد أقصى 250 منتجًا)، وأعاد المتجر 247 منتجًا، وحُفظت السجلات في `data/processed/products_cleaned.jsonl`. لقطة البيانات تعرض مقتطفًا من سجل حقيقي في الملف الناتج.

### تشغيل السكربت

![لقطة توضيحية لأمر التشغيل ورسائل الاستخراج](docs/screenshots/run-example.svg)

### شكل البيانات الناتجة

![لقطة توضيحية لسجل منتج بصيغة JSONL](docs/screenshots/data-example.svg)

## محتوى سجل المنتج

يحتوي كل سطر JSON على حقول مثل `id`, `title`, `handle`, `product_type`, `vendor`, `tags`, التواريخ، `variants` (ومنها السعر وSKU والتوفر)، وروابط `images`.

مثال توضيحي مختصر:

```json
{"id":123456789,"title":"Example Cotton Dungarees","handle":"example-cotton-dungarees","product_type":"Dresses","vendor":"Lucy & Yak","tags":["Cotton","Dungarees"],"variants":[{"id":987654321,"title":"Blue / S","price":"55.00","compare_at_price":null,"sku":"EX-BLU-S","available":true}],"images":["https://cdn.example.com/product.jpg"]}
```

## خيارات إضافية

```powershell
# الخيارات المتاحة
.\.venv\Scripts\python.exe -m src.main --help

# اختيار ملف إخراج آخر
.\.venv\Scripts\python.exe -m src.main --output data/processed/client_export.jsonl

# جلب منتج واحد بواسطة handle
.\.venv\Scripts\python.exe -m src.scraper --handle yolanda-bed-set-in-red-gingham
```

## بنية المشروع

```text
config/                 إعدادات المتجر والمهل ومسارات الملفات
src/main.py             جلب الكتالوج وتشغيل سطر الأوامر
src/pipeline.py          تنظيف السجلات وحفظ JSONL ومنع التكرار
src/scraper.py           جلب منتج منفرد حسب handle
data/processed/          ملف المنتجات الناتج
logs/                    سجل التشغيل
docs/screenshots/        لقطات توضيحية مرفقة
run.ps1                  إعداد البيئة وتشغيل المشروع بأمر واحد
```

## ملاحظات الاستخدام

- يتطلب التشغيل اتصالًا بالإنترنت وإمكانية الوصول إلى `lucyandyak.com`.
- يحترم السكربت تأخيرًا بين الطلبات ويعيد المحاولة عند `429` وأخطاء الاتصال.
- صيغة `JSONL` مناسبة للقراءة سطرًا بسطر بواسطة Python وأدوات تحليل البيانات.
- لا يكتب المشروع ملفات البيانات الناتجة إلى Git؛ فهي مستثناة عبر `.gitignore`.

## الترخيص

المشروع مرخّص بموجب [MIT License](LICENSE).
