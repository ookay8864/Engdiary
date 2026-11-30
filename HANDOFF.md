# 英文週記 Engdiary — 工作交接

更新：2026-12-01 ｜ 目前版本：`v11-30h`（首頁最下方的小字）

---

## 1. 一句話說明
給家裡兩個小學生（共用一支 iPhone）練英文週記和打字的手機網頁。週一到週五寫，AI 批改；週末整理成 A4 週記，可下載 PDF 給老師。

| 項目 | 內容 |
|---|---|
| 網址 | https://ookay8864.github.io/Engdiary |
| 程式 | GitHub `ookay8864/Engdiary`，main 分支；推上去約 1–2 分鐘自動上線 |
| 檔案 | 只有 `index.html`（HTML/CSS/JS 全在裡面）和 `icon.png` |
| AI | DeepSeek（`deepseek-chat`），金鑰由家長貼在「家長專區 → More 進階」，只存在手機 |
| 資料 | 全存在手機瀏覽器 localStorage `lwd1`（settings、entries、cards、weeks），可備份成檔案 |

---

## 2. 家長的習慣（一定要遵守）
- 家長用**繁體中文**溝通；孩子只看得懂**簡體中文**；介面以英文為主
- 在中國用：網頁要不開 VPN 也能打開（不用 Google、不用 Claude 頁面）
- 印表機**黑白**：不要只靠顏色區分，用粗體、底線
- 喜歡**乾淨、簡潔、直覺**；排版亂或太長會直接說不行
- 流程：先說明要改什麼 → 家長同意 → 做好給截圖 → 家長說「**推**」才上傳
- 不想自己上傳，由 Claude commit + push
- 每次改版更新首頁版本小字，請家長關掉網頁重開確認

---

## 3. 畫面結構（家長看到的樣子）

**首頁（選孩子）**
- 孩子名字 → 進入那個孩子的首頁（寫今天的週記、看圖寫作、單字卡）
- **My Weekly Journal** → 點孩子名字直接看本週週記
- Parent 家長專區 ›（要密碼）
- 版本小字
- 孩子頁下方分頁：Diary 寫日記 / Pictures 看圖 / Theme 本週主題（圖案下面先英文、再小字中文）

**看圖寫作（Pictures）**
- 不用選第 1 或第 2 張：只有一顆「Start writing 開始寫」，永遠是兩張連起來寫（pick `LR`）

**本週主題（Theme）+ 小考**
- 按「Take the quiz to finish」→ 6 題填空（3 片語 + 3 句子，隨機），孩子自己拼底線的字，有中文提示和 🔊
- 右上角 6 個小圓點（灰=未考、藍圈=現在、綠勾=對、紅叉=錯）+「3 / 6」；第一輪後有錯的進入「Retry 1 / 2 再考」
- 答錯：顯示答案並念出，排到最後再考；6 題全對才標完成。孩子不能自己取消完成
- 家長專區本週主題：已完成的孩子名字可點「Tap to undo」取消；家長不能跳過小考

**週記頁**
- 右上角孩子頭像：2 個孩子時按一下**原地翻面**換人；3 個以上跳出選單；週次不變
- 左右箭頭換週
- 週記內容：**左右對照**，左邊 I wrote（錯字紅底線）｜右邊 Corrected（改過的字粗體）；同一句同一行；沒錯的句子右邊只打勾；每天最後一行 Spelling / Also fixed
- 看圖寫作的兩張小圖放在左邊日期欄
- 底部兩顆中等按鍵：左 **↻ Update 更新**（要按兩下確認）｜右 **PDF 下載**
- PDF 下載先選：
  - **Journal only 只要週記**（給老師）：不含 A better way，目標一週 ≤ 2 張紙
  - **Everything 全部**（給自己）：A better way 從新的一頁開始，正反列印剛好在背面

**家長專區**（只放設定，不放週記）
1. Children 孩子：頭像、名字、年齡、Level、編輯；新增孩子；升級提示
2. Weekly theme 本週主題：兩個孩子共用，都完成才換
3. Writing 寫作設定：每日開頭、聲音、**Show Chinese 顯示中文**開關（開了才有繁/簡、拼音選項）
4. More 進階（收起）：DeepSeek 金鑰、備份/還原、更改密碼

---

## 4. 已定案、不要改回去的決定
- 每個錯誤都要改，兩個孩子一樣嚴格
- 「更好的寫法」要**看懂整篇的意思**再自然改寫，不改掉原意（例：貓走過去想尿尿 → 不能變成 "ran through the pee"）
- **不要**加「用中文寫想說的意思」的輸入框（家長不希望孩子用中文翻英文）
- 拼字小幫手：顯示單字後要隱藏，孩子憑記憶拼；只拼單字，絕不幫寫週記
- 週記給老師看的是**第一次寫的原稿和第一次批改**（不是孩子後來自己改好的版本）；但**整篇重寫**會重新算
- 孩子寫週記時的「看修改」畫面維持一個錯一個錯標（只有週記/PDF 改成左右對照）
- 不用編號清單（試過，家長覺得太亂）
- 朗讀用 iPhone 內建語音

---

## 5. 程式地圖（index.html）

