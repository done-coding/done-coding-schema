---
id: pwtjwq
title: 加自动跑 pnpm check 的流水线
modules: [toolchain]
created: 2026-12-01
source: 维护者当轮下发
after: ""
---

# 加自动跑 pnpm check 的流水线

单批次，串首即串末。没有条目。只改、只提交，不推送、不发版、不改版本号；在分支上提交，不合并进 master。

共享骨架独占：`.github/workflows/`（只新增 `check.yml`，不动 `oidc-release.yml`）。

## 任务

| 序 | 任务 | 状态 | 证据 |
|---|---|---|---|
| 工作流 | 新增与发版分开的检查工作流：推送到 master 与合并请求触发，只改 Markdown 的跳过；装环境、按锁文件装依赖、打印随包交付依赖的许可证、跑 `pnpm check` | 进行中 | |
| 验证 | 本机 `pnpm check`；全新克隆里逐条执行工作流的命令；工作流文件可解析；`git diff --stat` 不含发版工作流 | 待做 | |
| 收口 | 快照、归档 | 待做 | |

## 进度记录

- 2026-12-01 承接：工作区干净，`SCHEDULE.md` 无在途批次；改动前 `pnpm check` 退出码 0（约 13 秒，已是全量入口，不需要补）；`.github/workflows/check.yml` 不存在。
