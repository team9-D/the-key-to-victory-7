# 致勝關鍵：診斷提示顯示修正版

請將 app.py、index.html、requirements.txt、README.md 一起更新到 GitHub 專案根目錄。

Render Build Command：`pip install -r requirements.txt`
Render Start Command：`gunicorn --worker-class eventlet -w 1 --timeout 120 app:app`

本版讓連線、加入中、成功、失敗及逾時訊息直接顯示在設定頁「加入朋友的房間」下方；保留前版 WebSocket 自動升級與多人地圖修正。


## 起始畫面更新
- 新增 `cover-art.png` 作為明亮森林風格起始封面。
- 開啟網站先顯示封面；按下開始後進入模式與角色選擇。
- 結算畫面「再玩一場」回到模式與角色選擇；「結束遊戲」回到起始封面。
