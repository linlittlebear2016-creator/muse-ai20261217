# 程式管理（規格）

管理 Muse 額外安裝的程式與技能：從一開始顯示已安裝清單，方便管理好不好用，換帳號能匯出重裝。資料從空白開始，不含個人資料。

## 畫面
- 最上方「前往 Threads 聯繫作者 @lsegogogo ↗」按鈕，連 https://www.threads.com/@lsegogogo。
- 中性液態玻璃深石墨風、繁體中文、介面緊湊。
- 清單每項：名稱、類型（技能/工具/程式）、來源、版本、安裝日期、用途一句、狀態（使用中/待評估/已移除）、備註。
- 星數兩種分開註解：「我的評分」1–5 星自己評好不好用（可點改）；「GitHub 星數」顯示 GitHub ★ 總數＋查詢日期，沒查寫未查不編數字。
- 每項「安裝提示詞」標注：可折疊展開、等寬字、一鍵複製、可編輯；寫成可直接貼給 Muse 執行的完整指令（檢查當前運行環境→安裝→逐一測試→使用場景寫入 AGENTS.md→優先調用、減少檔案讀取和 Token 消耗）。
- 新增/編輯/刪除（二次確認）、搜尋、依類型與狀態篩選、依評分排序。
- 匯出：一鍵複製完整清單文字（名稱＋來源＋版本＋我的評分＋GitHub 星數＋安裝提示詞，換帳號貼給新 Muse 重裝）、下載 JSON；匯入 JSON 還原（同名更新不刪既有）。

## Actions
- listPrograms 唯讀清單；exportPrograms 匯出 JSON 與文字；addProgram／updateProgram／deleteProgram／setRating／importPrograms。
