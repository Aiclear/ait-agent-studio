# AgentX Services 模块详细说明

## 概述

`agentx-services` 是 AgentX 应用的核心服务层，提供了应用程序所需的所有业务逻辑功能。该模块遵循单一职责原则，将不同领域的功能划分为独立的服务，通过事件总线（EventBus）进行解耦通信。

## 模块结构

```
crates/agentx-services/
├── src/
│   ├── lib.rs                  # 模块入口，导出所有服务
│   ├── agent_config_service.rs # 代理配置服务
│   ├── agent_service.rs        # 代理和会话管理服务
│   ├── ai_service.rs           # AI 代码辅助服务
│   ├── config_watcher.rs       # 配置文件监控服务
│   ├── message_service.rs     # 消息发送服务
│   ├── persistence_service.rs  # 消息持久化服务
│   └── workspace_service.rs   # 工作区和任务管理服务
└── Cargo.toml                  # 依赖配置
```

## 服务详细说明

### 1. AgentConfigService - 代理配置服务

**文件**: `src/agent_config_service.rs`

**职责**: 管理 AI 代理的配置，包括 CRUD 操作、验证、持久化和热重载。

#### 核心功能

##### 数据结构

```rust
pub struct AgentConfigService {
    configs: Arc<RwLock<HashMap<String, AgentConfig>>>,
    config_dir: PathBuf,
    event_hub: Option<EventHub>,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(config_dir: PathBuf) -> Self` | 创建新的配置服务 |
| `set_event_hub(&mut self, hub: EventHub)` | 设置事件总线 |
| `load_configs(&self) -> Result<()>` | 从磁盘加载所有配置 |
| `save_config(&self, config: AgentConfig) -> Result<()>` | 保存配置到磁盘 |
| `delete_config(&self, name: &str) -> Result<()>` | 删除配置 |
| `get_config(&self, name: &str) -> Option<AgentConfig>` | 获取指定配置 |
| `list_configs(&self) -> Vec<AgentConfig>` | 列出所有配置 |
| `validate_config(&self, config: &AgentConfig) -> Result<()>` | 验证配置有效性 |
| `get_default_config(&self) -> Option<AgentConfig>` | 获取默认配置 |
| `set_default_config(&self, name: &str) -> Result<()>` | 设置默认配置 |

#### 设计特点

