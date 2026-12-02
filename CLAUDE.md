# Home Assistant 项目记忆入口

> 这个文件是 AI/协作者的入口。每次会话开始先读它，再按顺序读 `memory-bank/`。
> 最后更新：2026-12-02

## 项目一句话

基于 Raspberry Pi 4 Model B（4 GB）的家庭自动化系统。当前处于**规划/选型阶段**，HA 尚未安装。

## 每次会话开始，按顺序读取

1. `memory-bank/00-index.md` — 记忆地图与新鲜度
2. `memory-bank/01-environment.md` — 硬件、系统、网络、存储
3. `memory-bank/02-architecture.md` — 拓扑、集成、加载项
4. `memory-bank/06-progress.md` — 当前阶段、下一步、阻塞
5. 按任务追加读取：
   - 设备/实体 → `memory-bank/03-inventory.md`
   - 架构/选型 → `memory-bank/04-decisions.md`
   - 操作/迁移/排障 → `memory-bank/05-runbooks.md`
   - 故障 → `memory-bank/07-issues.md`
   - 远程/密钥 → `memory-bank/08-security.md`

回复时声明：我基于哪些记忆文件、最后更新日期是多少。

## 真相优先级

实时系统 > 配置文件 > `memory-bank/` > 推测

冲突时：先核对实时系统，再更新记忆；不要用记忆覆盖现实。

## 操作红线

- 改配置前：备份/快照，并在 `memory-bank/09-changelog.md` 写清回滚点。
- 改 YAML 前：先做配置检查（HAOS: `ha core check`；Container: `docker exec homeassistant hass --script check_config -c /config`）。
- 不手动编辑 `.storage`。
- 不把密钥、令牌、密码写进记忆；只登记位置和轮换日期。
- 不重命名 `entity_id` 而不检查自动化、仪表盘、脚本、场景。
- 破坏性操作（删除设备、恢复备份、重装系统）必须先确认。
- 不把 HA 配置真相复制进记忆；记忆只记"为什么、在哪、影响面"。

## 任务结束必须更新

- `memory-bank/06-progress.md`：做了什么、验证结果、下一步。
- `memory-bank/09-changelog.md`：追加一条变更记录。
- 涉及决策/设备/问题/安全时，更新对应文件。
- 未验证的内容标记 `assumed`，不要写成 `verified`。

## 记忆维护规则

- 每条事实带 `最后核对` 日期和 `verified/assumed` 置信度。
- 单文件控制在 300 行以内；超了拆分。
- 引用配置时写路径或实体 ID，不贴大段 YAML。
- 每季度或大版本升级后，复核 `01-environment` 和 `02-architecture`。
- 记忆腐烂时直接改，不要保留过期版本；历史看 `09-changelog`。

## 语言

中文为主，技术术语保留英文（ZHA、Zigbee2MQTT、Supervisor、entity_id 等）。

## 目录

- `memory-bank/` — 项目记忆
- `memory-bank/templates/` — 设备、决策、变更模板
