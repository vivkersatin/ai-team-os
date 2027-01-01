# 派工治理 / Dispatch Governance

> 2026-12-31 更新：多模型派工從「額度滿換手」升級為「任務調度、品質驗收、故障自動復原」。
> 設計已收斂，進入穩定營運；新元件必須對應可重現的故障場景，不為複雜而複雜。
>
> Updated 2026-12-31: multi-model dispatch evolved from quota failover into task
> scheduling, quality acceptance, and automatic fault recovery. The design has
> converged; new components must map to a reproducible failure scenario.

## 1. 公開／私用拆分

- 給免費模型的清單只留「模型／用途／限制」，可整份外給。
- 主機、帳號、家人／協作者、內部協作細節只放私用版，不外給。
- 免費模型只給公開資訊；測試資料不得含私人資訊；日誌遮蔽 token、email、電話。
- 實驗環境用獨立金鑰；公開文件不含任何金鑰或帳號識別。

## 2. 能力分流與獨立備援

- 按能力派工，不按名氣：生圖派生圖工具、看圖派視覺模型、程式派程式模型、
  粗篩派快而便宜的模型；未驗證模型先小探針，通了才派正式題。
- 換手鏈前三棒不同供應商、不同模型家族；聚合／路由層不算獨立故障域，
  要記錄實際模型、家族與託管供應商。
- 獨立性以「最終供應商＋實際額度池」計算：同生態系的不同產品、
  共用同一額度池的服務，故障時可能一起倒，不算真正獨立。
- 跨鏈集中度：同一節點不要同時擔任兩條以上正式鏈的第一棒；
  主力異常時直接走 API 備援，不等待人工／網頁節點。
- 共同備援池要保留配額：多條鏈同時切到同一備援供應商會形成擁塞連鎖限流，
  正式任務優先，實驗與第二意見先讓路。
- 長文件依輸入長度分流；超過模型輸入上限不得派短輸入節點，防截斷。
- 鎖臉／人物一致性任務只走能吃參考照的生圖路線；純文生圖備援接不住，
  失敗就排隊，不要換手生出臉不對的圖還以為備援成功。
- 工具（搜尋、抓取、語音、地圖）也要有降級路線，降級成果一律標示，
  不假裝等同原工具；一次性額度設警戒線，不等用完才發現。

## 3. 優先級與資源池

- P0 故障／重要資料、P1 正式交付、P2 一般背景、P3 實驗探針。
- A 池正式生產、B 池大量低成本粗篩、C 池實驗備援；實驗不燒正式池。
- 額度保留：實驗用量達上限比例先讓路給正式任務；排隊過久可升一級防飢餓，
  但不自動升 P0。
- 背壓：佇列深度分級准入，實驗任務先 shed、一般任務 defer、P0 永遠收。

## 4. 熔斷與 Retry Budget

- 三態熔斷 CLOSED／OPEN／HALF-OPEN：冷卻到期只放一個探針，
  成功關閉、失敗重開，其餘任務換手等結果，不一起衝。
- 429 分流：分鐘限流短冷卻；每日額度型停到重置時間，不重試燒額度
  （失敗也扣次數的供應商尤其）。
- 403 鎖整家查權限；404 只鎖該模型待重驗，不拖累同家其他模型；
  逾時連續發生才鎖；5xx 連續發生短冷卻。
- 三層故障：Provider（鎖整家）／Model（鎖單模型）／Capability
  （某能力如 JSON 連續壞只停該能力，不拖累其他能力）。
- Retry Budget：單任務換手有上限、單模型重試有上限、指數退避加抖動、
  尊重 Retry-After；超預算標 NEEDS_REVIEW，不再燒額度。

## 5. 交接、副作用與品質門

- 交接信封：換手 brief 用固定欄位（目標／輸入／限制／已完成／待辦／
  成果／風險／下一棒能力／版本釘選）加 checksum，漏交接或截斷驗得出來。
- 副作用分級：無／唯讀／可逆寫入／不可逆／對外發送／付款刪除；
  紅燈級須核准（誰批＋範圍）與退路，對外發送先看全文再送。
- 品質門：成果分 A–D，P0／P1 至少 B、P2 可 C 人工修正；
  生產者不自驗，驗收附證據；硬性不合格（格式壞、截斷、幻覺、編數字、
  安全違規、模擬充真執行）直接 D，軟性退修只記分不觸發冷卻。
- 固定品質基準題集同題跨模型比較；HTTP 200 不等於品質合格。
- 驗收證據分級（「能編譯不算證據」）：證據強度要對齊改動類型，
  口頭宣稱與編譯通過只是最低一級。改命令列／腳本，跑真指令並留
  實際輸出；改介面，在執行中的軟體實際走完使用者流程，截圖或錄影
  與基準圖比對；改資料或狀態，讀回實際結果核對筆數與內容。
  專案還沒有測試時，先建行為地圖／驗收清單（核心流程、預期結果、
  邊界情況）讓驗收者照著逐項檢查，不憑感覺抽查。部署成功只證明
  檔案到了，不等於驗收通過：上線後複查要含重整後重走流程與同一
  動作重複操作兩次，第一次能用不代表第二次還能用。
