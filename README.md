## Henry Li

独立开发者，做 AI 编码智能体的 Web 客户端与插件。  
Independent developer building web clients and plugins for AI coding agents.

## 项目 / Projects

**[Pidance](https://github.com/henlii/pidance)**  
面向 [Pi](https://github.com/badlogic/pi-mono) coding agent 的开源 Web 客户端。直接读取本机 Pi 会话，沿用 Pi SDK 的会话与运行时语义。npm：`@henlii/pidance`。  
Open-source web client for the [Pi](https://github.com/badlogic/pi-mono) coding agent. Reads local Pi session files directly and preserves Pi SDK session and runtime semantics. npm: `@henlii/pidance`.

**[dsh-plugins](https://github.com/henlii/dsh-plugins)**  
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件集合。每个插件是独立 npm 包，带 profile 挂载层，`dsh plugin add` 即可安装。现有：内网密码认证（`dsh-web-auth`）、版本更新器（`dsh-update`）。  
Plugin collection for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). Each plugin is a standalone npm package with a profile bundle patch and installs via `dsh plugin add`. Includes LAN/Tailscale password auth (`dsh-web-auth`) and an in-app updater (`dsh-update`).
