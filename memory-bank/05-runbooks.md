# 05 · 操作手册（Runbooks）

> 最后更新：2026-12-02
> 状态：骨架；安装类型确定后补全命令
> 每个 runbook 包含：前置条件 → 步骤 → 验证 → 回滚

## 通用安全规则

1. 操作前确认当前安装类型（HAOS / Container）。
2. 改配置前先备份，并在 [09-changelog](09-changelog.md) 记录回滚点。
3. 改 YAML 后先做配置检查，再重启。
4. 不手动编辑 `.storage`。
5. 破坏性操作先确认。

### 配置检查命令

- HAOS：`ha core check`
- Container：`docker exec homeassistant hass --script check_config -c /config`
- 查看日志：HAOS `ha core logs`；Container `docker compose logs -f homeassistant`

---

## RB-00 HAOS 安装前检查

### 前置条件

- Pi 4B 4GB、官方 5.1V/3A USB-C 电源、microSD ≥32GB（推荐 64GB 高耐久 A2）、读卡器、网线、散热。

### 步骤

1. 核对 SD 容量与型号；确认卡可清空。
2. 确认电源为官方 3A，不使用手机充电器。
3. 确认有线网络可用（首次安装必须有线）。
4. 在 Windows 电脑安装 Raspberry Pi Imager。
5. 记录路由器网段与 DHCP 地址池，便于后续固定 IP。

### 判定

- SD <32GB → 换卡。
- 非 3A 电源 → 换电源。
- 无有线网络 → 先解决（Wi-Fi 可在安装后配置，但首次建议有线）。

### 验证

- 硬件齐全；Imager 可正常打开。

### 回滚

- 只读检查，无系统变更。

---

## RB-01 备份

### 前置条件

- 已完成初次配置。
- 备份目标可用（NAS/网盘/电脑）。

### 步骤（HAOS）

1. `设置 → 系统 → 备份 → 创建备份`。
2. 选择完整备份。
3. 下载/上传到异地。
4. 记录到 [09-changelog](09-changelog.md)。

### 步骤（Container）

1. `设置 → 系统 → 备份 → 创建备份`（Backup 集成支持所有安装类型）。
2. 额外备份 `compose.yaml`、Mosquitto/Z2M 数据卷。
3. 下载到异地。

### 验证

- 备份文件存在、大小合理、可下载。
- 每季度做一次恢复演练，记录日期。

### 回滚

- 恢复备份见 RB-02。

---

## RB-02 恢复

### 前置条件

- 有可用备份。
- 明确恢复目标（同机/新机/新安装类型）。

### 步骤

1. 全新安装 HA（同安装类型）。
2. 完成最小初始化。
3. `设置 → 系统 → 备份 → 恢复`。
4. 等待重启。
5. 逐项验证集成、自动化、仪表盘。

### 验证

- 关键实体在线。
- 自动化手动触发正常。
- Zigbee 设备在线（如已配置）。

### 回滚

- 恢复前先备份当前状态；失败则回滚到操作前备份。

---

## RB-03 更新

### HAOS

1. 先备份。
2. `设置 → 关于 → 更新`。
3. 更新后检查日志与关键自动化。

### Container

1. 先备份。
2. `cd /opt/homeassistant && docker compose pull && docker compose up -d`。
3. 检查 `docker compose logs -f homeassistant`。
4. OS 更新：`sudo apt update && sudo apt full-upgrade -y`，重启。

### 回滚

- Container：改回上一个 image tag 或恢复备份。
- HAOS：使用备份恢复。

---

## RB-04 新增 Zigbee 设备

### 前置条件

- 协调器在线。
- 确定使用 ZHA 或 Z2M。

### 步骤（ZHA）

1. `设置 → 设备与服务 → ZHA → 添加设备`。
2. 允许加入。
3. 设备进入配网模式。
4. 命名、分配区域。
5. 更新 [03-inventory](03-inventory.md)。

### 步骤（Z2M）

1. 打开 Z2M Web UI。
2. `Permit join`。
3. 设备配网。
4. 命名、区域。
5. 更新 [03-inventory](03-inventory.md)。

### 验证

- 实体有数据、可控制。
- 信号/LQI 正常。

### 回滚

- 删除设备并重新配对；记录到 [07-issues](07-issues.md)。

---

## RB-05 新增集成 / 加载项

1. 确认依赖与资源占用。
2. 备份。
3. 安装。
4. 配置并验证。
5. 更新 [02-architecture](02-architecture.md) 和 [09-changelog](09-changelog.md)。

---

## RB-06 修改自动化 / 仪表盘

1. 记录依赖实体。
2. 备份/导出当前配置。
3. 修改。
4. 手动触发验证。
5. 更新 [03-inventory](03-inventory.md) 和 [09-changelog](09-changelog.md)。

---

## RB-07 故障排查

### HA 无法访问

- 检查电源、网线、IP。
- HAOS：接显示器看 console；`ha supervisor info`。
- Container：`docker ps`、`docker compose logs`。
- 检查磁盘满/只读。

### Zigbee 设备掉线

- 检查协调器 USB、延长线、USB3 干扰。
- 检查信道与 Wi-Fi 冲突。
- 查看 ZHA/Z2M 日志；必要时重新配对。

### MQTT 中断

- `docker ps` 看 broker。
- 用 `mosquitto_sub` 测试主题。
- 检查认证/端口。

### SD 卡异常

- 日志出现 I/O error、系统只读、频繁重启。
- 立即备份，换卡恢复。

### 电源欠压

- `dmesg | grep -i voltage`。
- 更换官方 3A 电源/线缆。

---

## RB-08 迁移

### SD → USB SSD

1. 备份。
2. 新 SSD 写入 HAOS 镜像（或迁移数据盘）。
3. 从 SSD 启动。
4. 恢复/验证。

### Container → HAOS

1. Container 中创建备份。
2. 安装 HAOS。
3. 恢复备份。
4. 重装加载项（Container 原本没有）。

### 协调器迁移

1. 备份 Zigbee 网络（ZHA/Z2M 各自方式）。
2. 记录信道/PAN ID/密钥备份位置。
3. 更换协调器并恢复。
4. 验证设备在线。

---

## RB-09 HAOS 首次安装（Pi 4）

1. 下载 `haos_rpi4-64-18.5.img.xz`（约 317 MiB），或直接用 Imager 内置列表。
2. Imager → `Other specific-purpose OS → Home automation → Home Assistant → Raspberry Pi 4`。
3. 选择 SD 卡 → Write → 等待完成 → Finish/Eject。
4. SD 插入 Pi 4，接网线，接电源；等待 1–2 分钟。
5. 浏览器访问 `http://homeassistant.local:8123`；失败则用 `http://<Pi IP>:8123`。
6. 创建账号、设时区 `Asia/Shanghai`、完成 onboarding。
7. 路由器 DHCP 保留；或 `设置 → 系统 → 网络` 配静态 IP。
8. `设置 → 关于 → 更新` 安装最新版本。
9. `设置 → 系统 → 备份` 创建首次备份并下载到电脑；配置自动备份。
10. 重启验证：`设置 → 系统 → 重启`，等待 UI 恢复。

### 验证

- UI 可访问、时间正确、备份可下载、重启后自动恢复。

### 回滚

- 失败则重新烧录；数据丢失风险由备份覆盖。
