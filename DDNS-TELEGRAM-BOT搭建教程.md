1.Fork此仓库（源项目已无法直接部署）
https://github.com/wukibaka/ddns-telegram-bot/fork

2.前往vercel部署bot
![1](https://s2.loli.net/2022/12/31/EZxUqjrwsoz9Sac.jpg)
![2](https://s2.loli.net/2022/12/31/1Zz6DKbt9uxBV5w.jpg)
这里名字随便取 保持默认配置

3.自定义域名
![3](https://s2.loli.net/2022/12/31/LUyNlqTA3s96cOu.jpg)
![4](https://s2.loli.net/2022/12/31/fOZdCV1XYtcahko.jpg)
填写自己的域名 点击Add 此处以ddnsbot.wuki.moe为例
![5](https://s2.loli.net/2022/12/31/jT9HyB52UmMnSFk.jpg)
去DNS解析商那里添加CNAME记录 此处以Cloudflare为例 Cloudflare的小黄云千万不要开

4.配置环境变量
![6](https://s2.loli.net/2022/12/31/ekNrnDWa3hsz7Zo.jpg)
![7](https://s2.loli.net/2022/12/31/uv1tJlLbZ87yhNr.jpg)
添加两个环境变量
BOT_TOKEN填写自己的bottoken
BOT_URL填写刚刚自定义的域名 要加上https://
![8](https://s2.loli.net/2022/12/31/ur31zCQU2tRHDld.jpg)
重新部署一次

5.配置webhook
使用浏览器打开
https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=<HOST_URL>
BOT_TOKEN替换自己的BOT_TOKEN
HOST_URL填写https://<你的自定义域名>/api/bot
例：https://api.telegram.org/bot123456:xxxxxx/setWebhook?url=https://ddnsbot.wuki.moe/api/bot
出现如图结果即设置webhook成功
![9](https://s2.loli.net/2022/12/31/nWV1LEhObxCvFU7.jpg)