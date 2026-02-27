# LLMGateway 任务拆分与责任划分

> 文档状态：Draft v1  
> 关联文档：
> - `docs/design/01-llmgateway-总体规划与任务边界.md`
> - `docs/design/02-llmgateway-端到端流程与里程碑.md`

---

## 1. 任务拆分原则

1. 每个任务必须有唯一 owner。
2. 每个任务必须有输入、输出和完成定义。
3. 任务边界不跨模块职责，避免“多人共享一任务”。
4. 依赖关系必须显式标注，阻塞条件可追踪。

---

## 2. 工作包（Work Packages）

| WP ID | 模块 | 任务内容 | 输入 | 输出 | Owner 角色 |
|---|---|---|---|---|---|
| WP-01 | Gateway API | 代理端点与协议入口 | 接口契约 | 可运行端点 + 校验逻辑 | Backend |
| WP-02 | Router/Failover | 多 Provider 路由与降级策略 | Provider 配置模型 | 路由执行器 + 降级日志 | Backend |
| WP-03 | Provider Adapter | 上游鉴权、转发、协议转换 | Provider 类型定义 | 适配器实现 + 错误映射 | Backend |
| WP-04 | Circuit Breaker | 熔断状态机与阈值策略 | 失败分类规则 | 熔断器组件 + 状态可视化数据 | Backend |
| WP-05 | Usage/Billing | token 解析与费用计算 | 定价表 + 响应样本 | 统计模块 + 费用明细 | Backend |
| WP-06 | Logging/Obs | trace_id、结构化日志、错误分类 | 日志规范 | 日志链路 + 排障字段 | Backend |
| WP-07 | Config Mgmt | Provider/映射/阈值配置管理 | 配置 schema | 配置读写与校验 | Backend |
| WP-08 | UI（可选 Should） | Provider/日志/映射管理页面 | 后端接口 | 管理界面最小闭环 | Frontend |
| WP-09 | QA & Validation | 自动化与验收测试 | 测试基线 | 测试报告 + 风险关闭记录 | QA |
| WP-10 | Docs & Ops | 文档、运维、发布材料 | 各阶段输出 | 发布手册 + 验收报告 | Tech Lead/Ops |

---

## 3. 依赖关系图（文字版）

1. `WP-01` 是 `WP-02/03` 的前置依赖。
2. `WP-02 + WP-03` 完成后，`WP-04/05/06/07` 才能稳定接入。
3. `WP-05/06/07` 是 `WP-08` 的接口基础。
4. `WP-01 ~ WP-08` 完成后，`WP-09` 进入系统级验收。
5. `WP-09` 通过后，`WP-10` 才能封版发布。

---

## 4. 阻塞条件定义

以下情况视为阻塞（Blocker）：

1. 核心接口契约未冻结。
2. P0 缺陷未关闭。
3. 上游兼容协议样本不足，无法验证。
4. 日志与脱敏规则未定，无法进入发布验收。

阻塞处理规则：

1. 24 小时内指定责任人和处理计划。
2. 超时未解除需升级到里程碑评审处理。

---

## 5. 任务完成定义（Task DoD）

每个工作包必须同时满足：

1. 功能实现完成并通过对应自动化测试。
2. 错误路径有明确返回，不允许静默吞错。
3. 日志字段满足排障需求（含 trace_id）。
4. 文档更新完成（接口、配置、限制、已知问题）。
5. 评审记录可追溯（结论、责任人、日期）。

---

## 6. RACI（角色职责）

| 事项 | R（负责执行） | A（最终负责） | C（咨询） | I（知会） |
|---|---|---|---|---|
| 架构与边界冻结 | Tech Lead | Tech Lead | Backend/QA | 全员 |
| 核心转发链路 | Backend | Backend Lead | Tech Lead | QA |
| 稳定性与熔断策略 | Backend | Backend Lead | QA/Ops | Frontend |
| 统计与费用准确性 | Backend | Product/Backend Lead | QA | Ops |
| 验收与发布 | QA/Ops | Tech Lead | Backend/Frontend | 全员 |

---

## 7. 需求变更对任务的影响规则

当需求新增或修改 Must 范围时：

1. 先更新 `01-总体规划与任务边界`。
2. 再更新本文件中的受影响工作包。
3. 最后更新里程碑与验收标准。

禁止直接改代码绕过文档变更流程。

