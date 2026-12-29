## 自构建

- 同步基线为上游 release tag，非主线头；重挂跳过旧 tag 自身发版提交（否则与新 `Cargo.toml` 版本冲突）；结果以 `--force-with-lease` 整体替换 `main`，不经 `wt merge` 压笔。
- 不在本机 Mac 编译，开发验证机为 `MiniPC`；构建优化只认同条件对照（冷/热缓存不可混比）。
- fork 只启用 `build-codex` 与 `rerun-unacquired`；重挂带进的上游新 workflow 当场停用。
- 出 macOS 版手动触发 `build-codex`，`mac` 选机器：等得起用 `macos-26`（免费），等不及按 [[github_actions]] E-02 的顺序选（每月有免费额度）。
- 换装 `codex` 必同版本换 `codex-code-mode-host`（落版则 `exec` 全挂）；host 取官方预编译版（本仓补丁仅涉 `utils/pty` 进程号，host 无关）。
- MiniPC 构建 Linux host 时本地去 `v8_enable_sandbox`（缺预编译库，撤掉 JS 沙箱边界），严禁合入远端 `main` 或列入 CI 能力；denoland 发布 `x86_64-unknown-linux-gnu` sandbox 预编译库时失效。
- fork 工程进展不推导 Codex 的主力身份。

## 配置与运行

`~/.codex/config.toml` 硬约束（仅改运行机配置时对照，普通源码改动不触发）：
- `[tui]`：`auto_recap = false`、`status_line = []`、`fullscreen_transcript = false`（Warp 无全屏边界）。
- `[[skills.config]]`：`name = "openai-docs"`、`enabled = false`。
- 顶层：`default_permissions = ":danger-full-access"`、`mcp_optional_startup_grace_ms = 0`（各 `[mcp_servers.*]` 不写 `required`）、`model_catalog_json` 写绝对路径。
- `approval_policy.granular`：`sandbox_approval = false`、`rules = true`、`request_permissions = true`、`skill_approval = true`。
- `[features]`：`worktrees = false`、`daemon_auto_start = false`；关开关后仍须 `codex app-server daemon stop`，重启必须在 `~` 下执行（否则 worktree 删除后接入会话报 `invalid cwd`）。

`~/.codex/model_catalog.json` 与 `prompts/`（仅在重挂同步目录、增删或审定模型提示词时读取 `prompts/<slug>.md`；普通源码改动不读）：
- 目录取本账号凭据拉的 `https://chatgpt.com/backend-api/codex/models?client_version=<版本>` 响应（冻结目录，重挂或需新模型时重拉覆盖；三位各存一份）。
- `prompts/<slug>.md` 有对应文件的条目，`base_instructions` 与 `model_messages.instructions_template` 均换为该文件原文；全模型 `experimental_supported_tools` 剔除 `send_user_message_async`、`request_user_input_async`、`send_message_to_user_async`。
- `prompts/uncensored.md` 为 `~/.codex/model_catalog_uncensored.json` 全条目共用底稿（每条前置 `You are powered by the model <slug> (provider: openuncensored).`，不套上游对账约束）。
- 上游原段只做整段删减（不改写、不合并、不调序），段内含冲突条目则整段不收；新增仅限 Human 审定的独立段落。
- `must never`：重构原提示词（会断上游对账）；跨模型混用段落；在 `config.toml`、profile 或 `-c` 写 `model_instructions_file`（不分模型全量覆盖）；往 fork 加拦 `model_messages` 补丁（`model_catalog_json` 已达成且更严）。

`codex-bridge`（仅涉非官方 profile 入口或 `hooks.json` 变动时触发）：
- Warp 使用 `codex-bridge` 身份（`CODEX_HOME=~/.codex-bridge`，默认 `-p cli_proxy`，支持透传 `-p <profile>`）；配置（含 `<profile>.config.toml`）只改 `~/.codex`，经软链同步生效。
- `hooks.json` 新增或改动后，须在 `~/.codex/config.toml` 为 `<HOME>/.codex-bridge/hooks.json:<事件>:<组>:<序>`（须绝对路径，不展开 `~`）补同 hash 的 `hooks.state` 信任记录。
