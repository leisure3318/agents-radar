# AI Skills 新上榜日报 2026-11-29

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-11-29 02:51 UTC

---

# AI Skills 新上榜日报｜2026-11-29

**今日发现**：今天的 5 个首次收录条目均来自 Hot（小时爆发）榜：Ponytail 系列覆盖最小化编码、变更评审、仓库审计与命令速查；另一个条目聚焦 GitHub Actions YAML 安全扫描。以下安装量为给定榜单数据，不代表今日新增。

## [ponytail](https://www.skills.sh/dietrichgebert/ponytail/ponytail)
- **它做什么**：让编码助手以“最小但完整的改动”完成任务：先读相关代码，列清调用方、测试、fixtures、配置和导出等影响范围，再优先复用项目已有实现、标准库或已安装依赖。修复 Bug 前要求搜索所有调用方，在共享代码中修复根因；非平凡新逻辑需留下一个小测试或基于断言的自检。回复最后用一两行说明跳过或未检查的事项，以及用户需要知道的风险。
- **适合谁用**：希望控制代码膨胀、减少过度设计的开发者，适用于日常功能开发和 Bug 修复；执行时需要读取相关代码及调用关系。
- **为什么现在值得看**：当前位于 Hot 榜，安装量 **28**。值得关注的是它把“少写代码”约束为完整交付，而不是省略测试、调用方适配或必要校验。
- **如何使用**：请在原页面查看安装方式。以 `/ponytail` 启动，默认 `full`；可用 `/ponytail lite|full|ultra` 切换等级。说出 `stop ponytail` 或 `normal mode` 可退出。
- **注意**：模式在会话内持续生效。`lite` 完成原要求并提示更小方案，`ultra` 会先质疑缺乏必要性的需求；任何等级都不能削减信任边界校验、防止数据丢失的错误处理、安全、无障碍或用户明确要求的内容。已知有限制的捷径需添加 `shortcut: <限制>, <何时升级>` 注释。

## [ponytail-review](https://www.skills.sh/dietrichgebert/ponytail/ponytail-review)
- **它做什么**：针对 diff 做质量评审，顺序为正确性、安全、真实负载、测试、性能和精简程度。先读变更及其调用链、测试、README，再要求每项发现给出具体触发情形、文件行号、最小修复和不修的后果。报告按 `Must fix`、`Should fix`、`Nice to have` 分组连续编号，并给出交付结论。
- **适合谁用**：准备提交或合并代码的开发者与评审者，可指定未提交或已暂存变更、分支、PR 链接或文件；需要能够读取相应 diff 和上下文。
- **为什么现在值得看**：当前位于 Hot 榜，安装量 **19**。它把常被泛化的“代码质量”转成可复现问题和可执行修复，便于直接按编号处理。
- **如何使用**：请在原页面查看安装方式。使用 `/ponytail-review`；Codex CLI 与 IDE 扩展使用 `$ponytail:ponytail-review`。未指定对象时检查未提交变更，没有则检查最后一次提交。
- **注意**：只列报告，不修改代码；来源要求报告使用简单英语。必须说明假设的负载，不能把风格偏好或模糊担忧列为发现；标明限制的 `shortcut:` 或旧版 `ponytail:` 注释，除非已超出预期负载，否则不作为问题。

## [ponytail-audit](https://www.skills.sh/dietrichgebert/ponytail/ponytail-audit)
- **它做什么**：对目录、包或整个仓库做质量审计，先读取 README、部署与构建配置、依赖、入口和测试，再追踪输入、存储与输出的主要链路。重点检查用户输入、认证、资金、数据写入、后台任务和跨进程共享状态。输出按重要性排序的发现，每项包含具体案例、最小修复与不修后果，存在精简机会时汇总可减少的代码行数和依赖数。
- **适合谁用**：刚接手项目、准备做仓库体检或集中清理技术债的开发者；需要仓库源码、配置及测试上下文。
- **为什么现在值得看**：当前位于 Hot 榜，安装量 **18**。与 diff 评审不同，它适合发现跨模块规则不一致、重复实现，以及在实际并发负载下才暴露的问题。
- **如何使用**：请在原页面查看安装方式。使用 `/ponytail-audit`，可指定目录或包；不指定则审计整个仓库。检查代码是否未使用前，要求搜索整棵目录树，包括测试、fixtures、配置和字符串或动态引用。
- **注意**：一次性报告，不修改代码；来源要求使用简单英语。最多列 **20 项发现**，若省略较小问题需说明数量；大仓库优先深入高风险路径，不承诺逐文件覆盖，并须在 `Not checked:` 中列出未读或无法运行的部分。

