# Portfolio — Private Projects

本 repository 收錄了我實作過但因授權或機構規定**無法公開程式碼**的專案。  
每個子資料夾包含完整技術說明文件。

---

## AI / NLP

| 專案 | 簡介 | 主要技術 | 年份 |
|------|------|----------|------|
| [心臟超音波逆流檢測平台](./yolov5_heart_platform/README.md) | 上傳超音波圖片，AI 自動偵測瓣膜逆流（三切面、四類型） | YOLOv5 · Roboflow · PHP · Bootstrap | 2023 |
| [wiki-word2vec-trainer](./wiki-word2vec-trainer/README.md) | 以 Wikipedia 中文語料訓練詞級與字元級 Word2Vec，輸出 JSON 查表 | Word2Vec · CKIP · Gensim | 2026 |
| [char-embedding-similarity](./char-embedding-similarity/README.md) | 字元級／詞級嵌入向量計算中文句子 Cosine Similarity，並建立同質圖視覺化 | Word2Vec · PyTorch Geometric · NetworkX | 2026 |
| [sentence-transformer-similarity](./sentence-transformer-similarity/README.md) | 預訓練 Sentence-Transformers 計算英文句子語意相似度，支援多模型切換 | Sentence-Transformers · Cosine Similarity | 2026 |

---

## Full-Stack Web

| 專案 | 簡介 | 主要技術 | 年份 |
|------|------|----------|------|
| [選課系統](./course-system/README.md) | 大學選課平台，支援學生加退選、教師管理課程、管理員後台，具 JWT 雙 Token 與衝堂檢查 | Spring Boot · Vue 3 · PostgreSQL · Redis | 2024 |
| [LexAI](./LexAI/README.md) | 繁體中文合約智慧分析平台，AI 偵測風險條款（2017 條法規）並支援自然語言法律問答 | Spring Boot · Vue 3 · FastAPI · Sentence-Transformers · Faiss | 2026 |

---

## WMS 倉儲維運（EXCEED WMS）

三個子專案共同構成 EXCEED WMS 的資料庫對接與維運知識庫：

| 專案 | 簡介 | 主要技術 | 年份 |
|------|------|----------|------|
| [exceed-wms-schema](./exceed-wms-schema/README.md) | WMS 核心資料表結構文件（入出庫、批號、撿料等 9 張主表的欄位說明與關聯圖） | MSSQL | 2025 |
| [exceed-wms-operations](./exceed-wms-operations/README.md) | 日常作業 SQL 腳本：入出庫回傳清單、WACOM 刷讀維護、庫存盤點報表 | MSSQL | 2025 |
| [exceed-wms-warehouse-tools](./exceed-wms-warehouse-tools/README.md) | 各倉庫別（SONY / WH2 / SCET / YLDOM）維運腳本與系統診斷工具 | MSSQL | 2025 |

---

## 工具 / 系統腳本

| 專案 | 簡介 | 主要技術 | 年份 |
|------|------|----------|------|
| [sdp-api-proxy](./sdp-api-proxy/README.md) | ASP.NET Core 反向代理，解決前端直呼 SDP API 的 CORS 與自簽 SSL 問題，統一管理 authtoken | ASP.NET Core 8 · C# | 2025 |
| [network-config-scripts](./network-config-scripts/README.md) | Windows 網路切換工具集，以 `netsh` 腳本快速切換靜態 IP／DHCP、有線／Wi-Fi | Windows Batch · netsh | 2025 |

---

> 如需進一步了解任一專案的技術細節，歡迎透過 [sherryho0204@gmail.com](mailto:sherryho0204@gmail.com) 聯繫。
