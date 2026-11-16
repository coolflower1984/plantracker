# 计划追踪 · Plantracker

学生课表 + 计划复盘工具。纯本地运行、完全离线，数据只存在设备上（localStorage / WebView），不做任何上传。

本仓库只用于**公开版的静态分发**（GitHub Pages）。个人版（含内置课表、同步码、研究生时间轴）不在此仓库。

## 访问地址

| 用途 | 地址 |
|---|---|
| 落地页 | https://coolflower1984.github.io/plantracker/ |
| 网页版 | https://coolflower1984.github.io/plantracker/web.html |
| Android APK | https://coolflower1984.github.io/plantracker/plantracker-open-v2.4.21.apk |
| iOS（PWA） | https://coolflower1984.github.io/plantracker/ios.html |
| 版本信息 | https://coolflower1984.github.io/plantracker/version.json |

## 目录

| 文件 | 说明 |
|---|---|
| `index.html` | 下载落地页（公开版） |
| `web.html` | 网页版主程序，单文件应用 |
| `ios.html` | iOS PWA 版（Safari 添加到主屏幕） |
| `ios-project.zip` | iOS Xcode 工程打包 |
| `plantracker-open-v2.4.21.apk` | Android 安装包（公开版，versionCode 34） |
| `version.json` | 版本信息，App 启动时读取以判断是否有新版 |
| `sw.js` / `manifest.webmanifest` / `icon-*.png` | PWA 资源 |

## 当前版本 v2.4.21

- 长计划支持**一天打多次**：每个计划可设「每天几次」（1–6）。早中晚各背 20 个单词设 3 次，一天三顿药、每天八杯水同理
- 格子按次数分段填充，点一下累加一段、从下往上涨，打满整格变实心；点满再点一下是清空这天
- 5 次以上格子太小，改用「已打几次」的数字显示，不再画分段线
- 卡片底部新增「今天 +1」，来不及翻格子时点一下就补一次；过去的日子同样可以补卡，提示会写「补卡」
- 每组达标按**累计次数**算：每组 10 天 × 每天 3 次 = 30 次，打满 24 次这组就算过，某天少一次能在别的天补回来
- 长计划可折叠：点标题折成两行，点「收起」把整个长计划收成一行摘要
- 「每组完成几次算达标」的输入框不再边打边把自己改回去，离开输入框才收口

## 更新流程

1. 替换 `plantracker-open-vX.Y.Z.apk` 与 `web.html`、`ios.html`
2. 修改 `version.json` 的 `versionCode`、`versionName`、`apkUrl`、`notes`（`version-public.json` 同步）
3. 提交推送到 `main`，Pages 会在 1～2 分钟内自动重新发布

客户端读取 `version.json` 时按顺序尝试三个源：GitHub Pages → `raw.githubusercontent.com`
（`https://raw.githubusercontent.com/coolflower1984/plantracker/main/version-public.json`）→ jsDelivr。

> **注意**：jsDelivr 对 `@main` 有约 12 小时的缓存，推完代码它仍可能返回上一版，
> 导致回退线路误报「已是最新」。每次发版后必须手动清缓存，query 参数无效：
>
> ```
> curl https://purge.jsdelivr.net/gh/coolflower1984/plantracker@main/version.json
> curl https://purge.jsdelivr.net/gh/coolflower1984/plantracker@main/version-public.json
> ```
>
> 返回 `"status": "finished"` 即生效，随后复查两个地址的 versionName 是否为当前版本。

## 数据与隐私

所有课表、计划、复盘数据均保存在本机浏览器存储中，仓库内不含任何用户数据。