## [ponytail-help](https://www.skills.sh/dietrichgebert/ponytail/ponytail-help)
- **它做什么**：一次性展示 Ponytail 的等级、技能入口、退出方式、默认模式配置和更新操作。它还区分不同宿主的调用语法，并说明 Claude Code 的提示栏显示与历史会话导入命令。
- **适合谁用**：刚开始使用 Ponytail，或需要在 Claude Code、OpenCode、Codex CLI 和 IDE 扩展之间切换的开发者。
- **为什么现在值得看**：当前位于 Hot 榜，安装量 **17**。同系列多个入口同时上榜时，这张速查卡有助于区分持续编码模式与一次性评审、审计功能。
- **如何使用**：请在原页面查看安装方式。使用 `/ponytail-help`；Codex 使用 `$ponytail:ponytail-help`。默认等级配置优先级为环境变量 `PONYTAIL_DEFAULT_MODE` > 配置文件 > `full`，例如：
  ```bash
  export PONYTAIL_DEFAULT_MODE=ultra
  ```
  Claude Code 手动更新命令为 `/plugin marketplace update ponytail`，随后执行 `/reload-plugins`。
- **注意**：帮助调用本身不改变模式、不写标志文件、不持久化状态。配置文件位于 `~/.config/ponytail/config.json`，Windows 为 `%APPDATA%\ponytail\config.json`；将 `defaultMode` 设为 `"off"` 可关闭会话启动时的自动激活。`/ponytail band` 等提示栏命令仅针对 Claude Code，其他宿主使用各自更新流程。

## [ci-cd-security](https://www.skills.sh/superagent-ai/skills/ci-cd-security)
- **它做什么**：通过直接阅读 GitHub Actions YAML，按九轮规则检查触发器、Token 权限、Action 固定版本、Shell 模板注入、不可信代码检出、缓存、跨工作流产物、发布流程和自托管 Runner。输出按 P0–P3 分级，包含文件行号、具体风险上下文及 YAML 改写方案。典型建议包括按 job 授予最小权限、将 Action 固定到完整 40 字符提交 SHA，以及通过环境变量传递不可信值而非直接插入 Shell。
- **适合谁用**：维护 GitHub Actions 的开发者、开源仓库维护者和 CI/CD 安全评审人员；提供 `.github/workflows/` 文件或粘贴 YAML 即可开始。
- **为什么现在值得看**：当前位于 Hot 榜，安装量 **24**。它将审查重点放在“有权限的工作流执行不可信代码”这一信任边界，并覆盖缓存与产物传递等间接路径。
- **如何使用**：请在原页面查看安装方式。向助手提供工作流并请求安全检查；该 Skill 明确无需安装外部扫描工具，也不执行 Shell 命令。没有文件名时，报告使用“该工作流”及片段内行号定位；复杂触发器与完整检查可参照其 `references/triggers.md`、`references/checklist.md` 和 `references/patterns.md`。
- **注意**：这是基于 YAML 的规则审查，不是运行时验证；分级应结合具体工作流上下文理解。它无法仅凭 YAML 确认组织或仓库设置、Action 源码及依赖运行时行为，也无法在没有 GitHub API 的情况下确认可疑提交身份。即使九轮检查均无发现，也不意味着整体安全状况无问题；分支保护、默认权限、Runner 限制等仍需另外核查。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*