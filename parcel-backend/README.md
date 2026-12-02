# Parcel — Backend (FastAPI + aiogram + SMS)

## Render'ga joylash

### A) Mavjud servisni yangilash (postmen-z0dv.onrender.com)
1. Bu fayllarni GitHub repo'ga qo'ying (`app/` papkasi + `requirements.txt` repo ildizida).
2. Render → servis → **Settings**:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
   - Health Check Path: `/healthz`
3. **Environment** ga qo'shing/tekshiring:

| O'zgaruvchi | Qiymat |
|---|---|
| `FRONTEND_URL` | **Netlify manzilingiz** (`https://....netlify.app`), `localhost` emas — aks holda sayt serverga ulana olmaydi (CORS) |
| `ESKIZ_EMAIL`, `ESKIZ_PASSWORD` | eskiz.uz hisobi (SMS uchun) |
| `SMS_DEFAULT_PHONES` | ixtiyoriy: `+998901234567,+998931112233` |
| `SECRET_KEY` | **hozirgisini o'zgartirmang** (o'zgarsa hamma foydalanuvchi tizimdan chiqib ketadi) |
| `DATABASE_URL`, `BOT_TOKEN`, `ADMIN_GROUP_ID`, `COURIER_GROUP_ID` | avvalgidek |

4. **Manual Deploy → Deploy latest commit**. Ishga tushganda jadvallar va yangi ustun avtomatik qo'shiladi, mavjud ma'lumot saqlanadi.

### B) Yangi servis
Render → New → **Blueprint** → repo'ni tanlang (`render.yaml` tayyor). So'ralgan o'zgaruvchilarni kiriting.

## Nima o'zgardi
- **Bot webhook rejimida** ishlaydi (Render o'zi bergan `RENDER_EXTERNAL_URL` orqali). Bepul tarifda server 15 daqiqa jim tursa uxlaydi, polling bot esa shunda o'chib qolardi; webhook bilan Telegram xabari serverni uyg'otadi. Lokalda `USE_POLLING=1`.
- **SMS**: har bir holat o'zgarishida (kuryer tayinlandi, yo'lda, yetkazildi …) SMS ketadi — qabul qiluvchiga, buyurtma egasiga va uning **SMS guruhiga**. Endpointlar: `/api/sms/group`, `/api/sms/test`, `/api/sms/log`.
- Parollar endi tasodifiy tuz bilan saqlanadi; eski parollar birinchi kirishda avtomatik yangilanadi (hech kim parolini yo'qotmaydi).
- `/healthz`, bir nechta frontend domeni (`FRONTEND_URL=a,b`), kunlik SMS limiti (`SMS_DAILY_LIMIT`) qo'shildi.

## Eskiz.uz
Hisob oching va balansni to'ldiring. Eskiz odatda SMS matn shablonini oldindan tasdiqlashni talab qiladi — kabinetda
`Parcel: {raqam} - {holat}.` ko'rinishidagi matnni tasdiqlatib qo'ying, aks holda SMS yetmasligi mumkin.
SMS ketmasa, saytdagi **SMS guruh → Yuborilgan SMS lar** bo'limida sababi ko'rinadi (`failed`).

## Lokal
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # to'ldiring
uvicorn app.main:app --reload
```
