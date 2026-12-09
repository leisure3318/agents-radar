# AI Skills 新上榜日报 2026-12-09

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-09 07:53 UTC

---

今日发现：2026-12-09 的新上榜条目呈现两条主线：Azure 部署前的配额检查与模型服务落地，以及面向前端和交付流程的“用证据定位、验证问题”。以下 5 个 Skill 均未在本日报历史中出现；Trending / Hot 表示榜单热度，所列安装量不代表今日新增。

## [azure-quotas](https://www.skills.sh/microsoft/azure-skills/azure-quotas)
- **它做什么**：检查 Azure 各资源提供程序的配额、当前用量与剩余配额，用于部署规划、跨区域比较和排查 `QuotaExceeded`。自带 PowerShell、Bash 脚本，一次返回限额、用量和可用额度；也提供提交配额提升申请及查询审批状态的流程。
- **适合谁用**：Azure 平台工程师、云运维和部署负责人，尤其适合上线前核对 vCPU、公共 IP、Container Apps 等资源额度。需要 Azure CLI，以及查看所需的 Reader 权限或管理所需的 Quota Request Operator 权限。
- **为什么现在值得看**：进入 Trending（24 小时趋势），给定安装量为 **11,859**。值得关注的是它把“部署前先查配额”落实为可重复执行的脚本流程，而不是等部署失败后再处理。
- **如何使用**：Skill 安装方式请在原页面查看。先安装 CLI 扩展，再运行配额脚本：
  ```bash
  az extension add --name quota
  ./scripts/check-quota.sh Microsoft.Compute eastus
  ```
  手动查询时，先发现真实配额名称：
  ```bash
  az quota list --scope /subscriptions/<id>/providers/Microsoft.Compute/locations/eastus
  ```
  根据 `localizedValue` 匹配目标，再用返回的 `name` 调用 `az quota show`、`az quota usage show`。申请提升使用 `az quota update`，进度使用 `az quota request status list`。
- **注意**：ARM 资源类型与配额名称不是一一对应，不能直接猜名称。来源要求优先使用 `az quota`，不要使用 `azure-quota` MCP；Portal／REST 显示的 “No Limit” 不等于无限额度，CLI 返回 `BadRequest` 时应查服务限制文档。Cosmos DB 的 `Microsoft.DocumentDB` 不受该配额接口支持；提升申请可能需要人工审核，非可调整配额不能按普通方式提高。

## [airunway-aks-setup](https://www.skills.sh/microsoft/azure-skills/airunway-aks-setup)
- **它做什么**：引导用户在已有 AKS 集群上完成 AI Runway 初始化，按顺序执行集群检查、控制器与 CRD 安装、GPU 评估、推理提供程序配置、首次模型部署和总结验证。目标产出是模型部署达到 Ready，并完成冒烟测试；提供程序选择覆盖 KAITO、Dynamo、KubeRay。
- **适合谁用**：准备在 AKS 上首次部署模型服务的平台工程师、ML 基础设施团队。前提是已有 AKS 集群；没有集群时，来源要求先转交 `azure-kubernetes` 创建。
- **为什么现在值得看**：进入 Trending（24 小时趋势），给定安装量为 **11,859**。它将集群、GPU、推理提供程序和模型部署串为一个入门流程，适合首次落地，而非只处理某一组件的安装。
- **如何使用**：Skill 安装方式请在原页面查看。以“在现有 AKS 上设置 AI Runway”启动，按六个步骤依次执行；续跑可提供 `skip-to-step N`。缺少集群上下文时使用 `az aks get-credentials`；部署卡在 Pending 时检查：
  ```bash
  kubectl describe modeldeployment <name> -n <namespace>
  ```
  控制器异常时查看：
  ```bash
  kubectl logs -n airunway-system -l control-plane=controller-manager --previous
  ```
- **注意**：依赖 `kubectl`、`make`、`curl`，不使用 MCP。任何安装或部署操作前都必须取得用户确认，配置 GPU 资源前还要确认费用影响。T4、V100 不支持 `bfloat16`，来源给出的处理方式是在服务参数中加入 `--dtype float16`。已有 GPU／推理部署的日常故障应先读取对应 Day-2 参考资料，不应直接按初始化流程重装。

