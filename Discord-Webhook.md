# 🔗 Discord Integration Setup

The **LagReport** uses Discord Webhooks to keep your staff informed even when they are offline. This integration allows real-time monitoring of your server's health.

### 🚀 How to Create a Webhook
1. Open your Discord Server.
2. Go to **Server Settings** > **Integrations** > **Webhooks**.
3. Click **New Webhook**.
4. Choose the channel where you want to receive the alerts.
5. Click **Copy Webhook URL**.

### ⚙️ Configuring the Plugin
Open your `plugins/LagReport/config.yml` and paste the URL:

```yaml
# LagReport Config
# Insert your Discord Channel Webhook URL below:
webhook-url: "https://discord.com"
