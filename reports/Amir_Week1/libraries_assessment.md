# بررسی کتابخانه‌های پایتون

**محدودیت:** فهرست بسته‌های kernel `geoai` در I-GUIDE را نتوانستم ببینم؛ بنابراین ستون «ریسک روی پلتفرم» **ارزیابی فنی عمومی** است نه تأیید پلتفرم. برای هر کتابخانه باید در `geoai` kernel `import` تست شود. منابع قطعی پلتفرم: نصب با `%pip install` (نسخه pin) یا Custom Kernel تا ۱ مارس ۲۰۲۷ ([FAQ](https://i-guide.io/spatial-ai-challenge-2027/spatial-ai-challenge-2027-faq/)).

| کتابخانه | کاربرد در پروژه | ضرورت برای MVP | ریسک نصب/اجرا | جایگزین |
|---|---|---|---|---|
| **GeoPandas** | بردار: مرزها، پارک‌ها، مراکز خنک‌کننده، join مکانی | **ضروری** | کم–متوسط (وابسته به GDAL/pyogrio/Shapely؛ معمولاً در kernelهای geo هست) | — |
| **Shapely** | هندسه، buffer، intersect | **ضروری** | کم (با GeoPandas می‌آید) | — |
| **pandas / NumPy** | جدول و محاسبه عددی | **ضروری** | بسیار کم | — |
| **Rasterio** | خواندن/نوشتن GeoTIFF، zonal، resample | **ضروری** | متوسط (GDAL) | GDAL خام؛ `rioxarray` |
| **rioxarray (+xarray)** | رستر چندباندی/سری زمانی، reprojection | **توصیه‌شده** | متوسط | فقط rasterio |
| **OSMnx** | گراف پیاده از OSM، زمان سفر | **ضروری** (دسترسی پیاده) | **متوسط–بالا:** دریافت آنلاین Overpass نیازمند اینترنت خروجی (نامشخص)؛ حجم کش | ذخیره گراف قبلاً ساخته‌شده (GraphML/GPKG) و فقط بارگذاری در Notebook؛ `pyrosm` با فایل PBF |
| **NetworkX** | کوتاه‌ترین مسیر، ایزوکرون | **ضروری** | کم | `igraph`/`pandana` برای سرعت |
| **scikit-learn** | RF، split، متریک | **ضروری** (مدل توضیحی ساده) | بسیار کم | — |
| **XGBoost** | مدل تقویتی | اختیاری | کم–متوسط (حجم) | `HistGradientBoosting` در sklearn |
| **SHAP** | تفسیر مدل | اختیاری برای MVP، مهم برای روایت | **متوسط** (وابسته numba/llvmlite؛ سازگاری با نسخه NumPy/Python) | `permutation_importance` + PDP در sklearn |
| **PySAL (esda, libpysal)** | Getis-Ord Gi*، Moran | **توصیه‌شده** برای نقاط داغ | کم–متوسط | محاسبه دستی با numpy |
| **OR-Tools** | بهینه‌سازی مکان (max-coverage) | اختیاری (مرحله بعد) | متوسط (چرخ‌های بزرگ) | **PuLP** سبک‌تر (با CBC) |
| **PuLP** | MILP ساده | اختیاری؛ **پیشنهاد برای MVP** | کم | OR-Tools |
| **Folium** | نقشه تعاملی HTML | اختیاری | کم | — |
| **Leafmap** | نقشه تعاملی + ابزارهای geospatial | اختیاری | متوسط (وابستگی‌های زیاد) | Folium + matplotlib |
| matplotlib / contextily | شکل‌های ثابت (که در Notebook ذخیره می‌شوند) | **ضروری** | کم؛ contextily به اینترنت نیاز دارد | — |
| pyproj | CRS | **ضروری** (با geopandas) | کم | — |
| requests / pystac-client / planetary-computer | دریافت Landsat/Sentinel | فقط اسکریپت‌های دریافت (بیرون از Notebook نهایی) | وابسته به اینترنت | `earthengine-api` (نیاز حساب GEE) |

## توصیه‌ها
1. **هسته MVP:** geopandas, shapely, pandas, numpy, rasterio, networkx, osmnx (فقط بارگذاری گراف ذخیره‌شده), scikit-learn, matplotlib, pyproj, esda/libpysal.
2. **اختیاری/تأخیری:** SHAP، XGBoost، OR-Tools، Leafmap — اگر روی `geoai` kernel نبودند، با `%pip install` نسخه pin‌شده یا جایگزین سبک.
3. **اقدام این هفته:** یک Notebook تست `import` در kernel `geoai` اجرا شود و خروجی نسخه‌ها ثبت شود؛ نتیجه تعیین می‌کند آیا Custom Kernel (مهلت ۱ مارس) لازم است.
4. نسخه‌ها در `requirements.txt` **pin** شوند (الزام FAQ برای `%pip install`).
5. ریسک سازگاری numpy 2.x با numba/shap: همه را روی یک ترکیب مشخص تست کنیم.
6. از کتابخانه‌های وابسته به GPU/deep learning در نسخه اول پرهیز شود (CPU-only).
