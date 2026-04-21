# LexAI — 繁體中文合約智慧分析平台
# LexAI — Traditional Chinese Contract Intelligence Platform

> 上傳合約 PDF，AI 自動偵測風險條款、對照法條、生成風險報告，並支援自然語言問答。  
> Upload a contract PDF — AI detects risky clauses, maps relevant laws, generates risk reports, and answers your legal questions in natural language.

![License](https://img.shields.io/badge/license-MIT-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-brightgreen)
![Vue](https://img.shields.io/badge/Vue-3.x-42b883)
![Python](https://img.shields.io/badge/Python-3.11-3572A5)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed)

---

## 目錄 Table of Contents

- [專案動機 Motivation](#專案動機-motivation)
- [系統架構 Architecture](#系統架構-architecture)
- [功能總覽 Features](#功能總覽-features)
- [技術棧 Tech Stack](#技術棧-tech-stack)
- [資料來源 Data Sources](#資料來源-data-sources)
- [專案結構 Project Structure](#專案結構-project-structure)
- [快速開始 Quick Start](#快速開始-quick-start)
- [開發路線圖 Roadmap](#開發路線圖-roadmap)
- [設計決策 Design Decisions](#設計決策-design-decisions)

---

## 專案動機 Motivation

市面上的合約分析工具幾乎以英文為主（LegalForce、Ironclad），**繁體中文合約分析幾乎是空白地帶**。  
台灣常見的租賃、勞動、採購合約中，充斥著模糊責任歸屬、過度違約金、不對等義務等不利條款，一般人往往在簽署後才發現問題。

LexAI 結合 NLP、知識圖譜與全端工程，讓法律風險在簽署前就可見。

Most contract analysis tools are English-only. **Traditional Chinese contract analysis remains largely unsolved.**  
LexAI aims to fill this gap — making legal risk visible before you sign.

---

## 系統架構 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  使用者瀏覽器 Browser                     │
│               Vue 3 + Tailwind CSS (port 80)             │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTP / REST
┌───────────────────────▼─────────────────────────────────┐
│            Spring Boot 4 主後端 (port 8080)               │
│         JWT Auth · Role Control · Swagger UI             │
│              PostgreSQL · Redis Cache                    │
└──────────┬──────────────────────────────────────────────┘
           │ Internal HTTP
┌──────────▼──────────────────────────────────────────────┐
│              Python FastAPI AI 服務 (port 8000)           │
│                                                          │
│  pdfplumber (PDF解析)  CKIP (斷詞)                        │
│  Sentence-Transformers (語意向量)                         │
│  Faiss (向量搜尋)       風險偵測模型                        │
│  法條知識圖譜 (2017條)                                     │
└──────────────────────────────────────────────────────────┘
```

**資料流 Data Flow：**

```
使用者上傳合約 PDF
      ↓
pdfplumber 文字抽取
      ↓
條款切分（依第X條等格式）
      ↓
Sentence-Transformers 向量化
      ↓
風險偵測（高 / 中 / 低）→ 法條知識圖譜對照
      ↓
風險報告 JSON → Spring Boot → Vue 3 前端渲染
```

---

## 功能總覽 Features

### ✅ Phase 1 — 合約風險分析（已完成）

| 功能 | 說明 |
|---|---|
| 📄 PDF 上傳與解析 | 支援文字版 PDF，自動抽取條款 |
| ⚠️ 風險條款偵測 | 標記單方終止權、免責條款、過高違約金等 |
| ⚖️ 法條對照 | 每個風險條款對應《民法》《勞基法》等相關法條（2017條） |
| 📊 風險報告產出 | 高 / 中 / 低風險分級，逐條標色說明 |
| 🔐 JWT 認證 | 使用者註冊、登入、合約個人管理 |

### ✅ Phase 2 — 自然語言問答（已完成）

| 功能 | 說明 |
|---|---|
| 💬 法條語意搜尋 | 用自然語言搜尋最相關法條（Sentence-Transformers + Faiss） |
| 📄 合約問答 | 針對已上傳合約提問，系統找出最相關條款與法條 |

---

## 技術棧 Tech Stack

### 後端 Backend
| 技術 | 用途 |
|---|---|
| Spring Boot 4 | 主 REST API、JWT 認證、角色權限 |
| Spring Security | 使用者驗證與授權 |
| PostgreSQL 16 | 合約記錄、使用者資料、分析結果儲存 |
| Redis 7 | 快取與 Session 管理 |
| Docker Compose | 一鍵啟動完整環境 |
| Swagger UI (SpringDoc) | API 文件自動產生 |

### AI 服務 AI Service（Python FastAPI）
| 技術 | 用途 |
|---|---|
| pdfplumber | PDF 文字抽取 |
| Sentence-Transformers | 條款與問題語意 Embedding |
| Faiss | 向量相似度搜尋（法條語意搜尋） |
| scikit-learn | 條款分類、風險偵測模型 |
| BeautifulSoup4 | 全國法規資料庫爬蟲 |

### 前端 Frontend
| 技術 | 用途 |
|---|---|
| Vue 3 + Vite | SPA 前端框架 |
| Pinia | 全域狀態管理 |
| Vue Router | 頁面路由 |
| Tailwind CSS | UI 樣式 |
| Axios | HTTP 請求 |

---

## 資料來源 Data Sources

| 資料集 | 來源 | 用途 |
|---|---|---|
| 全國法規資料庫 | [law.moj.gov.tw](https://law.moj.gov.tw) | 爬取 6 部法律共 2017 條法條 |
| 民法 | B0000001 | 1232 條 |
| 勞動基準法 | N0030001 | 84 條 |
| 消費者保護法 | J0170001 | 64 條 |
| 個人資料保護法 | I0050021 | 57 條 |
| 公司法 | J0080001 | 461 條 |
| 著作權法 | J0070017 | 119 條 |

> 所有資料均為政府公開資料，不涉及個人隱私資訊。

---

## 專案結構 Project Structure

```
LexAI/
├── backend/                        # Spring Boot 主後端
│   ├── src/main/java/com/lexai/backend/
│   │   ├── auth/                   # JWT 認證、登入、註冊
│   │   ├── contract/               # 合約上傳、分析、問答 API
│   │   └── config/                 # Security、JWT、AppConfig
│   ├── src/main/resources/
│   │   └── application.properties
│   └── Dockerfile
│
├── ai-service/                     # Python FastAPI AI 服務
│   ├── app/
│   │   ├── parser/                 # PDF 解析（pdf_parser.py）
│   │   ├── classifier/             # 風險偵測（risk_detector.py、law_matcher.py）
│   │   └── nlp/                    # Embedding、Faiss 搜尋、問答（embedder.py、searcher.py、qa.py）
│   ├── data/
│   │   ├── laws.json               # 爬取的 2017 條法條
│   │   ├── law_index.faiss         # Faiss 向量索引
│   │   └── law_meta.pkl            # 法條 Metadata
│   ├── scripts/
│   │   ├── crawl_laws.py           # 爬取全國法規資料庫
│   │   └── build_index.py          # 建構 Faiss 向量索引
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/                       # Vue 3 前端
│   ├── src/
│   │   ├── views/
│   │   │   ├── LoginView.vue       # 登入頁
│   │   │   ├── RegisterView.vue    # 註冊頁
│   │   │   ├── HomeView.vue        # 合約上傳 + 列表
│   │   │   ├── ReportView.vue      # 風險報告頁
│   │   │   └── ChatView.vue        # 法律問答頁
│   │   ├── stores/auth.js          # Pinia 認證狀態
│   │   └── api.js                  # Axios 設定
│   ├── nginx.conf
│   └── Dockerfile
│
└── docker-compose.yml              # 一鍵啟動全環境
```

---

## 快速開始 Quick Start

### 環境需求 Prerequisites

- Docker & Docker Compose

### 一鍵啟動 One-Command Start

```bash
git clone https://github.com/xuanxxx2002/LexAI.git
cd LexAI
docker compose up
```

服務啟動後 / Services available at:

| 服務 | 位址 |
|---|---|
| 前端 Frontend | http://localhost |
| Spring Boot API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| AI 服務 | http://localhost:8000/docs |

### 本機開發 Local Development

**Step 1 — 啟動 PostgreSQL + Redis**
```bash
docker compose up postgres redis -d
```

**Step 2 — 啟動後端**
```bash
cd backend
./mvnw spring-boot:run
```

**Step 3 — 建立法條索引（首次執行）**
```bash
cd ai-service
pip install -r requirements.txt
python scripts/crawl_laws.py      # 爬取法條（約 2 分鐘）
python scripts/build_index.py     # 建立 Faiss 索引（約 1 分鐘）
uvicorn main:app --reload --port 8000
```

**Step 4 — 啟動前端**
```bash
cd frontend
npm install
npm run dev
```

### 環境變數 Environment Variables

```properties
# application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/lexai
spring.datasource.username=lexai_user
spring.datasource.password=lexai_pass
jwt.secret=your-secret-key-min-256-bits
jwt.expiration=3600000
storage.upload-dir=uploads/contracts
```

---

## 開發路線圖 Roadmap

### Phase 1 — 合約風險分析

- [x] Spring Boot 後端（JWT + PostgreSQL + Redis）
- [x] PDF 上傳與條款切分
- [x] 風險條款偵測（高 / 中 / 低）
- [x] 全國法規資料庫爬蟲（2017 條法條）
- [x] 法條對照查詢
- [x] Vue 3 前端：上傳頁、風險報告頁
- [x] Docker Compose 整合

### Phase 2 — 自然語言問答

- [x] Sentence-Transformers Embedding
- [x] Faiss 向量索引建立
- [x] 法條語意搜尋 API
- [x] 合約問答 API
- [x] Vue 3 聊天介面

### Phase 3 — 規劃中

- [ ] 條款改寫建議（針對高風險條款提供較對等的範本）
- [ ] 合約類型自動分類（租賃 / 勞動 / 採購 / NDA）
- [ ] 雲端部署（Railway / Render）
- [ ] 匯出 PDF 風險報告

---

## 設計決策 Design Decisions

### 為什麼用 FastAPI 而不是直接在 Spring Boot 跑 AI？

Python 的 AI / NLP 生態（Sentence-Transformers、Faiss、pdfplumber）遠比 JVM 生態成熟。將 AI 邏輯獨立成 FastAPI 微服務，讓 Spring Boot 專注在業務邏輯與認證，兩端可以獨立擴展與部署。

Why FastAPI instead of running AI inside Spring Boot?  
Python's AI/NLP ecosystem is far more mature. Separating AI logic into a FastAPI microservice lets Spring Boot focus on business logic and auth.

### 為什麼不直接套 ChatGPT API？

套 API 只是包裝，無法展示 NLP 工程能力。LexAI 的核心價值在於：
- 自己爬取的 2017 條法條知識庫
- 自己建構的 Faiss 向量索引
- 自己實作的風險偵測規則引擎
- Sentence-Transformers 語意搜尋

這些才是技術深度所在。

Why not just wrap ChatGPT API?  
Wrapping an API demonstrates no NLP engineering. LexAI's value lies in its self-crawled law database, self-built Faiss index, and custom risk detection engine.

### 為什麼選 Sentence-Transformers + Faiss？

`paraphrase-multilingual-MiniLM-L12-v2` 支援繁體中文，向量維度 384，在 CPU 上速度快且準確率高。Faiss 的 IndexFlatIP 搭配 L2 Normalize 等效於 Cosine Similarity，適合法條語意搜尋這個場景。

---

## 聯絡 Contact

- GitHub：[@xuanxxx2002](https://github.com/xuanxxx2002)
- Email：sherryho0204@gmail.com

> 本專案為個人作品集專案，程式碼持續開發中。  
> This is a portfolio project under active development.
