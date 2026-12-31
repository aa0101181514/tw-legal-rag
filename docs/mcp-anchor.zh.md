**中文** | [English](mcp-anchor.md) | [日本語](mcp-anchor.ja.md)

# Remote MCP Anchor 搜尋 Bundle

自 2026-06-04 起,hosted Remote MCP 端點 `https://tlr.dr-legal.com.tw/mcp` 的
`search_judgments` 改用 anchor 式回應。

本文適用於 hosted MCP 工具面。開源 CLI 維持 retrieval-only,仍以 TLR 為遠端檢索
端點。

## 改了什麼

Remote MCP 流程中的 `search_judgments` 現在回傳 anchor bundle。伺服器先讀入最相關
判決的理由摘錄,回傳：

- `allowed_citations`:可作為 authority 引用的 citation ID。
- `judgments`:理由摘錄實際被讀入本次回應的判決。
- `unread_candidates`:理由未被讀入 bundle 的候選：原因可能是 payload 額度、全文
  無法取得/為空,或(對 `search_bundle` 而言)落在 `read_top` 之外。各附 `reason`,
  不得引為 authority。
- `verification_instructions`:要求下游 AI 只引用 `allowed_citations` 的規則。

只有列在 `allowed_citations` 的判決可以作為法院論理引用。

## 為什麼

先前的純 listing 流程,太容易讓下游 AI 引一個真實的台灣案號,卻對該案捏造或錯掛
法律命題。anchor bundle 給 AI 讀入的摘錄而非只有標題,降低這種「標題式誤引」風險。

伺服器仍不呼叫任何 LLM,只做檢索與打包。任何答案都由使用者自己的 AI 工具生成。

## 重要限制

這不保證下游 AI 忠實。TLR 無法控制檢索之後的 Claude、ChatGPT、Gemini 或本地模型。
anchor bundle 降低標題式誤引風險,但使用者仍應自行檢視引用的判決。

`unread_candidates` 不是 authority,只作為檢索中介資料附上,不得引為法院論理。

## 與 CLI bundle 及 hosted `search_bundle` 的關係

CLI 的 `pack` 指令把判決與引用規則打包給使用者自備的 AI 工具。CLI 在本地組 bundle
且讀入每一筆回傳判決,所以其 `allowed_citations` 永遠與內含摘錄一致。

Hosted Remote MCP 對兩個工具套用同一套 read-whitelist 哲學：

- `search_judgments`(anchor):伺服器在 payload 額度內讀入最相關摘錄;
  `allowed_citations` 只含摘錄實際被讀入的判決。
- `search_bundle`(hosted `/v1/pack`):當 `read_top < max_results`,只有前
  `read_top` 筆被完整讀入。自 2026-06-26 起,`allowed_citations` **只**含這些已讀
  判決;其餘結果仍列在 `judgments` 供瀏覽,但移入 `unread_candidates`,不得引為
  authority。(先前未讀結果曾被錯誤地以空殼形式列入 `allowed_citations`，已修正。)

三個介面規則一致:只引用 `allowed_citations`;`unread_candidates` 視為檢索中介
資料,非 authority。

## v1.1: `case_history` 與見解層自查

- 已讀判決(`fulltext_available=true`)附 `case_history`:資料庫記錄的上下審級
  (`upper` / `lower`,各項含 `citation_text`、`doc_type`、`jdate`、`main_flag`)。
  `main_flag` 以「主文含「廢棄」」或「主文含「撤銷」」開頭時,該判決已被上級審全部或一部推翻(括號內為主文處置,2026-12-02 起),被推翻的部分不得當現行有效見解引用。
  無上級審記錄僅代表資料庫未收錄,不代表裁判確定。
- `verification_instructions.rules` 新增 OPINION-LAYER SELF-CHECK:要求下游模型
  作答後逐一核對見解出處、裁判結果方向(勝訴/敗訴/廢棄/駁回/發回)、以及
  `case_history` 的廢棄標記。
