# 第三方代码署名（Third-Party Notices）

本仓库的部分代码移植/参考自以下开源项目。按其许可证（均为 MIT）要求在此署名致谢。
若以二进制/源码形式对外分发本软件，请保留本文件。

## SPlayer-Next（SPlayer）

- 仓库：https://github.com/imsyy/SPlayer （MIT License）
- 移植内容：
  - `frontend/src/lib/parseYRC.js` —— 网易云逐字歌词（YRC）解析，移植自 `src/utils/lyric/parseYRC.ts`
  - `server-go/internal/weapi/`（weapi/eapi/xeapi）—— 网易接口加密协议，对齐/复刻其 `encrypt.eapi`、`crypto/xeapi` 实现
  - `server-go/internal/sources/netease/yrc.go` —— YRC 歌词获取链路
  - `server-go/internal/sources/netease/netease.go` —— 歌单搜索（cloudsearch type=1000）等接口对齐
  - Web 信息架构（侧边栏分组等）参考其 UI 组织

## YesPlayMusic

- 仓库：https://github.com/qier222/YesPlayMusic （MIT License）
- 移植/参考内容：
  - `frontend/src/lib/shortcuts.js` —— 全局键盘快捷键参考其同名实现
  - `server-go/internal/sources/netease/netease.go` —— MV 搜索（type=1004）、排行榜、新碟等接口参考
  - 发现页/每日推荐/歌单广场等功能形态（specs/004-yesplaymusic-ports）

## Navidrome（仅设计思路借鉴）

- 仓库：https://github.com/navidrome/navidrome （GPL-3.0）
- 登录接口 IP 限流（`server-go/internal/server` 的 `wrapWithLoginLimit`）借鉴其 AuthRequestLimit 思路，未复制代码，不构成衍生作品。

## goja（第三方依赖）

- 仓库：https://github.com/dop251/goja （MIT License）
- 用途：`server-go/internal/plugins/lxsource/` 的 JS 运行时——音源插件体系（specs/023-plugin-sources）
  中执行用户自备的 LX Music `.js` 音源脚本。纯 Go 实现、无 CGo。
- 说明：本仓库**不附带任何音源脚本**；goja 仅作为中立解释器组件分发。

## LX Music（仅接口契约参照）

- 仓库：https://github.com/lyswhut/lx-music-desktop （MIT License）
- 参照内容：自定义音源脚本 API 的接口形态（`send(EVENT_NAMES.inited, {sources})` /
  `lx.on(EVENT_NAMES.request, handler)` / `lx.request` / `lx.utils`），用于实现
  `server-go/internal/plugins/lxsource/` 的宿主桥。**未复制其任何代码**，宿主桥为本仓库原创实现。

## music-dl（仅接口思路参照，未复制代码）

- 仓库：https://github.com/dylan121322/music-dl （**AGPL-3.0**）
- 参照内容：JSON 模板音源契约的思路（`sources/template.py`）。specs/023 的模板解释器为
  本仓库**原创实现**，未复制其任何代码（AGPL 不允许移植，见 spec 023 许可证红线）。

## Snapcast（捆绑/调用外部 GPL-3.0 二进制）

- 仓库：https://github.com/badaix/snapcast （GPL-3.0）
- 用途：同步多房间播放的服务端（snapserver）。本仓库**不包含 Snapcast 代码**，也未移植/复刻其实现；
  仅在可选的多房间功能里**作为独立外部进程被编排/调用**（`server-go/internal/snapcast` 只实现了与它的
  JSON-RPC 控制协议通信，属于独立实现）。
- 分发形态（任选其一）：
  - macOS：`SNAPSERVER_BIN=<自行编译的 snapserver 二进制> ./build-mac.sh` 把它捆绑进 HomePhono.app 的
    `Contents/MacOS/snapserver`；
  - Docker：`docker compose -f docker-compose.yml -f compose.snapcast.yml up` 拉取官方 release .deb 运行独立
    snapserver 容器。
- 许可义务：snapserver 采用 **GNU GPL v3**。若随本软件分发该外部二进制，须提供 Snapcast 完整源码或书面
  源码提供要约，并随带 GPL-3.0 许可文本。官方源码：
  https://github.com/badaix/snapcast/archive/refs/tags/v0.35.0.tar.gz
- 协议文档：`Refs/snapcast/doc/binary_protocol.md`（JSON-RPC/音频协议，仅作接口参照，非衍生代码）。

## ytmusicapi（仅协议事实参照，未复制代码）

YouTube Music InnerTube 请求族（endpoint 族、WEB_REMIX context、SAPISIDHASH 签名）的
接口事实参考自 ytmusicapi（MIT License，https://github.com/sigma67/ytmusicapi）。
全部实现为 server-go `internal/ytm` 内的 Go 原创代码，未复制任何源码。

## Rain120/qq-music-api（仅协议事实参照，未复制代码）

QQ 音乐旧版 GET 接口（歌单广场 tag/列表）的端点事实参考自 Rain120/qq-music-api
（MIT License，https://github.com/Rain120/qq-music-api）。musicu.fcg 模块族
（CgiGetDiss/UrlGetVkey/Toplist/GetSimilarSongs 等）为基于公开协议事实的 Go 原创实现。

**GPLv3 红线**：L-1124/QQMusicApi（Python）为 GPLv3+，仅作协议存在性核查参考，
**禁止移植其任何代码**——本仓库 QQ 集成（`internal/qqsession`、`internal/sources/qq`）
全部为原创实现。

## yt-dlp（外部二进制子进程调用）

YouTube 流解析以外部 yt-dlp 二进制子进程完成（`internal/ytm/stream.go`，Unlicense
License，https://github.com/yt-dlp/yt-dlp），不链接、不分发其代码；Docker 运行时镜像
经 Alpine 包管理器安装。部署方自行保证二进制来源与合规使用。

## input-switch-polyfill（前端按需 polyfill）

- 仓库：https://github.com/tomayac/input-switch-polyfill （Apache-2.0 License）
- 用途：浏览器不支持原生 `<input type="checkbox" switch>` 时按需加载，补齐开关样式与
  `role="switch"` 语义（`frontend/src/main.jsx` 特性检测后动态 import）。
- 说明：仅作为构建产物的一部分随 Web 前端分发；许可证文本见 npm 包内 LICENSE。

## @oddbird/popover-polyfill（前端按需 polyfill）

- 仓库：https://github.com/oddbird/popover-polyfill （BSD-3-Clause License）
- 用途：浏览器不支持 Popover API 时按需加载，供通知 toast（`popover="manual"`）在旧浏览器中
  仍可显示与关闭（`frontend/src/main.jsx` 特性检测后动态 import）。
- 说明：仅作为构建产物的一部分随 Web 前端分发；许可证文本见 npm 包内 LICENSE。

## 内容数据来源署名（非代码）

艺术家/专辑详情页的百科长文资料（`server-go/internal/infoproviders/`）来自以下开放数据源，展示端保留"资料来源"署名：

- **Wikipedia** —— 词条正文全文，CC BY-SA 3.0（https://creativecommons.org/licenses/by-sa/3.0/），经 MediaWiki Action API 获取
- **MusicBrainz** —— 艺术家/专辑规范 ID 与别名消歧，CC0（https://musicbrainz.org/doc/MusicBrainz_Database/License），经 Web Service 2.0 获取（遵守 1 req/s 限速）
- **Wikidata** —— 跨语言词条链接（sitelink），CC0（https://www.wikidata.org/wiki/Wikidata:Licensing）

---

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
