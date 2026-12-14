

## 自构建

oss:自构建
- What:
  - 承载 Codex CLI 私有 TUI 能力的公开 Rust fork：[laaaaaaaaaxxxx/codex](https://github.com/laaaaaaaaaxxxx/codex)。
- Why:
  - `warposs` 是项目私有 scheme，不是等待上游 stable 就会获得的能力。
- Rules:
  - fork 的工程进展不推导 Codex 的主力身份。

oss:分支
- Rules:
  - 同步基线为上游 release tag，不是上游主线头。
  - 重挂时跳过旧 release tag 自身的发版提交——它只改 `codex-rs/Cargo.toml` 的版本号、不在新 tag 的祖先链上，被重放即与新版本号冲突。
  - 重挂结果以 `--force-with-lease` 整体替换 `main`，不经 `wt merge` 压成一笔。

oss:release
- What:
  - 同批构建 macOS arm64 与 Linux x86_64 artifact。
- Why:
  - 公开 fork 可使用免费 runner。
- 核心洞察:
  - 正式构建的主要耗时落在自身 optimized codegen/link，不在依赖 crate 数量。
- tests:
  - run `31313874105`：67m44s，冷缓存，`Compiling` 956 条。
  - run `31318212947`：63m26s，缓存命中，`Compiling` 122 条。
  - 少编 834 个 crate 只快约 4 分钟；最大空档 2,396 秒（约 40 分钟）。
  - workflow 总时长曾比较为 1h8m46s→1h4m46s（-6%），但缓存条件不同，不能归因于 V8。
  - 上游发版提交不重新生成 `Cargo.lock`，任何一次本地构建都会把 workspace 成员版本由 `0.0.0` 改写成当前版本，产生约 149 行差异。
  - run `41449003399`（0.166.0，冷缓存）：macOS `Finished release … in 141m 36s`；Linux 两次都在 `codex-tui` 编完、`codex-exec` 编译链接阶段收到 runner shutdown 信号，exit 143，无编译错误、未产出，原因未查明。
  - run `48242910838`（0.175.0）：macOS 任务开跑 1 秒即取消，注记「The configuration 'macos-14-arm64-us-default' is not supported」；Linux 编译 28 分钟后 exit 143。
  - run `48247621019`（0.175.0，`macos-26`）：拉 `rusty_v8` 的 `buildtools` 子模块时 libgit2 四次 SecureTransport 断连，17 分钟 exit 101；上游 `rust-release.yml` 以 `CARGO_NET_GIT_FETCH_WITH_CLI` 解同一问题。
  - run `48251065625`（0.175.0，`macos-26`，git CLI 拉取，冷缓存）：macOS 07:19:50Z → 10:44:22Z 成功；Linux 编到 `codex-tui` 时 runner shutdown，exit 143。
  - run `48495224165`（0.175.0，`macos-26`，缓存命中）：macOS 07:23:32Z → 11:00:25Z 成功，比上一次冷缓存还慢 12 分钟。
  - run `48984439763`（0.177.3，`macos-26`）：macOS 14:16:36Z → 17:46:39Z 成功；Linux 编到 `codex-tui` 时 runner shutdown，exit 143。
  - [[MiniPC]] 同一份代码冷编 Linux 版：上游发版设置 18 分 32 秒，关掉 LTO 与调试信息 13 分 36 秒；慢在免费 Mac 机器，不在编译设置。
  - [[MiniPC]] 按 Linux runner 预算（4 核、14.5G、无 swap）冷编 0.177.3：默认并发下 `codex-core`、`codex-app-server`、`codex-tui`、`codex-exec` 同编，合计约 23 GB；`--jobs 3` 在同一处 OOM；`--jobs 2` 48 分 42 秒编完，峰值 12.8 GB。
- 否定方案:
  - human: 改在本机 Mac 上编——那就忍着吧
- How:
  - `workflow_dispatch` → 读取 `rust-toolchain.toml`、由 `Swatinem/rust-cache` 恢复 cache、执行 `cargo build --release --bin codex`、上传 artifact。
  - `macos-26` → 产出 `aarch64-apple-darwin`。
  - `ubuntu-latest` 限 `--jobs 2` → 产出 `x86_64-unknown-linux-gnu`。
- Rules:
  - 开发验证机为 [[MiniPC]]。
  - 构建优化只能由同条件对照支持，不能拿不同缓存状态推导收益。
  - fork 只启用 `build-codex` 与 `rerun-unacquired`；重挂带进的上游新 workflow 当场停用。

oss:换装
- When:
  - 换装 `codex` 时。
- What:
  - `codex-code-mode-host` 必须与 `codex` 同版本一起替换。
- Why:
  - `code_mode_host` 自 0.149.0 即 `Stage::Stable` 且默认开启，`exec` 工具经该 host 执行；host 落后则每一次工具调用失败。
- Rules:
  - host 取官方发行版预编译产物——长驻补丁只在 `tui` 与 `ext/web-search`，host 无 fork 改动。
  - `build.yml` 只出 `--bin codex`，产线不含 host；换装必须成对，不能只跟着 CI 产物走。

oss:本地兼容
- When:
  - x86_64 Linux 需要构建 `codex-code-mode-host` 时。
- What:
  - MiniPC 本地去掉 `v8_enable_sandbox`；该差异不属于远端 `main`。
- Why:
  - rusty_v8 没有对应 sandbox 预编译库，保留 feature 时 host 无法完成构建。
- 取舍:
  - Code Mode 执行 Agent 生成的 JS；去掉 V8 sandbox 等于撤掉一层安全边界。
- 失效条件:
  - denoland 发布 `x86_64-unknown-linux-gnu` 的 sandbox 预编译库。
- Rules:
  - 不得把本地差异列入远端补丁或 CI 产物能力。
  - 在线 MiniPC 未复核前，只能陈述 2026-08-21 恢复快照状态。

---

## 补丁

commit:warposs OSC 8 放行
- When:
  - TUI markdown renderer 处理链接目标时。
- What:
  - `web_destination` 的 scheme 白名单增加 `"warposs"`，1 行。
- Why:
  - 让出处规范的私有链接经过 TUI 的 OSC 8 渲染链。
- tests:
  - 原版 OSC 8 命中 0 个；补丁版命中 `warposs://action/open_file_editor`。
- 失效条件:
  - 上游提供任意自定义 scheme 的可配置白名单。
- How:
  - `tui/src/terminal_hyperlinks.rs` 解析目标 → 唯一 scheme 过滤点加入 `"warposs"` → markdown label、表格及 `osc8_hyperlink` 的 5+ 处调用共用结果。
- Rules:
  - 只放行 scheme；控制字符仍由 `sanitized_destination` 过滤。
  - 补丁只覆盖终端 TUI；[[vibe_island]] 使用的 app-server JSON-RPC 不经过 markdown renderer。
  - SSH 中点击后的远端路径识别属于 warp 仓库的 `mirai.md`，不属于 Codex。

commit:URL 后缀关闭
- When:
  - TUI 完成 markdown link label 时。
- What:
  - `web_link_display` 把 `WarpTerminal` 归入 `LabelOnly`，Warp 里链接不再追加 `" (url)"`，2 行。
- Why:
  - 出处定位应只存在于链接目标；裸 URL 会重新淹没正文。
- tests:
  - `‖` 保持可点，`(warposs://…)` 后缀消失。
  - 2026-09-05 · 0.153.4 下确定性打掉 `markdown_render` 9 个上游用例（上游原版 157 过 0 败 / 补丁版 148 过 9 败），`build.yml` 不跑测试故 CI 不会因此变红。
- 取舍:
  - Warp 里所有链接都失去目标后缀的反欺骗提示，而非只影响 `warposs`；其余终端保留上游行为。
- 失效条件:
  - 上游把 `WarpTerminal` 归入 `LabelOnly`。
- How:
  - `terminal_capabilities.rs` `web_link_display` 认出 Warp → `LabelOnly` → `hide_web_link_destination` 对 `web_destination` 放行的目标（含 `warposs`）只渲染可点 label。
  - 0.175.0 重挂时 `should_render_link_destination` 已不存在，改到上游按终端判定后缀的入口；`agents_overview_link_rows`、`completed_table_reference` 两份快照回到上游。

commit:web__run 说明去策略段
- When:
  - 客户端把 `web_run_description.md` 拼进 `exec` 工具说明时。
- What:
  - 删去「Word limits」段 18 行，文件止于「Citations」段；「Special cases」段上游 0.175.0 已删。
- Why:
  - 两段是策略不是机制：一段自称优先于其他任何指令，一段限定引用字数与版权，与 [[still_code]] 构成双重事实源。
- 取舍:
  - 「Decision boundary」「Citations」保留，与出处格式仍有张力。
- 否定方案:
  - `web_search = "disabled"` 整体关掉该工具——其余段落是教怎么调，Human 判不是问题。
- 失效条件:
  - 本机设 `web_search = "disabled"`，该工具连同说明整体退出会话。
- How:
  - `ext/web-search` 以 `include_str!` 编入 → 拼进 `exec` 说明 → 每个 turn 随 `additional_tools` 进 `input`。

commit:重置券与周限额提示去除
- When:
  - TUI 启动读取用量，或用量快照跨过预警门槛时。
- What:
  - 删掉挂出重置券提示的那行调用，把周限额预警的判断改成恒为 `false`，共 2 行。
- Why:
  - 两条提示对本机是噪音，上游 `Notice` 没有对应开关；券数和周余量已经由 [[pulse]] 收尾给出。
- 失效条件:
  - 上游给重置券提示或用量预警提供配置开关。
- How:
  - `usage.rs` `finish_rate_limit_reset_hint_refresh` → 删掉 `set_rate_limit_reset_available_hint` 调用 → 启动时不挂提示。
  - `rate_limits.rs` `should_warn_about_rate_limit_usage` → 恒为 `false` → 不插预警历史。
- Rules:
  - 输入框常驻限额行（#46912）只在全屏模式下渲染，本机不开全屏，所以不补。

commit:/skillname 改写为 $skillname
- When:
  - 输入框提交时，斜杠名没有命中任何内置命令。
- What:
  - 名字属于已启用 skill 时，把开头的 `/` 换成 `$` 再提交，共新增 12 行、删除 4 行。
- Why:
  - `$` 注入链已在用；改写后直接复用它，不另写解析。
- 失效条件:
  - 上游接受用 `/skillname` 调用 skill（[openai/codex#15167](https://github.com/openai/codex/issues/15167) 已以 not planned 关闭）。
- How:
  - `chat_composer.rs` `prepare_submission_text_with_options` 判出未知命令 → 名字在输入框的 skill 名单里 → 首字符改为 `$` → 经 `collect_tool_mentions` 注入。
  - 任务进行中提交 → 改写后以 `$` 开头 → 按普通消息入队，出队时不再过斜杠判定。
- Rules:
  - 与内置命令同名时，内置命令优先；未启用的 skill 仍报未知命令。
  - 新增 skill 时，核对它的名字不会被某个内置命令名按顺序包含——一旦包含，回车会被弹窗执行成那个内置命令。

commit:无背景留白
- What:
  - 主输入区使用终端默认背景，不再铺灰底；已发送消息与 transcript 提示头以「用户消息底色收窄」为准。
- Why:
  - seed 喜欢无背景的输入区域；最初对消息区也不需要底色的判断见 [[codex]] E-27，后续修正见 E-33。
- tests:
  - agent: 0.175.0 `sparkle_redraws_leave_the_sixel_pet_intact` 失败：星点画进底色为 `Reset` 的 sixel 宠物格子；Warp 不在 Kitty 或 sixel 名单里，宠物不显示，本机走不到。
- How:
  - 主输入区改为默认背景；星点绘制使用终端底色计算颜色，保持原有动画。
  - 0.175.0 上游在终端底色未知时给输入区画灰色上下边；底色取 `Reset` 后这条分支走不到，只改 `let style` 一行。
- Rules:
  - 留白与尺寸保持上游默认；输入区上下 0 行试验及其专属布局快照不进入正式补丁。
  - 菜单与选择项底色不变，不新增边框，不修改 Warp 或终端设置。

commit:用户消息底色收窄
- What:
  - 已发送用户消息及 transcript 提示头恢复上游主题底色；消息上下各一行空白不着色，但不减少行数。
- Why:
  - 真实使用后仍需要底色区分 Human 与 Agent；在轻微视觉差异之间优先保持代码质量与可维护性，口述与采纳记录见 [[codex]] E-33。
- How:
  - `history_prompt_style` 恢复上游主题混色；`UserHistoryCell::display_lines` 仅去掉首尾空白行的样式，更新一份受影响的颜色快照。
  - 0.166.0 起 `style.rs` 无 fork 改动：`history_prompt_style` 即上游版本，含 #57554 无终端调色板时的 `DarkGray` 兜底。
- Rules:
  - 不压缩间距，不改变正文、内部空行、横向宽度或复制坐标；主输入框无背景保持不变。

commit:跳过启动更新弹窗
- What:
  - 跳过启动更新弹窗，保留版本检查与普通版本提示（EPY-883 · [dc2f247a21](https://github.com/laaaaaaaaaxxxx/codex/commit/dc2f247a21add703912d0db01c86aa4137cd35ab)）。

commit:失败轮次补发 Warp stop_failure
- When:
  - TUI 收到 `TurnCompleted` 且状态为 `Failed`、不是回放时。
- What:
  - 向自身终端写 OSC 777 `warp://cli-agent` 的 `stop_failure`，附错误消息，共新增 24 行（EPY-988 · [5170e440df](https://github.com/laaaaaaaaaxxxx/codex/commit/5170e440df0e614ec3fc0acf78e0db4b9b579102)）。
- Why:
  - 失败轮次之后 Warp 收不到任何事件，pane 一直停在进行中，直到下一次输入。
- tests:
  - MiniPC 真实 Warp、假 provider 回 `server_is_overloaded`：现役 0.162.0 停在 `in_progress`，补丁版 1 秒内 `failed`（`stop_failure_e2e.sh`）。
- 否定方案:
  - Warp fork 接上游 OSC 7501 的 `error`——human：转向通用的话，爆炸风险太高，而且这也是在提前替官方做决定
- 失效条件:
  - 上游失败轮次触发 hook（[openai/codex#54884](https://github.com/openai/codex/issues/54884)），且 codex-warp 插件开始发 `stop_failure`。
- How:
  - `notifications/mod.rs` `post_stop_failure` → 有 `WARP_CLI_AGENT_PROTOCOL_VERSION` 才写 → `chatwidget/protocol.rs` 的 `Failed` 分支在非回放时调用。
- Rules:
  - 写失败只记 `warn`，不关后续通知、不影响轮次收尾。

commit:接入 runner-retry
- title:
  - 🔧 chore(EPY-1200): 云端构建没分到托管机器时由 runner-retry 原样重跑
- What:
  - agent: 新增 `.github/workflows/rerun-unacquired.yml`，定时调用 runner-retry 仓库的 `mirai.md` 的通用重跑；build-codex 跑在 macOS，与 Warp 撞同一个容量问题。

commit:Stop 输入带后台终端
- title:
  - ✨ feat(EPY-1206): Stop hook 输入带上还在跑的后台终端
- When:
  - 主会话答完、触发 `Stop` hook 时。
- What:
  - agent: `Stop` 输入新增 `background_terminals`，列出本会话还在跑的 shell，每条给命令原文 `command` 与系统进程号 `os_pid`。
- Why:
  - human: 还有规则是 Codex 开放能力，我们的 Warp 通知的那个工具，或者是插件来做编排
  - agent: 靠进程表认不准：并行的其他 hook 混在里面，直接变成系统程序的命令读不到环境变量，命令原文也丢了。
- 否定方案:
  - agent: TUI 自己补发带计数的 `stop`——编排写死在 Codex 里，每改一次都要重新构建；做过一版，对着 Warp 已删去的后台 shell 运行态，次日撤回
  - agent: 新增「后台终端退出」hook 事件——协议、配置、schema、TUI 几十个文件，每次同步上游都要重放；有了进程号，插件自己看得到退出
- How:
  - agent: `utils/pty` 的 `ChildTerminator::os_pid` → `BackgroundTerminalInfo` → `StopRequest` → `Stop` 输入
  - agent: `4b4ca45c3f`（旧补丁）与 `b110ace5ed`（撤回）净改动为零，下次重挂两条都不再 pick
- Rules:
  - agent: Codex 只给事实，不判断服务、不发通知；怎么用见 codex-warp 仓库的 `mirai.md` `commit:后台 shell 列表上报`
  - agent: 字段名 `os_pid` 沿用上游 `ThreadBackgroundTerminal`；不在本机的 shell 为空
- 取舍:
  - agent: 只含主会话自己起的 shell，子 Agent 各有自己的清单，不并进来。
- tests:
  - agent: [[MiniPC]] 上新增的集成测试 `stop_hook_receives_running_background_terminals` 通过：真实 hook 读到命令原文，进程号对应的正是那条命令。
  - agent: `codex-hooks` 与 `codex-utils-pty` 265 个全过；`codex-core` 的 hook 与 unified_exec 范围 62 个失败，与不带本补丁时逐条相同。

commit:自动重跑改为构建发起时守候
- title:
  - 🐛 fix(rerun-unacquired): 云端构建一发起就守着，不再靠定时
- What:
  - agent: `rerun-unacquired.yml` 改为 `build-codex` 发起时触发，由 runner-retry 仓库的 `mirai.md` 守到全部任务分上机器为止。
- Why:
  - agent: 每 20 分钟一次的定时上线 11 小时，GitHub 一次都没触发。
