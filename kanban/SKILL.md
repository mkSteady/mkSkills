---
name: kanban
description: "Local Kanban task management via Code Kanban API. Creates, lists, updates, and deletes projects, tasks, and worktrees with full CRUD operations. Keeps data private — never exposed to public GitHub. Use when the user asks to manage tasks, create/update a task board, track project progress, list todos, or work with worktree-based workflows. Triggers on: /kanban, 'task board', 'todo list', 'backlog', '看板', '待办事项', '任务列表', '任务管理'."
---

# kanban (本地任务管理)

Code Kanban API 的完整封装，支持项目管理、任务管理、Worktree 集成。

## 环境配置

```bash
export KANBAN_URL="http://127.0.0.1:3007"
```

> `${API}` = `${KANBAN_URL}/api/v1`

## AI 使用建议

**优先使用 CLI 而非直接调用 API**，CLI 封装了常用操作且输出更简洁：

```bash
# 推荐：CLI 方式
node ~/.claude/skills/kanban/kanban-cli.js list --status=todo

# 不推荐：直接 curl API（输出冗长，占用上下文）
curl -s "${API}/projects/{id}/tasks" | jq ...
```

## 命令速查

| 命令 | 说明 |
|------|------|
| `/kanban` | 显示当前项目状态 |
| `/kanban list` | 列出所有任务 (简略) |
| `/kanban list -v` | 列出所有任务 (展开详情) |
| `/kanban list --status=todo` | 只看待办 |
| `/kanban list --status=in_progress` | 只看进行中 |
| `/kanban list --status=done` | 只看已完成 |
| `/kanban list --priority=0` | 只看 P0 紧急任务 |
| `/kanban show <id>` | 查看任务详情 (支持短 ID) |
| `/kanban add <title>` | 创建新任务 |
| `/kanban add <title> --priority=0 --tags=t1,t2` | 创建带优先级和标签的任务 |
| `/kanban edit <id> --description=<text>` | 编辑任务描述 |
| `/kanban edit <id> --tags=t1,t2 --due=2025-01-20` | 编辑标签和截止日期 |
| `/kanban done <id>` | 标记任务完成 |
| `/kanban start <id>` | 开始任务 (in_progress) |
| `/kanban move <id> --status=todo` | 改回待办 |
| `/kanban move <id> --priority=0` | 改优先级 |
| `/kanban move <id> --worktree=<wt-id>` | 绑定 Worktree |
| `/kanban batch` | 批量并行执行 |
| `/kanban worktree <id>` | 为任务创建 worktree |
| `/kanban export` | 导出 AI 友好的任务上下文 |
| `/kanban export --json` | 导出 JSON 格式 |
| `/kanban delete <id>` | 删除任务 |
| `/kanban import tasks.json` | 批量导入 |

## CLI 直接调用

```bash
CLI="$HOME/.claude/skills/kanban/kanban-cli.js"

node "$CLI"                                    # 查看状态
node "$CLI" list --status=todo                 # 列出待办
node "$CLI" list --status=in_progress -v       # 进行中详情
node "$CLI" show WtS0Nofb                      # 查看详情 (短 ID)
node "$CLI" add "新任务" --priority=1           # 创建任务
node "$CLI" edit <id> --description="新描述"    # 编辑
node "$CLI" start <id>                         # 开始
node "$CLI" done <id>                          # 完成
node "$CLI" move <id> --status=todo --priority=0  # 移动
node "$CLI" move <id> --worktree=<wt-id>       # 绑定 Worktree
node "$CLI" move <id> --worktree=              # 解绑 (空字符串)
node "$CLI" delete <id>                        # 删除
node "$CLI" list --json                        # JSON 输出
```

## 常用工作流

### 创建 Epic + 子任务

