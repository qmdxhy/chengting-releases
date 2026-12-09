# 澄听 · 发布仓库

这个仓库只放 **APK 与版本信息**，App 里的「设置 → 关于 → 检查更新」会读它。

- `version.json`：最新版本信息（versionCode / versionName / 下载地址 / 更新说明）
- `apk/`：历史安装包（文件名建议 `chengting-<版本>.apk`）

## 发新版本步骤

1. 把新 APK 放进 `apk/chengting-<版本>.apk`
2. 改 `version.json` 的 `versionCode` / `versionName` / `url` / `notes`
3. push 到 `main`

App 判断规则：`version.json` 的 `versionCode` **大于** 当前安装包版本码时提示更新。