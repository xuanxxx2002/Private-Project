# OO大學 選課系統

OO大學選課系統，前後端分離架構。

- **後端**：Spring Boot 3 + PostgreSQL + Redis + JWT
- **前端**：Vue 3 + Vite + Tailwind CSS

---

## 專案結構

```
tku-course-system/
├── backend/          # Spring Boot API 後端
├── frontend/         # Vue 3 前端
└── start.bat         # Windows 一鍵啟動腳本
```

---

## 環境需求

| 工具 | 最低版本 |
|------|----------|
| Docker Desktop | 4.x |
| Java | 17 |
| Maven | 3.8+ |
| Node.js | 18+ |

---

## 快速啟動（Windows）

```bat
start.bat
```

腳本會依序：
1. 啟動 Docker（PostgreSQL + Redis）
2. 編譯並執行後端
3. 啟動前端開發伺服器
4. 自動開啟瀏覽器

| 服務 | 網址 |
|------|------|
| 前端 | http://localhost:5173 |
| 後端 API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |

---

## 手動啟動

### 1. 啟動資料庫

```bash
cd backend
docker compose up -d postgres redis
```

### 2. 啟動後端

```bash
cd backend
mvn package -DskipTests
java -jar target/course-system-0.0.1-SNAPSHOT.jar
```

### 3. 啟動前端

```bash
cd frontend
npm install
npm run dev
```

---

## 測試帳號

| 角色 | 帳號 | 密碼 |
|------|------|------|
| 管理員 | `admin` | `admin` |
| 教師 | `T001` ~ `T006` | `test` |
| 學生 | `409411518` | `test` |
| 學生 | `411234001` ~ `411234010` | `test` |

---

## 技術架構

### 後端 (`backend/`)

| 類別 | 技術 |
|------|------|
| 框架 | Spring Boot 3.3 |
| 資料庫 | PostgreSQL 16 |
| 快取 | Redis 7 |
| ORM | Spring Data JPA + Hibernate |
| Migration | Flyway |
| 認證 | JWT（Access Token + Refresh Token） |
| 安全 | Spring Security |
| API 文件 | SpringDoc OpenAPI（Swagger UI） |

### 前端 (`frontend/`)

| 類別 | 技術 |
|------|------|
| 框架 | Vue 3（Composition API） |
| 建置工具 | Vite 5 |
| 樣式 | Tailwind CSS 3 |
| 狀態管理 | Pinia |
| 路由 | Vue Router 4 |
| HTTP 客戶端 | Axios |

---

## API 端點

完整文件請見 Swagger UI：`http://localhost:8080/swagger-ui.html`

| 方法 | 路徑 | 說明 |
|------|------|------|
| POST | `/api/auth/login` | 登入，取得 JWT |
| POST | `/api/auth/refresh` | 更新 Access Token |
| GET | `/api/courses` | 取得課程列表 |
| POST | `/api/enrollments` | 加選課程 |
| DELETE | `/api/enrollments/{id}` | 退選課程 |
| GET | `/api/enrollments/my` | 查詢我的修課記錄 |

---

## 資料庫設計

```
users          — 使用者（學生 / 教師 / 管理員）
departments    — 學系
courses        — 課程
course_slots   — 課程時間（一門課可有多個時段）
enrollments    — 選課記錄
announcements  — 公告
```

資料庫版本由 Flyway 管理，Migration 腳本位於 `backend/src/main/resources/db/migration/`。

---

## 環境變數

後端支援以下環境變數覆寫預設值：

| 變數 | 預設值 | 說明 |
|------|--------|------|
| `DB_HOST` | `localhost` | 資料庫主機 |
| `DB_PORT` | `5432` | 資料庫 Port |
| `DB_NAME` | `course_system` | 資料庫名稱 |
| `DB_USERNAME` | `postgres` | 資料庫帳號 |
| `DB_PASSWORD` | `postgres` | 資料庫密碼 |
| `REDIS_HOST` | `localhost` | Redis 主機 |
| `JWT_SECRET` | （內建預設值） | JWT 簽署金鑰（正式環境請務必更換） |
