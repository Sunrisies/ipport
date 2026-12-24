# PROJECT_MEMORY

跨工具项目记忆：供后续接手的开发者或编码代理快速建立上下文。只记录仓库中已可验证的事实，不包含凭据、主机信息或个人数据。

## 项目上下文

- **项目**：`ipport`（Cargo 包名 `ipport`，版本 `0.1.0`）。
- **用途**：查询本机 TCP/UDP 端口与所属进程，同时提供 CLI 和本地 Web 页面，面向 macOS 与 Windows。
- **技术栈**：Rust，edition 2024，`rust-version = 1.95`；`clap` 提供命令行解析，`netstat2` 读取原生 Socket 表，`sysinfo` 读取进程信息，`serde`/`serde_json` 负责序列化，`serde_urlencoded` 解析 Web 查询串，`ctrlc` 处理退出信号，`libc` 用于 macOS 用户名解析。
- **开源状态**：当前公开基线为 `9c80741`（提交信息「第一版发布」），仓库为单 crate 结构，无工作区拆分。
- **核心约束**：通过原生系统接口采集数据，不调用 `lsof`、`netstat` 等外部命令；查询结果是即时快照；Web 服务只允许绑定回环地址。

## 模块边界

| 模块 | 位置 | 职责 | 依赖关系 |
| --- | --- | --- | --- |
| 库入口 | `src/lib.rs` | 仅导出 `scanner` 与 `web` 两个模块 | — |
| 采集与筛选 | `src/scanner.rs` | 调用 `netstat2` 枚举 Socket，使用 `sysinfo` 关联 PID、名称、可执行文件路径和用户；定义 `Protocol`、`ProcessInfo`、`PortInfo`、`Filter`、`Snapshot`；实现筛选、排序与告警；含单元测试 | 不依赖 `web`、`main` |
| CLI | `src/main.rs` | 基于 `clap` 定义 `list`、`show`、`web` 子命令；文本表格与 JSON 输出；告警写 stderr | 依赖库的 `scanner` 与 `web::serve` |
| Web 服务 | `src/web.rs` | 标准库 `TcpListener` 手写 HTTP/1.1，处理路由、请求校验、限流并发与优雅退出；内嵌页面 | 依赖 `scanner::scan` 与 `Filter` |
| 前端页面 | `assets/index.html` | 内嵌到二进制的单页界面，通过 `include_bytes!` 编入；提供搜索、筛选、刷新与详情弹窗 | 只通过 `/api/ports` 与后端交互 |
| 集成测试 | `tests/cli.rs`、`tests/native_scan.rs`、`tests/web.rs` | 创建真实 TCP/UDP Socket 验证 CLI、采集与 Web API | 依赖编译后的二进制或库接口 |
| CI | `.github/workflows/ci.yml` | macOS 与 Windows 双平台执行格式、Clippy、测试、发布构建 | 调用 Cargo 标准命令 |

修改边界约定：采集逻辑只放在 `scanner.rs`，HTTP 协议处理只放在 `web.rs`，CLI 展示只放在 `main.rs`；前端资源只有 `assets/index.html`，不要引入 Node.js 或独立前端服务。

## 接口与异常契约

### CLI

- 无子命令时等价于 `list`（`ListArgs::default()`）。
- `list` 参数：`--port <u16>`、`--protocol tcp|udp`、`--pid <u32>`、`--search <字符串>`、`--all`、`--json`。
- `show <port> [--json]`：内部构造 `port = Some(port)` 且 `all = true` 的筛选条件，展示活动 TCP 连接。
- `web [--bind <SocketAddr>]`：默认 `127.0.0.1:8787`。
- 输出：文本模式为固定列宽表格（`PORT PROTO FAMILY STATE LOCAL ADDRESS PID PROCESS`），`show` 追加绑定范围、远端地址与进程详情；无结果时输出 `No matching ports visible to the current user.`；末尾输出 `N sockets · 平台 · 耗时 ms`。`--json` 输出格式化 `Snapshot` JSON。
- 告警：`Snapshot.warnings` 在文本与 JSON 模式下均写入 stderr（`Warning: ...`），不会污染 stdout 的机器可读输出。
- 无效参数由 `clap` 返回非零退出码（例如端口越界 `65536`）；`web --bind` 非回环地址返回错误并在 stderr 中包含 `loopback`。