- `search_judgments` 對完整裁判字號自動切換精確調卷;查無時 `note` 欄位明示
  「查無不代表不存在,不得臆測」。

## 2026-07-26: 重複查詢指引與過期 token 復原

Hosted MCP 面兩項面向 client 的行為更新：

- **工具描述現在指示重用 bundle。**`search_bundle` 與 `search_judgments` 告訴
  client:同一問題若在對話稍早已搜尋過,重用那些結果,不要重發相同查詢。相同查詢
  回傳相同判決;堆疊重複 bundle 會劣化答案品質。
- **過期 `result_token` 錯誤改為可行動。**`get_judgment_fulltext` 帶過期或不符的
  `result_token` 時回 HTTP 400 `result_token_invalid_or_expired`,並提示重跑一次
  搜尋取得新 token。(文件不存在的 HTTP 404 不變。)

## 2026-08-04: `get_legal_reference` — 行政函釋字號精確查詢(hosted MCP)

Hosted MCP 新增第四個工具 `get_legal_reference`(另有 REST
`POST /v1/legal_reference`),以**發文字號**精確查詢台灣主管機關行政函釋/令函,
回傳全文與**效力狀態欄位**。開源 CLI 目前未接此工具;本工具同樣**不呼叫任何 LLM**。

### 用途

引用函釋前的存在性與效力驗證:書狀或法律分析引到「台財稅第○○號函」時,先查這支
函釋是否存在於語料庫、資料庫是否記錄其已廢止/停止適用。

### 輸入

- `serial`(必填):發文字號,如 `台財稅第881945861號`、`(79)台勞保二字第17914號`。
  伺服器端自動正規化:全半形、臺/台、「字第」/「第」、尾綴「函/令/公告」、
  中文數字(第○六八五四號)、年度前綴(（79）)等格式差異都會收斂,不需先整理格式。
- `authority`(可選):機關名稱提示,僅用於同字號多機關時的排序,不做過濾。

裁判字號(含「年度」,如 `112年度台上字第9號`)會被擋下並提示改用
`search_judgments`：函釋與判決是兩類文書,永不混排。

### 輸出

`matches[]` 每筆含:`authority`、`serial_no`(正規化後)、`title`、`issue_date`、
`fulltext`、`source_url`,以及效力狀態欄位:

| `status` | 意義 | 呼叫方應對 |
|---|---|---|
| `active_verified` | 資料庫已驗證仍為現行有效 | 可引用(仍建議核對原文) |
| `unknown` | **尚未完成效力驗證** | 不代表失效、也不代表確認有效;引用前向主管機關法規系統確認 |
| `repealed` / `ceased` | 資料庫記錄已廢止/停止適用 | 勿引為現行有效法源 |
| `superseded` | 已被後令取代 | 改查 `superseded_by` 所指字號 |

`status` 為 `unknown` 時回應會附明確警語,不隱藏、也不假裝 active。彙整/修正令
一筆記錄可能涵蓋多支字號,以其中任一支字號查詢皆可命中。

### 查無的語義(重要)

查無時回傳收錄範圍聲明(收錄機關數與筆數)。**查無不代表該函釋不存在**，本庫非
全量收錄,不得因查無而認定字號有誤或函釋係捏造。查無的字號會回饋為語料補收的
優先參考(用量驅動涵蓋率)。

### 限制

- 效力狀態為**資料庫記錄**,非法律意見;引用前請以主管機關公告為準。
- 回傳為主管機關行政函釋/命令資料,**非法院裁判**,不得作為法院見解引用;每筆
  回應皆附此提醒。
- 函釋的主題/關鍵字探索請用 `search_legal_references`(見下節);本工具是這對
  工具中負責精確查證與效力核驗的一半。

## 2026-08-08:`search_legal_references`:函釋語義檢索(hosted MCP)

hosted MCP 新增第五個工具 `search_legal_references`(亦提供 REST
`POST /v1/legal_references/search`):以**自然語言**對台灣行政函釋/令函、
行政規則、釋字與憲判字做語義檢索。與本介面其他工具一樣
**全程零 LLM**,且**刻意不做相關性判斷**:只回傳語義相似候選,判斷權交給
呼叫端模型。

