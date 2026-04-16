# Portfolio — Private Projects

本 repository 收錄了我實作過但因授權或機構規定**無法公開程式碼**的專案。  
每個子資料夾包含該專案的完整技術說明文件。

---

## 專案總覽

| 專案 | 類型 | 主要技術 | 年份 |
|------|------|----------|------|
| [選課系統](#-選課系統) | Full-Stack Web | Spring Boot · Vue 3 · PostgreSQL · Redis | 2024 |
| [心臟超音波逆流檢測平台](#-心臟超音波逆流檢測平台) | AI + Web | YOLOv5 · Roboflow · PHP · Bootstrap | 2023 |

---

## 選課系統

> 文件：[course-system/README.md](./course-system/README.md)

大學選課系統，採前後端分離架構，支援學生加退選、教師管理課程、管理員後台等角色權限。

### 技術棧

| 層級 | 技術 |
|------|------|
| 後端 | Spring Boot 3 · Spring Security · JWT · Flyway |
| 資料庫 | PostgreSQL 16 · Redis 7（快取） |
| 前端 | Vue 3 · Pinia · Vue Router · Tailwind CSS · Vite |
| 文件 | Swagger UI（SpringDoc OpenAPI） |

### 主要功能

- JWT 雙 Token 機制（Access Token + Refresh Token）
- 角色權限控制：管理員 / 教師 / 學生
- 選課衝堂檢查與名額限制
- Redis 快取熱門課程資料
- Flyway 資料庫版本管理
- Docker Compose 一鍵啟動環境

### 截圖

<!-- 將截圖放至 images/course-system/ 後取消註解 -->
<!-- ![登入頁面](./images/course-system/login.png) -->
<!-- ![選課頁面](./images/course-system/course-list.png) -->

---

## 心臟超音波逆流檢測平台

> 文件：[yolov5_heart_platform/README.md](./yolov5_heart_platform/README.md)

淡江大學資訊工程學系 2023 年專題作品。使用者上傳心臟超音波圖片，AI 模型自動判斷是否存在瓣膜逆流，支援三種心臟切面、四種逆流類型。

### 技術棧

| 層級 | 技術 |
|------|------|
| AI 模型 | YOLOv5（Roboflow 訓練與推論 API） |
| 後端 | PHP |
| 前端 | HTML5 · CSS3 · JavaScript · jQuery · Bootstrap · Tailwind CSS |

### 主要功能

- 支援本機上傳與圖片 URL 兩種輸入方式
- 即時回傳標註圖或 JSON 格式的偵測結果
- 涵蓋三種切面：Apical 4-chamber、PLAX、PSAX
- 可偵測：二尖瓣、三尖瓣、主動脈瓣、肺動脈瓣逆流

### 截圖

<!-- 將截圖放至 images/yolov5_heart_platform/ 後取消註解 -->
<!-- ![首頁](./images/yolov5_heart_platform/index.png) -->
<!-- ![偵測結果](./images/yolov5_heart_platform/result.png) -->

---

> 如需進一步了解任一專案的技術細節，歡迎透過 [sherryho0204@gmail.com](mailto:sherryho0204@gmail.com) 聯繫。
