# AI Skills 新上榜日报 2026-12-10

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-10 10:11 UTC

---

今日发现：2026-12-10 的新上榜条目主要聚焦 Azure 遥测、跨云迁移、架构可视化与 Agent 身份管理，另有一个面向远程构建和并行实验的云沙箱 Skill 进入 Hot 榜。选用时尤其要区分“提供接入指导”和“实际修改项目”的职责边界，以及云端执行、身份授权的前置条件。

## [appinsights-instrumentation](https://www.skills.sh/microsoft/azure-skills/appinsights-instrumentation)
- **它做什么**：提供 Azure Application Insights 的 Web 应用遥测接入指导，包括 SDK 配置、埋点模式与平台参考。工作流先确认语言、框架和托管位置；Azure App Service 上的 C# ASP.NET Core 应用优先考虑自动检测，其他路径参考手动创建资源及修改代码的指南。它本身定位为参考资料，实际添加组件或修改项目应交给 `azure-prepare`。
- **适合谁用**：需要为 Azure 托管的 ASP.NET Core、Node.js、Python 应用，或 Azure Container Apps 规划遥测接入的开发者；也适合只想了解 App Insights 概念和 SDK 用法的团队。
- **为什么现在值得看**：进入 **Trending（24 小时趋势）**，所给安装量为 **18,168**。对于正在补齐应用可观测性的团队，值得关注的是其自动接入优先策略，以及按语言、托管方式分流的工作流；该安装量并非今日新增。
- **如何使用**：请在原页面查看安装方式。启动时提供应用语言、框架与托管位置；已有 Bicep 模板时优先参考 `examples/appinsights.bicep`，否则参考 `scripts/appinsights.ps1` 中的 Azure CLI 创建流程，再按 `references/aspnetcore.md`、`references/nodejs.md` 或 `references/python.md` 查阅代码接入步骤。给定资料未展示具体资源创建或验证命令，不宜自行补全。
- **注意**：必须询问用户应用托管在哪里，不能只凭代码推测。请求“给项目添加 App Insights／遥测”时应调用 `azure-prepare`；资源组建议选择便于管理的位置，例如应用所在资源组。

## [azure-cloud-migrate](https://www.skills.sh/microsoft/azure-skills/azure-cloud-migrate)
- **它做什么**：对既有云工作负载进行迁移评估、服务映射及代码／配置转换，目标包括 Azure Functions、App Service 和 Container Apps。覆盖 Lambda、Beanstalk、Heroku、App Engine、Fargate、Kubernetes、Cloud Run、Spring Boot 等来源。产出评估报告、迁移后的代码与配置，以及 `migration-status.md` 进度记录，最后交接给 `azure-prepare` 处理基础设施、测试和部署。
- **适合谁用**：准备从 AWS、GCP、Heroku 或既有 Kubernetes／Spring Boot 环境迁往 Azure 的开发与平台团队。需要可分析的源项目，以及 `mcp_azure_mcp_get_azure_bestpractices`、`mcp_azure_mcp_documentation` 工具支持。
- **为什么现在值得看**：进入 **Trending（24 小时趋势）**，所给安装量为 **18,166**。它的实用点在于强制“先评估再迁移”，并明确要求检查 Kubernetes 服务发现地址，避免把集群内部 DNS 原样带入 Container Apps。
- **如何使用**：请在原页面查看安装方式。依次执行：在工作区根目录创建 `<workspace-root-basename>-azure/` → 加载对应场景指南并生成评估报告 → 转换代码和配置 → 询问用户本地测试还是部署 → 交接 `azure-prepare`。全过程在 `migration-status.md` 跟踪状态；给定资料没有提供统一迁移 CLI 命令。
- **注意**：不得跳过阶段或在评估前改代码；所有产出写入指定目录，**不得修改源目录**。目标服务使用最新受支持运行时，破坏性操作须经 `ask_user` 确认。评估时需扫描硬编码主机名和端口，并标记为通过环境变量注入 URL；部署、推送镜像等长任务应持续报告资源级进度。

## [azure-resource-visualizer](https://www.skills.sh/microsoft/azure-skills/azure-resource-visualizer)
- **它做什么**：盘点 Azure 资源组中的全部资源，分析配置、网络、身份、依赖及数据流，生成详细的 Mermaid 架构图。最终输出 `[resource-group-name]-architecture.md`，包含资源清单、架构概述、图表、关系说明和观察备注，而不只是单独一张图。
- **适合谁用**：需要接手 Azure 环境、梳理资源依赖或补齐架构文档的开发者、运维与架构师。需要具备查询目标资源的权限，并可使用 Azure MCP 或 Azure CLI；跨订阅批量发现可使用 Azure Resource Graph。
- **为什么现在值得看**：进入 **Trending（24 小时趋势）**，所给安装量为 **18,166**。对于资源配置与文档容易脱节的团队，它将资源盘点、关系验证和文档生成串为一个具体流程。
- **如何使用**：请在原页面查看安装方式。未指定资源组时，先列出资源组及区域并等待选择；指定后验证存在，再查询资源与详情。资料给出的命令包括：
  ```bash
  az resource list --resource-group <name> --output json
  az network vnet show --resource-group <name> --name <vnet-name>
  ```
  使用 `graph TB` 或 `graph LR` 绘图，按网络、计算、数据、安全、监控等层次分组；文档写入工作区根目录，或已有的 `docs/` 目录。