### 輸入

- `query`(必填):自然語言主題查詢,如「扣繳義務人未依限申報扣繳憑單之處罰」。
- `authority`(可選):機關名稱精確過濾,如「財政部」。與 `get_legal_reference`
  的 hint 不同,此參數**會過濾**。
- `source_kind`(可選):`administrative_interpretation` /
  `administrative_order` / `tax_interpretation` /
  `constitutional_interpretation` / `constitutional_judgment` 之一。
- `max_results`(可選,1–10,預設 5)。

裁判字號會被拒絕並提示改用 `search_judgments`,與 `get_legal_reference` 同。

### 輸出

`results[]` 每筆含 `citation`、`serial_no`、`authority`、`title`、
`issue_date`、`source_kind`、與 `get_legal_reference` 同一套效力 `status`
欄位、相似分數 `score` 與摘錄 `excerpt`。未通過伺服器端確定性完整性檢核的
候選(含資料庫記錄為已廢止/停止適用者)會被剔除並**計入 `rejected`**:
剔除必揭露,絕不靜默。

### 呼叫端自驗契約(本工具的核心)

回傳為**語義相似候選,不是已驗證的答案**。分數高不代表與你的問題相關、
不代表現行有效、也不代表具權威性。引用任何候選前,呼叫端模型必須:

1. 閱讀摘錄,自行判斷相關性;
2. 以候選的 `serial_no` 呼叫 `get_legal_reference` 取得全文與效力狀態
   (`repealed`/`ceased` 勿引為現行法;`unknown` 為效力未驗證);
3. 只引用在取回全文中逐字存在的文字。

兩工具成對設計:`search_legal_references` 找到真實字號,讓模型不必憑記憶
臆測字號;`get_legal_reference` 再驗證存在性、原文與效力。

### 限制

- 查無結果**不代表**不存在相關函釋:本庫非全量收錄,語義檢索亦非窮舉。
- 回傳為主管機關資料,**非法院裁判**:不得引為法院見解,不得與判決引用
  混排;每筆回應皆附此提醒。
- 函釋與判決維持嚴格分流:本工具絕不回傳判決,判決工具絕不回傳函釋。


## 2026-08-20 更新（search_bundle / get_judgment_fulltext）

- `search_bundle` 回應頂層新增 `result_token`：bundle 內任一 doc_id（含
  `unread_candidates`）皆可用 `get_judgment_fulltext` 補讀全文。unread 判決
  「列出但未讀不可引」的紀律不變，補讀後始可引用。
- `judgments[]` 新增 `hit_excerpt`（命中段落預覽）。引用請以理由全文為準，
  勿以此欄代替全文核對。
- `get_judgment_fulltext` 新增 `excerpt_offset` 參數與 `fulltext_total_chars`
  欄位；`fulltext_truncated=true` 時以 offset 續讀。請讀到相關章節再下結論，
  勿憑首窗斷定某論述不存在。
- 詞彙檢索模式（`keyword` / `phrase`）改為相關性排序；零命中回空。

## 2026-11-11：裁判日期與法院篩選（`search_judgments`／`search_bundle`）

兩個裁判檢索工具及其 REST 端點均接受以下選填參數。自 2026-11-22 起，預設搜尋也可直接在查詢中指定最高法院或最高行政法院。另傳 `court` 時，以該參數為準。

- `date_from`、`date_to`：限定**裁判日期**，格式 `YYYY-MM-DD`。
- `court`：法院全名，如 最高法院、智慧財產及商業法院、臺灣臺北地方法院。
- `sort`：`relevance`（預設）或 `newest`（裁判日期新到舊）。

說明：

