# magisk-channel

官方 Magisk **v30.7** 原版备份 + 锁在 30.7 的自定义更新通道。

## 自定义更新通道（贴到 Magisk → 设置 → 更新通道 → 自定义）

https://fastly.jsdelivr.net/gh/826146857/magisk-channel@
2fe70f4d098ce5103c87ad009276e87e38627831
/update.json

通道内容锁死 30.7 / versionCode 30700，检查更新只会显示已是最新，不会提示升到 31.x。

> 用 jsDelivr + ghproxy 是因为 raw.githubusercontent.com 在当前网络被重置，GitHub 原生 raw 地址拿不到。

## 备份文件

- `Magisk-v30.7.apk`（仓库内 + Release 资产）
- SHA-256：`e0d32d2123532860f97123d927b1bb86c4e08e6fd8a48bfc6b5bee0afae9ebd5`
- 与官方 v30.7 一致：https://github.com/topjohnwu/Magisk/releases/tag/v30.7

## 通道 JSON

```json
{"magisk":{"version":"30.7","versionCode":30700,
 "link":"https://ghproxy.net/https://raw.githubusercontent.com/826146857/magisk-channel/main/Magisk-v30.7.apk",
 "note":"https://fastly.jsdelivr.net/gh/826146857/magisk-channel@a59a00583c2567603e26388b5a5ec54887f75978/notes.txt"}}
```
