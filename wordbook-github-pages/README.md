# 词本 Wordbook — GitHub Pages 部署指南

压缩包内已经准备好所有需要的文件：
- `index.html`（网页主程序）
- `manifest.json`（PWA 主屏幕配置）
- `sw.js`（离线缓存脚本）
- `icon-192.png` / `icon-512.png`（iPhone 桌面图标）

## 上传并上线只需 3 步

1. **新建仓库**：登录 GitHub → 右上角 `+` → **New repository** → 名字填 `wordbook` → 选择 **Public** → 点 **Create repository**。
2. **上传文件**：在新仓库页面点 **uploading an existing file**，把解压出来的这几个文件（`index.html`、`manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png`）**直接一起拖进去** → 点下方绿色 **Commit changes**。
3. **开启网址**：进入仓库上方 **Settings** → 左侧 **Pages** → `Branch` 下拉框选择 **main**、文件夹保持 **/ (root)** → 点 **Save**。

等待约 1 分钟，刷新 Pages 页面就会看到你的专属网址：`https://<你的用户名>.github.io/wordbook/`。

## 添加到 iPhone 主屏幕
用 iPhone 的 **Safari** 打开这个网址 → 点底部 **分享** → **添加到主屏幕**，以后点桌面图标就会全屏打开，单词全部离线保存在手机本地。
