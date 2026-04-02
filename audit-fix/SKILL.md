---
name: audit-fix
description: "Audit issue remediation skill. Reads a module's AUDIT.md, fixes security and quality issues one by one (path traversal, silent catches, permission bypasses, missing JSDoc, etc.), then archives resolved issues to AUDIT_HISTORY.md. Strictly constrains modifications to files listed in the audit report. Use when the user asks to fix audit issues, remediate security findings, resolve AUDIT.md items, or triggers /audit-fix. Triggers on: '修复审计问题', '漏洞修复', 'fix audit', 'security fix', 'audit remediation'."
---

# audit-fix (审计修复)

修复 AUDIT.md 中记录的安全和代码质量问题，保持修改范围最小化。

## 触发方式

```bash
/audit-fix <module-path>                    # 修复指定模块
/audit-fix <module-path> --issues 1,3,5     # 只修复指定 issue
/audit-fix <module-path> --dry-run          # 预览修复计划
/audit-fix --batch <severity>               # 批量修复指定级别 (critical/high/medium/low)
```

## 核心约束

- **严格限制**: 只能修改 AUDIT.md 列出的文件和行号
- **禁止**: 扩展修改范围、重构其他代码、添加新功能、"顺便"优化
- **允许**: 新增必要的工具函数文件（如 path-utils.js）

## 工作流程

### Phase 1: 读取审计报告

```bash
cat <module-path>/AUDIT.md

# 或使用脚本查看
node ~/.claude/skills/project-index/scripts/audit-archive.js <module-path> --show
```

解析: Severity 级别、Issues 列表（每个有 File:Line, Description, Suggestion）。

**验证**: 确认 AUDIT.md 存在且包含未归档的 issues。

### Phase 2: 逐个修复

对每个 issue：

1. **读取目标文件** — 定位到指定行号
2. **理解问题** — 根据 Description 理解风险
3. **应用修复** — 按 Suggestion 实现，保持最小改动
4. **立即归档** — 修复后立即归档该 issue

```bash
node ~/.claude/skills/project-index/scripts/audit-archive.js <module-path> <issue-id>
```

**验证**: 归档成功后再处理下一个 issue。

### Phase 3: 清理与提交

1. **提交代码** — 只提交修改的源文件（AUDIT.md 被 gitignore）
2. **更新 CLAUDE.md**: 功能有变化 → 修改内容；纯 bug 修复 → `touch CLAUDE.md`

```bash
git commit -m "fix(<module>): resolve N security audit issues

- issue1: <brief description>
- issue2: <brief description>

BREAKING: <if any breaking changes>"
```

**验证**: 运行 lint/type 检查，确认无新引入错误。

## 批量执行

### 方式 1: 直接并行 (无 Kanban)

使用 Task 工具并行修复多个模块（建议 6-8 并发）。

### 方式 2: 先导入 Kanban 再批量

```bash
node ~/.claude/skills/audit-fix/import-to-kanban.js              # 导入所有
node ~/.claude/skills/audit-fix/import-to-kanban.js --severity=critical  # 只导入 CRITICAL
node ~/.claude/skills/audit-fix/import-to-kanban.js --dry-run    # 预览
```

导入后使用 `/kanban-batch --priority=0` 批量执行。

### 检查后台任务进度

```bash
node ~/.claude/skills/project-index/scripts/audit-status.js
```

## 验证清单

- [ ] 所有 issues 已归档 (`--show` 返回 Issues: 0)
- [ ] 代码已提交（不含 AUDIT.md）
- [ ] CLAUDE.md 时间戳已更新
- [ ] 无引入新的 lint/type 错误
- [ ] Breaking changes 已在 commit message 说明

## 参考

- [常见修复模式](references/fix-patterns.md) — path-traversal, silent-catch, permission-bypass 等 7 种模式的 before/after 示例
- [Kanban 集成](references/kanban-integration.md) — 与 Code Kanban 结合的任务追踪和隔离开发工作流
- `~/.claude/skills/project-index/scripts/audit-archive.js` — 归档脚本
- `~/.claude/skills/project-index/scripts/audit-status.js` — 状态检查
- `/project-index` — 索引管理
- `/js-agents-entropy-scan` — 生成审计报告
