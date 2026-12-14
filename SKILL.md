---
name: workbuddy-daily-checkin
display_name: WorkBuddy 每日签到助手
description: 每天自动领取 WorkBuddy 每日签到积分（通常 +100），并记录台账、查询当前积分与漏领天数。当用户说「WorkBuddy 签到」「每日签到」「领积分」「今天签到了吗」「我攒了多少积分」「连续几天了」「有几天没领」「签到失败」「自动签到」时使用。走客户端官方 workbuddy_ipc 通道，由宿主注入登录态，脚本不读取、不存储、不输出任何凭据；幂等，重复执行不会重复领取。支持 Windows 计划任务每天 08:00/20:00 两次检查、漏检补查与漏领提醒。
version: 1.0.0
license: MIT
metadata:
  platform: windows
  python: ">=3.8"
  requires_login: true
---

# WorkBuddy 每日签到助手

领取 WorkBuddy 桌面端每日签到积分，并把「今天领没领、现在多少积分、领了多少天、漏了几天」变成随时可查的数字。

## 铁律

1. **只在 WorkBuddy 客户端已启动并登录时可用**。通道与登录态由客户端主进程提供，脚本不碰 token/cookie。
2. **不直连 HTTP API**，不扫描进程内存，不读取任何凭据。
3. **幂等**：先查当日状态，已领取直接跳过，不发领取请求。重复执行不会重复加分。
4. **按退出码处理失败**，不要盲目重试（20/30/50 是确定性失败；40/60 最多重试 1 次）。

## 安装

前置：Windows、Python ≥ 3.8、WorkBuddy 桌面端已启动并登录。

```powershell
# 把本目录放到 ~/.workbuddy/skills/workbuddy-daily-checkin/ 后
& .\scripts\install_task.ps1 -ResolveOnly   # 只探测环境，不建任务
python .\scripts\checkin.py --status         # 看当前积分与领取天数
python .\scripts\checkin.py                 # 查状态；未领取则领取
& .\scripts\install_task.ps1                # 注册定时任务（每天 08:00 / 20:00）
```

`-ResolveOnly` 会把客户端内置库路径写进 `scripts/library_dir.txt`，
这样没有宿主环境变量的计划任务会话也能找到它。**首次安装务必先跑一次**。

卸载：`& .\scripts\install_task.ps1 -Uninstall`

## 每天怎么跑

| 情况 | 动作 |
|---|---|
| 08:00、20:00 | 系统计划任务各检查一次；未领才领，已领跳过 → 每天最多领一次 |
| 两个点应用都没开 | 客户端从「未运行」变「运行」且当天台账无成功记录时，补查一次 |
| 当天固定检查已成功 | 再打开应用也不重复跑 |
| 补查发现昨天或更早漏领 | 弹一次托盘提醒：今日是否已领、总积分、累计/连续天数、有记录以来漏领天数 |

失败时自动重试 2 次（间隔 15 分钟）；「今日已领」归一为成功，不触发重试。

## 命令

```bash
python scripts/checkin.py                  # 查状态；未领取则领取
python scripts/checkin.py --status         # 中文摘要：今日是否已领、总积分、累计/连续天数、漏领天数
python scripts/checkin.py --status --json  # 机器可读，含 notice / missed_days / yesterday_checked_in
python scripts/checkin.py --dry-run --json # 只查状态，绝不签到
python scripts/checkin.py --json          # 一行 JSON，含 history 台账行
python scripts/checkin.py --lib-dir PATH  # 手工指定客户端内置库目录
```

环境变量：`WB_LIBRARY_DIR`、`WB_INSTALL_DIR`、`WB_CHECKIN_LOG_DIR`。

### 退出码

| 码 | 含义 |
|---|---|
| 0 | 签到成功 |
| 10 | 今日已签到（正常，不是错误） |
| 20 | 不在客户端环境 / 通道不可用 / 找不到内置库 |
| 30 | 未登录或鉴权失败 |
| 40 | 网络 / 上游失败 |
| 50 | 业务拒绝（无资格、活动结束等） |
| 60 | 响应无法解析 |

## 数据与日志

- `scripts/history.jsonl`：每日台账，按日期去重，字段 `date / today_checked_in / total_credits / cumulative_days / streak_days / daily_credit`
- `scripts/run.log`：每次检查的一行 JSON
- `scripts/watch.log`：守护状态变化与提醒记录
- `%LOCALAPPDATA%\wb_checkin\wb_checkin.log`：脚本内部日志

## 限制（如实说明）

- **客户端没开时领不了**：没有运行中的客户端就没有可用通道与登录态。
- **漏掉的天数补不回来**：签到按天算，只能提醒，不能补领。
- **「漏领几天」从台账首日起算**：WorkBuddy 接口未返回每日签到明细（`checkin_dates` 为空），更早的逐日历史无法还原。累计/连续天数由接口直接给出，准确。
- 08:00 与 20:00 电脑都没开、且当天一次都没打开应用，当天仍可能漏。
- 仅支持 Windows（依赖客户端 wbipc 命名管道与 Windows 计划任务）。

## 文件结构

```
SKILL.md                       本说明
scripts/checkin.py             主程序：查状态、领取、写台账
scripts/run.bat                启动器，退出码 10 归一为 0
scripts/watch.py               漏检补查守护（单实例）
scripts/notify.ps1             Windows 托盘提醒
scripts/install_task.ps1       计划任务注册 / 卸载 / 环境探测
references/troubleshooting.md  退出码与安装路径排查
```

## 来源

基于 SkillHub 社区技能 `wb-daily-checkin`（WorkBuddy 每日签到）的 `workbuddy_ipc` 通道实现改造，
新增可移植路径探测、每日台账、漏检补查与漏领提醒。原技能为 MIT 许可。
