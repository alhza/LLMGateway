# cc-switch 深度分析

> 项目地址：[farion1231/cc-switch](https://github.com/farion1231/cc-switch)  
> 当前版本：v3.10.2  
> 技术栈：Tauri 2.8 (Rust) + React 18 + TypeScript + SQLite

---

## 一、项目定位

cc-switch 是一个跨平台桌面 GUI 应用，定位为 Claude Code / Codex / Gemini CLI 的 **All-in-One 管理平台**。代理服务是其核心子系统之一，但整体功能远超单纯的代理服务。

---

## 二、整体架构

```
┌─────────────────────────────────────────────────────────┐
│                  Frontend (React + TS)                   │
│  Components → Hooks → TanStack Query → Tauri IPC        │
└──────────────────────┬──────────────────────────────────┘
                       │ Tauri IPC (Commands)
┌──────────────────────▼──────────────────────────────────┐
│                  Backend (Rust + Tauri)                  │
│                                                          │
│  commands/          services/           database/        │
│  ├── provider.rs    ├── proxy.rs(86KB)  ├── dao/        │
│  ├── proxy.rs       ├── provider/       ├── migration.rs │
│  ├── mcp.rs         ├── skill.rs(64KB)  └── schema.rs   │
│  ├── usage.rs       ├── usage_stats.rs                  │
│  ├── failover.rs    ├── webdav.rs                       │
│  └── deeplink.rs    └── speedtest.rs                    │
│                                                          │
│  proxy/  ← 代理子系统（独立模块）                        │
│  ├── server.rs              ← HTTP 服务器启动            │
│  ├── handlers.rs            ← 请求入口处理器             │
│  ├── provider_router.rs     ← Provider 路由选择          │
│  ├── forwarder.rs (43KB)    ← 请求转发执行               │
│  ├── circuit_breaker.rs(17KB) ← 熔断器                  │
│  ├── failover_switch.rs     ← Failover 切换逻辑          │
│  ├── session.rs (17KB)      ← 会话管理                  │
│  ├── response_processor.rs(24KB) ← 响应处理             │
│  ├── model_mapper.rs        ← 模型名称映射               │
│  ├── body_filter.rs         ← 请求体过滤/修改            │
│  ├── thinking_rectifier.rs(22KB) ← Thinking修正         │
│  ├── http_client.rs (17KB)  ← HTTP 客户端               │
│  ├── error.rs / error_mapper.rs ← 错误处理              │
│  └── usage/                 ← 用量统计子模块             │
│      ├── parser.rs (31KB)   ← SSE 流解析 Token          │
│      ├── calculator.rs      ← 费用计算                  │
│      └── logger.rs (13KB)   ← 写入数据库                │
│                                                          │
│  providers/ ← 各 Provider 适配器                        │
│  ├── claude.rs (21KB)       ← Anthropic 适配            │
│  ├── codex.rs (10KB)        ← OpenAI 格式适配           │
│  ├── gemini.rs (13KB)       ← Google Gemini 适配        │
│  ├── auth.rs (7KB)          ← 鉴权（APIKey/SigV4/OAuth) │
│  ├── transform.rs (16KB)    ← 请求/响应格式转换          │
│  └── streaming.rs (17KB)    ← SSE 流式处理              │
└─────────────────────────────────────────────────────────┘
```

---

## 三、代理系统详析

### 3.1 代理服务器启动

**文件**：`src-tauri/src/proxy/server.rs`

代理服务在应用启动时自动启动，监听本地端口。支持的路由端点：

| 路径 | 说明 |
|------|------|
| `POST /v1/messages` | Anthropic Claude 消息接口 |
| `POST /v1/chat/completions` | OpenAI 兼容格式 |
| `POST /responses` | Codex 响应接口 |
| `GET /health` | 健康检查 |

### 3.2 请求处理流程

```
Client Request
    │
    ▼
handlers.rs（入口）
    │ 解析请求类型（Claude/OpenAI/Codex）
    ▼
provider_router.rs（路由选择）
    │ 按优先级 + 启用状态选择 Provider
    │ 跳过 Circuit Breaker 已 Open 的 Provider
    ▼
body_filter.rs（请求预处理）
    │ 模型名称映射（客户端模型名 → Provider 实际模型名）
    │ 过滤不支持的字段
    ▼
forwarder.rs（转发执行）
    │ 调用目标 Provider API
    │ 处理 Auth（API Key / AWS SigV4 / OAuth）
    ▼
response_processor.rs（响应处理）
    │ SSE 流：实时解析 Token 数据
    │ 非流：解析完整响应
    ▼
usage/parser.rs → calculator.rs → logger.rs
    │ Token 数据 → 费用计算 → 写入 SQLite
    ▼
将响应返回给 Client
```

### 3.3 Circuit Breaker（熔断器）

**文件**：`src-tauri/src/proxy/circuit_breaker.rs` (17.3KB)

```
三态状态机：
             失败超阈值
  Closed ──────────────► Open
    ▲                      │
    │ 试探成功              │ 超时后
    │                      ▼
    └─────────── Half-Open ◄┘
                  │
                  │ 试探失败 → 重回 Open
```

- **Closed（正常）**：正常转发所有请求，记录失败次数
- **Open（熔断）**：直接拒绝请求，不打压下游，等待冷却时间
- **Half-Open（半开）**：允许少量试探请求，成功则恢复 Closed

**配置参数**：
- `failure_threshold`：触发熔断的错误次数
- `success_threshold`：Half-Open 恢复到 Closed 的成功次数
- `timeout`：Open 状态的冷却时间

### 3.4 Failover（故障转移）

**文件**：`src-tauri/src/proxy/failover_switch.rs`

```
providers = [P1(优先级1), P2(优先级2), P3(优先级3)]

请求 → 尝试 P1 → 成功 → 返回
              → 失败 → 记录失败 → 尝试 P2
                              → 成功 → 返回  
                              → 失败 → 尝试 P3
                                     → 成功 → 返回
                                     → 失败 → 返回 502
```

可配置的降级策略：
- **顺序模式**：按优先级依次尝试
- **自动降级**：失败自动切到下一个，UI 可看到切换记录

### 3.5 SSE 流式 Token 解析

**文件**：`src-tauri/src/proxy/usage/parser.rs` (31.7KB)

SSE（Server-Sent Events）是 Claude API 的流式输出格式。cc-switch 在代理层实时拦截并解析：

```
Claude API SSE 流：
data: {"type":"message_start","message":{"usage":{"input_tokens":150}}}
data: {"type":"content_block_delta","delta":{"type":"text_delta","text":"Hello"}}
data: {"type":"message_delta","usage":{"output_tokens":80}}}
data: [DONE]

↓ parser.rs 实时解析

TokenUsage {
    input_tokens: 150,
    output_tokens: 80,
    cache_read_tokens: 0,
    cache_write_tokens: 0,
}
```

**特点**：
- 流式处理，不阻塞响应
- 同时支持 Anthropic SSE 格式和 OpenAI SSE 格式
- 解析完后通过 `calculator.rs` 计算费用，`logger.rs` 写入 DB

### 3.6 Thinking Token 修正

**文件**：`src-tauri/src/proxy/thinking_rectifier.rs` (22.6KB)

Claude 3.7 引入了 "Extended Thinking"，部分代理或供应商不支持该特性。`thinking_rectifier.rs` 会：
- 检测请求中是否包含 `thinking` 配置
- 自动调整 `budget_tokens` 避免超出 Provider 限制
- 供应商不支持时自动降级移除 thinking 配置

---

## 四、Provider 适配器层

### 4.1 支持的 Provider 类型

| Provider | 格式 | 文件 |
|----------|------|------|
| Anthropic Claude | 原生格式 | `providers/claude.rs` |
| OpenAI API | OpenAI 格式 | `providers/codex.rs` |
| Google Gemini | Gemini 格式 | `providers/gemini.rs` |
| AWS Bedrock | Claude on Bedrock | auth.rs 中 SigV4 鉴权 |

### 4.2 鉴权方式（auth.rs）

| 方式 | 适用场景 |
|------|----------|
| `API-Key: Bearer xxx` | 标准 API Key |
| `X-Api-Key: xxx` | Anthropic 原生格式 |
| AWS SigV4 签名 | AWS Bedrock |
| OAuth 2.0 | Google 官方 OAuth |

### 4.3 格式转换（transform.rs）

当 Claude Code 发送的是 Anthropic 格式，但目标 Provider 是 OpenAI 兼容格式时，`transform.rs` 负责：
```
Anthropic 格式 → OpenAI 格式（用于中间商 API）
OpenAI 格式   → Anthropic 格式（返回给 Claude Code）
```

---

## 五、模型映射

**文件**：`src-tauri/src/proxy/model_mapper.rs`  
**UI**：`src/components/common/ModelMappingEditor.vue`

```json
// 配置示例
{
  "claude-3-5-sonnet-20241022": "claude-3-5-sonnet",
  "claude-opus-4": "anthropic/claude-opus-4-5"
}
```

- 客户端（Claude Code）发送原始模型名
- 代理层透明替换为 Provider 实际支持的模型名
- 解决不同供应商模型名称不一致问题

---

## 六、用量统计系统

### 6.1 数据流

```
请求完成
  │
  ▼
response_processor.rs（解析响应体）
  │
  ▼
usage/parser.rs（提取 input/output tokens）
  │
  ▼
usage/calculator.rs（查询定价表 → 计算费用）
  │
  ├─ model_prices_and_context_window.json（799KB 内置定价表）
  │
  ▼
usage/logger.rs（写入 SQLite）
```

### 6.2 统计维度

| 维度 | 说明 |
|------|------|
| 按 Provider | 每个供应商的消耗汇总 |
| 按 Model | 每个模型的 Token 用量 |
| 按时间 | 日/周/月趋势图 |
| 请求明细 | 每条请求的完整 Token + 费用 |
| 总费用 | 所有 Provider 累计费用 |

---

## 七、其他重要功能

### 7.1 MCP Server 管理

**文件**：`src-tauri/src/mcp/`（Claude/Codex/Gemini/OpenCode 各一套）

- 统一界面管理三个 CLI 工具的 MCP 服务器配置
- 支持 `stdio` / `HTTP` / `SSE` 三种传输类型
- 自动同步到各 CLI 的配置文件

### 7.2 WebDAV 云同步

**文件**：`src-tauri/src/services/webdav.rs` + `webdav_sync.rs`

- 配置 WebDAV 服务器地址（坚果云/Nextcloud 等）
- 自动上传 SQLite 数据库到 WebDAV
- 多设备之间 Provider 配置同步

### 7.3 DeepLink 协议

**文件**：`src-tauri/src/deeplink/`

注册协议 `ccswitch://`，支持一键从 URL 导入：

```
ccswitch://import/provider?data=<base64编码的Provider配置>
ccswitch://import/mcp?data=<base64编码的MCP配置>
ccswitch://import/skill?name=<skill名>&repo=<仓库地址>
```

### 7.4 Session 历史查看

**文件**：`src-tauri/src/session_manager/`  
**UI**：`src/components/sessions/SessionManagerPage.tsx`

读取 Claude Code / Codex / Gemini 的本地对话历史文件，在 GUI 中展示对话记录、按关键词搜索。

### 7.5 速度测试

**文件**：`src-tauri/src/services/speedtest.rs`

批量测试各 Provider Endpoint 的 API 延迟，可视化展示，辅助选择最快的供应商。

### 7.6 环境变量冲突检测

**文件**：`src-tauri/src/services/env_checker.rs`

检测系统环境变量中是否有 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 等与代理配置冲突，提示用户处理。

---

## 八、数据存储

### 8.1 双层存储架构

```
SQLite (~/.cc-switch/cc-switch.db)        JSON (设备本地)
├── providers 表                           ├── 窗口状态
├── mcp_servers 表                         ├── 本地路径配置
├── prompts 表                             └── 非同步设置
├── skills 表
├── proxy_config 表
├── request_logs 表   ← 用量统计
├── failover_config 表
└── settings 表
```

### 8.2 数据库迁移

**文件**：`src-tauri/src/database/migration.rs`

版本化 Schema 管理，应用升级时自动执行迁移脚本，无需用户手动处理数据库。

---

## 九、总结：对 LLMGateway 的参考价值

| 模块 | 参考价值 | 优先级 |
|------|----------|--------|
| HTTP 代理服务器架构 | ⭐⭐⭐⭐⭐ | P0 |
| Provider 路由 + Failover 逻辑 | ⭐⭐⭐⭐⭐ | P0 |
| Circuit Breaker 实现 | ⭐⭐⭐⭐ | P1 |
| SSE 流式 Token 解析 | ⭐⭐⭐⭐ | P1 |
| 模型名称映射 | ⭐⭐⭐⭐ | P1 |
| Provider 类型适配器 | ⭐⭐⭐⭐ | P1 |
| 费用计算 + 内置定价表 | ⭐⭐⭐ | P2 |
| WebDAV 云同步 | ⭐⭐ | P3 |
| DeepLink 协议 | ⭐⭐ | P3 |
