# 计划追踪 · Plantracker

学生课表 + 计划复盘工具。纯本地运行、完全离线，数据只存在设备上（localStorage / WebView），不做任何上传。

本仓库只用于**公开版的静态分发**（GitHub Pages）。个人版（含内置课表、同步码、研究生时间轴）不在此仓库。

## 访问地址

| 用途 | 地址 |
|---|---|
| 落地页 | https://coolflower1984.github.io/plantracker/ |
| 网页版 | https://coolflower1984.github.io/plantracker/web.html |
| Android APK | https://coolflower1984.github.io/plantracker/plantracker-open-v2.4.24.apk |
| iOS（PWA） | https://coolflower1984.github.io/plantracker/ios.html |
| 版本信息 | https://coolflower1984.github.io/plantracker/version.json |

## 目录

| 文件 | 说明 |
|---|---|
| `index.html` | 下载落地页（公开版） |
| `web.html` | 网页版主程序，单文件应用 |
| `ios.html` | iOS PWA 版（Safari 添加到主屏幕） |
| `ios-project.zip` | iOS Xcode 工程打包 |
| `plantracker-open-v2.4.24.apk` | Android 安装包（公开版，versionCode 37） |
| `version.json` | 版本信息，App 启动时读取以判断是否有新版 |
| `sw.js` / `manifest.webmanifest` / `icon-*.png` | PWA 资源 |

## 当前版本 v2.4.24

- **文件夹能改名、也能删**：「可以做的事」那排右边多了「管理文件夹」。点名字直接改，重名会拦住；删文件夹不删条目，它们退成「**未分类**」，删之前会告诉你有几条在里面
- **每条 DDL 都能改**：行尾的「⋯」换成写着「**改**」的按钮，点开改标题、截止日、文件夹
- **来自计划的 DDL 也能改**：点「改」只动截止时间，名字仍跟着计划走，改完计划里的提醒一起变
- **勾选框回来了**：计划带出来的 DDL 左边重新有勾，勾一下只是「不要这条提醒」，计划本身和完成度都不动
- 勾选框、改、溯源**各管各的**：只有点「**溯源**」才会跳到那条计划补填进度，点行里其他地方不会再跑走
- 顺手修了个老 bug：确认框的层级低于弹层，在备忘里点删除时它会藏在下面看不见

上一版（2.4.23）的溯源仍然在：从计划带出的 DDL 点「溯源」直接落到那条计划，填到 100% 保存就从列表和今日框消失；计划还排在未来时先跳「计划操作」，不硬填。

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
