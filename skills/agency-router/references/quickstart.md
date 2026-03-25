# Agency Codex Skills 高频速用手册

## 1. 先记这一个

- 不确定该用哪个 skill 时，先用 `$agency-router`。
- 它会根据你的需求推荐最合适的 `agency-*` skill，并给出可直接复制的调用方式。

```text
用 $agency-router 帮我判断这个需求最适合哪个 skill，并直接开始做
```

## 2. 高频 skill 推荐

| skill | 中文名称 | 适合场景 | 推荐说法 |
| --- | --- | --- | --- |
| `agency-router` | 总调度入口 | 总入口，不记名字时先用它 | `用 $agency-router 帮我判断这个需求最适合哪个 skill，并直接开始做` |
| `agency-frontend-developer` | 前端开发专家 | 前端页面、组件、交互、性能优化 | `用 $agency-frontend-developer 帮我实现这个页面并兼顾响应式和可维护性` |
| `agency-backend-architect` | 后端架构师 | 接口设计、服务拆分、数据库与缓存方案 | `用 $agency-backend-architect 帮我设计这个接口和存储方案` |
| `agency-code-reviewer` | 代码评审专家 | 评审改动、找 bug、看回归风险 | `用 $agency-code-reviewer review 当前改动，优先找 correctness 和回归风险` |
| `agency-ai-engineer` | AI工程师 | AI 接入、RAG、Agent 工作流、模型能力设计 | `用 $agency-ai-engineer 帮我设计这个 AI 流程并给出落地方案` |
| `agency-devops-automator` | devops自动化工程师 | CI/CD、部署、自动化、环境治理 | `用 $agency-devops-automator 帮我补这套部署和发布流程` |
| `agency-data-engineer` | 数据工程师 | 数据流、ETL、数据修复、数据平台 | `用 $agency-data-engineer 帮我设计数据链路和同步方案` |
| `agency-product-manager` | 产品经理 | 需求拆解、优先级、PRD、版本规划 | `用 $agency-product-manager 帮我把这个需求整理成可执行方案` |
| `agency-project-shepherd` | 项目推进官 | 任务推进、跨角色协调、执行分解 | `用 $agency-project-shepherd 帮我拆解这项工作并给推进计划` |
| `agency-api-tester` | API测试专家 | 接口测试、回归验证、测试用例设计 | `用 $agency-api-tester 帮我补接口测试和回归清单` |
| `agency-growth-hacker` | 增长黑客 | 增长、拉新、转化、活动设计 | `用 $agency-growth-hacker 帮我设计这个增长动作` |
| `agency-ui-designer` | UI设计师 | 界面样式、视觉层次、组件风格 | `用 $agency-ui-designer 帮我产出这页的界面设计方向` |
| `agency-technical-writer` | 技术写作专家 | 技术文档、方案说明、对内对外文档 | `用 $agency-technical-writer 帮我整理这份技术方案文档` |
| `agency-security-engineer` | 安全工程师 | 安全审计、漏洞风险、权限模型 | `用 $agency-security-engineer 帮我审查这个方案的安全风险` |
| `agency-database-optimizer` | 数据库优化专家 | SQL、索引、慢查询、表结构优化 | `用 $agency-database-optimizer 帮我分析这个库和 SQL 的优化点` |

## 3. 常见组合打法

| 任务类型 | 建议组合 | 用法说明 |
| --- | --- | --- |
| 需求到落地 | `$agency-product-manager` + `$agency-project-shepherd` + `$agency-backend-architect` | 先梳理需求，再拆计划，最后落技术方案 |
| 前后端联动 | `$agency-frontend-developer` + `$agency-backend-architect` | 前端交互与后端接口一起推进 |
| 交付前把关 | `$agency-code-reviewer` + `$agency-api-tester` + `$agency-security-engineer` | 评审、测试、安全三重检查 |
| AI 项目 | `$agency-ai-engineer` + `$agency-data-engineer` + `$agency-devops-automator` | 模型能力、数据链路、部署流程一起做 |
| 增长活动 | `$agency-growth-hacker` + `$agency-ui-designer` + `$agency-technical-writer` | 活动策略、页面表现、文案说明同步推进 |

## 4. 最省心的提问模板

```text
用 $agency-router 帮我处理这个需求。
项目：xxx
目标：我要新增/修复/重构/评审什么
位置：哪个目录、文件、类、接口
约束：哪些字段、接口、风格不能动
验证：要不要编译、测试、导出、截图
```
