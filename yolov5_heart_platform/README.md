# 心臟超音波逆流檢測平台

一個結合深度學習的心臟超音波逆流自動偵測網站，使用者只需上傳心臟超音波圖片，即可透過 AI 模型快速判斷是否存在瓣膜逆流。

---

## 專案簡介

本專題為淡江大學資訊工程學系 2023 年專題作品。

心臟瓣膜逆流（Valvular Regurgitation）是常見的心臟疾病，傳統判讀需由專業醫師透過都卜勒彩色超音波進行分析。本平台整合 AI 影像辨識技術，讓使用者能快速取得初步的逆流偵測結果。

### 支援偵測的三種心臟切面

| 切面名稱 | 可偵測之逆流類型 |
|---|---|
| 心尖四房室（Apical 4-chamber） | 二尖瓣逆流、三尖瓣逆流 |
| 胸骨旁左心室長軸（PLAX） | 二尖瓣逆流、主動脈瓣逆流 |
| 胸骨旁左室短軸主動脈根部（PSAX） | 三尖瓣逆流、肺動脈瓣逆流 |

![image](https://github.com/xuanxxx2002/yolov5_heart_platform/blob/main/image/h1_1.png)
---

## 功能介紹

- **認識心臟逆流**：介紹心臟逆流成因及三種主要心臟切面的超音波圖像說明
- **功能介紹**：網站各頁面使用說明
- **一鍵知心**：上傳心臟超音波圖片，即時取得 AI 偵測結果（圖片標註或 JSON 格式）
- **關於我們**：研究團隊資訊

---

## 技術架構

### 前端
- HTML5 / CSS3
- JavaScript（jQuery）
- Bootstrap 3 / Bootstrap 4
- Tailwind CSS

### 後端
- PHP

### AI 模型
- 平台：[Roboflow](https://roboflow.com/)
- 模型：`heart-xkokr`（Version 2）
- API：Roboflow Inference API（`https://detect.roboflow.com/`）

---

## 專案結構

```
心臟超音波逆流檢測平台/
├── index.html        # 首頁（導覽頁）
├── intro.html        # 心臟逆流介紹
├── work.html         # 功能介紹
├── tests.html        # AI 偵測測試頁面
├── about.html        # 關於我們
├── test.js           # 偵測功能核心邏輯（Roboflow API 串接）
├── tests.css         # 測試頁面樣式
├── about.css         # 關於頁面樣式
├── about1.css        # 關於頁面動畫樣式
└── image/            # 圖片素材資料夾
```

---

## 使用方式

1. 將專案部署至支援 PHP 的網頁伺服器（如 Apache、Nginx + PHP）
2. 開啟瀏覽器，進入 `index.html`
3. 點選「一鍵知心」進入偵測頁面
4. 上傳心臟超音波圖片（支援本機上傳或圖片 URL）
5. 選擇顯示格式（圖片標註 / JSON 格式）
6. 點選「測試結果」取得 AI 偵測結果

---

## 研究團隊

| 身份 | 姓名 | 單位 |
|---|---|---|
| 指導教授 | （授課領域：Programming、Big data visualization；研究專長：深度學習、多目標排程） | 淡江大學資訊工程學系 |
| 專題學生 | 學生一 | 淡江大學資訊工程學系 |
| 專題學生 | 學生二 | 淡江大學資訊工程學系 |

**負責項目**：模型訓練、網站架設、網頁設計

---

## 注意事項

- 本平台之 AI 偵測結果僅供參考，**不可取代專業醫師診斷**
- 使用前請確認網頁伺服器已正確設定 PHP 環境
- Roboflow API 金鑰已內嵌於 `test.js`，正式部署時建議移至後端 PHP 處理，避免暴露於前端

---

## 版權宣告

Copyright &copy; 2023 淡江大學資訊工程學系 資工專題