- 寫在 `query` 裡的日期或「最新」等字樣**不會**限定日期。伺服器偵測到這類字樣而未使用上述參數時，回應會附 `search_hint` 提示改用參數。
- 有套用篩選時，回應以 `filters` 回顯實際條件；查無結果時 `filters.note` 會說明資料庫收錄通常落後裁判日約 7 至 10 日，查無不代表該裁判不存在。
- 無法辨識的法院名稱或不存在的日期會回參數錯誤，不會默默忽略。
- 完整裁判字號仍走精確調卷；自 2026-12-02 起篩選條件同樣適用於精確調卷。
- CLI：`twlegalrag search|pack "…" --from 2026-10-01 --to 2026-10-31 --court 智慧財產及商業法院 --newest`。


## 2026-11-12：案件類別篩選（`search_judgments`／`search_bundle`）

兩個裁判檢索工具及其 REST 端點均接受選填參數 `case_type`，值為 `刑事`、`民事` 或 `行政`。

說明：

- 問題明顯屬於某一類程序時使用；不確定時不要帶，同一爭點可能出現在其他類別的裁判。
- 憲法法庭裁判、懲戒裁判等不屬於上述三類，指定類別時不會回傳。
- 有套用時，回應的 `filters` 會回顯 `case_type`；查無結果時 `filters.note` 會提示可拿掉 `case_type` 再試。
- 無法辨識的類別，或類別與 `court` 互相矛盾時，會回參數錯誤，不會默默忽略。
- 完整裁判字號仍走精確調卷；自 2026-12-02 起篩選條件同樣適用於精確調卷。
- CLI：`twlegalrag search|pack "…" --case-type 刑事`。


## 2026-11-12：讀入前的相關度確認與重複裁判合併（`search_judgments`／`search_bundle`）

伺服器把裁判理由讀入 bundle 之前，會先確認命中的段落與查詢是否直接相關。輸入參數沒有變動，回應多了兩種 `reason` 與一個選填欄位。

- `reason: "low_relevance"`：命中段落與查詢的相關度不足，該裁判的理由沒有讀入 bundle，不在 `allowed_citations` 內。讀全文的名額由排在後面的結果遞補。
- `reason: "duplicate_judgment"`：同一份裁判書以多個字號出現時只讀一次，其餘列為未讀，`note` 會指出已讀的那一筆 `citation_id`，請引用該筆。
- `relevance_note`：所有候選的相關度都不足時，`allowed_citations` 為空，並附這個欄位說明沒有任何裁判被讀入。此時請改寫查詢，或向使用者說明本資料庫未找到直接對題的裁判；這不代表該類裁判不存在。

說明：

- 名次與 `citation_id` 的編號不變，改變的只有哪幾筆被讀入。
- 被列為未讀的裁判仍在 `judgments` 供瀏覽，也可用 `get_judgment_fulltext` 補讀全文後再決定是否採用。
- 完整裁判字號的精確調卷、`sort=newest`，以及 `search_type` 為 `keyword` 或 `phrase` 的查詢不做相關度確認。
- 用戶端不需要修改。只認 `allowed_citations` 的既有整合會自動得到較乾淨的引用範圍。


## 2026-12-02：字號調卷套用篩選、上訴審結果標示、審級旗標（`search_judgments`／`search_bundle`／`get_judgment_fulltext`）

