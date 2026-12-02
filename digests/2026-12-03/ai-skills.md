# AI Skills 新上榜日报 2026-12-03

> 数据来源: skills.sh Trending + Hot（仅首次发现的 Skill） | 新发现: 5 个 | 生成时间: 2026-12-02 17:16 UTC

---

今日发现：2026-12-03 的 5 个首次收录条目均来自 Hot（小时爆发）榜，方向集中在前端布局稳定性排查，以及华为云部署与运维自动化。以下安装量均为所给榜单快照中的数值，**不代表今日新增安装量**；具体能力与限制优先依据所附 SKILL.md。

## [fix-layout-shift](https://www.skills.sh/emilkowalski/skills/fix-layout-shift)
- **它做什么**：排查字体、图片、异步数据到达，以及表单报错、按钮文案变化等交互引起的布局偏移。工作流从梳理路由和主要操作开始，在慢网、禁用缓存的手机与桌面宽度下录制，按根因分组并修改共享组件。产出包括偏移报告、修复位置 `file:line`、逐页 CLS 前后对比和并排视频，而不只是一个评分。
- **适合谁用**：前端开发者、设计工程师，以及遇到“按钮点击前突然移动”“加载时页面跳动”的团队。需要能运行应用；涉及登录页面时，应准备已有会话或由用户自行登录。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 **36**。它不仅检查首屏加载，还覆盖计数更新、弹窗滚动条、延迟横幅等容易漏掉的交互后偏移。
- **如何使用**：请在原页面查看安装方式。将附带的 `scripts/shifts.cjs` 复制到项目旁，配置路由与流程、启动应用后执行：
  ```bash
  npm i -D playwright-core
  npx playwright-core install ffmpeg
  node shifts.cjs run shifts.config.cjs before
  # 修复后使用相同配置
  node shifts.cjs run shifts.config.cjs after
  node shifts.cjs compare before after
  ```
  报告位于 `out/layout-shift/before/report.md`，对比视频位于 `out/layout-shift/compare/`。只想审计可使用 `audit only`，不应用修复。
- **注意**：必须以 Slow 4G 或更慢网络、关闭缓存，分别测试 **390px / 1440px**；脚本还对手机场景施加 4 倍 CPU 降速。不能靠隐藏、淡入或延迟渲染掩盖偏移；测量 API 存在盲区，必须观看视频。用户自行登录后保存的 `storageState` 文件须加入 gitignore，Skill 不应接触密码；它也不负责视觉润色或动画性能调优。

## [huawei-cloud-openviking-embedding-switch](https://www.skills.sh/huaweicloud/huaweicloud-skills/huawei-cloud-openviking-embedding-switch)
- **它做什么**：将 OpenViking 的 embedding 模型切换到本地 llama-server 或 OpenAI 兼容向量端点。先读取配置、探测端点实际输出维度，再备份并修改 `ov.conf`；维度不一致时删除不兼容索引，并在沙箱内重启服务。最后检查健康状态、新 PID、集合维度及启动日志，失败时恢复配置备份。
- **适合谁用**：在 job-env-manager 管理的 bwrap 环境中运行 OpenViking、需要更换向量模型或处理 `EmbeddingRebuildRequiredError` 的开发者。前提是 OpenViking 环境已运行、目标 embedding 端点可达；本地 llama-server 须启用 `--embeddings`。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 **12**。它针对的不是单纯修改模型名，而是维度变更、索引重建和沙箱重启这一整条容易出错的运维流程。
- **如何使用**：请在原页面查看安装方式。先检查管理服务中的环境状态，再运行附带脚本：
  ```bash
  curl -s http://127.0.0.1:8090/api/v1/envs/openviking \
    | python3 -c "import sys,json; print(json.load(sys.stdin)['state'])"

  bash scripts/switch-embedding-model.sh <model_name> <llama_port> <dimension>

  curl -s http://127.0.0.1:1933/health \
    | python3 -c "import sys,json; assert json.load(sys.stdin)['healthy']; print('OK')"
  ```
  脚本会按端点实际输出纠正维度；验收还应确认 `collection_meta.json` 中的 `Dimension` 与目标一致。
- **注意**：依赖本地 `:8090` 的 job-env-manager、`curl`、`python3`，不需要华为云 AK/SK 或 IAM 权限。不得直接在宿主机启动 `openviking-server`，也不得使用环境 `stop/start` 重启，因为 `start.sh` 会覆盖配置。**维度变化必须删除并重建 `vectordb/context`**；保留旧数据需先备份。文档所述自动回滚是恢复 `ov.conf.bak`，不能据此认为已删除索引也会恢复。

## [huawei-cloud-obs-website-host](https://www.skills.sh/huaweicloud/huaweicloud-skills/huawei-cloud-obs-website-host)
- **它做什么**：为已有 OBS 桶启用或修复静态网站托管，设置首页、错误页，并绑定自定义域名。通过 Python SDK 实际执行 `setBucketWebsite` 和 `setBucketCustomDomain`，用户明确要求时还可修改华为云 DNS。验收关注网站端点能否匿名访问首页、缺失路径响应是否正确，以及自定义域名解析是否生效。
- **适合谁用**：已经上传静态站点文件，希望发布网站或排查 403、404、DNS 问题的开发者。需提供区域、桶名和自定义域名；本次若要改华为云 DNS，还需指定对应 zone。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 **12**。它把网站配置、域名绑定和可选 DNS 操作纳入同一流程，并明确区分 OBS 网站端点与普通桶 API 端点。
- **如何使用**：请在原页面查看安装方式。给出的依赖安装命令为：
  ```bash
  pip install esdk-obs-python
  ```
  启用、修复或修改托管时使用 `scripts/set_obs_website_sdk.py`，验证使用 `scripts/verify_obs_website.py`。所附资料未展示完整调用参数，应先审阅脚本；凭据来源告知及用户授权完成后，再执行写操作。
