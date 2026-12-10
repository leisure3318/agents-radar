# GitHub 商机 · 2026-12-10

筛选近期活跃的低星仓库和公开用户反馈。星数为采集时快照，试单方案用于验证付费意愿。

## 训练中自由切换动作的小范围定制

**仓库** · [gymcoach-app/gymcoach](https://github.com/gymcoach-app/gymcoach) · 208 ★

**用户痛点** · 训练流程强制按动作线性推进，休息时无法切换、增删或替换动作，导致循环训练、临时利用空闲器械和纠正误加动作受阻。目前只能在计划编辑器中预设超级组，但仅支持两个动作按固定 A1/A2 模式交替。 [Issue #542](https://github.com/gymcoach-app/gymcoach/issues/542)

**付费验证** · 向有上述训练习惯、愿意付费定制的 GymCoach 使用者试售。用包含三个动作的虚构训练计划，交付可安装的试验版本，先实现休息期间切换动作、保留各自动作状态及删除误加动作。试探价人民币 800 元，演示确认范围后收 30% 订金；买家在实际训练中完成跨动作切换、确认记录不丢失并支付尾款，视为验证成功。

## 数据库备份免长期密钥迁移服务

**仓库** · [components-web-app/components-web-app](https://github.com/components-web-app/components-web-app) · 18 ★

**用户痛点** · 数据库备份仍依赖长期服务账号密钥；Issue 明确指出 Cyber Essentials 会标记此类密钥，Google 的新组织默认禁止创建新密钥。媒体部分已经可以去掉密钥，但数据库备份尚未支持同样的方式。 [Issue #253](https://github.com/components-web-app/components-web-app/issues/253)

**付费验证** · 向使用该模板、需要消除数据库备份长期密钥的部署维护方试售。先用测试 GKE 命名空间、空白数据库和测试存储桶，交付独立备份身份、Workload Identity 配置、上传验证及回滚说明，不接触生产密钥或数据库内容。试探价人民币 1500 元，确认测试环境后收 30% 订金；买家在撤掉测试环境长期密钥后完成备份上传和恢复验证，并支付尾款，视为成功。

## 整机备份与恢复演练试单

**仓库** · [junkerderprovinz/bombvault](https://github.com/junkerderprovinz/bombvault) · 86 ★

**用户痛点** · 提问者希望备份并恢复 Linux 和 Windows 整机，目前使用不同应用和方法处理，包括只选择部分文件备份或启动 Live 系统，尚需依靠这些方式完成整机恢复需求。 [Issue #577](https://github.com/junkerderprovinz/bombvault/issues/577)

**付费验证** · 向提出整机恢复需求的 BombVault 使用者试售，先限定一个操作系统，不承诺一次覆盖所有发行版。以无私人数据的测试虚拟机为样本，交付一套可重复执行的整机备份、空盘恢复流程和演练记录，明确需要哪些外部工具。试探价人民币 1000 元，选定系统和验收条件后收 30% 订金；买家按交付步骤独立恢复测试机、成功启动并核对预置文件，随后付清尾款，视为验证成功。

## Bitwarden 验证码自动填充适配

**仓库** · [Max-Zit/backupzit](https://github.com/Max-Zit/backupzit) · 48 ★

**用户痛点** · BackupZit 的验证码输入框未被 Bitwarden 浏览器扩展自动识别，提问者目前每次都需要从 Bitwarden 手动复制 TOTP 验证码，再粘贴到 BackupZit。 [Issue #157](https://github.com/Max-Zit/backupzit/issues/157)

**付费验证** · 向使用 BackupZit 和 Bitwarden、希望消除手动复制步骤的部署维护者试售。用测试账号和临时生成的测试 TOTP 种子，交付验证码输入框兼容性补丁，并逐项验证出现验证码的页面和弹窗，不收集真实验证码或密钥。试探价人民币 300 元，确认浏览器及版本后收 100 元订金；买家在自己的环境中确认原先需要复制粘贴的流程可以自动填充，并支付尾款，视为验证成功。