- **注意**：这是**只读分析**，不得修改或删除 Azure 资源。关系必须验证，不能凭空推断或遗漏看似不重要的资源；密钥、连接字符串和 Key Vault Secret 等值只能用有意义的占位名称表示。超过 50 个资源时可考虑按层拆图，跨资源组依赖需在备注中说明；权限不足时应提示检查 RBAC。

## [entra-agent-id](https://www.skills.sh/microsoft/azure-skills/entra-agent-id)
- **它做什么**：通过 Microsoft Graph 创建 Agent Identity Blueprint、显式创建 BlueprintPrincipal，再为各 Agent 实例创建独立身份并授予权限。运行时支持两步 `fmi_path` 令牌交换、自主访问、OBO 和跨租户流程；也提供 .NET 辅助库及面向 Python、Node、Go、Java 的认证 sidecar 接入指导。
- **适合谁用**：需要为 Agent 实例配置独立身份、权限和审计轨迹的身份平台开发者。前置角色为 Agent Identity Developer、Agent Identity Administrator 或 Application Administrator 之一；不用于普通 Entra 应用注册，也不用于 Microsoft Foundry Agent 编写。
- **为什么现在值得看**：进入 **Trending（24 小时趋势）**，所给安装量为 **18,166**。它值得关注的细节是：BlueprintPrincipal 不会自动创建、权限按 Agent Identity 授予，以及跨租户令牌交换有明确的租户选择要求。
- **如何使用**：请在原页面查看安装方式。先用 `mcp_azure_mcp_documentation` 核对最新文档、端点及请求体，再准备依赖：
  ```powershell
  # PowerShell 7+
  Install-Module Microsoft.Graph.Applications -Scope CurrentUser -Force
  Connect-MgGraph -Scopes @(
      "AgentIdentityBlueprint.Create",
      "AgentIdentityBlueprint.ReadWrite.All",
      "AgentIdentityBlueprintPrincipal.Create",
      "AgentIdentity.Create.All",
      "User.Read"
  )
  ```
  Python 路径安装：
  ```bash
  pip install azure-identity requests
  ```
  然后按顺序向 Graph 的 `/applications/microsoft.graph.agentIdentityBlueprint`、`/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal`、`/servicePrincipals/microsoft.graph.agentIdentity` 发起创建请求。Python 示例使用 `ClientSecretCredential`；.NET 可参考 `Microsoft.Identity.Web.AgentIdentities`。
- **注意**：资料明确指出 **不支持 `DefaultAzureCredential`**，应使用专用应用的 `client_credentials` 或显式委托 scopes。Agent Identity 自身不能持有凭据，凭据配置在 Blueprint 上；创建 Blueprint 时 Sponsor 必须是用户，创建 Agent Identity 时可为用户或组。应用权限与委托权限均按 Agent Identity 授予；浏览器管理员同意 URL 不适用，委托同意使用 `oauth2PermissionGrants`。跨租户交换第一步必须指向 Agent Identity 的主租户。来源末尾被截断，执行前应核对完整权限与授权说明。

## [cloud-sandbox](https://www.skills.sh/whytryharder/superpowers/cloud-sandbox)
- **它做什么**：通过 inference.sh 的 `belt` CLI 创建云端 Ubuntu 24.04 VM，执行命令、传输文件、开放开发预览端口，并支持停止后快照和分叉环境。典型流程是创建沙箱、上传项目、构建测试或启动服务、取回结果，再停止或删除；可用于远程构建和并行实验，但不能仅凭“隔离”描述推断其适合承载任意敏感数据。
- **适合谁用**：需要将 Agent 生成代码、长时间任务或开发预览放到本机之外运行的开发者。需安装并登录 `belt`；默认环境为 2 vCPU、4 GiB RAM、10 GiB 磁盘，预装 Python 3.12、Node 24、git、curl、uv、pip3 和 belt。
- **为什么现在值得看**：进入 **Hot（小时爆发）**，所给安装量为 **232**。与本期 Azure 条目相比，它聚焦通用执行环境，值得试看的具体能力是带令牌的 HTTPS 预览、停止后保留磁盘，以及一次分叉多个实验环境。
- **如何使用**：资料给出的 CLI Skill 安装命令与快速验证流程为：
  ```bash
  npx skills add belt-sh/cli

  belt login
  belt sandbox limits
  belt sandbox create dev --wait
  belt sandbox exec dev -- uname -a
  belt sandbox delete dev --yes
  ```
  实际使用仍需按来源说明安装 `belt` CLI。构建测试可运行：
  ```bash
  belt sandbox exec dev --cwd /home/agent/app --env CI=1 -- bash -c "npm ci && npm test"
  ```
  上传文件使用 `belt sandbox cp`，预览端口使用 `belt sandbox ports open dev 8080`；快照与分叉前先停止沙箱。
- **注意**：`exec` **不经过 shell**，涉及 `cd`、管道或 `&&` 时必须包在 `bash -c` 中，否则部分命令可能在本地执行。后台服务需用 `setsid -f` 并重定向输入输出；默认空闲 30 分钟停止，停止后的磁盘保留 7 天，单文件复制上限 5 GiB。私有预览 URL 携带令牌，`--public` 会移除令牌限制。Scopes 允许沙箱内的 belt 调用计费到用户的 inference.sh 服务，`--credential …:ask` 在首次使用时请求批准；`upgrade-image` 会切换到新的空磁盘，需先导出文件。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*