# AI Skills 新上榜日报 2027-01-02

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2027-01-02 02:22 UTC

---

# AI Skills 新上榜｜2027-01-02

**今日发现**：本期 5 个首次进入本日报的 Skill 均同时出现在 Trending（24 小时趋势）和 Hot（小时爆发）榜，集中于 Rust 后端与 Solana 链上开发。它们共同强调“先运行只读工作区诊断，再修改代码、补测试、执行严格验证”，更适合作为 AI 编码代理的工程规范与检查流程，而非开箱即用的业务组件。

## [rust](https://www.skills.sh/stuccodukehunt/rs-axum-patterns/rust)
- **它做什么**：指导构建无 panic 边界解析的 Rust 后端领域模块，用经验证的 newtype、`TryFrom` 和结构化错误枚举表达领域约束。针对金额、配额与计数运算，要求采用受检或饱和整数算术，并通过借用、容量预分配及 Clippy 门禁改善实现质量。实际产出包括领域类型、错误处理、边界测试和工作区检查结果。
- **适合谁用**：开发或重构 Rust 后端、账本、金额及配额引擎的开发者，以及辅助审查这些代码的 AI 编码代理。前置条件是已有 Rust/Cargo 工作区，并能使用 Node.js 运行附带诊断脚本。
- **为什么现在值得看**：同时进入 Trending 与 Hot，显示它在两个时间窗口内都有热度信号；给定安装量为 **1,845**，并非今日新增。值得关注的是它将领域建模规范与可执行的基线检查结合起来。
- **如何使用**：给定资料未提供安装命令，**请在原页面查看安装方式**。安装后，从项目根目录先运行：
  ```bash
  node .agents/skills/rust/scripts/check-rust.mjs --json
  ```
  检查 edition、`rust-version`、workspace lint 和领域错误模块，再修改代码并补充正常、边界及失败路径测试。提交前执行：
  ```bash
  node .agents/skills/rust/scripts/check-rust.mjs --strict
  cargo clippy --workspace --all-targets -- -D warnings
  cargo test --workspace
  cargo audit
  ```
- **注意**：对外部或运行时数据禁止使用 `.unwrap()`、`.expect()` 和未经检查的切片索引；不得持有 `std::sync::Mutex` 锁跨越 `.await` 或阻塞 I/O。凭证包装类型应自定义 `Debug` 脱敏；上述验证需要相应 Rust 工具链及 `cargo audit` 命令可用。`--strict` 在指定基线检查失败时返回退出码 1，不应据此推导整个项目已通过安全审计。

## [tokio](https://www.skills.sh/stuccodukehunt/rs-axum-patterns/tokio)
- **它做什么**：指导设计 Tokio 异步工作池和任务监督器，用 `JoinSet` 或 `TaskTracker` 管理后台任务，以有界通道和 `Semaphore` 控制并发与背压。结合 `CancellationToken`、`select!`、单项超时及限时排空，组织可观察、可收尾的任务生命周期。实际产出包括任务池、成功／失败／超时统计，以及关闭流程和相关测试。
- **适合谁用**：维护异步服务、批处理流水线或后台任务系统的 Rust 开发者，尤其适合排查执行器阻塞、锁等待和脱离管理的任务。需有 Tokio 工作区；示例使用 `tokio` 与 `tokio_util::sync::CancellationToken`。
- **为什么现在值得看**：同时进入 Trending 与 Hot，给定安装量为 **1,845**，不是当日增长量。其关注点是任务所有权、限流和退出顺序，适合已有异步服务的架构梳理。
- **如何使用**：给定资料未提供安装命令，**请在原页面查看安装方式**。修改前先执行：
  ```bash
  node .agents/skills/tokio/scripts/check-tokio.mjs --json
  ```
  检查任务生成方式、通道容量、跨 `.await` 的锁作用域和信号关闭路径；按架构规则修改并补充确定性测试，最后执行：
  ```bash
  node .agents/skills/tokio/scripts/check-tokio.mjs --strict
  ```
- **注意**：需要 Node.js 运行诊断脚本。规范要求生成任务前取得并发许可，并逐个审查 `select!` 分支的取消安全性；不能仅凭使用了 `Semaphore` 就认定背压完整。同步 I/O 和重 CPU 工作应移至 `spawn_blocking` 或专用 Rayon 池；关闭顺序应为停止接收、广播取消、限时排空，超时后再中止任务。附带示例与文字规范存在细节差异，不宜直接视为全部规则的完整实现。

## [axum](https://www.skills.sh/stuccodukehunt/rs-axum-patterns/axum)
- **它做什么**：面向 Axum 0.8 HTTP 服务，规范 `State<Arc<AppState>>`、路径与请求体提取器，以及 Tower 中间件的组合方式。通过统一的 `ApiError`／`IntoResponse` 映射状态码与 JSON 错误，并组织请求体限制、超时、并发限制和优雅关闭。还指导使用 `tower::ServiceExt::oneshot` 在不绑定 TCP 端口的情况下测试路由。
- **适合谁用**：构建或维护 Axum 0.8 API 的 Rust 后端开发者，典型场景包括新增端点、统一错误响应和整理中间件顺序。需有 Axum/Tower 项目；示例还涉及 Tokio、`tower-http`、Serde 和 `serde_json`。
- **为什么现在值得看**：同时进入 Trending 与 Hot，给定安装量为 **1,845**。相较泛化的 Web 开发建议，它明确覆盖 Axum 0.8 路径语法、提取器顺序和中间件错误适配，便于用于代码审查。
- **如何使用**：给定资料未提供安装命令，**请在原页面查看安装方式**。新增端点前先运行：
  ```bash
  node .agents/skills/axum/scripts/check-axum.mjs --json
  ```
  核对 Axum/Tower 版本、中间件层叠顺序和错误映射，补充正常、边界及失败路径测试，再执行：
  ```bash
  node .agents/skills/axum/scripts/check-axum.mjs --strict
  ```
