# Common Audit Fix Patterns

Reference guide for fixing common security and quality issues found in AUDIT.md reports.

## 1. path-traversal (路径穿越)

```javascript
// Before
const absPath = p.startsWith('/') ? p : `${workDir}/${p}`;

// After
import path from 'path';
const resolved = path.resolve(workDir, p);
if (!resolved.startsWith(workDir + path.sep)) {
  throw new Error('Path traversal detected');
}
```

## 2. silent-catch (静默捕获)

```javascript
// Before
} catch { /* ignore */ }

// After
} catch (err) {
  return { error: err.message, available: false };
}
```

## 3. permission-bypass (权限绕过)

```javascript
// Before
const defaultHandler = async () => 'allow-once';

// After
const defaultHandler = async () => 'deny';
```

## 4. browser-compat (浏览器兼容)

```javascript
// Before
workDir = process.cwd()

// After - 要求显式传入
if (!workDir) {
  throw new Error('workDir is required');
}
```

## 5. jsdoc (文档缺失)

```javascript
// Before
export function foo(x, y) { ... }

// After
/**
 * Brief description
 * @param {string} x - Description
 * @param {number} y - Description
 * @returns {boolean} Description
 */
export function foo(x, y) { ... }
```

## 6. event-naming (事件命名)

```javascript
// Before
emit('agent.step.completed', data);

// After
emit('agent:stepCompleted', data);
```

## 7. timeout-not-enforced (超时未强制)

```javascript
// Before
const proc = spawn(cmd, args);

// After
const proc = spawn(cmd, args);
const timer = setTimeout(() => proc.kill('SIGTERM'), timeoutMs);
proc.on('exit', () => clearTimeout(timer));
```