- **注意**：依赖 **Python 3.10+**、OBS SDK、`obsutil` 及云凭据；管理华为云 DNS 时才需要 `hcloud`。凭据读取优先级为 CLI 参数、`HW_ACCESS_KEY/HW_SECRET_KEY/HW_SECURITY_TOKEN`、`~/.obsutilconfig`，检查只能报告是否存在，不能输出值。按该 Skill 的要求，**自定义域名是继续配置的前提**；仅中国大陆部署要求确认 ICP 备案。它不上传、删除或修改桶内对象；配置可能影响线上流量并使内容公开可达，必须先确认桶、域名和可选 DNS zone 的授权。

## [huawei-cloud-cci-instance-management](https://www.skills.sh/huaweicloud/huaweicloud-skills/huawei-cloud-cci-instance-management)
- **它做什么**：使用 hcloud CLI 管理 CCI 的 Namespace、Network、Deployment、StatefulSet、Pod 和 EIPPool。标准流程是创建带 flavor 注解的命名空间、配置网络、部署负载，再查询状态、日志等信息并按顺序清理。对 CLI 无法表达的带点注解键，使用附带 Python helper 调用 API。
- **适合谁用**：希望通过命令行部署和排障 CCI 无服务器容器的开发者、运维人员。需有可用云凭据及相应权限；VPC、子网和安全组本身的创建不在该 Skill 范围内。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 **12**。文档特别记录了网络注解与 GPU Namespace 的 CLI 限制，可帮助避免“命令执行后实际资源类型不符”的问题。
- **如何使用**：请在原页面查看安装方式。先验证 CLI 与凭据状态，每次构造操作前查询帮助：
  ```bash
  hcloud version
  hcloud configure list
  hcloud CCI <Operation> --help
  ```
  网络创建必须使用 `scripts/cci_network_helper.py`；GPU Namespace 同样要通过 helper 创建并读回确认：
  ```bash
  python scripts/cci_network_helper.py create-namespace \
    --name=<ns> --flavor=gpu-accelerated --region=<region>
  hcloud CCI readCoreV1Namespace --name=<ns>
  ```
- **注意**：要求 **hcloud ≥ 7.2.2**。helper 使用独立的 `HW_ACCESS_KEY/HW_SECRET_KEY`，与 CLI 的 profile 或 `HUAWEI_CLOUD_AK/HUAWEI_CLOUD_SK` 并非同一凭据来源。资源 `limits` 必须等于 `requests`，先建 Network 再建工作负载，VPC 子网不得使用 `10.247.0.0/16`。所有破坏性操作及计费创建均须先预览命令、风险和费用，再获明确确认；EIPPool 会产生持续费用。删除 Namespace 会级联删除资源；不支持 kubectl，也不管理一般 Service、Ingress、Secret 等对象的写入，PVC 仅有 StatefulSet 删除后的确认式清理例外。

## [huawei-cloud-functiongraph-trigger-create](https://www.skills.sh/huaweicloud/huaweicloud-skills/huawei-cloud-functiongraph-trigger-create)
- **它做什么**：为已有 FunctionGraph 函数创建两类触发器：使用 Quartz Cron 或固定 Rate 的 TIMER，以及响应 OBS 对象创建、删除事件的 OBS 触发器。脚本先检查凭据、通过 `ShowFunctionConfig` 确认函数存在，再校验参数并创建。成功输出触发器 ID、类型、启用状态等 JSON 信息；上传后的脱敏、缩略图或扫描逻辑仍由目标函数实现。
- **适合谁用**：需要定时运行云函数，或通过文件上传、删除事件启动处理流程的开发者。要求函数已存在；OBS 场景还要求桶与函数同区域，且函数已获读取桶的授权。
- **为什么现在值得看**：当前位于 Hot 榜，安装量为 **12**。同一脚本覆盖定时任务与对象事件两种入口，OBS 前后缀过滤可缩小触发范围、减少函数调用。
- **如何使用**：请在原页面查看安装方式。安装 SDK：
  ```bash
  pip install huaweicloudsdkfunctiongraph
  ```
  配置 `HUAWEI_AK`、`HUAWEI_SK`、`HUAWEI_REGION`、`HUAWEI_PROJECT_ID` 后，例如创建每 5 分钟运行的触发器：
  ```bash
  python3 scripts/create_trigger.py \
    --function-urn "<function-urn>" \
    --name "every-5min" \
    --schedule "5m" \
    --schedule-type "Rate"
  ```
  OBS 场景改用 `--trigger-type OBS --bucket "<bucket>" --events "ObjectCreated:*" --status ACTIVE`，可追加 `--prefix`、`--suffix`。检查返回 JSON，也可在控制台函数详情的“触发器”页确认。
- **注意**：依赖 **Python 3.9+** 及 FunctionGraph SDK；缺少 AK/SK 时会在调用 API 前退出。**只支持创建 TIMER 和 OBS**，不支持查询、更新、删除或启停已有触发器；同函数同名重复创建会报 `TriggerAlreadyExists`，不是覆盖更新。Cron 使用 6～7 字段的 Quartz 格式，脚本仅支持文档列出的语法子集；OBS 触发器须为 `ACTIVE`，创建后不能禁用，事件源桶也不能更换。

---
*本日报由 [agents-radar](https://github.com/leisure3318/agents-radar) 自动生成。*