- **注意**：诊断脚本依赖 Node.js；消费请求体的提取器必须放在参数列表最后，路径参数采用 `{id}` 而不是旧式 `:id`。使用可失败的 Tower 层时，规范要求配置 `HandleErrorLayer`；处理器内的同步重活应移至 `spawn_blocking`。示例仅展示部分要求，例如没有完整呈现并发限制和 Unix `SIGTERM` 处理，落地时应对照规范补齐。

## [anchor](https://www.skills.sh/wishsnaildevastate/solana-anchor-guides/anchor)
- **它做什么**：指导使用 Anchor 编写 Solana 程序，将签名者、账户关联、mint 与 authority 等约束声明在 `#[derive(Accounts)]` 中。围绕规范 PDA bump、`InitSpace`、受检算术和 SPL `transfer_checked` CPI，组织托管金库的初始化、退款与关闭流程。实际产出包括账户结构、指令实现、状态空间配置和租金回收逻辑。
- **适合谁用**：开发 Anchor 合约、代币托管或 Token-2022 金库的 Rust 开发者。前置条件是 Anchor 工作区；来源明确使用 `anchor_lang` 和 `anchor_spl::token_interface`，并检查 `Anchor.toml` 与 Cargo 配置。
- **为什么现在值得看**：同时进入 Trending 与 Hot，给定安装量为 **1,831**，不代表今日新增。它把账户约束、CPI 与关闭账户的检查集中到一套流程中，适合在新增或审查资金相关指令时参考。
- **如何使用**：给定资料未提供安装命令，**请在原页面查看安装方式**。先运行：
  ```bash
  node .agents/skills/anchor/scripts/check-anchor.mjs --json
  ```
  检查账户结构、PDA seeds、代币接口约束和 release 溢出设置，修改后补充确定性测试，并执行：
  ```bash
  node .agents/skills/anchor/scripts/check-anchor.mjs --strict
  ```
- **注意**：脚本需要 Node.js；规范要求 release 配置启用 `overflow-checks = true`，余额和费用计算采用受检算术。账户空间按 `8 + State::INIT_SPACE` 分配，PDA 使用带领域区分的 seeds 并保存规范 bump；不可信 `AccountInfo` 必须显式检查 owner 与 discriminator。代币转账使用 `transfer_checked` 并传入 mint 的 decimals；清空金库后通过 CPI 关闭代币账户，再按约束关闭状态账户。示例不构成安全审计结论。

## [solana](https://www.skills.sh/wishsnaildevastate/solana-anchor-guides/solana)
- **它做什么**：面向原生 Rust Solana 程序，指导显式验证账户签名、可写性、owner、PDA 地址及 CPI 目标程序，并使用受检算术修改余额。除链上指令外，还覆盖交易模拟、计算单元预算、优先费和区块哈希有效期管理。实际产出包括原生指令处理器、Token-2022 CPI，以及交易发送与重广播流程。
- **适合谁用**：直接使用 `solana_program`、账户迭代器和 `invoke_signed` 的开发者，适合原生金库程序、账户校验审查和交易发送流程优化。需有 Rust/Solana 项目；示例使用 `spl_token_2022`，交易模拟与广播流程需要 RPC。
- **为什么现在值得看**：同时进入 Trending 与 Hot，给定安装量为 **1,831**。它与 Anchor 条目形成区分：重点是原生账户校验和 CPI 实现，并将链上计算资源与客户端交易可靠性纳入同一工作流。
- **如何使用**：给定资料未提供安装命令，**请在原页面查看安装方式**。修改前运行：
  ```bash
  node .agents/skills/solana/scripts/check-solana.mjs --json
  ```
  审查账户布局、PDA seeds、签名／owner 断言和 CPI 目标检查，补充测试后执行：
  ```bash
  node .agents/skills/solana/scripts/check-solana.mjs --strict
  ```
  交易侧按来源流程先调用 `simulateTransaction` 测量计算量，再设置计算单元上限与价格；获取 `confirmed` 的 `getLatestBlockhash` 并保存 `lastValidBlockHeight`。
- **注意**：脚本依赖 Node.js，release 配置要求 `overflow-checks = true`。来源提醒链上代码注意 32 KiB 堆和 4 KiB 栈帧限制，避免大量 `Vec`／`String` 分配；账户创建需满足 `Rent::get()?.minimum_balance(space)`。重广播应使用同一笔已签名交易，直到确认或区块高度过期，而不是反复重签转账。示例的 CPI 目标限定为 Token-2022，不能直接视作任意代币程序的通用实现。

---

**共通使用说明**：以上命令均采用 `.agents/skills/` 路径；若安装在 `.claude/skills/`、`.cursor/skills/` 或全局目录，应使用来源所述的对应脚本路径。五个检查器均提供 `--schema` 查看清单与命中诊断、`--cwd <dir>` 指定工作区；完成修改后还应对照各自的 `references/verification-checklist.md`。本文仅依据给定 SKILL.md 提炼，未实际运行脚本或验证示例。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*