### 采集（`scanner`）

- `pub fn scan(filter: &Filter) -> anyhow::Result<Snapshot>`。
- 同时枚举 IPv4/IPv6、TCP/UDP；`local_port == 0` 的未绑定 Socket 被跳过。
- 语义：TCP 状态为 `LISTEN` 或系统状态字符串；UDP 状态固定为 `BOUND`，`remote_endpoint` 为 `None`；TCP 监听 Socket 的远端为空。
- 端口归属：同一 Socket 可关联多个 PID，按 PID 去重升序；进程信息字段 `name`、`executable`、`user` 在不可读时为 `None`，CLI 展示为 `unknown` 或 `unavailable`。
- `exposure` 取值为 `loopback`、`all_interfaces`、`interface`，根据本地地址判断，不承诺外网可达性。
- 筛选：`Filter` 默认 `all = false`，仅保留 TCP `LISTEN` 与全部已绑定 UDP；`port`、`protocol`、`pid` 为精确匹配；`search` 对本地/远端地址、协议、状态、地址族及进程字段拼接后做去空白、小写化子串匹配。
- 排序：按 `(local_port, protocol, local_endpoint, remote_endpoint)` 升序。
- 降级与告警：单条 Socket 读取失败不中断整体扫描，计入 `skipped` 并在 `warnings` 中提示结果可能不完整；存在无进程归属或缺进程名的端口时追加权限/进程退出告警。
- 错误契约：`netstat2` 枚举失败返回 `Cannot read the operating system's socket tables`；系统时间早于 UNIX_EPOCH 时返回错误；其他 `anyhow` 错误原样向上传播。
- 用户解析：Windows 使用 `sysinfo::Users`；macOS 使用线程安全的 `libc::getpwuid_r`（缓冲区 16 KiB）；其他平台返回 `None`。
- 序列化契约：`Snapshot` 含 `ports`、`scanned_at_ms`、`elapsed_ms`、`platform`、`warnings`；`Protocol` 序列化为小写 `tcp`/`udp`；`ProcessInfo` 字段可缺省为 `null`。

### Web API（`web`）

- `serve(address: SocketAddr) -> anyhow::Result<()>`；非回环地址在绑定前即被拒绝（`ensure!`）。
- 运行参数：4 个请求工作线程、待处理队列 16、单请求上限 16 KiB、读写超时 5 秒；主线程以 25 ms 间隔轮询 `accept`。
- 路由：
  - `GET /`：返回内嵌 `assets/index.html`（`text/html; charset=utf-8`），附带 CSP 等安全响应头。
  - `GET /api/ports`：查询串反序列化为 `Filter`，成功返回 200 与 `Snapshot` JSON。
  - 其他路径：404。
- 状态码契约：
  - 400：查询参数非法、请求行或请求头格式错误、非法路径、声明 GET 请求体或非零 `Content-Length`/`Transfer-Encoding`、请求不完整。
  - 405：非 `GET` 方法。
  - 431：请求头超过 16 KiB。
  - 503：已有扫描正在执行（`try_lock` 返回 `WouldBlock`），避免重复并发扫描。
  - 500：扫描互斥锁中毒，或 `scanner::scan` 返回错误；错误体为 `{"error": "..."}`。
  - 200：正常响应。
- 响应统一 `Connection: close`、`Cache-Control: no-store`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`；仅 HTML 响应附加 CSP（禁止外部资源，允许内联脚本与样式）。
- 退出契约：`ctrlc` 安装失败返回错误；收到中断后置位标志、停止 accept、关闭队列并等待所有工作线程结束。release profile 配置 `panic = "abort"`（`Cargo.toml:27`），worker panic 会直接终止进程；仅在 unwind 构建中，worker panic 才会使 `join` 返回错误并由 `serve` 向上返回（`src/web.rs:82-87`）。

## 构建与测试命令

前置条件：Rust 1.95+；macOS 需要 Xcode Command Line Tools；Windows 需要 MSVC 工具链与 Windows SDK。

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --release --locked
cargo install --path . --locked
```

