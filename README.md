# Vanto 万拓 · 官方发布站

Vanto（万拓）——外贸人的专业管理平台。本仓库用于存放官方下载页、版本发布说明与客户端更新源 JSON；安装包通过 GitHub Pages 直链分发，GitHub Releases 同步备份。

- 官网 / 下载页：https://qqyefeng123.github.io/vanto/
- 1.0.0 下载（Pages 直链）：https://github.com/qqyefeng123/vanto/releases/download/v1.0.0/Vanto-1.0.0-win.zip
- 1.0.0 备份下载（GitHub Release）：https://github.com/qqyefeng123/vanto/releases/download/v1.0.0/Vanto-1.0.0-win.zip
- 1.0.0 更新源：https://qqyefeng123.github.io/vanto/updates/1.0.0.json
- 发布说明：`releases/1.0.0.md`

## 目录说明

- `index.html`：下载页（单文件自包含）
- `downloads/`：当前版本 `.sha256` 校验文件（安装包 167MB 走 GitHub Release 资产分发，仓库只保留校验文件）
- `releases/`：各版本发布说明
- `updates/`：客户端更新源 JSON
- `favicon.ico`：站点图标

## 发布新版本

1. 更新 `releases/<版本>.md` 和 `updates/<版本>.json`；
2. 推送提交到 `main` 分支，等待 GitHub Pages 更新；
3. 在 GitHub 创建对应 tag 的 Release，上传 `Vanto-<版本>-win.zip` 和 `.sha256` 文件；
4. 核对下载页上的版本号、SHA256 与安装包一致。