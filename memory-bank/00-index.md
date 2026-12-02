# 00 · 记忆地图

> 最后更新：2026-12-02
> 当前阶段：规划/选型（HA 尚未安装）

## 文件职责

| 文件 | 记什么 | 何时读 | 何时写 |
|---|---|---|---|
| [01-environment](01-environment.md) | 硬件、安装类型、系统版本、网络、存储、备份位置 | 每次 | 环境/版本变化 |
| [02-architecture](02-architecture.md) | 拓扑、集成、加载项/容器、Zigbee/MQTT、数据流 | 每次/架构任务 | 集成变化 |
| [03-inventory](03-inventory.md) | 设备、实体、区域、命名规范、自动化、仪表盘 | 设备任务 | 设备/命名变化 |
| [04-decisions](04-decisions.md) | ADR 决策记录 | 架构/争议 | 新决策 |
| [05-runbooks](05-runbooks.md) | 备份/恢复/更新/加设备/排障/迁移/回滚 | 操作前 | 流程变化 |
| [06-progress](06-progress.md) | 当前目标、进行中、下一步、阻塞 | 每次 | 每次任务结束 |
| [07-issues](07-issues.md) | 已知问题、事件、workaround | 排障 | 新问题/解决 |
| [08-security](08-security.md) | 密钥位置、令牌清单、暴露面、轮换 | 安全/远程任务 | 安全变化 |
| [09-changelog](09-changelog.md) | 追加式变更日志 | 回溯/回滚 | 每次变更 |
| [templates/](templates/) | 设备/决策/变更模板 | 新建条目 | — |

## 当前阶段

- 阶段：安装准备（HAOS）
- HA：未安装
- 已定：Pi 4 专用 + HAOS（D-008）
- 待决：SD/电源/散热就绪、Zigbee 方案
- 详见 [06-progress](06-progress.md)

## 新鲜度

| 文件 | 最后核对 | 置信度 |
|---|---|---|
| 01-environment | 2026-12-02 | 部分 verified，多项 assumed |
| 02-architecture | 2026-12-02 | draft |
| 03-inventory | 2026-12-02 | 空 |
| 04-decisions | 2026-12-02 | D-001 superseded；D-003/D-008 accepted |
| 05-runbooks | 2026-12-02 | 骨架 |
| 06-progress | 2026-12-02 | verified |
| 07-issues | 2026-12-02 | 空 |
| 08-security | 2026-12-02 | 空 |
| 09-changelog | 2026-12-02 | 1 条 |

## 读取顺序

`CLAUDE.md` → 本文件 → 01 → 02 → 06 → 按任务追加。

## 维护规则

- 结构变化时更新本文件。
- 不在此文件写具体配置或设备细节。
