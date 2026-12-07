# 致勝關鍵：效能與地圖修正版

## Render 部署
- Build Command：`pip install -r requirements.txt`
- Start Command：`gunicorn --worker-class eventlet -w 1 --timeout 120 app:app`

請將 `app.py`、`index.html`、`requirements.txt`、`README.md` 放在 GitHub 專案根目錄，等待 Render 部署完成後，所有裝置都重新整理頁面。

## 本次修正
- Socket.IO 改回預設的 polling → WebSocket 自動升級，不再強制使用 polling，減少多人遊戲時的長輪詢延遲。
- 多人遊戲畫面補回森林地圖，並依伺服器同步的位置顯示每位玩家角色。
- 地圖圖片沿用頁面原本內嵌的圖片，不額外重複下載一份大型圖片。
- 保留加入房間時的連線狀態與錯誤提示。
