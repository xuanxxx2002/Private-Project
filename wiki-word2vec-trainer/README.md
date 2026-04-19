# wiki-word2vec-trainer

使用 **Wikipedia 中文語料**訓練**詞級**與**字級** Word2Vec 嵌入向量，並輸出 JSON 查表供下游任務使用（如 [char-embedding-similarity](https://github.com/xuanxxx2002/char-embedding-similarity)）。

## 流程

```
wiki-pages (jsonl)
    │
    ├─ CKIP 斷詞 ──→ 詞級 Word2Vec ──→ word2idx.json / idx2embed.json
    │
    └─ 字元切割 ──→ 字級 Word2Vec ──→ char_word2idx.json / char_idx2embed.json
```

## 專案結構

```
wiki-word2vec-trainer/
├── main.py              # 入口點
├── config.yaml          # 所有參數設定
├── requirements.txt
├── data/
│   └── wiki-pages/      # 放置 wiki jsonl 檔案（不納入版控）
├── outputs/             # 輸出的 json 查表（不納入版控）
└── src/
    ├── loader.py        # 讀取 wiki-pages jsonl
    ├── segmenter.py     # CKIP Transformers 斷詞
    ├── trainer.py       # Word2Vec 訓練
    └── exporter.py      # 輸出 json 查表
```

## 快速開始

```bash
# 1. 安裝相依套件
pip install -r requirements.txt

# 2. 將 wiki-pages jsonl 檔案放入 data/wiki-pages/

# 3. 執行訓練
python main.py

# 4. 使用自訂設定
python main.py --config my_config.yaml
```

## 設定說明

所有參數集中在 `config.yaml`，不需改程式碼。

```yaml
data:
  max_docs: 5000       # 讀取的最大文件數（避免記憶體不足）

word2vec:
  embedding_dim: 128
  min_count: 15        # 出現次數低於此值的詞會被忽略
  sg: 1                # 1 = Skip-gram, 0 = CBOW
```

## 輸出檔案

| 檔案 | 說明 |
|------|------|
| `word2idx.json` | 詞 → 索引對照表 |
| `idx2embed.json` | 索引 → 詞向量對照表 |
| `char_word2idx.json` | 字元 → 索引對照表 |
| `char_idx2embed.json` | 索引 → 字元向量對照表 |

> 輸出的 `char_word2idx.json` 與 `char_idx2embed.json` 可直接用於 [char-embedding-similarity](https://github.com/xuanxxx2002/char-embedding-similarity)。

## 環境需求

- Python 3.8+
- PyTorch 2.0+
- GPU 可選（CKIP 斷詞若有 GPU 速度明顯較快）
