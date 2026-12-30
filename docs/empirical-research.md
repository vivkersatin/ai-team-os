# empirical-research — 拿證據與實測說話

> 三件套之三：新需求、新點子不憑空拍腦袋，強制對照
> `design-principles.md` 與 `project-goals.md` 做實測與查證，再決定做不做、怎麼做。

## 新點子強制流程

1. **對照標準**：先問這點子符不符合設計原則（紅線／真實／乾淨／免費）與專案目標（往哪個「好」推進）。對不上就先講清衝突，不默默做。
2. **查記憶**：先查手冊與記憶有沒有做過、判死過、收藏過；試驗總帳同死因三次的進判死清單，不重蹈。
3. **找現成**：技術問題不瞎答。先看技能／工具排行榜縮小範圍，再找 GitHub 高星、近期更新、README 對題的現成方案。
4. **唯讀檢查**：讀 LICENSE 原文、README、近期 commit；看腳本會寫什麼、連外哪裡、有沒有 postinstall／遙測；星數高不等於安全。
5. **小範例試跑**：隔離環境跑最小範例，量測真實結果（數字、截圖、輸出），不看行銷宣稱。免費宣稱要走到建機／結帳門檻驗證「真的不用綁卡」。
6. **登記試驗總帳**：沒登記不算試過；記方法、結果、活／死、死因。同一方法用滿 5 次且 2 次改進，才提議升級成永久 skill，使用者同意才建。
7. **交付驗證**：照 project-goals 的完成定義複查；驗不到的明說。

## 證據分級（衝突時由上往下贏）

1. 自己實測的結果（跑過、截圖、量測數字）
2. 官方文件／LICENSE 原文／API 回傳
3. README 與 repo 實際程式碼
4. 排行榜、星數、第三方介紹
5. 行銷頁、二手文章、模型自己的宣稱（最不可信，尤其「免費」「不用綁卡」）

## 判斷紀律

- 重要結論講明「什麼證據會讓我改口」；查證深度依利害大小調整。
- 工具分數人工看，不盲信；滿分也要查明細分真假陽性再決定。
- 能力宣稱跑在實測前面是大忌：先測通再報喜；短時間跑出幾次不算修好，報實際次數與誠實機率。
- 說做不到之前先換路試（find-a-way）；別人的成品做得到，先去學做法。
- 查不到的數字寫「無法查核」，不編。
- 失敗照實報：誰失敗、逾時、額度滿、換誰接手；不把沒交件寫成交件。
- 對照實驗優先於感覺：前後截圖、雙版尺寸、重複操作、真機親開；使用者的眼睛是最終驗收，感覺類判斷不自己宣布對味。

## Shift-left: turn every caught bug into a check

When an agent's mistake is caught, fixing it is not enough. Move the check earlier: add an automated test, CI gate, or mandatory checklist item so the same class of mistake fails loudly next time, before delivery. A rule in a document is a request; a failing build is a gate. Reviews catch first offenses; checks prevent repeats.
