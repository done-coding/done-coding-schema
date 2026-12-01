# 领域清单

## 领域模块

> 领域清单唯一真源；治理工具从本表第一列解析合法的 `modules` 取值。路径下出现第一份实现代码时把状态改为 `active`。

| 模块 | 类型 | 一行摘要 | status | paths | 验证命令 | 依赖 |
|---|---|---|---|---|---|---|
| `definition` | 垂直 | 通用接口结构的定义与样例：一个结构一份 JSON Schema，各带合法与不合法样例 | active | `schemas/` | `pnpm check:examples` | 无 |
| `toolchain` | 垂直 | 生成与检查：由定义生成各语言代码，核对生成物与定义一致、各包版本一致 | active | `scripts/` | `pnpm check:generated && pnpm check:versions && pnpm check:license` | `definition`（生成与检查脚本读 `schemas/` 的定义） |
| `npm-package` | 垂直 | npm 包：生成的 TS 类型连同定义文件一起导出 | active | `packages/` | `pnpm -F @done-coding/schema-api typecheck && pnpm -F @done-coding/schema-api exec vitest run && pnpm check:bundle` | 无 |
| `pypi-package` | 垂直 | PyPI 包：生成的 Pydantic 模型 | active | `python/` | `pnpm check:python && pnpm check:wheel`（需要 uv） | `definition`（测试读仓根 `schemas/` 与 `schemas/examples/`） |

全量验证：`pnpm check`，约 15 秒，不含连库测试；包含上面四条；推送到 master 与有合并请求时由 `.github/workflows/check.yml` 自动跑（只改 Markdown 的提交跳过）。只跑测试（样例校验、npm 包与 Python 包的测试，不做一致性检查与构建）：`pnpm test`，约 3 秒。发布前另跑 `pnpm check:min-versions`（在最低支持版本的临时环境里重跑 Python 测试），不在全量里。

无横向（调度）领域。

共享骨架：仓根的 `package.json`、`pnpm-workspace.yaml`、`pnpm-lock.yaml`、`.github/workflows/`。批次要改它们时在 `PROGRESS.md` 写明独占。
