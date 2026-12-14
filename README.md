# 致勝關鍵｜同台遊玩版

## 功能
- 單人遊玩：1 位真人玩家 + 3 位電腦玩家。
- 同台多人遊玩：2–4 位玩家使用同一台裝置輪流操作。
- 保留森林主題起始封面、模式與角色選擇、遊戲地圖及結算畫面。
- 已完全移除跨裝置連線、房間建立／加入、房間代碼與 Socket.IO 伺服器功能。

## Render 部署
- Build Command：`pip install -r requirements.txt`
- Start Command：`gunicorn app:app`

`app.py` 提供 Flask `app` 物件，封面圖片由 `/cover-art.png` 提供。
