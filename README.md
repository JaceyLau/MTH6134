# 小小超級市場 Little Supermarket

以香港超級市場為主題的互動學習遊戲，練習 10 以內數量點數、數卡配對、手勢數數及大小比較。介面採用高對比配色與大按鈕，適合特殊教育需要（SEN）學生使用。

## 內容

- `index.html` — 完整單頁應用（HTML / CSS / JavaScript）
- `vendor/tailwind.js` — 本地 Tailwind Play CDN 執行檔，頁面不需連接外部 CDN

## 本機執行

直接以瀏覽器開啟 `index.html` 即可；亦可使用任何靜態檔案伺服器。

```powershell
# 例如（如已安裝 Python）
python -m http.server 8000
```

然後瀏覽 `http://localhost:8000/`。

## 使用提示

- 語音朗讀由瀏覽器 Web Speech API 提供，首次使用時請先點按頁面或語音按鈕，以符合瀏覽器的自動播放限制。
- 可切換中文／英文介面及 A／B 組難度。
- 教師後台日誌只儲存在目前瀏覽器工作階段，不會上傳或收集任何個人資料。

## 私隱

本專案不包含密碼、權杖、API 金鑰、個人資料或私人檔案路徑。頁面內出現的顧客名稱均為虛構角色。
