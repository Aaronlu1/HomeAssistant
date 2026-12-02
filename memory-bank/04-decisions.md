# 04 · 决策记录（ADR）

> 最后更新：2026-12-02
> 格式：背景 → 选项 → 决定 → 后果 → 复审日期
> 状态：proposed / accepted / rejected / superseded / deferred

## 决策索引

| ID | 标题 | 状态 | 日期 | 复审 |
|---|---|---|---|---|
| D-001 | 安装类型 | superseded（被 D-008 取代） | 2026-12-02 | — |
| D-002 | Zigbee 方案 | proposed | 2026-12-02 | 购买协调器前 |
| D-003 | 启动存储 | accepted | 2026-12-02 | 2027-03 |
| D-004 | 备份策略 | proposed | 2026-12-02 | 安装后 |
| D-005 | 远程访问 | proposed | 2026-12-02 | 安装后 |
| D-006 | 命名规范 | proposed | 2026-12-02 | 首个设备接入前 |
| D-007 | Telink/zigpy 实验范围 | deferred | 2026-12-02 | 另行评估 |
| D-008 | Pi 4 空系统专用：改用 HAOS | accepted | 2026-12-02 | 安装后 |

---

## D-001 安装类型

- **状态**：superseded（被 D-008 取代）
- **日期**：2026-12-02
- **背景**：Pi 4B 4GB 在手；最初假设 Pi 4 上有需要保留的 Linux 环境。
- **选项**：
  1. HAOS 裸机（整机专用，会清空现有 Linux）
  2. HA Container（保留现有 Linux）✅
  3. x86 Linux 服务器上的 HAOS 虚拟机（不适用）
- **决定**：保留 Pi 4 现有 Linux，使用 **HA Container（Docker）**。
- **后果**：
  - 无 Supervisor / 加载项；Mosquitto、Zigbee2MQTT 等以独立容器运行。
  - Core 备份用 Backup 集成；额外备份 compose 与数据卷。
  - 必须使用 64 位 Linux；32 位 `armv7l` 不可行。
  - 若后续 Pi 4 改为 HA 专用，可重新评估迁移 HAOS。
- **复审**：安装前做 64 位/资源预检；若预检不通过，重新评估 HAOS。
- **修订**：2026-12-02 确认 Pi 4 为空系统、只跑 HA，改用 HAOS，见 D-008。

## D-002 Zigbee 方案

- **状态**：proposed
- **日期**：2026-12-02
- **背景**：用户倾向 Telink Zigbee 设备；协调器尚未购买；曾讨论 zigpy-telink 与 MQTT 方案，但暂缓。
- **选项**：
  1. 受支持协调器（如 Sonoff ZBDongle-P）+ ZHA/Z2M
  2. Telink 协调器 + 自研 zigpy-telink / MQTT 网关
- **决定**：待定；当前 HA 搭建不阻塞。
- **后果**：决定后补 [02-architecture](02-architecture.md) 的 Zigbee 段。
- **复审**：购买协调器前。

## D-003 启动存储

- **状态**：accepted
- **日期**：2026-12-02
- **背景**：用户当前只有 microSD，没有 SSD。
- **决定**：先用高耐久 A2 microSD 启动；后续可迁移到 USB SSD。
- **后果**：必须做好备份与 SD 寿命管理；迁移路径记录在 [05-runbooks](05-runbooks.md)。
- **复审**：2027-03 或 SD 出现 I/O 错误时。

## D-004 备份策略

- **状态**：proposed
- **背景**：SD 启动，单点故障风险高。
- **选项**：本地 + NAS；本地 + 网盘；仅本地。
- **决定**：待定；目标为"异地 + 可恢复演练"。
- **复审**：安装后。

## D-005 远程访问

- **状态**：proposed
- **选项**：Tailscale / Nabu Casa / 反向代理 + TLS / 不启用。
- **决定**：待定；红线是不直接暴露 8123 到公网。
- **复审**：安装后。

## D-006 命名规范

- **状态**：proposed
- **决定**：提议 `domain.area_device_function`，见 [03-inventory](03-inventory.md#命名规范提议)。
- **复审**：首个设备接入前。

## D-007 Telink/zigpy 实验范围

- **状态**：deferred
- **决定**：暂不纳入 HA 记忆库；如启动，单独放 `experiments/`，避免污染家用系统记忆。
- **复审**：用户重新启动该议题时。

## D-008 Pi 4 空系统专用：改用 HAOS

- **状态**：accepted
- **日期**：2026-12-02
- **背景**：确认 Pi 4 上是空系统，只打算跑 HA；此前基于"保留现有 Linux"的假设选了 Container（D-001）。
- **选项**：
  1. HAOS 裸机 ✅
  2. HA Container（保留 Linux）
- **决定**：Pi 4 专用，裸机安装 **HAOS**（`haos_rpi4-64`）。
- **理由**：官方推荐；Supervisor/加载项、一键更新、完整备份与恢复；无需自己维护 OS/Docker。
- **后果**：
  - SD 卡会被清空；空系统无数据损失。
  - 使用 HAOS 的备份/恢复与加载项生态。
  - Zigbee 后续用 ZHA 或 Zigbee2MQTT 加载项。
- **复审**：安装完成后复核资源与备份。

---

新决策使用 [templates/decision.md](templates/decision.md)。
