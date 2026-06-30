# WIKI 索引

## 说明
- 本 WIKI 只收录已由源码、配置、文档或人工确认支撑的项目知识。
- 初始化阶段只建立目录和索引；暂不凭空生成模块页面。

## 目录
- `CONCEPTS/`：跨模块概念、业务规则、数据模型语义。
- `MODULES/`：模块职责、边界、关键入口和上下游关系。
- `HOWTOS/`：可复用操作步骤、开发流程和排障步骤。
- `DECISIONS/`：重要架构或流程决策的背景、取舍和证据。

## 重要页面
- [功能地图](CONCEPTS/feature-map.md)：当前程序具备的用户功能、自动化能力、CLI 后端、数据状态和验证覆盖。

## 已验证来源
- `README.md`
- `package.json`
- `vite.config.ts`
- CodeGraph 查询：`项目架构概览：入口文件、主要模块、React 组件、状态流、测试和脚本`
- CodeGraph 查询：`src/main.js src/database.js src/loopService.js src/agentCli.js src/attachments.js src/preload.js functions responsibilities IPC database schema autonomous loop agent CLI attachments`
- CodeGraph 查询：`AutoPlan 全部功能清单：ProjectsPage WorkspacePage IntakePanel Composer PlanLists CodexLog SearchResults useSnapshot window.autoplan IPC handlers loopService database agentCli attachments smoke test README`
- CodeGraph 查询：`AutoplanApi src/renderer/types.ts src/preload.js useSnapshot snapshot updates app:updated exposed APIs createProject updateProject deleteProject configure start stop runTask stopTask readPlan addAttachments addRequirement addFeedback search`
