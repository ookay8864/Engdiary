# 英文週記 Engdiary — 工作交接

更新：2026-11-29

## 這是什麼
給家裡兩個小學生（共用一支手機）練英文週記和打字的手機網頁。
週一到週五寫，週末整理成一份可列印的 A4 / PDF 週記，交給英文老師或家長看。

- 網址：https://ookay8864.github.io/Engdiary
- GitHub：ookay8864/Engdiary（main 分支，推上去後 GitHub Pages 約 1–2 分鐘自動更新）
- 檔案：只有 `index.html`（所有 HTML/CSS/JS 都在裡面，約 1500 行）和 `icon.png`
- AI 批改：DeepSeek（`deepseek-chat`），金鑰由家長在「設定」裡貼上，只存在手機瀏覽器
- 資料：全部存在瀏覽器 localStorage 的 `lwd1`（settings、entries、cards、weeks），有「備份」按鈕匯出

## 使用者的習慣與要求
- 家長用繁體中文溝通；孩子目前只看得懂**簡體中文**（拼音有幫助）；介面以英文為主、配一點中文
- 要能不開 VPN 直接打開（所以用 GitHub Pages，不用 Claude 頁面、不用 Google 服務）
- 列印是黑白的
- 不想手動上傳：由 Claude 直接 commit + push 到 repo
- 改動先說明，確認後再推

## 已定案的設計
- 每個錯誤都要改，兩個孩子一樣（沒有簡單/嚴格之分）
- 每週主題兩個孩子共用，兩個都打勾完成才換下一個；家長可用下拉選單調整
- 難度依年齡建議（例：6 歲 → Level 1），家長可改；目前維持現有三個 Level
- 拼字小幫手：先顯示單字，孩子確認後隱藏，要憑記憶拼（不能照抄）；只拼單字，絕不幫寫週記
- 朗讀用 iPhone 內建語音
- 孩子可選可愛頭像；有「看修改」步驟：逐句看改過的句子、唸出來、打勾
- **不要**加「用中文寫想說的意思」的輸入框 — 家長不希望孩子用中文去翻英文

## 程式重點（index.html）
- `buildPrompt(kid,text)`：第一次「檢查」的提示詞（corrected 逐個改錯 + notes + better + upgrades + star + praise）
- `betterRules(kid)`：「更好的寫法」的共同規則，`buildPrompt`、`makeBetter`、`regen` 都用它
- `BEX`：各 Level 的改寫範例
- `shorten()`：改寫太長時再縮短；`keepFixes()`：確保改正的地方不會被改回去
- `aiJson()`：呼叫 DeepSeek；錯誤訊息在 `AIERR`
- `check()`、`regen()`（重新產生更好的寫法）、`redoWeek()`（整週重做）
- `entryFrom()`：存一篇週記的資料結構

## 最近的改動
- 2026-11-29 `betterRules` 加第 6 條「MEANING FIRST」：先讀整篇、從上下文理解孩子真正想說什麼，再用母語人士的自然說法改寫；不留「文法對但意思怪」的句子（例：貓走過去想尿尿、可能會融化雪人）。家長測試後說有變好。
- 2026-11-28 恢復孩子的每週主題完成按鈕；家長用下拉選單設定每週主題；孩子直接從列表進入、加家長專區

## 之後可能做
- 效果好的話，開放給更多人用，加年齡/難度選擇

## 給下一位接手的 Claude
- 改完先用 `node -e` 解析 `<script>` 內容檢查語法，再 commit / push
- 沒有 DeepSeek 金鑰可以測，AI 效果要請家長在手機上試