- 重複錯誤四層修補：從退回／抓包紀錄定期找重複出現的錯誤，
  修補優先序由強到弱——架構（讓錯誤不可能發生）→ 型別／Lint／CI
  （提交時就紅燈）→ 測試（回歸案例擋下重演）→ 文字規則（寫進
  文件提醒）。文字提醒是最弱的最後一層，只能補前面三層擋不住的；
  只留一句「下次注意」等於沒修。這是 shift-left 的落地順序：
  抓到錯的當下就決定它該落在哪一層，而不是全部堆進規則文件。
- 任務狀態：QUEUED／RUNNING／VALIDATING／COMPLETED／RETRYING／
  NEEDS_REVIEW／FAILED；冪等鍵防重複交付，舊 attempt 遲到不得覆蓋新成果，
  完成前驗成果存在、可讀、非空。
- 退回（reject）語意要先確認：多數任務板 reject 是重新排隊重做，
  不是結案。過期舊題、已被換手接走的題，退回前先標明不重做並以
  0 分結案，否則會被自動 worker 撿回去重跑、無限循環待驗收。
- 工具缺金鑰設定時照換手鏈換人，不把金鑰搬到另一台機器湊數；
  缺席就誠實標缺席，作者欄不冒名。

## 6. 登記表、韌性與告警

- 模型能力登記表：能力標籤、執行類型（API／網頁人工／IDE／本地）、
  故障域、輸入上限、最後驗證日；無真資料的欄位留空，不編分數。
- 清單含時間戳與 TTL，逾期待重探，不沿用過期清單當健康證明；
  原子更新加舊版備份，探針失敗不覆蓋最後一份有效清單。
- 輕量 Orchestrator（非 Gateway、非服務）：本地依鏈／能力／上限／冷卻／
  故障域排候選，不燒額度；可故障注入演練第一棒倒下的接手順序。
  完整 Gateway 不做：單點故障與金鑰集中，收益不抵成本。
- 恢復：plan checkpoint 加 checksum；掃描卡住的任務轉重試或人工審查，
  不無限重試。備份加 manifest 校驗，還原先備份現況。
- 配置治理：改路由／配額／門檻先 lint（鏈引用、停用節點混入、故障域），
  變更可追蹤、可回滾。
- 告警要能轉處置：門檻加 runbook、去重冷卻；只輸出不自動外送，
  推播仍須使用者核准。

## 7. 架構凍結與收斂判準

- 不再擴充核心元件；小幅迭代只限模型替換、參數調校、Prompt 優化
  （須回歸測試）、監控改善。
- 新增元件須對應可重現故障場景；新增模型須有現有無法滿足的能力
  或獨立故障域價值；任何變更須可回滾。
- 驗收看測試紀錄：故障連鎖、長時間穩定、任務一致性、災難復原、
  品質回歸；沒有實際問題，不擴大架構。

## English summary

Split public and private model lists; route by capability; make the first
three fallback hops independent by provider, model family, ultimate provider,
and quota pool; watch cross-chain concentration and shared-backup congestion.
Govern with P0–P3 priorities and A/B/C resource pools, three-state circuit
breakers, retry budgets, handoff envelopes, side-effect levels, quality gates,
idempotent task states, a TTL-bound capability registry, backpressure,
checkpoint recovery, config linting, and alerts with runbooks. Grade
acceptance evidence by change type — compiling is not evidence: run the real
command and keep its output, walk the user flow in the running software with
screenshots against a baseline, and build a behaviour map first when a project
has no tests; a successful deploy still needs a post-deploy recheck with
reloads and repeated actions. Fix recurring errors in four layers, strongest
first: architecture, then types/lint/CI, then tests, and written rules last.
Prefer a lightweight local orchestrator over a full gateway. Once converged,
freeze the core architecture and iterate only against reproducible failures.

## 8. 實戰教訓（2027-01-01 三次故障）

規則寫對了，底層水管還是會漏。以下三件同一天發生、當天修復，
都已實測驗證：

- **模型會無預警消失，靠探針不靠公告**：主力免費模型某天回 404
  （目錄仍列著、function not found），數小時後自行恢復，是供應商
  免費層暫時故障而非下架；官方 EOL 頁只涵蓋自架產品，託管 API
  的移除不保證公告。修法：派工當下探針——候選鏈依序打 1-token
  請求選第一顆活的，結果快取數小時避免每派都探，換模型記 log
  供週復盤。備援鏈裡的模型必須實測活著，逾時或 404 的殭屍模型
  放進鏈裡等於沒有備援。每幾天探一次有空窗，派工當下探針零空窗。
- **排程回報指向要明寫，不靠預設**：整理/重建對話窗口後，指向
  已刪窗口的排程會失效；更隱蔽的是指向為空、靠系統預設投遞的
  排程，平常能跑、整理後最容易出事。修法：每個排程的投遞目標
  明寫；重建窗口的流程固定包含「查所有排程指向、改指向新窗口、
  空指向一併明寫」並驗證後才刪舊窗口。
- **長任務不要前景 SSH 死等**：兩輪平行派工到同一台主機，前景
  SSH 連線中途 Broken pipe，第一棒無交件被迫換手。修法：長任務
  背景執行、產出寫檔再輪詢；SSH 加保活（ServerAliveInterval）；
  斷線先查遠端產出檔是否已交件，再決定換棒，不直接判失敗重派。
