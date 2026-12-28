# 2027 崇青跨年火鍋趴｜互動網頁版 DM

北商崇德青年社 **2027 崇青跨年火鍋趴** 的單頁互動 DM，支援點擊夜空放煙火、台北 101 煙火大秀、2027 跨年倒數、幸運葡萄許願、熱火鍋互動，以及純前端線上報名表單。

## 活動資訊
- **時間**：12/31（四）18:30 ～ 24:00
- **地點**：校外社辦
- **費用**：$50（可用蔬食券折抵）
- **主辦**：北商崇德青年社

> ※ 目前報名表單為純前端版本，填寫資料不會儲存或上傳至後端伺服器。

---

## 如何部署到 GitHub Pages（讓其他人點網址就能開）

### 方法一：用 Git 指令推送（已初始化好本地 repo）
1. 到 [GitHub](https://github.com/new) 新增一個**公開（Public）** Repository（例如命名為 `ntub-cd-2027-hotpot`，**不要**勾選 README / .gitignore）。
2. 在這個資料夾開啟終端機，執行以下指令（把網址換成你的 repo 網址）：
   ```powershell
   git remote add origin https://github.com/<你的帳號>/<repo名稱>.git
   git push -u origin main
   ```
3. 到 GitHub repo 的 **Settings → Pages**：
   - **Source** 選 `Deploy from a branch`
   - **Branch** 選 `main`、資料夾選 `/ (root)`，點 **Save**
4. 等約 1 分鐘，就能在上方看到可分享的公開網址：
   ```text
   https://<你的帳號>.github.io/<repo名稱>/
   ```

### 方法二：不打指令，直接拖曳上傳
1. 在 GitHub 建立一個公開 Repository。
2. 點 **Add file → Upload files**，把 `index.html` 和 `.nojekyll` 拖上去按 **Commit changes**。
3. 照上面第 3 步開啟 **Settings → Pages** 即可取得網址！

---

## 檔案說明
- `index.html`：完整單頁網站（已內嵌社徽、樣式、煙火動畫與報名表單，無須任何建置工具）
- `.nojekyll`：讓 GitHub Pages 直接提供靜態檔案
- `.gitignore`：排除本地暫存與未使用的參考圖檔
