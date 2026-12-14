# WorkBuddy 每日签到助手

自动领取 WorkBuddy 桌面端每日签到积分，并记录台账、查询积分与漏领天数。

基于 SkillHub 社区技能 `wb-daily-checkin` 的官方 `workbuddy_ipc` 通道实现改造，新增可移植路径探测、每日台账、漏检补查与漏领提醒。脚本**不读取、不存储、不输出任何账号凭据**。

## 能做什么

- 每天 **08:00 / 20:00** 各检查一次；未领才领，已领跳过 → 每天最多领一次
- 两个时间点应用都没开时，等客户端打开补查一次（当天只补一次，不重复劳动）
- 发现昨天或更早漏领时，弹一次 Windows 托盘提醒
- `python scripts/checkin.py --status` 随时查：今日是否已领、总积分、累计/连续天数、漏领天数
- `history.jsonl` 每日台账，按日期去重

```
今日已领取 | 当前积分 1100 | 累计领取 11 天 | 连续 11 天 | 每天 +100 分
有记录以来漏领 0 天（自 2026-12-14 起）
```

## 安装（Windows）

前置：Python ≥ 3.8，WorkBuddy 桌面端**已启动并登录**。

```powershell
# 作为 Skill 安装：把本仓库放到 ~/.workbuddy/skills/workbuddy-daily-checkin/
& .\scripts\install_task.ps1 -ResolveOnly   # 探测环境，固化内置库路径
python .\scripts\checkin.py --status         # 自检
python .\scripts\checkin.py                 # 领一次
& .\scripts\install_task.ps1                # 注册每天 08:00 / 20:00 定时任务
```

卸载：`& .\scripts\install_task.ps1 -Uninstall`

详细命令、退出码与排错见 [SKILL.md](SKILL.md) 和 [references/troubleshooting.md](references/troubleshooting.md)。

## 限制

- **客户端没开就领不了**：领取要借正在运行的客户端的登录身份。
- **漏掉的天数补不回来**：签到按天算，只能提醒，不能补领。
- **「漏领几天」从台账首日起算**：WorkBuddy 接口未返回每日签到明细，更早历史无法还原；累计/连续天数由接口直接给出。
- 08:00、20:00 电脑都没开且当天一次都没打开应用，当天仍可能漏。
- 仅支持 Windows。

## 文件

| 路径 | 用途 |
|---|---|
| `SKILL.md` | Skill 说明与触发词 |
| `scripts/checkin.py` | 主程序 |
| `scripts/run.bat` | 启动器 |
| `scripts/watch.py` | 漏检补查守护 |
| `scripts/notify.ps1` | 托盘提醒 |
| `scripts/install_task.ps1` | 任务注册 / 卸载 / 环境探测 |
| `references/troubleshooting.md` | 排错 |

运行时产物（`run.log`、`watch.log`、`history.jsonl`、`library_dir.txt` 等）不入库，见 `.gitignore`。

## 许可

MIT。原技能 `wb-daily-checkin` 同为 MIT。
