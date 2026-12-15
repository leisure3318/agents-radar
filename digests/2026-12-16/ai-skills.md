# AI Skills 新上榜日报 2026-12-16

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-15 17:00 UTC

---

今日发现：2026-12-16 的新上榜条目集中在 Convex，覆盖后端设计、代码实现、组件封装、版本文档核对与认证接入。以下 5 项均首次进入本日报，来自 Hot（小时爆发）榜，给定安装量均为 126；这不是“今日新增安装数”。

## [convex-expert](https://www.skills.sh/convex/agent-skills/convex-expert)
- **它做什么**：专门处理 `convex/` 目录内的后端代码，包括 schema、索引、查询、mutation、action、HTTP 端点和组件接入。工作流要求先读项目 schema 及已安装版本的相关文档，再使用对象形式定义函数，为每个注册函数补齐 `args`、`returns` 校验器，最后完成类型检查和部署推送验证。
- **适合谁用**：正在开发或维护 Convex 后端的开发者，尤其适合排查导入错误、校验失败、索引设计和运行时边界问题。需要能访问项目代码及其 Convex 开发环境。
- **为什么现在值得看**：当前进入 Hot 榜，安装量为 126。它的具体价值是把容易遗漏的 Convex 约束前置到编码流程，而不是写完后才修部署错误。
- **如何使用**：Skill 安装方式请在原页面查看。修改前读取 `convex/schema.ts`；若存在，也读取 `node_modules/convex/docs/what-to-use-when.md` 及相关指南。完成后运行 `npx tsc --noEmit`，并推送到部署；优先使用已有部署，否则先检查 `npx convex whoami`，登录成功时运行 `npx convex dev --once`，未登录时才使用 `CONVEX_AGENT_MODE=anonymous npx convex dev --once`。
- **注意**：增长表禁止无界 `.collect()`，应使用索引配合分页或 `.take(n)`；SQL WHERE 类条件不能用 `.filter()` 替代索引。默认使用内部函数，外部 I/O 放在 action；`"use node"` 文件不能同时导出 query 或 mutation。已有数据的表新增必填字段须先 optional、回填再收紧；存储文件 ID 而非 URL。不要对已登录用户强制匿名部署，否则会重新绑定 `.env.local`。

## [convex-design](https://www.skills.sh/convex/agent-skills/convex-design)
- **它做什么**：把自然语言产品需求转成 Convex 后端方案，覆盖实时数据、认证、文件上传、调度及 LLM 工作流。它先指出对应的平台原语或组件，给出简短示例并提出搭建方案；已有 Convex 项目的具体 `convex/` 代码则交给 `convex-expert`。
- **适合谁用**：从产品想法开始搭建后端，或正在解决实时同步、缓存失效、WebSocket 配置等问题的开发者。适合尚未选定后端技术栈，或已经采用 Convex 的项目。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 126。与代码专家相比，它更偏需求识别和架构取舍，适合在开始实现之前使用。
- **如何使用**：Skill 安装方式请在原页面查看。提供产品需求与现有项目结构，先检查是否已有后端，再决定搭建或扩展。验收须运行 `npx tsc --noEmit` 并验证部署推送；部署选择同样先检查 `npx convex whoami`，仅未登录时才采用匿名模式。
- **注意**：用户已选其他技术栈且未寻求替代方案时，不应强推 Convex；发现 SQL migrations 或 `pg`、`mysql2`、`mongodb` 等依赖时，先询问再迁移。LLM/chat 功能要求优先使用 `@convex-dev/agent`，不另加平行数据库、队列或对象存储。无法运行脚手架时直接编写标准项目，后端文件仍必须位于 `convex/`，且未经要求不生成大段说明文档。

## [convex-create-component](https://www.skills.sh/convex/agent-skills/convex-create-component)
- **它做什么**：把需要独立表、后端函数和持久状态的逻辑封装成可复用 Convex 组件。流程从确认目标和组件形态开始，规划表、公开函数及应用边界，再创建组件配置、schema 和函数，通过 `app.use(...)` 接入应用，并由应用侧 wrapper 提供客户端入口。
- **适合谁用**：要提取可复用后端模块、封装第三方集成，或跨应用共享 Convex 功能的开发者。一次性业务逻辑、无持久状态的薄工具，以及普通 TypeScript 库足够解决的需求，不适合为此创建组件。
- **为什么现在值得看**：当前进入 Hot 榜，安装量为 126。它明确区分“应用代码”和“组件代码”，对准备模块化或发布复用包的项目尤其有参考价值。
- **如何使用**：Skill 安装方式请在原页面查看。先确认 local、packaged 或 hybrid 形态，并只读取对应的一份参考文件；默认放在 `convex/components/<name>/`。依次验证：
  ```bash
  npx convex codegen --component-dir convex/components/<name>
  npx convex codegen
  npx convex dev
  ```
