# 功能地图

## Summary
- AutoPlan 是一个 Electron 桌面应用，用项目、需求、反馈、计划、任务、事件和附件组织自主开发循环。
- 用户通过 React 渲染层操作，渲染层经 `window.autoplan` 调用主进程 IPC，主进程由 `LoopService` 编排数据库、AI CLI 和文件系统。

## 用户可见功能
- 项目管理：创建、编辑、删除项目；项目包含名称、工作区路径、描述、CLI 后端配置和循环状态。
- 项目列表：展示项目总数、运行中数量、项目卡片、工作区路径、CLI 后端、循环间隔和更新时间；支持按项目名称、路径、备注搜索。
- 工作区页面：按 tab 展示概览、需求、反馈、任务与计划、事件、设置。
- 概览：展示需求数、计划数、任务完成数、当前阶段、当前/最近一次 CLI 操作、日志和循环状态。
- 需求管理：创建、编辑、删除需求；需求可绑定附件、CLI 后端、CLI 命令和 Codex 思考深度。
- 反馈管理：创建、编辑、删除反馈；反馈可绑定附件，并可像需求一样单独配置 CLI 后端。
- 附件输入：支持文件选择、拖拽文件、粘贴剪贴板图片；附件会保存原始名、MIME、大小、SHA256 和本地路径。
- 计划管理：展示计划文件、状态、任务进度、验收状态、哈希和更新时间；支持只读打开 Markdown 全文、刷新和错误重试。
- 任务管理：展示计划任务、状态、耗时、所属计划和运行上下文；支持按状态筛选，手动运行单个任务，停止运行中任务，打开所属计划。
- 需求/反馈联动计划：已生成计划的需求或反馈会显示计划状态与进度，可中断、恢复，或追加任务到计划。
- 事件流：展示最近事件、任务生命周期、循环错误、CLI 上下文和日志路径等运行记录。
- 工作区搜索：在需求、反馈、计划、任务、事件和附件字段中搜索，并按来源分组跳转到对应 tab。
- 循环设置：配置工作区路径、轮询间隔、验收命令、CLI 后端、CLI 命令路径和 Codex 思考深度。
- 循环控制：可启动、停止、手动运行一轮；启动后按间隔扫描待处理需求/反馈和计划任务。

## 自动化与执行功能
- 循环扫描：每轮扫描未完成、未中断、尚未生成计划的需求和反馈。
- 计划生成：对待处理需求/反馈串行生成计划，一次只处理一个输入，避免 AI CLI 并发。
- 文件式计划兼容：扫描工作区 `docs/plan` 下的 Markdown 计划文件并同步为计划记录。
- 任务执行：从可运行计划中取下一个任务执行，记录开始/结束时间、状态、耗时和事件。
- 验收执行：最终验收任务或计划验收会运行项目配置的验收命令；验收命令为空时跳过外部验收。
- 失败修复：任务或验收失败时，循环会记录事件，并按既有任务/计划上下文继续处理。
- 任务停止：停止项目循环或单个任务时会杀掉活跃子进程，并把运行中任务恢复到可再次运行的状态。
- 快照推送：主进程在状态变化后发送快照，渲染层通过 `useSnapshot` 自动刷新项目列表和工作区数据。

## CLI 后端能力
- 支持 Codex CLI 和 Claude CLI。
- Codex 是默认后端，支持 `low`、`medium`、`high` 三档 `codex_reasoning_effort`。
- Claude 通过非交互 print 模式执行，不使用 Codex session，也不使用 Codex 思考深度。
- CLI 后端可在项目级配置，也可在单条需求/反馈级覆盖。
- CLI 命令路径可留空使用默认命令名，也可显式填写路径。
- CLI 运行会记录日志、退出码、last message 写入错误、可读错误信息和活动行。

## 数据与状态
- 本地数据使用 `sql.js` 持久化到文件，写入时同时维护临时文件、镜像和备份。
- 主要表：`projects`、`project_states`、`requirements`、`feedback`、`attachments`、`scan_files`、`plans`、`plan_tasks`、`events`、`loop_state`。
- 启动迁移会补齐缺失列，创建默认项目，并把旧版单项目数据归属到默认项目。
- 项目快照包含项目列表、当前项目、循环状态、需求、反馈、附件、计划、任务、事件、扫描文件、当前操作和最近操作。

## 安全与边界
- 读取计划全文时会把计划路径解析到项目工作区内，并校验真实路径不能越出工作区。
- 删除项目只删除项目记录，不删除磁盘上的工作区文件。
- 同一个工作区路径不能被多个正在运行或忙碌的项目同时占用。
- 附件不会以内联二进制塞进 prompt；AI CLI 通过附件清单中的本地路径按需读取。

## 验证覆盖
- `npm run check` 覆盖 TypeScript 检查，以及主进程、CLI、附件、数据库、循环服务、预加载和脚本的 Node 语法检查。
- `npm run smoke` 覆盖核心闭环场景：空验收命令、需求级 Codex high 思考深度、反馈级 Claude 覆盖、Codex/Claude 隔离、计划阅读路径校验和搜索等关键路径。

## Related Modules
- `src/renderer/pages/ProjectsPage.tsx`：项目列表与项目管理 UI。
- `src/renderer/pages/WorkspacePage.tsx`：工作区 tab、循环配置、需求/反馈提交、搜索和快照消费。
- `src/renderer/components/IntakePanel.tsx`：需求/反馈列表、编辑、删除、中断、恢复和追加任务。
- `src/renderer/components/Composer.tsx`：正文输入、附件输入和单条 CLI 配置。
- `src/renderer/components/PlanLists.tsx`：计划阅读器和任务列表。
- `src/renderer/components/CodexLog.tsx`：CLI 活动日志展示。
- `src/renderer/utils/search.ts`：工作区聚合搜索。
- `src/preload.js`：`window.autoplan` API 暴露。
- `src/main.js`：IPC 处理、项目/需求/反馈 CRUD、计划读取和手动操作入口。
- `src/loopService.js`：循环状态机、计划生成、任务执行、验收、事件和快照。
- `src/agentCli.js`：Codex/Claude CLI 调用与日志处理。
- `src/attachments.js`：附件保存和元数据。
- `src/database.js`：本地数据库 schema、迁移和持久化。

## Sources
- `README.md`：产品定位、附件、CLI 后端、验证命令。
- `package.json`：运行、检查、冒烟、构建命令。
- `src/renderer/types.ts`：快照、实体、输入类型和 `AutoplanApi`。
- `src/renderer/pages/ProjectsPage.tsx`：项目管理 UI 功能。
- `src/renderer/pages/WorkspacePage.tsx`：工作区 tab、概览、设置、搜索和交互入口。
- `src/renderer/components/IntakePanel.tsx`：需求/反馈操作。
- `src/renderer/components/Composer.tsx`：输入框、附件和单条 CLI 配置。
- `src/renderer/components/PlanLists.tsx`：计划阅读器和任务列表。
- `src/renderer/utils/search.ts`：搜索候选、排序、分组和附件字段匹配。
- `src/main.js`：IPC 与计划读取路径边界。
- `src/preload.js`：渲染层 API 暴露。
- `src/loopService.js`：循环、任务、验收、事件、快照。
- `src/agentCli.js`：CLI 后端、Codex/Claude 参数和错误处理。
- `src/attachments.js`：附件持久化。
- `src/database.js`：数据库 schema 和迁移。
- `scripts/smoke-test.js`：核心回归场景。

