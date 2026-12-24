# AGENTS.md

## 会话记忆协议（开工必读）

- 开工先读仓库根目录的 `STATE.md`（当前状态、待办与环境注意事项）。
- 结束（交付或提交前）把本次改动、验证结果与遗留事项写回 `STATE.md`。
- 完整协议见仓库根目录的 `PROJECT_MEMORY.md`。
- 敏感信息不入库：不提交凭据、令牌、私钥、未脱敏的用户数据或本机隐私信息；示例配置只放占位符。

## 项目目标

`ipport` 是用 Rust 编写的本机 TCP/UDP 端口与所属进程查询工具，同时提供 CLI 和本地只读 Web 页面，面向 macOS 与 Windows。

- 默认展示 TCP `LISTEN` 端口和已绑定的 UDP 端口（状态 `BOUND`）；`--all` 展示全部 TCP 连接，`show <port>` 展示指定本地端口的详情与活动连接。
- 通过操作系统原生接口读取 Socket 表与进程信息，不依赖也不调用 `lsof`、`netstat` 等外部命令。
- 结果是即时快照；权限不足或进程在扫描期间退出可能导致进程归属缺失，并记录在 `warnings` 中。
- 同一端口可能对应多个地址、协议或 Socket，不强行合并。

## 技术栈

- Rust 2024 edition，MSRV 1.95，Cargo 管理依赖与构建。
- 采集：`netstat2` 0.11（IPv4/IPv6 TCP/UDP Socket 表）+ `sysinfo` 0.39（进程名、可执行文件、用户；Windows 额外启用 `user` feature）。
- CLI 与序列化：`clap` 4（derive）、`serde`、`serde_json`、`serde_urlencoded`、`anyhow`。
- Web：标准库 `TcpListener` 实现极简 HTTP/1.1 服务（4 个 worker 线程、队列 16、请求头上限 16 KiB、5 秒读写超时），`ctrlc` 处理中断；页面与脚本内嵌在 `assets/index.html`，无需 Node.js 或独立前端服务。
- macOS 通过 `libc::getpwuid_r` 解析用户名，Windows 通过 `sysinfo::Users`。

## 常用命令

在仓库根目录执行。本地 `~/.cargo/config.toml` 可能把 crates-io 替换为 rsproxy；如 rsproxy 返回 504，可临时用 `CARGO_SOURCE_CRATES_IO_REPLACE_WITH=ustc` 重试同一命令。

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --release --locked
```

运行与安装：

```sh
cargo run --                       # 默认 list：TCP LISTEN + UDP BOUND
cargo run -- list --port 8080 --json
cargo run -- show 8080
cargo run -- web                   # 默认 http://127.0.0.1:8787
cargo run -- web --bind 127.0.0.1:9000
cargo install --path . --locked    # 安装 ipport 命令
```

CI（`.github/workflows/ci.yml`）在 `macos-latest` 和 `windows-latest` 矩阵上分别执行 format、Clippy、测试与 release 构建。

## 目录结构要点

- `src/lib.rs`：库入口，仅导出 `scanner`、`web` 两个模块（库名 `ipport`）。
- `src/main.rs`：CLI 子命令（`list`、`show`、`web`）与终端/JSON 输出格式化。
- `src/scanner.rs`：原生 Socket 采集、进程关联、`Filter` 筛选、`Snapshot` 组装与排序、单元测试。
- `src/web.rs`：Web 服务启动、连接处理、路由（`/`、`/api/ports`）、响应头与错误处理。
- `assets/index.html`：内嵌单页（搜索、协议筛选、手动刷新、每 5 秒自动刷新、端口详情弹窗）。
- `tests/`：集成测试 `cli.rs`、`native_scan.rs`、`web.rs`，使用真实回环临时端口。
- `.github/workflows/ci.yml`：双平台 CI；`README.md`：用户文档与 HTTP API 说明。

## 关键约定与硬约束

- Web 只允许绑定回环地址：`web::serve` 用 `ensure!(address.ip().is_loopback(), ...)` 拒绝 `0.0.0.0` 等非回环地址，并由测试覆盖。
- 采集层禁止调用 `lsof`、`netstat` 等外部命令，只使用 `netstat2`、`sysinfo` 和平台 API。
- `/api/ports` 仅支持 `GET`；`port`、`protocol`（`tcp`/`udp`）、`pid`、`search`、`all`（`true`/`false`）可组合，非法参数返回 400，扫描失败返回 500，已有扫描运行时返回 503；响应含 `ports`、`platform`、`scanned_at_ms`、`elapsed_ms`、`warnings`。
- HTML 响应带 CSP（脚本、样式仅允许内联）及 `Cache-Control: no-store`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`；前端渲染系统数据必须使用 `textContent`/`createElement`，不得拼接 `innerHTML`。
- 保持 macOS/Windows 双平台可编译：平台差异用 `#[cfg(windows)]`、`#[cfg(target_os = "macos")]` 隔离，CI 矩阵必须通过。
- 遵守 `cargo fmt` 与 `cargo clippy --all-targets --locked -- -D warnings`；避免无关格式化改动和不必要的新依赖。
- 新行为需补测试，同时覆盖正常路径与失败路径；提交保持聚焦，使用祈使句主题，不提交 `target/`、`.DS_Store` 或凭据。
- 当前 release 配置启用 `opt-level = "z"`、`lto = "fat"`、`codegen-units = 1`、`strip = true`、`panic = "abort"`，调整前先评估产物与行为影响。

## 重要文件路径

- 仓库根目录：`AGENTS.md`、`README.md`、`Cargo.toml`、`Cargo.lock`、`.gitignore`
- 记忆协议文件（如存在）：`STATE.md`、`PROJECT_MEMORY.md`
- 核心源码：`src/lib.rs`、`src/main.rs`、`src/scanner.rs`、`src/web.rs`
- 前端资源：`assets/index.html`
- 测试：`tests/cli.rs`、`tests/native_scan.rs`、`tests/web.rs`
- CI 配置：`.github/workflows/ci.yml`
