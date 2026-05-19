# exceed-wms-operations

EXCEED WMS 日常作業 SQL 查詢腳本，涵蓋入庫驗收、出庫回傳、WACOM 刷讀維護、採購清單與庫存盤點等實際工作流程。

## 適用情境

- 依貨主單號（採購單 / 銷售單）撈取 WMS 回傳清單，回傳給上游 ERP 或客戶
- 驗收作業測試與資料確認
- 刷讀異常修復（條碼掃描錯誤處理）
- 庫存異動盤報表產出

---

## 腳本清單

### 入庫相關

| 檔案 | 說明 |
|------|------|
| `新手上路-驗收及入庫.sql` | 驗收與入庫資料表基礎查詢，適合新人了解 RECEIPT／RECEIPTDETAIL 結構 |
| `驗收單測試.sql` | 依 ReceiptKey 查詢 RECEIPTDETAIL，用於驗收資料驗證 |
| `用貨主單號撈入庫回傳清單.sql` | 依貨主採購單號（ExternReceiptKey）產出入庫回傳清單，支援序號商品（SN）與非序號商品兩種模式，適用 WACOM 貨主 |

#### 入庫回傳邏輯說明

```
┌─────────────────────────────────────────┐
│  非序號商品（NoChkSerialNoDouble = 'Y'） │  → GROUP BY 加總 QtyExpected
├─────────────────────────────────────────┤
│  序號商品（NoChkSerialNoDouble = 'N'     │  → JOIN IFRetInboundSerialNo 
│            + SKU.CHK = 'Y'）            │     逐筆序號輸出
├─────────────────────────────────────────┤
│  其他普通商品（CHK = 'N'）              │  → GROUP BY 加總 QtyReceived
└─────────────────────────────────────────┘
```

---

### 出庫相關

| 檔案 | 說明 |
|------|------|
| `用貨主單號撈出庫回傳清單.sql` | 依貨主銷售單號（ExternOrderKey）產出出庫回傳清單，含序號追蹤與批號資訊，適用 WACOM 貨主 |
| `WACOM 刷讀錯誤處理.sql` | 修復 WACOM 出庫刷讀異常：將孤立的 SerialNo 與 IFRetOutboundSerialNo 記錄重設狀態，讓作業可重新刷讀 |

#### 出庫刷讀異常處理流程

```
1. 查詢 SerialNo 中狀態異常的序號
2. UPDATE IFRetOutboundSerialNo 將 InterfaceStatus 清空
3. 操作員重新進行條碼刷讀
```

---

### 採購與盤點

| 檔案 | 說明 |
|------|------|
| `撈採購清單-未完成.sql` | 從 BPMPro 資料庫撈取尚未完成的採購申請單，含審核流程狀態 |
| `exceed_異動盤報表SQL.txt` | 結合 PHYSICAL、LOT、LOTATTRIBUTE 產出庫存異動盤報表，含配置量追蹤 |

---

### 維護作業

| 檔案 | 說明 |
|------|------|
| `DB_AFFDOC_刪重覆機號.sql` | 查詢 EGACEXP 電子憑證相關表，處理重複機號問題 |

---

## 常用欄位對照

| WMS 欄位 | 意義 |
|----------|------|
| `ExternReceiptKey` | 貨主採購單號（PO Number） |
| `ExternOrderKey` | 貨主銷售單號（SO Number） |
| `StorerKey` | 貨主代碼（例：`WACOM`） |
| `SectionKey` | 儲區代碼（例：`1901`～`1908`） |
| `GroupBy` | 入庫狀態（`0`=待處理, `9`=已回傳） |
| `InterfaceStatus` | 介面狀態（`9`=已回傳，需通知客戶） |

---

## 注意事項

- 腳本中的 `DECLARE @@oj TABLE` 為暫存參數表，使用前需填入實際單號。
- `InterfaceStatus = '9'` 代表已回傳，若要重刷需先 UPDATE 清空狀態。
- 刷讀錯誤處理腳本執行前請確認影響範圍，建議先以 SELECT 確認資料後再 UPDATE。

---

## 技術環境

- **資料庫**：Microsoft SQL Server（MSSQL）
- **相關系統**：EXCEED WMS、BPMPro（採購審核流程）

---

## 延伸參考

- [`exceed-wms-schema`](../exceed-wms-schema/) — 資料表結構說明
- [`exceed-wms-warehouse-tools`](../exceed-wms-warehouse-tools/) — 各倉庫別維運腳本