```bash
EPIC_ID=$(curl -s -X POST "${API}/projects/${PROJECT_ID}/tasks/create" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "[Epic] 资源生命周期治理",
    "description": "## 目标\n统一实现 Disposable 模式",
    "status": "todo", "priority": 0,
    "tags": ["type/epic"], "dueDate": null, "worktreeId": null
  }' | jq -r '.item.id')

curl -X POST "${API}/projects/${PROJECT_ID}/tasks/create" \
  -H "Content-Type: application/json" \
  -d "{
    \"title\": \"StateEngine dispose\",
    \"description\": \"Depends on: [${EPIC_ID}]\",
    \"status\": \"todo\", \"priority\": 0,
    \"tags\": [\"epic/lifecycle\"], \"dueDate\": null, \"worktreeId\": null
  }"
```

### 开始任务工作流

```bash
# 1. 创建 worktree（手动，不用 Kanban API）
PROJECT_PATH="/path/to/project"
PROJECT_NAME=$(basename "$PROJECT_PATH")
BRANCH_NAME="fix/task-xxx"
BRANCH_SAFE=$(echo "$BRANCH_NAME" | tr '/' '-')
WORKTREE_PATH="$(dirname "$PROJECT_PATH")/${PROJECT_NAME}-${BRANCH_SAFE}"
git -C "$PROJECT_PATH" worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME"

# 2. 同步并获取 worktree ID
curl -s -X POST "${API}/projects/${PROJECT_ID}/sync-worktrees"
WORKTREE_ID=$(curl -s "${API}/projects/${PROJECT_ID}/worktrees" | node -e "
const d=JSON.parse(require('fs').readFileSync(0,'utf8'));
const wt = d.items?.find(w => w.branchName === '$BRANCH_NAME');
console.log(wt?.id || '');
")

# 3. 绑定到任务并更新状态为进行中
curl -X POST "${API}/tasks/${TASK_ID}/move" \
  -H "Content-Type: application/json" \
  -d "{\"worktreeId\": \"${WORKTREE_ID}\", \"status\": \"in_progress\"}"
```

### 完成任务工作流

```bash
# 1. 提交代码
curl -X POST "${API}/worktrees/${WORKTREE_ID}/commit" \
  -H "Content-Type: application/json" \
  -d '{"message": "fix: implement dispose"}'

# 2. 合并到主分支
curl -X POST "${API}/worktrees/${WORKTREE_ID}/merge" \
  -H "Content-Type: application/json" \
  -d '{"targetBranch": "main"}'

# 3. 标记任务完成
curl -X POST "${API}/tasks/${TASK_ID}/move" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'
```

## Worktree 创建流程 (`/kanban worktree <task-id>`)

1. **检查工作区状态** — `git -C "$PROJECT_PATH" status --porcelain`。如不干净，提示用户先提交或 stash
2. **分析现有 worktree** — `git -C "$PROJECT_PATH" worktree list`，推断命名惯例
3. **提出建议并确认** — 展示建议路径（`{project}-{branch-safe}`），等待用户确认
4. **创建 worktree** — `git -C "$PROJECT_PATH" worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME"`
5. **同步并绑定** — `sync-worktrees` → 获取 ID → `/move` 绑定任务 + `in_progress`
6. **验证** — 确认 worktree 路径、分支、任务绑定成功

## 关键注意事项

- **所有写操作用 POST**，不用 PUT/PATCH
- **UpdateTaskBody** (`/update`): title, description, priority, tags, dueDate
- **MoveTaskBody** (`/move`): status, orderIndex, worktreeId — `status` 只在 move 中
- **不要用 Kanban API 创建 worktree** — 手动 `git worktree add` 到项目外部，再 `sync-worktrees`
- **解绑 worktreeId 用空字符串** `""`, 不是 `null`

## 参考

- [API 完整参考](references/api-reference.md) — 全部端点、查询示例、坑点详解
- `kanban-cli.js` — CLI 工具源码
- `kanban-batch` — 批量并行执行
- `kanban-implement` — 单任务开发工作流
