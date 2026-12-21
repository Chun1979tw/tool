# 高對比碼表 Stopwatch

專為手機單手操作設計的深色碼表網頁，數字超大、對比強烈，戶外或運動時也看得清楚。

**▶ 線上使用：https://chun1979tw.github.io/tool/stopwatch_2026/**

## 功能

- **超大數字**：目前分段時間（湖水藍）與總時間（琥珀金）分開顯示，格式固定為 `HH:MM:SS`
- **分段紀錄**：最新一筆排在最上面；有 2 筆以上時，最快標綠色、最慢標紅色
- **單手操作**：底部兩顆大按鈕
  | 按鈕 | 計時中 | 停止後 |
  |---|---|---|
  | 左 | 分段 | 重置 |
  | 右 | 停止（紅） | 開始（綠） |
- **計時準確**：切到別的 App 或分頁再回來，時間不會跑掉
- **操作回饋**：按下按鈕會微縮放並震動；計時中螢幕不會自動休眠
- **橫向也能用**：手機轉橫向時自動隱藏分段清單，數字和按鈕縮放到放得下

## 怎麼用

1. 用手機打開上面的網址（可以加到主畫面，用起來像 App）
2. 按右邊綠色按鈕開始計時
3. 計時中按左邊按鈕記一段分段時間
4. 按右邊紅色按鈕停止；停止後按左邊按鈕歸零

## 在自己電腦執行

需要先安裝 [Node.js](https://nodejs.org/)（建議 22 版以上）。

```bash
git clone https://github.com/Chun1979tw/tool.git
cd tool/stopwatch_2026
npm install --legacy-peer-deps
npm run dev
```

接著用瀏覽器打開 `http://localhost:3000`。

## 技術

- React 19 + TypeScript + Vite 8 + Tailwind CSS v4
- 純前端，沒有登入、沒有後端
- 推送到 `main` 後，由 tool 最上層的 `.github/workflows/deploy.yml` 自動組裝並發布到 GitHub Pages

## 資料夾結構

```
stopwatch_2026/
├── index.html
├── src/
│   ├── App.tsx              # 主畫面
│   ├── components/          # 數字顯示、分段清單、按鈕
│   ├── hooks/useStopwatch.ts  # 計時邏輯
│   └── utils/timeFormat.ts  # 時間格式
├── public/                  # 圖示等靜態檔案
└── vite.config.ts
```

## 開發筆記

開發與部署過程記錄在 [20261220_筆記.md](20261220_筆記.md)。
