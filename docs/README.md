# LLMGateway 文档目录

本目录包含 LLMGateway 中转服务的所有设计与分析文档。

## 目录结构

```
docs/
├── README.md                      # 本文件，文档索引
├── research/                      # 调研分析
│   ├── 01-reference-projects.md  # 参考项目概览
│   ├── 02-cc-switch-analysis.md  # cc-switch 深度分析
│   └── 03-code-switch-analysis.md # code-switch 深度分析
└── design/                        # 设计与实施规划
    ├── 01-llmgateway-总体规划与任务边界.md
    ├── 02-llmgateway-端到端流程与里程碑.md
    └── 03-llmgateway-任务拆分与责任划分.md
```

## 文档说明

| 文档 | 说明 |
|------|------|
| [参考项目概览](./research/01-reference-projects.md) | 两个开源项目的核心对比与关键结论 |
| [cc-switch 深度分析](./research/02-cc-switch-analysis.md) | farion1231/cc-switch 完整功能与架构分析 |
| [code-switch 深度分析](./research/03-code-switch-analysis.md) | daodao97/code-switch 完整功能与架构分析 |
| [LLMGateway 总体规划与任务边界](./design/01-llmgateway-总体规划与任务边界.md) | 明确 V1 范围边界、目标、模块职责和完成定义 |
| [LLMGateway 端到端流程与里程碑](./design/02-llmgateway-端到端流程与里程碑.md) | 固定阶段流程、里程碑、门禁规则和验收证据 |
| [LLMGateway 任务拆分与责任划分](./design/03-llmgateway-任务拆分与责任划分.md) | 工作包拆分、依赖关系、阻塞条件、RACI 与任务 DoD |
