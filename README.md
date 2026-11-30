# apps

一些自己写的 Windows 小工具，都在这里下载。

源码放在各自的私有仓库，这个仓库只负责**分发**：安装包、免安装版程序、更新清单。

## 都有什么

| App | 最新版本 | 一句话说明 | 下载 |
| --- | --- | --- | --- |
| [GameTimeTracker](GameTimeTracker/) | v1.5.3 | 自动记录每个游戏玩多久，纯本地存储 | [安装包][gtt-setup] · [免安装版][gtt-portable] |

[gtt-setup]: https://github.com/andyxiaoweifsd/apps/raw/main/GameTimeTracker/builds/GameTimeTracker-Setup-1.5.3.exe
[gtt-portable]: https://github.com/andyxiaoweifsd/apps/raw/main/GameTimeTracker/builds/GameTimeTracker-1.5.3.exe

## 目录约定

每加一个 app，就在根目录建一个同名文件夹，结构保持统一：

```
apps/
├── README.md                     ← 本文件，新增 app 在这里登记一行
└── <AppName>/
    ├── README.md                 ← 这个 app 的介绍、下载、更新说明
    ├── update.json               ← 自动更新清单（version / url / sha256 / notes）
    └── builds/
        ├── <AppName>-<版本>.exe            ← 免安装版，供自动更新使用
        └── <AppName>-Setup-<版本>.exe      ← 安装包
```

几条约定：

- **只留最新版**。旧版本的二进制从 `builds/` 删掉，避免仓库越滚越大（历史仍在 git 记录里，需要时能翻出来）。
- **改版本就改三处**：换掉 `builds/` 里的文件、更新 `update.json` 的 `version`/`url`/`sha256`/`size`、更新本文件和子目录 README 里的版本号。
- **`update.json` 的 `url` 用 `raw` 地址**，指向 `builds/` 里的免安装版 exe，程序下载后按 `sha256` 校验，对不上就丢弃。
- **源码不进这个仓库**。这里只有可执行文件，代码在各自的私有仓库。

## 下载说明

- 链接点进去是文件页面，再点右上角的下载按钮；或者直接用表格里的链接。
- 这些程序都只支持 64 位 Windows 10 / 11。
- 程序没有代码签名，Windows 可能提示“已保护你的电脑”，点「更多信息」→「仍要运行」即可。

## 校验

每个版本的实际字节数与 SHA256 都写在对应 app 的 `update.json` 里。想确认下载完整，可以在 PowerShell 里跑：

```powershell
Get-FileHash .\GameTimeTracker-Setup-1.5.3.exe -Algorithm SHA256
```

结果与 `update.json` 里的 `sha256` 一致即可。
