# Changelog

專案的詳細修改紀錄，依日期分組、時間順序排列。每筆附上 commit hash，可以用 `git show <hash>` 查完整 diff。

摘要版功能總覽請看 [README](README.md#功能)。

## 2026-12-31（手機版易讀）

- 手機（≤640px）放大小字與表格字、寬表格可左右滑、按鈕加大、輸入框 16px 避免 iOS 自動放大；桌機不變（issue #446）。

## 2026-12-29（持股區美化）

- 目前持股表數字欄靠右、等寬數字，上下對齊好比較；「差距」欄不再用紅綠色（低於目標不代表虧損），偏離超過 5% 改用粗體標示（issue #444）。
- 圓餅圖：粗白框改成跟卡片同色的細間隔（各主題都適用），圓環變細，個股配置中間顯示總市值（issue #444）。

## 2026-11-06（選單重新命名與分組）

- 大跌自動寄信（issue #441）：分批加碼計畫多一個「跌破每一階時寄信通知我」（預設開）。新排程 `check-dip-alerts.yml` 每小時檢查，跌破更深一階時寄信：該投入多少／累計／下一階、標的歷史同深度回復時間與 1／3 年後報酬、史上最深、整體持股未實現報酬。`dip_plans` 加 `alert_enabled`、`alert_level`（migration 0025，推斷階梯同步）；同一波每階只寄一次，回到第一階一半以內重置；改了標的或階段會重新計數。腳本開頭跑 `run_pending_migrations()`，不怕比部署早執行。

- 新增「分批加碼計畫」（issue #439）：設定標的（預設 QQQ）、預算、最多 3 個階段（離歷史高點跌幾 % 時投入預算幾成），存在新表 `dip_plans`（migration 0024，一人一筆）。顯示每階觸發價、金額、約可買股數、已觸發或還要再跌多少、歷史上同深度買進 1 年後報酬，以及全部執行後的平均成本。輸入驗證：門檻要一階比一階深、比例合計不超過 100%。選單放在「目標與規劃」。

- 跌幅歷史對照加上槓桿 ETF 風險檢查（issue #437）：持有 QLD／TQQQ／SSO／UPRO 時，摘要下方多一張卡片，列出佔總資產（含現金）比例、史上最深跌幅，以及標的指數再跌 10%／20%／30% 時估計跌幅 (1+x)^L − 1、金額、拖累總資產比例、之後回本要漲多少。註明這是平穩下跌的估計，實際震盪時每日重設槓桿會耗損更多。

- 跌幅歷史對照加上「史上最深跌幅」（issue #435）：每列多一欄資料裡最大的高點到谷底跌幅與年份（例如 QQQ 2000–2002 −83%），QQQ 文字多一句「現在的跌幅大約是那次的幾成」，QLD／S&P 500 的精簡段落也附上史上最深。

- 選單功能重新命名與分組（issue #433）：幾個名稱跟內容不符的改正，例如「貝塔調整建議」實際是依波動度反推的風險平價 →「風險平價配置」、「稅務效率分析」→「虧損節稅」、「批次比較」→「賣出批次試算（FIFO／HIFO）」、「高點回本風險」→「歷史套牢期間」、「大盤下跌模擬」→「壓力測試（Beta 推估）」、「持股歷史走勢」→「組合 vs 比較標的」、「帳戶價值與交易」→「帳戶淨值走勢」、「千倍股篩選」→「四因子成長股篩選」、「跌深時看長期」→「跌幅歷史對照」；其餘改得更精確（例如「技術指標（均線／RSI）」、「風險指標（波動／回撤／Beta）」）。區塊標題跟選單名稱一致。原本 3 組（「持股管理」一組就 19 項）改成 8 組：總覽與持股／損益與稅務／股利與現金流／目標與規劃／績效／風險與配置／提醒／市場與選股。

## 2026-11-05（總覽卡片）

- 手機版修正＋可加入主畫面（issue #431）：8 個頁面都少了 `<meta name="viewport">`，手機瀏覽器用約 980px 寬渲染再整頁縮小，所以所有字都很小、版面的手機斷點也從沒生效。補上後，頁首在手機上隱藏副標題與 3 個匯出按鈕並允許換行；負債表格包進橫向捲動容器（原本會把整頁撐寬）；「跌深時看長期」表格代號欄不換行。另外新增 `/static`（manifest、180／512px 圖示）與 iOS 主畫面設定，可以從手機「加入主畫面」當 App 開。

- 「跌深時看長期」改以 QQQ／QLD 為主要參考，S&P 500 保留（issue #429）：後端參考市場改成 QQQ → QLD → S&P 500 清單，持股裡已有的代號只下載一次。文字以 QQQ 為主（日常波動／回檔／修正／空頭判斷）；QLD 是 2 倍槓桿，不套階段文字，只列一段精簡數字並註明槓桿耗損與資料只從 2006 年起；S&P 500 也縮成一段。表格裡已經是持股的參考市場不重複列。

- 登入轉址檢查改寫成 CodeQL 認得的寫法（issue #426）：行為不變。第一版照 CodeQL 文件改成 `not urlsplit(x).netloc` 正向判斷，但 main 的完整掃描仍回報 #45；查 CodeQL 原始碼才發現目前 Python 規則根本沒有 netloc 檢查的 sanitizer，只認「跟常數比較」和「接在 `+` 右邊（前綴由程式決定）」。最後改成通過檢查後回傳 `"/" + cleaned[1:]`，字串跟原本完全相同。

- 頂端統計卡片新增「已實現損益（累計）」（issue #424）：原本只有未實現損益，已實現要捲到下方區塊才看得到。數字跟下方「累計已實現損益」同一個來源，附賣出筆數，點了跳到明細；沒有賣出紀錄時不顯示。

## 2026-11-04（CodeQL 掃描結果修正）

- 登入轉址檢查補強（issue #419）：上一版只擋 `//` 與 `/\` 開頭，但瀏覽器會刪掉網址裡的 tab／換行、也把 `///host` 當外部網址，所以 `/\t/evil.com` 這類寫法還是能導到外部。改成 `_safe_next`：先照瀏覽器的方式清掉 tab／CR／LF、把 `\` 換成 `/`，再用 `urlsplit` 確認沒有 scheme／host 且不是 `//` 開頭，否則回首頁。測試涵蓋 8 種繞過寫法。

- 「跌深時看長期」的未實現報酬改用跟「現價」同一個價格計算（issue #421）：原本現價是 Yahoo 最新收盤、未實現卻是 Firstrade 快照當下的市值，兩個時間點不同會互相矛盾（例如成本低於現價卻顯示虧損）。現在用 `現價 × 股數 / 成本 − 1`，Yahoo 抓不到價格的才退回快照市值；整體未實現用同一套數字加總。

- 修正 CodeQL 第一次掃描抓到的問題（issue #419）：登入後的 `next` 轉址原本只檢查 `/` 開頭，`//evil.com`、`/\evil.com` 會被瀏覽器當成外部網址（open redirect，可拿來做釣魚連結），現在一併擋掉並補測試；本機開發 owner 的預設密碼不再印進 log；6 個 GitHub Actions workflow 明確宣告 `permissions: contents: read`。`auth.py` 的「弱雜湊」為誤報（SHA-256 只是 bcrypt 前的 prehash），在 GitHub 上標記為 false positive。

## 2026-11-04（跌深時看長期）

- 新區塊「跌深時看長期」（issue #417）：`domain/analytics/steady.py` 一次抓 S&P 500（`^GSPC`）跟全部持股的完整歷史（CASH 列不算），算現價離歷史高點的跌幅、歷史上「至少跌這麼深」的日子之後 1 年／3 年報酬中位數與上漲機率（樣本不到 20 天不顯示），以及過去每段已結束跌勢從第一次跌到這個深度到收盤回到前高的天數（同一段跌勢只算一次）。持股另列平均成本、未實現報酬、回本所需漲幅。上方文字依大盤跌幅（<5%／5–10%／10–20%／20%+）跟整體賺賠（≥30%／≥0／≥−15%／更深）切換版本，點名跌最深的持股，附 6 個檢查項目跟可輪換的一句話。`/api/steady`、`tests/test_steady.py`，放在「蒙地卡羅模擬」下面。

## 2026-10-30（進場檢查：五星評分）

- 進場檢查加上 1–5 星「進場評分」（issue #414）：`entry_score` 對 1 個月／3 個月／1 年區間位置、RSI 超買超賣、歷史類似位置的上漲機率 vs 基準（差 5pp 以上）各給 ±1，`stars` 換成星等（≥4→5、≥2→4、−1～1→3、≥−3→2、其餘 1），每一項理由都列出來。偏高／中性／偏低改由星等決定，不再另外投票，兩者不會矛盾（RSI 超買單獨一項不再直接判定偏高）。表格下方加上目前位置／距離高點／相對區間均價的說明。

## 2026-10-30（進場檢查：回頭看過去的買進）

- 進場檢查可以回頭看某筆買進（issue #412）：區塊下方列出最近 10 筆 `BOUGHT`（`/api/entry-check/recent-buys`），點一下用 `check_entry(symbol, as_of, buy_price)` 重算——股價只用到買進那天（不偷看之後的資料）、區間位置用實際成交價，另附買進至今報酬。成交價可能超出當時收盤區間（盤中高低），區間位置改為夾在 0–100%。

## 2026-10-29（進場檢查）

- 新區塊「進場檢查」（issue #410）：加碼前輸入代號，抓最新股價（`Ticker.history` 10 年日線，盤中最後一列是即時價），列出 1 個月／3 個月／1 年／5 年各自的區間高低、目前位置（前／後 20% 標偏高／偏低）、距離高點、相對區間均價，加 RSI(14)。歷史對照：過去 10 年相對 200 日均線乖離跟今天差 ±5pp 以內的日子，之後 3 個月報酬中位數與上漲機率 vs 所有日子。規則式總結：1M／3M／1Y 有兩個以上偏高或 RSI ≥ 70 為偏高，對稱判斷偏低，5 年不投票。`domain/analytics/entry_check.py`、`/api/entry-check`、`tests/test_entry_check.py`，放在「個股資訊查詢」下面。

## 2026-10-22（千倍股評估）

- 新增「千倍股評估」（issue #408）：在 Claude Code 執行 `/moonshot-eval <代號>`（`.claude/skills/moonshot-eval/`），依百倍股（Phelps、Mayer）、成長股（Fisher）、十倍股（Lynch）、護城河（Buffett、Munger）四個學派各給 1–5 分，附 3 個風險與摘要。不用 API key，評估在 session 裡做（ADR 0002）。`scripts/moonshot_eval.py fetch` 從 yfinance 抓數據，新算 ROIC 近似值、3 年營收年化成長、內部人持股，基本資料抓不到就中止；`save` 驗證判斷（分數 1–5、Lynch 類型、剛好 3 個風險、摘要 ≤100 字）後由程式算總分與資料信心度，寫進新表 `moonshot_evaluation`（migration 0023，每次一筆）。數字只由後端提供（ADR 0001）。「個股資訊查詢」顯示最新評估與歷史，僅站長可見（`/api/moonshot-evaluations` 非站長回 403）。
- 千倍股篩選表格的「分數」欄改名「通過項數」，與評估的「學派分數」「總分」區分；代號可點，跳到個股資訊查詢。用詞見新的 `GLOSSARY.md`。

## 2026-10-15（資金流：配息改用稅後金額）

- 資金流的「累計配息」原本加總 `DIV` 的稅前金額，30% 非居民預扣稅沒進帳戶卻算在「留在帳戶」裡（issue #406）。改用稅後金額，畫面標示「累計股利（稅後）」。預扣稅解析（`withheld_tax`）移到 `domain/income/dividends.py`，與帳戶價值與交易共用。股利追蹤、海外所得試算維持稅前金額（申報用稅前）。

## 2026-10-15（帳戶價值與交易：股息預扣稅與重複紀錄）

- 「帳戶價值與交易」還原的現金比實際多約 $101（issue #404）。對照真實交易紀錄有兩個原因：Firstrade 的 `DIV` 是稅前金額，30% 非居民預扣稅只寫在描述尾巴（`NON-RES TAX WITHHELD $2.09000`）；另外自 2026-09 起每筆股息還有一筆融資子帳戶的 `OTHER` 鏡像紀錄（同日期、標的、金額）。重播現在會扣掉描述裡的預扣稅，並跳過與某筆 `DIV` 完全相同的 `OTHER`；電匯退款、融資互轉等其他 `OTHER` 照舊計入。`all_transactions` 多帶 `description`。股利追蹤、海外所得、資金流只看 `DIV`，維持稅前金額不變。

## 2026-10-15（持股歷史走勢不再被晚上市的持股截斷）

- 持股歷史走勢選的開始日早於某檔持股第一天有股價時，整張圖會被截到那天才開始（issue #402）。`portfolio_value_history` 改成逐日串接報酬：每天只用前後兩天都有股價的持股算報酬，晚上市的持股從有股價那天起才算進去，加入當天不會有假跳升；整條曲線錨定在最後一天的實際市值，全部持股都有股價的期間數值跟原本完全一樣。績效報告的期間報酬一併受惠。`close_prices()` 不變（期間 XIRR、歸因仍需全部對齊）。

## 2026-10-15（帳戶價值與交易）

- 新區塊「帳戶價值與交易」（issue #400）：用 `transactions` 一天一天重播，還原每天實際持股 × 收盤價＋現金的帳戶總價值，加上累計投入虛線；▲／▼ 標出每次買進／賣出（同一天合併，tooltip 列標的、股數、金額、賣出的已實現損益）。可切換單一持股看市值與平均成本法總成本，選單包含已賣出的標的。股價用 `auto_adjust=False`（依拆股調整、不依股息調整，股息另外算進現金），拆股前的交易股數依 yfinance 拆股紀錄換算。現金正負號依交易類型決定，不信任 `amount` 的符號（入金在不同來源正負號不一）。還原結果跟最新快照的股數或 `CASH` 對不上、現金曾為負、抓不到股價時列出警告。捲到區塊才載入、不做快取。`seed_demo_data.py` 補上 AAPL／VOO 各一筆買進和一筆出金，讓假交易紀錄重播後剛好對上假持股與現金。

## 2026-10-13（重拍 README 截圖）

- 這一輪改了好幾個畫面，截圖還是舊的（issue #398）：總覽、目標達成進度、再平衡建議金額、已實現損益、持股筆記、負債（信貸）六張重拍並更新圖說。`scripts/seed_demo_data.py` 補上完全賣光的標的（VT，讓持股筆記有「已賣出」分組）、兩筆新台幣負債（一筆填年期、一筆由月付款反推）、目標的定期定額跟年終投入；用丟棄式 sqlite 加清空 `FT_*` 啟動，截圖裡只有假資料。

## 2026-10-13（修正沒有 alembic_version 的最新結構 DB 啟動崩潰）

- `_infer_untracked_revision` 最後一行寫死「結構已符合 head = 0018」，但 0019 到 0022 加了欄位後沒更新推論梯子，沒有 `alembic_version` 表、結構卻已是最新的 DB（`seed_demo_data.py` 用 `create_all` 建的 demo 庫、全新本機庫）啟動時會被 stamp 成 0018 再重跑 0019，因 duplicate column 崩潰（issue #396）。補上 0019 到 0022 的推論梯級，`tests/test_migration_infer_head.py` 涵蓋最新結構與三個中途梯級。正式庫已有 `alembic_version`，不受影響。

## 2026-10-13（README 拿掉破折號）

- README 裡 16 處「——」依語境換成「，」或「：」（issue #394），文字內容沒有其他變動。

## 2026-10-08（持股筆記上方顯示即時數據）

- 筆記是自由文字，裡面寫的 PE、分析師目標價、「現價 +x%」是當時的快照會過期（issue #392）。不動筆記文字，改在每檔目前持股的筆記上方多一行「目前數據」：現價、持有均價與報酬、佔比／目標、PE、PEG、ROE、營收成長、分析師目標價與空間、Beta，附基本面快取日期；缺資料的欄位（ETF 沒有 PE 等）不顯示。`note_metrics.build_note_metrics` 用最新持股快照 + 基本面快取算，沒有新增任何外部 API 呼叫。已賣出的標的沒有持股，不顯示這一行。

## 2026-10-08（持股筆記列出已賣出的標的）

- 持股筆記區塊原本只列目前持股，賣掉的標的（或有筆記但已清倉的）看不到也改不了（issue #390）。現在目前持股後面多一組「已賣出」：有賣出紀錄或有筆記但目前沒持有的代號，附最後賣出日與累計已實現損益，同樣可編輯、有歷史版本（`sold_positions`，最近賣出的排前面）。

## 2026-10-07（負債年期可輸入）

- 負債表單新增「年期（年）」（issue #388，migration 0022 `term_months`）。只填年期時月付款用等額本息公式自動算（`payment_for_term`）；兩者都填以月付款為準、年期照填顯示；只填月付款則維持由月付款反推。編輯時年期也會帶回表單。

## 2026-10-07（負債可編輯）

- 負債表格每列加「編輯」（issue #386）：資料帶回上方表單（原幣別、原金額），按「儲存」更新同一筆，可「取消編輯」。`POST /api/liabilities` 多帶 `liability_id` 就是更新，沿用同一套驗證；`Repositories.update_liability`。

## 2026-10-07（淨資產卡片移到統計列最後）

- 頁首「淨資產」卡片從第二張移到最後一張，負值改顯示 `-$2,639`（原本 `$-2,639`）（issue #384）。

## 2026-10-07（負債改以台幣保存、台幣呈現、顯示年期）

- 負債（信貸）新增 `currency` 欄位（migration 0021，既有資料預設 USD）。台幣負債的本金/月付款以台幣原樣保存，不再在輸入當下換成美金凍結（issue #382）；淨資產卡片與利差比較用最新 USD/TWD 參考匯率即時換算（`balance_in_usd`）。表格一律用 NT$ 呈現（美金存的舊資料用最新匯率換算），新增「年期」欄（總期數、剩餘期數，`loan_term_months` 由攤還表推算；月付款不夠付利息則顯示警示）。

## 2026-10-07（負債幣別預設改新台幣）

- 負債（信貸）表單的幣別預設從 USD 改成 TWD（issue #380）；仍用最近一次同步的 USD/TWD 參考匯率換算成美金後記錄。

## 2026-10-07（報酬率改用淨入金為基準）

- 頁首「報酬率」原本是 (總市值 − 持股成本) ÷ 持股成本，賣出獲利跟股息變成現金後成本等於金額，不再計入（issue #378）。改成 (總市值 − 淨入金) ÷ 淨入金（淨入金 = DEPOSIT − WITHDRAWAL，`xirr.net_deposits`），卡片附註淨入金金額；沒有入金紀錄或 flex 模式時維持舊算法。「未實現損益」數字不變。

## 2026-10-07（修正已實現損益重複計算同一筆賣出）

- Firstrade 對同一筆成交先回傳當天版（description 是證券名稱、amount 未進位），隔天回傳結算版（大寫全名 + `S/D: 日期`、amount 進位到分），`Transaction.make_id` 因為雜湊含 description/amount 把它們當成兩筆，已實現損益翻倍（issue #376，PLTR/VOO/VT 2026-10-06）。`save_refresh` 對 BOUGHT/SOLD 另用 帳號/日期/買賣/代號/股數/價格 判斷重複並跳過（`trade_already_recorded`）；migration 0020 清掉既有重複列（保留最早抓到的一列）。

## 2026-10-06（修正「保留」只擋賣出、仍會加碼）

- 新資金查詢勾選「保留」的標的原本只保證不賣，目標高於現值時還是會建議買進（issue #374）。改成整檔凍結在現有市值（不買也不賣），其餘標的分剩下的資金。

## 2026-10-06（目標達成進度可輸入定期定額與年終投入）

- 目標追蹤新增兩個選填欄位（issue #372）：每月定期定額、年終投入（每年 2 月入帳一次）。存在 `investment_goals`（migration 0019，nullable，NULL = 沒填）。兩格都空沿用「依過去入金推算」；填任一格就取代推算（沒填的視為 0），避免重複計入。推估曲線、達標日期（`goal_tracking._values_by_month` 逐月模擬）與蒙地卡羅達標機率（`lump_contributions`）都帶入。年終用「兩個步進之間有沒有跨過 2/1」判斷，因為 30.4375 天的步進會整個跳過短的 2 月。

## 2026-10-06（新資金再平衡可保留不賣的標的）

- 新資金查詢每列加「保留」勾選（issue #370）：勾選的標的不賣出（目標低於現值就凍結在現值），其餘標的按目標比例分配剩下的資金，整體盡量貼近目標；做完後佔比改用實際市值計算。`build_rebalance_plan` 加 `keep` 參數，`/api/cash-deployment` 加 `keep`（逗號分隔）。

## 2026-10-06（新資金再平衡補回現金列）

- 持股裡已有 CASH 時（issue #368），新資金查詢的總市值含現金、目標加總 100%，但表格不列 CASH：目前佔比加不到 100%，現金也被悄悄花掉。`build_rebalance_plan` 加 `include_cash` 參數，新資金查詢補一列 CASH（目標 0%，顯示「動用 $X 現金」）；主表維持現狀。

## 2026-10-03（千倍股篩選：PEG 自算、金融股分流、獲利品質 flag、ticker 存活檢查）

- 人工核對 25 檔全市場搜尋結果後（issue #366），發現現有 4 維度篩選有系統性問題：PEG 信任資料源（常是 null 或失真）、毛利率對金融股（銀行/放款/REIT/保險/資產管理）無效、獲利品質不分（業外/稅務利益灌水）、沒排除不活躍/下市的 ticker。都用 `fetch_fundamentals()` 同一次 `get_info()` 呼叫本來就有的欄位（`operatingMargins`/`netIncomeToCommon`/`totalRevenue`/`forwardEps`/`trailingEps`/`regularMarketTime`），不用多打任何新 API：PEG 改自算（本益比／自算 EPS 成長率，任一不是正數直接判不通過）；金融股（依 sector 或毛利率 ≈100% 判定）改用 ROE/P-B 當替代的獲利能力指標；新增「提醒」欄顯示不影響分數的 flag（營業利益為負、淨利遠高於營業利益、分析師預期獲利放緩、數值貼近門檻邊界）；報價太久沒更新的代號直接排除，不計分、不顯示（但缺資料不當作確認不活躍，避免連帶藏起還沒刷新快取的其他持股）。原規格裡需要完整損益表（稅前淨利/所得稅）或股數歷史（YoY 稀釋）的幾項這次沒做，會重新遇到 Render 連不到 Yahoo 的問題，先不做近似值

## 2026-10-03（修正千倍股全市場搜尋沒有真的依市值排序）

- 使用者人工核對全市場搜尋結果後發現順序接近字母排列，不是文件宣稱的「依市值大到小排序」（issue #364）。根因：`market_screen_symbols()` 確實向 Yahoo 要求市值大到小排序，但 `rank_moonshot_candidates()` 的排序鍵是 `(-score, symbol)`，候選股本來就都通過全部 4 項（同分），字母序 tiebreak 把市值順序整個蓋掉；快取讀取路徑也有一樣的問題。拿掉字母序 tiebreak，改成穩定排序保留輸入順序；`moonshot_market_screen_cache` 資料表新增 `rank` 欄位記錄寫入順序，讀取時依 `rank` 而不是 `symbol` 排序

## 2026-10-03（千倍股篩選結果加上公司名稱/產業介紹）

- 使用者反應查詢結果一串不熟的代號看不懂是什麼公司（issue #362），尤其全市場搜尋常常掃出沒聽過的小型股。`fetch_fundamentals()`／`FundamentalsCache` 本來就有抓 `longName`/`sector`/`industry`，`rank_moonshot_candidates()` 直接把這幾欄帶出來，不用多打 API；表格新增「公司」欄顯示名稱＋產業別。`moonshot_market_screen_cache` 的讀寫也一併存這幾欄，確保退回排程快取時一樣看得到公司介紹

## 2026-10-02（千倍股全市場搜尋：Render 連不到 Yahoo 時退回排程快取）

- 使用者回報全市場搜尋在 Render 上顯示「全市場篩選失敗：HTTP Error 401:」，看起來像功能壞掉（issue #360）。原因：yfinance 的 `EquityQuery` screener 跟抓個股基本面走同一個有驗證的 session，Render 連不到 Yahoo 時這裡也會被擋，不是只有個股基本面會被擋。做法跟既有的 `FundamentalsCache` 一樣：新增 `moonshot_market_screen_cache` 資料表（不是 user-scoped，整批取代不是逐檔更新）、`scripts/refresh_moonshot_market_screen.py` + `.github/workflows/refresh-moonshot-market-screen.yml`（每 6 小時跑一次），即時掃失敗時自動退回這份快取，畫面上標明「這是快取，不是這一刻的即時資料」；兩邊都沒有時才顯示清楚的錯誤訊息，不再是原始的 `HTTPError` 字串。順手把 `_score_symbols_with_fundamentals` 從 `app/interface/http.py` 搬到新的 `app/application/moonshot.py`，讓即時查詢跟排程腳本共用同一套邏輯

## 2026-10-02（負債/信貸支援新台幣輸入）

- 使用者回報：樂天信貸的本金/月付款是新台幣，但這個功能只能填美金（issue #358）。本金跟月付款比照現金加碼／儲蓄率等既有功能的做法，新增幣別選單，選 TWD 時用最近一次同步時存的參考匯率自動換算成美金再送出，換算後金額顯示出來供核對；組合內部（含未償還餘額）繼續一律用 USD 追蹤，沒有可用匯率時擋下來提示改用 USD

## 2026-10-01（千倍股篩選新增「全市場搜尋」）

- 使用者回報（issue #356）：千倍股篩選只能評分自己整理的清單（自選股/持股/Firstrade 清單），但原本的需求是「根據最新的狀況找到所有股票裡符合條件的」，應該要能掃全市場，不是只能套在自己的清單上。查了 yfinance 的 `EquityQuery` screener，發現它實際支援這次篩選用到的所有欄位（`grossprofitmargin.lasttwelvemonths`、`intradaymarketcap`、`totalrevenues1yrgrowth.lasttwelvemonths`、`pegratio_5y`），可以把四項門檻直接組成一個查詢丟給 Yahoo 的伺服器端篩選，不用自己抓全市場報價回來算。新增 `market_data.screen_equities()`（唯一 import yfinance 的地方，同既有慣例）跟 `moonshot.market_screen_symbols()`，新增 `/api/moonshot-market-screen` 端點，清單下拉選單多一個「全市場搜尋（符合全部 4 項）」選項。實測：3 秒內掃出真實的 4/4 候選名單（DHT、HASI、SEZL 等），確認可行

## 2026-10-01（千金股篩選改名千倍股；分清楚「沒資料」跟「0 分」）

- 使用者回報兩點（issue #354）：① 改叫「千倍股」，不要用「千金股」（台股特定用語）；② 查詢結果一片「－」看不懂是怎麼回事——這其實是 Render 連不到 Yahoo 即時 API，又剛好是第一次查這些代號（還沒被任何人查過、沒有快取可退回）時會出現的正常狀況，之前完全沒有說明，看起來就像功能壞掉。改名全站生效（`千金股` → `千倍股`）；表格補上「尚無資料」跟真的 0 分（四項都套進去算出來未通過）的視覺區分，沒資料的列加上提示文字說明原因（已排入排程重新整理，稍後再查通常就有）；說明段落的 ①②③④ 改成每項各自一行，不要擠在同一段落裡

- 稽核 README 時發現（issue #352）：持股基本面分析的「毛利率」欄位實際讀的是 `profitMargins`（淨利率），AAPL 實測毛利率 48.7% vs 淨利率 27.6%，差距很大會誤導使用者。改讀千倍股篩選（issue #348）新增的真正 `grossMargins` 欄位。個股複利體質檢查清單的「獲利能力：毛利率為正」檢查則是標籤文字錯了（這裡檢查淨利率 > 0 才有意義，毛利率 > 0 幾乎所有公司都會過），改標籤成「獲利能力：淨利率為正」，資料來源不變

## 2026-10-01（新增「千倍股篩選」功能）

- 使用者提供實證資產定價／企業金融學文獻的篩選框架，要求實作「尋找千倍股」功能（issue #348）：新增 `app/domain/screening/moonshot.py`，套用四個跟長期超額報酬相關的維度做二元篩選——① 獲利能力護城河（毛利率 > 40%，對應 Novy-Marx gross profitability／Fama-French RMW 因子）、② 盈餘/營收動能（YoY 成長 > 20%，原文獻用 3~5 年 CAGR，這裡用 yfinance 能拿到的 YoY 當代理指標）、③ 輕資產小股本（市值 < 50 億美元，原文獻的台股「股本 < 20 億元」換成美股市值代理門檻）、④ 估值溢價（PEG 介於 0~2，原文獻同時要求高研發費用佔比，這裡沒有該資料故省略）。分數是通過幾項（0~4），缺資料的維度一律算未通過，不是連續分數
- `fundamentals_cache` 新增 `grossMargins` 欄位（migration `0015`）支撐第一個維度
- 同時實作使用者要求的清單切換功能：新增 app-local 的「自選股」清單（`watchlist_symbols` 表，純本機記錄，不寫回 Firstrade），以及唯讀讀取 Firstrade 帳號裡既有清單的功能（`firstrade.watchlist.Watchlist`，`app/infrastructure/firstrade_client.py` 新增 `fetch_watchlists()`/`fetch_watchlist_symbols()`，即時查詢不快取）。新畫面「千倍股篩選」可以切換套用在：我的自選股／目前持股／任一個 Firstrade 清單

## 2026-10-01（FIRE 進度：說明預期實質報酬率跟儲蓄率）

- 使用者截圖回報（issue #346）兩個看不懂的地方：「預期實質報酬率（選填）」不知道要填什麼（沒說是小數、沒解釋「實質」是什麼意思）；「儲蓄率（儲蓄 ÷ (儲蓄+年支出)）」不知道這個「年支出」是哪來的，要自己往上滑對照表單。表單下方補一段說明（小數格式 0.05 = 5%，「實質報酬率」＝扣通膨後的年化報酬率，給歷史名目/實質報酬區間參考）；儲蓄率卡片標題直接帶入使用者填的年支出金額

## 2026-10-01（新資金再平衡的總市值拆成台股/美股/合計）

- 使用者回報（issue #344）：目標配置裡可能同時有美股（Firstrade 實際持有）跟台股（手動輸入的目標，例如 00631L），「加碼後總市值」單一數字看不出台股跟美股各多少。代號數字開頭（0050、2330、00631L...）視為台股、其餘視為美股——沒被 Firstrade 實際持有過的目標代號從沒被 yfinance 查過，`FundamentalsCache` 不會有 currency 可用，只能用代號命名慣例判斷。台股金額用既有的 USD/TWD 參考匯率換算成新台幣顯示，沒有可用匯率時退回顯示美金並註明；美股跟合計維持美金

## 2026-10-01（新資金再平衡補上做完後的市值/佔比/總市值）

- 使用者回報（issue #342）：上一則把「加碼後佔比」欄拿掉之後（覺得跟目標佔比重複），看不出做完以後的新佔比，也看不出加碼後總市值多少。補回來：`/api/cash-deployment` 回應多一個 `new_total`（現有總市值 + 這筆新資金），表格上方直接列出「加碼後總市值」；每一列也補上「做完後市值」欄（`p.target_value`），跟重新加回的「做完後佔比」欄並排在「目標佔比」旁邊，不用使用者自己心算

## 2026-10-01（新資金再平衡改成完整買賣，不只加碼）

- 使用者回報：目標設為 0% 賣掉之後（見下一則 issue #338），發現這個「有新資金加碼」的再平衡查詢還是只會買、不會動其他過重的持股（issue #340）。原本 `suggest_cash_deployment()` 是刻意設計成「只加碼不賣出」的輕量版本，只把目標 0% 的標的當特例賣出；現在直接拿掉這個限制——`app/domain/portfolio/advice.py` 的 `build_rebalance_plan()` 加上 `extra_cash` 參數，把新資金併入總市值再算目標，跟完全不加碼時同一套邏輯，一定會剛好落在目標佔比（不再是「盡量按落差比例分配」的部分填補）。`suggest_cash_deployment()` 整個檔案跟著刪掉，兩種情境現在共用同一個函式。UI 拿掉了不再準確的「不想賣出任何持股」文案，跟著也拿掉了變得多餘的「加碼後佔比」欄（現在一定等於目標佔比）

## 2026-10-01（閒置現金加碼支援賣出歸零標的）

- 「只有一筆閒置現金」加碼查詢：目標設為 0% 但仍持有的標的，現在會建議全數賣出，賣出的錢併入這次要分配的現金一起分配給其他標的（issue #338）。之前這個輕量版本只會買不會賣，目標歸零的標的只會顯示「-」被晾在一邊，跟上面完整版「再平衡建議金額」表格（早就支援目標 0% 全數賣出）不一致——`app/domain/portfolio/cash_deployment.py` 補上同樣的邏輯

## 2026-10-01（目標配置支援拖曳排序）

- 目標配置新增拖曳調整順序（issue #336，使用者截圖回報）：`target_allocations` 新增 `sort_order` 欄位（migration `0014`，backfill 既有資料），每列左側加拖曳手把，用 Pointer Events 實作（不是 HTML5 native drag-and-drop）滑鼠/觸控都能拖，`POST /api/targets/reorder` 寫回順序。過程中意外抓到一個既有 bug：Jinja2 的 `tojson` filter 預設 `sort_keys=True`，會把所有 `| tojson` 的 dict 都強制字母排序，導致 `sort_order` 存進 DB 也沒用——每次重新整理頁面都被排回字母順序。全域關掉這個 policy 修正（`templates.env.policies["json.dumps_kwargs"]`）

## 2026-09-30（資金流圖補上文字統計）

- 資金流 Sankey 圖補上文字統計（issue #334，使用者截圖回報）：股利/提領相對總入金很小的帳戶，流向圖會收斂成幾乎只有一條線，資訊量很低、數字要 hover 才看得到。API 其實本來就有回傳 `total_deposits`／`total_dividends`／`total_withdrawals`，前端卻只用了 `flows` 畫圖，完全沒用上這三個數字——補上一排文字統計（總入金／累計股利／已提領／留在帳戶），不管流向圖本身多簡單，數字一眼就看得到

## 2026-09-30（現金加碼支援 TWD）

- 「只有一筆閒置現金」加碼查詢新增幣別選單（issue #332）：可以直接輸入新台幣，用最近一次同步時存的 USD/TWD 參考匯率（跟頁首「總市值 (TWD)」卡片同一來源，不用再打一次匯率 API）自動換算成美金再查詢，換算後金額顯示出來供核對。沒有可用匯率時擋下來提示改用 USD，不會悄悄用錯的數字算

## 2026-09-30（槓桿成本比較）

- 新增槓桿成本 vs 報酬比較（issue #330）：信貸投資追蹤系列的第二張單，重用 #326 的攤還數學算未償餘額。新檔 `app/domain/liabilities/leverage.py`（純函式 `weighted_average_rate()` 用未償餘額加權平均多筆信貸利率——不是單純算術平均，已還清的負債不會繼續拖累平均數；`leverage_spread()` = 投組 XIRR － 加權平均利率）、`app/application/liabilities.py`（`liability_summary()` 用例，取代 `/api/liabilities` 端點原本只算餘額的簡化版本，獨立計算 XIRR，跟 `goals.py` 既有的做法一致，不是新的不一致）。「負債（信貸）」畫面新增一組 stat：加權平均信貸利率／目前投組 XIRR／利差，正值綠色「槓桿在賺」、負值紅色「槓桿成本高於報酬」，缺任一數字就不顯示這組卡片

## 2026-09-30（README 截圖補完）

- 補上「再平衡建議金額」的「只有一筆閒置現金」子功能截圖——之前只有主表格有截圖，這個子功能存在以來從沒被截過圖，剛好搭配 #322 顏色修正一起補上，畫面正確顯示漲綠跌紅。全面掃過一輪：用程式比對 `dashboard.html` 的 `include` 清單跟側邊選單的 `href`，確認全部 41 個功能區塊都有對應連結（沒有再漏掉第二個）；也確認 README 裡引用的每張截圖檔案都存在、`docs/` 裡沒有沒被引用的孤兒檔案

## 2026-09-30

- 新增負債（信貸）追蹤 + 淨資產卡片（issue #326）：這是信貸投資追蹤系列功能的地基，後續槓桿成本比較、還款攤還表、淨資產歷史走勢會重用同一套攤還數學。新表 `liabilities`（migration `0013_liabilities`），新檔 `app/domain/liabilities/amortization.py`（純函式：`remaining_balance()` 用標準攤還公式算某天的未償餘額、`amortization_schedule()` 算完整月付款明細，兩者交叉驗證過一致；月付款不夠付當期利息的負攤還邊界情況會停止並標記，不會無限循環或算出負本金）。頁首「淨資產」卡片 = 總市值 － 所有負債未償餘額加總，只在有登記負債時顯示，沒有負債的人畫面不變。順便補上 #321（配置偏離提醒）漏掉的側邊選單連結——功能本身一直是好的，只是選單點不進去

## 2026-09-29（Render 部署修復）

- 修正 Render 部署持續失敗（issue #324）：`requirements.txt` 補上 `psycopg[binary]`（v3）。Deploy log 顯示 `ModuleNotFoundError: No module named 'psycopg'`——SQLAlchemy 載入的是 `dialects/postgresql/psycopg.py`（v3 dialect），代表 Render 的 `DATABASE_URL` secret 是 `postgresql+psycopg://...` 格式，但 `requirements.txt` 從 multi-user step 1（#139）以來只裝了 `psycopg2-binary`（v2），兩者對不上。服務因此卡在 5 天前最後一次成功部署的舊版本，完全沒吃到後續合併的所有功能（含這次的目標達成機率、配置偏離提醒）。不是這次功能 PR 造成的——`requirements.txt` 最後一次改動是 #302，這個 mismatch 已經存在超過 5 天，只是沒人重新部署過才沒被發現

## 2026-09-29（bugfix）

- 修正「只有一筆閒置現金，該加碼哪些？」表格的「加碼後佔比」顏色邏輯（issue #322，使用者截圖回報）：原本用「加碼後佔比是否幾乎等於目標佔比」決定要不要上綠色，沒有反映「比目前佔比是漲還是跌」——沒分到這筆加碼的標的（因為已經在目標之上被算法跳過），會因為總市值變大而被稀釋、佔比實際下降，卻顯示白色看不出來。改成重用既有的 `posNegClass` 共用函式（`new_weight - current_weight`），漲用綠色、跌用紅色、打平用白色

## 2026-09-29（配置偏離提醒）

- 新增配置偏離提醒（issue #320）：重用「價格提醒」（issue #18）已經接好的排程機制，但改成監控「目前配置 vs 目標配置」偏離超標。跟價格提醒的關鍵差異——價格提醒是一次性事件（漲過/跌破一次通知就永遠不再觸發），配置偏離是持續狀態（超標、被再平衡修正、之後可能再偏離），沿用「觸發後永遠不重置」的設計會讓這張單子在第一次再平衡之後就失效。新表 `allocation_alerts`（migration `0012_allocation_alerts`），新檔 `app/domain/notifications/allocation_alerts.py`（純函式 `alerts_to_check`，同時回傳「要觸發的」跟「要重置的」兩個清單）、`scripts/check_allocation_alerts.py`（排程：重用 `advice.compute_allocation()` 純計算，不用打 yfinance，比價格提醒的排程便宜）、`.github/workflows/check-allocation-alerts.yml`（每小時跑一次，同一組 SMTP secrets）

## 2026-09-29

- 目標達成進度追蹤補上蒙地卡羅達標機率（issue #318）：`app/domain/analytics/monte_carlo.py` 抽出共用的 `_bootstrap_values()`，`simulate_paths()`（既有的月度分位數扇形圖）跟新的 `probability_of_reaching_target()` 共用同一套重抽機制，行為完全沒變（`tests/test_monte_carlo.py` 的既有斷言含 determinism 都原封不動通過）。新函式支援可選的 `monthly_contribution`，模擬時把定期定額也算進去——不然對有持續入金習慣的人，機率會比實際情況悲觀。`app/application/goals.py` 串接：從 snapshots 算出 symbols/weights 餵給模擬，結果併入 `/api/goal` 回應的 `monte_carlo_probability` 欄位，`goal.html` 新增一張 stat 卡片顯示

## 2026-09-23（晚間）

- 新增價格提醒（issue #18）：新表 `price_alerts`（migration `0011_price_alerts`），畫面可以新增/刪除「標的 + 方向（漲過/跌破）+ 目標價」。新檔 `app/domain/notifications/price_alerts.py`（純函式 `alerts_to_trigger`，靠 `triggered` 欄位去重，同一次觸發不會重複通知）、`scripts/check_price_alerts.py`（排程腳本：抓所有使用者未觸發提醒對應的標的，同一檔標的不管幾個人設了提醒都只抓一次價格，觸發後標記＋寄信）、`.github/workflows/check-price-alerts.yml`（每小時跑一次）。沿用 issue #17 已經接好的 `mailer.py`/`SMTP_*` secrets，不需要新的通知管道

## 2026-09-23（bugfix）

- 修正夜間模式下兩個圖表的文字看不清楚：持股風格箱九宮格的文字色固定用 `weight/maxWeight > 0.5` 猜門檻、其餘一律 `inherit`——但格子背景是固定的白→紫漸層（跟目前是深色或淺色主題無關），淺色格子在夜間模式套用淺色系「inherit」文字就整個看不見。改成直接算混色後背景的實際亮度（luminance）來選黑/白字，不用猜的。資金流 Sankey 圖同一批問題：`chartjs-chart-sankey` 的節點標籤預設黑色文字，沒有吃到 `_shared.html` 裡全域設的 `Chart.defaults.color`，一樣在深色卡片背景上看不見，補上明確的 `color` dataset 選項

## 2026-09-23

- 新增每日摘要 Email（issue #17）：管道選 Email，因為站台已經接了 `mailer.py`（stdlib smtplib）寄驗證信/重設密碼信，不需要像 LINE Notify／Telegram 那樣另外申請 token 才能動工。新檔 `app/domain/notifications/daily_digest.py`（純函式組信件內文）、`scripts/send_daily_summary.py`（排程腳本：對每個已驗證信箱的使用者重用既有 `advice.build_advice()`／`market_moves.price_swings()`／`risk.compute_risk_metrics()`，內容跟「進階建議」卡片同一套邏輯）、`.github/workflows/daily-summary.yml`（每天台北時間早上 7 點跑）。當天沒有值得提醒的事就跳過不寄信。需要另外在 GitHub repo 設定 `SMTP_*` secrets 才會真的寄出——這五個目前只在 Render 的環境變數有設，repo secrets 是空的，要使用者自己去 `Settings → Secrets and variables → Actions` 補上（不是我能代為設定的東西）

- 新增持股風格箱（issue #298）：新檔 `app/domain/analytics/style_box.py`，把持股分類到「規模（大型/中型/小型）× 風格（價值/平衡/成長）」九宮格，市值加權顯示每格佔比。規模用市值固定門檻（$100億/$20億）分三段；風格用本益比固定門檻（15/25）分三段，本益比缺值或 ≤ 0（虧損公司）才退回股價淨值比（門檻 2/4）——用固定門檻而非跟持股池自己比百分位，因為 5-15 檔的小樣本排名不穩定，全大型股的組合會被硬拆成大中小三段。ETF 橫跨多種風格，跟缺資料的標的一樣不勉強塞格子，改列進「未分類」。`fundamentals.FIELDS`／`FundamentalsCache` 新增 `priceToBook` 欄位（migration `0010_price_to_book`）
- 新增績效歸因（issue #291）：新檔 `app/domain/analytics/attribution.py`。issue 本身已經先解決了基準定義的爭議——用「目前配置 vs 你自己的目標配置（`TargetAllocation`）」當基準，而不是大盤，因為大盤沒有「配置」這個維度可比。實作時發現一個推論：因為比較的兩邊是同一批標的（只有權重不同，不是不同的選股），該標的的報酬 ri 在兩邊算出來是同一個數字，這讓經典 Brinson 模型裡的選股效果／交互效果在數學上恆為 0，差異全部收斂到配置效果——docstring 裡完整記錄這個推導，UI 也附上「恆為 0」的說明，不留一個看起來像 bug 的零

## 2026-09-22

- `74b5fda` README 補上蒙地卡羅模擬、效率前緣、批次比較（Tax Lot）、美債殖利率曲線、機構持股／內部人交易查詢、資金流 Sankey 圖 6 個新區塊的「畫面」截圖跟說明，功能清單補上頁首主題切換（issue #309）；截圖用 `scripts/seed_demo_data.py` 起的拋棄式 DB 產生

## 2026-09-17

- 新增資金流 Sankey 圖（issue #299）：新檔 `app/domain/income/cash_flow_sankey.py`，把入金＋股利收入拆成「已提領」跟「留在帳戶」兩個去向，用「先花股利、再動本金」的簡化假設分配提領金額（現金一旦入帳就是同一池子，無法真的追蹤哪一筆錢被領走），確保金額完全對得起來。前端引入 `chartjs-chart-sankey`（先驗證過 CDN 上有 UMD 版本、載入後會自動掛到全域 `Chart` 物件，不需要額外的建置流程），放在「股利追蹤」旁邊。這是這批 issue 裡最後一項——至此 #289/#290/#292/#293/#294/#295/#296/#297/#299 全部完成，只剩 #291（Brinson 歸因）跟 #298（Style Box）留著等基準/分類規則先跟使用者確認
- 新增機構持股／內部人交易查詢（issue #297）：新檔 `app/infrastructure/institutional.py`，用 yfinance 的 `institutional_holders`/`major_holders`/`insider_transactions`（先用真實股票直接驗證過欄位名稱跟資料形狀）。刻意沒有整合進既有的 `fundamentals_cache` 排程快取——ETF genuinely 沒有這類資料，跟 Yahoo 擋掉時回傳的空結果長得一模一樣，沒有像 `get_info()` 那樣「至少還有幾個欄位」的訊號可以拿來判斷要不要快取，所以做成即時查詢、查不到就顯示查無資料，不做成快取重試的機制
- 新增美債殖利率曲線（issue #296）：新檔 `app/domain/analytics/yield_curve.py`，抓 `^IRX`（13 週）/`^FVX`（5 年）/`^TNX`（10 年）/`^TYX`（30 年）這四檔 yfinance Treasury 殖利率指數（先直接查證這幾檔在 Yahoo 上就是以「%」為單位報價，不是 x10，寫代碼前先驗證過），可選跟 N 個月前疊圖比較，短天期利率高於長天期（倒掛）時顯示提示。新區塊放在「美元匯率歷史」旁邊
- 新增批次比較（Tax Lot，issue #295）：`realized_gains.py` 拆出共用的 `_match_fifo()`（`compute_realized_gains()` 跟新的 `open_lots_by_symbol()` 共用同一次 FIFO 掃描，後者額外回傳目前還沒賣掉的批次，帶買進日期），新檔 `tax_lot_comparison.py` 比較假設現在賣出時 FIFO vs HIFO（最高成本先賣）兩種批次挑法的已實現損益差異，用即時市價（重用 `stock_detail.today_ohlc()`）試算。新區塊放在已實現損益旁邊
- 稅務效率分析補上 wash sale（洗售）偵測（issue #294）：`tax_loss_harvesting.py` 的 docstring 原本就明講這是已知範圍外的合規缺口——賣出虧損部位後前後 30 天內（61 天窗口）買回同一標的，該筆損失依美國稅法不能抵稅，之前完全沒擋。新增 `is_wash_sale()` 檢查賣出日前後 30 天內是否有同代號的 BUY 紀錄；`find_loss_candidates()` 新增可選的 `transactions`/`as_of` 參數，標記出「今天賣會構成 wash sale」的候選；`estimate_tax_savings()` 把這些候選從估計節稅金額排除（不會虛報一筆實際不能抵稅的損失）
- 新增蒙地卡羅模擬（issue #293）：新檔 `app/domain/analytics/monte_carlo.py`，用組合歷史每日報酬 bootstrap 重抽（不假設常態分布）模擬大量條未來路徑，畫出 10%／50%／90% 分位數的扇形圖，跟「接下來預測」的單一路徑並存、互補。抽出共用的 `app/domain/analytics/portfolio_returns.py`（用目前權重重建組合歷史報酬序列），供這個模組使用；沒有動既有的 `health_dashboard.py`／`efficient_frontier.py`（它們各自已經有自己的下載/計算脈絡，重構風險大於好處）
- 新增效率前緣（Markowitz mean-variance）圖表（issue #292）：新檔 `app/domain/analytics/efficient_frontier.py`，用 Dirichlet 分布隨機取樣長期持有／不做空／不槓桿的權重組合（`np.random.default_rng` 固定 seed，方便測試重現），畫散點圖並標出目前實際配置的位置。新增 `numpy` 到 `requirements.txt`（原本只是 pandas 的間接依賴，現在直接 import 所以明確宣告）
- 持股健康度總覽加上歷史模擬法 VaR / CVaR（issue #290）：`risk.historical_var()`／`historical_cvar()` 用組合每日報酬的經驗分布（不假設常態分布）算 95% 信心水準下的單日最大可能虧損跟超過該門檻時的平均虧損，跟 Sharpe/Sortino/Calmar 共用同一條已經重建好的組合報酬序列，不需要 transactions/as_of 也能算（不像 Sharpe 等需要 XIRR 年化報酬）
- 持股健康度總覽加上 Sharpe / Sortino / Calmar 風險調整後報酬指標（issue #289）：年化報酬用 XIRR，年化波動度/最大回撤沿用 `risk.py`／`backtest.py` 既有邏輯，無風險利率先用固定假設值 4%（`risk.RISK_FREE_RATE`）。組合的每日報酬序列用「目前權重 x 過去 1 年個股報酬」重建，跟 holdings-history/backtest 一樣的「用目前部位回推過去」近似法，不用額外的網路請求

## 2026-09-14

- 儲蓄率 → 財務自由時間估計（issue #216）：FIRE 進度卡片新增「儲蓄率」——近 12 個月淨入金（`transactions` 裡 DEPOSIT 扣掉 WITHDRAWAL）算出的儲蓄率 = 儲蓄 ÷（儲蓄＋年支出）。新增 `xirr.trailing_twelve_month_net_savings()`（跟 `estimate_annual_contribution()` 的差別：這是近 12 個月的滾動窗口，不是全歷史平均，才會反映最近的收支變化），跟 `goals.fire.build_savings_rate_progress()`（複用既有 Coast FIRE 的「預期實質報酬率」輸入，套進 `projected_achievement_date()` 估算年數；沒填這個報酬率假設就只顯示比例，不生出沒根據的年數）。淨入金為負（近期淨提領）時儲蓄率顯示 0 而非負值

## 2026-09-09

- `53b1382` 儀表板加上主題切換下拉選單，支援 daisyUI 全部 35 種主題（issue #286）：深色模式 icon 旁邊加調色盤 icon，點下去列出 daisyUI 5 內建的全部主題（不只 light/dark），選了存進 localStorage、跟原本的深色切換共用同一個 key。原本二選一的太陽/月亮圖示邏輯改成查一個 `DARK_THEMES` 名單，選其他深色系主題（synthwave、dracula 等）時圖示還是正確
- `dd0a627` 修 VOO 等 ETF 明明有配息卻顯示「-」：加 trailingAnnualDividendRate 退回（issue #280）：yfinance 的 `dividendRate`（前瞻性：最近一次配息金額 x 配息頻率）欄位對某些 ETF 常常是 `None`，即使該 ETF 明顯有在配息——直接查證實 `yf.Ticker("VOO").get_info()["dividendRate"]` 是 `None`，但 `trailingAnnualDividendRate`（過去 12 個月實際配發總額）有正確數字 5.437。`fundamentals.FIELDS` 補上這個欄位，`FundamentalsCache` 加對應欄位 + migration `0009`，`build_stock_detail()` 的股息判斷順序改成 fundamentals.dividendRate → fundamentals.trailingAnnualDividendRate → quote.dividendRate → quote.trailingAnnualDividendRate，全部沒有才顯示「-」

## 2026-09-08

- `31f9bcc` 新增個股詳情頁 `/stock/{代碼}`（issue #241）：重現 Google Finance 個股頁——名稱、目前價格、依所選區間（1天/5天/1個月/6個月/本年迄今/1年/5年/最久）計算的漲跌幅走勢圖，以及開盤/市值/本益比/最高/股息/季度股利金額/最低/52 週高低點。側邊選單「市場資訊」跟持股表的代號都連過去，頁面上有換代碼查詢跟「回到上一頁」。新增 `market_data.ticker_info()` 單次抓 quote 欄位，刻意不走 `fetch_fundamentals()` 的 FIELDS/FundamentalsCache（Render 連不到 Yahoo quoteSummary 時的快取表）——開盤/當日高低本質是當下數字，從隔了幾天的快取生出來是安靜地錯而不只是舊，所以 Render 上這頁指標會顯示「-」而不是騙人的舊資料，走勢圖不受影響（`ticker_history()` 走另一個沒被擋的端點）
- `bcfb35e` 個股資訊查詢改嵌入 dashboard 頂部區塊，修 quote 全「-」跟圖表版面（issue #243）：上一筆的 `fetch_quote()` 是單一一次 quoteSummary 呼叫，一被 Render 擋就所有欄位一起變「-」，連原本該有快取退回的市值/本益比/52 週高低也遭殃；拆成三層——開盤/當日高低/現價改走 `today_ohlc()`（`ticker_history(period="1d")`，沒被擋的端點，永遠拿得到），市值/本益比/52 週高低改回沿用 `fetch_fundamentals()` + 既有的 `repo.fundamentals_cache()` 退回，公司全名/交易所/股息維持 best-effort。走勢圖 x 軸標籤改成短日期字串、不強制旋轉，canvas 外層補 `relative w-full` 修版面留白。拿掉獨立的 `/stock/{symbol}` 頁面，改成 `sections/stock_lookup.html` 嵌入 dashboard 總覽卡片下面常駐顯示，側邊選單跟持股表代號都改成捲動＋自動查詢；side 選單新增收合／展開按鈕（記在 localStorage）
- `3358d09` 個股資訊查詢：修股息/市值缺值、圖表 tooltip、x軸年份、區塊位置（issue #245）：GOOGL 有實際配息卻顯示「-」——dividendRate/longName/exchange/currency 原本只靠沒有快取的 `fetch_quote()` 現場抓，Render 擋 Yahoo 時就是「-」；補進 `fundamentals.FIELDS` + `FundamentalsCache`（migration `0008`），跟市值/本益比走同一條有快取退回的管道，`build_stock_detail()` 優先順序改成 fundamentals（快取）> quote（即時，給沒被快取的冷門代號用）。QQQ 這類 ETF 的 `marketCap` 在 yfinance 永遠是 `None`，改成沒有時退回 `totalAssets`（AUM）。圖表補 `interaction: {mode:'index', intersect:false}`（游標不用精確對到線上）；1年/5年/最久的 x 軸標籤加上年份；區塊位置從總覽卡片正下方移到美元匯率歷史下面
- `ff0b301` 非持股代號的基本面資料也能被排程快取；頁首常駐置頂（issue #247）：上一筆的快取退回只在使用者持有過的代號上有效，因為排程 job（`scripts/refresh_fundamentals_cache.py`）只掃描目前持股——查一個從沒持有過的代號（例如 NVDA），Render 連不到 Yahoo 也永遠不會被那個 job 抓到，卡死在「-」。新增 `fundamentals_cache.register_symbol()`：即時查詢失敗又沒有快取時，寫一筆空白佔位記錄；排程掃描範圍改成「持股 ∪ 已經在 fundamentals_cache 裡的所有代號」，下次排程（最多 6 小時內）就抓得到真資料。頁首補 `sticky top-0 z-30 bg-base-200`，往下捲動時維持在最上方可見
- `ee837b9` Hotfix：migration `0008` 的 revision id `0008_fundamentals_cache_quote_fields`（36 字元）超過 Postgres `alembic_version.version_num` 的 `VARCHAR(32)` 上限（issue #249）——本機 SQLite 測不出來（不檢查欄位長度），部署到正式 Neon Postgres 時炸成 `StringDataRightTruncation`，導致 PR #246、#248 兩次部署都失敗，Render 停在更早、還沒修好 dividend/區塊位置問題的版本。revision id 縮短成 `0008_fundamentals_quote`（23 字元）；新增 `tests/test_migration_revision_ids.py` 掃過所有 migration 強制檢查長度 ≤32；用 Docker 起真的 Postgres 容器把資料庫塞成跟正式站一樣「剛好在 0007」的狀態，實際跑過 0007→0008 驗證，不再只信任 SQLite 本機測試
- `acfa94b` 收合按鈕搬進側邊欄本體；個股資訊查詢輸入框加自動完成（issue #251）：收合／展開按鈕從頁首移進側邊欄，跟 logo 同一列，收合時側邊欄縮成一條只留 logo icon + 展開按鈕的窄軌（3.5rem）而不是完全消失，頁首恢復乾淨。個股資訊查詢的代碼輸入框改用既有的 `attachTickerAutocomplete()`，跟其他區塊（回測比較基準、複利曲線等）一樣有自動完成建議
- `f00c350` 第一次搜尋的冷門代號立刻觸發快取更新；修自動完成競速 bug（issue #253）：`register_symbol()` 改回傳 bool，`/api/stock-detail` 第一次登記一個沒人持有過的代號時，用新的 `app/infrastructure/github_actions.py`（`GH_ACTIONS_TOKEN`，fine-grained PAT）立刻觸發 `refresh-fundamentals-cache.yml` 跑一次，通常 1-2 分鐘內就有真資料，不用乾等最多 6 小時的排程；沒設這把 token 就靜默跳過，退回原本行為。另外修好 `attachTickerAutocomplete()` 的競速 bug：debounced 查詢送出後使用者又刪字，回應在畫面該隱藏之後才到，會把內容對不上目前輸入的建議清單重新顯示出來——回應到達時多檢查一次查詢字串還對不對，不對就丟棄
- `8255b21` 側邊選單收合改成圖示軌＋hover 彈出子選單，箭頭移到右下角（issue #255）：之前收合直接把整個群組隱藏、按鈕跟 logo 同一列，而且側邊欄用 `min-h-full` 跟著很長的 dashboard 頁面一起撐高，收合時窄軌被拉得比視窗還高、版面跑掉。改成側邊欄 `position:sticky` + `height:100vh`（不再跟頁面一起撐高，清單自己 `overflow-y:auto`）；收合後三個分類（持股管理/市場資訊/歷史分析）各縮成一個 emoji 圖示，滑鼠移上去用 CSS `:hover` + `position:absolute` 彈出子項目清單，移開收回；收合／展開按鈕搬到側邊欄最下面、跟 logo 分開
- `4c64fb9` 側邊選單分類圖示改成黑白線條 SVG（跟頁首按鈕同一套 `stroke="currentColor"` 風格），不用彩色 emoji
- `75022b0` 修側邊選單橫向捲軸；收合時藏 details 箭頭；flyout 改 position:fixed（issue #258）：`#nav-menu-scroll` 只設 `overflow-y-auto` 沒明確設 `overflow-x`，CSS 規範規定沒設的那軸會被算成 `auto` 而非 `visible`，清單裡任何一丁點超出容器寬度的東西都會冒出橫向捲軸，捲一點點就會看到內容被推到右邊，看起來像分裂成兩欄——明確加上 `overflow-x: hidden`。附帶修：收合狀態下 `<details>` 原生展開箭頭沒意義（子選單靠 hover flyout，不是點開 `<details>`），藏起來；flyout 原本 `position:absolute` 會被上面那個明確的 overflow clip 連帶裁掉看不到，改成 JS 讀 hover 圖示的 `getBoundingClientRect()`、用 `position:fixed` 定位，逃出任何祖先的 overflow clip
- `9d8945b` 修側邊選單展開時項目換欄排版；收合時圖示對齊 logo（issue #260）：上一筆的 `overflow-x` 修正沒抓到真正根因——daisyUI 的 `.menu` 元件預設 `flex-wrap: wrap`，`#nav-menu-scroll` 又是高度受限（`100vh` 的 `#nav-menu` 裡的 `flex-1`），30 個連結超出容器高度時會被排成新的一欄而不是往下捲動，展開/收合狀態都會發生，跟 hover flyout（只在收合時觸發）無關；明確加上 `flex-wrap: nowrap` 蓋掉預設值。另外收合狀態下 logo 圖示因為自己的 inline `padding-left` 沒對齊三個分類圖示，給 logo `<li>` 加 class 用 `!important` 蓋掉、加上 `justify-content: center` 讓兩者對齊同一條垂直線
- `17bce2c` 修 flyout 殘留 position:fixed 亂飄；收合狀態 hover 沒反應；側邊欄留白（issue #262）：flyout 顯示靠 toggle 一個 CSS class 控制，但 `mouseleave` 只移除了 class、沒清掉 JS 在 `mouseenter` 設過的 inline `position/top/left`，收合狀態 hover 過某個分類後那組座標會殘留，展開側邊欄時 CSS 的 `display:none`（只在收合狀態生效）不再適用，`<ul>` 變回預設可見，殘留的 `position:fixed` 卻還在，於是用舊座標飄在畫面上蓋住其他內容；收合狀態 hover 沒反應則是那條 class 切換規則被 daisyUI 自己的樣式蓋掉。改成完全用 JS 直接控制 inline `style.display`，`mouseleave` 把 `display/position/top/left` 全部清空歸零；`toggleNavMenu()` 切換時也額外清一次所有 flyout 殘留樣式。另外 `#nav-menu-scroll` 的 padding 從 `p-4` 改成 `py-4 pl-4 pr-1`，減少右側視覺留白
- `43639e3` 分類箭頭改貼齊文字；收合按鈕上方留白改成跟著內容自然收尾（issue #264）：daisyUI 的 `<details><summary>` 預設用 `space-between` 把展開箭頭推到整排最右邊，跟文字之間留一大段空白，改成 `justify-content:flex-start` + `gap`，箭頭緊貼文字後面（整排仍是同一個可點擊的收合/展開按鈕，只是箭頭在裡面的位置變了）。`#nav-menu-scroll` 拿掉 `flex-1`（原本會被撐滿到跟 `#nav-menu` 一樣高的 100vh，內容沒那麼長時清單跟底部收合按鈕之間就空出一大塊沒用到的區域），改成只佔內容實際需要的高度，按鈕緊接在清單後面；`min-height:0` 讓清單在少數內容真的超出可用空間時還能正常收縮、內部捲動
- `04d21eb` 用 !important 蓋過 daisyUI 自己的樣式，修好留白跟 hover flyout 沒反應（issue #266）：上一輪（#264）的兩個修正部署後都沒生效，同一個 PR 裡的分類箭頭修正卻有生效，排除部署延遲——daisyUI 的 `.menu` 元件很可能自己用 `!important` 設 flex/display 相關樣式，CSS 規則裡 `!important` 一定贏過任何非 important 的樣式（不管選擇器優先權多高，Tailwind utility class 或 `element.style.x = y` 設的 inline style 預設都不是 important），繼續蓋掉我拿掉 `flex-1`、用 `style.display` 顯示 flyout 的做法。`#nav-menu-scroll` 的 `flex`/`height`/`min-height`/`overflow-x`/`flex-wrap` 都明確加上 `!important`；flyout 的顯示邏輯改用 `element.style.setProperty(prop, value, 'important')`，`mouseleave` 改用 `removeProperty()` 清除
- `89f82ea` 收合按鈕改用 margin-top:auto 貼齊側邊欄最底部（issue #268）：上一輪把清單從 `flex-1` 改成自然高度是為了不要在清單跟按鈕之間留白，但使用者的實際需求是按鈕要貼在側邊欄最下面（跟最早的需求一致）——拿掉 `flex-1` 後按鈕不再貼底，變成按鈕下面多出一截留白。改用 flexbox 的 `margin-top:auto` 技巧：按鈕所在的 footer div 加 `margin-top:auto !important`，清單維持自然高度，兩者之間剩下的空間統一被這個 auto margin 吃掉、把按鈕推到 `#nav-menu`（100vh）最底部
- `7737ab5` 側邊欄改用 align-self+max-height 取代固定 100vh；拿掉按鈕上方滿版分隔線（issue #270）：「按鈕貼底」跟「不要有留白」這兩個需求只有在側邊欄自然貼合實際內容高度時才能同時成立——`#nav-menu` 是 CSS Grid 的一個 item，跟高很多的主內容欄位同一列，Grid 預設 `align-items:stretch` 會把它拉伸去 match 那欄的高度（這正是最早「收合窄軌跟整個長頁面一樣高」那個 bug 的根源），固定 `height:100vh` 只是換了一種方式製造同樣的問題。改成 `max-height:100vh`（只當上限）+ `align-self:start`（跳出 grid 的 stretch），側邊欄改成貼合實際內容高度：內容短則整個側邊欄跟著短、按鈕自然接在最後一項下面零留白；內容真的超出視窗高度時靠 max-height 上限 + 既有的內部捲動處理。上一輪的 `margin-top:auto` trick 在這個做法下已經是死 code，一併拿掉；另外收合按鈕所在的 footer 容器拿掉會拉出滿版分隔線的 `border-t`
- `36084b1` 側邊欄加可見邊界（issue #272）：連續好幾輪（#264/#266/#268/#270）修正後使用者仍持續回報留白，但這次直接用真實 Chrome 連上正式站、DevTools 量測 `#nav-menu` 實際 DOM 大小，證實 #270 的 `align-self:start` + `max-height:100vh` 從那時候就已經是對的——收合狀態下實際高度跟箭頭位置完全貼合內容，零多餘留白。真正的原因是 `#nav-menu` 的背景色（`bg-base-100`）跟外層頁面背景色（`bg-base-200`）在深色模式下是兩個幾乎相同的深藍黑色，肉眼分不出交界線，箭頭下面明明已經是頁面背景卻看起來像側邊欄本身繼續延伸——這也是為什麼每次調高度的 CSS 畫面都「一模一樣」：版面從來沒錯，錯覺跟高度無關。`#nav-menu` 加 `border-right: 1px solid rgba(128,128,128,0.25)` 讓實際邊界隨時可見
- `322df9d` 修選單捲軸沒貼齊右邊；收合狀態箭頭改釘在視窗最下方（issue #274）：這兩個都是用 Chrome 連上正式站直接量測出來的，不是猜測。展開狀態下 `#nav-menu-scroll` 只有 166px 寬（父容器 256px）——daisyUI 的 `.menu` 元件自己設了效果類似 `width:max-content` 的寬度，蓋掉 flex column 預設的 `align-items:stretch`，清單（含內建捲軸）整個往左偏 90px；加 `width:100% !important` 蓋回來。另外收合狀態的箭頭之前只貼在圖示下面、沒貼在畫面最下面——這是 #270 讓側邊欄貼合內容高度的副作用，但收合狀態內容永遠只有 logo + 幾個圖示，跟展開狀態可能超出視窗高度的情況不同，不該套用同一套邏輯；針對 `.nav-menu-collapsed` 額外覆寫 `height:100vh` + footer `margin-top:auto`，展開狀態維持原本行為不變
- `6dbaea8` 修好收合狀態的懸浮子選單：daisyUI 讓 `#nav-menu` 變成 fixed 定位容器（issue #276）：用真實瀏覽器 + 真實滑鼠移動（不是 JS 模擬事件）反覆測試找到根因——daisyUI 的 drawer CSS 對 `.drawer-side` 的每個直接子元素套用 `will-change:transform`（手機版側邊欄滑入/滑出動畫用），`#nav-menu` 正好是直接子元素被動獲得這個屬性；CSS 規範規定帶有 `will-change:transform` 的元素會被當成有 transform 一樣，成為底下 `position:fixed` 子孫的定位容器。flyout 的座標因此其實相對 `#nav-menu` 自己的框計算，`getBoundingClientRect()` 回報的螢幕座標依然正確（先前光靠量測數字看起來像有在運作），但繪製順序被綁進 `#nav-menu` 自己的堆疊環境，實際畫在主內容區域後面——`elementFromPoint()` 實測證實 z-index:50 完全沒用。改成 JS 在 `mouseenter` 時把 flyout 的 `<ul>` 整個搬到 `document.body` 底下（脫離 `#nav-menu` 的堆疊環境），`mouseleave` 時搬回原本在 `<details>` 裡的位置（因為同一個 `<ul>` 展開狀態下就是正常子選單，不能永久搬走）；視覺樣式改用不依賴祖先關係的 `.nav-menu-flyout-active` class。附帶修正 UX：離開圖示或離開 flyout 都先排 250ms 延遲隱藏，重新進入任一邊就取消，讓使用者有時間把游標移進選單裡點擊
- `575ab68` 收合狀態的懸浮選單加分類標題，樣式跟展開版本完全一致（issue #278）：試過手刻一套新樣式（自訂圖示+背景色）後跟展開版本比對，字級/行距/有沒有底色框都對不上，改成不猜樣式規則、直接複用真正的節點——flyout 的 `<ul>` 加上 `menu` class（原本繼承自外層 `#nav-menu-scroll.menu`，搬到 `document.body` 後脫離那個祖先，繼承樣式全部消失，讓它自己也是一個 `.menu` 就不管搬到哪裡都自帶正確樣式）；標題改成 JS 在頁面載入時 `cloneNode` 該分類真正的 `<summary>`，包一層 `<li><details open>` 塞進 flyout `<ul>` 最前面，平常用 CSS 藏起來，只在變成 `.nav-menu-flyout-active` 時才切換出來——圖示 span 靠既有的收合限定選擇器本來就只在收合的 `#nav-menu` 底下顯示，複製到 body 後不再符合那個祖先選擇器自然不顯示，剛好符合「跟展開版本一樣、沒有圖示」的需求

## 2026-09-07

- `45d70d7` 新增 repo 根目錄的 `CLAUDE.md`，把「issue → feature branch → PR（內文 `Closes #<issue>`）→ 連 Project #3、assign gino2013 → squash merge」的開發流程寫成明文（issue #233）
- `ab36210` 目標達成進度 / 接下來預測 / FIRE 進度的推估，改成把「使用者過去的定期入金習慣」也算進去（issue #232）。原本三個地方都是 `目前市值 × (1+XIRR)^年數`，等於假設從今天起不再存錢——固定每年入金、而且佔資產成長比例大的人會被低估，達標日期偏悲觀。新增 `xirr.estimate_annual_contribution()`（過去淨入金 ÷ 追蹤年數；沒入金紀錄/未滿一年/淨提領皆回 0），三個推估函式都加選填的 `annual_contribution`（預設 0，行為完全不變），把它當每月年金疊在複利本金上；有年金項時達標日期改逐月遞推（沒有封閉解），且零/負報酬也不再直接回 None（光靠入金也能到）。flex 模式（「從 2017 抱到現在、都沒動過」）明確傳 0。三個區塊的說明文字會在入金非零時標出假設的年入金金額

## 2026-09-04

- `5c41dc5` 市場資訊新增「美元匯率歷史」線圖：USD/TWD 走勢，顆粒度日/週/月/季/半年/年、區間可自訂（預設近 6 個月）。線是 yfinance `USDTWD=X` 銀行同業間中間匯率（跟頁首「參考匯率」同一來源）；上方一行顯示 LINE Bank 今日即期買進/賣出，從 `linebank.com.tw/board-rate/exchange-rate` 即時抓（牌價表內嵌在頁面 SSR 資料裡，不用跑 JS），畫成兩條當日水平虛線。台銀 CSV 現在有 bot 驗證牆、LINE Bank 又沒有歷史 feed，所以歷史只有中間匯率一條線。新增純函式 `fx_history.resample_rate_series()`、`infrastructure/linebank.py`、`/api/fx-history` 路由

- `f5a3356` 隱藏的 flex 顯示模式（`FLEX_MODE_MULTIPLIER`，把所有金額 ×10.1）改成打字「flex」觸發，取代原本頁首那顆 16×16px 全透明、幾乎點不到的按鈕（位置還會隨標題寬度飄）。#224 曾把按鈕放大，之後 #225 還原——放大隱形按鈕還是 hack。改成 keydown 監聽：在非輸入欄位的地方打「flex」就會打既有的 `/api/toggle-flex-mode` 再 reload，一樣零可見 UI，也不會在輸入框打字時誤觸
- `f9db3ad` flex 模式下「報酬率」改成「假設每檔現在的持股都在 2017-01-01 當天的價位買進」的價格報酬（後來 `7cca156` 整個重做，見下）
- `7cca156` flex 模式整個重新定義：不再是「所有金額 ×10.1」的裝飾倍數，而是「假設我用**目前的持倉**（現在持有的股數）在 2017-01-01 買進、晚上市的持股用該檔第一個交易日、之後都沒動過」，所有數字照這個算：
  - 總市值 / 股數 / 股價 維持**真實值**（持股沒變），不再 ×10.1
  - 每檔的成本基礎改成 `目前股數 × 2017 價`；未實現損益、報酬率因此變一致（使用者回報「未實現損益跟報酬率沒對齊」的問題）
  - XIRR：每檔在各自的基準日買進 `目前股數 × 基準價`，終值是今天的非現金市值；2023/2024 IPO 的買點落在上市日，年化率反映真實持有期間而不是假的 ~9 年
  - 已實現損益：空的（從來沒賣過）
  - 股利追蹤：各檔近 12 個月每股股利 × 目前股數（「我目前的持倉會領到多少」），殖利率因為是除以真實市值所以正確；配息月曆金額按同比例調整
  - 持股表格的買入均價 / 漲跌幅 透過改寫的成本基礎自動改成從 2017 算
  - 新增 `market_data.download_dividends()`；route 的 `_flex_basis()` 改回傳 (date, price)、新增 `_flex_ttm_div_per_share()`。只有 flex cookie 開啟時才抓 yfinance，抓失敗就顯示原本的數字
  - demo 實測：總市值 $18,628 不變；未實現損益 +$2,225 → +$15,279；報酬率 +13.6% → +456.2%；XIRR +1.8% → +19.8%；AAPL 買入均價 $160 → $26.70

## 2026-09-03

- `79bd5b2` 新增帳戶篩選（issue #97，依賴已修好的 #96）：頁首加帳戶下拉選單，多帳戶時可只看單一帳戶，總市值/持股表格/圓餅圖/目標配置比對/再平衡建議/已實現損益/股利追蹤等區塊會跟著只算該帳戶的資料。`repositories.py` 新增 `account_numbers()`，`latest_snapshots()`/`all_transactions()`/`all_snapshot_points()` 都加選填的 `account` 參數。單一帳戶時選單不出現，體驗不變
- `fffea3b` code review 抓到「目標達成進度／FIRE 進度／閒置現金建議／績效報告」四個獨立 AJAX 區塊沒有跟著帳戶篩選走的落差（會跟同頁已篩選好的持股表格數字對不上）——這四個都是「目前市值 vs 目標」類指標，跟持股表格同一類，補上 `account` 參數；`_shared.html` 新增 `withAccount()` 共用小工具讀 URL 上已經有的 `?account=` 塞進各自的 fetch。風險/相關性/回測等約 20 個跨帳戶統計類區塊維持原範圍不動，關聯性低，等真的有需求再擴大。順手把 `/` 路由裡 `latest_snapshot_at()` 重複查詢三次收斂成一次
- `9f711f6` 第二輪 code review：上面四個路由直接把 `?account=` 丟給查詢，沒有像 `/` 路由那樣驗證帳號還存不存在——帳號被關掉/改名後，舊網址會讓這四個端點悄悄篩到空資料，跟同頁 dashboard（有驗證，顯示正確合併總額）對不上。新增 `Repositories.resolve_account()` 統一驗證邏輯，5 個吃 account 參數的路由都改走這一個函式
- `b7bf1b5` 第三輪 code review：修掉 7 個既有財務計算的顯示數字錯誤——CSV 匯入的 SOLD 交易數量沒轉成負號（`_holdings_as_of` 靠這個 netting，賣掉的部位會顯示成還持有）；已實現損益賣超過買進歷史時，`gain` 用全額 proceeds 對上部分成本 → 高估（不是 docstring 說的低估），改成 proceeds 也只算配對到的股數；FIFO 只照日期排序，當沖時 SOLD 排在 BOUGHT 前面會配到舊 lot，加次要排序鍵；XIRR 的 Newton 法步長夠小就回傳，沒檢查是不是真的根，平坦區會回傳非根、跳過 bisection fallback；`portfolio_beta` 用整個投組市值當分母，太新沒 beta 的持股會被當成 beta 0 拉低加權平均，改成扣掉算不出來的部分（現金保留，~0 beta 是真的會稀釋）；`fetch_next_earnings_date` 用 `min()` 取財報日，Yahoo 常把上次已公布的財報日也塞進來 → 顯示過去的日期，改成先濾掉今天以前的；DRIP 的 `if div:` 把 NaN 當成 truthy（yfinance 有時回 NaN 不是 0.0）→ 整條序列變 NaN，改成 `if div > 0`

## 2026-09-02

- `4cc08b8` 新增 FIRE 進度（4% 法則，issue #213，見 epic #212）：輸入年支出跟安全提領率（預設 4%）算出 FIRE 數字（年支出 ÷ 提領率）、目前進度、還差多少、以目前 XIRR 推估的達成日期。新表 `fire_settings`（比照 `investment_goals` 的「每人一列」模式），新 partial `sections/fire.html` 擺在「目標達成進度追蹤」之前，AJAX 自載
- `2511e93` 新增 Coast FIRE 檢查（issue #214）：`fire_settings` 加兩個選填欄位（退休日期、預期實質報酬率），算「今天起不再投入，靠複利能否長到 FIRE 數字」——今天需要有多少才能躺平、還差多少、退休時的預估市值。併入既有 FIRE 進度表單跟 `/api/fire`，兩個欄位要一起填或都不填
- `89ee477` 新增股利覆蓋率／Barista FIRE（issue #215）：重用既有 `trailing_twelve_month_dividends` 加總近 12 個月股利，算覆蓋了多少年支出、以目前整體殖利率回推全額覆蓋大概還需要多少本金。不用另外設定，併入既有 `/api/fire` 回應
- `e969261` 修正多帳戶持股彙總 bug（issue #96）：`firstrade_client.fetch_positions()` 對同一登入下的每個帳號分別抓取，每筆 `PositionSnapshot` 都標記真實的 `account_number`，但 `repositories.latest_snapshots()` 是每個 row 直接轉一個字典，不是照 `symbol` 分組——兩個帳號都持有同一檔標的時會回傳重複的兩列，持股表格/圓餅圖/目標配置比對/風險相關性計算全部會被打亂。改成依 `symbol` 分組加總 quantity/cost_basis/market_value，price 從加總後的 market_value/quantity 重新算出真正的加權平均價；單一帳戶（目前唯一在用的情境）行為不變。順便把「FIRE 進度」的選單連結跟區塊移到「持股筆記」之後

## 2026-09-01

- `74fcc62` 修正時間戳記顯示成原始 UTC、跟台北時區（UTC+8）差 8 小時的問題（issue #205）：資料庫存的是 UTC，但存進去後 tzinfo 會被拿掉，範本直接 `.strftime()` 等於把 UTC 時鐘數字原封不動印出來；新增 `_to_taipei()`（標準庫 `zoneinfo`）轉換工具，套用到持股筆記歷史版本、設定頁 Firstrade 最後同步時間、基本面/風險表格的快取日期
- `84a6156` 持股筆記新增歷史版本（issue #201）：每次儲存除了更新目前顯示的筆記，也額外記一筆帶時間戳記的版本（新表 `position_note_history`），筆記下方新增「歷史版本」摺疊列表由新到舊列出；同時「接下來預測」長期欄位數字過於誇張時（累積變動超過 +1000%）加上 ⚠️ 警告標示跟說明文字（issue #202）——數學沒有錯，但短窗口 XIRR 複利拉遠本來就容易失真，這只是提醒
- `805ef74` **修正真實帳戶資料外洩到公開截圖的問題**（issue #195）：`scripts/seed_demo_data.py` 的 `TODAY` 常數是寫死的日期，過期後種出來的「拋棄式」demo DB 一開機就會被判定持股快照過舊，靜默觸發 dashboard 的自動 Firstrade 刷新；因為本機測試帳號沒有個人 Firstrade 憑證，會 fallback 到 `.env` 裡的真實帳密，實際登入真實帳戶並把真實資料寫進「拋棄式」的本機測試 DB。確認 `docs/screenshot-pace-projection.png`（PR #145）曾經含有真實帳戶數字且已 push 到公開 repo；已重新產生純假資料版本覆蓋掉。`TODAY` 改成 `date.today()` 修掉根因，並在腳本加上明確警告
- 多使用者化補強：新增 `REQUIRE_EMAIL_VERIFICATION` 環境變數（預設 `true`）。設成 `false` 時，Firstrade 連結表單跟 CSV 匯入不再檢查 `email_verified`——給沒有要接 SMTP、又想讓其他人直接能用的部署（代價是少了開放註冊的濫用防線）。同時修掉一個誤導訊息：`SMTP_HOST` 沒設時，「重寄驗證信」不再假裝「已寄出」，改回 503 + 「站台尚未設定寄信服務」；`/forgot` 也改成老實說無法用 email 重設（不洩漏帳號是否存在）。`REQUIRE_EMAIL_VERIFICATION=false` 時「重寄驗證信」按鈕與「尚未驗證信箱」提示都收起來。新增 `tests/test_email_verification_toggle.py`
- `38d8f7c` 登入／註冊頁密碼欄位加上顯示/隱藏切換按鈕（issue #185）：眼睛 icon 點擊切換 type=password ↔ type=text，icon 跟著切換張開/劃掉樣式
- `bc25a87` 把 `dashboard.html`（3134 行單一檔案，27 個功能區塊塞在同一個近 2000 行的 `<script>` 標籤）拆成模組化的 Jinja partials（issue #182）：每個區塊自己的檔案（HTML + 對應的 JS 放一起），跨區塊共用的工具函式（escapeHtml、fmtPct 系列、makeSortable、attachTickerAutocomplete 等）集中在 `sections/_shared.html` 最先載入；純搬移不改邏輯，維持零建置流程。過程中抓到並修掉拆分本身引入的一個 regression：日期欄位預設值腳本被排到所有區塊最後面，但持股歷史走勢／再平衡策略回測各自的自動查詢在載入時就先觸發，required 日期欄位還沒填值就送出表單，被瀏覽器原生驗證靜默擋下（不會噴錯誤，兩個區塊進站直接是空的）；改成兩者的自動查詢都延後到 `DOMContentLoaded` 才觸發解決
- `f7db032` 「重新抓取持股」reload icon 拿掉深黑色按鈕外框（issue #179），改成跟旁邊深色模式切換按鈕一樣的 ghost 風格
- `abacde3` 修正閒置一段時間後回到網站偶爾顯示 Internal Server Error 的問題（issue #176）：正式環境用的 Neon Postgres 會在閒置後把連線關掉，SQLAlchemy engine 沒設 `pool_pre_ping=True` 的情況下，連線池會把已失效的連線借給下一個請求、第一個查詢就直接丟未捕捉例外變成 500；加上 `pool_pre_ping=True` 後每次借出連線前會先用輕量 SELECT 1 測試，失效就自動重連
- `1662b81` 持股筆記儲存改成 AJAX（issue #173）：原本是傳統 form POST，存檔後整頁重新整理會重新觸發首頁所有區塊（含多個 yfinance 即時請求），改一筆筆記等很久；改成跟交易紀錄筆記一樣的 `fetch()` 局部更新，儲存變瞬間完成
- `8df5684` 頁首「重新抓取持股」按鈕改成黑白 reload icon（issue #171）

## 2026-08-31

- 多使用者化第 7 步：CSV 匯入，不需要交出 Firstrade 帳密的替代資料來源（scraper 掛掉時的備援）。新增 `app/infrastructure/csv_import.py`：把使用者上傳的 CSV 解析成跟 `fetch_positions`／`fetch_transactions` 一樣的 dict 形狀，直接餵給 `repo.save_refresh`。持股欄位 `symbol`／`quantity` 必填，`avg_cost`／`cost_basis`／`price`／`market_value`／`account_number` 選填；交易欄位 `date`／`type` 必填，`type` 接受 buy/sell/dividend/interest/deposit，`amount` 留空時買賣自動用 `quantity × price` 帶正負推算。欄名大小寫與空白不拘，對不上會回報是哪一列哪個欄位。日期接受 `YYYY-MM-DD` 與 `MM/DD/YYYY`。`/settings/import/positions`、`/settings/import/transactions` 兩個 multipart 路由，2MB 上限，擋在 `email_verified` 後面；交易用內容雜湊去重，重複上傳同一份不會重複。「設定」頁新增匯入區塊、首頁空狀態文案補上「或直接上傳 CSV」。新增 `tests/test_csv_import.py`（解析各種正常／錯誤情境 + 經 `save_refresh` round-trip）
- 多使用者化第 6 步：開放註冊的安全性補強。新增 `app/infrastructure/mailer.py`（stdlib `smtplib`，不加新套件；`SMTP_HOST` 沒設時改成把信件內容寫進 log，本機／還沒接寄信服務時註冊不會卡住）。註冊後寄信箱驗證信（`/verify?token=`，15 分鐘有效，用 `itsdangerous` 簽章 + purpose salt 防止驗證連結被當重設連結用）；「設定」頁顯示驗證狀態並可「重寄驗證信」。新增忘記密碼流程（`/forgot` → 寄信 → `/reset?token=`），重設成功會 bump `session_version` 讓所有既有 session 失效。`/login`／`/register`／`/forgot` 加上每 IP 的簡易滑動視窗限流（in-process，重啟重置，`deque` 幾行搞定不加 `slowapi`）。新增 `/terms`、`/privacy` 靜態頁，從註冊頁連過去。README 補上「安全性與多使用者風險」段落與 `SMTP_*` 環境變數說明。新增 `tests/test_mailer.py`、`tests/test_email_flows.py`
- 多使用者化第 5 步：`/settings` 頁（帳號資訊、變更密碼、Firstrade 連結、刪除帳號）。Firstrade 帳密用 `FT_CREDENTIAL_KEY` 加密存進 `firstrade_credentials`，只顯示「已連結・最後同步時間／錯誤訊息」，密碼欄位只寫不讀。`_login()` 改吃可選的 `FtCreds`：擁有者沒存帳密時退回 env（`FT_USERNAME`/`PASSWORD`/`MFA_SECRET`），其他使用者要先在設定頁連結才能同步；`/api/refresh` 因此開放給已連結帳密的一般使用者，並加上每人 10 分鐘節流（用 `last_sync_at`）。首頁自動同步比照辦理（擁有者或已連結者），第一次連結後不用等 30 分鐘過期就會馬上抓一次；新增「還沒有資料」空狀態導引到設定頁。Firstrade 表單擋在 `email_verified` 後面（信箱驗證還沒做，目前等於只有擁有者能用，故意保守）。變更密碼會讓其他裝置的登入 session 失效（bump `session_version`）但這個裝置維持登入；刪除帳號需要打字輸入自己的 email 確認，硬刪 8 張表裡屬於這個使用者的所有資料列
- `9405100` 頁首右側控制項排序調整（issue #168）：改成「匯出CSV、匯出PDF、匯出交易紀錄、重新抓取持股、深色模式圖示、信箱、登出」，把跟使用者身分相關的兩個項目（深色模式切換、信箱）移到緊鄰登出按鈕左邊
- `cf5e987` UI 修正一輪（issue #165）：「健康度總覽」nav 標籤還原成「持股健康度總覽」；頁首跟側邊欄的 StockOrbit icon／標題都改成可以點回首頁；側邊欄標題文字太淡沒加粗，拿掉 daisyUI menu-title 預設樣式改成粗體亮白；修正深色/淺色模式切換很慢的問題——原本每次切換都整頁 `location.reload()`，這頁面一堆區塊會在載入時自動打 yfinance API，改成純前端切換 `data-theme`，瞬間完成不用重新整理
- `57a612f` 側邊選單標籤字數落差太大（4~9 字），統一精簡成 4~7 字（issue #161），拿掉跟分組/相鄰標籤重複的「持股」二字；順手修掉 `scripts/seed_demo_data.py` 還在傳已經被 migration 0004 拿掉的 `InvestmentGoal.id` 參數、每次跑都會炸掉的問題
- `2557ae8` README「為什麼這樣分層」改寫成較正式的用詞（拿掉「CP 值」、「一面牆」等口語表達），順便把全文剩下的破折號（——/—）都改成單一連字號 `-`，維持跟站內其他地方一致的用字規則（表格分隔線 `|---|` 跟指令列的 `--reload` 是語法本身，不受影響）
- `1fd4b97` 「定投高點回本風險」新增「買到熊市爛點的機率」（issue #154）：整段查詢區間內隨機挑一天買進，落在上面列出的熊市崩跌區間內的機率（區間總天數 / 整段歷史總天數）
- `d8d64dc` 登入／註冊頁標題加上 StockOrbit 柴犬 logo（重用 dashboard.html 頁首已內嵌的同一張 base64 圖片，縮小成 8x8）
- `45c131e` 補上「接下來預測」跟「定投高點回本風險」的 README 截圖跟說明（兩個功能上線時漏掉沒更新 README），順便更新功能摘要清單、更新紀錄、專案結構模組列表
- 多使用者化第 4 步：收緊 tenancy migration（`0004`）——`user_id` 改 NOT NULL，5 張表的主鍵改成複合鍵（`target_allocations`/`position_notes`：`(user_id, symbol)`；`transaction_notes`：`(user_id, transaction_id)`；`transactions`：`(user_id, id)`），讓不同使用者可以持有同一個標的代號/交易筆記而不會撞鍵；`investment_goals` 拿掉獨立的 `id` 欄位，改用 `user_id` 直接當主鍵。`position_snapshots` 維持原本的 `id` 單獨主鍵不變。SQLite／PostgreSQL 都支援（PostgreSQL 分支動態查詢既有主鍵約束名稱，不寫死假設）。新增 `tests/test_migration_0004.py`，含「Render 現況」情境驗證：既有資料在 migration 後完整保留並正確歸戶
- 修正 owner 帳號登不進去的問題：`OWNER_EMAIL`/`OWNER_INITIAL_PASSWORD` 設定之前就先部署過的話，`ensure_owner()` 會用內建預設值（`owner@localhost` / `owner`）建一個佔位 owner 帳號並寫進資料庫；之後補設定這兩個環境變數重新部署，程式只會把既有 owner 那筆的 `is_owner` 繼續設成 True，不會更新它的 email/密碼，導致「明明設定了卻登不進去、密碼其實是舊的預設值」。改成：找不到 email 對應的使用者、但已有一筆 `is_owner=True` 的佔位帳號時，把該筆的 email/密碼改成現在設定的值（同一筆資料，不會產生重複帳號）；一旦改好，之後開機 email 直接對得上，不會再被動到，之後真的改密碼也不會被蓋回去
- 多使用者化第 3 步：新增 email + 密碼登入（`/login` `/register` `/logout` + 樣板），中介層擋掉未登入的請求（`/api/*` 回 401、其他轉 `/login`）。首頁跟所有 `/api/*` 現在都綁在使用者身上（透過 request ContextVar → `Repositories()` 自動按使用者隔離，不用改 40 個路由簽章）。首頁 header 顯示 email + 登出；非擁有者看到「連結 Firstrade 開發中」空狀態；`/api/refresh` 只開放給擁有者。實測兩個帳號 HTTP 層完全隔離
- `87c95c9` 全系統 bug 稽核修正三個問題（issue #148）：分析師評等欄位 Yahoo 回傳字串 "none" 時被誤當成真評等顯示（用真實資料重現，IONQ）；大盤下跌情境模擬對算不出 Beta 的標的靜默當成 beta=0、低估跌幅卻沒有提示，現在會揭露哪些標的被排除；配息月曆「本月」預測沒有排除已發放過的股利，同標的本月已領過的股利可能又被列成即將發放
- 修正正式環境登入一律 500 的問題：Render 免費方案沒有 Shell，手動跑 `alembic upgrade head`這條路走不通，改成 app 開機時自動跑 migration（`run_pending_migrations()`）；沒有 `alembic_version` 記錄的資料庫會先推斷目前的表結構對應到哪個版本再補跑剩下的，處理「`users`/`firstrade_credentials` 表已被舊版 `create_all()` 建出來、但 6 張表還缺 `user_id`」這種卡在中間的真實情境，既有資料保留並回填給 owner，不會被清空。另外 `APP_SECRET_KEY` 沒設 / DB 結構跟現在的 model 對不上時，改成開機當下就在 log 報清楚錯誤（`check_app_secret_key()` / `check_schema_matches_models()`），不再是點登入才跳出一片空白的 Internal Server Error

## 2026-08-30

- `bec6ad4` 「定投高點回本風險」新增 3個月/半年/1年/2年 門檻快選按鈕（issue #136），點下去直接帶入對應天數重新查詢，自訂天數欄位留給更長的門檻用；核心邏輯（issue #122）不變，純前端 UX 改善
- 多使用者化第 1 步（見 `docs/multi-user-architecture.md`）：新增 `users` / `firstrade_credentials` model、`app/interface/auth.py`（bcrypt 密碼雜湊 + itsdangerous 簽名 session cookie）、`app/infrastructure/crypto.py`（Fernet 加密 Firstrade 憑證），導入 Alembic（`0001_baseline` 基準線 + `0002_users_creds`）。純基礎建設，還沒接進任何路由
- 多使用者化第 2 步：6 張使用者資料表加上 `user_id`（nullable + index，migration `0003`），從 `OWNER_EMAIL` 建立 owner 帳號並把既有資料全部歸戶給它；`Repositories` 改成 `Repositories(user_id)`，每個查詢都按使用者隔離（`user_id=None` 暫時解析成 owner，第 3 步才由 `current_user` 帶入）。新增 `tests/test_repositories_tenancy.py`。仍未擋登入、無行為改動
- `196996e` 「定投高點回本風險」新增折線圖（issue #140）：完整歷史股價圖上把每個符合門檻的熊市區間淺紅底標出、高低點各標一個紅點，滑鼠移過去 tooltip 顯示細節；表格「花費時間」欄位依嚴重程度上色（<3個月綠、3個月-1年黃、1-2年紅、2年以上紅底粗體）；順便修掉 12 個月會誤顯示成「X 年 12 個月」沒進位成「X+1 年」的 bug

## 2026-08-29

大量新增功能，每個功能都走 feature branch → PR → squash merge 流程：

- `d5d8507` 配置歷史走勢改成每天只取最後一筆快照畫一個點，不再是每次刷新都新增一個點
- `650f606` 修正複利曲線圖表 hover 不會顯示數字的 bug
- `7fc1741` 把基本面/財報日/新聞等逐檔序列的 yfinance 請求改成並行抓取，明顯縮短查詢時間（3-5倍）
- `6689e01` 修正持股歷史走勢／再平衡回測圖表 hover tooltip 需要多次嘗試才會顯示的 bug
- `e63cee7` `98ce48b` 新增「個股複利體質檢查清單」（issue #36）：獲利能力、財務體質、成長性、規模、歷史長度、歷史複利是否成立等客觀檢查，不給總分
- `9c44559` `b6d6c83` 新增「持股相關性矩陣」（issue #45）：近 1 年每日報酬率皮爾森相關係數，顏色矩陣呈現
- `5346fb0` `dfe4b48` 新增「貝塔調整建議」（issue #46）：風險平價簡化版，1/波動度加權
- `33bf08c` `abfa83e` 新增「情境模擬」（issue #47）：輸入假設大盤跌幅，用貝塔粗算組合估計跌幅
- `735880a` `419b21f` 新增「匯出 PDF」（issue #48）：瀏覽器列印 + 專用列印樣式
- `e51f7d5` `8dcfce1` 新增「匯出交易紀錄」CSV（issue #49）：完整交易紀錄 + 已實現損益明細
- `697f51d` `df45371` `6fcfd28` `cfb2dda` 新增「定期定額比較」（issue #50）：DCA vs 一次投入，後續加上多條比較標的、半年頻率、多筆投入方案比較
- `c15cae3` `2c38e1f` 新增「股利再投入試算」（issue #62）：DRIP vs 領出現金的長期複利差異
- `cadd6b6` `77fc791` 新增「稅務效率分析」（issue #63）：未實現虧損部位的節稅候選估算
- `897a045` `120ee50` 新增「持股集中度歷史走勢」（issue #64）：HHI 指數跟最大單一持股佔比走勢
- `af82546` `a66573c` 新增「配息月曆」（issue #65）：依歷史股利月份規律推算未來 12 個月配息
- `833a141` `9dc8436` 新增「目標達成進度追蹤」（issue #66）：設定目標金額/日期，追蹤進度跟所需年化報酬率
- `b11cb27` `c47854a` `e4acf4f` 全站破折號 `—`/`–` 統一改成單一 `-`，精簡多個側邊選單標籤
- `51b113c` `6704484` `f2b375a` `705d34f` UI 調整：修正統計數字區塊換行/重疊問題（daisyUI `.stats` 改用 grid 而非 flex）、HHI 圖表說明改白話文、DCA 表單縮小成單行、比較投入方案跟主表單重複時自動去重避免圖表線條重疊、持股筆記預設唯讀顯示（點「編輯」才變成可編輯表單）
- `6315e45` 重寫 README 功能列表，涵蓋這批新增的所有分析工具
- `a9a3487` firstrade 套件安全查核：人工確認套件只會呼叫 `api3x.firstrade.com`，鎖定套件版本（`firstrade==0.0.39`），新增 `scripts/verify_firstrade_domains.py` 自動掃描套件原始碼裡的網址，並接進 CI（`requirements.txt` 有異動時自動跑一次），避免未來套件升級時網域悄悄改變卻沒發現
- `2a5fa9f` 新增「定投高點回本風險」（issue #122）：掃描標的完整歷史股價，列出每一次買在高點要等很久（預設超過 60 天，可調整）才回到原本高點的時間區間，含高點/最低點日期價格、最大跌幅、回本日期或「尚未回本」、花費時間
- `bcd6d3b` 修正空持股/未設定目標配置時整頁 JS 崩潰的 bug（issue #126）：目標達成進度追蹤／持股健康度總覽的 JS 綁定沒跟著 HTML 的 `{% if snapshots %}` 一起擋，未捕捉的例外會讓同一個 `<script>` 區塊後面所有功能（股利再投入試算、複利曲線等）全部失效；另外複利曲線「隱藏我的持股」勾選框在沒設定目標配置時也會有同樣問題，一併補上 null 檢查
- `f484b3d` 總覽統計卡片下方新增「接下來預測」（issue #129）：以目前 XIRR 年化報酬率複利推算 1 個月／1 季／半年／1 年後的預估市值跟預估變動金額/百分比，純粹是「照現在速度走下去」的參考，不是報酬預測
- `8559167` 「接下來預測」新增 3/5/10/20 年後（issue #132），放在可收合的區塊裡、進站時預設收合，避免極端年化報酬率複利多年後的誇張數字一進站就直接顯示
- `e6ae3f6` 月度/年度績效報告多兩個報酬數字（issue #48 相關）：原本只有「用目前股數回推期間市值」的組合價格報酬，容易被誤會；新增「本期資金加權報酬 (XIRR)」（用交易紀錄還原起始日持股，期間內每筆買賣按實際日期計入，年化）跟「自買入以來總報酬」（相對實際成本、不分期間），三個數字各自標清楚定義
- `2503986` 目標達成進度追蹤新增「以目前 XIRR 推估達標日期」跟一條投影曲線：`current_value·(1+XIRR)^t = target` 反推達標時間，畫出照目前速度走下去的市值軌跡 vs 目標水平線；報酬率為 0/負時顯示「達不到」
- `901332d` 重截 README 全部 26 張截圖為深色模式（先前混雜白天模式、各區塊假資料不一致），新增 `scripts/seed_demo_data.py`：可重現的拋棄式假資料 fixture，含持股/交易/筆記/目標/月度快照，`_check()` 自我驗證，拒絕非 sqlite 的 DATABASE_URL
- `7081f34` DDD 重構第一、二階段：31 個扁平 `app/*.py` 依職責搬進 `domain/{portfolio,analytics,income,goals}`／`infrastructure/`／`interface/` 分層；新增 `infrastructure/repositories.py`（`Repositories` context manager），路由層所有 `SessionLocal()` + `db.query` 拔掉，改走 repository，`interface/http.py` 淨 -196 行。`app/main.py` 變 1 行 ASGI 薄殼，`uvicorn app.main:app` 不變，render/CI 照舊。無行為改動、25/25 測試通過
- `1e0c5e5` DDD 重構第三階段：新增 `application/`（`dashboard.py`／`goals.py`／`tax.py`），首頁那段 ~90 行的 context 組裝跟其他有編排邏輯的路由搬進 service 層；新增 `infrastructure/market_data.py` 作為唯一 import `yfinance` 的地方，11 個 domain 模組改走這個 gateway。README 專案結構章節重寫，附分層職責表跟「為什麼這樣分層」說明。無行為改動、首頁 HTML 逐 byte 相同

## 2026-08-28

- `9936fc1` `58873b8` 新增「投資組合複利曲線」：累積報酬統計、隱藏切換、進站預設自動載入
- `22bd7c0` `4deaf64` 新增「複利曲線估算」（issue #35）：實際複利路徑 vs 幾何／算術平均平滑曲線推算
- `84f88f0` 目標配置存檔／刪除後自動重跑回測，不用手動再按一次
- `b7f80ab` 修正目標配置權重加總檢查門檻誤判正常 1% 誤差的 bug
- `75fce75` 修正 XIRR 在槓桿（flex）模式下算出離譜數值的 bug
- `37ad9c2` `68565b1` 目標配置新增／編輯／刪除改成局部更新（optimistic update），不用整頁重新整理

## 2026-08-27

- `d3fe65c` `9c45c32` 新增「匯出報告」CSV（issue #20）
- `a3d72e2` `0681d03` 新增「持股筆記」（issue #19）
- `7a97976` 現金部署建議新增「調整前後配置」對照
- `d22805d` 產業分類名稱改英文，「ETF／其他」拆成已確認 ETF 跟未分類兩類
- `412bf12` `9a29ce1` 新增「現金部署建議」（issue #16）：只用新資金加碼，不賣出既有部位
- `c90c818` `1ff5f4c` 配置圓餅圖跟走勢圖顏色統一，「其他」改名
- `8241770` `3072a32` 新增「配置歷史走勢」圖表（issue #15）
- `d67dc93` 新增「產業別配置圖」（issue #14），擴充「建議」卡片規則
- `115f4bc` `6ac49bd` 新增「股利追蹤」（issue #21）：近 12 個月股息收入與殖利率
- `295cf96` `1be921c` 新增 XIRR（資金加權年化報酬率）
- `0e9de77` `9de004d` 新增「海外所得試算」：台灣稅務居民適用
- `55b4772` `6ff7073` 新增交易紀錄同步跟 FIFO 已實現損益追蹤（issue #22）
- `6486ecd` 「建議」卡片新增進階規則：近期大幅波動、即將公布財報、歷史最大回撤
- `0195c00` `1656961` `fea65ac` 新聞關鍵字多空上色、基本面／風險／分析師評等數字上色、破折號改連字號、槓桿模式數字四捨五入
- `6698293` `56f1888` 表格欄位標題可點擊排序
- `a88abcf` 儀表板細節優化：側邊欄 logo、缺財報日期留空、抑制 ETF 誤導快取徽章
- `278243b` 修正 `_fetch_ok` 誤判成功的 bug（只有 PEG 欄位的回應被誤判為正常資料）
- `0649bbf` `fb3e9b9` `54f7250` `535d1ad` `f98ab97` `bd5f2b7` `aa803b1` `3d4e64b` `b75853b` `ec9fcaf` 排查 Render 上 Yahoo quoteSummary API 回 Invalid Crumb 導致基本面資料抓不到的問題，一連串診斷 log／CSRF 實驗後確認是 Render 的 IP 被擋，改成用 GitHub Actions 排程抓資料存進資料庫繞過（issue #9）
- `91f7fad` 新增左側導覽選單，方便跳轉各區塊
- `7102669` `219d42c` 新增風險／波動度指標、持股基本面資料、大盤熱門標的走勢
- `d225e0c` 修正 CASH 現金列改用 Firstrade 官方 `cash_balance`，不再用會隨即時報價漂移的殘差計算

## 2026-08-26

- `6d28b27` 修正「近期市場動態」把合成的 `CASH` 現金列誤當成真實股票代號查詢的 bug（跟 Nasdaq 上市代號 CASH 撞名，導致顯示不相關公司新聞），刷新 README 截圖跟更新紀錄
- `274bfc0` 拿掉頁首圖示不必要的白底圈（圖示本身已有實色背景），放大圖示
- `043c173` 換成使用者提供的柴犬圖片，壓縮到 128px 內嵌（原圖 1254px、1.1MB 太大）
- `e730193` 改用使用者提供的柴犬 PNG 圖片（base64 內嵌）取代手繪 SVG，當作 favicon 跟頁首圖示
- `6da9286` 加寬圖示臉型/腮幫子，更像柴犬
- `f5213e7` 重畫 favicon/頁首圖示，更接近參考圖的柴犬風格（原創畫作，非直接使用有浮水印的參考圖）
- `905eede` `def8719` 每次「重新抓取持股」時，連同 USD/TWD 匯率一起存一筆快照（`exchange_rate_snapshots` 表），首頁改讀資料庫最新一筆，不再每次載入頁面都即時查匯率；再平衡回測改成一進頁面就自動載入（前提是已設定目標配置），跟持股歷史走勢一致
- `7b5beb6` 刷新 README 截圖反映目前介面，補上功能更新紀錄
- `9403837` 縮小過大的深色模式切換圖示
- `c89d05f` 持股歷史走勢／再平衡回測新增「移除我的持股組合」勾選框，比較線不再被持股中最晚上市的標的（例如比特幣現貨 ETF）限制住最早的可比較日期
- `a4378b0` 再平衡回測支援多條比較基準（分號分隔），各自列出報酬率、最大回撤、年化波動度；確認台股代號（如 `0050.TW`）可以直接拿來比較
- `b2ab0da` 持股歷史走勢的「比較標的」從單一加權組合改成支援多條線（分號分隔）
- `709a2d9` 持股同步新增現金部位：改用 Firstrade 帳戶官方總值反推未投入現金，存成合成的 `CASH` 列，計入總市值但不計入集中度風險提醒；欄位標題拿掉多餘的 `(USD)`

## 2026-08-25

- `6fa2d18` 目標配置表格的「差距」欄位改成依正負號上色（正綠負紅）
- `0290af8` 目前持股表格新增「漲跌幅」欄位（現價相對買入均價的百分比）
- `bdf0907` 再平衡回測圖表加上重大波動日標註、hover 提示，跟持股歷史走勢一致
- `63ed847` 重畫 favicon/頁首圖示、放大配置圓餅圖、現價依漲跌上色、目標配置表格加上「目前」佔比欄
- `5378a2d` 刷新 README 截圖（台幣卡片、買入均價欄、不再平衡對照線、代號自動完成）
- `0bdbfd7` `71c2e91` `5c6b26f` 新增總市值／未實現損益的台幣換算（USD/TWD 參考匯率）
- `cc9099f` 新增黑白手繪柴犬 favicon 跟頁首圖示
- `eef99b6` 目前持股表格新增買入均價／現價欄位，配置圓餅圖移到表格下方
- `48719e2` 新增代號自動完成（目標配置、比較標的、比較基準），回測圖表加上「不再平衡」對照線、重大波動標記 hover 提示
- `231122d` README 截圖拆成各區塊分開的深色模式截圖
- `6a36e63` 修正最大回撤比較的方向判斷反了的 bug，拿掉破折號，分析文字分行顯示
- `a32255f` 目前持股表格加上目前／目標佔比並排、新增「近期市場動態」（大漲大跌提醒 + 新聞標題）、持股歷史走勢圖表加上重大波動日標註跟回撤/波動度分析
- `cbdd72c` 防止選到未來或空區間的日期範圍導致回測算出無意義結果，日期選擇器預設抓最近一年並限制不能選未來
- `eb62672` `5db52a0` 重寫 README（含截圖），按鈕改成黑白配色
- `6d78362` 修正圓餅圖顏色遺失的 bug、換成黑白 SVG 深色模式圖示、重新設計區塊標題
- `69fe4d5` 改用 daisyUI 重新設計介面（含可用的深色模式）、支援自訂加權組合比較基準、縮小圓餅圖並加上明細提示
- `bf66daa` 修正「每月再平衡」在月曆最後一天非交易日時會整月靜默跳過的 bug，新增持股歷史走勢／目標配置編輯刪除／回測圖表標註
- `5bc5f46` 修正 Firstrade 持股欄位對應（正確欄位是 `cost`/`last`，不是文件猜測的 `cost_basis`/`last_price`），加上 dotenv 讀取，`.gitignore` 排除 session cookie 檔
- `2e26afa` 改用 Tailwind CSS 重新設計介面、加上統計卡片、修正 `datetime.utcnow()` 棄用警告
- `2fec883` MVP：Firstrade 自動登入同步、配置建議引擎、再平衡回測引擎、網頁儀表板
- `aa02da1` 新增專案 README
- `158253f` 初始 commit
