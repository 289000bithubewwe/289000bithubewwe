# <p align="center"><img src="./assets/hero.svg" alt="boundless · 无界" width="100%"></p>

<p align="center">
  <a href="https://github.com/289000bithubewwe/boundless/releases/latest"><img src="https://img.shields.io/github/v/release/289000bithubewwe/boundless?color=FB923C&label=latest%20release&style=for-the-badge" alt="Latest release"></a>
  <a href="https://github.com/289000bithubewwe/boundless/blob/main/LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-FB923C?style=for-the-badge" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/WINDOWS-x64%20NATIVE-2B2118?style=for-the-badge" alt="Windows x64 native">
  <img src="https://img.shields.io/badge/RUST-zero%20runtime%20deps-0B1220?style=for-the-badge" alt="Rust native">
  <img src="https://img.shields.io/badge/TESTS-106%20PASSING-2F855A?style=for-the-badge" alt="106 tests passing">
</p>

<p align="center"><img src="./assets/stats.svg" alt="boundless stats" width="100%"></p>

> **把 AI 工作台做成一个 Rust x64 原生 exe。** 不内置模型、不依赖 .NET / Electron / 常驻 Node.js：BYOK 接入任意 OpenAI 兼容模型，五档权限、ToolHost 六段执行链、插件平台 2.0、技能中枢、长期记忆、Plan Canvas、离线知识包、MCP 双向桥、检查点回滚与审计日志全部在本地闭环。

```text
C:\> boundlss --status
CORE       Rust x64 native · WebView2 · zero .NET / Electron / Node runtime
MODEL      BYOK · 22+ providers · any OpenAI-compatible HTTPS endpoint
TOOLS      22 native tools · every call through ToolHost → permission → audit
SKILLS     1 `skill` tool · auto-routes built-in + installed SKILL.md · token saver
KNOWLEDGE  Apple HIG 124 · modern-web-guidance 217 · demolab 4 · ECC 8
MEMORY     frozen long-term snapshot · zero-LLM session search · Plan Canvas · cron
PLUGINS    manifest v2 · capabilities/contributes · UI slots · rollback · DSH 0.4 bridge
TESTS      106 / 106 passing · 10 suites · Rust unit tests 12 / 12
VERSIONS   v1.0.0 → v1.5.0 · every release is a readable textbook chapter
```

---

## ⚡ 为什么 boundlss 配得上你的 Star

- **🦀 真正的 Rust 原生桌面底座**：Win32 + WebView2 + 手写 HTTPS-only 代理 + 零第三方 Rust crate，桌面壳、工具内核、无头浏览器、电脑操作、诊断基线、多语言运行时全部编译进一个 exe。
- **🧠 能沉淀知识的本地工作台**：长期记忆冻结快照、零 LLM 会话检索、Plan Canvas 批注与 verdict、分层 cron 零 Token 预检、技能库体检归档、内容寻址评测与失败回滚。
- **🎯 一个 `skill` 工具自动应对不同任务**：技能中枢按任务路由并只加载命中的 `SKILL.md`，不常驻技能目录；离线内置 Apple HIG 124 篇、modern-web-guidance 217 篇、demolab 4 技能与 ECC 精选 8 技能，不联网、不执行上游脚本。
- **🛡️ 权限不是摆设**：五档权限 × ToolHost 六段链路 × 自动审查 × JSONL 审计 × 工作区检查点一键回滚；写文件先拿真实证据，缺证据直接拦截。
- **🧩 扩展平台而不是提示词堆砌**：清单 v2 `capabilities` / `contributes` 门控、四类 UI 插槽、安装 / 升级 / 回滚 / 禁用隔离、8 个 DSH / Cordis 兼容垫片、MCP 客户端 + 本地 JSON-RPC 服务端、DSH 0.4 旧插件兼容桥与可选本地能力包。
- **📚 全网少见的“教材级开源”**：每个大版本都有真实定位、源码地图、动手练习与从 0 复刻路线，老版本全部作为学习版长期保留。

<p align="center"><img src="./assets/constellation.svg" alt="boundless repository constellation" width="100%"></p>