- **完整裁判字號的精確調卷會套用篩選條件。** 同一字號在民事庭與刑事庭可能各有一件；帶 `case_type`、`court`、`date_from`、`date_to` 時，只回傳符合條件者。有同字號裁判因條件不符而未列入時，回應會說明筆數與類別。先前的版本在此情形會把兩件都回傳。
- **所有檢索路徑在回傳前統一複核篩選條件。** 不符 `court`、`case_type` 或日期條件的裁判不會出現在 `judgments`、`allowed_citations` 或 `unread_candidates`。
- **中文數字與全形數字的字號可辨識**，例如「八十一年度台上字第七四九號」與「81年度台上字第749號」視為同一查詢。
- **字號查無時區分原因。** 該法院該字別在本庫最早收錄年度之前的字號，回應會註明不在收錄範圍及最早年度（例如最高法院「台上」字裁判最早為 85 年度）；其餘情形維持「查無不代表不存在」的說明。兩者都不得據以推論該裁判不存在或字號有誤。
- **第一審以外的裁判，列表改顯示主文處置。** `listing` 的「判決結果」欄（原告勝訴、敗訴等）僅用於第一審；上訴審、抗告審、再審改為「主文處置」，內容取自該裁判主文，例如「原判決部分廢棄、發回」「上訴駁回」。主文無法判讀時不顯示此欄，請以全文為準。
- **`case_history` 的 `main_flag` 附主文處置。** 格式為「主文含「廢棄」（原判決部分廢棄、其餘上訴駁回）」，括號內可看出全部或一部。刑事與行政裁判的用語為撤銷，對應旗標為「主文含「撤銷」」。開頭字樣與先前相同，既有的判讀規則不必修改；建議一併把「主文含「撤銷」」視為已被推翻。
- **第一審的「判決結果」以主文為準。** 主文可判讀時（例如「原告之訴駁回」或命被告給付），`listing` 顯示依主文判讀的結果；主文無法判讀時才使用資料庫既有欄位。引用前仍請以全文主文為準。
- **各級法院最早收錄的裁判。** 最高法院自 1996 年 1 月；最高行政法院自 1998 年 1 月；高等法院及分院、地方法院自 2000 年 1 月；高等行政法院自 2000 年 7 月；簡易庭自 2001 年 1 月。`search_judgments` 與 `search_bundle` 的工具說明已載明相同內容。早於上開時點的裁判不在收錄範圍，查無不代表該裁判不存在。

用戶端不需更新。

## 2026-12-05：`query` 內嵌篩選條件、處置列舉查無時由伺服器重查、裁判結果件數（`search_judgments`／`search_bundle`）

- `court=`、`date_from=`、`date_to=`、`sort=`、`case_type=` 可以直接寫在 `query` 文字裡，與 `disposition=`、`jcase=`、`offset=` 並用。用戶端的工具定義沒有列出這些參數時可用此寫法。明確傳入的參數優先；值不合法時 `query` 原樣保留。
- 帶 `disposition` 且 `query` 非空的列舉查無時，伺服器依序重查：去掉「違反」等開頭與「罪」等結尾的案由；同一組條件下的相鄰結果（`reversed_all` 與 `reversed_part` 互為相鄰，`appeal_dismissed_all` 對 `appeal_dismissed`，`claim_dismissed_all` 對 `claim_dismissed`）；最後改用一般檢索，法院、日期、類別條件不變，主文符合所求結果者排在前面。
- `search_hint` 會說明做了哪一種重查、有幾筆符合；回應的 `query` 與 `filters` 是實際執行的條件。改用一般檢索時，每筆的裁判結果以該筆的結果標示與主文為準，不可假定全部符合。
- `query` 是案由加裁判結果用語（例如 背信 無罪）而未傳 `disposition` 時，`search_hint` 會附上同一組條件下該結果的精確件數，以及逐筆列出所需的 `disposition` 值。`search_judgments` 同樣提供。
- 第一審判決結果與 `disposition` 篩選，對簡易判決、小額判決、協商判決同樣以主文為準。

## 2026-12-06：案由的口語說法、最高行政法院判字的結果標示（`search_judgments`／`search_bundle`）

