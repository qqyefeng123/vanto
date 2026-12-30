# Vanto 万拓 · 官方发布站

Vanto（万拓）——外贸人的专业管理平台。本仓库用于存放官方下载页、版本发布说明与客户端更新源 JSON；安装包拆分为 9 个分片随仓库分发（下载页自动拼接并校验 SHA256），GitHub Releases 同步提供完整备份包。

- 官网 / 下载页（一键下载并校验）：https://qqyefeng123.github.io/vanto/#download
- 1.0.0 完整包备份（GitHub Release）：https://github.com/qqyefeng123/vanto/releases/download/v1.0.0/Vanto-1.0.0-win.zip
- 1.0.0 SHA256 校验文件：https://qqyefeng123.github.io/vanto/downloads/Vanto-1.0.0-win.zip.sha256
- 1.0.0 更新源：https://qqyefeng123.github.io/vanto/updates/1.0.0.json
- 发布说明：`releases/1.0.0.md`

## 目录说明

- `index.html`：下载页（单文件自包含，点击下载自动拉取 `downloads/` 下 9 个分片并校验 SHA256）
- `downloads/`：`Vanto-<版本>-win.zip.part1` ~ `part9` 分片与 `.zip.sha256` 校验文件（完整大包超过 GitHub 单文件 100MB 限制，因此拆分存储；完整备份包同步上传到 GitHub Releases）
- `releases/`：各版本发布说明
- `updates/`：客户端更新源 JSON
- `favicon.ico`：站点图标

## 发布新版本

1. 更新 `releases/<版本>.md` 和 `updates/<版本>.json`（更新源需重新签名）；
2. 从 `Vanto-<版本>-win.zip` 生成 9 个分片和 `.sha256`，同步更新 `downloads/` 与 `index.html` 中的大小、SHA256 和分片版本参数；
3. 先上传分片，拿到包含新分片的提交号填入 `index.html` 的 `COMMIT`，再上传下载页与其余文件，推送提交到 `main` 分支并等待 GitHub Pages 更新；
4. 在 GitHub 创建对应 tag 的 Release，上传完整 `Vanto-<版本>-win.zip` 和 `.sha256` 文件作备份；
5. 实测从 Pages 拼接下载 9 个分片并核对 SHA256，同时核对 GitHub Release 资产、正文与发布说明一致。