## 🧭 仓库星图

| 仓库 | 定位 | 里面有什么 |
| --- | --- | --- |
| **[boundless](https://github.com/289000bithubewwe/boundless)** | 🚀 最新主线 · v1.5.0 | 最新源码、Rust x64 主程序、自解压安装包、完整文档与 106 项测试 |
| **[boundless-legacy](https://github.com/289000bithubewwe/boundless-legacy)** | 🏛 老版本档案馆 | v1.0 → v1.5 演进时间线、学习版索引、Release 归档与迁移指南 |
| **[boundless-learn](https://github.com/289000bithubewwe/boundless-learn)** | 🎓 学习与源码注解 | 从 0 到 1 阅读路线、逐版本教学、核心文件注解、动手练习、自测清单 |
| **[boundless-modules](https://github.com/289000bithubewwe/boundless-modules)** | 🧩 模块拆分与架构地图 | Rust 内核 30+ 模块、前端 20+ 模块、插件 SDK、知识层与权限审计数据流 |
| **[boundless-skills](https://github.com/289000bithubewwe/boundless-skills)** | ✨ 技能中枢与离线知识包 | Apple HIG / modern-web-guidance / demolab / ECC 索引与技能路由说明 |

## 🕰 版本进化史

| 版本 | 主题 | 解决的问题 |
| --- | --- | --- |
| **v1.0.0** | 原生桌面壳 | Win32 + WebView2 + 本地 HTTP + HTTPS-only 代理 + 单文件自解压安装器 |
| **v1.1.0** | 平台工具内核 | ToolHost 六段链路、五档权限、JobCenter / SSE、JSONL 审计、运行中心 |
| **v1.2.0** | 插件平台 2.0 | 清单 v2、UI 插槽、生命周期回滚、MCP 双向桥、检查点、OpenAPI 3.1 |
| **v1.2.1** | Rust 核心框架 | 无头浏览器 / 电脑操作 / 诊断基线 / 多语言运行时全部长进内核 |
| **v1.3.0** | 技能与设计质量 | 真 `SKILL.md` 通道、技能中枢单插件、离线知识包、证据式写入门禁、常驻热核 |
| **v1.4.0** | 本地知识层 | 记忆冻结、零 LLM 会话检索、Plan Canvas、分层 cron、技能体检归档、评测审计 |
| **v1.5.0** | 可选能力包 + DSH 0.4 桥 | MinerU / whisper.cpp / solver / 文风统计 / 每日简报、DSH 兼容 RPC、22 个原生工具 |

## ⬇️ 立即启动

```powershell
# 方式一：下载最新自解压安装包
# https://github.com/289000bithubewwe/boundless/releases/latest

# 方式二：克隆源码构建（Windows 10/11 x64）
git clone https://github.com/289000bithubewwe/boundless.git
cd boundless\build-src
npm ci
npm run build:sfx
npm test
```

<p align="center">
  <a href="https://github.com/289000bithubewwe/boundless/releases/latest"><img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST-v1.5.0-FB923C?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest"></a>
  <a href="https://github.com/289000bithubewwe/boundless-learn"><img src="https://img.shields.io/badge/🎓_START_LEARNING-源码注解-0EA5E9?style=for-the-badge" alt="Start learning"></a>
  <a href="https://github.com/289000bithubewwe/boundless-modules"><img src="https://img.shields.io/badge/🧩_EXPLORE_MODULES-架构地图-A78BFA?style=for-the-badge" alt="Explore modules"></a>
  <a href="https://github.com/289000bithubewwe/boundless-legacy"><img src="https://img.shields.io/badge/🏛_VISIT_ARCHIVE-老版本-64748B?style=for-the-badge" alt="Visit archive"></a>
</p>

---

<p align="center">
  <sub><b>boundless · 无界</b> — local-first · BYOK · Rust native · MIT Open Source</sub><br>
  <sub>如果它让你眼前一亮，点个 ⭐ Star 让更多人看到这个本地 AI 工作台。</sub>
</p>
