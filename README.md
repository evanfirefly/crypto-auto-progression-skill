# Crypto Auto Progression

这是 `crypto-auto-progression` 技能的说明文件（给人看的快速上手版）。

## 这个技能做什么

用于给 `crypto-hedge-backtest` 项目配置并维护“**真实执行驱动**”的自动推进流程：

- 周期触发（cron）
- 每次触发至少执行一项真实动作（跑脚本 / 改代码 / 产出文件）
- 仅在有阶段成果时汇报，避免空提醒刷屏

## 安装

### 方式 1：Clawdhub（推荐）

```bash
clawdhub install crypto-auto-progression
```

### 方式 2：手动放入 workspace

将技能目录放到：

```text
<workspace>/skills/crypto-auto-progression/
```

确保包含：

- `SKILL.md`

然后新开会话或重启 gateway：

```bash
openclaw-cn gateway restart
```

## 典型用法（可以直接对助手说）

- “把 crypto 回测自动推进按 5 分钟跑起来并带健康检查”
- “修复 cron add 的 required property 报错并按安全流程重建”
- “给我一套可持续自动推进但不刷屏的 cron 配置”

## 内置流程（摘要）

- 5 分钟主任务：负责推进执行
- 30 分钟健康检查：检查最近是否有真实产出
- 每日日报（可选）：汇总完成项/风险点/下一步

## 常见问题

### 1) `invalid cron.add params ... required property ...`
原因：`job` 结构缺字段或传了空对象。  
处理：按完整 job 结构重发，不要重复发同一坏请求。

### 2) `openclaw-cn cron disable ... --json` 报 unknown option
原因：该子命令不支持 `--json`。  
处理：移除 `--json`。

### 3) Binance 拉数偶发 TLS EOF
原因：网络抖动导致 HTTPS 读中断。  
处理：数据拉取层加重试 + 指数退避，再继续执行链路。

## 发布信息

- GitHub: https://github.com/evanfirefly/crypto-auto-progression-skill
- Clawdhub slug: `crypto-auto-progression`
