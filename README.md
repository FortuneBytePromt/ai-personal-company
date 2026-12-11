# AI 公司

把常駐型 AI agent（Claude Duet、Grok Bot、Meta Muse 等）當成一間公司來運作的手冊與 skill。決策者只負責拍板；總管接下交辦、分類、派給部門、追進度，再把要決定的事壓成一頁匯報。

架構與平台無關：同一套職位和規則，可以整間公司只用一個平台跑，也可以換平台。

## 內容

| 位置 | 是什麼 |
| --- | --- |
| `AI 公司營運手冊.md` / `.docx` | 公司手冊：名詞、決策權、權限清單、專案流程、通訊協定、職責卡、所有模板 |
| `工作守則.md` | 決策者明定的工作準則：花錢對外先確認、評估先不實作、創作先拆解、進度回報格式、派工分頁規則、嚴格派工鎖、業界三條防翻車鐵律，開工前必讀 |
| `測試/` | 工作守則驗收測試：15 個測試案例、裁判指令、執行紀錄範本、結果紀錄。改規則後整包重跑 |
| `skills/ai-company-operations/` | 公司規則 skill，全公司共用，每個 agent 都要有 |
| `skills/aico-*/` | 10 個職位 skill，一個職位一個 |
| `skills-duet/` | 給只有一個 agent 的平台用的合併版：五個部門合成 `aico-departments`，學習教練和領域顧問合成 `aico-advisors` |

## 職位

| skill | 職位 |
| --- | --- |
| `aico-chief-of-staff` | 總管 |
| `aico-product-manager` | 產品經理 |
| `aico-red-team` | 紅隊 |
| `aico-learning-coach` | 學習教練 |
| `aico-domain-advisor` | 領域顧問 |
| `aico-rnd` | 研發部 |
| `aico-intel` | 情報部 |
| `aico-marketing` | 行銷部 |
| `aico-sales` | 業務部 |
| `aico-operations` | 營運部 |

## 怎麼裝

- **Claude / Claude Duet：** 存成 Claude 帳號的 skill，Duet 共用同一個帳號的 skill。裝 `ai-company-operations`、總管、產品經理、紅隊，再加 `skills-duet/` 的兩個合併版就齊了。
- **Grok Bot 等支援 SKILL.md、能開多個 agent 的平台：** 一個職位開一個 agent，把對應的 `skills/aico-*` 開給它；`ai-company-operations` 開給全部。
- **不能裝 skill 的平台（例如 Muse）：** 把 SKILL.md 內容貼進指示，或放進共用的檔案空間，在指示裡寫「做事前先讀這份」。

每個職位 skill 開工時會先找 `ai-company-operations`；找不到就改讀公司大腦的權限清單和通訊協定。每項「調用的能力」都寫了「平台有對應 skill 就用，沒有就照這幾步做」，所以換平台不會斷。

## 名詞

- **公司大腦：** 所有 agent 共用的檔案空間，進度和紀錄都寫在這裡，不靠 agent 自己的記憶。
- **公司信箱：** 所有 agent 共用的信箱，用固定格式的主旨互相派工和交件。
- **拍板：** 決策者做最後決定。花錢、對外發送或發布、簽約、刪資料、改帳號權限這些收不回來的事，一律要拍板。
- **權限清單：** 寫明每件事是「直接做／做完再報告／先問再做／絕對不能做」，沒寫到的一律先問再做。