- **线程安全**: 使用 `Arc<RwLock<>>` 实现并发安全访问
- **事件驱动**: 配置变更时发布 `AgentConfigEvent` 事件
- **自动验证**: 保存配置前自动验证配置有效性
- **文件持久化**: 配置以 JSON 文件存储在 `~/.agentx/agents/ 目录下
- **默认配置**: 支持设置默认代理配置

---

### 2. AgentService - 代理服务

**文件**: `src/agent_service.rs`

**职责**: 管理 AI 代理的生命周期和会话。

#### 核心功能

##### 数据结构

```rust
pub struct AgentService {
    agent_manager: Arc<RwLock<AgentManagerInner>>,
    event_hub: EventHub,
    app_env: AppEnv,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(event_hub: EventHub, app_env: AppEnv) -> Self` | 创建新的代理服务 |
| `start_agent(&self, config_name: String, session_id: Option<String>) -> Result<String>` | 启动代理并返回会话 ID |
| `stop_agent(&self, session_id: &str) -> Result<()>` | 停止指定会话的代理 |
| `stop_all_agents(&self) -> Result<()>` | 停止所有代理 |
| `get_agent_status(&self, session_id: &str) -> Option<AgentStatus>` | 获取代理状态 |
| `list_active_sessions(&self) -> Vec<String>` | 列出所有活动会话 |
| `send_message(&self, session_id: &str, message: String) -> Result<()>` | 发送消息给代理 |
| `send_agent_thought(&self, session_id: &str, thought: String) -> Result<()>` | 发送思考内容 |

#### 设计特点

- **代理生命周期管理**: 管理代理进程的启动、停止和状态监控
- **会话管理**: 支持多会话并发
- **事件集成**: 通过事件总线发布会话更新事件
- **环境隔离**: 每个代理运行在独立的环境中

---

### 3. AIService - AI 代码辅助服务

**文件**: `src/ai_service.rs`

**职责**: 提供基于 AI 的代码辅助功能，包括代码注释、解释和改进。

#### 核心功能

##### 数据结构

```rust
#[derive(Clone)]
pub struct AIService {
    client: ApiClient,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(config: AIServiceConfig) -> Result<Self>` | 创建新的 AI 服务 |
| `comment_code(&self, code: &str, language: &str) -> Result<String>` | 为代码添加注释 |
| `comment_code_with_schema(language: &str, code: &str) -> Result<CodeCommentResponse>` | 带 schema 验证的代码注释 |
| `explain_code(&self, code: &str, language: &str) -> Result<String>` | 解释代码功能 |
| `improve_code(&self, code: &str, language: &str, context: Option<&str>) -> Result<String>` | 改进代码质量 |

#### 设计特点

- **OpenAI 兼容 API**: 支持任何 OpenAI 兼容的 API 接口
- **Schema 验证**: 使用 JSON Schema 验证 API 响应格式
- **语言支持**: 支持多种编程语言
- **错误处理**: 完善的错误处理和重试机制

---

### 4. ConfigWatcher - 配置文件监控服务

**文件**: `src/config_watcher.rs`

**职责**: 监控配置文件的变化，自动重新加载配置。

#### 核心功能

##### 数据结构

```rust
pub struct ConfigWatcher {
    watcher: Arc<Mutex<Option<RecommendedWatcher>>>,
    watcher_handle: Option<JoinHandle<()>>,
    configs_dir: PathBuf,
    event_hub: EventHub,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(configs_dir: PathBuf, event_hub: EventHub) -> Result<Self>` | 创建新的配置监控器 |
| `start_watching(&self) -> Result<()>` | 开始监控配置文件 |
| `stop_watching(&mut self)` | 停止监控 |

#### 设计特点

- **热重载**: 配置文件变更时自动重新加载
- **事件通知**: 文件变更时发布 `AgentConfigEvent::ConfigChanged` 事件
- **防抖处理**: 使用 500ms 防抖避免频繁重载
- **优雅停止**: 支持优雅停止监控线程

---

### 5. MessageService - 消息发送服务

**文件**: `src/message_service.rs`

**职责**: 处理用户消息的发送和与事件总线的交互。

#### 核心功能

##### 数据结构

```rust
#[derive(Clone)]
pub struct MessageService {
    event_hub: EventHub,
    agent_service: AgentService,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(event_hub: EventHub, agent_service: AgentService) -> Self` | 创建新的消息服务 |
| `send_user_message(session_id: &str, content: UserMessageContent) -> Result<()>` | 发送用户消息 |

#### 设计特点

- **事件驱动**: 通过事件总线发布消息相关事件
- **代理集成**: 与 AgentService 集成发送消息给代理
- **内容类型**: 支持多种内容类型（文本、图片等）

---

### 6. PersistenceService - 消息持久化服务

**文件**: `src/persistence_service.rs`

**职责**: 将会话消息持久化到 JSONL 文件，支持历史消息加载。

#### 核心功能

##### 数据结构

```rust
pub struct PersistenceService {
    base_dir: PathBuf,
    accumulators: Arc<Mutex<HashMap<String, ChunkAccumulator>>,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(base_dir: PathBuf) -> Self` | 创建新的持久化服务 |
| `save_update(&self, session_id: &str, update: SessionUpdate) -> Result<()>` | 保存会话更新 |
| `flush_session(&self, session_id: &str) -> Result<()>` | 刷新会话的累积数据 |
| `load_session_messages(session_id: &str) -> Result<Vec<PersistedMessage>>` | 加载会话历史消息 |
| `session_file_exists(&self, session_id: &str) -> bool` | 检查会话文件是否存在 |

#### 关键设计

##### ChunkAccumulator - 块累积器

用于累积流式传输的消息块，在适当的时候刷新到磁盘：

- **AgentMessageChunk**: 累积代理消息块，类型变化时刷新
- **AgentThoughtChunk**: 累积代理思考内容，类型变化时刷新
- **UserMessageChunk**: 用户消息块直接写入，不累积
- **ToolCallUpdate**: 工具调用更新，终端状态时立即写入

##### 刷新策略

1. **类型变化触发刷新**: 当消息类型变化时，刷新之前累积的内容
2. **终端状态立即写入**: 工具调用完成/失败时立即写入
3. **非块更新立即写入**: 非块类型的更新立即写入
4. **会话结束刷新**: 会话结束时刷新所有累积数据

##### 存储格式

使用 JSONL 格式（每行一个 JSON 对象）：

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "update": { /* SessionUpdate */ }
}
```

---

### 7. WorkspaceService - 工作区和任务管理服务

**文件**: `src/workspace_service.rs`

**职责**: 管理工作区（项目文件夹）和任务的生命周期。

#### 核心功能

##### 数据结构

```rust
pub struct WorkspaceService {
    config: Arc<RwLock<WorkspaceConfig>>,
    config_path: PathBuf,
    event_hub: Option<EventHub>,
}
```

##### 主要方法

| 方法 | 描述 |
|------|------|
| `new(config_path: PathBuf) -> Self` | 创建新的工作区服务 |
| `set_event_hub(&mut self, hub: EventHub)` | 设置事件总线 |
| `add_workspace(&self, path: PathBuf) -> Result<Workspace>` | 添加工作区 |
| `remove_workspace(&self, workspace_id: &str) -> Result<()>` | 删除工作区 |
| `list_workspaces(&self) -> Vec<Workspace>` | 列出所有工作区 |
| `get_active_workspace(&self) -> Option<Workspace>` | 获取当前活动工作区 |
| `set_active_workspace(&self, workspace_id: &str) -> Result<()>` | 设置活动工作区 |
| `create_task(...) -> Result<WorkspaceTask>` | 创建任务 |
| `remove_task(&self, task_id: &str) -> Result<()>` | 删除任务 |
| `get_workspace_tasks(&self, workspace_id: &str) -> Vec<WorkspaceTask>` | 获取工作区任务 |
| `update_task_status(&self, task_id: &str, status: SessionStatus) -> Result<()>` | 更新任务状态 |
| `set_task_session(&self, task_id: &str, session_id: String) -> Result<()>` | 关联任务与会话 |

#### 设计特点

- **工作区管理**: 支持多个项目文件夹
- **任务管理**: 任务与工作区、会话关联
- **持久化**: 配置以 JSON 文件存储
- **事件驱动**: 工作区/任务变更时发布事件

## 服务间协作

### 事件总线集成

所有服务通过 `EventHub` 进行通信，主要事件类型：

1. **AgentConfigEvent**: 代理配置变更事件
2. **SessionUpdateEvent**: 会话更新事件
3. **WorkspaceUpdateEvent**: 工作区更新事件
4. **CodeSelectionEvent**: 代码选择事件
5. **PermissionRequestEvent**: 权限请求事件

### 典型数据流

```
用户操作 → Service → EventHub → 订阅者更新
```

## 依赖关系

```
agentx-services
├── agentx-event-bus    # 事件总线
├── agentx-types      # 类型定义
├── agent_client_protocol  # 代理客户端协议
├── anyhow            # 错误处理
├── tokio             # 异步运行时
├── serde             # 序列化
├── serde_json        # JSON 序列化
├── chrono            # 时间处理
├── reqwest           # HTTP 客户端
├── notify            # 文件系统监控
├── schemars          # JSON Schema
└── validator         # 数据验证
```

## 设计原则

1. **单一职责**: 每个服务只负责一个领域的功能
2. **线程安全**: 使用 `Arc<RwLock<>>` 和 `Arc<Mutex<>>` 确保并发安全
3. **事件驱动**: 通过事件总线解耦服务间通信
4. **错误处理**: 使用 `anyhow::Result` 统一错误处理
5. **异步编程**: 使用 `async/await` 实现异步操作
6. **可测试**: 服务可独立测试
7. **可扩展**: 易于添加新服务
