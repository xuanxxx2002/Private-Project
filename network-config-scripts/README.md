# network-config-scripts

Windows 網路切換工具集，使用 `netsh` 指令快速在有線／無線、靜態 IP／DHCP 之間切換。適用於需要在不同網段環境（辦公室、機房、外出）頻繁切換網路設定的情境。

## 腳本清單

| 檔案 | 用途 |
|------|------|
| `IPSet.cmd` | **通用** 靜態 IP 設定工具（帶參數，可重用） |
| `IPSetdhcp.cmd` | **通用** DHCP 切換工具（帶參數，可重用） |
| `wire.bat` | 有線網路 → 靜態 IP |
| `wifi.bat` | Wi-Fi → 靜態 IP |
| `Wire dhcp.bat` | 有線網路 → DHCP 自動取得 |
| `wifi dhcp.bat` | Wi-Fi → DHCP 自動取得 |
| `test.bat` | 關 Wi-Fi、開有線、設靜態 IP（環境切換腳本） |
| `test2.bat` | 關有線、開 Wi-Fi、設靜態 IP（環境切換腳本） |
| `各地區IP.xlsx` | 各地點 IP 設定對照表 |

---

## 快速開始

### 1. 確認你的介面卡名稱

以系統管理員開啟 cmd，輸入：

```cmd
netsh interface show interface
```

找到你的有線／無線介面名稱（預設通常是 `Ethernet` 或 `Wi-Fi`）。

### 2. 設定靜態 IP（通用工具）

```cmd
IPSet.cmd <IP> <遮罩> <閘道> <DNS1> <DNS2> "<介面名稱>"
```

範例：

```cmd
IPSet.cmd 192.168.1.100 255.255.255.0 192.168.1.1 8.8.8.8 8.8.4.4 "Ethernet"
```

### 3. 切回 DHCP（通用工具）

```cmd
IPSetdhcp.cmd "Ethernet"
IPSetdhcp.cmd "Wi-Fi"
```

### 4. 使用預設腳本（wire.bat / wifi.bat 等）

開啟檔案，修改頂部的 **CONFIG** 區段填入你的環境數值：

```bat
:: --- CONFIG -------------------------------------------------
SET WIRE_ADAPTER=Ethernet      ← 改成你的有線介面名稱
SET STATIC_IP=192.168.1.100    ← 你要設定的靜態 IP
SET SUBNET=255.255.255.0
SET GATEWAY=192.168.1.1        ← 你的閘道 IP
SET DNS1=8.8.8.8               ← 主要 DNS
SET DNS2=8.8.4.4               ← 備用 DNS
:: ------------------------------------------------------------
```

修改完成後，以**系統管理員**身份執行腳本。

---

## 腳本邏輯說明

```
啟動有線並設靜態 IP:
  test.bat → 停用 Wi-Fi → 啟用 Ethernet → 套用靜態 IP

切回 Wi-Fi 並設靜態 IP:
  test2.bat → 停用 Ethernet → 啟用 Wi-Fi → 套用靜態 IP

只改 IP 不切換介面:
  wire.bat / wifi.bat → 直接對已啟用的介面設定 IP

切回自動取得:
  Wire dhcp.bat / wifi dhcp.bat → 將指定介面切成 DHCP 模式
```

---

## 注意事項

- 所有腳本需以**系統管理員**身份執行，否則 `netsh` 無法修改網路設定。
- 修改網路設定會短暫中斷連線。
- 介面名稱依 Windows 語言版本不同可能有差異（中文版可能為「乙太網路」或「Wi-Fi」）。

---

## 技術環境

- **OS**：Windows 10 / Windows 11
- **工具**：`netsh`（Windows 內建網路設定指令）
- **執行方式**：以系統管理員身份執行 cmd 或直接右鍵「以系統管理員身份執行」
