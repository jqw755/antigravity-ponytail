---
name: ponytail-debt
description: >-
  Scan and list every `shortcut:` (and legacy `ponytail:`) comment in the repo as a
  technical debt ledger. Read-only one-shot report in Chinese.
  Use for "ponytail debt", "what did ponytail defer", "list the shortcuts",
  "技术债", "列出 shortcut", /ponytail-debt.
---

# Ponytail Debt（技术债与简化标记台账）

开发中刻意采取的简化方案会用 `shortcut:` 注释标明其上限与升级触发条件（旧代码可能写为 `ponytail:`）。本技能将它们汇总成一份台账，避免“以后再改”变成“永远不改”。

## 扫描方式

使用 `git grep` 扫描仓库中的注释标记，自动跳过 `.git` 和 `.gitignore` 忽略的目录（依赖、构建产物、缓存等）：

```bash
git grep --no-index --exclude-standard -nE '(#|//|/[*]) ?(shortcut|ponytail):'
```

- 如果技术栈使用其他注释符号（如 `<!--`、`--`），按需补充前缀。
- 如果用户指定了自定义标记词（如 `/ponytail-debt TODO`），则改搜该关键词。
- 跳过非技术债的普通说明（例如描述键盘快捷键 `keyboard shortcut` 的注释）。

## 输出格式

按文件分组，每条一行：

`<文件路径>:<行号> — <简化的内容>。上限：<注释中写的极限>。升级时机：<触发条件>。`

- 若需要显示最后修改人，可补充 `git blame -L<line>,<line>`。
- **腐化风险标记**：如果一条标记没有写明升级时机/触发条件，在行末标注 `[无触发条件]`，这类简化最容易悄悄腐化。
- 结尾统计：`共 <N> 条简化标记，其中 <M> 条缺少升级触发条件。`
- 未找到任何标记时输出：`未发现 shortcut 技术债标记，台账干净。`

## 边界

默认**只读不写**，仅输出台账报告；只有当用户明确要求持久化时，才写入文件（如 `PONYTAIL-DEBT.md`）。
