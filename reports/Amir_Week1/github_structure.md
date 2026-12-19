# ساختار پیشنهادی مخزن GitHub

**اصول:** (۱) مخزن باید **عمومی** باشد و Notebook از آن در پلتفرم ثبت شود ([FAQ](https://i-guide.io/spatial-ai-challenge-2027/spatial-ai-challenge-2027-faq/))؛ (۲) منطق در `src/`، روایت در Notebook؛ (۳) داده خام هرگز در گیت نیست؛ (۴) ساده و قابل توسعه.

```text
urban-heat-justice/
├── README.md
├── LICENSE
├── requirements.txt
├── environment.yml
├── agent.md                 # قوانین ثابت پروژه برای agentها
├── handoff.md               # وضعیت زنده کار
├── tasks.md                 # فهرست وظایف
├── config/
│   ├── phoenix.yaml
│   └── city_template.yaml
├── data/
│   ├── raw/                 # فقط .gitkeep + MANIFEST
│   ├── interim/             # فقط .gitkeep
│   └── processed/           # فقط خروجی‌های کوچک مجاز
├── notebooks/
├── src/
│   ├── data/
│   ├── heat/
│   ├── accessibility/
│   ├── equity/
│   └── optimization/
├── outputs/
│   ├── figures/
│   ├── maps/
│   └── tables/
├── docs/
├── reports/                 # گزارش‌های هفتگی اعضا (مثل Amir_Week1)
└── tests/
```

## توضیح هر مورد

| مسیر | محتوا | نکته |
|---|---|---|
| `README.md` | معرفی، نحوه اجرا روی پلتفرم، لینک Dataset/DOI، مجوز، محدودیت‌ها | هم خوراک ارزیابی FAIR است. |
| `LICENSE` | مجوز کد | پیشنهاد MIT یا Apache-2.0؛ **تصمیم با تیم**. مجوز داده جدا در `docs/data_licenses.md`. |
| `requirements.txt` | نسخه‌های pin‌شده برای `%pip install` | همان فهرست برای Custom Kernel (مهلت ۱ مارس) استفاده می‌شود. |
| `environment.yml` | محیط conda برای توسعه محلی | برای درخواست Custom Kernel هم قابل ارسال است. |
| `agent.md` / `handoff.md` / `tasks.md` | قوانین ثابت / وضعیت زنده / وظایف | طبق روال کاری پروژه. |
| `config/` | شهر، سال، فصل، وضوح شبکه، آستانه‌ها، وزن‌ها | هیچ ثابت دلخواهی داخل کد نباشد؛ انتقال‌پذیری به شهر دوم فقط با تغییر config. |
| `data/raw/` | داده خام دریافتی | **در گیت نیست**؛ فقط `MANIFEST.csv` (نام، URL، تاریخ دریافت، مجوز، checksum). |
| `data/interim/` | داده هم‌ترازشده/پاک‌سازی‌شده | در گیت نیست؛ با اسکریپت بازتولید می‌شود. |
| `data/processed/` | لایه‌های نهایی AI-ready | فقط نمونه کوچک در گیت؛ نسخه کامل → Dataset element پلتفرم / Release / Zenodo (DOI). |
| `notebooks/` | `00_main_pipeline.ipynb` (اصلی، اجرای کامل) + Notebookهای مرحله‌ای | خروجی سلول‌ها **ذخیره** شود (معیار کیفیت). Notebook نباید حاوی منطق سنگین باشد. |
| `src/data/` | دریافت، QA، یکسان‌سازی CRS، manifest | مرحله ۱–۲ گردش‌کار |
| `src/heat/` | LST، NDVI، نقاط داغ، شاخص خطای تجمیع | مرحله ۳ |
| `src/accessibility/` | گراف پیاده، زمان سفر، 2SFCA، موجودی منابع | مرحله ۵–۶ |
| `src/equity/` | تقاضا، شکاف، شاخص‌های نابرابری، مدل توضیحی | مرحله ۷–۸ |
| `src/optimization/` | Max-coverage و سناریوها | مرحله بعد از MVP |
| `outputs/` | شکل‌ها، نقشه‌ها، جدول‌ها | فقط خروجی‌های سبک و نهایی؛ نقشه‌های HTML حجیم نه. |
| `docs/` | روش، فرهنگ داده، مجوزها، محدودیت‌ها، ادبیات | `data_dictionary.md`, `methodology.md`, `limitations.md`, `data_licenses.md` |
| `reports/` | گزارش‌های هفتگی (مثل `Amir_Week1/`) | از `docs/` جدا تا مستندات علمی با گزارش‌های داخلی قاطی نشود. |
| `tests/` | تست‌های کوچک توابع `src/` | مثلاً اعتبار CRS، جمع جمعیت، نبود NaN |

## تفاوت با ساختار نمونه تکلیف
- `environment.yml` و `requirements.txt` هر دو نگه داشته شدند (توسعه محلی + پلتفرم).
- `config/` اضافه شد (برای انتقال‌پذیری).
- `reports/`، `agent.md`، `handoff.md`، `tasks.md` اضافه شد.
- ساده نگه داشتیم: PostGIS، DVC، Docker فعلاً نه.

## چه چیزی نباید وارد GitHub شود

| مورد | دلیل | جایگزین |
|---|---|---|
| تصاویر Landsat/Sentinel خام، COG حجیم | حجم (GitHub: هشدار از ۵۰MB، رد از ۱۰۰MB برای هر فایل) | دریافت با اسکریپت + manifest |
| WorldPop رستر کامل، شبکه OSM کامل | حجم | اسکریپت دریافت |
| فایل‌های `.gpkg`/`.parquet` پردازش‌شده بزرگ | حجم | Dataset element + DOI / Release |
| داده‌ای که مجوزش بازنشر را نمی‌دهد (مثلاً بخشی از لایه‌های ArcGIS شهر یا ACS با شرایط خاص — مجوز هر لایه باید چک شود) | مجوز | فقط لینک و اسکریپت |
| توکن‌ها، کلیدهای API، گذرواژه (از جمله PAT گیت‌هاب) | امنیت | متغیر محیطی؛ `.env` در `.gitignore` |
| فایل‌های موقت، کش OSMnx، `.ipynb_checkpoints`، `__pycache__` | بی‌ارزش | `.gitignore` |
| داده شخصی/خصوصی | الزام FAIR/Responsible و ممنوعیت داده خصوصی در چالش | — |

## `.gitignore` پیشنهادی (خلاصه)
```
data/raw/*
data/interim/*
data/processed/*
!data/**/.gitkeep
!data/raw/MANIFEST.csv
.env
.ipynb_checkpoints/
__pycache__/
cache/
*.tif
*.gpkg
*.parquet
```
(استثنای فایل‌های نمونه کوچک با `!` به‌صورت موردی.)
