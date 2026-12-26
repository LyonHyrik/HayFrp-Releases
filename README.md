# HayFrp-Releases
The releases of hayfrp main program.

## 同步规则

1. 私有仓库 `LyonHyrik/HayFrp` CI 发布 tag `X` 的 Release。
2. 在本仓库给同 tag `X` 打 tag 并推送，触发 `sync-release` workflow。
3. workflow 回拉私有仓库同 tag Release 的全部 `frp*` 二进制与校验和，生成简短更新日志并发布到本仓库。
4. 私有仓库若无同 tag Release，workflow 直接失败。

需在 Settings → Secrets 配置 `PRIVATE_REPO_TOKEN`（具备 `LyonHyrik/HayFrp` 的 Contents: read 权限的 PAT）。

frps / frpc 默认从本仓库最新 Release 自动检测并热更新；设置环境变量 `HAYFRP_AUTO_UPDATE=0` 可关闭。
