# Agent Mesh

**轻量级多 Agent 协作协议。**

当前版本：**0.3.0**。详见 [`CHANGELOG.md`](CHANGELOG.md)。

> 当你在同一个项目里用 OpenClaw + Codex + Claude Code，每个 Agent 都是孤岛。Agent Mesh 是桥梁。

## 解决什么问题

你有多个 AI Agent 在同一个代码库里工作：
- **OpenClaw** 负责编排和记忆管理
- **Hermes** 负责实现功能、修 Bug 和处理 PR
- **Claude Code** 做代码审查和重构
- **Cursor** 在编辑器里

每个 Agent 有独立的上下文窗口，互相看不到对方的进度。你花在 Agent 之间复制上下文的时间，比真正写代码还多。

### 起源

这个项目诞生于真实痛点：我们的工作区跑着两个独立的 Agent 系统——**OpenClaw** 和 **Hermes**，都在同一台 WSL 机器上，各自有自己的 Gateway、会话管理和记忆系统，但共享同一个工作区，在同一个 PR 上协作。

Hermes 负责上游 PR 实现，OpenClaw 负责编排和记忆管理。每次 Hermes 完成一段工作，会写一份 22KB 的交接文档。OpenClaw 要解析这份文档，用 `gh pr view` 交叉验证，然后手动拼出当前状态。每次用户问"进展怎样？"，OpenClaw 都要重复这套流程。

Agent Mesh 用一条 `mesh status` 取代了这一切。

## 怎么解决

Agent Mesh 是一个**基于文件的共享状态层**。任何能读写文件的 Agent 都能参与，不需要服务器、API 或依赖。

```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ OpenClaw │  │  Codex   │  │  Claude  │  │  Cursor  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │             │
     └─────────────┴─────────────┴─────────────┘
                         │
                  ┌──────┴──────┐
                  │  .mesh/     │  ← 共享状态，存在你的 repo 里
                  └─────────────┘
```

## 快速开始

```bash
# 1. 在你的项目里初始化
mesh init

# 2. 先读首次安装 runbook，完成 Agent 侧接入：
#    docs/runbooks/agent-first-install.md

# 3. 在任意 Agent 的 prompt 里加上：
#    "开始前，读 .mesh/pulse/*.json 和 .mesh/tasks/active/*.json。
#     完成工作后，更新你的 pulse 和 task history。"

# 4. 就这样，Agent 之间现在能共享状态了
```

**重要：** Agent Mesh core 只提供共享状态层；每个 Agent 仍然需要把 Mesh 接入自己的启动 prompt、heartbeat/watchdog、任务生命周期和告警投递。首次接入必读：[`docs/runbooks/agent-first-install.md`](docs/runbooks/agent-first-install.md)。

## 跨终端 / 跨设备 Mesh（实验性）

Agent Mesh 可以在 WSL、macOS 终端、OpenClaw、Hermes、Claude Code、Codex 等任何能读写文件的 Agent 之间共享。

**实验状态：** 跨设备 state sync 是 v0.3 的 opt-in 实验功能，还不是稳定 core 的保证能力。每台参与设备都必须安装独立的 `mesh` CLI 并确保在 `PATH` 里；`openclaw mesh` 不是可用 fallback；只复制出一个 `.mesh/` 目录、但没有正常的 `shared/`、`tasks/`、`pulse/` 结构，也不算完成接入。如果 client 上 `command -v mesh` 失败，就把该设备视为 **未接入 Mesh**，不要保留默认会调用 `mesh status` 或 `mesh pulse` 的启动规则。

