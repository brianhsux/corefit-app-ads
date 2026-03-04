# app-ads.txt 專用 Repo 範本

這個目錄是專門用來放 `app-ads.txt` 的獨立 repo 範本，和你的主程式碼分開，方便：
- 保持主專案 private
- 用 GitHub Pages 對外提供 `app-ads.txt` 公開網址

## 使用步驟

1. **在 GitHub 建立新 public repo**
   - 建議名稱例如：`app-ads-site` 或 `corefit-app-ads`
   - 類型選擇：**Public**

2. **在本機初始化這個目錄為新 repo**

   在專案根目錄（有這個 `app-ads-repo` 資料夾的地方）執行：

   ```bash
   cd app-ads-repo
   git init
   git add .
   git commit -m "Initial commit for app-ads.txt"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<新 repo 名稱>.git
   git push -u origin main
   ```

3. **在 GitHub 啟用 Pages**

   - 到 GitHub 上這個新 repo 的頁面
   - 點 `Settings` → 左側選單選 **Pages**
   - 在 **Source**：
     - Branch：選 `main`
     - Folder：選 `/ (root)`
   - 按 **Save**

   幾分鐘後會得到一個網址，例如：

   ```text
   https://<你的帳號>.github.io/<新 repo 名稱>/
   ```

   那麼 `app-ads.txt` 的完整網址會是：

   ```text
   https://<你的帳號>.github.io/<新 repo 名稱>/app-ads.txt
   ```

4. **到 AdMob 設定 app-ads.txt 網址**

   - 登入 AdMob → 選你的 App
   - 找到「app-ads.txt」設定頁
   - 填入上面那個 `https://.../app-ads.txt` 的網址

5. **記得修改 Publisher ID**

   - 打開同目錄下的 `app-ads.txt`
   - 把裡面的 `pub-XXXXXXXXXXXXXXX` 換成你自己的 AdMob Publisher ID

