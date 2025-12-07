# سیستم ساخت مدل سه‌بعدی از تصاویر

این پروژه یک سیستم کامل برای ساخت مدل‌های سه‌بعدی از تصاویر با استفاده از COLMAP و OpenMVS است.

## ساختار پروژه

```
.
├── backend/          # بک‌اند FastAPI
│   ├── main.py      # API endpoints
│   ├── worker.py    # Celery worker
│   ├── pipeline.py  # Pipeline پردازش 3D
│   └── Dockerfile   # Docker image با COLMAP + OpenMVS
├── frontend/        # فرانت‌اند Next.js
│   └── app/         # صفحات React
└── README.md
```

## ویژگی‌ها

- ✅ آپلود چندین تصویر
- ✅ پردازش ناهمزمان با Celery
- ✅ Pipeline کامل COLMAP → OpenMVS → GLB
- ✅ نمایش مدل سه‌بعدی با Three.js
- ✅ رابط کاربری مدرن و زیبا

## پیش‌نیازها

- Docker و Docker Compose
- Node.js 18+ (برای فرانت‌اند)
- Python 3.9+ (برای توسعه محلی)

## نصب و راه‌اندازی

### 1. راه‌اندازی بک‌اند با Docker

```bash
cd backend
docker-compose up --build
```

این دستور:
- Redis را برای Celery راه‌اندازی می‌کند
- بک‌اند FastAPI را روی پورت 8000 اجرا می‌کند
- Worker Celery را برای پردازش jobs راه‌اندازی می‌کند

**نکته مهم**: اولین build ممکن است 30-60 دقیقه طول بکشد (کامپایل COLMAP و OpenMVS).

**اگر در build Docker مشکل دارید:**
- فایل `backend/DOCKER_TROUBLESHOOTING.md` را مطالعه کنید
- از `docker-compose build --no-cache` استفاده کنید
- یا از `backend/build.sh` برای build استفاده کنید
- **یا از نسخه بدون OpenMVS استفاده کنید** (سریع‌تر و مطمئن‌تر):
  ```bash
  docker-compose -f docker-compose.without-openmvs.yml build
  docker-compose -f docker-compose.without-openmvs.yml up
  ```
  برای جزئیات بیشتر، `backend/BUILD_OPTIONS.md` را مطالعه کنید.

### 2. راه‌اندازی فرانت‌اند

```bash
cd frontend
npm install
npm run dev
```

فرانت‌اند روی `http://localhost:3000` اجرا می‌شود.

## استفاده

1. به `http://localhost:3000` بروید
2. چندین تصویر از یک شیء را آپلود کنید
3. منتظر بمانید تا پردازش کامل شود (چند دقیقه)
4. مدل سه‌بعدی را مشاهده کنید

## API Endpoints

### POST /upload
آپلود تصاویر و شروع job

**Request:**
```bash
curl -X POST "http://localhost:8000/upload" \
  -F "files=@image1.jpg" \
  -F "files=@image2.jpg"
```

**Response:**
```json
{
  "jobId": "uuid-here"
}
```

### GET /status/{jobId}
بررسی وضعیت job

**Response:**
```json
{
  "status": "processing",
  "modelUrl": "/model/{jobId}" // فقط وقتی status="done"
}
```

### GET /model/{jobId}
دانلود فایل GLB

## Pipeline پردازش

1. **COLMAP Feature Extraction**: استخراج ویژگی‌های تصاویر
2. **COLMAP Matching**: تطبیق ویژگی‌ها بین تصاویر
3. **COLMAP Mapper**: ساخت مدل sparse
4. **Export to OpenMVS**: تبدیل به فرمت OpenMVS
5. **DensifyPointCloud**: ساخت ابر نقطه متراکم
6. **ReconstructMesh**: ساخت mesh
7. **Convert to GLB**: تبدیل به فرمت GLB با trimesh

## تنظیمات محیط

### Backend

متغیرهای محیطی در `docker-compose.yml`:

```yaml
environment:
  - CELERY_BROKER_URL=redis://redis:6379/0
  - CELERY_RESULT_BACKEND=redis://redis:6379/0
```

### Frontend

ایجاد فایل `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## توسعه محلی (بدون Docker)

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# راه‌اندازی Redis
redis-server

# راه‌اندازی FastAPI
uvicorn main:app --reload

# در ترمینال دیگر: راه‌اندازی Worker
celery -A backend.worker.celery_app worker --loglevel=info
```

**نکته**: برای استفاده از COLMAP و OpenMVS بدون Docker، باید آنها را به صورت محلی نصب کنید.

## عیب‌یابی

### مشکل: Worker jobs اجرا نمی‌شوند

- بررسی کنید Redis در حال اجرا است
- لاگ‌های worker را بررسی کنید: `docker-compose logs worker`

### مشکل: مدل ساخته نمی‌شود

- بررسی کنید COLMAP و OpenMVS در Docker درست نصب شده‌اند
- لاگ‌های pipeline را بررسی کنید
- مطمئن شوید تصاویر کافی و با کیفیت مناسب آپلود شده‌اند (حداقل 10-20 تصویر)

### مشکل: Frontend به Backend متصل نمی‌شود

- بررسی کنید `NEXT_PUBLIC_API_URL` درست تنظیم شده
- CORS را در `backend/main.py` بررسی کنید

## نکات مهم

1. **کیفیت تصاویر**: برای نتایج بهتر:
   - حداقل 10-20 تصویر از زوایای مختلف
   - تصاویر با وضوح بالا
   - نور مناسب
   - همپوشانی کافی بین تصاویر

2. **زمان پردازش**: 
   - بسته به تعداد و کیفیت تصاویر، 5-30 دقیقه ممکن است طول بکشد

3. **فضای دیسک**:
   - هر job ممکن است چند گیگابایت فضا نیاز داشته باشد

## ساختار دایرکتوری‌ها

```
backend/
├── uploads/          # تصاویر آپلود شده (هر job یک پوشه)
├── models/           # فایل‌های GLB نهایی
└── colmap_workspace/ # فایل‌های موقت COLMAP/OpenMVS
```

## بهبودهای آینده

- [ ] پشتیبانی از فرمت‌های بیشتر (PLY, STL)
- [ ] بهینه‌سازی pipeline برای سرعت بیشتر
- [ ] پشتیبانی از چندین worker برای پردازش موازی
- [ ] ذخیره‌سازی در cloud storage (S3, etc.)
- [ ] Authentication و User management
- [ ] Dashboard برای مدیریت jobs

## مجوز

این پروژه برای استفاده آموزشی و تجاری آزاد است.

## پشتیبانی

برای مشکلات و سوالات، issue ایجاد کنید.

