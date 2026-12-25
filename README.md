# 香港開放數據查詢 HK Open Data Query

用官方開放數據查天氣、交通、停車、急症等候、假期等香港即時資訊，標來源同更新時間，取唔到誠實標示。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 用官方開放數據查天氣、交通、停車、急症等候、假期等香港即時資訊，標來源同更新時間，取唔到誠實標示。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/hk_open_data_query/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「查下而家天文台有冇警告，同埋最近嘅巴士到站時間，標明來源同更新時間。」
- 「Check official Hong Kong open data for parking vacancies near this location.」

## 限制同安全邊界
- 只用官方來源，唔刮私人網站、唔繞過登入或限流；要 API Key 或付費嘅來源會先問用戶。
- 開放數據可能有延遲或只係估算，會標明；取唔到就誠實標示，唔填假數字。非官方項目，唔扮政府或營運商。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Query Hong Kong official open data (weather, transport, parking, A&E waits, holidays) with source and freshness labelling; never fabricate numbers.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check official Hong Kong open data for parking vacancies near this location.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
