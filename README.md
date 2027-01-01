# KoreanVocab2 Releases

ㅅㄷ单词（KoreanVocab2）的安装包发布仓库，供应用内自动更新使用（不需要自建服务器）。

## 文件

- **Releases**：每个版本的 APK 附件，tag 形如 `v<versionCode>`（例如 `v1436`），Release 正文即应用内显示的更新日志。
- **update.json**：最新版本元数据（含预发布版本），预览通道读取。
- **update-stable.json**：最新正式版元数据，正式通道读取。
- `scripts/publish_release.sh`（在 App 源码仓库里）：一键完成建 Release、传 APK、写上面两个 JSON、刷新 jsDelivr 缓存。

## 发布流程

1. 改 `app/build.gradle.kts` 里的 `versionCode` / `versionName`
2. `./gradlew :app:assembleRelease` → `zipalign` → `apksigner` 签名
3. `scripts/publish_release.sh <signed-apk> <versionCode> <versionName> <notes.md> [--prerelease]`

## 客户端读取顺序

1. GitHub API：`/releases/latest`（正式通道）或 `/releases`（预览通道）
2. API 不通时退回静态 JSON：`gh-proxy.com` → `ghproxy.net` → `raw.githubusercontent.com` → `cdn.jsdelivr.net`
3. APK 下载：GitHub 直连 → `gh-proxy.com` → `ghproxy.net`，下载后校验 SHA-256 与签名证书
