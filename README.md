# **Wudi Clinic \- 跨平台診所預約系統 (Web App)**

這是一個輕量級、跨平台的診所預約系統，採用 **React \+ Tailwind CSS** 開發前端，並利用 **Google Sheets \+ Google Apps Script (GAS)** 作為無伺服器後端資料庫。

       ┌──────────────┐               ┌──────────────┐
       │   病人 (User) │               │ 管理員 (Admin)│
       └──────┬───────┘               └──────┬───────┘
              │ 1. 操作預約                  │ 1. 登入查看
              ▼                              ▼
    ┌────────────────────┐         ┌────────────────────┐
    │  前端 index.html    │         │  後台 admin.html    │
    │ (React App / PWA)  │         │ (React Dashboard)  │
    └─────────┬──────────┘         └─────────┬──────────┘
              │ 2. POST (送出 JSON)          │ 2. GET (請求 JSON)
              │                              │
              ▼                              ▼
    ┌───────────────────────────────────────────────────┐
    │                                                   │
    │            Google Apps Script (GAS)               │
    │               (API 交通警察)                       │
    │      "doPost(e)"          "doGet(e)"              │
    │                                                   │
    └─────────┬──────────────────────────────┬──────────┘
              │ 3. 寫入 (appendRow)          │ 4. 建立 (createEvent)
              ▼                              ▼
    ┌────────────────────┐         ┌────────────────────┐
    │   Google Sheet     │         │  Google Calendar   │
    │     (資料庫)        │         │     (醫生日曆)      │
    └────────────────────┘         └────────────────────┘

本專案展示了如何不需租用傳統伺服器，僅利用 Google 生態系與免費的靜態託管服務 (Netlify)，就能快速建置一個完整的全端應用程式。

## **🌟 功能特色 (Features)**

### **📱 用戶端 App (index.html)**

* **跨平台支援**：響應式設計 (RWD)，在手機、平板、電腦上皆可完美操作，可作為 PWA 使用。  
* **智慧預約流程**：  
  1. **選擇療程**：提供物理治療、針灸、按摩等選項。  
  2. **選擇醫師**：自動根據療程篩選具備該技能的醫師。  
  3. **選擇時間**：即時顯示醫師的排班表 (支援複雜排班邏輯，如特定醫師只看週末)。  
  4. **填寫資料**：輸入姓名、電話等資訊。  
* **多語言切換**：內建繁體中文 (ZH) 與英文 (EN) 切換功能。  
* **即時寫入**：預約資料會即時寫入 Google Sheet 資料庫，並同步建立 Google 日曆行程。

### **🛡️ 後台管理端 (admin.html)**

* **安全登入**：簡易的密碼保護機制。  
* **數據儀表板**：一目了然的「總預約數」與「今日預約數」。  
* **預約列表**：卡片式設計，清楚顯示病人資訊、預約時間與醫師。  
* **智慧容錯讀取**：自動忽略欄位名稱的大小寫與空格差異，確保資料讀取穩定。

## **🛠️ 技術架構 (Tech Stack)**

* **前端 (Frontend)**:  
  * HTML5 (單一檔案架構)  
  * React 18 (CDN 引入，無需 Webpack/Node.js 環境)  
  * Tailwind CSS (快速樣式設計)  
  * Babel (瀏覽器端即時編譯 JSX)  
* **後端 (Backend)**:  
  * Google Apps Script (GAS) \- 作為 API Server  
* **資料庫 (Database)**:  
  * Google Sheets \- 儲存預約資料  
* **其他整合**:  
  * Google Calendar API \- 自動建立預約行程

## **🚀 部署教學 (Deployment Guide)**

### **步驟 1：建立後端資料庫 (Google Sheet)**

1. 建立一個新的 Google Sheet，命名為 Wudi Clinic Database。  
2. 將下方工作表名稱修改為 **Bookings** (注意大小寫)。  
3. 在第一列 (Row 1\) 建立以下標題欄位：  
   * BookingID (預約代碼)  
   * SubmissionTime (填表時間)  
   * Status (狀態)  
   * Date (預約日期)  
   * Time (預約時間)  
   * Service (服務項目)  
   * Doctor (醫師)  
   * FirstName (名字)  
   * Surname (姓氏)  
   * Phone (電話)  
   * DOB (生日)  
   * Note (備註)

### **步驟 2：部署後端 API (Google Apps Script)**

