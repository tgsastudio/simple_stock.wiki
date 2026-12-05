# Stock TW

輕量化 Windows 看盤工具（台股／美股／匯率）。免登入、無廣告、不上傳個人資料。

![Stock TW 主視窗與個股詳情](https://raw.githubusercontent.com/tgsastudio/simple_stock/main/assets/showcase.png)

| 項目 | 說明 |
| --- | --- |
| 平台 | Windows 10 / 11（64-bit） |
| 支援市場 | 台股（上市／上櫃／ETF）、美股（NASDAQ／NYSE／ETF／指數）、多國匯率 |
| 資源使用 | 執行檔約 0.9 MB、記憶體約 6–8 MB、待機 CPU 接近 0% |
| 資料儲存 | 本機 DPAPI 加密，不上傳 |

## 下載與安裝

1. 至 [最新版本 Releases](https://github.com/tgsastudio/simple_stock/releases/latest) 下載 `StockTW-Setup-x64-v*.exe`。
2. 執行安裝檔，可勾選「建立桌面捷徑」與「隨 Windows 開機自動啟動」。
3. 安裝於使用者目錄，不會觸發 UAC 管理員提權。

**SmartScreen 提示**：點「其他資訊」→「仍要執行」即可（本專案未購買商業簽章憑證）。

**檔案驗證**：可與 `SHA256SUMS.txt` 比對

```powershell
Get-FileHash .\StockTW-Setup-x64-v1.4.3.exe -Algorithm SHA256
```

**升級**：直接執行新版安裝檔覆蓋，自選股、持股與設定都會保留。

## 版本差異與更新

| 管道 | 特性 |
| --- | --- |
| GitHub Releases | 最新版本，修復與新功能最快 |
| Microsoft Store | 經微軟審核，較穩定但更新較慢 |

- 兩邊**獨立運作，資料不互通**。
- 檢查更新：「設定 → 關於 → 檢查更新」，會比對 GitHub 最新版本。
- 更新方式與安裝相同（覆蓋安裝）。

## 功能導覽

| 主題 | 內容 |
| --- | --- |
| [[自選股管理]] | 新增股票、搜尋、排序、右鍵選單 |
| [[持股與損益]] | 設定成本、損益計算、總收益、虧損警示 |
| [[個股詳情]] | 走勢圖、十字查價、持股區 |
| [[匯率與換匯]] | 貨幣對管理、快速換匯計算機 |
| [[介面與設定]] | 標題列按鈕、浮動模式、設定頁籤、省電 |
| [[常見問題]] | 疑難排解 |

## 資料與隱私

- 設定與持股存於 `%APPDATA%\tgsastudio\simple_stock\config\config.dat`（可在「設定 → 關於」查看實際路徑）。
- 以 Windows DPAPI 加密，檔案不含明文；備份同一台電腦可直接還原，**換電腦或換帳號無法解密**。
- 僅對 TWSE、鉅亨網、Yahoo Finance 與 GitHub Releases 發出唯讀 HTTPS 請求，不上傳任何持股或個人資料。

## 問題回報

- [GitHub Issues](https://github.com/tgsastudio/simple_stock/issues)
- 程式內「設定 → 問題回報」
