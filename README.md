<p align="center"><img src="electron/assets/icon.png" width="76" alt="映箱 · Yingxiang"></p>

<h1 align="center">映箱 · Yingxiang</h1>

<p align="center">整理拍摄素材，摊开参考图，对比剪辑版本。</p>

<p align="center"><a href="https://github.com/soberbw-hash/Yingxiang/releases/latest">下载映箱</a>　·　<a href="使用说明.txt">使用说明</a>　·　<a href="docs/BROWSER-EDITION.md">浏览器版</a></p>

## 选哪个版本？

- **Windows 桌面版** · `Weave-Windows-v*.zip`。可在后台观察文件夹，数据存到你选的本地目录。
- **浏览器版** · `Weave-Browser-v*.zip`。适合临时试用。不在后台观察文件夹，数据只存在当前浏览器。

映箱原名 **Weave**，下载文件还沿用旧名。`*` 代表版本号。两种版本**不会自动同步**项目。

## 从一组镜头开始

1. Windows 版解压后，双击 `映箱\映箱`，不需要安装。浏览器版按[对应说明](docs/BROWSER-EDITION.md)启动。
2. 先建一个本地项目，用素材库整理这一组镜头。找构图时把参考图铺到自由画布，剪辑时用对照功能比较画面。
3. 要交接或换电脑，先做项目备份，把备份放在另一处。多人收集参考图，可以按需使用共享图片库。

## 从导入素材到逐张检查

下图实拍浏览器版；使用专为教程制作的演示素材。

**在网格里整理一组镜头**

![映箱素材库中有九份演示素材，顶部可筛选类型和查看备份入口](docs/readme/asset-library.jpg)

**双击查看大图，补上标签或状态**

![映箱的单张素材预览，右侧可编辑名称、提示词、标签和状态](docs/readme/asset-inspector.jpg)

## 更新时别覆盖项目

Windows 版启动时检查更新，下载新版 ZIP 并校验 SHA-256。关闭程序后，替换原位置的 **程序目录** 再启动。项目文件夹单独存放，不要拿程序包覆盖它。公司设备请遵守 IT 策略。

<details>
<summary>从源码构建和验收</summary>

## 从源码构建

需要 Windows、Node.js 与 pnpm。克隆仓库后执行：

```powershell
pnpm install
pnpm build
pnpm test:updates
pnpm package:desktop -- --zip
```

打包脚本使用当前安装的 Windows Electron 运行时，在 `release/` 中生成便携目录和 ZIP。完整构建/验收说明见 [使用说明](使用说明.txt) 与 [浏览器版说明](docs/BROWSER-EDITION.md)。

</details>

## 许可

仓库当前未附 Weave 源码的开源许可；公开仓库用于阅读和下载，不自动授予复制、修改或再分发 Weave 源码的权利。内置 HarmonyOS Sans 字体按其附带的华为许可单独授权。
