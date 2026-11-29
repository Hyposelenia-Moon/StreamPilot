# StreamPilot

Windows 桌面直播工具：**多平台低延迟播放 + 直播回放录制 + mpv 外挂**。
B站 / 抖音 / 虎牙 / 斗鱼 在同一界面处理，解压即用，不需要安装运行环境。

> 当前版本 v0.2.4 · 变化见 [RELEASE-NOTES.md](RELEASE-NOTES.md)

## 功能

| 能力 | 说明 |
|---|---|
| 低延迟播放 | 内置播放器默认「稳定缓冲」，画面下方「缓冲」下拉可切「极限追帧」；目标延迟档位在设置里调 |
| 最高画质 | 「画质」下拉，档位名与官方直播间一致；HDR / 高帧率按平台接口声明标注 |
| 原始流录制 | 不转码、自动分段、断流重连；结束后无损转封装为 MP4，成功才删除原 FLV |
| 实时弹幕 | B站弹幕只读接收，默认关闭；支持屏蔽词、合并重复弹幕 |
| 视频统计 | 「统计」浮层显示分辨率、帧率、编解码、码率、缓冲、已播、丢帧与线路 |
| mpv 外挂 | 一键把当前直播交给本机 mpv，用于超分 / HDR / 系统缺 HEVC 解码时 |
| 预设与自动录制 | 预设收藏、开播状态刷新、开播自动录制、下播自动停止 |
| 软件内更新 | 启动后静默检查 GitHub Releases，可在窗口内下载并替换 |

## 安装

1. 解压 `StreamPilot-windows-v0.2.4.zip`；
2. 运行 `StreamPilot-windows-v0.2.4.exe`；
3. 若提示缺少 WebView2 运行时，安装一次
   [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)
   （Win10 1803+ 与 Win11 通常自带）。

绿色软件：不写注册表、不注册服务。卸载即删除程序文件夹与 `%LOCALAPPDATA%\StreamPilot`。

## 快速上手

1. 左侧 **直播源** 粘贴房间号或直播间链接 → **解析房间**（平台按域名自动识别，无需手选）；
2. 画面下方点 **播放**；设置里可开启「解析成功后自动开始播放」；
3. 想以后一键打开：**＋新增预设**，填主播名与链接即可——房间未开播也能保存；
4. 想边看边存：**开始录制**，文件按 `{平台}\{主播}\` 保存；
5. 需要更高画质或超分：点 **mpv 播放**（需自备 `mpv.exe`，放到 `tools\mpv\` 或在设置里指定路径）。

画面下方是唯一控制区：播放 / 暂停 / 停止 · 音量 · 参数（线路 / 缓冲 / 统计） · 弹幕 · 画质 · 全屏。
「暂停」保留会话可继续，「停止」结束会话并关闭画面。

## 平台支持

| 平台 | 房间号 | 链接 | 内置播放 | 录制 | 备注 |
|---|:---:|:---:|---|---|---|
| 哔哩哔哩 | ✅ | ✅ | FLV / HLS-TS / HLS-fMP4 | FLV / TS | 4K / HDR 等高档需登录态 |
| 抖音 | ✅ | ✅ | FLV / HLS-TS | FLV / TS | 支持分享短链与 `live_web_rid` 形式 |
| 虎牙 | ✅ | ✅ | FLV / HLS-TS | FLV / TS | 20M 档需官方 App 扫码登录 |
| 斗鱼 | ✅ | ✅ | ⚠️ 多数房间仅 RTMP | ⚠️ 仅 FLV / TS 房间 | 多数房间需改用 mpv |

> 各平台接口、档位表与风控处理见[平台解析器说明](docs/parsers/README.md)。

## 配置与数据

| 内容 | 位置 |
|---|---|
| 配置（含 Cookie） | `%LOCALAPPDATA%\StreamPilot\config.json` |
| 预设 | `%LOCALAPPDATA%\StreamPilot\presets.json` |
| 日志 | `%LOCALAPPDATA%\StreamPilot\logs\` |
| 录制文件 | 默认 `%USERPROFILE%\Videos\StreamPilot\{平台}\{主播}\` |

设置项在 **⚙ 设置**（常用 / 弹幕 / 高级 / 更新）。部分平台把最高档限定给登录用户，
可在「常用 → 账号 Cookie」填入本账号 Cookie：它只参与解析换取播放地址，
播放与本地中继都不携带登录态，仅写入本机配置且不落日志。

## 常见问题

| 现象 | 处理 |
|---|---|
| 解析失败 / 找不到直播间 | 确认主播在播、输入的是直播间链接而非主页 |
| 所有线路都连不上 | 换档位或改用 **mpv 播放**，并查看日志 |
| 卡顿、反复重连 | 「缓冲」选「稳定缓冲」；极限追帧把目标延迟调到 250 ms |
| 提示缺少 HEVC 解码 | 换 H.264 档位，或用 **mpv 播放** |
| 左栏显示「桥接：未启动」 | 端口被占用或安全软件拦截；重启仍失败看日志 |
| 需要反馈问题 | 开启「记录详细诊断日志」，附 `logs` 目录（签名与 Cookie 已脱敏） |

完整排查（日志字段含义、缓冲失控判据、平台特例）见[故障排查](docs/runbooks/troubleshooting.md)。

## 开发

环境：Windows 10 / 11 x64、.NET 10 SDK、Node.js 20+。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build\run-dev.ps1   # 开发运行
powershell -NoProfile -ExecutionPolicy Bypass -File build\test.ps1      # 全部测试
powershell -NoProfile -ExecutionPolicy Bypass -File build\publish.ps1   # 打包
```

