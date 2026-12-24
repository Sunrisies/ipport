# STATE

## 当前基线

- 基线提交：`9c80741`（「第一版发布」），工作树由该提交派生。
- 分支：`Sunrisies/melusine`（隔离 integration 工作区）。
- 集成结果：
  - 提交 `375da30` 中，来自 `Sunrisies/stickleback` 提交 `96f43d4` 的 `PROJECT_MEMORY.md`（blob `79ad5d232596d4c48fcb87c79cfbebe99d1a1e9d`）与 `STATE.md`（blob `e950cb10ffd521d8db8441718e76b3d6fc8bf649`）按 exact blob 导出并核对一致。
  - 提交 `375da30` 中，来自 `Sunrisies/wrasse` 提交 `f533ef6` 的 `AGENTS.md`（blob `66b5168973c17c6f3b4b26a6266de2ef2739824e`）按 exact blob 导出并核对一致。
- 文档状态：
  - `PROJECT_MEMORY.md`：已集成并同步修正复审问题，涵盖项目上下文、模块边界、接口与异常契约、构建测试命令、开发协议与决策记录；退出契约区分 release 下 `panic = "abort"` 与 unwind 构建下 worker panic 的处理，CI 说明限定为四条 Cargo 命令。
  - `AGENTS.md`：已集成并同步修正复审问题，包含会话记忆协议、项目目标、技术栈、常用命令、目录结构、关键约定与重要文件路径；已移除本机镜像重试建议。
  - `STATE.md`：在集成文档基础上汇总双分支文档状态与本轮复审返修结果。

## 真实任务范围

- 本次仅做文档集成与 `STATE.md` 汇总：在基线 `9c80741` 上按 exact blob 合入上述 `PROJECT_MEMORY.md`、`STATE.md`、`AGENTS.md`，随后按独立复审意见修订文档并更新 `STATE.md`；不包含代码功能改动、依赖升级、发布、推送、打标签或 PR 操作。
- 明确不修改：Rust 源码（`src/`）、`Cargo.toml`/`Cargo.lock`、测试（`tests/`）、`README.md`、`CHANGELOG`、`.github/`。
- 文档内容仅依据仓库内公开可见信息，不包含凭据、个人路径或其他敏感数据。

## 接续标记

- 接手者应从 `PROJECT_MEMORY.md` 获取项目上下文、模块边界、接口/异常契约、构建测试命令、开发协议与决策记录，并遵循 `AGENTS.md` 的会话记忆协议。
- 当前可验证事实对应基线 `9c80741`；若 HEAD 已前进，需先核对源码与文档是否一致再继续。
- 本次变更仅涉及文档文件，不产生代码层面的迁移或兼容性影响。

## 待办

- 等待后续任务明确具体代码或功能目标后再修改源码。
- 如后续变更涉及 `Snapshot`/`Filter` 字段、CLI 参数或 HTTP 状态码，需同步更新 `PROJECT_MEMORY.md`、`AGENTS.md`、`README.md` 与相关测试。

## 阻塞

- 无。
