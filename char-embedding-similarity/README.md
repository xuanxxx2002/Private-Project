# char-embedding-similarity

使用**字元級**與**詞級**嵌入向量將中文句子轉換為語意向量，提供三項功能：

1. **字元級 Cosine Similarity** — 逐字元查表，計算句子相似度矩陣
2. **詞級 vs 字元級對比** — 兩種方法並排比較（需搭配 wiki-word2vec-trainer）
3. **同質圖建構** — 以句向量為節點特徵，用 PyTorch Geometric 建立全連結圖並視覺化

## 原理

| 方法 | 切割方式 | 查表來源 |
|------|---------|---------|
| 字元級 | 逐字元（`我`,`喜`,`歡`...） | `char_word2idx` / `char_idx2embed` |
| 詞級 | CKIP 斷詞（`我`,`喜歡`,`喝咖啡`...） | `word2idx` / `idx2embed` |

兩者都以**向量加總**得到句向量，再計算 Cosine Similarity。

## 專案結構

```
char-embedding-similarity/
├── main.py              # 入口點（三段流程一起執行）
├── config.yaml          # 路徑、下載 URL、句子設定
├── requirements.txt
├── data/                # Embedding 檔案（執行後自動下載）
├── outputs/             # 圖表輸出（自動建立）
└── src/
    ├── download.py      # Google Drive 資料下載
    ├── embedding.py     # Embedding 類別（字元/詞級共用）
    ├── segmenter.py     # CKIP 詞級斷詞（詞級 embedding 用）
    ├── similarity.py    # Cosine Similarity 計算與輸出
    ├── graph.py         # PyG 同質圖建構
    └── visualize.py     # NetworkX 圖形視覺化
```

## 快速開始

```bash
# 1. 安裝相依套件
pip install -r requirements.txt

# 2. 執行（首次執行會自動從 Google Drive 下載 embedding 檔）
python main.py

# 3. 若已有資料，略過下載
python main.py --skip-download
```

## 詞級對比（選用）

若要啟用詞級 vs 字元級對比，需先用 [wiki-word2vec-trainer](https://github.com/xuanxxx2002/wiki-word2vec-trainer) 訓練，並將輸出複製過來：

```bash
cp wiki-word2vec-trainer/outputs/word2idx.json   char-embedding-similarity/data/embedding/
cp wiki-word2vec-trainer/outputs/idx2embed.json  char-embedding-similarity/data/embedding/
```

有這兩個檔案時，程式會自動執行對比；沒有則跳過此步驟。

## 執行流程

```
Part 1: 字元級 Cosine Similarity 矩陣
Part 2: 詞級 vs 字元級對比（有 word2idx.json 才執行）
Part 3: 同質圖建構與視覺化 → outputs/sentence_graph.png
```

## 觀察重點

- 語意相近（「我喜歡喝咖啡」vs「我很愛喝咖啡」）→ 相似度接近 1
- 語意相反（「我不喜歡喝咖啡」）→ 相似度下降
- 不相關（「今天天氣很好」）→ 相似度最低
- 詞級 vs 字元級：哪種方法的區分度更好？

## 環境需求

- Python 3.8+
- PyTorch 2.0+
- 網路連線（首次執行需從 Google Drive 下載 embedding 檔）