分层：`App`（WPF + WebView2 组合根）→ `Core`（模型 / 契约）← `Parsers` / `Recording` / `Bridge`。
宿主与播放页只通过消息契约通信，`Bridge` 只监听 `127.0.0.1`。
工程红线见 [`CLAUDE.md`](CLAUDE.md)，依赖与命名规则见[依赖规则](docs/architecture/dependency-rules.md)，
测试矩阵与最新验证状态见[覆盖率矩阵](docs/testing/coverage-matrix.md)。

## 文档索引

| 想了解 | 文档 |
|---|---|
| 架构决策（技术栈 / 分层 / 解析契约 / 录制 / 打包 / 中继安全） | [docs/adr](docs/adr) |
| 播放策略：追帧、候选探测、断流恢复 | [playback-strategy.md](docs/architecture/playback-strategy.md) |
| 宿主与播放页的消息契约 | [player-message-contract.md](docs/architecture/player-message-contract.md) |
| 各平台接口、档位与风控处理 | [docs/parsers](docs/parsers/README.md) |
| 故障排查与日志判据 | [troubleshooting.md](docs/runbooks/troubleshooting.md) |
| 测试分层与覆盖率矩阵 | [coverage-matrix.md](docs/testing/coverage-matrix.md) |
| 第三方库版本与许可 | [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) |
| 版本变化 | [RELEASE-NOTES.md](RELEASE-NOTES.md) |

## 致谢

录制行为参考 [BililiveRecorder](https://github.com/BililiveRecorder/BililiveRecorder)；
多平台解析思路参考 [Lsar](https://github.com/alley-rs/lsar)；
画质档位口径参考 [biliLive-tools](https://github.com/renmu123/biliLive-tools)；
低延迟播放参考 MultiLive（本地参考实现）。以上均为**只读参考，未复用其源码**，
复用与重写边界见各 ADR。随包分发的前端库 `mpegts.js` 与 `hls.js` 为 Apache-2.0。

## 贡献

欢迎提 Issue 与 PR，先看[贡献指南](CONTRIBUTING.md)与[行为准则](CODE_OF_CONDUCT.md)。
反馈问题时请附上「记录详细诊断日志」产生的日志（签名与 Cookie 已脱敏）。

## 许可

本项目源码采用 [MIT 许可](LICENSE)。
随包分发的 `mpegts.js` 与 `hls.js` 为 Apache-2.0，许可文本见
`Web/MPEGTS-LICENSE.txt` 与 `Web/HLS-LICENSE.txt`。
