# Stock TW - 極輕量化的台美股看盤軟體

輕量化 Windows 看盤工具（台股／美股／匯率）。免登入、無廣告、不上傳個人資料。

[![下載最新版](https://img.shields.io/badge/%E4%B8%8B%E8%BC%89%E6%9C%80%E6%96%B0%E7%89%88-2563EB?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/tgsastudio/simple_stock/releases/latest) [![問題回報](https://img.shields.io/badge/%E5%95%8F%E9%A1%8C%E5%9B%9E%E5%A0%B1-16A34A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tgsastudio/simple_stock/issues) [![License: MIT](https://img.shields.io/badge/License-MIT-dfb317?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/tgsastudio/simple_stock/blob/main/LICENSE)

![Stock TW 主視窗與個股詳情](https://raw.githubusercontent.com/tgsastudio/simple_stock/main/assets/showcase.png)

| 項目 | 說明 |
| --- | --- |
| 平台 | Windows 10 / 11（64-bit） |
| 支援市場 | 台股（上市／上櫃／ETF／加權與櫃買指數）、美股（NASDAQ／NYSE／ETF／四大指數）、多國匯率 |
| 資源使用 | 執行檔約 1.5 MB、記憶體約 6–8 MB、待機 CPU 接近 0% |
| 資料儲存 | 本機 DPAPI 加密，不上傳 |

## 下載與安裝

1. 至 [最新版本 Releases](https://github.com/tgsastudio/simple_stock/releases/latest) 下載 `StockTW-Setup-x64-v*.exe`。
2. 執行安裝檔，可勾選「建立桌面捷徑」與「隨 Windows 開機自動啟動」。
3. 安裝於使用者目錄，不會觸發 UAC 管理員提權。

**SmartScreen 提示**：點「其他資訊」→「仍要執行」即可（本專案未購買商業簽章憑證）。

**檔案驗證**：可與 `SHA256SUMS.txt` 比對

```powershell
Get-FileHash .\StockTW-Setup-x64-v1.6.0.exe -Algorithm SHA256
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
| [[個股詳情]] | 走勢圖、十字查價、持股區、大盤唯讀分時圖 |
| [[匯率與換匯]] | 貨幣對管理、快速換匯計算機 |
| [[介面與設定]] | 標題列按鈕、大盤開關、浮動模式、設定頁籤、省電 |
| [[常見問題]] | 疑難排解 |

## 問題回報
歡迎透過Issues回報問題或提供您寶貴的建議
[GitHub Issues](https://github.com/tgsastudio/simple_stock/issues)

<img src="https://visitor-badge.laobi.icu/badge?page_id=tgsastudio.simple_stock.wiki&style=flat-square&label=&color=eef1f4&labelColor=8b949e" height="14" alt="·">

