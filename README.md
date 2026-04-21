# Portfolio — Private Projects

本 repository 收錄了我實作過但因授權或機構規定**無法公開程式碼**的專案。  
每個子資料夾包含該專案的完整技術說明文件。

---

## 專案總覽

| 專案 | 類型 | 主要技術 | 年份 |
|------|------|----------|------|
| [選課系統](#-選課系統) | Full-Stack Web | Spring Boot · Vue 3 · PostgreSQL · Redis | 2024 |
| [心臟超音波逆流檢測平台](#-心臟超音波逆流檢測平台) | AI + Web | YOLOv5 · Roboflow · PHP · Bootstrap | 2023 |
| [wiki-word2vec-trainer](#-wiki-word2vec-trainer) | NLP / ML | Word2Vec · CKIP · Wikipedia 中文語料 | 2026 |
| [char-embedding-similarity](#-char-embedding-similarity) | NLP / ML | Word2Vec · PyTorch Geometric · CKIP | 2026 |
| [sentence-transformer-similarity](#-sentence-transformer-similarity) | NLP / ML | Sentence-Transformers · Cosine Similarity | 2026 |
| [LexAI](#-lexai) | AI + Full-Stack Web | Spring Boot · Vue 3 · FastAPI · Sentence-Transformers · Faiss | 2026 |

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

![image](https://github.com/xuanxxx2002/Private-Project/blob/main/yolov5_heart_platform/h1_1.png)

---

## wiki-word2vec-trainer

> 文件：[wiki-word2vec-trainer/README.md](./wiki-word2vec-trainer/README.md)

使用 **Wikipedia 中文語料**訓練詞級與字級 Word2Vec 嵌入向量，輸出 JSON 查表供下游 NLP 任務使用（如 char-embedding-similarity）。

### 技術棧

| 層級 | 技術 |
|------|------|
| 模型訓練 | Word2Vec（Gensim）· Skip-gram / CBOW |
| 中文斷詞 | CKIP Transformers |
| 語料來源 | Wikipedia 中文 JSONL |
| 輸出格式 | JSON 查表（word2idx / idx2embed） |

### 主要功能

- 同時訓練**詞級**與**字元級**兩種 Word2Vec 模型
- CKIP Transformers 中文斷詞（支援 GPU 加速）
- 統一的 `config.yaml` 控制所有參數（embedding 維度、min_count、Skip-gram/CBOW 切換）
- 輸出 JSON 查表可直接銜接 char-embedding-similarity 使用

---

## char-embedding-similarity

> 文件：[char-embedding-similarity/README.md](./char-embedding-similarity/README.md)

使用字元級與詞級嵌入向量將中文句子轉換為語意向量，計算句間 Cosine Similarity，並以 PyTorch Geometric 建立同質圖進行視覺化。

### 技術棧

| 層級 | 技術 |
|------|------|
| Embedding | Word2Vec 查表（字元級 / 詞級） |
| 中文斷詞 | CKIP Transformers（詞級用） |
| 圖神經網路 | PyTorch Geometric |
| 視覺化 | NetworkX · Matplotlib |

### 主要功能

- **字元級 Cosine Similarity** — 逐字元查表，計算句子相似度矩陣
- **詞級 vs 字元級對比** — 兩種方法並排比較（搭配 wiki-word2vec-trainer）
- **同質圖建構** — 以句向量為節點特徵，建立全連結圖並輸出 `sentence_graph.png`
- 首次執行自動從 Google Drive 下載 embedding 檔

---

## sentence-transformer-similarity

> 文件：[sentence-transformer-similarity/README.md](./sentence-transformer-similarity/README.md)

使用預訓練 **Sentence-Transformers** 模型將英文句子編碼為語意向量，以 Cosine Similarity 計算句子間相似度，支援多模型切換。

### 技術棧

| 層級 | 技術 |
|------|------|
| 模型 | Sentence-Transformers（HuggingFace） |
| 相似度計算 | L2 Normalization · Cosine Similarity |
| 設定管理 | YAML config |

### 主要功能

- 支援多種預訓練模型（`all-MiniLM-L6-v2`、`all-mpnet-base-v2`、多語言版等）
- 輸出 Cosine Similarity 矩陣，直觀呈現語意距離
- 統一 `config.yaml` 設定，新增句子或換模型無需改程式碼
- 首次執行自動下載預訓練模型

---

## LexAI

> 文件：[LexAI/README.md](./LexAI/README.md)

繁體中文合約智慧分析平台。使用者上傳合約 PDF，AI 自動偵測風險條款、對照法條（民法、勞基法等 2017 條），生成高 / 中 / 低風險報告，並支援自然語言法律問答。

### 技術棧

| 層級 | 技術 |
|------|------|
| 主後端 | Spring Boot 4 · Spring Security · JWT · PostgreSQL 16 · Redis 7 |
| AI 服務 | Python FastAPI · pdfplumber · Sentence-Transformers · Faiss · scikit-learn |
| 前端 | Vue 3 · Pinia · Vue Router · Tailwind CSS · Vite |
| 部署 | Docker Compose |
| 文件 | Swagger UI（SpringDoc OpenAPI） |

### 主要功能

- PDF 上傳與條款切分（依條文格式自動解析）
- 風險條款偵測（單方終止權、免責條款、過高違約金等），分高 / 中 / 低三級
- 全國法規資料庫爬蟲，涵蓋民法、勞基法、消保法等 6 部法律共 2017 條
- Sentence-Transformers + Faiss 語意搜尋，自然語言查詢最相關法條
- 合約問答：針對已上傳合約提問，自動比對最相關條款與法條
- JWT 雙 Token 認證與角色權限控制

---

> 如需進一步了解任一專案的技術細節，歡迎透過 [sherryho0204@gmail.com](mailto:sherryho0204@gmail.com) 聯繫。