**AI 批改**
- `buildPrompt(kid,text)`：第一次檢查的提示詞
- `betterRules(kid)`：「更好的寫法」規則（第 6 條 MEANING FIRST）；`buildPrompt`、`makeBetter`、`regen` 共用
- `BEX`：各 Level 範例；`shorten()`、`keepFixes()`；`aiJson()` 呼叫 DeepSeek
- `check()`、`regen()`、`redoWeek()`（整週重做「更好的寫法」）

**存檔**
- `entryFrom()`：一篇週記的資料；`original` + `firstFb` = 給老師看的第一次版本
- `sameWork(a,b)`：相同字 ≥ 60% 算同一篇修改，否則算整篇重寫（重設 original / firstFb）
- `fb.src`：批改時的文字，用來判斷要不要顯示「Check again」

**週記 / PDF**
- `weekBook(kid,mon)`：整理一週資料
- `sentPairs(原稿, corrected)`：逐字比對，把原稿切成句子對上改好的句子
- `keyLine()`：每天重點（拼字列出；大寫/標點/文法只算數量）
- `a4HTML()` + `pairsH()`：網頁版；`pdf(full)` 裡的 `items()` / `ih()`：PDF 版（helvetica 沒有 ✓，用線畫；逐句換頁並標 "(cont.)"）
- 動作：`kidSw` / `kidTo`（換孩子）、`updWeek`（按兩下更新）、`pdfAsk` / `pdfGo`

**主題小考**
- `makeQuiz(it)`：從主題片語 `it.w`、句子 `it.s` 出題；`qPick()` 挑要挖空的字（略過 `QSTOP` 常見字和專有名詞；句子優先挑跟片語同字根的字，例如 passed）
- `vQuiz()` 畫面；動作 `quizStart` / `quizCheck` / `quizNext` / `quizEnd` / `quizBack`；家長取消 `themeUndo`
- 完成狀態存在 `settings.theme.done[kidId]`

**中文**
- `loadZh()` / `zhWalk()`：繁簡轉換（OpenCC）、拼音（pinyin-pro）
- `zhOff()` / `zhStrip()`：關閉中文時把畫面上的中文字拿掉（render 後跑 + MutationObserver）
- 新增按鍵時**英文和中文都要寫**，否則關閉中文後會變空白

**畫面**
- `vWho`（首頁）、`vHome`（孩子首頁）、`vWrite`、`vPics`、`vTheme`、`vQuiz`、`vWeek`、`vParent`、`vEdit`；分頁 `tabs()`；`render()` 統一畫

---

## 6. 待確認
- 左右對照的 PDF 只用模擬測過頁數，請家長實際下載「只要週記」確認是否 ≤ 2 頁、左右有沒有對齊
- 「Show Chinese」關閉後，請家長逐頁看還有沒有漏掉的中文或空白按鍵

## 7. 之後可能做
- 效果好的話開放給更多人用，加年齡/難度選擇
- 上線與宣傳的規劃已整理成文件（見下方「規劃文件」），之後依那份走：先辦個體戶 → 微信小程序（AI 改用有資質的方案）→ 海外 App Store

## 規劃文件（2026-12-01 完成，不在 git 裡）
家長的 Mac：`文稿/我的網站設計/英文週記-規劃文件/`（專案資料夾外面，不上傳）
- `英文週記-第一部分-上線規劃`（.docx / .pdf）：還缺什麼、個人/個體戶/公司、小程序／App Store／YouTube 三條路的步驟和費用、時間表、風險、著作權
- `英文週記-第二部分-宣傳規劃`（.docx / .pdf）：亮點、6 集動畫＋完整版分鏡與 AI 提示詞、抖音/小紅書/YouTube 文案、還要改進的地方
- `特點截圖/`：截圖集（.docx / .pdf）＋ `標記版/`、`原圖/` PNG（iPhone 390×844 @3x，示範資料 Leo / Mia，不含真實孩子資料）
- 截圖做法：測試用 HTML 裡把 `aiJson` 換成回傳示範資料；playwright `page.clock.set_fixed_time` 固定日期，先模擬一週寫作與批改，再逐頁截圖；PIL 加紅框編號
- 上一層 `我的網站設計/規劃文件製作指令.md`：給其他專案做同樣三份文件的指令；也已做成技能 `project-launch-docs`

---

## 8. 給下一位接手的 Claude
- **推送前要家長明說「推」**，否則系統會擋
- **公開 repo**：不要寫進孩子名字、年齡、城市
- 改完先檢查語法：`node -e` 解析 `<script>` 內容
- 這裡沒有 DeepSeek 金鑰，也連不到網站；AI 效果和實際 PDF 要請家長在手機上試
- **預覽方法**：複製 index.html，在最外層 `{ }` 區塊結尾插入 `window.__ev=c=>eval(c);`，用 playwright + `/usr/bin/google-chrome` 打開，塞假資料（`settings.kids`、`entries`）後呼叫 `act('kidweek','k1')` 等截圖
- **模擬 PDF**：把 `window.jspdf` 換成假的 jsPDF（記錄 addPage / text），呼叫 `pdf(false)` / `pdf(true)` 看頁數
- 每次改版把首頁版本小字（`v11-30h`）改掉，並更新本文件
