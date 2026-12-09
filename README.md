# Antigravity Ponytail（前端中文定制版）

Antigravity IDE 全局插件，基于 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) 定制：用于约束 AI 过度设计、精简代码与 Token 用量，同时保留**前端 UI/UX 精细打磨空间**与**简体中文沟通习惯**。

## 包含内容

- `rules/AGENTS.md`：轻量常驻规范（每轮对话自动生效，约 2.3 KB）
- `skills/ponytail/`：核心“懒惰资深开发”模式（支持 `lite` / `full` / `ultra` / `off` 档位）
- `skills/ponytail-review/`：代码改动审查（读取关联调用方，检查 Bug、安全、负载、测试、性能与精简度，只读）
- `skills/ponytail-audit/`：全库或模块级质量与冗余审计（只读，最多前 20 项）
- `skills/ponytail-debt/`：扫描 `shortcut:` / `ponytail:` 权衡注释，生成技术债台账（只读）
- `backup/GEMINI.md`：全局个人开发与协作规范备份（存放于 `backup/` 下，避免被插件系统自动重复加载）
- `backup/agy-fast-AGENTS.md`：精简优化后的 `agy-fast` 规则备份（存放于 `backup/` 下，避免被插件系统自动重复加载）

## 换新电脑一键恢复

**Windows（PowerShell）**

```powershell
git clone https://github.com/jqw755/antigravity-ponytail.git "$HOME\.gemini\config\plugins\ponytail"
Copy-Item "$HOME\.gemini\config\plugins\ponytail\backup\GEMINI.md" "$HOME\.gemini\config\GEMINI.md" -Force
# 安装 agy-fast 后覆盖其优化规则：
Copy-Item "$HOME\.gemini\config\plugins\ponytail\backup\agy-fast-AGENTS.md" "$HOME\.gemini\config\plugins\agy-fast\rules\AGENTS.md" -Force
```

**macOS / Linux**

```bash
git clone https://github.com/jqw755/antigravity-ponytail.git ~/.gemini/config/plugins/ponytail
cp ~/.gemini/config/plugins/ponytail/backup/GEMINI.md ~/.gemini/config/GEMINI.md
# 安装 agy-fast 后覆盖其优化规则：
cp ~/.gemini/config/plugins/ponytail/backup/agy-fast-AGENTS.md ~/.gemini/config/plugins/agy-fast/rules/AGENTS.md
```

**日常同步更新**

```bash
git -C "$HOME/.gemini/config/plugins/ponytail" pull
```

> 附注：第三方提速插件 `agy-fast` 建议在新电脑通过 [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) 官方流程重装，或直接拷贝 `~/.gemini/config/plugins/agy-fast`。

## 常用触发指令

| 指令 / 说法 | 作用 |
| :--- | :--- |
| `ponytail lite` | 按要求实现，并在结尾附一句更精简的备选方案 |
| `ponytail full`（默认） | 执行完整最小改动梯子与防过度设计规则 |
| `ponytail ultra` | 动手前先质疑需求合理性并主动提出裁剪建议 |
| `stop ponytail` / `ponytail off` | 当前会话临时关闭 |
| `ponytail-review` / `代码审查` | 审查当前未提交改动、分支或 PR |
| `ponytail-audit` / `审计代码库` | 审计整个仓库或指定目录 |
| `ponytail-debt` / `列出 shortcut` | 汇总代码中的 `shortcut:` 技术债注释 |

