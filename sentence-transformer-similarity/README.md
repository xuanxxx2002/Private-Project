# sentence-transformer-similarity

使用 **Sentence-Transformers** 將英文句子編碼為語意向量，並以 Cosine Similarity 計算句子間的相似度。

## 原理

| 步驟 | 說明 |
|------|------|
| 編碼 | 透過預訓練模型將句子轉為固定維度的向量 |
| 正規化 | 對向量做 L2 normalization |
| 相似度 | 正規化向量的內積即為 Cosine Similarity（越接近 1 越相似） |

## 專案結構

```
sentence-transformer-similarity/
├── main.py              # 入口點
├── config.yaml          # 模型名稱與句子設定
├── requirements.txt
└── src/
    ├── embedding.py     # 模型載入與句子編碼
    └── similarity.py    # Cosine Similarity 計算與輸出
```

## 快速開始

```bash
# 1. 安裝相依套件（首次執行會自動下載模型）
pip install -r requirements.txt

# 2. 執行
python main.py

# 3. 使用自訂設定檔
python main.py --config my_config.yaml
```

## 設定說明

所有參數集中在 `config.yaml`，新增句子或更換模型不需改程式碼。

```yaml
model:
  name: "all-MiniLM-L6-v2"
  normalize_embeddings: true

sentences:
  - "I like coffee."
  - "I enjoy drinking coffee."   # 語意相近，相似度應接近 1
  - "I dislike coffee."          # 語意相反，相似度會下降
  - "The weather is sunny today." # 不相關，相似度應最低
```

## 執行結果範例

```
Cosine Similarity Matrix:
          S 1   S 2   S 3   S 4   S 5
  S 1  1.00  0.91  0.67  0.74  0.12   I like coffee.
  S 2  0.91  1.00  0.61  0.78  0.10   I enjoy drinking coffee.
  S 3  0.67  0.61  1.00  0.55  0.08   I dislike coffee.
  ...
```

> 觀察重點：S1/S2（語意相近）> S1/S3（語意相反）> S1/S5（不相關）

## 更換模型

在 `config.yaml` 修改 `model.name` 即可，例如：

| 模型 | 特性 |
|------|------|
| `all-MiniLM-L6-v2` | 輕量快速（預設） |
| `all-mpnet-base-v2` | 精度較高 |
| `paraphrase-multilingual-MiniLM-L12-v2` | 支援多語言（含中文） |

## 環境需求

- Python 3.8+
- 網路連線（首次執行需下載預訓練模型）
