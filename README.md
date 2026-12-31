<p align="center">
  <a href="https://hawerjamon.github.io/freefall/"><img src="docs/assets/banner.svg" alt="freefall" width="100%"></a>
</p>

<p align="center"><a href="https://hawerjamon.github.io/freefall/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# freefall · 语音 + 屏幕 Agent（OpenAI Skydive 的开源替代）

**Talk, it clicks.** — 说出你要做什么，它飞到屏幕上的位置并把它点完：**语音 + 屏幕 Agent**，本地运行，模型随意换。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black)](https://hawerjamon.github.io/freefall/)
[![keyword](https://img.shields.io/badge/keyword-freefall-7c3aed?style=flat-square)](https://github.com/hawerjamon/freefall)

</div>

---

## 它是什么

Freefall 是一个**语音 + 屏幕 Agent**：按住说话（默认 ⌃Space），它听懂后自己看屏幕、定位控件、移动光标并点击。
**默认本地处理**（语音可留本机）、**任何模型可换**（OpenAI / Anthropic / Google / 本地模型），并提供 MCP 让别的 Agent 也能用。

- **原生 macOS 应用**：菜单栏 App + 屏幕伙伴（告诉你它要操作哪里）
- **四种模式**：Drive（引导）/ Background（后台操作）/ Dry-run / Guide（只解释不操作）
- **执行更稳**：每步之后自动校验，减少「说完成了其实没完成」
- **屏幕答案卡**：回复流式显示
- **任何模型**：wake / 规划模型自选
- **MCP**：其它 Agent 也能调 Freefall
- **Windows / Linux 预览版**

## 快速开始

```bash
git clone https://github.com/hawerjamon/freefall
cd freefall

# macOS：一条命令构建 App（Python 脑 + .app）
make app
open app/build/Freefall.app
```

预编译包见 Releases；校验：`shasum -a 256 -c SHA256SUMS`。

## 目录

| 路径 | 作用 |
|---|---|
| `app/` | macOS 应用（Swift） |
| `protocol/` | 协议定义 |
| `clients/` | 各语言客户端 |
| `packaging/` | 打包脚本 |
| `docs/` | 文档 |

## 常见问题

**freefall 是什么？** — 语音 + 屏幕 Agent：说一句，它自己看屏幕并完成操作；OpenAI Skydive 的开源替代。

**需要联网吗？** — 语音可留本机；模型可用本地或任意 provider。

**支持哪些系统？** — macOS 14+（主），Windows / Linux 预览。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
