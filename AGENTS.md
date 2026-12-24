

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
  - host 取官方发行版预编译产物——host 的运行时依赖里只有 `utils/pty` 有补丁，只加了取进程号的函数，host 用不到。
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
