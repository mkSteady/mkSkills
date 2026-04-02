---
name: kanban-implement
description: "Task implementation workflow for Code Kanban. Creates git worktrees for isolated development, implements features based on task acceptance criteria, runs tests, commits code, and auto-updates task status to done. Use when the user claims a Kanban task, says 'start task', 'pick up ticket', 'implement task', '认领任务', '开始开发', or triggers /kanban-implement with a task ID."
---

# kanban-implement (开发总监)

Drives the full loop from Kanban task to code delivery. Creates isolated worktree environments, implements features against acceptance criteria, validates with tests, and updates task status.

## 环境配置

```bash
export KANBAN_URL="${KANBAN_URL:-http://127.0.0.1:3007}"
API="${KANBAN_URL}/api/v1"
```

## 触发方式

```bash
/kanban-implement <task-id>              # 实现指定任务
/kanban-implement <task-id> --no-worktree # 在当前分支开发
/kanban-implement <task-id> --dry-run    # 只展示计划，不执行
```

## 交付工作流

### Phase 1: 任务获取

```bash
TASK=$(curl -s "${API}/tasks/${TASK_ID}")
```

解析任务信息：标题、描述、验收标准（从描述中提取 `## 验收标准` 或 `## Acceptance Criteria`）、依赖关系、关联文件。

**验证**: 确认任务存在且状态为 `todo`，否则提示用户。

### Phase 2: 沙盒隔离 (Worktree)

除非指定 `--no-worktree`，创建独立 Worktree：

```bash
# 创建 worktree（手动用 git，不用 Kanban API）
PROJECT_PATH="/path/to/project"
PROJECT_NAME=$(basename "$PROJECT_PATH")
BRANCH_NAME="task/${TASK_ID}"
BRANCH_SAFE=$(echo "$BRANCH_NAME" | tr '/' '-')
WORKTREE_PATH="$(dirname "$PROJECT_PATH")/${PROJECT_NAME}-${BRANCH_SAFE}"
git -C "$PROJECT_PATH" worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME"

# 同步到 Kanban 并获取 worktree ID
curl -s -X POST "${API}/projects/${PROJECT_ID}/sync-worktrees"
WORKTREE_ID=$(curl -s "${API}/projects/${PROJECT_ID}/worktrees" | node -e "
const d=JSON.parse(require('fs').readFileSync(0,'utf8'));
const wt = d.items?.find(w => w.branchName === '$BRANCH_NAME');
console.log(wt?.id || '');
")

# 绑定到任务并更新状态
curl -X POST "${API}/tasks/${TASK_ID}/move" \
  -H "Content-Type: application/json" \
  -d "{\"worktreeId\": \"${WORKTREE_ID}\", \"status\": \"in_progress\"}"
```

**验证**: 确认 worktree 创建成功且任务状态已更新为 `in_progress`。

### Phase 3: 精益开发

1. **解析验收标准** — 从任务描述中提取 checklist
2. **实现功能** — 遵循项目 `CLAUDE.md` 规范，保持最小化变更
3. **质量验证** — 运行相关测试 (`npm run test:agents` 或项目配置的测试命令)

**验证**: 所有测试通过后方可进入下一阶段。

### Phase 4: 提交与合并

```bash
# 在 Worktree 中提交
curl -X POST "${API}/worktrees/${WORKTREE_ID}/commit" \
  -H "Content-Type: application/json" \
  -d '{"message": "fix: implement ${TASK_TITLE}"}'

# 合并到主分支
curl -X POST "${API}/worktrees/${WORKTREE_ID}/merge" \
  -H "Content-Type: application/json" \
  -d '{"targetBranch": "main"}'
```

**验证**: 确认合并成功，无冲突。

### Phase 5: 完成与报告

```bash
# 标记任务完成
curl -X POST "${API}/tasks/${TASK_ID}/move" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'

# 添加完成评论 (可选)
curl -X POST "${API}/tasks/${TASK_ID}/comments/create" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "## 完成报告\n\n- 变更文件: ...\n- 测试结果: PASS\n- 提交: ..."
  }'
```

输出完成报告：变更文件、测试结果、提交信息。

## 开发质量自检

| 检查项 | 说明 |
|--------|------|
| AC 闭环 | 逐一核对并完成所有验收标准 |
| 环境纯净 | 在独立分支和工作区中完成 |
| 测试通过 | 运行相关测试并全部通过 |
| 最小变更 | 只修改必要的代码 |

## 失败处理

### 测试失败
1. 记录失败日志，保持任务状态为 `in_progress`
2. 在任务评论中添加失败信息
3. **不合并代码** — 等待修复后重试

### 合并冲突
1. 尝试自动解决简单冲突
2. 复杂冲突标记任务为 `blocked`
3. 添加评论说明冲突文件

## 提交规范

- 使用 Conventional Commits 格式: `fix(agents): implement X [task-id]`
- 禁止添加 Co-Authored-By 行

## 关键注意事项

- **所有写操作用 POST**，不用 PUT/PATCH
- **状态更新用 `/move`**，不用 `/update`（`/update` 不支持 `status` 字段）
- **Worktree 用 git 手动创建**，不用 Kanban API

## 参考

- `kanban` — 任务管理 CLI 和 API 参考
- `kanban-batch` — 批量并行执行
