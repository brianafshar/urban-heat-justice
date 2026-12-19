# گزارش بررسی پلتفرم I-GUIDE

**تاریخ:** ۱۹ دسامبر ۲۰۲۶

## محدودیت این بررسی
**به خود JupyterHub و حساب کاربری پلتفرم دسترسی نداشتم** (نیازمند ورود با CILogon و حساب «Trusted»). صفحه اصلی https://platform.i-guide.io/ هم به‌صورت متن قابل خواندن برنگشت (فقط متادیتا). بنابراین هرچه در جدول «قطعی» آمده از اسناد رسمی منتشرشده است، و هرچه «نامشخص» است اندازه‌گیری یا مشاهده نشده. حدس نزده‌ام.

## جدول وضعیت

| پرسش | وضعیت | یافته | منبع |
|---|---|---|---|
| Jupyter Notebook در دسترس است؟ | ✅ قطعی | بله؛ پلتفرم JupyterHub دارد و Notebook ثبت‌شده را اجرا می‌کند. | [FAQ](https://i-guide.io/spatial-ai-challenge-2027/spatial-ai-challenge-2027-faq/)، [Release Notes](https://i-guide.io/i-guide-platform-release-notes/) |
| محیط ارزیابی | ✅ قطعی | Jupyter پلتفرم، پیش‌فرض CPU، kernel توصیه‌شده `geoai` | FAQ |
| نسخه Python | ❓ نامشخص | در منابع نیامده؛ باید از `geoai` kernel یا help@i-guide.io پرسید. | — |
| نصب کتابخانه | ✅ قطعی (جزئی) | `%pip install` با نسخه pin‌شده مجاز است؛ برای محیط متفاوت، Custom Kernel (مهلت ۱ مارس ۲۰۲۷). | FAQ |
| لیست بسته‌های kernel `geoai` | ❓ نامشخص | مستندات kernelها در https://github.com/I-GUIDE/KernelDocumentation معرفی شده؛ در این بررسی باز نشد. | [Release Notes v0.2.1](https://i-guide.io/i-guide-platform-release-notes/) |
| اینترنت خروجی / دریافت داده خارجی | ❓ نامشخص | هیچ سندی نیافتم. **ریسک بالا** چون طرح ما به Landsat، OSM، ACS، WorldPop وابسته است. | — |
| محل ذخیره داده و خروجی | ✅ جزئی | پلتفرم می‌تواند Datasetها را میزبانی کند (MinIO، محدودیت نوع/اندازه دارد) یا Dataset خارجی را ثبت کند؛ ذخیره‌سازی workspace کاربر در Jupyter مستند نشده. | Release Notes v0.6.3 |
| سقف حجم Dataset میزبانی‌شده | ❓ نامشخص | «محدودیت نوع و اندازه اعمال می‌شود» ولی عدد داده نشده. FAQ هم می‌گوید داده بزرگ را زود هماهنگ کنید. | Release Notes، FAQ |
| GPU | ✅ شرطی | فقط از طریق NSF ACCESS و فقط برای وابسته به مؤسسه آمریکایی؛ نوع/حافظه GPU در دسترس عمومی ذکر نشده. | [صفحه چالش](https://i-guide.io/spatial-ai-challenge-2027/) |
| سقف RAM / CPU / زمان اجرا | ❓ نامشخص | هیچ عددی منتشر نشده. | — |
| اجرای طولانی / داده حجیم | ❓ نامشخص | فقط توصیه هماهنگی زودهنگام. | FAQ |
| زیرساخت | ✅ | Kubernetes روی Jetstream2؛ ورود با CILogon (اعتبار مؤسسه). | [Release Notes v0.1](https://github.com/I-GUIDE/CI_Platform/wiki/Release-Notes-%E2%80%90-Jun-2023)، v0.3.0 |
| دسترسی به JupyterHub | ✅ | فقط کاربران **Trusted**؛ ایمیل مؤسسه آموزشی (.edu/.gov) خودکار Trusted می‌شود؛ MFA/2FA برای وضعیت Trusted در v0.11 الزام شده است. | Release Notes v0.3.0، v0.4.2، v0.11 |
| HPC اضافی | ✅ (beta) | دسترسی به Anvil و TAMU ACES Open OnDemand برای کاربرانی که با ACCESS-CI ثبت‌نام کرده‌اند و تخصیص دارند. | Release Notes v0.6.3 |
| ثبت Notebook | ✅ | با لینک مستقیم GitHub (پشتیبانی از چند Notebook در یک مخزن، مسیر نسبی)؛ لینک باید موجود و **عمومی** باشد وگرنه ثبت شکست می‌خورد. | Release Notes v0.5.1، v0.7.9 |
| DOI | ✅ | برای Datasetهای عمومی قابل درخواست است. | Release Notes v0.8.6 |

## نکات مهم برای طراحی
1. **CPU-first** و بدون وابستگی به GPU.
2. **عدم قطعیت اینترنت** = مهم‌ترین ریسک. راهکار پیشنهادی: دریافت و پردازش سنگین بیرون از Notebook؛ داده «AI-ready» نهایی روی پلتفرم (Dataset element) یا GitHub Release/Zenodo؛ Notebook فقط آن را بخواند. بخش دریافت زنده را اختیاری و با try/except نگه داریم.
3. **حساب کاربری:** پیش از هر چیز مشخص شود که اعضای تیم می‌توانند ثبت‌نام کنند و Trusted شوند (ایمیل دانشگاهی، MFA). Release Notes v0.11 می‌گوید ثبت‌نام جدید از «کشورهای مورد نگرانی» طبق فهرست وزارت خارجه آمریکا محدود شده است. من نمی‌دانم این برای وضعیت اعضای ما اعمال می‌شود یا نه؛ **باید فوراً از help@i-guide.io پرسیده شود.**
4. Notebook باید روی `geoai` kernel بدون تغییر اجرا شود یا Custom Kernel تا ۱ مارس درخواست شود.

## سؤال‌ها برای برگزارکننده (help@i-guide.io / spatial-ai-challenge@i-guide.io)
1. نسخه Python و فهرست بسته‌های kernel `geoai`؟ آیا geopandas، rasterio، osmnx، networkx، shap، xgboost، ortools/pulp، leafmap/folium نصب‌اند؟
2. سقف RAM، CPU، زمان اجرای یک session و فضای دیسک؟
3. آیا از Notebook اینترنت خروجی (HTTPS) آزاد است؟ آیا Overpass/OSM، Google Earth Engine، Planetary Computer/STAC، Census API، ArcGIS REST قابل دسترس‌اند؟
4. سقف اندازه و نوع فایل برای Dataset میزبانی‌شده؟ (مثلاً چند ده GB؟ GeoTIFF/GeoPackage/Parquet؟)
5. آیا برای افرادی که وابسته به مؤسسه آمریکایی نیستند یا در کشورهای محدودشده‌اند، ثبت‌نام و اجرای Notebook ممکن است؟ (شرایط دقیق)
6. آیا برای Runnability check زمان اجرای حداکثر مشخص است؟
7. چگونه مسیر خروجی (outputs) و فایل‌های موقت باید مدیریت شود (persist بودن بین sessionها)؟
