# Code Kanban API Reference

Complete API documentation for Code Kanban. All write operations use `POST`, not `PUT/PATCH`.

> `${API}` = `${KANBAN_URL}/api/v1`

## 1. 项目操作

### 列出项目

```bash
curl -s "${API}/projects" | jq '.items[] | {id, name, path}'
```

### 检测当前项目

```bash
CWD=$(pwd)
curl -s "${API}/projects" | jq --arg cwd "$CWD" '.items[] | select(.path == $cwd)'
```

### 创建项目

```bash
curl -X POST "${API}/projects/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "项目名称",
    "path": "/path/to/project",
    "description": "项目描述",
    "defaultBranch": "main"
  }'
```

### 更新项目

```bash
curl -X POST "${API}/projects/{projectId}/update" \
  -H "Content-Type: application/json" \
  -d '{"name": "新名称", "description": "新描述"}'
```

## 2. 任务操作

### 列出任务

```bash
# 所有任务
curl -s "${API}/projects/{projectId}/tasks" | jq '.items'

# 按状态过滤
curl -s "${API}/projects/{projectId}/tasks" | jq '.items[] | select(.status == "todo")'

# 按优先级过滤
curl -s "${API}/projects/{projectId}/tasks" | jq '.items[] | select(.priority == 0)'
```

### 创建任务

```bash
curl -X POST "${API}/projects/{projectId}/tasks/create" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "任务标题",
    "description": "任务描述\n\nDepends on: [task-id]",
    "status": "todo",
    "priority": 0,
    "tags": ["type/feature", "epic/lifecycle"],
    "dueDate": null,
    "worktreeId": null
  }'
```

> `dueDate` 和 `worktreeId` 为必填字段，可设为 `null`

**优先级**: `0` P0 紧急 | `1` P1 高 | `2` P2 中 | `3` P3 低

### 更新任务内容 (UpdateTaskBody)

```bash
curl -X POST "${API}/tasks/{taskId}/update" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "新标题",
    "description": "新描述",
    "priority": 0,
    "tags": ["tag1", "tag2"],
    "dueDate": "2026-01-20T23:59:59+08:00"
  }'
```

**Supports**: title, description, priority, tags, dueDate. **Not** status (use `/move`).

### 移动任务 (MoveTaskBody)

```bash
curl -X POST "${API}/tasks/{taskId}/move" \
  -H "Content-Type: application/json" \
  -d '{"status": "done", "orderIndex": 1000, "worktreeId": "optional-worktree-id"}'
```

**Supports**: status (todo/in_progress/done/blocked), orderIndex, worktreeId.

### 删除任务

```bash
curl -X DELETE "${API}/tasks/{taskId}/delete"
```

### 任务状态流转

```
todo → in_progress → done
         ↓
       blocked (可选)
```

## 3. Worktree 操作

### 列出 Worktrees

```bash
curl -s "${API}/projects/{projectId}/worktrees" | jq '.items'
```

### 创建 Worktree（推荐方式）

**不要使用 Kanban API 创建 worktree**（会放在项目内部）。使用 git 手动创建到项目同级目录：

```bash
PROJECT_PATH="/path/to/project"
PROJECT_NAME=$(basename "$PROJECT_PATH")
BRANCH_NAME="fix/issue-123"
BRANCH_SAFE=$(echo "$BRANCH_NAME" | tr '/' '-')
WORKTREE_PATH="$(dirname "$PROJECT_PATH")/${PROJECT_NAME}-${BRANCH_SAFE}"

git -C "$PROJECT_PATH" worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME"

# 同步到 Kanban
curl -s -X POST "${API}/projects/${PROJECT_ID}/sync-worktrees"
```

### 删除 Worktree

```bash
curl -X POST "${API}/worktrees/{worktreeId}?deleteBranch=true"
curl -X POST "${API}/worktrees/{worktreeId}?force=true&deleteBranch=true"  # 强制
```

### 绑定任务到 Worktree

