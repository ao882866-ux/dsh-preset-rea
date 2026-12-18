# dsh-preset-rea

把 [REA（Reverse Engineer Anything）](https://github.com/morluto/rea) 做成 DeepSeek Harness 的一个**可选预设模式**。

只有在新建会话时选中「REA 逆向」，才会挂载 REA 的 skill 和 `mcp__rea__*` 工具；standard / minimal / 其它预设完全看不到这些工具，会话开销为零。

## 前置要求

| 项 | 要求 |
|---|---|
| DSH | **0.3.0-rc.1+**（在 Desktop 0.3.0-rc.4 上验证） |
| Node.js | **≥ 24.22.1**（或 22.23.4+、26.12.1+）。REA 7.2.0 仍是这个门槛，低于它的 Node 会在 MCP 启动时报错 |
| 网络 | 首次安装需要，用于拉取 `rea-agents` |
| REA 分析引擎 | 可选。Hopper / Ghidra / IDA / JADX 等不随本预设安装；静态 JavaScript / Electron 分析不需要引擎 |

注意：桌面版 Electron 内置的 Node 是 24.21.0，**不满足**。但那是 DSH 主进程用的，REA MCP 是 `dsh-mcp-client` 另起的子进程，走 PATH 上的 `node`，所以只要系统 Node 达标即可。

## 安装

在 DSH 的 **插件** 页点「添加插件」，输入包名：

```text
dsh-preset-rea
```

（等价于 `plugin_manager(action: "install_bundle", target: "dsh-preset-rea")`。）

装完重启 DSH，在**新会话**的预设下拉里选「REA 逆向」。

## 更新

从 npm 安装的插件可以在 DSH 的**插件**页直接更新：DSH 会检查 npm registry 上的新版本，
在插件卡片上显示「可更新」，点「更新到 x.y.z」即可（`plugin_manager` 的
`list_bundles` 里该插件会带 `update: "registry"`）。

也可以让 Agent 调用 `plugin_manager`：

```text
plugin_manager(action: "list_bundles")                         # 看 update 字段
plugin_manager(action: "install_bundle", target: "dsh-preset-rea@latest")
```

（从 npm 安装后也能用 `npm view dsh-preset-rea version` 查看最新版。）

> 注意：DSH 的自动更新通道只认 **npm registry 安装**的插件。从 GitHub
> （`github:ao882866-ux/dsh-preset-rea`）或本地 `link:` 安装的插件不会显示「检查更新」，
> 需要先卸载再用包名安装，或者重新执行 `install_bundle github:...` 手动拉更新。

卸载：

```text
plugin_manager(action: "remove_bundle", target: "dsh-preset-rea")
```

## 它挂载了什么

预设内与 REA 相关的只有两条行，其余行与内置 `standard` 预设逐一对应（shell / 文件 / job / plan / compaction / subagent / workflow / web / office），所以选了它不会丢掉日常编码能力。

| 行 | 作用 |
|---|---|
| `skill-filesystem` | 在 standard 的随包 skill 目录之外，再加一条 `rea-agents/skills`，于是会话里多出 `reverse-engineer-anything` 这个 skill |
| `mcp-rea` | 以 stdio 启动 `rea-agents mcp`，工具以 `mcp__rea__<name>` 注册 |

`rea-agents` 是 `package.json` 里的普通依赖（`7.2.0`），安装 bundle 时由包管理器装好。运行时解析顺序：

1. 从 profile 解析 `rea-agents/package.json`（GitHub 安装的情形）
2. 退回 bundle 内的 `vendor/node_modules/rea-agents`（本地 `link:` 开发安装，没有依赖解析）

skill 目录取自 `rea-agents` 包本身，所以 skill 描述的工具清单永远和实际 MCP 服务器同版本。

## 是不是全量 REA

是。hot-cold 只是**延迟广播**，不是裁剪：初始 5 个工具，其余 283 个由 `discover_tools`
按需装载。实测把所有分页拉完，`tools/list` 最终给出 **289 个工具**（288 个 REA 工具 +
`discover_tools` 自身），覆盖上游全部 family：`native` / `direct` / `enhanced` /
`application` / `artifact` / `adb` / `session` / `browser` / `frida` / `managed` / `android` /
`electron` / `jeb` / `uefi` / `flutter` / `apktool` / `pcap` / `javascript-runtime` / `firmware`。

- 没有设 `REA_MCP_TOOL_FAMILIES`，所以没有任何 family 被排除；
- 没有设 `REA_MCP_OUTPUT_SCHEMA_PROFILE`，输出 schema 走默认（不广播，服务端照常校验完整结果）；
- 服务器还声明了 6 条 MCP prompt 模板，DSH 的 `dsh-mcp-client` 不支持 prompt 模板，这部分用不了
  （不影响工具能力）。

如果确实只想暴露一部分方向，加 `REA_MCP_TOOL_FAMILIES` 即可（如 `session,application`）。

## 为什么用 hot-cold 目录

REA 7.2.0 共 288 个工具，`full` 档一次广播的 `tools/list` 约 400 KB —— 每次请求都进上下文。本预设设了两个环境变量：

| 变量 | 值 | 效果 |
|---|---|---|
| `REA_MCP_TOOL_CATALOG_PROFILE` | `hot-cold` | 初始只广播 `open_binary` / `binary_session` / `close_binary` / `get_evidence_bundle` / `discover_tools`（5 个，约 8.4 KB） |
| `REA_MCP_INPUT_SCHEMA_PROFILE` | `compact` | 输入 schema 走紧凑档（7.x 只接受 `compact`，`full` 已移除） |

其余工具由 `mcp__rea__discover_tools` 按 `query`（任务关键词）或 `names`（精确工具名）装载，装载后服务端发 `tools/list_changed`，`dsh-mcp-client` 会重新 sync 工具表，不需要重连。

想换回「一次全给」，把 `cordis.patch.yml` 里 `mcp-rea` 的 `REA_MCP_TOOL_CATALOG_PROFILE` 改成 `full`（代价是每次请求约 400 KB 的 schema）。

## 开发

```powershell
# 校验补丁结构、与 standard 预设的能力对齐、Node 版本与路径解析
node _verify.mjs

# 冒烟测试：用系统 node 起 REA MCP，握手 + tools/list
node _smoke-system.mjs
```

`vendor/` 与 `node_modules/` 已在 `.gitignore` 里：发布产物由 `package.json` 的 `dependencies` 提供 `rea-agents`，仓库本身不含它。本地 `link:` 安装没有依赖解析，才靠 `vendor/` 兜底。

## 版本适配记录

| 插件版本 | DSH | rea-agents | 关键变更 |
|---|---|---|---|
| 1.3.0 | 0.3.0-rc.4 | 7.2.0 | 发布到 npm，支持在 DSH 插件页内更新；REA 288 工具 |
| 1.2.0 | 0.3.0-rc.1 | 7.1.0 | `tool-office` → `tool-document`（工具改名 `document_*`）；新增 `tool-cordis`；`tool-fs` 去掉 `applyPatch`（新版默认跟随 `edit`）；声明 `engines.dsh` |
| 1.1.0 | 0.2.2-rc.5 | 7.0.0 | 274 工具 |
| 1.0.0 | 0.2.2-rc.5 | 6.10.1 | 首个版本 |

## 许可

本预设的编排代码（`cordis.patch.yml`、脚本）为 MIT。

REA 本身是 [morluto/rea](https://github.com/morluto/rea) 的 MIT 项目，通过 npm 依赖 `rea-agents` 使用，本仓库不重分发其代码或二进制。
