# apk-hub · 各游戏的安卓服务端安装包

一个游戏一个目录，目录里放这个游戏的安装包和「版本清单」。

```
apk-hub/
├── extinct-arena/                  # 游戏：灭绝动物大乱斗
│   ├── version.json                # 版本清单（客户端/服务器读它判断有没有新版）
│   └── apk/
│       └── 灭绝动物同步服务器-v0.4.2.apk
└── <以后的新游戏>/ …
```

## 约定

- **稳定清单地址**（每个游戏固定，不要改文件名）：
  `https://raw.githubusercontent.com/larkerdev/apk-hub/main/<游戏目录>/version.json`
- **下载地址**：
  `https://github.com/larkerdev/apk-hub/raw/main/<游戏目录>/apk/<文件名>.apk`
- `version.json` 字段：`game`、`gameSlug`、`versionName`、`versionCode`、`page`（页面版本）、`size`、`sha256`、`file`、`apkUrl`、`publishedAt`。
- 新游戏：新建一个 `<游戏目录>/apk/`，放包 + 写 `version.json`，地址按上面规则拼即可，客户端只改「清单地址」一处。
- 安装包只在 `main` 分支，文件名带版本号，历史版本保留便于回退。
