**繁體中文** | [English](USER_GUIDE_en.md) | [日本語](USER_GUIDE_ja.md)

# 怎麼用 AI 搜尋台灣判決（使用者指南）

法律偵探的判決檢索服務（TLR）讓你**用自己的 AI**（ChatGPT / Claude / Gemini / Copilot 或開發工具）
搜尋並引用 2,200 萬筆台灣裁判。你不需要寫程式、不需要 API key；連接時登入法律偵探帳號即可（Google 或 email，免費註冊）。

> ⚠️ 重要：本服務只負責「找出並提供判決」。**答案由你自己的 AI 生成,法律偵探不為
> AI 的回答內容背書。** 任何法律結論請務必點開判決連結、自行核對全文。這不是法律意見。

---

## 方式 A：Claude Desktop（最推薦,免安裝）

1. 打開 **Claude Desktop** App。
2. 左上角選單 → **Customize（自訂）** → **Connectors（連接器）**。
3. 點右上角 **+** → **Add custom connector（新增自訂連接器）**。
4. 填入：
   - **Name（名稱）**：`法律偵探`（隨你取）
   - **Remote MCP server URL**：`https://tlr.dr-legal.com.tw/mcp`
5. 按 **Add**，在開啟的法律偵探登入頁登入後即完成，不需要 API key。

之後直接用中文問,例如：

> 幫我找違反銀行法被判無罪的判決,並引用 3 個案號。

Claude 會自動搜尋判決庫、讀取相關判決,再用它自己的理解回答你,並附上可點擊的判決連結。

---

## 方式 B：ChatGPT（建一個自訂 GPT）

1. 在 ChatGPT 建立 **Custom GPT**（需 ChatGPT Plus）。
2. 編輯 → **Actions** → **Create new action** → **Import from URL**。
3. 貼上：`https://tlr.dr-legal.com.tw/openapi.yaml`
4. **Authentication（認證）** 選 **None**。
5. 儲存後,在這個 GPT 裡用中文問問題即可,GPT 會自動呼叫判決搜尋。

---

## 方式 C：Gemini 網頁版（Gemini Spark）

需要帳號具備 **Gemini Spark**（Gemini 網頁版上方有「Spark」分頁即是）。
2026 年 9 月 1 日以台灣帳號實測可用。

