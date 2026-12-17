# dsh-easy-schedule · 自动化任务构建器

DeepSeek Harness（DSH）Host 插件：给会话里的 AI 提供一个 `auto_task` 工具，把平铺的时间描述确定性编译成 DSH 定时任务并管理全生命周期，**无需手写 RRULE**。

> 这是 [runweok/dsh-auto-task](https://github.com/runweok/dsh-auto-task) `1.0.1` 的 DSH 0.3 适配 fork。
> 包名改为 `dsh-easy-schedule`，只改 DSH 0.3 的接口差异，功能与上游一致；`engines.dsh` 为 `>=0.3.0-0 <0.4.0-0`，已在 DSH 0.3.0-rc.3 上验证。

> English quickstart: install this bundle with `plugin_manager` → `install_bundle`,
> target = `git+https://github.com/Samuel-Shao/dsh-easy-schedule.git#<commit>`
> (see [安装](#安装) below). On DSH 0.3.0-rc.3 the install returns `restart-required`:
> fully quit and reopen DSH once, then verify by running the `auto_task` tool with `{"action": "list"}`.

## 功能（五个 action）

| action | 作用 |
|---|---|
| `create` | 批量创建任务（1–10 条/次，逐条返回成败），`when` 规则六选一：once / daily / weekly / every / cron / after |
| `plan` | 只编译校验并返回将要提交的请求，不创建（拿不准时先与用户确认） |
| `list` | 列出全部任务（可按 active 过滤），含规则、状态、下次触发时刻、最近投递 |
| `edit` | 按 id 批量修改：title / prompt / **when（同样无需 RRULE）** / target / active（暂停恢复）/ remove（删除），支持 `expectedUpdatedAt` 乐观锁 |
| `cleanup` | 一键删除全部已结束（ended）任务 |

`when` 示例：

```jsonc
{ "freq": "daily",   "time": "17:30" }
{ "freq": "weekly",  "weekdays": ["周一", "周三", 5], "time": "10:00" }
{ "freq": "once",    "date": "2026-11-12", "time": "09:00" }
{ "freq": "every",   "minutes": 30 }
{ "freq": "after",   "minutes": 10 }
{ "freq": "cron",    "expression": "*/15 9-17 * * 1-5" }
```

时区缺省 `Asia/Shanghai`；星期支持 1–7（周一=1）、「周一」…「周日」、mon..sun。

## 安装

### 前提

- 桌面版 DSH `>=0.3.0-0, <0.4.0-0`（`engines.dsh` 已声明，安装时自动校验；0.3.0-rc.3 实测可用）
- 当前 preset 挂载了 `schedule` 服务（桌面 standard / cordis / ptc 预设都挂载；minimal 不挂）

### 方式一：从 GitHub 直接安装（推荐）

对本机 DSH 里的 AI 说（或在会话里让 agent 执行）：

> 用 plugin_manager 的 install_bundle 安装插件，target 给
> `git+https://github.com/Samuel-Shao/dsh-easy-schedule.git#<commit>`
> （commit 用仓库最新一次提交的 SHA）

在 0.3.0-rc.3 上实测安装会返回 `application: restart-required`（`restartReason: package-moved`）：
**完全退出 DSH 再打开一次**，新插件行才会加载（不像上游在 0.2.x 上返回 `applied` 即可用）。
重启后验证：让 AI 调 `auto_task` 的 `{"action": "list"}`。

### 方式二：克隆后从本地目录安装

```bash
git clone https://github.com/Samuel-Shao/dsh-easy-schedule.git
```

然后同样用 `install_bundle`，target 给克隆出来的目录绝对路径（**装好后目录别移动/删除**，安装是目录链接）。
安装完成后按上面的说明重启 DSH 再验证。

### 方式三：插件市场（订阅本仓库索引）

在 DSH 设置的插件市场索引源里添加：

```
https://raw.githubusercontent.com/Samuel-Shao/dsh-easy-schedule/main/index.json
```

之后在插件市场页搜索 "Easy Schedule" 即可安装。装完同样需要重启 DSH 一次。

### 选择哪个版本

本仓库只发布支持 DSH 0.3.x 的 `1.1.0`；旧版 `1.0.x` 面向 DSH 0.2.x，在 0.3 上会被 `engines` 拦截。

### 更新

GitHub 有新版本后：重新执行方式一（换新 commit），或市场订阅的情况下在市场页更新；本地目录安装则 `git pull` 后 `remove_bundle` + `install_bundle` 重装一次，然后重启 DSH。

## 相对上游 1.0.1 的适配点（DSH 0.3）

- `ctx.schedule.edit()` 在 0.3 不再抛错，而是返回 `{id, code}` 形式的 `schedule_not_found` / `schedule_conflict`；已改为检查返回值并映射为逐条错误。
- 删除返回 `{id, deleted: true}`；更新返回 flat 的 0.3 record（`kind` 在顶层）。0.3 的 `ScheduleRecord` 仍保留 `timeZone` 等顶层字段，`modelTask` 无需改动。
- `ITEM_ERROR_CODES` 增加 0.3 的 `time_out_of_range`。
- `ctx.tools.register` 声明 `host: "independent"`（0.3 全宿主工具约定），输入/输出 JSON Schema 通过 0.3 的 `assertSupportedJsonSchema` 校验。
- 其余（时间描述编译、五个 action、输出格式、时区缺省 `Asia/Shanghai`）与上游一致。

适配验证是在离线 mock 的 0.3 `ctx.schedule` 接口上做行为对照的（含 edit 返回 `{id, code}`、`{id, deleted: true}` 的路径），并在 DSH 0.3.0-rc.3 中实际加载、调用 `auto_task`。

## 设计说明

- **零依赖、零静态导入**：只用运行时 `ctx`（tools / schedule 服务），不 import 任何 `@deepseek-ai/*` 包，macOS / Windows 行为一致，安装不需要额外下载任何依赖。
- 时间规则编译目标为 schedule 服务的管理 selector（`{kind, <selector>}` 精确键），出错逐条返回结构化错误码（`invalid_rule` / `not_future` / `schedule_conflict` 等）。
- 委派的子代理拒绝调用（与 DSH 内置 schedule 工具同口径）；只有用户明确要求时才创建/修改定时任务。

## 从源码发布你自己的索引

`index.json` 是 format-1 插件市场索引（官方 `@deepseek-ai/dsh-plugin-market-index` 校验器格式）。fork 后改 `plugins[0]` 的元数据和 `versions[].source.commit`（40 位 commit SHA），把 raw URL 分享给他人即可让他们订阅你的分发。

## 致谢与 License

上游：[runweok/dsh-auto-task](https://github.com/runweok/dsh-auto-task)（作者 runweok）。本 fork 以 MIT 许可发布，见 [LICENSE](LICENSE)。
