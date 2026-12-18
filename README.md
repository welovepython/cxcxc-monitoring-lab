# cxcxc-monitoring-lab

雲育鏈「服務監控的主流路線-Prometheus｜跟著打」課程的練習環境。

公司網站 cxcxc-web 上線了，團隊要知道三件事：它還活著嗎、現在有多忙、出事時能不能比使用者先知道。這門課用 docker compose 把網站、狀態輸出服務、Prometheus 三個服務開起來，一路做到 Prometheus 自動告警。

## 開始

1. 按右上角 **Use this template** → **Create a new repository**，建立你自己的 repo。
2. 在你的 repo 按 **Code** → **Codespaces** → **Create codespace on main**。
3. Codespace 開好後，在終端機打：

   ```
   docker compose up -d
   ```

4. 到下方的「連接埠」分頁，打開 8080，就會看到網站。

## 資料夾

| 位置 | 內容 |
|---|---|
| `compose.yaml` | 服務設定，一開始只有 cxcxc-web，之後跟著影片一個一個加 |
| `web/default.conf` | nginx 設定 |
| `web/html/` | 網站首頁 |
| `prometheus/` | Prometheus 設定檔，單元二開始建立 |
| `solution/` | 完整版，卡住時對照用 |

## 卡住時

`solution/` 裡是全部做完的樣子。可以打開對照自己哪裡不一樣，或直接用完整版跑起來看看：

```
docker compose down
docker compose -f solution/compose.yaml up -d
```

用完記得 `docker compose -f solution/compose.yaml down`，再回到自己的版本。
