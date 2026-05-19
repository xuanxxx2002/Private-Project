# exceed-wms-warehouse-tools

EXCEED WMS 各倉庫別維運腳本與系統工具集，涵蓋 SONY、WH2、SCET、YLDOM 等倉庫的日常查詢、異常排查、系統診斷與 MSSQL 通用參考。

---

## 倉庫別腳本

### SONY 倉（6 倉）

| 檔案 | 說明 |
|------|------|
| `sony查資料SQL.txt` | SONY 倉常用查詢：序號更新、出庫介面追蹤（IFRetOutboundSerialNo）、依日期範圍查交易紀錄 |

**常見使用情境：**
- 追查特定序號的出庫狀態
- 修正序號資料異常
- 日期區間交易報表

---

### WH2 倉

| 檔案 | 說明 |
|------|------|
| `WH2出貨刷讀.txt` | WH2 出庫刷讀相關查詢：波次單（WaveKey）狀態與 OrderStatus 追蹤 |
| `WH2查刷讀時間的SQL.txt` | 查詢 WH2 刷讀作業時間戳記，含條碼計數與時間區間篩選，用於作業效率分析 |

**常見使用情境：**
- 確認出庫波次是否完成刷讀
- 統計各時段刷讀量

---

### SCET 倉

| 檔案 | 說明 |
|------|------|
| `scet機號問題.txt` | 依 SKU 與外部訂單號（ExternOrderKey）查詢 SerialNo 序號表，用於排查 SCET 機號異常 |
| `比對table.txt` | 比對 TEST 與 PROD 資料庫中 SCET 的 SKU 自訂欄位（SUSR1），確認測試環境與正式環境資料一致性 |

---

### YLDOM 設備管理

| 檔案 | 說明 |
|------|------|
| `YLDOM 新增用SQL.txt` | 新增倉域設備（Domain Equipment）的 INSERT 範本，用於 YLDOM 設備基本資料建立 |

---

## 系統管理工具

### ITS / TSECURE 認證系統

| 檔案 | 說明 |
|------|------|
| `exceed_ ITS用.txt` | ITS 認證系統（TSECURE）常用查詢與 SQL 工具集（詳見下方） |

**`exceed_ ITS用.txt` 內容索引：**

| 區段 | 說明 |
|------|------|
| 查系統使用者 | `use TSECURE` 查詢 `pl_usr` 使用者清單 |
| 查鎖定連線 | `SP_WHO active` + `KILL <id>` 終止鎖定連線 |
| 查 NCOUNTER 計數器 | 追蹤 `IFRetOutboundSeria` 流水號 |
| 貨主批號欄位設定 | 查 STORER 與 SKU 的 LOTTABLE 標籤設定 |
| 查 ASN 預期入庫 | 查詢 IFASN 與 RECEIPT 的 ExternReceiptKey |
| 查 SONY 貨櫃資訊 | 查 SONYContainer 表貨櫃到港資訊 |
| MSSQL 日期格式參考 | `CONVERT(varchar, GETDATE(), <style>)` 全格式對照表 |
| 暫存表語法 | `#Table`、`##Table`、`@Table` 的差異與使用範本 |
| ALTER TABLE 語法 | 新增欄位、刪除欄位、改欄位名稱、改資料型別範本 |

---

### 資料庫診斷

| 檔案 | 說明 |
|------|------|
| `exceed- MSSQL查詢table size.txt` | 用 `sp_spaceused` 查詢所有資料表大小，協助容量規劃與效能監控 |
| `WMS-查鎖住.sql` | `SP_WHO` 快速查詢目前資料庫鎖定連線 |
| `exceed_代碼查詢.txt` | 查詢 `GVDTYPE`（入庫單類型）與包裝單位代碼，對照表如下 |

**GVDTYPE 代碼對照：**

| 代碼 | 說明 |
|------|------|
| 3    | 非筆電 |
| 4    | 筆電 |
| 6    | BPPTY |
| 8    | RME |

---

## 通用 SQL 技巧（來自 ITS 筆記）

```sql
-- 移除左右空白
SELECT RTRIM(LTRIM(欄位名))

-- 字串擷取（以 '-' 為分隔符）
SELECT CHARINDEX('-', 'A1-123')   -- 回傳 '-' 的位置（含）
SELECT SUBSTRING('A1-123', 1, 2)  -- 回傳 'A1'

-- 日期格式常用範本
CONVERT(varchar(8),  GETDATE(), 112)  -- 20170103
CONVERT(varchar(10), GETDATE(), 23)   -- 2017-01-03
CONVERT(varchar(20), GETDATE(), 20)   -- 2017-01-03 09:09:10
```

---

## 安全提醒

> **`sql環境.txt` 含有伺服器 IP 與帳號資訊，請勿上傳至任何版本控制或公開平台。**

---

## 技術環境

- **資料庫**：Microsoft SQL Server（MSSQL）
- **相關系統**：EXCEED WMS、ITS（TSECURE 認證）
- **倉庫架構**：SONY 6 倉、優橋 2 倉、WH2、SCET、YLDOM

---

## 延伸參考

- [`exceed-wms-schema`](../exceed-wms-schema/) — 資料表結構說明
- [`exceed-wms-operations`](../exceed-wms-operations/) — 入出庫作業 SQL 查詢
