# exceed-wms-schema

EXCEED WMS（倉儲管理系統）核心資料庫結構文件，以 Microsoft SQL Server 為基礎。涵蓋入庫、出庫、批號管理等主要資料表的欄位說明，適合作為 WMS 系統學習與對接的參考。

## 系統背景

EXCEED WMS 為多倉庫架構，主要分為兩套資料庫：

| 資料庫 | 涵蓋倉庫 |
|--------|----------|
| SONY   | 6 倉（1901～1906 等儲區） |
| 優橋   | 2 倉 |

核心資料流程：**入庫驗收 → 上架 → 庫存管理 → 出貨配置 → 撿料出庫**

---

## 資料表說明文件

| 檔案 | 資料表 | 說明 |
|------|--------|------|
| `說明-STORER貨主經銷商.sql` | STORER | 貨主/經銷商基本資料，含批號欄位標籤、貨品輪替方式 |
| `說明-receipt入庫.sql` | RECEIPT | 入庫單表頭：收貨日期、載運商、貨櫃、發票資訊 |
| `說明-receiptdetail入庫細項.sql` | RECEIPTDETAIL | 入庫單明細：SKU、預期／實收數量、批號、上架狀態 |
| `說明-lot批號屬性.sql` | LOT | 批號庫存表：狀態、已配置／已撿料／鎖定數量、重量 |
| `說明-LOTATTRIBUTE批號特性.sql` | LOTATTRIBUTE | 批號 11 個自訂欄位（保存期限、進貨日期、進貨字號等） |
| `說明-Orders出貨單表頭.sql` | ORDERS | 出貨單表頭：客戶地址、配送資訊、出貨日期、費用 |
| `說明-OrderDetail出貨單明細.sql` | ORDERDETAIL | 出貨單明細：SKU、數量、批號選取條件 |
| `說明-pcikddetail撿料表.sql` | PICKDETAIL | 撿料作業：批次號、撿料數量、庫位、紙箱分組 |
| `說明-PutawayStrategy上架策略.sql` | PUTAWAYSTRATEGY | 入庫上架策略設定 |

---

## 核心關聯圖

```
STORER (貨主)
  └── RECEIPT (入庫單表頭)
        └── RECEIPTDETAIL (入庫明細)
              └── LOT (批號庫存)
                    └── LOTATTRIBUTE (批號特性)

ORDERS (出貨單表頭)
  └── ORDERDETAIL (出貨明細)
        └── PICKDETAIL (撿料明細)
```

---

## 批號（LOT）欄位說明

| LOTATTRIBUTE 欄位 | 常見用途 |
|-------------------|----------|
| Lottable01        | 進貨日期 |
| Lottable03        | 正常品 / 瑕疵品 |
| Lottable04        | 保存期限 |
| Lottable05        | 進貨日期（備用） |
| Lottable11        | 進貨字號 |

> 實際欄位定義依貨主不同而異，可查詢 `STORER` 表的 `LOTTABLE01LABEL`～`LOTTABLE11LABEL` 欄位。

---

## 其他文件

| 檔案 | 說明 |
|------|------|
| `DB .xls` | 資料庫相關資料整理 |
| `DB資料表 .xls` | 各資料表欄位整理 |
| `DB 交易記錄-ITRN表修改 ntrItrnAdd .docx` | ITRN 交易紀錄表結構修改說明（ntrItrnAdd 函式） |
| `紀錄.txt` | WMS 業務邏輯與系統架構筆記 |

---

## 技術環境

- **資料庫**：Microsoft SQL Server（MSSQL）
- **系統**：EXCEED WMS
- **學習背景**：倉儲管理系統 WMS 資料庫對接與維運實作練習

---

## 延伸學習

若想深入了解這些資料表的實際應用，可參考：

- [`exceed-wms-operations`](../exceed-wms-operations/) — 入出庫作業 SQL 查詢實作
- [`exceed-wms-warehouse-tools`](../exceed-wms-warehouse-tools/) — 各倉庫別維運腳本與系統工具