- `disposition` 列舉時 `query` 比對案由（描述案情的查詢見 2026-12-23）。部分口語說法在案由欄很少出現：配偶權（案由多寫配偶身分法益）、性侵（妨害性自主）、國賠（國家賠償）、偷竊（竊盜）、誹謗與公然侮辱（妨害名譽）、解僱（確認僱傭關係）、職災（職業災害）、押金（押租金）、交通違規（交通裁決）、家暴（家庭暴力）。這類用語查無時，伺服器改以常見寫法比對並在 `search_hint` 說明；常見寫法的範圍可能較廣，請逐筆確認。原用語有結果時，`search_hint` 會附常見寫法的件數。
- 最高行政法院判字裁判依當事人稱謂標示：依舊制一審終結的案件（原告、被告）顯示第一審的判決結果；再審之訴（再審原告）與上訴（上訴人）顯示主文處置。
- 高等行政法院是行政訴訟的第一審法院：第一審字別（訴、簡、年訴等）的判決顯示第一審的判決結果；上訴（簡上、交上）、抗告與再審字別顯示主文處置。各級法院的再審字別（重再、勞再、家再、交再、簡再等）一律顯示主文處置。
- 行政訴訟第一審判決的主文撤銷原處分或訴願決定者，判決結果為原告全部勝訴；另駁回其餘之訴者為原告一部勝訴。無法如此判讀的主文（例如確認判決）沿用既有欄位值。

## 2026-12-06：`get_law_article` 回報鄰近條號、行政規則可依條或點查詢

- 法規在法條庫內、但所查條號不存在時，回應附 `nearby_articles` 與說明，列出實際存在的鄰近條號（同一條號的各條、前後條、最後一條），呼叫端不必逐一嘗試其他條號。
- 名稱不是法條庫內的法律或法規命令，但與本庫所收行政規則或專業自律規範全文的名稱（或舊名稱）完全相同時，回傳由該全文取出的指定條或點。例如：辦理強制執行事件應行注意事項、法官倫理規範、律師倫理規範。該筆結果帶 `source: "regulation_text"`、`authority`（訂定機關或團體）與原始出處連結，`regulation_document` 說明該文件。許多行政規則以點編號：點次同樣填在 `article_no`。
- 這類文件不屬於全國法規資料庫官方資料集，不隨法條庫的排程更新；所示日期為該文件在本庫的記錄日期，部分文件為訂定日而非最後修正日。引用前請以連結的原始出處為準。
- 文件的編號無法可靠判讀時，不回傳條文，只告知本庫收有該文件並附原始出處。僅在回傳條或點時 `found` 為 `true`。

## 2026-12-23：`disposition` 搭配案情、查詢寫明裁判結果、部分無罪標示、同一份裁判只列一筆（`search_judgments`／`search_bundle`）

- 帶 `disposition` 時（`search_bundle`），`query` 仍先比對案由。`query` 描述案情或爭點而沒有相符的案由時，伺服器改為比對裁判全文，只列主文含所求結果的裁判，依相關度排列（例如 `query` 為 虛擬貨幣 幣商 不確定故意，`disposition=acquitted`）。這一步在 2026-12-05 所述的一般檢索之前。`search_hint` 會說明已這樣處理；即使帶 `sort=newest`，此時也不依日期排序。
- 此時 `match_stats.basis` 為 `fulltext_relevance`，`total` 是用語重合的篇數，不是同類案件的件數，請勿當作統計。翻頁請以同一組查詢與條件帶 `offset=next_offset`。
- 未傳 `disposition`，而 `query` 把裁判結果寫成獨立的關鍵詞，且另有至少兩個關鍵詞時（例如 虛擬貨幣 幣商 無罪），`search_bundle` 會把主文符合該結果的裁判排在前面，並可能補入其他符合的裁判。`search_hint` 會說明符合的筆數。只是含有結果用語的詞（例如 無罪推定）不會觸發，帶 `sort=newest` 時也不會。只要列出該結果的裁判，請帶 `disposition`。
- 第一審刑事判決對部分罪名諭知無罪，另有科刑、免刑或不受理等諭知者，判決結果標示為「部分無罪」；刑度載於附表者亦同。
- 同一份裁判書有多個字號時，搜尋結果只列一筆，其他字號寫在 `listing`（同一份裁判另有字號），後面的結果依序遞補。兩個工具都適用。以 `disposition`、`keyword` 或 `phrase` 列舉時仍逐一列出每個字號，件數與翻頁不變；以完整字號查詢時，回傳的是您指定的字號。
- 裁判結果可能屬於同案的其他罪名、被告或請求，引用前請讀主文與理由。

