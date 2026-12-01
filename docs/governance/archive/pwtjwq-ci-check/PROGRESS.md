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
| 工作流 | 新增与发版分开的检查工作流：推送到 master 与合并请求触发，只改 Markdown 的跳过；装环境、按锁文件装依赖、打印随包交付依赖的许可证、跑 `pnpm check` | 完成 | 6bf38c3 |
| 验证 | 本机 `pnpm check`；全新克隆里逐条执行工作流的命令；工作流文件可解析；`git diff --stat` 不含发版工作流 | 完成 | 见进度记录 |
| 收口 | 快照、领域表说明、归档 | 完成 | 归档提交 |

## 进度记录

- 2026-12-01 承接：工作区干净，`SCHEDULE.md` 无在途批次；改动前 `pnpm check` 退出码 0（约 13 秒，已是全量入口，不需要补）；`.github/workflows/check.yml` 不存在。
- 2026-12-01 工作流 `.github/workflows/check.yml`（6bf38c3）：
  - 触发：`push` 到 master、`pull_request`，两者都 `paths-ignore: "**/*.md"`；`permissions: contents: read`；同一引用新运行取消旧运行。
  - 版本出处：Node `22` 与 uv `0.11.32` 取 `oidc-release.yml` 的 env；pnpm 不写版本，`pnpm/action-setup` 读 `package.json` 的 `packageManager`（12.15.0），与发版工作流相同。
  - 动作版本：`actions/checkout@v7`、`actions/setup-node@v7`、`pnpm/action-setup@v6`（当前最新大版本，运行时 node24；v4 运行在已弃用的 node20 上）；`astral-sh/setup-uv` 不提供浮动大版本标签，沿用发版工作流的 `v10.3.3`（node24）。
  - 许可证一步 `continue-on-error: true`：`pnpm licenses list --prod`（npm 包没有 dependencies，打印「No licenses in packages found」）；再用 `importlib.metadata` 列出 Python 包运行时依赖及其传递依赖的许可证（annotated-types、pydantic、pydantic_core、typing-inspection 为 MIT，typing_extensions 为 PSF-2.0）。
  - `pnpm check` 不需要浏览器、数据库或常驻服务；Python 部分经 uv 联网按 `python/uv.lock` 装依赖，云端可跑，原样放进流水线。`pnpm check:min-versions` 耗时较长，不放进来，仍由发版工作流在上传前跑。
- 2026-12-01 验证：
  - 本机 `pnpm check` 退出码 0（约 15 秒）。
  - 全新克隆（`git clone --branch chore/pwtjwq-ci-check` 到临时目录）里，按工作流文件取出的 `run` 逐条以 `bash --noprofile --norc -eo pipefail` 执行：`pnpm install --frozen-lockfile` 退出码 0；许可证一步退出码 0；`pnpm check` 退出码 0（样例 108 合法 / 213 不合法全判对、vitest 11 通过、pytest 1286 通过、构建产物、类型解析与 wheel / sdist 检查通过）；跑完工作树干净。`uses` 的几步（装 pnpm / Node / uv）在本机由已装的同版本代替，没有在云端跑过。
  - 工作流文件用 YAML 解析器解析通过，触发条件与 7 个步骤读出与预期一致；actionlint 未运行（本机没有，下载被拦）。
  - `git diff --stat master..HEAD` 只有 `check.yml` 与治理文件，没有 `oidc-release.yml`。
- 2026-12-01 快照替换（`SNAPSHOT.md`）：toolchain 一行补上 `check.yml`。领域表（`MODULES.md`）全量验证一句补上它由 `check.yml` 自动跑。移出的历史内容：无。
- 收工。

## 交付清单

- 6bf38c3：`.github/workflows/check.yml` 与本批开工记录。
- 归档提交：快照、领域表说明与本批归档。
