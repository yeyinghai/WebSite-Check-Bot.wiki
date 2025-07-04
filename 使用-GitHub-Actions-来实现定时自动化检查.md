Welcome to the WebSite-Check-Bot wiki!
您无需自己的服务器即可 24/7 运行此监控。可以使用 GitHub Actions 来实现定时自动化检查。
在您的 GitHub 仓库中，进入 Settings -> Secrets and variables -> Actions。
点击 New repository secret 创建两个新的 Secret：
CHECK_URLS: 填入您要检查的网站列表（用逗号分隔）。
DISCORD_WEBHOOK_URL: 填入您的 Discord Webhook URL。