# PetCare

Hệ thống quản lý và chăm sóc thú cưng, hỗ trợ người nuôi theo dõi thông tin, sức khỏe và lịch chăm sóc thú cưng.

## Công nghệ sử dụng

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend
- Java 24
- Spring Boot 4
- Spring Data JPA
- Spring Web

### Database
- PostgreSQL 19

## Cấu trúc dự án

```text
petcare/
├── frontend/       # Next.js application
├── backend/        # Spring Boot application
├── .gitignore
└── README.md
```

## Yêu cầu môi trường

- Node.js và npm
- Java JDK 24
- PostgreSQL 19

## Cài đặt và chạy dự án

### 1. Clone repository

```bash
git clone https://github.com/zhuwn2411/petcare.git
cd petcare
```

### 2. Chạy Backend

Tạo database PostgreSQL tên `petcare`.

Sao chép file cấu hình mẫu:

```text
backend/src/main/resources/application.example.yaml
```

thành:

```text
backend/src/main/resources/application.yaml
```

Cập nhật mật khẩu PostgreSQL trong file `application.yaml`.

Chạy Backend:

```bash
cd backend
.\mvnw.cmd spring-boot:run
```

Backend chạy tại:

`http://localhost:8080`

Kiểm tra API:

`http://localhost:8080/api/health`

### 3. Chạy Frontend

Mở terminal mới:

```bash
cd frontend
npm install
npm run dev
```

Frontend chạy tại:

`http://localhost:3000`

## Trạng thái hiện tại

- [x] Khởi tạo dự án Frontend Next.js.
- [x] Khởi tạo dự án Backend Spring Boot.
- [x] Kết nối PostgreSQL.
- [x] Xây dựng API kiểm tra trạng thái Backend.
- [ ] Phát triển các chức năng quản lý thú cưng.