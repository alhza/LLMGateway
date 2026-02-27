# code-switch 深度分析

> 项目地址：[daodao97/code-switch](https://github.com/daodao97/code-switch)  
> 技术栈：Go 1.24+ + Wails 3 + Vue 3 + TypeScript + SQLite  
> 定位：Claude Code & Codex **多供应商代理与管理工具**

---

## 一、项目定位

code-switch 聚焦于"代理"本身，相比 cc-switch 更轻量，去掉了复杂的桌面功能（WebDAV/DeepLink/Session查看器等），核心是一个**优雅的本地 HTTP 代理中间件**，配套简洁的 GUI 管理界面。

---

## 二、整体架构

```
┌───────────────────────────────────────────┐
│           Frontend (Vue 3 + TS)           │
│  Main/  Logs/  Mcp/  Skill/  Setting/    │
└──────────────────┬────────────────────────┘
                   │ Wails 3 IPC
┌──────────────────▼────────────────────────┐
│              Backend (Go)                 │
│                                           │
│  main.go（入口）                           │
│  ├── ProviderRelayService → 启动 :18100   │
│  ├── ClaudeSettingsService → 改配置文件   │
│  ├── CodexSettingsService  → 改配置文件   │
│  ├── ProviderService       → CRUD         │
│  ├── LogService            → 请求日志     │
│  ├── MCPService            → MCP 管理     │
│  ├── SkillService          → Skill 管理   │
│  ├── ImportService         → 配置导入     │
│  ├── AppSettingsService    → 应用设置     │
│  └── AutoStartService      → 开机自启动   │
│                                           │
│  resources/model-pricing/                 │
│  └── model_prices_and_context_window.json │
│      (799KB，内置模型定价表)               │
└───────────────────────────────────────────┘
```

---

## 三、核心机制：ProviderRelayService

**文件**：`services/providerrelay.go`（15.7KB）

### 3.1 启动流程

```go
// main.go 中
providerRelay := services.NewProviderRelayService(providerService, ":18100")
go func() {
    providerRelay.Start() // 启动 HTTP 代理服务器
}()

// 同时自动更新 CLI 配置
claudeSettings := services.NewClaudeSettingsService(providerRelay.Addr())
claudeSettings.UpdateConfig() // ~/.claude/claude.json → 指向 http://127.0.0.1:18100

codexSettings := services.NewCodexSettingsService(providerRelay.Addr())
codexSettings.UpdateConfig() // ~/.codex/config.yaml → 指向 http://127.0.0.1:18100
```

### 3.2 代理端点

| 路径 | 转发目标 |
|------|----------|
| `POST /v1/messages` | 配置的 Claude 供应商 |
| `POST /responses` | 配置的 Codex 供应商 |

### 3.3 核心路由逻辑（proxyHandler）

```go
func proxyHandler(w http.ResponseWriter, r *http.Request) {
    // 1. 获取已启用的 Provider 列表（按优先级排序）
    providers := providerService.GetEnabledProviders()
    
    // 2. 遍历尝试，失败自动降级
    for _, provider := range providers {
        err := forwardRequest(w, r, provider)
        if err == nil {
            return // 成功
        }
        // 记录失败，继续尝试下一个
        logFailure(provider, err)
    }
    
    // 3. 所有 Provider 都失败
    http.Error(w, "all providers failed", 502)
}
```

### 3.4 请求转发

- 替换 `Host` / `Authorization` 头为目标 Provider 的配置
- 支持流式（SSE）和非流式两种模式
- 全程捕获请求/响应数据用于日志记录

---

## 四、服务模块详析

### 4.1 ProviderService（Provider 管理）

**文件**：`services/providerservice.go`（9KB）

管理供应商配置的 CRUD，数据结构：

```go
type Provider struct {
    ID       int64
    Name     string
    BaseURL  string     // API 地址，如 https://api.anthropic.com
    APIKey   string     // API 密钥
    Type     string     // "claude" | "codex"
    Priority int        // 优先级（越小越优先）
    Enabled  bool       // 是否启用
    
    // 模型映射
    ModelMapping map[string]string
    // 模型白名单
    ModelWhitelist []string
}
```

### 4.2 LogService（请求日志）

**文件**：`services/logservice.go`（15.8KB）

记录每条经过代理的请求，包含：

```
请求时间 | Provider | 模型 | 状态码 | 耗时
输入 Token | 输出 Token | 费用（¥）
请求摘要 | 错误信息
```

前端有专门的 `Logs/Index.vue`（18.7KB）页面展示请求日志，支持：
- 时间范围过滤
- Provider 过滤
- 模型过滤
- 按费用/Token数排序

### 4.3 ClaudeSettingsService

**文件**：`services/claudesettings.go`（3.2KB）

修改 Claude Code 的配置文件 `~/.claude/claude.json`：

```json
// 修改前（官方配置）
{
  "claudeApiUrl": "https://api.anthropic.com"
}

// 修改后（指向本地代理）
{
  "claudeApiUrl": "http://127.0.0.1:18100"
}
```

### 4.4 CodexSettingsService

**文件**：`services/codexsettings.go`（7KB）

修改 Codex 的配置文件 `~/.codex/config.yaml`：

```yaml
# 修改后
model: gpt-4o
provider: openai
providers:
  openai:
    base_url: http://127.0.0.1:18100
    api_key: any-key
```

### 4.5 MCPService（MCP 管理）

**文件**：`services/mcpservice.go`（17.5KB）

管理 Model Context Protocol 服务器配置，支持：
- 添加/删除/启用/禁用 MCP Server
- 自动同步到 Claude Code 和 Codex 的配置文件
- 支持 `stdio` / `HTTP` / `SSE` 模式

### 4.6 SkillService（Claude Skill 管理）

**文件**：`services/skillservice.go`（17.2KB）

- 扫描 GitHub 仓库中的 Claude Skill 包
- 一键安装到 `~/.claude/skills/` 目录
- 内置 2 个流行 Skill 仓库，支持自定义仓库

### 4.7 ImportService（配置导入）

**文件**：`services/importservice.go`（17.5KB）

从已有的 Claude Code / Codex 配置文件中导入：
- Provider API Key
- MCP Server 配置
- 现有的 Base URL 设置

---

## 五、模型映射与白名单

前端提供两个编辑器组件：

### 5.1 ModelMappingEditor

```json
// Provider 配置中的模型映射
{
  "claude-3-5-sonnet-20241022": "anthropic/claude-3-5-sonnet",
  "claude-3-opus-20240229": "anthropic/claude-3-opus"
}
```

客户端发送原始模型名 → 代理透明替换为 Provider 支持的模型名。

### 5.2 ModelWhitelistEditor

```json
// 白名单（仅允许以下模型通过）
["claude-3-5-sonnet-20241022", "claude-3-opus-20240229"]
```

不在白名单中的模型请求会被代理拦截并返回错误。

---

## 六、内置模型定价

**文件**：`resources/model-pricing/model_prices_and_context_window.json`（799KB）  
**解析**：`resources/model-pricing/price.go`（9KB）

包含主流模型的定价数据：

```json
{
  "claude-3-5-sonnet-20241022": {
    "input_cost_per_token": 0.000003,
    "output_cost_per_token": 0.000015,
    "max_tokens": 8096,
    "max_input_tokens": 200000
  }
}
```

每次请求结束后，根据 Token 数量自动计算费用。

---

## 七、日志查看界面（核心 UI）

**文件**：`frontend/src/components/Logs/Index.vue`（18.7KB）

这是 code-switch 最有特色的 UI 功能——详细的请求日志面板：

```
┌─────────────────────────────────────────────────────┐
│  请求日志                               [筛选] [导出] │
├──────┬────────────┬───────┬────────┬───────┬────────┤
│ 时间 │ Provider   │ 模型  │ 状态   │Tokens │ 费用   │
├──────┼────────────┼───────┼────────┼───────┼────────┤
│13:45 │ Claude官方 │ s-3.7 │  ✅    │ 1250  │ ¥0.02  │
│13:42 │ 第三方API  │ s-3.5 │  ❌    │ -     │ -      │
│13:40 │ Claude官方 │ opus  │  ✅    │ 3800  │ ¥0.19  │
└──────┴────────────┴───────┴────────┴───────┴────────┘
```

支持：
- 实时日志流（通过 Wails 事件推送）
- 用量热力图（`usageHeatmap.ts`）
- 详细请求展开查看

---

## 八、前端界面结构

```
frontend/src/components/
├── Main/Index.vue (41.9KB)     ← 主界面（Provider 管理）
├── Logs/Index.vue (18.7KB)     ← 请求日志
├── Mcp/index.vue (25.9KB)      ← MCP 管理
├── Skill/Index.vue (20.6KB)    ← Skill 管理
├── Setting/                    ← 设置页
│   ├── LanguageSwitcher.vue    ← 语言切换（中/英）
│   ├── ThemeSetting.vue        ← 主题设置
│   └── ShortcutInput.vue       ← 快捷键设置
└── common/
    ├── ModelMappingEditor.vue  ← 模型映射编辑器
    └── ModelWhitelistEditor.vue ← 白名单编辑器
```

---

## 九、数据存储

**数据库**：SQLite（通过 `services/servicestore.go` 初始化）

主要表：
- `providers`：Provider 配置
- `request_logs`：请求日志（Token 用量、费用、状态）
- `mcp_servers`：MCP 服务器配置

---

## 十、与 cc-switch 的差异总结

| 方面 | code-switch（本项目）| cc-switch |
|------|---------------------|-----------|
| **代码量** | 较小（约 12 万行） | 很大（40万+ 行） |
| **代理复杂度** | 中等（基础 Failover） | 很高（熔断+流解析+会话） |
| **UI 丰富度** | 专注代理相关功能 | 功能全面（Skills/Prompts/Sync...）|
| **学习成本** | 低，Go 代码清晰 | 高，Rust 代码复杂 |
| **定制难度** | 低，适合二次开发 | 高，模块耦合较深 |
| **核心亮点** | 简洁高效的代理路由 | 完整的 AI CLI 生态管理 |

---

## 十一、总结：对 LLMGateway 的参考价值

code-switch 是 LLMGateway 最直接的参考对象，因为：

1. **同样的目标**：多供应商代理 + 管理界面
2. **Go 实现，代码可读性高**：ProviderRelayService 的实现逻辑可以直接参考
3. **模型定价数据**：`model_prices_and_context_window.json` 可复用
4. **MCP 管理思路**：为未来扩展 MCP 提供参考

**核心参考点**：
- `services/providerrelay.go` → HTTP 代理核心实现逻辑
- `services/providerservice.go` → Provider 数据模型设计
- `services/logservice.go` → 请求日志记录方式
- `resources/model-pricing/` → 模型定价数据与解析