1. 在 Google Sheet 中，點擊 **擴充功能 (Extensions) \> Apps Script**。  
2. 將編輯器中的程式碼替換為以下內容 (Backend API v2)：  
   const CALENDAR\_ID \= "primary";   
   const SHEET\_NAME \= "Bookings";

   function doPost(e) {  
     const lock \= LockService.getScriptLock();  
     try {  
       lock.waitLock(10000);   
       const data \= JSON.parse(e.postData.contents);  
       const { date, time, service, doctor, user } \= data;

       // 1\. 寫入 Google Calendar  
       const startTime \= new Date(\`${date}T${time}:00\`);  
       const endTime \= new Date(startTime.getTime() \+ 60 \* 60 \* 1000);  
       CalendarApp.getCalendarById(CALENDAR\_ID).createEvent(\`\[${service.en}\] ${user.firstName} ${user.surname} \- Dr.${doctor.name}\`, startTime, endTime, {  
         description: \`Phone: ${user.phone}\\nNote: ${user.note}\\nDOB: ${user.dob}\`  
       });

       // 2\. 寫入 Google Sheet  
       const ss \= SpreadsheetApp.getActiveSpreadsheet();  
       let sheet \= ss.getSheetByName(SHEET\_NAME);  
       if (\!sheet) {  
         sheet \= ss.insertSheet(SHEET\_NAME);  
         sheet.appendRow(\["BookingID", "SubmissionTime", "Status", "Date", "Time", "Service", "Doctor", "FirstName", "Surname", "Phone", "DOB", "Note"\]);  
       }

       const bookingId \= "WD-" \+ Math.floor(Date.now() / 1000).toString().substr(-6);  
       sheet.appendRow(\[  
         bookingId, new Date(), "Confirmed", date, time, service.en, doctor.name,   
         user.firstName, user.surname, "'" \+ user.phone, user.dob, user.note  
       \]);

       return ContentService.createTextOutput(JSON.stringify({ result: "success", bookingId: bookingId })).setMimeType(ContentService.MimeType.JSON);

     } catch (error) {  
       return ContentService.createTextOutput(JSON.stringify({ result: "error", message: error.toString() })).setMimeType(ContentService.MimeType.JSON);  
     } finally {  
       lock.releaseLock();  
     }  
   }

   function doGet(e) {  
     try {  
       const ss \= SpreadsheetApp.getActiveSpreadsheet();  
       const sheet \= ss.getSheetByName(SHEET\_NAME);  
       const rows \= sheet.getDataRange().getValues();  
       const headers \= rows\[0\];  
       const data \= rows.slice(1).map(row \=\> {  
         let obj \= {};  
         headers.forEach((header, i) \=\> obj\[header\] \= row\[i\]);  
         return obj;  
       });  
       data.sort((a, b) \=\> new Date(b.SubmissionTime) \- new Date(a.SubmissionTime));  
       return ContentService.createTextOutput(JSON.stringify({ status: "success", data: data })).setMimeType(ContentService.MimeType.JSON);  
     } catch (error) {  
       return ContentService.createTextOutput(JSON.stringify({ status: "error", message: error.toString() })).setMimeType(ContentService.MimeType.JSON);  
     }  
   }

3. 點擊 **部署 (Deploy) \> 新增部署作業 (New deployment)**。  
4. 類型選擇 **網頁應用程式 (Web app)**。  
5. **誰可以存取 (Who has access)** 務必選擇 **「所有人 (Anyone)」**。  
6. 完成授權後，複製 **Web App URL**。

### **步驟 3：設定前端程式碼**

1. 打開 index.html (用戶端) 與 admin.html (管理端)。  
2. 找到程式碼最上方的設定區：  
   const API\_URL \= "YOUR\_WEB\_APP\_URL\_HERE";

3. 將 YOUR\_WEB\_APP\_URL\_HERE 替換為步驟 2 取得的網址。

### **步驟 4：上線 (Deploy to Netlify)**

1. 準備一個資料夾，放入 index.html 與 admin.html。  
2. 前往 [Netlify Drop](https://app.netlify.com/drop)。  
3. 將資料夾直接拖曳到網頁上。  
4. 完成！您將獲得一個永久的 HTTPS 網址。

## **📝 開發者注意事項**

* **API 更新**：若修改了 GAS 後端程式碼，必須重新發布「新版本」部署，否則網址會繼續執行舊程式碼。  
* **CORS**：由於前後端分離，GAS 的回傳標頭已設定為 JSON，前端使用 fetch 時需注意資料解析。  
* **安全性**：目前的 Admin 登入僅為前端驗證，若需更高安全性，建議在後端加入 Token 驗證機制。

**© 2023 Wudi Clinic Project. Built for educational purposes.**