---
"chat-adapter-wechat": patch
---

getupdates 返回 -14（bot token 失效）时暂停轮询 1 小时再重试，不再每 60 秒重试并刷 WARN 日志；恢复后记录一条日志。
