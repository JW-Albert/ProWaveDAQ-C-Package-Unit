# ProWaveDAQ-C-Package-Unit

以 C++17 和 libmodbus 讀取 ProWaveDAQ 三軸振動感測器的終端機程式，並依時間分檔存成 CSV。

這是最早的版本。新專案請改用 [prowavedaq-monitor](https://github.com/JW-Albert/prowavedaq-monitor)。

## 驗證狀態

repo 內有 27 個以這支程式的格式存成的量測檔（2025-03-18），但沒有記錄量測條件，也沒有核對資料是否正確，因此視為
**尚未驗證**。本次整理文件時沒有重新編譯或執行。

## 快速開始

需要 Linux、支援 C++17 的 `g++`、`make`、libmodbus 開發套件（Debian 與 Ubuntu 為 `libmodbus-dev`），以及接在
`/dev/ttyUSB0` 的感測器。

```bash
git clone https://github.com/JW-Albert/ProWaveDAQ-C-Package-Unit.git
cd ProWaveDAQ-C-Package-Unit/ProWaveDAQ
make
./main
```

請在 `ProWaveDAQ/` 目錄內執行，因為設定檔與輸出都使用相對路徑。`output/ProWaveDAQ/` 目錄必須存在，repo 內已經有。

輸入標籤後開始採集，按 `Q` 結束程式；在標籤處輸入 `exit` 也會結束。

## 設定與輸出

| 檔案 | 欄位 | repo 內的值 | 說明 |
|---|---|---|---|
| `API/ProWaveDAQ.ini` | `serialPort` | `/dev/ttyUSB0` | 序列埠 |
| | `baudRate` | `3000000` | 鮑率（8N1） |
| | `sampleRate` | `7812` | 每軸取樣率（Hz） |
| | `slaveID` | `1` | Modbus slave ID |
| `API/Master.ini` | `second` | `60` | 每個 CSV 檔的長度（秒） |

輸出為 `output/ProWaveDAQ/<時間>_<標籤>/<時間>_<標籤>.csv`。每列是 X、Y、Z 三個數值，單位為 g
（16 位元原始值 / 8192），**沒有標題列，也沒有時間戳**。

## 架構

```mermaid
flowchart LR
    S["感測器 FIFO"] -->|Modbus RTU| R["讀取執行緒"]
    R --> L["最新一個區塊"] --> M["主迴圈"] --> F["CSV 檔"]
```

| 路徑 | 內容 |
|---|---|
| `ProWaveDAQ/` | 主程式、設定檔與量測檔 |
| `readData/` | 單一檔案的連線測試程式，參數寫在程式碼內，結果存成 `output.csv` |

## 限制

- **資料可能重複或遺漏。** 讀取執行緒只保留最新一個區塊，沒有佇列。主迴圈較慢時，會漏掉中間的區塊，
  並把最新的區塊寫入多次。repo 內的量測檔也可能受到影響。
- 讀取失敗時沒有檢查，會把上一次的資料當成新資料寫入。
- 讀取在輸入標籤之前就開始，等待輸入的時間越久，檔案開頭重複的區塊越多。
- 連線失敗時程式不會停下來，之後的行為沒有定義。

## 授權

本 repo 目前沒有 LICENSE 檔。`include/iniReader/` 為 inih（BSD 授權），廠商 PDF 為第三方內容。
