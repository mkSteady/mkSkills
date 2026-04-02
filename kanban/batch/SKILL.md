---
name: kanban-batch
description: "Batch task orchestrator for Code Kanban. Reads local Kanban todo tasks, analyzes priority and dependency relationships, generates a DAG execution plan, and runs tasks in parallel waves via kanban-implement agents. Use when the user wants to batch process tasks, automate backlogs, run multiple tasks in parallel, or triggers /kanban-batch. Triggers on: '批量执行', '并行任务', 'batch tasks', 'process backlog', 'run all todos'."
---

# kanban-batch (本地 Kanban 批量编排器)

从 Code Kanban 读取任务，按优先级和依赖关系构建 DAG，分波并行执行。

## 环境配置

```bash
export KANBAN_URL="${KANBAN_URL:-http://127.0.0.1:3007}"
API="${KANBAN_URL}/api/v1"
```

## 触发方式

```bash
/kanban-batch                     # 处理当前项目所有 todo 任务
/kanban-batch --priority=0        # 只处理 P0 任务
/kanban-batch --dry-run           # 只生成计划，不执行
/kanban-batch --max=5             # 最多并行 5 个
/kanban-batch --project=<id>      # 指定项目 ID
```

## 工作流程

### Phase 1: 获取任务

```bash
# 自动检测当前项目
curl "${API}/projects" | jq '.items[] | select(.path == "'"$(pwd)"'")'

# 获取项目任务
curl "${API}/projects/{projectId}/tasks"
```

**验证**: 确认项目存在，过滤出 `status == "todo"` 的任务。

### Phase 2: 依赖分析

从任务描述中解析依赖关系：

```markdown
Depends on: [task-id-xxx]
Blocked by: [task-id-yyy]
After: "任务标题关键词"
```

排序规则: P0 > P1 > P2 > P3 → 无依赖优先 → 依赖数少优先。

### Phase 3: 构建 DAG 执行图

```
Task A (P0, no deps)     ─┐
Task B (P0, no deps)     ─┼─→ Wave 0 (可并行)
Task C (P1, no deps)     ─┘
Task D (P1, depends A)   ─→ Wave 1 (等待 A)
Task E (P2, depends D)   ─→ Wave 2 (等待 D)
```

### Phase 4: 确认执行

向用户展示执行计划，等待确认后继续。`--dry-run` 模式在此停止。

### Phase 5: 并行执行

使用 Task 工具并行启动 `kanban-implement` agent：

```javascript
for (const wave of plan.waves) {
  await Promise.all(
    wave.tasks.map(taskId =>
      Task({
        subagent_type: "general-purpose",
        prompt: `执行 /kanban-implement ${taskId}`,
        run_in_background: true,
      })
    )
  );
  // 验证: 检查当前 wave 结果，跳过依赖失败任务的后续 wave
}
```

### Phase 6: 生成报告

```markdown
## Batch Execution Report

### Summary
- Total: 10 tasks
- Success: 8
- Failed: 1
- Skipped: 1 (dependency failed)

### Wave 0 (Parallel)
- [x] Task A - StateEngine dispose
- [x] Task B - 常量化魔法数字
- [ ] Task C - 沙箱隔离 (Error: test failed)

### Wave 1
- [~] Task D - Skipped (depends on failed Task C)
```

## 执行策略

```yaml
max_parallel: 3          # 最多同时执行 3 个
wave_timeout: 30m        # 单 wave 最大时间
task_timeout: 15m        # 单任务最大时间
```

### 失败处理

- **单个失败**: 记录错误，继续执行同 wave 的其他任务
- **依赖失败**: 跳过所有依赖该任务的后续任务
- **全部失败**: 输出失败报告

## 辅助脚本

```bash
# 检测当前项目
node ~/.claude/skills/kanban-batch/kanban-planner.js --detect

# 生成执行计划
node ~/.claude/skills/kanban-batch/kanban-planner.js [options]
```

## 关键注意事项

- **状态更新用 POST `/move`**，不用 PUT `/update`
- 每个 `kanban-implement` agent 独立负责: 获取任务 → 创建 Worktree → 实现 → 测试 → 提交 → 更新状态

## 参考

- `kanban-implement` — 单任务实现工作流
- `kanban` — 任务管理 CLI 和 API 参考
- `kanban-planner.js` — 本 skill 的辅助脚本
