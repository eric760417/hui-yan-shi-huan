# 慧眼識患（公版）

現場人員 AI 隱患記錄：上傳現場照片識別職業安全衛生隱患（電氣、消防、機械設備、高處墜落、化學品、通道與堆放、個人防護、環境衛生、標示與警示、其他），逐條確認後保存台賬；52 科室單位、人員名冊（含職稱與通報／維修／主管確認角色）、分類通報 → 維修 → 主管確認結案流程，電腦端表格篩選、匯出 CSV／Excel 與列印。

- 靜態公版，起始空白、不含任何個人資料與 API Key；台賬、名冊與照片只存放在使用者自己的瀏覽器（localStorage），不同裝置預設不同步。
- AI 識別使用使用者自備的免費 Key（Google Gemini 免費額度或 OpenAI），Key 只存本機、不含在任何匯出檔；無 Key 時可全程手工記錄。
- 「設定・同步」可匯出／匯入 JSON 備份（不含 Key 與同步設定），或填入自有 Supabase 專案的 Project URL 與 anon key 後手動上傳／下載跨裝置同步（建表 SQL 在頁內；請勿填 service_role key）。
- Android APK：到本 repo Releases 下載（未簽章 debug 版，安裝需允許未知來源）。
- AI 識別結果可能有誤，保存前請逐條確認；科室單位清單為範例編制。

介面設計方法 unslop — Damir Sokolovsky（CC BY 4.0）https://github.com/heydamir/unslop

- v1.0.0：公版首版，比照私人版功能（拍照識別、台賬、52 科室、名冊含職稱、通報／維修／主管確認流程、電腦 CSV／Excel 下載），新增自備 Key、JSON 備份與 Supabase 同步。
