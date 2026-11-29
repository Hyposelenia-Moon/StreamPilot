# 贡献指南

欢迎提交问题、改进文档与代码。为了少走弯路，动手前请先看下面几条。

## 环境

- Windows 10 / 11 x64
- .NET 10 SDK（`dotnet --list-sdks` 能看到 `10.x`）
- Node.js 20+（前端回归测试与离线结构分析）

## 本地流程

```powershell
# 开发运行
powershell -NoProfile -ExecutionPolicy Bypass -File build\run-dev.ps1

# 全部测试：C# 单测 + 播放页 JS 回归 + 静态红线 + 离线结构分析
powershell -NoProfile -ExecutionPolicy Bypass -File build\test.ps1

# 打包（产物写入 StreamPilot_publish，可带 -OutputDirectory 改位置）
powershell -NoProfile -ExecutionPolicy Bypass -File build\publish.ps1
```

单独跑某一类测试、弹幕压测、静态检查的命令见 [README 的「开发」一节](README.md#开发) 与
[测试与覆盖率矩阵](docs/testing/coverage-matrix.md)。

## 提交前自检

1. `dotnet build StreamPilot.slnx` **0 警告 0 错误**（仓库启用了 `TreatWarningsAsErrors`）。
2. `build\test.ps1` 四个阶段全绿——**不能只跑 C# 或只跑前端**。
3. 改了 `Web/` 下的播放页，请一并跑 `tests/web` 的 JS 回归。
4. 新增行为请补对应测试；纯文档改动不强制。

## 提交信息

```
prefix: 中文描述

 - 具体改动一
 - 具体改动二
```

`prefix` 取 `feat` / `fix` / `docs` / `refactor` / `perf` / `test` / `chore` / `ci`。
一个提交只做一件事；格式化改动与行为改动分开。

## 代码红线

完整约定见 [`CLAUDE.md`](CLAUDE.md) 与 [依赖规则](docs/architecture/dependency-rules.md)，最容易踩的几条：

- 不提交隐私文件、Cookie、平台官方二进制或抓包产物；`tools/` 只放说明。
- 不绕过平台风控：不实现签名逆向、不伪造设备指纹、不代做登录。
- UI 线程不阻塞网络与磁盘；`async void` 只用于事件处理器且内部必须捕获异常。
- 不吞异常、不无限重试；失败要有明确文案与日志。
- `Core` 不依赖任何 UI 框架；`Bridge` 只监听 `127.0.0.1`。
- `docs/` 下文件名一律 ASCII，正文与注释用中文。

## 提 Issue / PR

- **问题反馈**：请附上「设置 → 高级 → 记录详细诊断日志」打开后产生的日志
  （`%LOCALAPPDATA%\StreamPilot\logs`，签名与 Cookie 已脱敏）、Windows 版本、平台与房间号。
- **PR**：从 `main` 切分支，保持改动聚焦；描述里写清「改了什么 / 为什么 / 怎么验证」。
  涉及播放策略、消息契约或中继安全边界的改动，请同步更新 `docs/` 下对应文档。
- 评审以「能否复现、是否有测试、是否越过红线」为准，不要求特定风格。

## 许可

提交的代码默认以本仓库的 [MIT 许可](LICENSE) 授权。