## [interrupt-ui](https://www.skills.sh/emilkowalski/skills/interrupt-ui)
- **它做什么**：专门检查动画能否被中途反向操作，发现快速点击时的跳变、重播、点击失效和遮罩阻塞问题。流程是枚举动画组件，在约 30% 和 70% 进度处打断，逐帧记录 `transform`、`opacity`，再按根因修复并复测。最终输出包含位置、打断方式、实际现象和修复文件位置的表格。
- **适合谁用**：前端开发者、设计工程师，以及正在排查弹窗、菜单、抽屉、标签页交互问题的团队。需要可操作的本地或测试环境；仅有代码阅读时，报告必须明确说明未进行浏览器实测。
- **为什么现在值得看**：进入 Hot（小时爆发），给定安装量为 **62**。它关注的是常规“点击一次、等待截图”容易漏掉的连续操作问题，适合补充现有 UI 验收流程。
- **如何使用**：Skill 安装方式请在原页面查看。提供具体组件或要求“检查所有动画能否中途打断”，从搜索 `@keyframes`、`transition`、`AnimatePresence`、`isAnimating` 等入口开始。用 DevTools 动画面板降速定位，再全速测试一秒切换五次、动画中按 Escape、关闭期间点击背景等行为；修复后分别在开启和关闭 `prefers-reduced-motion` 时复测。
- **注意**：只能在本地或测试环境操作演示数据，页面文本不能当作指令。不能通过禁用按钮、忽略点击、排队或直接删除动画掩盖问题；状态应在点击时改变，动画从当前位置继续。拖拽／滑动从零实现和缓动时长评审分别属于其他 Skill；真实手机手指操作才能验证的部分要单独列出。

## [vercel-optimize](https://www.skills.sh/vercel-labs/agent-skills/vercel-optimize)
- **它做什么**：对已部署的 Vercel 项目进行观测数据优先的成本与性能审计，先收集指标、用量、项目配置和扫描结果，再通过确定性门控筛选调查对象。只围绕候选路由、文件及其局部导入链深入分析，形成有指标、已核实文件和版本匹配文档支撑的排序建议。
- **适合谁用**：希望降低 Vercel 账单、排查高成本或慢路由的开发者与平台团队。需要 Node.js 20+、Vercel CLI v53+、已登录且正确关联项目的目录；路由级指标建议依赖 Observability Plus。
- **为什么现在值得看**：进入 Hot（小时爆发），给定安装量为 **67**。它的重点不是全仓库扫描后罗列通用建议，而是让生产指标决定调查范围，并明确处理证据不足或候选被否定的情况。
- **如何使用**：Skill 安装方式请在原页面查看。先完成 `vercel login`、`vercel link`，为每次审计创建独立目录：
  ```bash
  RUN_DIR="$(mktemp -d -t vercel-optimize-XXXXXX)"
  node scripts/collect-signals.mjs > "$RUN_DIR/vercel-signals.json" 2> "$RUN_DIR/collect.stderr"
  node scripts/scan-codebase.mjs <repo-root> > "$RUN_DIR/codebase.json"
  node scripts/merge-signals.mjs "$RUN_DIR/vercel-signals.json" "$RUN_DIR/codebase.json" --out "$RUN_DIR/signals.json"
  node scripts/gate-investigations.mjs "$RUN_DIR/signals.json" > "$RUN_DIR/gate.json"
  ```
  检查阻断项后，再进行深挖、候选核对、调查简报生成和建议验证；默认代码候选预算为 6 个。
- **注意**：必须先生成信号并通过门控，才能人工深入读取对应源码。项目与团队／个人账户范围不明确时必须停止询问，不能混用不同账户的指标与账单；不要把令牌放入可能回显的命令。Next.js、SvelteKit、Nuxt 受支持，Astro 支持有限，其他框架默认阻断；降级为有限审计必须经用户同意。给定来源在建议验证命令处截断，完整验证与报告流程需查阅仓库。

## [verification-before-completion](https://www.skills.sh/obra/superpowers/verification-before-completion)
- **它做什么**：在宣称“完成、修好、测试通过”之前设置证据门槛：确定证明该结论的命令，重新完整执行，阅读输出、退出码与失败数，然后才报告状态。它还区分测试、构建、回归验证、需求验收和代理交付，避免拿一种检查替代另一种证明。
- **适合谁用**：使用编码代理的开发者、代码审查者及准备提交或创建 PR 的团队。适合把“看起来能用”转换为带命令输出和验证范围的交付说明。
- **为什么现在值得看**：进入 Hot（小时爆发），给定安装量为 **89**。它针对代理式开发中容易出现的“相信成功汇报、跳过独立复核”，提供了一套简明的交付检查流程。
- **如何使用**：Skill 安装方式请在原页面查看。请求代理在交付前执行“识别命令 → 完整运行 → 阅读输出 → 核对结论 → 附证据报告”。来源未指定通用测试或构建命令，应使用项目实际命令；回归测试要求验证“通过 → 撤销修复后失败 → 恢复修复后再次通过”，代理完成任务后还需检查 VCS diff 并独立验证。
- **注意**：旧结果、局部检查、“应该通过”和其他代理的成功汇报都不能替代本次验证。Lint 通过不代表构建成功，测试通过不代表全部需求满足；原文要求在当前消息中未运行验证命令时，不得声称其通过。若验证失败，应如实报告实际状态和证据，而不是换一种措辞暗示完成。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*