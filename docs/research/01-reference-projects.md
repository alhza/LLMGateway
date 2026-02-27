# 参考项目概览

> 在开发 LLMGateway 中转服务之前，对两个成熟的开源项目进行了深度调研，作为功能规划的参考基础。

---

## 参考项目

| 项目 | 仓库 | Star 量级 | 维护状态 |
|------|------|-----------|----------|
| cc-switch | [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 活跃 | v3.10.2 |
| code-switch | [daodao97/code-switch](https://github.com/daodao97/code-switch) | 活跃 | 持续迭代 |

---

## 两个项目本质区别

### code-switch（daodao97）— 轻量代理中间件

**定位**：Claude Code & Codex 的 **多供应商代理路由工具**

**核心机制**：
```
应用启动 → 在本地 :18100 启动 HTTP 代理
         → 自动修改 Claude Code / Codex 配置文件指向本地代理
         → 所有 CLI 请求透明经过代理
         → 代理按优先级路由到正确的供应商，失败自动降级
```

**技术栈**：Go + Wails 3 + Vue 3

---

### cc-switch（farion1231）— 全功能 AI CLI 管理平台

**定位**：Claude Code / Codex / Gemini 的 **All-in-One 桌面管理工具**，代理只是其中一个子系统

**核心机制**：除了代理路由，还包括：Provider 管理、MCP 管理、Skills 管理、Prompts 管理、会话查看、WebDAV 同步、费用统计等完整生态

**技术栈**：Rust (Tauri 2.8) + React + TypeScript + SQLite

---

## 关键功能对比矩阵

| 功能 | cc-switch | code-switch | LLMGateway 是否需要 |
|------|:---------:|:-----------:|:-------------------:|
| **HTTP 代理服务器** | ✅ | ✅ | ✅ 核心 |
| **多 Provider 管理** | ✅ | ✅ | ✅ 核心 |
| **优先级路由** | ✅ | ✅ | ✅ 核心 |
| **自动降级 Failover** | ✅ | ✅ | ✅ 核心 |
| **熔断器 Circuit Breaker** | ✅ | ❌ | ✅ 建议 |
| **SSE 流式 Token 解析** | ✅ | ❌ | ✅ 建议 |
| **Token/费用统计** | ✅ | ✅(基础) | ✅ 建议 |
| **模型名称映射** | ✅ | ✅ | ✅ 建议 |
| **请求日志** | ✅ | ✅ | ✅ 建议 |
| **MCP Server 管理** | ✅ | ✅ | 可选 |
| **Claude Skills 管理** | ✅ | ✅ | 可选 |
| **Prompts 预设管理** | ✅ | ❌ | 可选 |
| **WebDAV 云同步** | ✅ | ❌ | 可选 |
| **DeepLink 协议** | ✅ | ❌ | 可选 |
| **速度测试** | ✅ | ❌ | 可选 |
| **Session 历史查看** | ✅ | ❌ | 可选 |
| **环境变量冲突检测** | ✅ | ❌ | 可选 |

---

## 核心结论

1. **两个项目都验证了"本地 HTTP 代理"模式的可行性**：所有 AI CLI 工具的配置都指向本地代理，代理负责路由和管理。

2. **最小可行的中转服务需要**：
   - HTTP 代理服务器（兼容 Anthropic + OpenAI 格式）
   - Provider 配置管理
   - 优先级路由 + 自动降级

3. **生产级需要额外实现**：
   - Circuit Breaker（熔断）防止雪崩
   - SSE 流式解析（实时统计 Token）
   - 费用计算（内置模型定价）

---

## 深入分析文档

- [cc-switch 深度分析](./02-cc-switch-analysis.md)
- [code-switch 深度分析](./03-code-switch-analysis.md)
