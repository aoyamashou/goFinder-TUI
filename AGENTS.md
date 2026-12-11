# goFinder-TUI 项目规范

## 发版

推送 `v*` tag 后由 `.github/workflows/release.yml`（GoReleaser）构建并发布。

### Homebrew（发版时注意）

- 自用 tap `aoyamashou/homebrew-tap` 每 6 小时按 `releases/latest` 更新版本与 sha256。发版后可立即执行 `gh workflow run update.yml -R aoyamashou/homebrew-tap`，再用 `gh run list -R aoyamashou/homebrew-tap` 确认成功。
- tag 必须是 `v<版本号>`；draft、prerelease 不会被收录。
- 资产名不能改：`gf_darwin_arm64.tar.gz`、`gf_darwin_amd64.tar.gz`、`gf_linux_arm64.tar.gz`、`gf_linux_amd64.tar.gz`。
- 缺资产会让整个更新任务失败，连累 tap 里另外两个项目，发布时资产要齐全。发布后替换过资产要手动触发一次更新，否则 sha256 不匹配。
- 脚本只改版本与 sha256。二进制名、资产名、支持的系统/架构、最低 macOS 版本变化时要同步手改 tap 的 `Formula/gofinder-tui.rb`；资产名不再是 `gf_*.tar.gz` 时还要改 `scripts/update.py`。
- 公开仓库 60 天无活动时 GitHub 会停用定时 workflow；发现没更新先检查，停用了就 `gh workflow enable update.yml -R aoyamashou/homebrew-tap`。