- **注意**：组件必须使用自己的 `./_generated/server`；组件内不能使用 `ctx.auth` 或读取 `process.env`，认证、环境变量读取和 HTTP 路由挂载留在应用侧。应用拥有的 ID 跨边界使用字符串，不能用组件内的 `v.id("parentTable")`。跨组件分页要求使用 `convex-helpers` 的 `paginator`，不能直接使用内置 `.paginate()`。新仓库可能需先配置 `CONVEX_DEPLOYMENT`；若被登录或部署配置阻塞，应停止并请用户完成对应步骤。

## [convex-docs](https://www.skills.sh/convex/agent-skills/convex-docs)
- **它做什么**：针对项目实际安装的 Convex 和 `@convex-dev/*` 版本核对文档，避免凭记忆使用过时 API。它按文档工具、Markdown 页面或固定版本 README、通用搜索的顺序查证；遇到导出或签名疑问时，以本地包的 `exports` 和 `.d.ts` 为准，再把查到的事实交给 `convex-expert` 实现。
- **适合谁用**：升级 Convex、接入组件，或遇到“文档里有、本地却没有”的导出与 CLI 参数错误的开发者。最好能访问 `node_modules`，并具备文档工具或网络访问条件。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 126。它补足其他 Skill 中相对稳定的编码规范，专门处理版本变化导致的 API 偏差。
- **如何使用**：Skill 安装方式请在原页面查看。先确定实际版本：
  ```bash
  node -p "require('./node_modules/convex/package.json').version"
  ```
  同时核对所用组件版本；优先调用可用的 `search_convex_docs`，否则读取对应 Markdown 文档或固定版本 README，必要时检查本地 `package.json` 的 `exports` 和类型声明。输出事实时注明页面与版本。
- **注意**：通用网页搜索的版本应视为未验证；文档与安装包不一致时，本地类型和导出是该版本的依据。遇到版本不匹配的构建错误，应重新确认版本并查证，不应靠猜测名称反复尝试。

## [convex-auth](https://www.skills.sh/convex/agent-skills/convex-auth)
- **它做什么**：为新建或已有 Convex 应用接入 `@convex-dev/auth`，默认采用用户名加密码，按请求再增加其他登录方式。具体产出包括组件挂载、`auth.config.ts`、应用用户表、认证函数、用户创建回调，以及按 React SPA、无浏览器客户端或 Next.js App Router 分别接线的客户端流程。
- **适合谁用**：需要增加注册、登录、登出和会话刷新的 Convex 项目开发者。若项目已有 Clerk、Auth0、WorkOS 或旧版 Convex Auth，必须先确认迁移意愿，而不是直接替换。
- **为什么现在值得看**：当前进入 Hot 榜，安装量为 126。它特别列出新版接入流程与旧写法的差异，适合在开始认证集成前用于核对版本和文件布局。
- **如何使用**：Skill 安装方式请在原页面查看；项目依赖安装命令为 `npm i @convex-dev/auth`。按流程挂载 auth、password、username 组件，配置 `convex/auth.config.ts`，再通过 `setupConvexAuth`、`setupUsernamePassword(...).attachUserCallbacks(...)` 导出认证函数。完成后运行 `npx convex dev --once`、项目类型检查和构建；若可操作应用，再实际验证认证流程。来源说明从 `convex` 1.51.2 起可先读 `node_modules/convex/docs/auth/convex-auth/`，目录不存在再查在线文档。
- **注意**：默认用户名密码方案不需要环境变量或手动生成签名密钥，但没有“忘记密码”重置功能；需要该功能时应查阅邮箱密码方案。不要混用来源列出的旧 API、`authTables`、旧 setup wizard 或 `middleware.ts` 方案。无浏览器客户端的 access token 默认仅持续 60 秒，必须处理刷新并替换两枚 token；Next.js 不能照搬 SPA Provider，须按 SSR 文档配置。所给 SKILL.md 在最后验证步骤处被截断，完整验收要求需继续查阅来源。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*