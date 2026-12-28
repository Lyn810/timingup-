# 課程計時（PWA）

療程用的倒數計時網站。放上網路後，可以像 App 一樣加到手機主畫面，全螢幕開啟，沒有網路也能打開。

## 資料夾內容

```
index.html              整個網站（畫面和程式都在這一個檔案）
manifest.webmanifest    讓手機知道這是 App（名稱、圖示、顏色）
sw.js                   離線快取
vercel.json             Vercel 的小設定
icons/                  App 圖示（4 張）
```

不需要安裝任何東西，也不需要 build。

## 一、放到 GitHub

1. 登入 GitHub，右上角 **＋ → New repository**，名稱例如 `course-timer`，按 **Create repository**。
2. 在新的空白頁面點 **uploading an existing file**。
3. 把這個資料夾裡的 **所有檔案和 icons 資料夾** 拖進去（用電腦操作最方便）。
   注意：要拖進去的是「裡面的檔案」，不是外面包著的那一層資料夾，`index.html` 必須在最外層。
4. 往下按 **Commit changes**。

## 二、用 Vercel 發布

1. 到 vercel.com，用 GitHub 帳號登入。
2. **Add New → Project**，選剛剛的 `course-timer`，按 **Import**。
3. **Framework Preset** 選 **Other**，其他欄位（Build Command、Output Directory）都不要填，按 **Deploy**。
4. 完成後會得到一個網址，例如 `course-timer-xxxx.vercel.app`。用手機打開確認看得到計時器。

如果打開看到的是 Vercel 的登入畫面，到專案的 **Settings → Deployment Protection**，把保護關掉再試。

## 三、加到手機主畫面

- **iPhone（Safari）**：開網址 → 下方分享按鈕 → **加入主畫面** → 加入。
- **Android（Chrome）**：開網址 → 右上選單 → **安裝應用程式**（或「加到主畫面」）。

之後都從主畫面的圖示打開。

## 重要：資料存在哪裡

課程庫、常用組合、進行中的課程都存在「這支手機的這個 App」裡，沒有上傳到任何地方。

- **iPhone 的 Safari 分頁和主畫面圖示，資料是分開的。** 請加到主畫面之後，在主畫面的 App 裡建立課程庫和常用組合。如果之前在 Safari 裡存過，用「備份與還原」搬過去（備份文字要在新版產生，舊版的備份不能還原到新版）。
- 換網址、換手機、清除 Safari 的網站資料，課程庫和常用組合都會不見。請定期按設定畫面最下面的「備份與還原 → 產生備份」，把文字貼到備忘錄。
- 無痕模式無法儲存。

## 之後要改內容

1. 在 GitHub 上打開要改的檔案，按鉛筆圖示修改，再 **Commit changes**。Vercel 會自動重新發布。
2. 手機上會先打開舊版，同時在背景下載新版：把 App 完全關掉再打開一兩次，就會是新版。
3. 如果改了 `index.html`，建議把 `sw.js` 第一段的 `course-timer-v1` 改成 `v2`、`v3`……，舊的快取才會確實被清掉。
