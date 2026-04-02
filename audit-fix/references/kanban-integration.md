# Audit-Fix Kanban Integration

Integration patterns for combining audit-fix with Code Kanban for task tracking and isolated development.

## 方式 1: CLI 创建任务

```bash
CLI="$HOME/.claude/skills/kanban/kanban-cli.js"

# 创建审计任务
node "$CLI" add "[AUDIT] js/agents/core/sandbox/system (7 issues)" \
  --priority=0 \
  --tags=type/audit,severity/critical \
  --description="修复 AUDIT.md 中的 7 个安全问题"

# 查看待办
node "$CLI" list --status=todo
```

## 方式 2: 使用 kanban-implement

```bash
# 认领任务并在独立 worktree 中修复
/kanban-implement <task-id>
```

Worktree 隔离的好处：
- 并行修复多个模块互不干扰
- 修复失败可直接丢弃分支
- 便于 code review

## 方式 3: 批量编排 (kanban-batch)

```bash
# 把所有 CRITICAL 审计问题导入 Kanban 后
/kanban-batch --priority=0
```

自动分析依赖关系，并行执行无依赖的任务。

## 推荐工作流

```
1. audit-status.js 检查问题分布
   ↓
2. CLI 创建 Kanban 任务 (P0=CRITICAL, P1=HIGH...)
   ↓
3. /kanban-batch 或手动 /kanban-implement
   ↓
4. 每个模块修复后：
   - audit-archive.js 归档
   - git commit
   - node "$CLI" done <id>
```

## 任务状态更新

```bash
node "$CLI" start <id>   # 开始任务
node "$CLI" done <id>    # 完成任务
```
