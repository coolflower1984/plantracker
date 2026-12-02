# 计划追踪 · Plantracker

学生课表 + 计划复盘工具。纯本地运行、完全离线，数据只存在设备上（localStorage / WebView），不做任何上传。

本仓库只用于**公开版的静态分发**（GitHub Pages）。个人版（含内置课表、同步码、研究生时间轴）不在此仓库。

## 访问地址

| 用途 | 地址 |
|---|---|
| 落地页 | https://coolflower1984.github.io/plantracker/ |
| 网页版 | https://coolflower1984.github.io/plantracker/web.html |
| Android APK | https://coolflower1984.github.io/plantracker/plantracker-open-v2.4.22.apk |
| iOS（PWA） | https://coolflower1984.github.io/plantracker/ios.html |
| 版本信息 | https://coolflower1984.github.io/plantracker/version.json |

## 目录

| 文件 | 说明 |
|---|---|
| `index.html` | 下载落地页（公开版） |
| `web.html` | 网页版主程序，单文件应用 |
| `ios.html` | iOS PWA 版（Safari 添加到主屏幕） |
| `ios-project.zip` | iOS Xcode 工程打包 |
| `plantracker-open-v2.4.22.apk` | Android 安装包（公开版，versionCode 35） |
| `version.json` | 版本信息，App 启动时读取以判断是否有新版 |
| `sw.js` / `manifest.webmanifest` / `icon-*.png` | PWA 资源 |

## 当前版本 v2.4.22

- 「全部」页顶部新增「**备忘 · 没做的事**」，分两块：**DDL** 和**可以做的事**
- DDL 只填截止日，不排什么时候做完。离开截止还有 **5 天**时自动出现在今日页，**黄底**；剩不到 **2 天转红**，逾期更红；永远按先到期排
- 今日页摘要下面多了「**记个 DDL**」「**记件事**」两个按钮，随手记不用先进列表
- 「可以做的事」没有时间：可以建**文件夹**（一层）分类，可以打**标签**，可以按创建时间 / 最近做过 / 文件夹三种方式排
- 勾掉一件事会问你「然后呢」：**再做一次**（勾撤回、次数 +1，适合习惯类）或**存入已完成**（可撤回）
- DDL 点完成会弹一句 Congratulations；计划的完成度改成 100%，它挂的 DDL 会自动消失
- 计划里勾了「DDL 提醒」的，自动并进 DDL 列表和今日那个框，按先到期排，不用重复记
- **提醒修复**：没排时段的计划不再把 DDL 提醒一起丢掉；安卓改用精确闹钟、开机和升级后自动挂回闹钟；「数据」页能看提醒状态并发一条测试通知当场验证
- 长计划：一天打多次（每天几次）、分段填充、「今天 +1」、折叠，全部保留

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
