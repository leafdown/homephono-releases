# HomePhono · 留声 — Releases

[HomePhono](https://homephono.com) 是一款自托管音乐服务：曲库索引、转码、歌词与情绪分析全部运行在你自己的硬件上，为 iOS / macOS / Windows / Android / Web 提供统一客户端。

HomePhono is a self-hosted music server: library indexing, transcoding, lyrics and on-device mood analysis run on your own hardware, serving a unified API to native iOS, macOS, Windows, Android and web clients.

> 本仓库是**公开的发布与反馈仓库**：只存放桌面客户端安装包、校验和与发布说明；服务端与客户端源码在私有仓库中维护。
> This is the **public release & feedback repository**: it hosts desktop installers, checksums and release notes. Server/client source code is maintained privately.

## 下载 / Downloads

| 平台 Platform | 文件 File | 说明 Notes |
|---|---|---|
| macOS 13+ (Apple Silicon) | `HomePhono-<version>.app.zip` | 解压后把 `HomePhonoMac.app` 拖进「应用程序」/ Unzip and move `HomePhonoMac.app` to Applications |
| Windows 10/11 (x64) | `HomePhono-<version>-setup.exe` | 安装包（推荐）：双击安装，创建开始菜单快捷方式，可卸载；默认按用户安装免管理员 / Installer (recommended): per-user install, Start-menu shortcut, uninstall support |
| Windows 10/11 (x64) | `HomePhono-<version>.win.zip` | 便携版：解压后运行 `HomePhono.exe` / Portable: unzip and run `HomePhono.exe` |
| 校验 / Checksums | `SHA256SUMS.txt` | 每个发布包附 SHA-256 摘要 / SHA-256 for every asset |
| iOS / Android | 即将发布 Coming soon | — |

前往 **[Releases](../../releases/latest)** 获取最新版本。Go to **[Releases](../../releases/latest)** for the latest version.

> **签名说明 / Signing note**：当前 macOS 构建为 ad-hoc 签名（未公证）、Windows 构建未做代码签名，首次打开可能触发 Gatekeeper / SmartScreen 提示（macOS：右键 → 打开；Windows：更多信息 → 仍要运行）。Developer ID 签名与公证配置完成后会更新发布说明。
> Current macOS builds are ad-hoc signed (not notarized) and Windows builds are unsigned, so Gatekeeper / SmartScreen may warn on first launch. Developer ID signing / notarization will be added in a later release.

## 服务端 / Server (Docker)

```bash
docker pull airprintrelay/homephono:latest
```

- 镜像内置情绪分析模型（ONNX Runtime，`runtime-mood` 变体），支持 `linux/amd64` 与 `linux/arm64`
- 中国大陆镜像：`crpi-dm1cj5vu0ns3j0ep.cn-hangzhou.personal.cr.aliyuncs.com/leafdown/music:latest`
- 完整部署参数（`network_mode: host`、数据卷、曲库挂载、认证等）见 [homephono.com/deploy](https://homephono.com/deploy)

## 反馈 / Feedback

- 🐛 Bug 报告：[新建 Issue](../../issues/new/choose)（请附平台、版本、复现步骤与日志）
- 💡 功能建议：同样通过 Issues 提交
- 🔐 安全问题：请勿公开提交 Issue，参见 [SECURITY.md](SECURITY.md)
- 官网：[homephono.com](https://homephono.com) · 部署文档：[homephono.com/deploy](https://homephono.com/deploy) · 隐私政策：[homephono.com/privacy](https://homephono.com/privacy) · 使用条款：[homephono.com/terms](https://homephono.com/terms)

## 许可 / License

HomePhono 及随附组件的许可与第三方署名见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 与 [LICENSE](LICENSE)。每个发布包内也附带 `THIRD-PARTY-NOTICES.md`。
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [LICENSE](LICENSE); each release archive also bundles `THIRD-PARTY-NOTICES.md`.
