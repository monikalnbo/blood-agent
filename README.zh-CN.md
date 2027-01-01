# blood-agent

[English](README.md) | 简体中文

Blood 的 agent 应用层积木：agent 循环、工具注册表、记忆、RAG 检索、DAG 工作流，一个包按模块导出。

这是次要包：Blood 是 AI agent 写代码用的语言，本包服务于「写出来的代码本身是个 agent」的场景。

Blood 是一门 AI agent 写代码用的语言，绝大部分 Blood 代码由 AI 生成、基本无人审核。本包为此而设计：命名可预测、签名简单、错误结构化可机读、示例可直接复制、行为确定、无隐藏全局状态、内联测试即规格（`blood test` 验证每个模块）。故意做成一个大包——agent 不在乎包多大，只在乎需要的功能能不能用。

**最低 Blood 版本：0.0.21。** 在 Blood 0.0.21、0.0.22、0.0.23、0.0.24、0.0.25、0.0.26、0.0.27、0.0.28 与 0.0.29（pre-alpha，CI 矩阵：最新版+上一版）上实测。除 `std` 外零依赖。

## Blood 版本对照表

像 Minecraft 的 mod 一样，每个 Blood 版本对应一个适配包版本。
按你的 Blood 工具链版本选对应的包：

| Blood 版本 | 包版本 | 状态 |
|---|---|---|
| 0.0.21 | [v0.1.0-blood0.0.21](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.21) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-agent/actions)） |
| 0.0.22 | [v0.1.0-blood0.0.22](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.22) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-agent/actions)） |
| 0.0.23 | [v0.1.0-blood0.0.23](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.23) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.24 | [v0.1.0-blood0.0.24](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.24) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.25 | [v0.1.0-blood0.0.25](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.25) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.26 | [v0.1.0-blood0.0.26](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.26) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.27 | [v0.1.0-blood0.0.27](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.27) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.28 | [v0.1.0-blood0.0.28](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.28) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |
| 0.0.29 | [v0.1.0-blood0.0.29](https://github.com/monikalnbo/blood-agent/releases/tag/v0.1.0-blood0.0.29) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-agent/actions)) |

## 快速验证与宿主边界

| 项目 | 说明 |
|---|---|
| **核心入口（Entry point）** | [`agent.blood`](https://github.com/monikalnbo/blood-agent/blob/main/agent.blood)（其余模块：[`tools.blood`](https://github.com/monikalnbo/blood-agent/blob/main/tools.blood)、[`memory.blood`](https://github.com/monikalnbo/blood-agent/blob/main/memory.blood)、[`rag.blood`](https://github.com/monikalnbo/blood-agent/blob/main/rag.blood)、[`workflow.blood`](https://github.com/monikalnbo/blood-agent/blob/main/workflow.blood)） |
| **已测编译器版本** | Blood `0.0.21`、`0.0.22`、`0.0.23`、`0.0.24`、`0.0.25`、`0.0.26`、`0.0.27`、`0.0.28`、`0.0.29`（CI 矩阵 + 每日 `latest` canary） |
| **一条命令验证** | `blood check && blood test` |
| **负例测试（Negative fixtures）** | 步数超限/重试耗尽停止（`agent.blood`）、重复节点/成环/未知依赖 DAG 报错（`workflow.blood`）、缺失或非法工具参数拦截（`tools.blood`） |

**Blood 与宿主边界：**
- **Blood 侧负责：** 纯状态机与逻辑骨架——步数/停止/重试记账、工具参数结构校验、保留 system 消息的历史截断、暴力余弦检索、顺序拓扑 DAG 执行。
- **宿主侧必须负责：** 真实 LLM / embedding 接口调用、真实时钟与退避等待、工具副作用沙箱与权限授权、重试幂等性/防重放、状态持久化以及 token/预算上限锁定。（注：`memory.summarize` 为占位钩子，`rag.demo_embedding` 仅做 ASCII 词袋哈希，并非语义向量。）


## 安装

```sh
blood pkg add github:monikalnbo/blood-agent@v0.1.0
# 或用 blood-pip 本地 vendored 安装：
blood-pip install blood_agent --target my-app
```

## 模块

| 模块 | 文件 | API 规模 |
|---|---|---|
| `blood_agent.agent` | `agent.blood` | 38 个公开项 |
| `blood_agent.tools` | `tools.blood` | 38 个公开项 |
| `blood_agent.memory` | `memory.blood` | 39 个公开项 |
| `blood_agent.rag` | `rag.blood` | 19 个公开项 |
| `blood_agent.workflow` | `workflow.blood` | 22 个公开项 |

用限定名调用，如 `blood_agent.<模块>.函数(...)`。Blood 没有 import。

## 示例

```blood
// 注册工具后逐步驱动循环；完整模拟轨迹（工具调用 -> 结果 -> 最终答案）见 agent.blood 的测试。
```

更多可复制示例在每个模块的内联测试里。

## 测试

```sh
blood test   # 运行每个模块的内联测试
```

CI（`.github/workflows/ci.yml`）在 push 和 PR 时跑同样的测试。

## 贡献

PR 合并前会审查。PR 必须：通过 `blood test`（CI 显示状态）、说明改了什么为什么改、新行为带内联测试。欢迎 AI 协助——在 PR 描述里声明即可。

### 前期启动激励

作为前期启动计划的一部分，面向早期贡献者：**三个 PR = 0.5 USD**。
在五个 Blood 生态包（blood-kit、blood-graphics、blood-net、
blood-agent、blood-pip）累计提交满 3 个 PR，只有通过 CI 且被合并
的才计入，凑数/刷量 PR 不计。奖励在项目一周年时由维护者 lnbo
统一发放。达标后发邮件到 3874471438@qq.com 领取、私下确认发放
渠道——请不要在 PR 或 issue 里公开支付信息。

## 限制与兼容性

- Blood 是 pre-alpha（已测 0.0.21 / 0.0.22 / 0.0.23 / 0.0.24 / 0.0.25 / 0.0.26 / 0.0.27 / 0.0.28 / 0.0.29）：1.0 前不保证兼容，每个 Blood 版本可能需要调整。只用核心语言 + `std` 服务，保证可移植。
- Blood 官方已有 `pkg/*` 包和丰富的 `std`。本包是轻量、可读、agent 友好的替代集，不是官方包的替代品，README 里也如实写明。
- 各模块的具体限制写在对应 `.blood` 文件顶部。

## 许可证

APACHENC-1.0（Apache License 2.0 + NO CLAUDE 排除条款）——**source-available（源码可见）**，不是 OSI 开源。见 [LICENSE](LICENSE)。
