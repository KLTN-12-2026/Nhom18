# Nhom18
Xây dựng hệ thống đặt vé xem phim CinemaGold tích hợp trợ lý ảo và tự động lập lịch chiếu - GVHD: ThS. Lưu Văn Hiền
# Movie Booking System

Do an web dat ve xem phim, gom frontend cho nguoi dung/admin va backend REST API ket noi MySQL.

## 1. Muc tieu

He thong tap trung vao 2 luong chinh:
- Nguoi dung: xem phim, xem suat chieu, chon ghe, dat ve, thanh toan, xem lich su.
- Quan tri: quan ly phim, suat chieu, rap, nguoi dung, theo doi thong ke co ban.

## 2. Cong nghe su dung

- Frontend: Next.js, React, TypeScript, Tailwind CSS
- Backend: Node.js, Express
- Database: MySQL
- Xac thuc: JWT + bcrypt

## 3. Cau truc thu muc

- frontend: giao dien nguoi dung va trang admin
- backend: API, model, controller, middleware
- database: script SQL va migration
- docs: tai lieu chinh de nop

## 4. Cai dat va chay du an

### Yeu cau

- Node.js 18.17 tro len
- MySQL 8

### Buoc 1: Tao database

Chay tu thu muc goc project:

```bash
mysql -u root -p --default-character-set=utf8mb4 -e "CREATE DATABASE movie_booking CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; USE movie_booking; SOURCE database/schema.sql; SOURCE database/seed.sql;"
```

`seed.sql` chi co rap, phong, phim, combo va qua doi diem. Khong co nguoi dung, ve hay khoa bi mat.

### Buoc 2: Cai dat backend

```bash
cd backend
npm ci
cp .env.example .env
npm run generate:jwt-secret
```

Mo `backend/.env`, dien it nhat:

- `DB_PASSWORD`: mat khau MySQL cua ban
- `JWT_SECRET`: chuoi vua sinh o lenh tren
- `ADMIN_PASSWORD`: mat khau cho tai khoan admin

Chay backend (lan dau se tu tao tai khoan admin):

```bash
npm run dev
```

### Buoc 3: Cai dat frontend

Mo terminal moi, chay tu thu muc goc project:

```bash
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

Frontend: http://localhost:3000 · Backend: http://localhost:5000

Tren Windows PowerShell, thay `cp` bang `Copy-Item`.

### Buoc 4: Tao lich chieu

Database moi chua co suat chieu. Dang nhap admin, vao **Tu dong tao lich chieu** va bat cong tac o dau trang. He thong se tao lich cho 7 ngay toi.

### Cau hinh tuy chon

| Chuc nang | Bien trong `backend/.env` | Khi bo trong |
|---|---|---|
| Thanh toan VNPay | `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET` | Chon "Thanh toan gia lap" |
| Thanh toan MoMo | `MOMO_PARTNER_CODE`, `MOMO_ACCESS_KEY`, `MOMO_SECRET_KEY` | Chon "Thanh toan gia lap" |
| QR tren dien thoai, IPN | `PUBLIC_BASE_URL` | Chi thanh toan duoc tren cung may |
| Gui email | `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM` | Khong gui duoc email ve va OTP |
| Chatbot AI | `GEMINI_API_KEY` | Chatbot chay che do co ban |
| Dang nhap Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Chi dang nhap bang email |

## 5. Tai khoan mac dinh

- Admin: email `ADMIN_EMAIL` va mat khau `ADMIN_PASSWORD` trong `backend/.env`.
- Doi mat khau nay truoc khi dua web len Internet.

## 6. Chuc nang chinh

### Nguoi dung

- Dang ky, dang nhap
- Xem danh sach phim va chi tiet phim
- Xem suat chieu theo rap/ngay
- Chon ghe va dat ve
- Thanh toan (mo phong/sandbox tuy cau hinh)
- Xem lich su dat ve

### Quan tri

- Quan ly phim
- Quan ly suat chieu
- Quan ly rap/phong
- Quan ly nguoi dung
- Dashboard thong ke co ban

## 7. API co ban

- POST /api/auth/register
- POST /api/auth/login
- GET /api/movies
- GET /api/movies/:id
- GET /api/showtimes
- POST /api/tickets/book
- GET /api/tickets/my-tickets
- GET /api/admin/dashboard

## 8. Tai lieu

**Diem vao duy nhat:** [`TAI-LIEU-TONG-HOP.md`](TAI-LIEU-TONG-HOP.md) — de tai, thong ke quy mo,
chuc nang 21 PB, quy tac nghiep vu, van de dang ton tai, ke hoach cai thien, tien do ban giao.

**So lieu he thong do thuc te:** [`TAI-LIEU-HE-THONG.md`](TAI-LIEU-HE-THONG.md) — cau truc ma nguon,
CSDL tung bang, du lieu ban ve, thuat toan sinh lich chieu, danh muc 172 API, tinh nang moi F2-F4.

| Thu muc | Dung khi nao |
|---|---|
| [`tai-lieu/luu-tru/tham-khao-chi-tiet/`](tai-lieu/luu-tru/tham-khao-chi-tiet/) | Ban chi tiet: ho so de tai, Scrum, tai lieu bao ve, huong dan |
| [`tai-lieu/luu-tru/loi-thoi/`](tai-lieu/luu-tru/loi-thoi/) | Ban cu, chi de doi chieu — **khong dung de nop** |

Ban Word nop cho truong van o `docs/*.docx`; ca kiem thu o `docs/*.csv`.

## 9. Ghi chu

Cac file changelog/bao cao trung lap da duoc chuyen vao thu muc .archive de repo gon hon khi review, khong anh huong den luong chay chinh cua he thong.
