# LINE Messaging API Integration (@actionable/line-channel)

## 簡介 (Overview)
本 Skill 用於整合 LINE Messaging API，讓 OpenClaw Agent 能夠在 LINE 上進行通訊。
由於 LINE Webhook 對網路環境要求極高（強制 HTTPS、嚴格的簽章驗證），本指南特別針對 WSL2、反向代理與憑證管理的痛點提供標準作業流程 (SOP)。

## 1. 系統需求與網路通道 (Networking)
LINE Webhook 必須是公開的 HTTPS 網址。
- **WSL2 環境避坑**：在 WSL2 環境下，Cloudflare Tunnel 經常因為 NAT/DNS64 問題導致雙向連線失敗（Webhook 無法順利打入本機）。
- **最佳實踐**：強烈建議使用 **Tailscale Funnel** 將本機 Gateway Port 暴露至網際網路。

**啟動 Tailscale Funnel（背景常駐模式）：**
```bash
# 假設 Gateway 綁定於 18789 port
tailscale funnel --bg 18789
```
啟動後會獲得一組 `https://<your-tailnet>.ts.net` 的網址，Webhook 路徑即為 `https://<your-tailnet>.ts.net/line/webhook`。

## 2. 安全設定與憑證管理 (Configuration)
⚠️ **重要架構限制**：
如果系統使用 `load-env-and-start.sh`（或類似的 Template 機制）啟動，**絕對不要**手動修改 `openclaw.json`，必須修改 `openclaw.json.template`。
此外，LINE 的 Channel Access Token 非常長（超過 170 字元且包含特殊符號），直接寫入 JSON 容易被 Gateway 的安全機制（Secret Manager）清空或解析失敗。

**最佳實踐：使用環境變數 (`.env`)**

**Step 1: 寫入 `.env`**
在 Gateway 根目錄的 `.env` 檔案中加入：
```env
LINE_CHANNEL_ACCESS_TOKEN="你的超長_LINE_TOKEN"
LINE_CHANNEL_SECRET="你的_LINE_SECRET"
```

**Step 2: 修改 `openclaw.json.template`**
在 `channels` 區塊加入以下設定，強制讓外掛讀取環境變數：
```json5
{
  "channels": {
    "line": {
      "enabled": true,
      "useEnv": true,
      "webhookPath": "/line/webhook",
      "dmPolicy": "open",       // 可選: pairing / allowlist / open
      "groupPolicy": "open",    // 可選: pairing / allowlist / open
      "streaming": "partial"
    }
  }
}
```

## 3. 功能限制 (Limitations)
- ✅ 支援文字、圖片、媒體、位置、Flex 與 Template 訊息。
- ❌ 不支援 Reactions (表情回應) 與 Threads (討論串)。
- LINE 的群組對話預設需要 `@機器人名稱` 才會觸發回應（可透過 `requireMention: false` 關閉，但極度消耗 Token）。

## 4. 故障排除 (Troubleshooting)

### 問題 A：LINE Developer Console 點擊 Verify 收到 `404 Not Found`
- **原因 1**：Tailscale Funnel 斷線。如果你是用前景執行 `tailscale funnel`，SSH 斷線就會失效。請改用 `--bg` 參數。
- **原因 2**：Gateway 尚未成功啟動 LINE Provider。請檢查日誌是否有 `[line] [default] starting LINE provider`。

### 問題 B：`openclaw status` 顯示 `WARN: LINE channel access token not configured`
- **原因**：這是 OpenClaw 狀態指令的 UI Bug。當設定檔使用 `"useEnv": true` 時，`status` 指令無法在 JSON 中讀到 Token 而發出假警報。
- **驗證方式**：請直接看 Gateway 日誌，若印出 `starting LINE provider (你的機器人名稱)`，代表 Token 已成功驗證並運作中，可忽略該警告。

### 問題 C：Webhook 回傳 `400 Bad Request: Missing X-Line-Signature header`
- **原因**：這是**正常現象**！代表你的 `/line/webhook` 路由已經成功註冊並活著。如果你用瀏覽器或 `curl` 直接 POST 測試，因為缺少 LINE 官方的加密簽章 Header，系統基於安全防護會回傳 400。這證明你的通道是通的。