如果迁移后的 client 已经有 Mesh 规则、但没有 `mesh` CLI，先暂停依赖 Mesh 的规则，再按 [`docs/runbooks/agent-first-install.md#11-repair-pattern-migrated-client-has-mesh-rules-but-no-mesh-cli`](docs/runbooks/agent-first-install.md#11-repair-pattern-migrated-client-has-mesh-rules-but-no-mesh-cli) 的修复清单处理。

同一台机器或同一个挂载工作区里的多个终端，直接让所有 runtime 指向同一个 root：

```bash
export MESH_ROOT=/path/to/shared/mesh-root
mesh root
mesh status
```

WSL ↔ Mac 或其他跨设备场景，用一个**私有 Git 状态仓库**做显式后端。这样仍然保持 file API 是真值源，不需要常驻 server/daemon：

```bash
# 第一台机器，例如 WSL
mkdir -p ~/agent-mesh-state
cd ~/agent-mesh-state
mesh init
mesh state configure --remote git@github.com:<you>/<private-mesh-state>.git
mesh state push --message "initial mesh state"

# 第二台机器，例如 Mac
mesh state clone --remote git@github.com:<you>/<private-mesh-state>.git --target ~/agent-mesh-state
export MESH_ROOT=~/agent-mesh-state
mesh state sync
```

如果想完全走自己的 tailnet，先选**一台 canonical Tailscale SSH host**（通常是跑主 agents 的常在线机器），其他设备都 join 它：

```bash
# canonical host，例如 WSL：
mesh state tailscale host-init \
  --repo-path ~/agent-mesh-state.git \
  --state-root ~/agent-mesh-state \
  --seed-from /path/to/current/project \
  --host desktop-564viur-1.tail715c1b.ts.net \
  --user nikolafc

# client 设备，例如 Mac：
mesh state tailscale join \
  --host desktop-564viur-1.tail715c1b.ts.net \
  --user nikolafc \
  --repo-path /home/nikolafc/agent-mesh-state.git \
  --target ~/agent-mesh-state
export MESH_ROOT=~/agent-mesh-state
```

`host-init` 会创建/复用本机 bare repo 和工作 state root；`join` 会拒绝覆盖非空 target，避免把 Mac 上误建的本地 host state 丢掉。

推荐 Agent 工作循环：

```bash
mesh state sync                       # 开工前：拉取/rebase 远端状态
mesh pulse update --agent mac-agent --status working --summary "started"
# ...work...
mesh state sync --message "mac-agent pulse/task update"  # 里程碑后同步
```

实验性安全说明：
- 使用专用私有状态仓库；不要把普通代码仓库直接当 state backend，除非你明确传 `--allow-project-repo`。
- 状态同步是显式命令，不是隐藏自动同步；如果 Git 报 rebase conflict，就按普通 Git 冲突处理。
- Mesh 写操作在 POSIX 平台使用 `.mesh/.lock` 和原子替换文件，多终端同时写更安全。
- 迁移后必须按目标 OS 复查。Host-local 启动文件可能残留 `/home/...` 或 `/Users/...` 这类绝对路径；启用依赖 Mesh 的规则前，必须在目标机器上重新生成或人工确认。

## 主 host 批准的人格 / skill 迁移

Agent Mesh 可以打包一个由主 host 批准的 migration capsule，用于迁移 OpenClaw 风格的人格、规则和 skill 文件。这不是盲目同步整个 workspace。

```bash
# canonical host 上：先审计划
mesh migrate plan --preset openclaw-persona --root /path/to/openclaw-workspace --include-skills

# 导出 host-approved capsule
mesh migrate export \
  --preset openclaw-persona \
  --root /path/to/openclaw-workspace \
  --include-memory \
  --include-skills \
  --approved-by wsl-host \
  --output /tmp/openclaw-persona.tar.gz

# client 上：先 inspect，再 dry-run，最后 write
mesh migrate inspect /tmp/openclaw-persona.tar.gz
mesh migrate apply /tmp/openclaw-persona.tar.gz --target-root ~/openclaw-workspace
mesh migrate apply /tmp/openclaw-persona.tar.gz --target-root ~/openclaw-workspace --write
```

`openclaw-persona` preset 会包含 `AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`USER.md`、`MEMORY.md` 等核心启动/人格文件；可通过 `--include-memory` 包含稳定 `memory/` 内容；也可通过 `--include-skills` 包含 `skills/` + `agents/` 内容。默认排除 secrets、credentials、device pairing state、`.env`、logs、runtime state、raw session/dream archives、常见 key/cert 文件，以及 `TOOLS.md` 这类 host-local 文件。`apply` 默认只 dry-run，只有传 `--write` 才写入，并会把被覆盖文件备份到 `.mesh/migrate/backups/`。

## 实验性 Mesh MCP 接口

Agent Mesh 现在有一个可选的实验性 MCP 接口，用于可控地读取跨 agent 上下文。它不属于 core 文件协议，Agent Mesh 仍然不强制依赖常驻服务。

当前范围刻意收窄：共享 transcript/context 工具只支持 **OpenClaw ↔ Hermes**（`openclaw` 和 `hermes`）。其他 agent 仍可使用 Agent Mesh core 文件协议，但这个实验性 MCP 共享面暂时会拒绝非 OpenClaw/Hermes 的 transcript session。

典型流程是：注册 OpenClaw 或 Hermes transcript session，跨 agent 读取前申请批准，然后生成 bounded context pack 用于修 bug 或交接：

```bash
mesh mcp session register --agent hermes --session-id bug-123 --transcript /path/to/hermes.log
mesh mcp access request --requesting-agent openclaw --target-session hermes:bug-123 --reason "handoff"
mesh mcp access decide --id <request-id> --decision allow-once --by satoshi
mesh mcp transcript read --requesting-agent openclaw --target-session hermes:bug-123 --mode full
mesh mcp context pack --requesting-agent openclaw --target-session hermes:bug-123 --token-budget 4000
mesh mcp serve
```

批准闸门支持 `allow-once`、限定范围的 `allow-session` 和 `deny`。完整 transcript 读取默认 local-first，并写入 `.mesh/mcp/audit.jsonl`；`read` 不等于自动注入 prompt。施工文档见 [`docs/mesh-mcp-experimental-construction.md`](docs/mesh-mcp-experimental-construction.md)。

## 远程 QMD 检索

client 设备可以直接查询 canonical host 的本地 QMD index，不复制向量库，也不开放公网服务：

```bash
mesh qmd remote-search "Agent Mesh migration capsule" \
  --host desktop-564viur-1.tail715c1b.ts.net \
  --user nikolafc \
  --workspace /home/nikolafc/.openclaw/workspace \
  --json -n 5
```

这只是通过 SSH/Tailscale 只读调用 host 侧 `scripts/qmd_search_fallback.py`。非交互 SSH shell 经常缺少用户工具目录，所以 `remote-search` 默认会给远端 PATH 补 `$HOME/.bun/bin:$HOME/.local/bin:/opt/homebrew/bin`；需要时可用 `--remote-path` 或 `QMD_REMOTE_PATH` 覆盖。client 也可以用环境变量 `QMD_REMOTE_HOST`、`QMD_REMOTE_USER`、`QMD_REMOTE_WORKSPACE`，以及可选的 `QMD_REMOTE_CACHE`。

## 共享什么

### 📡 Pulse — 实时心跳

每个 Agent 有一个 pulse 文件（`.mesh/pulse/{agent}.json`），显示它当前在做什么。

```bash
mesh pulse read --all          # 查看所有 Agent
mesh pulse update --agent codex --status working --task pr-77540
```

### 📋 Tasks — 工作项

追踪 PR、功能、Bug，带完整历史。每个 task 有一个 owner，其他 Agent 可以观察。

```bash
mesh task list                          # 所有活跃 task
mesh task create --id pr-77540 --title "cache lookups" --type upstream-pr --assign hermes
mesh task update --id pr-77540 --verdict ADOPT
mesh task history --id pr-77540 --action validated --summary "生产环境验证通过"
```

### 📚 Shared Knowledge — 持久上下文

项目级别的 operational memory/status 存在 `.mesh/shared/`：薄上下文、决策和当前阻塞项。

动态 runtime/routing 真相放在 `.mesh/shared/status/`；可复用操作流程放在 `.mesh/shared/sop/` 或 docs/guides；已解决/已废弃的证据放在 `.mesh/shared/historical/`。不要把这些内容塞进 `context.md`、`decisions.md` 或 `blockers.md`。Agent Mesh 可以指向宿主侧 skills，但它本身不是 skill 系统。

```bash
mesh shared read context.md
mesh shared append decisions.md --content "## [2026-05-05] Cache TTL = 1s，用于 RPC 调用"
mesh shared update context.md --content "# 新的项目上下文"
```

## 安装

```bash
# 从源码安装
git clone https://github.com/NikolaFC/agent-mesh.git
cd agent-mesh
chmod +x cli/mesh
ln -s $(pwd)/cli/mesh /usr/local/bin/mesh
mesh --version

# 或者直接复制 CLI 脚本
cp cli/mesh /usr/local/bin/mesh
```

### 依赖

- Python 3.8+（仅标准库）
- [GitHub CLI](https://cli.github.com)（`gh`）— 仅 `mesh sync` 需要

### 环境变量

如果工作目录不是项目根目录：
```bash
export MESH_ROOT=/path/to/project/root
```

### 验证

项目提供可选 npm scripts，作为 Python-only 工具链的薄封装：

```bash
npm run bootstrap
npm run verify
npm run smoke
npm run hygiene
npm run sync:drift
```

CI 跑同一组核心检查：`python3 scripts/verify_suite.py`、`python3 scripts/hygiene_scan.py`、`python3 scripts/sync_drift_check.py`。

## CLI 参考

| 命令 | 说明 |
|------|------|
| `mesh --version` | 输出 Agent Mesh 版本号 |
| `mesh init` | 初始化 `.mesh/` 目录 |
| `mesh status` | 查看所有 Agent + 活跃 task 概览 |
| `mesh root [--json]` | 查看当前检测到的 mesh root、来源和 symlink 解析 |
| `mesh export [-o file]` | 导出 markdown 状态报告 |
| `mesh pulse read [--all]` | 读取 Agent pulse |
| `mesh pulse update` | 更新你的 Agent pulse |
| `mesh pulse touch` | 只刷新 pulse 时间，不改变任务/状态 |
| `mesh pulse check [--strict --json]` | 查找超时 Agent（30 分钟无更新） |
| `mesh pulse clean` | 清理过期的 done/idle pulse |
| `mesh task create` | 创建新 task |
| `mesh task update` | 更新 task 状态/verdict/进度 |
| `mesh task assign` | 重新分配 task |
| `mesh task search` | 按关键词搜索 task |
| `mesh task history` | 追加 task 事件日志 |
| `mesh task list` | 列出 task（支持过滤） |
| `mesh task archive` | 归档 task |
| `mesh shared read` | 读取共享知识文件 |
| `mesh shared append` | 追加到共享文件（仅追加） |
| `mesh shared update` | 替换共享文件内容 |
| `mesh validate [--json]` | 校验 schema + advisory boundary warnings |
| `mesh doctor [--fix-safe]` | 安全修复状态卫生 + advisory boundary warnings |
| `mesh sync [--repo]` | 从 GitHub 同步 PR 状态 |
| `mesh state configure` | 实验性：配置跨设备 mesh state 的私有 Git 后端 |
| `mesh state clone` | 实验性：克隆共享 mesh state root，并输出 `MESH_ROOT` 设置方式 |
| `mesh state tailscale host-init|join|url|configure|clone` | 实验性：使用 Tailscale SSH 主机作为私有 Git state backend |
| `mesh state pull` | 拉取/rebase 远端 mesh state |
| `mesh state push` | 提交并推送本地 mesh state |
| `mesh state sync` | 提交本地状态、拉取/rebase、重建索引并推送 |
| `mesh migrate plan|export|inspect|apply` | 创建并应用 host-approved 人格/记忆/skill migration capsule |
| `mesh qmd remote-search` | 通过 SSH/Tailscale 查询 canonical host 的 QMD index |
| `mesh evolution log` | 记录身份/偏好/SOP 变更 |
| `mesh evolution read` | 读取 agent 进化日志 |
| `mesh evolution sync` | 查看其他 agent 的最近变更 |

## Agent 集成

接入任何 Agent runtime 前，先读首次安装 runbook：[`docs/runbooks/agent-first-install.md`](docs/runbooks/agent-first-install.md)。它专门区分 Agent Mesh 内部能力与 Agent/宿主侧操作，例如 prompt 注入、pulse 更新、watchdog、scheduler 投递。

### OpenClaw

```bash
# 在 cron 或 heartbeat 中：
mesh pulse read --all > /tmp/mesh-status.md
# 注入上下文或通知用户
```

### Codex / Claude Code

在 Agent prompt 中加入：
```
编辑代码前：
1. 运行 `mesh status` 查看其他 Agent 在做什么
2. 运行 `mesh task list` 检查相关 task
3. 完成工作后：`mesh task history --id <id> --action committed --summary "..."`
```

### GitHub Actions

```yaml
- name: PR 合并后更新 mesh
  run: |
    mesh task update --id pr-${{ github.event.number }} --status merged
    mesh task archive --id pr-${{ github.event.number }}
```

## Git Hooks

自动在每次提交后更新 pulse：

```bash
# 一次性设置
cp hooks/post-commit .git/hooks/post-commit
chmod +x .git/hooks/post-commit

# 或用 symlink 自动更新
git config core.hooksPath hooks
```

设置你的 Agent 名称：
```bash
export MESH_AGENT=hermes  # 或 codex, claude-code 等
```

## GitHub Actions 模板

PR 事件自动同步 mesh task：

```bash
cp .github/workflows/mesh-sync.yml <your-repo>/.github/workflows/
```

详见 [`.github/workflows/mesh-sync.yml`](.github/workflows/mesh-sync.yml)。

## 测试

```bash
python3 tests/test_cli.py
pytest -q tests/test_cli.py
```

测试覆盖：init、pulse CRUD/touch、task 生命周期、assign、search、shared 文件、validate/json、export、pulse clean/check、MESH_ROOT 环境变量、schema 校验、doctor 安全修复。

## 为什么用文件？

| 方案 | 优点 | 缺点 |
|------|------|------|
| **文件（当前选择）** | 零依赖、git 原生、到处能用 | 基于约定 |
| SQLite | 查询友好 | 锁问题、不是所有环境都有 |
| HTTP API | 标准 | 需要服务器、不是所有 Agent 都有网络 |

文件胜出的原因：
- 每个 coding Agent 都能读写文件
- Git 免费提供版本历史
- `git log .mesh/` = 完整协作时间线
- 零运维成本

## Schema

完整的 JSON Schema 定义在 `schema/` 目录：
- [`pulse-v1.json`](schema/pulse-v1.json) — Agent 心跳 schema
- [`task-v1.json`](schema/task-v1.json) — Task 追踪 schema

协议规范：[`PROTOCOL.md`](PROTOCOL.md)

## 实际案例

这个项目诞生于真实需求：我们的工作区跑着两个独立的 Agent 系统——[OpenClaw](https://github.com/openclaw/openclaw) 作为主编排器，**Hermes** 作为独立 Agent 负责 PR 实现。各自运行自己的 Gateway，共享同一个工作区和记忆。

在 Agent Mesh 之前，Hermes 每次完成工作都要写 22KB 的交接文档，OpenClaw 每次被问到进度都要重新解析。现在：

```
Hermes: "我刚 force-push 了 #77540"  →  更新 .mesh/pulse/hermes.json
OpenClaw: 读 pulse  →  知道 Hermes 在等 CI
Claude Code: 读 pulse  →  知道不要碰 #77540 区域
用户: mesh status  →  一眼看到全部
```

### 关于 Hermes

Hermes 是一个独立的 Agent 框架，运行自己的 Gateway、会话管理和技能系统。它与 OpenClaw 共享工作区，通过 Agent Mesh 协调——各自写自己的 pulse 文件，共同读取共享的 `.mesh/` 目录。这种对等模式意味着任一 Agent 都能独立运作，Agent Mesh 提供共享的感知层。

完整的 [OpenClaw + Hermes 工作流示例](examples/openclaw-hermes/README.md)。

## 进化日志：共享身份与互相学习

除了任务协调，Agent Mesh 还支持**进化日志**——一个轻量 learning inbox / signal channel，用来分享 agent 自身规则或运行模型发生了什么变化。

当 agent 修改核心文件（AGENTS.md、USER.md、SOUL.md、SOP）时，把变更记录到 `.mesh/shared/evolution/{agent}.md`。其他 agent 可以主动查阅，选择性吸收有用的发现。

Evolution logs **不是 canonical memory，也不是 executable skill**。把它们当作待审信号：已验证事实再提升到 memory/status，厚 reusable context 放到 reference，具备 trigger/goal/steps/guardrails 的 repeatable procedure 才进入 skill candidate 或宿主 skills。

```bash
# 记录一次变更
mesh evolution log --agent hermes --file AGENTS.md --category sop --summary "新增 mesh 工作流技能"

# 读取其他 agent 的进化记录
mesh evolution read --agent hermes

# 查看所有 agent 最近的变更
mesh evolution sync --my-agent openclaw --since-hours 48
```

这不是每次 mesh 交互都要读的内容——它是一个被动日志，agent 在想要学习时主动查阅。

## 参与贡献

1. Fork
2. 创建 feature 分支
3. 在 `.mesh/pulse/` 里加上自己（吃自己的狗粮）
4. 跑测试：`python3 tests/test_cli.py`
5. 提交 PR

## 协议

MITNC-1.0，详见 [LICENSE](LICENSE)。