1. 開啟 [gemini.google.com/spark/apps](https://gemini.google.com/spark/apps)
   （或在 Spark 左側選單點「連結的應用程式」）。
2. 切到「**自訂應用程式**」分頁。
3. 在「**Spark 適用的自訂應用程式**」輸入框貼上：`https://tlr.dr-legal.com.tw/mcp`
4. 按「**繼續**」,依畫面完成授權（自動完成動態註冊,不需要填任何憑證或金鑰）。
5. 連結後在 **Spark 的輸入框打 `@`**,清單裡選「**法律偵探**」即可指名呼叫,
   例如「@法律偵探 幫我找三則因反應不及過失撞人被判無罪的判決,附案號」;
   不打 `@` 直接在 Spark 任務裡問法律問題,它也會自行判斷是否呼叫。

注意:自訂應用程式只在 Spark 任務中生效,Gemini 一般聊天視窗不會呼叫;
「活動記錄」（Keep Activity）需維持開啟。

---

## 方式 D：命令列工具（給開發者 / 進階）

如果你習慣終端,可以裝開源 CLI,把判決打包成檔案再貼給任何 AI：

```bash
pip3 install twlegalrag

# 搜尋判決清單
twlegalrag search "銀行法 無罪" -n 5

# 打包成 bundle（給你自己的 AI 用）
twlegalrag pack "違反銀行法被判無罪的案件" -o bundle.json
```

把 `bundle.json` 整包貼給 ChatGPT / Claude,並要求它「只引用 bundle 內的判決」。

---

## 方式 E：Gemini CLI（給用 Gemini 的開發者）

1. 安裝 [Gemini CLI](https://github.com/google-gemini/gemini-cli)（建議最新版,舊版對
   streamable HTTP 的支援不完整）。
2. 編輯 `~/.gemini/settings.json`,在 `mcpServers` 加入：

```json
{
  "mcpServers": {
    "tlr": {
      "httpUrl": "https://tlr.dr-legal.com.tw/mcp"
    }
  }
}
```

3. 啟動 `gemini`,輸入 `/mcp auth tlr`,瀏覽器完成授權（登入法律偵探帳號、免 API key）。
4. 輸入 `/mcp list` 確認工具已載入,之後直接用中文問即可。

---

## 方式 F：Microsoft 365 Copilot（企業版）

適用於有 Microsoft 365 Copilot 授權的組織,在 **Copilot Studio** 或
**Agent Builder** 把判決搜尋加進你的 agent：

1. 進入 Copilot Studio → 選擇（或建立）一個 agent → **Tools** → **Add a tool** →
   **Model Context Protocol**。
2. **Server URL** 填 `https://tlr.dr-legal.com.tw/mcp`。
3. 認證選 **OAuth 2.0**,並使用**動態探索（dynamic discovery）**：本服務支援動態
   註冊,不需要預先申請 client ID 或提供任何金鑰。
4. 儲存後,在該 agent 的對話中用中文提問即可。

介面選單名稱可能隨 Microsoft 改版異動,以
[微軟官方文件](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)為準。

---

## 常見問題

**Q：可以直接查特定案號嗎?**
A：可以(v1.1)。直接輸入完整字號,例如「最高法院112年度台上字第9號」,會精確調出
該案號在庫內的文書(同號的民事/刑事案會並列標注;指定民事或刑事時只列該類,並說明
另有同號裁判未列入)。中文數字寫法的字號也可辨識。**若回覆說「查無此案號」或「不在
收錄範圍」,代表資料庫沒收錄,不代表該裁判不存在，此時請勿讓 AI 憑印象描述該案。**

**Q：怎麼知道一篇判決有沒有被上級審廢棄、確定了沒?**
A：讀判決全文時會附「審級關聯」(case_history):列出資料庫記錄的上下級裁判,
被上級審廢棄或撤銷的會標「主文含「廢棄」」或「主文含「撤銷」」,後面括號說明是全部還是一部;被推翻部分的見解,AI 不應再引為
現行有效見解。注意:**沒有上級審記錄只代表資料庫未收錄,不等於裁判已確定**。

**Q：AI 引了判決,我怎麼確認它沒有讀錯法院見解?**
A：v1.1 起每個 bundle 都內建「見解層自查」指示,要求 AI 作答後回頭核對:見解確實
出自那篇判決、勝敗/廢棄方向沒講反、被廢棄的判決沒被當成有效見解。但這仍是**盡力
而為**，最終請自己點開判決連結核對主文與理由,尤其是要拿去用的結論。

**Q：我問「給我銀行法無罪的判決」,結果出現有罪/民事的案件?**
A：搜尋是「找語義相關」不是「精準篩結果」。AI 拿到清單後會讀全文判斷,但**請務必自己
點開判決連結核對**，尤其「是不是無罪」這種結論,一定要看判決主文,不要只信 AI 的摘要。

**Q：我的問題會被記錄嗎?**
A：你的搜尋字串會送到檢索服務,並可能被記錄以改善檢索品質(不含個人身分、不用於訓練
生成模型)。**請勿在查詢中輸入個人機密或保密事實。**

**Q：要付費嗎?**
A：判決檢索免費，連接時登入法律偵探帳號（免費註冊）。AI 的使用費由你自己的 ChatGPT / Claude 帳號負擔，本服務不收
AI 使用費,也不替你呼叫 AI。

**Q：判決連結點不開 / 想看完整判決?**
A：每筆結果都附 `dr-legal.com.tw` 的判決連結,點進去看完整全文。