## 2026-12-31：發回後的更審、發回前的前審與再審裁判（`search_judgments`／`search_bundle`／`get_judgment_fulltext`）

- `case_history` 在 `upper`、`lower` 之外另有三個清單。`after_remand` 列出發回或發交之後本庫收錄的裁判：更審裁判及審查它的裁判。`before_remand` 用於更審裁判，列出發回前被廢棄的前審裁判及作成發回的裁判。`related` 列出同一事件的再審裁判，以及再審所針對的原確定裁判。
- 這些清單的項目帶 `relation`，例如「發回後更審」「發回前之前審裁判」「同一事件之再審裁判（非上級審）」。再審是同層級的程序，不是上級審的審查：駁回再審的裁判不影響原確定裁判的效力，請勿當成上級審的結果。
- 審級鏈上有裁判發回，而本庫沒有其後的更審裁判時，以 `remand_note` 說明。發回不是最終結果：此時應說明結果不明，不得以發回裁判或下級審的結論代表該案結果。
- `history_check_url` 連到司法院裁判書系統的該裁判頁面，頁面底部「歷審裁判」列有該系統記錄的各審裁判，可用來確認後續歷程與是否確定。
- 確認針對同一份裁判的才附連結。同字號有數份裁判而無法確認是哪一份時，該項目沒有 `doc_id`，改以 `note` 說明並列出 `candidates`，請讀各份的抬頭核對後再引用。訴訟救助、選任訴訟代理人、停止執行等附隨聲請的裁定不列。
- `upper`、`lower` 的格式不變。清單為空仍代表本庫未收錄，不代表裁判已確定。

用戶端不需修改。

## 2026-09-01:`get_law_article` — 現行法條精確查詢(hosted MCP)

hosted MCP 新增第六個工具 `get_law_article`(亦提供 REST
`POST /v1/law_article`):以**法規名稱＋條號**精確查詢現行條文。與本介面其他
工具相同,**不呼叫任何 LLM**。法條語料鏡自全國法規資料庫官方資料集,每日核對官方版本更新
(官方資料集約每週發版);回應附本庫所對應的資料集版本日期。

### 用途

引用法條前的查證:條號是否存在、現行條文逐字為何、法規有無廢止註記。修法會
使條號位移,而憑模型記憶背出的條文常是似真的幻覺;本工具用查詢取代記憶。

### 輸入

- `law_name`(必填):官方全名或常用縮寫(勞基法、刑法、憲法、民訴法等均可
  解析);黏著引述字的寫法(依民法、次按勞基法)亦可解析。
- `article_no`(必填):`184`、`第184條`、`47-1`、`第47條之1`、中文數字
  (第十八條)皆接受。

### 輸出

`matches[]` 各筆含官方 `law_name`、`law_level`(法規層級)、
`law_modified_date`(最後修正日期)、`dataset_version`(本庫法規資料所對應之
官方資料集版本日期,2026-09-23 起)、`law_url`(官方資料庫連結)、
`abolished`(廢止註記旗標)、正規化後的 `article_no`,以及
`article_content`(該條現行全文)。條文引用**只得**逐字取自
`article_content`。`notes` 另附一句本庫法規資料版本說明;`dataset_version`
之後公布之修正,本庫尚未收入,引用前請比對官網最後修正日期。

### 查無的語義

- 法規解析成功而條號查無:回應會明確說明並附該法條文總數。本庫按法規整部
  收錄,此情形通常表示條號有誤或已因修法整編變動。
- 法規名稱查無:`law_candidates` 列出名稱包含查詢字串的收錄法規,供改用
  完整名稱重查。查無**不**代表該法規不存在:自治條例、自治規則與部分行政
  規則不在收錄範圍。

### 限制

- **僅現行整編版本**,不含歷史版本:不得以本工具驗證行為時法(修法前舊條文)
  之引文,請循 `law_url` 至官方沿革查詢。
- 僅限法規:行政函釋請用 `get_legal_reference`,裁判請用 `search_judgments`。
