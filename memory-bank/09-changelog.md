# 09 · 变更日志

> 追加式记录；不要删除历史。
> 格式：日期 | 类型 | 变更 | 原因 | 验证 | 回滚点

## 2026-12-02

### CHG-20261202-01 · 建立项目记忆框架

- **类型**：文档
- **变更**：创建 `CLAUDE.md`、`memory-bank/00-09`、`templates/`。
- **原因**：为后续 HA 搭建提供可恢复的上下文与操作规范。
- **影响文件**：`CLAUDE.md`、`memory-bank/**`
- **验证**：文件创建完成；未触碰 HA 系统（尚未安装）。
- **回滚点**：删除新增文件即可。
- **后续**：按 [06-progress](06-progress.md) 推进安装选型。

### CHG-20261202-02 · 确认部署位置与安装类型

- **类型**：决策
- **变更**：确认 Linux 环境在 Pi 4 本机；D-001 选定 HA Container（保留现有 Linux）。
- **原因**：用户希望基于现有 Linux 搭建 HA，不重装整机。
- **影响文件**：`01-environment.md`、`02-architecture.md`、`04-decisions.md`、`06-progress.md`
- **验证**：用户确认；尚未执行安装。
- **回滚点**：若预检不通过或改为 HAOS，更新 D-001 并恢复相关段落。
- **后续**：执行 64 位/资源预检，安装 Docker。

### CHG-20261202-03 · 确认空系统，改用 HAOS

- **类型**：决策
- **变更**：确认 Pi 4 为空系统、仅跑 HA；D-001 标记 superseded，新增 D-008（HAOS 裸机）。
- **原因**：整机专用，HAOS 更省心且官方推荐。
- **影响文件**：`00-index.md`、`01-environment.md`、`02-architecture.md`、`04-decisions.md`、`06-progress.md`
- **验证**：用户确认；HA 尚未安装。
- **回滚点**：若需保留 Linux，回退到 D-001（Container）。
- **后续**：烧录 HAOS，完成首次启动。

---

## 模板

```markdown
### CHG-YYYYMMDD-NN · 标题

- **类型**：配置 / 设备 / 集成 / 升级 / 故障 / 文档
- **变更**：
- **原因**：
- **影响文件/实体**：
- **验证**：
- **回滚点**：
- **后续**：
```

新变更使用 [templates/change.md](templates/change.md)。
