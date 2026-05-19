# sdp-api-proxy

ASP.NET Core 8.0 Web API，作為前端與內部 SDP（Service Desk Plus）系統之間的反向代理。將前端 POST 請求附加身份驗證 Token 後轉送至 SDP API，並處理內部系統 SSL 自簽憑證的相容問題。

## 功能

- 接收前端 POST 請求，轉發至 SDP API `/api/v3/requests`
- 自動加入 `authtoken` 標頭（從設定檔讀取，不寫死在程式碼中）
- CORS 白名單控管，只允許指定來源存取
- Swagger UI 支援（開發環境）
- 忽略自簽 SSL 憑證驗證（適用於內網環境）

---

## 專案結構

```
sdp-api-proxy/
├── WebApplication1.sln
└── WebApplication1/
    ├── Controllers/
    │   └── SDPApiController.cs   ← 核心代理邏輯
    ├── Properties/
    │   └── launchSettings.json
    ├── Program.cs                ← 服務設定與 CORS
    ├── appsettings.json          ← 設定檔（含 SDP URL、Token、CORS）
    └── WebApplication1.csproj
```

---

## 快速開始

### 1. 設定 `appsettings.json`

複製並填入實際值：

```json
{
  "SdpApi": {
    "Url": "https://<sdp-server>:8080/api/v3/requests",
    "AuthToken": "<your-auth-token>"
  },
  "Cors": {
    "AllowedOrigins": [
      "http://<client-ip-1>",
      "http://<client-ip-2>"
    ]
  }
}
```

| 設定項目 | 說明 |
|---------|------|
| `SdpApi:Url` | SDP API 端點（含 port） |
| `SdpApi:AuthToken` | SDP API 的身份驗證 Token |
| `Cors:AllowedOrigins` | 允許呼叫此 API 的前端來源（IP 或網域） |

### 2. 執行

```bash
cd WebApplication1
dotnet run
```

服務預設監聽 `http://0.0.0.0:80`，開發環境可透過 `https://localhost:<port>/swagger` 查看 API 文件。

---

## API 端點

### `POST /api/SDPApi`

將請求體轉發至 SDP API。

**請求：**

```
Content-Type: application/x-www-form-urlencoded
Body: <SDP API 所需的 form data>
```

**回應：**

| 狀態碼 | 說明 |
|--------|------|
| 200 | SDP API 回傳成功，body 為 SDP 原始回應 |
| 4xx/5xx | 對應 SDP API 的錯誤狀態碼 |
| 500 | 代理層例外（網路錯誤等） |

---

## 架構說明

```
前端瀏覽器
    │  POST /api/SDPApi
    ▼
sdp-api-proxy  (此服務)
    │  加入 authtoken header
    │  POST https://<sdp-server>:8080/api/v3/requests
    ▼
SDP（ManageEngine Service Desk Plus）
```

**為什麼需要這個 Proxy？**

- 前端（瀏覽器）直接呼叫 SDP API 會遇到 CORS 限制
- SDP 內部伺服器使用自簽 SSL 憑證，瀏覽器會拒絕
- Proxy 統一管理 authtoken，前端不需持有敏感憑證

---

## 技術環境

- **Framework**：ASP.NET Core 8.0
- **語言**：C# 12
- **套件**：Swashbuckle.AspNetCore（Swagger）
- **部署**：IIS / 自架 HTTP Server（`http://0.0.0.0:80`）

---

## 安全提醒

- `appsettings.json` 中的 `SdpApi:AuthToken` 是敏感資訊，**請勿提交至版本控制**。
- 建議使用 `appsettings.Production.json`（已加入 `.gitignore`）或環境變數存放實際 Token：
  ```bash
  export SdpApi__AuthToken="your-actual-token"
  ```
- `ServerCertificateCustomValidationCallback` 設為永遠回傳 `true` 僅適用於受控制的內網環境，正式對外部署請使用有效憑證。
