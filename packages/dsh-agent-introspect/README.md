# @local/dsh-agent-introspect

> DSH 插件：会话自省工具 `self_spec` —— 让任何一个（子）会话读到**自己**的运行配置：模型、权限、沙箱、工作目录、token 用量。
>
> A DSH plugin that adds one tool, `self_spec`: any session can read back its own runtime configuration (model, permissions, sandbox, cwd, token usage) — honestly, including what is *not* readable.

## 它解决什么问题

被派发的子会话经常想知道「我现在到底是什么配置在跑」：用的哪个模型、权限preset是什么、上下文花了多少。但 DSH 宿主在会话启动时**一次性** resolve 运行配置，运行中既没有读取工具，也**没有修改通道**——模型、权限、温度都无法在会话活着的时候改（这是宿主的物理约束，不是本插件的限制）。

本插件提供**可观测**的一半：`self_spec` 从宿主会话投影缓存（projcache）读出当前配置；读不到的字段显式标注 `unavailable` 与原因，不猜。可控性的唯一出路（cancel + 带新 assignee 重派，例如配合 `dsh-tree-engine` 的 `tree_dispatch`）也写在工具返回的 notes 里。

## 工具：`self_spec`

无参数调用即可；可选 `{ debug: true }` 追加 workingDirectory 服务的探针信息。返回：

| 字段 | 内容 |
|---|---|
| `model` | `provider/model`（来自 projcache `modelSelection.lastUsed`） |
| `model_selection_policy` | 本会话允许的子会话模型选择策略清单 |
| `permissions` | `preset` / `sandbox` / `approval` |
| `sandbox_mode` | 沙箱模式 |
| `cwd` | 工作目录。解析优先级：宿主 `workingDirectory` 服务 → `exec.cwd` → 活会话 → projcache identity（子会话 cwd 与父工作区不同时报真实值，`cwd_source` 标注来源） |
| `token_usage` | token 用量投影 |
| `notes` | 恒定说明：`effort`（只存在于 LLM 请求头，无持久通道）与 `temperature`（宿主链路无此配置点）**不可读**；运行中改配置**不可能**，唯一路径是 cancel + 重派 |

数据源为 `~/.dsh/storages/session_projcache/sessions/<id>.json`（含旧布局候选路径）；projcache 尚未落盘时降级返回会话身份与说明，不报错。

## 安装与启用

本包是 DSH bundle：`package.json` 声明 `dsh.bundle.patch → ./cordis.patch.yml`，装载时向 profile 插入一行（`id: agent-introspect`，`name: '@local/dsh-agent-introspect'`）。零 npm 依赖，仅需 DSH 桌面版（Cordis 宿主）。

**方式 A —— 从 GitHub 源码安装（市场/CLI）**：安装目标指向仓库与本子目录：

```text
github:orphiczhou/dsh-tree-harness#path:/packages/dsh-agent-introspect
```

**方式 B —— 本地 monorepo `link:`（开发态）**：在 profile 的 `package.json` 中把本包追加进 `dsh.profile.bundles` 并加 `link:` 依赖，然后用 DSH 自带 runtime 的 pnpm 安装一次。完整步骤见仓库根 [docs/guides/install-guide.md](../../docs/guides/install-guide.md)。

新增/修改 bundle patch 后需重启 DSH，或对相应 bundle 条目做一次 disable→enable（宿主半按包名缓存）。

## 配置

无配置项。装上即注册 `self_spec`。

## 版本与测试

- 当前版本 0.1.0：单工具、无宿主改动、无 npm 依赖。
- 无独立单测；2026-10-05 真机 E2E 对齐（projcache 形状、rerout 竞态重读、lossless 输出通道），证据与踩坑记录见仓库根 `docs/` 与 `index.js` 头部注释。

## 许可

MIT（见 [LICENSE](LICENSE)）。与同仓库的 [`dsh-tree-engine`](../dsh-tree-engine/)（任务树执行引擎）、[`dsh-session-tree`](../dsh-session-tree/)（会话树 UI）配合使用效果最佳，但本包可独立安装。
