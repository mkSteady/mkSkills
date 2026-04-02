---
name: pi-cli
description: "Unified project analysis CLI. Builds dependency graphs, runs DAG-scheduled LLM batch tasks, generates CLAUDE.md documentation, scans code for security/quality audits, analyzes and fixes tests, and serves a Web Dashboard. Use when the user asks to analyze a project, build dependency graphs, generate docs, audit code, fix failing tests, or check stale modules. Triggers on: 'pi init', 'pi deps', 'pi test', 'pi doc', 'pi audit', '分析项目', '生成文档', '代码审计', '测试修复', 'CLAUDE.md', 'AUDIT.md'."
---

# pi-cli - 统一项目分析 CLI

统一的项目分析和维护工具，支持静态分析和 LLM 驱动的智能分析。

> **Note**: `pi-cli` 是 `project-index` 的 CLI 封装。如果两个 skill 都可用，优先使用 `pi-cli` 作为统一入口。

## 严禁操作 (CRITICAL)

> **2026-01-22 事故**: `git checkout HEAD -- tests/` 导致用户一整天的手动工作（100+ 文件）永久丢失。

**以下操作必须先询问用户确认：**

1. `git checkout HEAD --` / `git checkout -- <path>` — 永久丢弃未提交修改
2. `git reset --hard` — 永久丢弃所有未提交修改
3. `git clean -fd` — 永久删除未跟踪文件
4. `git stash drop` / `git stash clear` — 永久删除 stash
5. 任何批量删除文件操作

**批量任务进度保护**: 每完成一批任务后，必须提交或提醒用户提交。

## 核心能力

| 能力 | 说明 |
|------|------|
| **DAG 调度** | 依赖感知的并发执行，子目录先于父目录 |
| **LLM 批量** | codeagent-wrapper 集成，并发 + 重试 + checkpoint |
| **依赖图** | 文件级依赖分析、影响范围、stale 传播 |
| **测试分析** | 映射、优先级排序、受影响测试、LLM 修复 |
| **文档生成** | CLAUDE.md 生成（静态 + LLM 模式） |
| **代码审计** | AUDIT.md 生成、安全/质量问题检测 |
| **Dashboard** | Web UI (port 3008)，SSE 实时更新 |

## 快速开始

```bash
pi init                                    # 初始化配置
pi deps build                              # 构建依赖图
pi module analyze --llm --concurrency=20   # LLM 模块分析
pi test map && pi test fix --llm           # 测试分析和修复
pi ui --port=3008                          # 启动 Dashboard
```

## 命令

| 命令 | 子命令 | 说明 |
|------|--------|------|
| `init` | — | 初始化 .pi-config.json |
| `deps` | build, impact, propagate, query | 依赖图分析 |
| `test` | map, run, plan, fix, affected, prioritize, generate | 测试操作 |
| `doc` | generate, check, scan | 文档生成 |
| `audit` | scan, fix, status, archive | 代码审计 |
| `module` | analyze | LLM 模块分析 |
| `task` | list, start, cancel, types | 任务管理 |
| `stale` | notify, status | Stale 通知 |
| `update` | — | 增量更新 |
| `hook` | init, install, uninstall | Claude Code hooks |
| `ui` | — | Web Dashboard |

## 触发场景

1. **新项目入驻** — "帮我分析这个项目"、"generate docs"
2. **遗留项目理解** — "这个代码库怎么组织的"、"project structure"
3. **代码修改后** — 检测到核心模块变更，提醒更新文档
4. **测试维护** — "生成测试"、"修复测试"、"fix failing tests"
5. **审计需求** — "检查安全问题"、"code audit"、"security scan"

## 三层文档架构

```
project/CLAUDE.md           # Layer 1: 概览 + 模块索引
src/modules/auth/CLAUDE.md  # Layer 2: 模块详情 + 子模块索引
src/modules/auth/jwt/CLAUDE.md  # Layer 3: 实现细节
```

- **大目录** (≥5 文件或 ≥200 行) → 必须有独立 CLAUDE.md
- **小目录** + 父目录有 CLAUDE.md → 由父目录覆盖
- 批量生成时按目录深度从深到浅 (DAG)

## 依赖分析

```bash
pi deps build                              # 构建依赖图 → .dep-graph.json
pi deps query shared/index.js              # 查询单文件依赖
pi deps impact shared/utils/logger.js      # 影响分析
pi deps impact --staged                    # 分析 git 暂存区
pi deps propagate --tests                  # Stale 传播 + 测试列表
```

典型工作流: `deps build` → `deps impact --staged` → `deps propagate --tests` → `test affected --staged`

## 智能测试修复

```bash
pi test prioritize --from-file test-results.json  # 分析优先级
pi test fix --llm --concurrency=20                 # LLM 批量修复
pi test affected --staged                          # 受影响测试
```

修复策略: 先修 root cause (被依赖最多) → 并行修独立集 → 最后修叶子节点

## 工作流

### 新项目

`pi init` → `pi deps build` → `pi doc generate` → 开始开发

### 代码修改后

1. **检查文档**: `pi doc check <module-path> --stale-only`
2. **更新 CLAUDE.md** — 内容变化则修改，无变化则 `touch` 更新时间戳
3. **更新 AUDIT.md** — 新增问题补充，已修复则 `pi audit archive`
4. **验证**: `pi audit status <module-path>`

> 即使没有实质性改动，也必须 touch 文件更新时间戳，否则 stale 检测会持续报告过期。

## AI 交互指引

- 执行文档/测试任务前，先检查: `pi doc check --stale-only --json`
- 完成批量任务后，主动询问是否打开 Dashboard: `pi ui`

## 配置文件

See `.pi-config.json` (项目配置) and `.stale-config.json` (过期检测配置) in the project root.

## LLM 模式

```bash
KANBAN_URL=http://localhost:3007/api/v1 pi module analyze --llm  # 含 Kanban 集成
pi test fix --llm --concurrency=20                                # 安全约束: 只改测试
```

## 安全约束

LLM 任务自动注入安全前缀，禁止: 执行 git checkout/reset/clean、删除文件、修改实现代码（仅测试修复时）。

## 经验教训

参见 [LESSONS.md](./LESSONS.md)

## 参考

- `project-index` — 同功能的脚本集（pi-cli 是其 CLI 封装）
- `audit-fix` — 审计问题修复
- `kanban` — 任务管理
