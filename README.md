# Office 智慧萬用工具箱

> 100% 本地安全處理 • 無上傳伺服器風險

一個純前端網頁工具，直接在瀏覽器中處理 PDF、Word、PowerPoint 檔案，無需安裝任何軟體。

## 功能

| 功能 | 說明 |
|------|------|
| **QR Code 產生器** | 輸入文字/網址，自訂色彩與尺寸，一鍵生成 PNG |
| **PDF 頁數分割** | 上傳 PDF，選取頁數範圍或單頁，導出分割後的 PDF |
| **PDF 檔案合併** | 上傳多個 PDF，拖曳排序後合併成單一 PDF |
| **Office 轉 PDF** | 支援 Word (.docx) 和 PowerPoint (.pptx) 轉換為 PDF |

## 使用方式

### 方法一：直接下載 Release

1. 前往 [Releases](https://github.com/aaronli4536/office-toolbox/releases) 頁面
2. 下載最新版本的 `index.html`
3. 用瀏覽器開啟即可使用

### 方法二：GitHub Pages

[https://aaronli4536.github.io/office-toolbox/](https://aaronli4536.github.io/office-toolbox/)

## 技術棧

- 原生 HTML5 + Tailwind CSS + JavaScript
- [pdf-lib](https://github.com/Hopding/pdf-lib) — PDF 處理
- [mammoth.js](https://github.com/mwilliamson/mammoth.js) — Word 解析
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) — HTML 轉 PDF
- [JSZip](https://github.com/Stuk/jszip) — PPTX 解析
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) — QR Code 生成

## 隱私安全

所有檔案處理完全在瀏覽器端進行，**不會有任何資料上傳至伺服器**，可安心使用敏感文件。

## License

MIT
