# 十秩設計官網｜上線與後台設定步驟

## 這個資料夾裡有什麼
- `index.html`：首頁　`projects.html`：全部作品頁
- `style.css`、`app.js`：網站樣式與功能
- `admin/`：網站後台（網址是 你的網域/admin）
- `content/projects.json`：作品集資料（由後台修改，不用手動改）
- `content/site.json`：電話、LINE、Email、地址等基本資料（由後台修改）
- `images/uploads/`：後台上傳的照片會放在這裡

## 第一次上線（只要做一次，約 30 分鐘）

### 1. 把網站放上 GitHub
1. 到 github.com 申請免費帳號。
2. 右上角「+」→「New repository」，名稱例如 `shizhi-website`，選 Private，按「Create repository」。
3. 在新的 repository 頁面點「uploading an existing file」，把這個資料夾裡的**所有檔案和資料夾**（admin、content、images、index.html、projects.html、style.css、app.js、README.md）一起拖進去，按「Commit changes」。

### 2. 用 Netlify 架站
1. 到 netlify.com 申請帳號，可以直接用 GitHub 帳號登入。
2. 「Add new project」→「Import an existing project」→ 選 GitHub → 選 `shizhi-website`。
3. Build command 和 Publish directory 都留空，按「Deploy」。完成後會得到一個暫時網址，例如 `xxx.netlify.app`。

### 3. 開啟後台登入
1. 在 Netlify 的這個網站裡，到「Project configuration」→「Identity」，按「Enable Identity」。
2. 「Registration」改成「Invite only」（只有受邀的人能登入後台）。
3. 同一頁往下找「Services」→「Git Gateway」，按「Enable Git Gateway」。
4. 回到「Identity」分頁，按「Invite users」，輸入你的 Email。
5. 收信、點連結、設定密碼，之後就會進入後台。

### 4. 讓預約表單寄到你的信箱
1. 在 Netlify 左側選「Forms」，如果需要就按「Enable form detection」，然後重新部署一次（Deploys →「Trigger deploy」）。
2. 到「Forms」的通知設定，新增「Email notification」，填你要收預約的信箱。

### 5. 接上正式網域
1. 在 Netlify「Domain management」可以直接買網域，或接上你在其他地方買的網域（例如 `.com.tw`，需在台灣的網域註冊商購買）。
2. 依 Netlify 畫面指示設定 DNS，HTTPS 憑證會自動申請。

## 日常使用：新增作品
1. 打開 `你的網址/admin`，用 Email 和密碼登入。
2. 點「網站內容」→「作品集」。
3. 按「新增作品」，填案名、類型、狀態、地區、坪數，上傳封面照片和更多照片，寫簡介。
4. 想放最大的那一個，開啟「設為主打作品」。首頁只顯示主打作品加上清單中最前面的兩個；超過三個作品時，首頁會自動出現「查看全部作品」，其餘作品都在全部作品頁。
5. 按「發布」，大約 1 分鐘後網站就會更新。

電話、服務時間、LINE、地址等資料在「網站內容」→「聯絡資料與基本設定」修改。沒填的項目網站上會自動隱藏。

## 小提醒
- 照片上傳前建議縮到寬 2000 像素以內，網站會比較快。
- 範例作品（標著「範例」）記得換掉或刪除。
- 暫時不想公開的作品，關掉「顯示在網站上」就好，不用刪除。