常用运行命令：

```sh
cargo run --
cargo run -- list --port 8080 --protocol tcp --search node --json
cargo run -- show 8080
cargo run -- list --all --json
cargo run -- web --bind 127.0.0.1:8787
```

测试组织：`src/scanner.rs` 内含筛选逻辑单元测试；`tests/cli.rs` 验证二进制 JSON 输出与非法参数；`tests/native_scan.rs` 验证真实 Socket 采集、进程归属、`--all` 与 IPv6 展示；`tests/web.rs` 启动真实服务验证 API 与 400 响应。CI 在 macOS 与 Windows 上仅执行上述四条 Cargo 命令（`cargo fmt --all -- --check`、`cargo clippy --all-targets --locked -- -D warnings`、`cargo test --locked`、`cargo build --release --locked`），不执行 `cargo install` 或运行示例。

## 开发协议

- 开始改动前先阅读 `PROJECT_MEMORY.md`、`STATE.md`、`AGENTS.md`、`README.md` 与相关源码，确认当前基线提交。
- 仅在任务指定的隔离工作区/分支操作，不改动主工作区或无关仓库；不修改任务范围外的文件。
- 修改后至少执行与改动相关的 `cargo fmt`、`cargo clippy`、`cargo test`；涉及发布或 CI 变更时补跑 `cargo build --release --locked`。
- 保持接口契约稳定：变更 `Snapshot`/`Filter` 字段或 HTTP 状态码时，同步更新 `README.md`、测试与本文档。
- 测试使用真实本地 Socket，绑定 `127.0.0.1:0` / `[::1]:0` 让系统分配端口，避免固定端口冲突；Web 测试需自行清理子进程。
- 提交保持聚焦，使用简洁祈使句；未经任务明确要求不推送、不发布、不部署、不开 PR。
- 不写入任何凭据、令牌、私钥、个人路径或未公开的内部信息。
- 完成阶段性工作后更新 `STATE.md` 的基线、接续标记、待办与阻塞；决策变化时在本文件「决策记录」追加条目。

## 决策记录

- **D1 原生采集而非外部命令**：使用 `netstat2` 与 `sysinfo`，避免依赖系统命令输出格式差异，也便于跨 macOS/Windows。
- **D2 单 crate 分层**：`scanner`（数据）与 `web`（传输）作为库模块，`main` 仅做 CLI 编排，便于集成测试直接调用库接口。
- **D3 快照语义不合并**：同一端口可能对应多条 Socket、多个地址或协议，保留每条记录，不做端口聚合，避免掩盖真实绑定情况。
- **D4 UDP 用 `BOUND` 状态**：UDP 无 TCP 式监听状态，统一标记 `BOUND` 且不提供远端地址。
- **D5 进程退出容错**：逐条读取失败仅累计告警，不让整次扫描失败；独立告警覆盖进程信息缺失场景。
- **D6 Web 仅回环绑定**：在 `serve` 入口强制校验，防止把本机端口信息暴露到网络。
- **D7 单扫描互斥**：使用 `try_lock` 门闸，重复扫描直接返回 503 而非排队，保证响应及时且不并发重复采集。
- **D8 前端内嵌**：页面通过 `include_bytes!` 打包进二进制，无 Node.js 构建链，部署只需单一可执行文件。
- **D9 手写极简 HTTP**：仅支持 `GET`、固定路由与 `Connection: close`，配合请求大小上限、超时与安全响应头，在无额外 HTTP 依赖的前提下满足本地仪表盘需求。
- **D10 平台化用户解析**：Windows 走 `sysinfo` 用户表，macOS 走线程安全 `getpwuid_r`，其他平台明确降级为 `None`，不引入平台专用依赖到不支持的平台。
- **D11 文档补全作为独立变更**：在基线 `9c80741` 上仅新增/更新项目记忆与状态文档，不改动源码、构建配置、测试、README、CHANGELOG 与 CI，便于审计和回滚。