```bash
curl -X POST "${API}/tasks/{taskId}/move" \
  -H "Content-Type: application/json" \
  -d '{"worktreeId": "worktree-id"}'
```

### Worktree 提交/合并

```bash
# 提交
curl -X POST "${API}/worktrees/{worktreeId}/commit" \
  -H "Content-Type: application/json" \
  -d '{"message": "feat: implement feature X"}'

# 合并
curl -X POST "${API}/worktrees/{worktreeId}/merge" \
  -H "Content-Type: application/json" \
  -d '{"targetBranch": "main"}'
```

## 4. 评论操作

```bash
# 获取评论
curl -s "${API}/tasks/{taskId}/comments" | jq '.items'

# 添加评论
curl -X POST "${API}/tasks/{taskId}/comments/create" \
  -H "Content-Type: application/json" \
  -d '{"content": "评论内容"}'
```

## 5. AI 会话操作

```bash
# 获取 AI 会话
curl -s "${API}/tasks/{taskId}/ai-sessions" | jq '.items'

# 关联 AI 会话
curl -X POST "${API}/tasks/{taskId}/ai-sessions/link" \
  -H "Content-Type: application/json" \
  -d '{"sessionId": "ai-session-id"}'
```

## 6. 系统操作

```bash
curl -s "${API}/health"                        # 健康检查
curl -s "${API}/system/version"                # 版本信息
curl -s "${API}/system/ai-assistant-status"    # AI 助手状态
```

## 7. 查询示例

### 看板视图

```bash
echo "=== TODO ==="
curl -s "${API}/projects/${PROJECT_ID}/tasks" | jq -r '.items[] | select(.status == "todo") | "[\(.priority)] \(.title)"'

echo "=== IN PROGRESS ==="
curl -s "${API}/projects/${PROJECT_ID}/tasks" | jq -r '.items[] | select(.status == "in_progress") | "[\(.priority)] \(.title)"'
```

### 优先级统计

```bash
curl -s "${API}/projects/${PROJECT_ID}/tasks" | jq '
  .items | group_by(.priority) |
  map({priority: .[0].priority, count: length})
'
```

## 常见坑点

### API 方法

**所有写操作都用 POST，不用 PUT/PATCH！**

| 操作 | 正确 | 错误 |
|------|------|------|
| 更新任务内容 | `POST /tasks/{id}/update` | ~~`PUT /tasks/{id}`~~ |
| 更新任务状态 | `POST /tasks/{id}/move` | ~~`PUT /tasks/{id}/update`~~ |
| 创建任务 | `POST /projects/{id}/tasks/create` | ~~`POST /projects/{id}/tasks`~~ |

### UpdateTaskBody vs MoveTaskBody

- **UpdateTaskBody** (`/update`): title, description, priority, tags, dueDate
- **MoveTaskBody** (`/move`): status, orderIndex, worktreeId

`status` 字段只在 MoveTaskBody 中，不要在 `/update` 里传！

### Worktree 坑点

1. **不要用 Kanban API 创建 worktree** — 会放在项目内部 `.worktrees/`，且路径无法修改
2. **解绑 worktreeId 用空字符串，不是 null**: `{"worktreeId": ""}`
3. **删除外部 worktree 后需同步**: `curl -s -X POST "${API}/projects/${PROJECT_ID}/sync-worktrees"`
4. **Kanban 自动检测外部 worktree** — `sync-worktrees` 可发现属于项目 git 仓库的任何 worktree

### 项目配置限制

`UpdateProjectInputBody` 只支持: `name`, `description`, `hidePath`。`worktreeBasePath`、`defaultBranch`、`path` 只能在创建时设置。

### Node.js 替代 jq

```bash
curl -s "${API}/tasks" | node -e "
const d = JSON.parse(require('fs').readFileSync(0, 'utf8'));
console.log(JSON.stringify(d.items, null, 2));
"
```

### API 文档

- 在线文档: `${KANBAN_URL}/docs`
- OpenAPI 规范: `${KANBAN_URL}/openapi.yaml`
