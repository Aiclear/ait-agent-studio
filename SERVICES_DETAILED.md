# agentx-services 模块详解

## 1. 概述

`agentx-services` 是 AgentX 项目的**服务层核心模块**，提供了业务逻辑的封装和协调。它作为连接底层基础设施（AgentManager、EventHub）和上层 UI（Panels）的桥梁，实现了关注点分离和代码复用。

### 1.1 模块定位

```
┌──────────────────────────────────────────────────────────────────────┐
│                          架构层级关系                                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                      UI Layer (Panels)                         │   │
│  │  ConversationPanel | TaskPanel | SettingsPanel | ...         │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼ (通过 Action/ServiceRegistry)         │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                   agentx-services (服务层)                     │   │
│  │                                                              │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │   │
│  │  │ AgentService│ │MessageService│ │WorkspaceSvc │           │   │
│  │  ├─────────────┤ ├─────────────┤ ├─────────────┤           │   │
│  │  │ Persistence │ │AgentConfigSvc│ │  AiService  │           │   │
│  │  ├─────────────┤ └─────────────┘ └─────────────┘           │   │
│  │  │ConfigWatcher│                                              │   │
│  │  └─────────────┘                                              │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                   Infrastructure Layer                         │   │
│  │                                                              │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │   │
│  │  │AgentManager │ │  EventHub   │ │  File I/O   │           │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘           │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.2 服务清单

| 服务 | 文件 | 核心职责 |
|------|------|----------|
| **AgentService** | `agent_service.rs` | Agent 会话管理、状态追踪、Prompt 发送 |
| **MessageService** | `message_service.rs` | 消息发送、事件订阅封装、持久化初始化 |
| **PersistenceService** | `persistence_service.rs` | 会话消息持久化（JSONL 文件）、历史加载 |
| **WorkspaceService** | `workspace_service.rs` | 工作空间管理、任务管理、配置持久化 |
| **AgentConfigService** | `agent_config_service.rs` | Agent 配置 CRUD、热重载、验证 |
| **AiService** | `ai_service.rs` | OpenAI 兼容 API 调用、代码注释生成 |
| **ConfigWatcher** | `config_watcher.rs` | 配置文件监控、自动热重载 |

---

## 2. 服务注册表 (ServiceRegistry)

### 2.1 设计理念

`ServiceRegistry` 是一个**可克隆的服务容器**，解决了以下问题：

1. **全局访问问题**：后台任务无法直接访问 GPUI 的全局 `AppState`
2. **生命周期管理**：服务的初始化顺序和依赖关系
3. **线程安全**：`Arc` 包装确保多线程安全共享

### 2.2 结构定义

```rust
#[derive(Clone)]
pub struct ServiceRegistry {
    pub event_hub: EventHub,  // 事件总线（所有服务共享）
    agent_service: Option<Arc<AgentService>>,
    message_service: Option<Arc<MessageService>>,
    persistence_service: Option<Arc<PersistenceService>>,
    workspace_service: Option<Arc<WorkspaceService>>,
    agent_config_service: Option<Arc<AgentConfigService>>,
    ai_service: Option<Arc<AiService>>,
}
```

**设计要点**：

1. **`#[derive(Clone)]`**：所有字段都是 `Arc` 或 `EventHub`（内部也是 `Arc`），克隆成本极低
2. **`Option<Arc<T>>`**：服务是延迟初始化的，启动时可能还未准备好
3. **`pub event_hub`**：事件总线是公开的，所有服务共享同一个实例

### 2.3 访问模式

```rust
// Getter 模式：返回 Result，强制调用方处理未初始化情况
pub fn agent_service(&self) -> anyhow::Result<&Arc<AgentService>> {
    self.agent_service
        .as_ref()
        .ok_or_else(|| anyhow::anyhow!("AgentService not initialized"))
}

// Setter 模式：pub(crate) 限制只能在 crate 内部调用
pub(crate) fn set_agent_service(&mut self, service: Arc<AgentService>) {
    self.agent_service = Some(service);
}
```

### 2.4 初始化流程

```
AppState::init(cx)
    │
    ├──▶ 1. 创建 EventHub
    │
    ├──▶ 2. 创建 ServiceRegistry (event_hub.clone())
    │
    ├──▶ 3. 创建 WorkspaceService
    │       └──▶ workspace_service.set_event_hub(event_hub.clone())
    │       └──▶ services.set_workspace_service(Arc::new(ws))
    │
    ├──▶ 4. 创建 PersistenceService
    │       └──▶ services.set_persistence_service(Arc::new(ps))
    │
    └──▶ 5. 后续在 set_agent_manager() 中初始化其他服务
            │
            ├──▶ 创建 AgentService
            │       └──▶ agent_service.set_event_hub(event_hub.clone())
            │
            ├──▶ 创建 MessageService
            │       └──▶ 依赖 event_hub, agent_service, persistence_service
            │
            ├──▶ 创建 AgentConfigService
            │       └──▶ 依赖 agent_manager, event_hub
            │
            └──▶ 创建 AiService
                    └──▶ 依赖 models config
```

---

## 3. AgentService - Agent 会话管理服务

### 3.1 核心职责

AgentService 是 **AgentManager 的高级封装**，提供：

1. **会话生命周期管理**：创建、恢复、加载、关闭、取消
2. **会话状态追踪**：Active/Idle/InProgress/Completed/Failed/Closed
3. **多 Agent 多会话**：支持 `agent_name -> session_id -> info` 的嵌套映射
4. **可用命令缓存**：存储 Agent 支持的 slash commands
5. **事件发布**：会话状态变更时发布事件到 EventHub

### 3.2 数据结构

```rust
pub struct AgentService {
    agent_manager: Arc<AgentManager>,  // 底层 Agent 管理器
    
    /// 嵌套 HashMap: agent_name -> (session_id -> session_info)
    sessions: Arc<RwLock<HashMap<String, HashMap<String, AgentSessionInfo>>>>,
    
    /// 正在加载历史的会话集合（用于持久化策略）
    loading_sessions: Arc<RwLock<HashSet<String>>>,
    
    /// 事件总线（可选，延迟设置）
    event_hub: Option<EventHub>,
}

/// 会话信息（内存中的状态）
#[derive(Clone, Debug)]
pub struct AgentSessionInfo {
    pub session_id: String,
    pub agent_name: String,
    pub created_at: DateTime<Utc>,
    pub last_active: DateTime<Utc>,
    pub status: SessionStatus,  // Active/Idle/InProgress/Completed/Failed/Closed
    
    /// 会话创建时的元数据（modes、models 等）
    pub new_session_response: Option<acp::NewSessionResponse>,
    
    /// 可用命令（slash commands）
    pub available_commands: Vec<AvailableCommand>,
}
```

**嵌套 HashMap 设计**：

```
sessions: HashMap<String, HashMap<String, AgentSessionInfo>>
         │                │
         │                └──▶ session_id -> AgentSessionInfo
         │
         └──▶ agent_name
             
示例：
{
  "claude": {
    "session_001": AgentSessionInfo { ... },
    "session_002": AgentSessionInfo { ... }
  },
  "cursor": {
    "session_003": AgentSessionInfo { ... }
  }
}
```

### 3.3 会话操作

#### 3.3.1 创建会话

```rust
/// 创建新会话（带 MCP 服务器和工作目录）
pub async fn create_session_with_mcp_and_cwd(
    &self,
    agent_name: &str,
    mcp_servers: Vec<acp::McpServer>,
    cwd: PathBuf,
) -> Result<String> {
    // 1. 获取 AgentHandle
    let agent_handle = self.get_agent_handle(agent_name).await?;

    // 2. 构建 ACP NewSessionRequest
    let mut request = acp::NewSessionRequest::new(cwd.clone());
    request.cwd = cwd;
    request.mcp_servers = mcp_servers;

    // 3. 调用 AgentManager 创建会话
    let new_session_response: acp::NewSessionResponse = agent_handle
        .new_session(request)
        .await
        .map_err(|e| anyhow!("Failed to create session: {}", e))?;

    let session_id = new_session_response.session_id.to_string();

    // 4. 更新内存中的会话信息
    let mut sessions = self.sessions.write().unwrap();
    let agent_sessions = sessions
        .entry(agent_name.to_string())
        .or_insert_with(HashMap::new);

    match agent_sessions.entry(session_id.clone()) {
        Entry::Occupied(mut entry) => {
            // 会话已存在，刷新元数据
            let info = entry.get_mut();
            info.status = SessionStatus::Active;
            info.new_session_response = Some(new_session_response);
        }
        Entry::Vacant(entry) => {
            // 新建会话
            entry.insert(AgentSessionInfo {
                session_id: session_id.clone(),
                agent_name: agent_name.to_string(),
                created_at: now,
                last_active: now,
                status: SessionStatus::Active,
                new_session_response: Some(new_session_response),
                available_commands: Vec::new(),
            });
        }
    }
    
    Ok(session_id)
}
```

#### 3.3.2 恢复 vs 加载会话

AgentService 提供了三种会话恢复方式：

| 方法 | 用途 | ACP 协议 |
|------|------|----------|
| `create_session` | 创建全新会话 | `session/new` |
| `resume_session` | 恢复已知会话（Agent 内存中可能还有） | `session/resume` |
| `load_session` | 从持久化存储加载历史（需要 Agent 支持） | `session/load` |

**关键区别**：

```rust
// resume_session: 假设 Agent 可能还保留着会话状态
pub async fn resume_session_with_mcp_and_cwd(
    &self,
    agent_name: &str,
    session_id: &str,
    mcp_servers: Vec<acp::McpServer>,
    cwd: PathBuf,
) -> Result<String> {
    // 调用 session/resume
    let resume_session_response: acp::ResumeSessionResponse = agent_handle
        .resume_session(request)
        .await?;
    
    // 转换为统一的 NewSessionResponse 格式
    let new_session_response = acp::NewSessionResponse::new(session_id.to_string())
        .config_options(resume_session_response.config_options)
        .models(resume_session_response.models)
        .modes(resume_session_response.modes);
    // ...
}

// load_session: 需要检查 Agent 能力
pub async fn load_session_with_mcp_and_cwd(
    &self,
    agent_name: &str,
    session_id: &str,
    mcp_servers: Vec<acp::McpServer>,
    cwd: PathBuf,
) -> Result<String> {
    // 先检查 Agent 是否支持 session/load
    let init_response = self.get_agent_init_response(agent_name).await
        .ok_or_else(|| anyhow!("Agent not initialized"))?;
    
    if !init_response.agent_capabilities.load_session {
        return Err(anyhow!("Agent '{}' does not support session/load", agent_name));
    }
    
    // 标记为正在加载（影响持久化策略）
    self.set_session_loading(session_id, true);
    
    let result = agent_handle.load_session(request).await;
    
    self.set_session_loading(session_id, false);
    // ...
}
```

#### 3.3.3 取消会话

```rust
/// 取消正在进行的会话操作
pub async fn cancel_session(&self, agent_name: &str, session_id: &str) -> Result<()> {
    // 1. 发送取消请求到 Agent
    let agent_handle = self.get_agent_handle(agent_name).await?;
    agent_handle.cancel(session_id.to_string()).await?;

    // 2. 更新会话状态为 Idle
    let mut sessions = self.sessions.write().unwrap();
    if let Some(agent_sessions) = sessions.get_mut(agent_name) {
        if let Some(info) = agent_sessions.get_mut(session_id) {
            info.status = SessionStatus::Idle;

            // 3. 发布状态更新事件
            if let Some(ref event_hub) = self.event_hub {
                let event = WorkspaceUpdateEvent::SessionStatusUpdated {
                    session_id: session_id.to_string(),
                    agent_name: agent_name.to_string(),
                    status: SessionStatus::Idle,
                    last_active: info.last_active,
                    message_count: 0,
                };
                event_hub.publish_workspace_update(event);
            }
        }
    }
    
    Ok(())
}
```

### 3.4 发送 Prompt

```rust
/// 发送用户消息到会话
pub async fn send_prompt(
    &self,
    agent_name: &str,
    session_id: &str,
    prompt: Vec<acp::ContentBlock>,
) -> Result<PromptResponse> {
    let agent_handle = self.get_agent_handle(agent_name).await?;
    
    // 1. 更新状态为 InProgress
    self.update_session_status(agent_name, session_id, SessionStatus::InProgress);
    
    // 2. 构建 ACP PromptRequest
    let request = acp::PromptRequest::new(
        acp::SessionId::from(session_id.to_string()),
        prompt
    );

    // 3. 调用 Agent
    let result = agent_handle
        .prompt(request)
        .await
        .map_err(|e| anyhow!("Failed to send prompt: {}", e))?;

    // 4. 更新状态为 Completed
    self.update_session_status(agent_name, session_id, SessionStatus::Completed);
    
    // 5. 更新活动时间
    self.update_session_activity(agent_name, session_id);

    Ok(result)
}
```

### 3.5 会话状态管理

```rust
/// 更新会话状态并发布事件
pub fn update_session_status(
    &self,
    agent_name: &str,
    session_id: &str,
    status: SessionStatus,
) {
    let mut sessions = self.sessions.write().unwrap();
    if let Some(agent_sessions) = sessions.get_mut(agent_name) {
        if let Some(info) = agent_sessions.get_mut(session_id) {
            info.status = status.clone();

            // 发布状态更新事件
            if let Some(ref event_hub) = self.event_hub {
                let event = WorkspaceUpdateEvent::SessionStatusUpdated {
                    session_id: session_id.to_string(),
                    agent_name: agent_name.to_string(),
                    status,
                    last_active: info.last_active,
                    message_count: 0,
                };
                event_hub.publish_workspace_update(event);
            }
        }
    }
}
```

### 3.6 可用命令管理

Agent 可以通过 `AvailableCommandsUpdate` 通知客户端支持的 slash commands：

```rust
/// 更新会话的可用命令
pub fn update_session_commands(
    &self,
    agent_name: &str,
    session_id: &str,
    commands: Vec<AvailableCommand>,
) {
    let mut sessions = self.sessions.write().unwrap();
    let agent_sessions = sessions
        .entry(agent_name.to_string())
        .or_insert_with(HashMap::new);

    match agent_sessions.entry(session_id.to_string()) {
        Entry::Occupied(mut entry) => {
            let info = entry.get_mut();
            info.available_commands = commands;
            info.last_active = Utc::now();
        }
        Entry::Vacant(entry) => {
            // 命令可能在会话信息之前到达，创建占位条目
            entry.insert(AgentSessionInfo {
                session_id: session_id.to_string(),
                agent_name: agent_name.to_string(),
                created_at: now,
                last_active: now,
                status: SessionStatus::Active,
                new_session_response: None,
                available_commands: commands,
            });
        }
    }
}
```

### 3.7 清理空闲会话

```rust
/// 清理超过指定空闲时间的会话
pub async fn cleanup_idle_sessions(&self, idle_duration: Duration) {
    let now = Utc::now();
    let mut sessions = self.sessions.write().unwrap();

    for (agent_name, agent_sessions) in sessions.iter_mut() {
        agent_sessions.retain(|session_id, info| {
            let idle_time = now.signed_duration_since(info.last_active);
            let should_keep = idle_time.num_seconds() < idle_duration.as_secs() as i64;

            if !should_keep {
                log::info!(
                    "Cleaning up idle session {} for agent {} (idle for {}s)",
                    session_id,
                    agent_name,
                    idle_time.num_seconds()
                );
            }

            should_keep
        });
    }
}
```

### 3.8 会话查询方法

```rust
/// 获取会话信息
pub fn get_session_info(
    &self,
    agent_name: &str,
    session_id: &str,
) -> Option<AgentSessionInfo>;

/// 列出所有工作空间会话
pub fn list_workspace_sessions(&self) -> Vec<AgentSessionInfo>;

/// 列出特定 Agent 的所有会话
pub fn list_workspace_sessions_for_agent(
    &self,
    agent_name: &str,
) -> Vec<AgentSessionInfo>;

/// 通过 session_id 跨 Agent 查找会话
pub fn get_session_by_id(&self, session_id: &str) -> Option<AgentSessionInfo>;

/// 获取会话所属的 Agent 名称
pub fn get_agent_for_session(&self, session_id: &str) -> Option<String>;

/// 获取会话的可用命令
pub fn get_session_commands(
    &self,
    agent_name: &str,
    session_id: &str,
) -> Option<Vec<AvailableCommand>>;
```

---

## 4. MessageService - 消息服务

### 4.1 核心职责

MessageService 是**消息交互的高级 API**，提供：

1. **消息发送封装**：验证会话 → 立即 UI 反馈 → 发送到 Agent
2. **事件订阅封装**：返回 `tokio::sync::mpsc::UnboundedReceiver`，方便 UI 层使用
3. **持久化初始化**：订阅 EventHub，自动保存消息到磁盘

### 4.2 结构定义

```rust
pub struct MessageService {
    event_hub: EventHub,
    agent_service: Arc<AgentService>,
    persistence_service: Arc<PersistenceService>,
}
```

### 4.3 发送消息

```rust
/// 发送用户消息到现有会话
///
/// 流程：
/// 1. 验证会话存在
/// 2. 发布用户消息到事件总线（立即 UI 反馈）
/// 3. 发送 prompt 到 Agent
pub async fn send_message_to_session(
    &self,
    agent_name: &str,
    session_id: &str,
    content_blocks: Vec<ContentBlock>,
) -> Result<PromptResponse> {
    // 1. 验证会话存在
    if self
        .agent_service
        .get_session_info(agent_name, session_id)
        .is_none()
    {
        return Err(anyhow!("Session not found: {}", session_id));
    }

    // 2. 发布用户消息到事件总线（立即 UI 反馈）
    // 这样 UI 可以立即显示用户消息，无需等待 Agent 响应
    for block in &content_blocks {
        self.publish_user_content_block(session_id, block);
    }

    // 3. 发送 prompt 到 Agent
    let result = self
        .agent_service
        .send_prompt(agent_name, session_id, content_blocks)
        .await
        .map_err(|e| anyhow!("Failed to send message: {}", e))?;

    Ok(result)
}
```

**设计亮点**：**乐观 UI 更新**

- 先发布事件让 UI 显示用户消息
- 再异步发送到 Agent
- 用户感知更快，体验更好

### 4.4 发布用户消息

```rust
/// 发布用户内容块到事件总线
pub fn publish_user_content_block(&self, session_id: &str, block: &ContentBlock) {
    // 转换协议类型
    let schema_block = match block {
        ContentBlock::Text(text) => {
            let text_content = TextContent::new(text.text.clone());
            ContentBlock::Text(text_content)
        }
        ContentBlock::Image(img) => {
            let image_content = ImageContent::new(img.data.clone(), img.mime_type.clone());
            ContentBlock::Image(image_content)
        }
        _ => return,
    };

    // 构建 SessionUpdateEvent
    let content_chunk = ContentChunk::new(schema_block);
    let user_event = SessionUpdateEvent {
        session_id: session_id.to_string(),
        agent_name: self.agent_service.get_agent_for_session(session_id),
        update: Arc::new(SessionUpdate::UserMessageChunk(content_chunk)),
    };

    // 发布到 EventHub
    self.event_hub.publish_session_update(user_event);
}
```

### 4.5 订阅会话更新

```rust
/// 订阅会话更新，返回 channel receiver
///
/// 优势：
/// 1. 调用方可以使用 select! 合并多个流
/// 2. 可以控制处理上下文（如在 GPUI 任务中）
/// 3. 生命周期管理更清晰（channel 断开自动停止）
pub fn subscribe_session_updates(
    &self,
    session_id: Option<String>,
) -> tokio::sync::mpsc::UnboundedReceiver<SessionUpdateEvent> {
    let (tx, rx) = tokio::sync::mpsc::unbounded_channel();

    // 订阅 EventHub
    self.event_hub.subscribe_session_updates(move |event| {
        // 可选的 session_id 过滤
        if let Some(ref filter_id) = session_id {
            if &event.session_id != filter_id {
                return;  // 不匹配，跳过
            }
        }

        // 发送到 channel
        let _ = tx.send(event.clone());
    });

    rx
}
```

**为什么返回 Channel 而不是直接回调**：

| 特性 | 直接回调 | Channel 封装 |
|------|----------|--------------|
| 执行上下文 | 发布者线程 | 接收者控制 |
| 阻塞影响 | 阻塞发布者 | 不影响发布者 |
| 多流合并 | 困难 | `select!` 支持 |
| 生命周期 | 需管理 SubscriptionId | Channel 自动管理 |

### 4.6 持久化订阅初始化

```rust
/// 初始化持久化订阅
///
/// 订阅 EventHub，自动保存消息到磁盘
/// 应该在 MessageService 创建后调用
pub fn init_persistence(&self) {
    let persistence_service = self.persistence_service.clone();
    let event_hub = self.event_hub.clone();
    let agent_service = self.agent_service.clone();

    // 订阅会话更新，自动持久化
    event_hub.subscribe_session_updates(move |event| {
        let session_id = event.session_id.clone();
        let update = (*event.update).clone();
        let agent_name = event.agent_name.clone();
        let service = persistence_service.clone();
        let agent_svc = agent_service.clone();

        // 处理 AvailableCommandsUpdate（更新 AgentService 缓存）
        if let SessionUpdate::AvailableCommandsUpdate(ref commands_update) = update {
            if let Some(agent_name) = agent_name.clone() {
                agent_svc.update_session_commands(
                    &agent_name,
                    &session_id,
                    commands_update.available_commands.clone(),
                );
            }
        }

        // 决定是否需要持久化
        let is_loading = agent_name.is_some() && agent_svc.is_session_loading(&session_id);
        let should_persist = if is_loading {
            // 正在加载历史：检查是否已有持久化文件
            // 如果没有，才需要持久化（避免重复）
            let mut policy_map = load_policy.lock().unwrap();
            let entry = policy_map.entry(session_id.clone()).or_insert_with(|| {
                !service.session_file_exists(&session_id)
            });
            *entry
        } else {
            // 正常会话：总是持久化
            true
        };

        // 异步保存
        if should_persist {
            smol::spawn(async move {
                if let Err(e) = service.save_update(&session_id, update).await {
                    log::error!("Failed to persist message: {}", e);
                }
            }).detach();
        }
    });

    // 订阅工作空间事件，会话结束时刷新缓冲区
    let persistence_service_ws = self.persistence_service.clone();
    event_hub.subscribe_workspace_updates(move |event| {
        if let WorkspaceUpdateEvent::SessionStatusUpdated {
            session_id, status, ..
        } = event
        {
            // 会话完成或空闲时刷新
            if matches!(status, SessionStatus::Completed | SessionStatus::Idle) {
                let service = persistence_service_ws.clone();
                let session_id = session_id.clone();

                smol::spawn(async move {
                    let _ = service.flush_session(&session_id).await;
                }).detach();
            }
        }
    });
}
```

---

## 5. PersistenceService - 持久化服务

### 5.1 核心职责

PersistenceService 负责**会话消息的磁盘持久化**：

1. **消息累积**：流式消息（AgentMessageChunk、AgentThoughtChunk）需要合并
2. **工具调用追踪**：只保留每个 tool_call_id 的最新状态
3. **JSONL 格式**：每行一个 JSON 对象，便于追加和解析
4. **历史加载**：从文件恢复会话历史

### 5.2 存储格式

```
sessions/
├── session_001.jsonl
├── session_002.jsonl
└── session_003.jsonl
```

**JSONL 文件格式**：

```json
{"timestamp": "2024-01-15T10:30:00Z", "update": {"type": "UserMessageChunk", ...}}
{"timestamp": "2024-01-15T10:30:01Z", "update": {"type": "AgentMessageChunk", ...}}
{"timestamp": "2024-01-15T10:30:05Z", "update": {"type": "ToolCallUpdate", ...}}
```

### 5.3 核心数据结构

```rust
/// 持久化消息条目
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PersistedMessage {
    /// ISO 8601 格式时间戳
    pub timestamp: String,
    /// 会话更新内容
    pub update: SessionUpdate,
}

/// 块累积器类型
enum AccumulatedChunkType {
    AgentMessage,
    AgentThought,
    UserMessage,
    Empty,
}

/// 块累积器
/// 用于合并流式消息块
struct ChunkAccumulator {
    first_timestamp: String,
    chunk_type: AccumulatedChunkType,
    
    // AgentMessage 块
    agent_message_chunks: Vec<ContentChunk>,
    
    // AgentThought 文本
    agent_thought_text: String,
    
    // UserMessage 块
    user_message_chunks: Vec<ContentChunk>,
    
    // 工具调用更新：tool_call_id -> (first_timestamp, latest_update)
    // 只保留每个工具调用的最新状态
    tool_call_updates: HashMap<String, (String, ToolCallUpdate)>,
}
```

### 5.4 块累积策略

Agent 发送的消息通常是流式的，需要合并后再持久化：

```
流式消息（需要合并）：
┌─────────────────────────────────────────────────────────────────┐
│  AgentMessageChunk("Hello")                                     │
│  AgentMessageChunk(", ")                                        │
│  AgentMessageChunk("world!")                                    │
│  ─────────────────────────────────────────────────────────────  │
│  合并后：AgentMessageChunk("Hello, world!")                     │
└─────────────────────────────────────────────────────────────────┘

工具调用更新（只保留最新）：
┌─────────────────────────────────────────────────────────────────┐
│  ToolCallUpdate(id=1, status=Pending)                           │
│  ToolCallUpdate(id=1, status=InProgress)                        │
│  ToolCallUpdate(id=1, status=Completed)  ←── 只保留这个        │
└─────────────────────────────────────────────────────────────────┘
```

### 5.5 保存更新

```rust
/// 保存会话更新到磁盘
///
/// 策略：
/// - 流式块：累积，类型变化时刷新
/// - 工具调用：累积，完成时立即写入
/// - 非块更新：立即刷新累积，然后写入
pub async fn save_update(&self, session_id: &str, update: SessionUpdate) -> Result<()> {
    let flush_data = {
        let mut accumulators = self.accumulators.lock().unwrap();
        let accumulator = accumulators
            .entry(session_id.to_string())
            .or_insert_with(ChunkAccumulator::new);

        match update {
            // AgentMessage 流式块：累积
            SessionUpdate::AgentMessageChunk(chunk) => {
                accumulator.try_append_agent_message_chunk(chunk)
            }
            
            // AgentThought 流式块：累积文本
            SessionUpdate::AgentThoughtChunk(chunk) => {
                accumulator.try_append_agent_thought_chunk(chunk)
            }
            
            // UserMessage 块：每个块是独立内容（代码选择、图片等）
            // 立即刷新累积，然后写入
            SessionUpdate::UserMessageChunk(chunk) => {
                let flushed = accumulator.flush();
                Some(FlushData::Both(Box::new((
                    flushed,
                    SessionUpdate::UserMessageChunk(chunk),
                ))))
            }
            
            // 工具调用更新：检查是否完成
            SessionUpdate::ToolCallUpdate(update) => {
                accumulator.accumulate_tool_call_update(update)
            }
            
            // 其他非块更新：立即刷新累积
            _ => {
                let flushed = accumulator.flush();
                Some(FlushData::Both(Box::new((flushed, update))))
            }
        }
    }; // 锁释放

    // 在锁外写入，避免阻塞
    if let Some(data) = flush_data {
        self.write_flush_data(session_id, data).await?;
    }

    Ok(())
}
```

### 5.6 工具调用累积

```rust
/// 累积工具调用更新
/// 只保留每个 tool_call_id 的最新状态
/// 当状态为 Completed/Failed 时，立即写入
fn accumulate_tool_call_update(&mut self, update: ToolCallUpdate) -> Option<FlushData> {
    let tool_call_id = update.tool_call_id.to_string();
    let timestamp = Utc::now().to_rfc3339();

    // 检查是否是终止状态
    let is_terminal = update
        .fields
        .status
        .as_ref()
        .map(|s| matches!(s, ToolCallStatus::Completed | ToolCallStatus::Failed))
        .unwrap_or(false);

    if is_terminal {
        // 终止状态：立即写入
        let final_update = if let Some((first_timestamp, _existing)) =
            self.tool_call_updates.remove(&tool_call_id)
        {
            // 使用第一个时间戳
            (first_timestamp, SessionUpdate::ToolCallUpdate(update))
        } else {
            // 第一次看到就是终止状态
            (timestamp, SessionUpdate::ToolCallUpdate(update))
        };

        Some(FlushData::ToolCallCompleted(Box::new(final_update)))
    } else {
        // 非终止状态：累积
        self.tool_call_updates
            .entry(tool_call_id.clone())
            .and_modify(|(_ts, existing_update)| {
                *existing_update = update.clone();
            })
            .or_insert_with(|| (timestamp, update));

        None // 继续累积
    }
}
```

### 5.7 刷新会话

```rust
/// 刷新会话的累积数据
/// 会话完成或空闲时调用
pub async fn flush_session(&self, session_id: &str) -> Result<()> {
    let (chunk_flush_data, tool_call_updates) = {
        let mut accumulators = self.accumulators.lock().unwrap();
        if let Some(acc) = accumulators.get_mut(session_id) {
            let chunks = acc.flush();
            let tool_calls = acc.flush_tool_call_updates();
            (chunks, tool_calls)
        } else {
            (None, Vec::new())
        }
    };

    // 写入累积的消息块
    if let Some((timestamp, update)) = chunk_flush_data {
        self.write_with_timestamp(session_id, update, timestamp).await?;
    }

    // 写入累积的工具调用更新
    for (timestamp, update) in tool_call_updates {
        self.write_with_timestamp(session_id, update, timestamp).await?;
    }

    Ok(())
}
```

### 5.8 加载历史

```rust
/// 加载会话的所有历史消息
/// 按时间顺序返回
pub async fn load_messages(&self, session_id: &str) -> Result<Vec<PersistedMessage>> {
    let file_path = self.session_file_path(session_id);

    smol::unblock(move || {
        if !file_path.exists() {
            return Ok(Vec::new());
        }

        use std::fs::File;
        use std::io::{BufRead, BufReader};

        let file = File::open(&file_path)?;
        let reader = BufReader::new(file);
        let mut messages = Vec::new();

        for line in reader.lines() {
            let line = line?;
            if line.trim().is_empty() {
                continue;
            }

            // 容错解析：失败的行跳过
            match serde_json::from_str::<PersistedMessage>(&line) {
                Ok(message) => messages.push(message),
                Err(e) => {
                    log::warn!("Failed to parse line in session file: {}", e);
                }
            }
        }

        Ok(messages)
    })
    .await
}
```

### 5.9 原子写入

```rust
/// 带时间戳写入
async fn write_with_timestamp(
    &self,
    session_id: &str,
    update: SessionUpdate,
    timestamp: String,
) -> Result<()> {
    let file_path = self.session_file_path(session_id);
    let base_dir = self.base_dir.clone();
    let message = PersistedMessage::with_timestamp(timestamp, update);

    smol::unblock(move || {
        // 确保目录存在
        if !base_dir.exists() {
            std::fs::create_dir_all(&base_dir)?;
        }

        // 序列化
        let json = serde_json::to_string(&message)?;

        // 追加模式打开文件
        use std::fs::OpenOptions;
        use std::io::Write;

        let mut file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(&file_path)?;

        // 写入 JSON 行
        writeln!(file, "{}", json)?;

        Ok(())
    })
    .await
}
```

---

## 6. WorkspaceService - 工作空间服务

### 6.1 核心职责

WorkspaceService 管理**工作空间和任务**：

1. **工作空间管理**：添加、删除、设置活动工作空间
2. **任务管理**：创建、更新、删除任务，任务与会话关联
3. **配置持久化**：工作空间和任务配置保存到 JSON 文件
4. **事件发布**：配置变更时发布事件

### 6.2 数据结构

```rust
pub struct WorkspaceService {
    config: Arc<RwLock<WorkspaceConfig>>,  // 配置状态
    config_path: PathBuf,                   // 配置文件路径
    event_hub: Option<EventHub>,            // 事件总线
}
```

**相关 Schema 类型**（定义在 `agentx-types`）：

```rust
// 工作空间配置
pub struct WorkspaceConfig {
    pub workspaces: Vec<Workspace>,
    pub tasks: Vec<WorkspaceTask>,
    pub active_workspace_id: Option<String>,
}

// 工作空间（项目目录）
pub struct Workspace {
    pub id: String,
    pub name: String,
    pub path: PathBuf,
    pub last_accessed: DateTime<Utc>,
}

// 任务
pub struct WorkspaceTask {
    pub id: String,
    pub workspace_id: String,
    pub name: String,
    pub agent_name: String,
    pub mode: String,
    pub status: SessionStatus,
    pub session_id: Option<String>,
    pub last_message: Option<String>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

### 6.3 工作空间操作

```rust
/// 添加工作空间
pub async fn add_workspace(&self, path: PathBuf) -> Result<Workspace> {
    // 1. 验证路径存在且是目录
    if !path.exists() {
        anyhow::bail!("Path does not exist: {:?}", path);
    }
    if !path.is_dir() {
        anyhow::bail!("Path is not a directory: {:?}", path);
    }

    // 2. 检查重复
    {
        let config = self.config.read().await;
        if config.workspaces.iter().any(|w| w.path == path) {
            anyhow::bail!("Workspace already exists for path: {:?}", path);
        }
    }

    // 3. 创建工作空间
    let workspace = Workspace::new(path);
    let workspace_clone = workspace.clone();

    // 4. 更新配置
    {
        let mut config = self.config.write().await;
        config.add_workspace(workspace);
        
        // 如果是第一个，设为活动工作空间
        if config.active_workspace_id.is_none() {
            config.active_workspace_id = Some(workspace_clone.id.clone());
        }
    }

    // 5. 保存到文件
    self.save_config().await?;

    // 6. 发布事件
    self.publish_event(WorkspaceUpdateEvent::WorkspaceAdded {
        workspace_id: workspace_clone.id.clone(),
    });

    Ok(workspace_clone)
}
```

### 6.4 任务操作

```rust
/// 创建任务
pub async fn create_task(
    &self,
    workspace_id: &str,
    name: String,
    agent_name: String,
    mode: String,
) -> Result<WorkspaceTask> {
    let task = WorkspaceTask::new(
        workspace_id.to_string(),
        name,
        agent_name,
        mode,
    );
    let task_clone = task.clone();

    // 1. 更新配置
    {
        let mut config = self.config.write().await;
        
        // 验证工作空间存在
        if config.get_workspace(workspace_id).is_none() {
            anyhow::bail!("Workspace not found: {}", workspace_id);
        }

        config.add_task(task);
    }

    // 2. 保存到文件
    self.save_config().await?;

    // 3. 发布事件
    self.publish_event(WorkspaceUpdateEvent::TaskCreated {
        workspace_id: workspace_id.to_string(),
        task_id: task_clone.id.clone(),
    });

    Ok(task_clone)
}

/// 关联任务与会话
pub async fn set_task_session(
    &self,
    task_id: &str,
    session_id: String,
) -> Result<()> {
    {
        let mut config = self.config.write().await;
        
        let task = config
            .tasks
            .iter_mut()
            .find(|t| t.id == task_id)
            .context("Task not found")?;

        task.set_session(session_id);
    }

    self.save_config().await?;
    Ok(())
}

/// 更新任务状态
pub async fn update_task_status(
    &self,
    task_id: &str,
    status: SessionStatus,
) -> Result<()> {
    {
        let mut config = self.config.write().await;
        
        let task = config
            .tasks
            .iter_mut()
            .find(|t| t.id == task_id)
            .context("Task not found")?;

        task.status = status;
    }

    self.save_config().await?;
    Ok(())
}
```

### 6.5 配置持久化

```rust
/// 保存配置到文件
async fn save_config(&self) -> Result<()> {
    let config = self.config.read().await;
    
    // 序列化为美化 JSON
    let content = serde_json::to_string_pretty(&*config)
        .context("Failed to serialize workspace config")?;

    std::fs::write(&self.config_path, content)
        .context("Failed to write workspace config")?;

    Ok(())
}

/// 从文件加载配置
fn load_config(path: &PathBuf) -> Result<WorkspaceConfig> {
    if !path.exists() {
        return Ok(WorkspaceConfig::default());
    }

    let content = std::fs::read_to_string(path)
        .context("Failed to read workspace config")?;

    let config: WorkspaceConfig =
        serde_json::from_str(&content)
            .context("Failed to parse workspace config")?;

    Ok(config)
}
```

### 6.6 事件发布

```rust
/// 发布工作空间更新事件
fn publish_event(&self, event: WorkspaceUpdateEvent) {
    if let Some(hub) = &self.event_hub {
        log::debug!("[WorkspaceService] Publishing event: {:?}", &event);
        hub.publish_workspace_update(event);
    }
}
```

**发布的事件类型**：

| 操作 | 事件类型 |
|------|----------|
| 添加工作空间 | `WorkspaceAdded { workspace_id }` |
| 删除工作空间 | `WorkspaceRemoved { workspace_id }` |
| 创建任务 | `TaskCreated { workspace_id, task_id }` |
| 删除任务 | `TaskRemoved { workspace_id, task_id }` |

---

## 7. AgentConfigService - Agent 配置服务

### 7.1 核心职责

AgentConfigService 管理 **Agent 配置的全生命周期**：

1. **配置 CRUD**：Agent、Model、MCP Server、Command 的增删改查
2. **命令验证**：验证命令路径存在且可执行
3. **热重载**：配置变更时重启 Agent 进程
4. **文件持久化**：原子写入 + 备份机制
5. **事件发布**：配置变更时通知订阅者

### 7.2 数据结构

```rust
pub struct AgentConfigService {
    config: Arc<RwLock<Config>>,           // 当前配置
    config_path: PathBuf,                    // 配置文件路径
    agent_manager: Arc<AgentManager>,       // Agent 管理器（用于热重载）
    agent_service: Option<Arc<AgentService>>, // 检查活动会话
    event_hub: EventHub,                     // 事件总线
}
```

### 7.3 命令验证

```rust
/// 验证命令存在且可执行
pub fn validate_command(&self, command: &str) -> Result<()> {
    let command_path = Path::new(command);

    if command_path.is_absolute() {
        // 绝对路径：检查文件存在
        if !command_path.exists() {
            return Err(anyhow!(
                "Command path does not exist: {}",
                command_path.display()
            ));
        }
        if !command_path.is_file() {
            return Err(anyhow!(
                "Command path is not a file: {}",
                command_path.display()
            ));
        }
        Ok(())
    } else {
        // 相对路径或命令名：使用 which 查找
        if let Ok(resolved) = which::which(command) {
            log::info!("Resolved command '{}' to: {:?}", command, resolved);

            #[cfg(target_os = "windows")]
            {
                // Windows: cmd.exe 处理 .cmd, .bat, .exe
                Ok(())
            }

            #[cfg(not(target_os = "windows"))]
            {
                // Unix: 验证路径存在且是文件
                if resolved.exists() && resolved.is_file() {
                    Ok(())
                } else {
                    Err(anyhow!(
                        "Resolved command path does not exist or is not a file: {}",
                        resolved.display()
                    ))
                }
            }
        } else {
            Err(anyhow!(
                "Command '{}' not found in PATH. Please provide an absolute path or ensure the command is in your system PATH.",
                command
            ))
        }
    }
}
```

### 7.4 Agent 配置 CRUD

```rust
/// 添加 Agent
pub async fn add_agent(
    &self,
    name: String,
    config: AgentProcessConfig,
) -> Result<()> {
    // 1. 验证命令
    self.validate_command(&config.command)?;

    // 2. 检查重复
    {
        let current_config = self.config.read().await;
        if current_config.agent_servers.contains_key(&name) {
            return Err(anyhow!("Agent '{}' already exists", name));
        }
    }

    // 3. 添加到 AgentManager（启动进程）
    self.agent_manager
        .add_agent(name.clone(), config.clone())
        .await?;

    // 4. 更新配置
    {
        let mut current_config = self.config.write().await;
        current_config
            .agent_servers
            .insert(name.clone(), config.clone());
    }

    // 5. 保存到文件
    self.save_to_file().await?;

    // 6. 发布事件
    self.event_hub
        .publish_agent_config_update(AgentConfigEvent::AgentAdded {
            name: name.clone(),
            config: config.clone(),
        });

    Ok(())
}

/// 更新 Agent（热重载）
pub async fn update_agent(
    &self,
    name: &str,
    config: AgentProcessConfig,
) -> Result<()> {
    // 1. 验证命令
    self.validate_command(&config.command)?;

    // 2. 检查存在
    {
        let current_config = self.config.read().await;
        if !current_config.agent_servers.contains_key(name) {
            return Err(anyhow!("Agent '{}' not found", name));
        }
    }

    // 3. 重启 Agent（热重载）
    self.agent_manager
        .restart_agent(name, config.clone())
        .await?;

    // 4. 更新配置
    {
        let mut current_config = self.config.write().await;
        current_config
            .agent_servers
            .insert(name.to_string(), config.clone());
    }

    // 5. 保存 + 发布事件
    self.save_to_file().await?;
    self.event_hub
        .publish_agent_config_update(AgentConfigEvent::AgentUpdated {
            name: name.to_string(),
            config: config.clone(),
        });

    Ok(())
}

/// 删除 Agent
pub async fn remove_agent(&self, name: &str) -> Result<()> {
    // 1. 检查存在
    {
        let current_config = self.config.read().await;
        if !current_config.agent_servers.contains_key(name) {
            return Err(anyhow!("Agent '{}' not found", name));
        }
    }

    // 2. 从 AgentManager 移除（关闭进程）
    match self.agent_manager.remove_agent_if_present(name).await {
        Ok(true) => {}
        Ok(false) => {
            log::warn!("Agent '{}' not running; removing config only.", name);
        }
        Err(err) => return Err(err),
    }

    // 3. 更新配置
    {
        let mut current_config = self.config.write().await;
        current_config.agent_servers.remove(name);
    }

    // 4. 保存 + 发布事件
    self.save_to_file().await?;
    self.event_hub
        .publish_agent_config_update(AgentConfigEvent::AgentRemoved {
            name: name.to_string(),
        });

    Ok(())
}
```

### 7.5 其他配置类型

AgentConfigService 还管理以下配置类型，模式与 Agent 类似：

| 配置类型 | 事件类型 |
|----------|----------|
| Model | `ModelAdded/Updated/Removed` |
| MCP Server | `McpServerAdded/Updated/Removed` |
| Command | `CommandAdded/Updated/Removed` |
| Proxy | `ConfigReloaded` |
| System Prompts | `ConfigReloaded` |

### 7.6 原子写入与备份

```rust
/// 保存配置到文件（原子写入 + 备份）
async fn save_to_file(&self) -> Result<()> {
    let config = self.config.read().await;

    // 1. 创建备份
    if self.config_path.exists() {
        let backup_path = self.config_path.with_extension("json.backup");
        if let Err(e) = std::fs::copy(&self.config_path, &backup_path) {
            log::warn!("Failed to create backup: {}", e);
        }
    }

    // 2. 序列化
    let json = serde_json::to_string_pretty(&*config)
        .context("Failed to serialize configuration")?;

    // 3. 原子写入：先写临时文件，再重命名
    let temp_path = self.config_path.with_extension("json.tmp");
    std::fs::write(&temp_path, json)
        .context("Failed to write configuration to temp file")?;

    std::fs::rename(&temp_path, &self.config_path)
        .context("Failed to replace configuration file")?;

    Ok(())
}
```

**原子写入的优势**：

1. **防止损坏**：写入过程中崩溃不会损坏原文件
2. **备份恢复**：保留上一版本的备份
3. **一致性**：重命名是原子操作

### 7.7 从文件重载

```rust
/// 从文件重载配置
pub async fn reload_from_file(&self) -> Result<()> {
    // 1. 读取文件
    let json = std::fs::read_to_string(&self.config_path)
        .with_context(|| format!("Failed to read config file: {:?}", self.config_path))?;

    // 2. 解析
    let new_config: Config =
        serde_json::from_str(&json).context("Failed to parse configuration file")?;

    // 3. 更新内部状态
    {
        let mut config = self.config.write().await;
        *config = new_config.clone();
    }

    // 4. 发布重载事件（包含完整配置）
    self.event_hub
        .publish_agent_config_update(AgentConfigEvent::ConfigReloaded {
            config: Box::new(new_config),
        });

    Ok(())
}
```

---

## 8. AiService - AI 服务

### 8.1 核心职责

AiService 提供 **OpenAI 兼容 API 的封装**，用于：

1. **代码注释生成**：自动生成文档注释和行内注释
2. **代码解释**：解释代码功能和原理
3. **改进建议**：分析代码并提供优化建议

### 8.2 数据结构

```rust
pub struct AiService {
    http_client: reqwest::Client,           // HTTP 客户端
    runtime_handle: tokio::runtime::Handle, // Tokio 运行时句柄
    pub config: Arc<RwLock<AiServiceConfig>>, // 配置
}

/// AI 服务配置
#[derive(Clone)]
pub struct AiServiceConfig {
    pub models: HashMap<String, ModelConfig>,      // 可用模型
    pub default_model: Option<String>,              // 默认模型
    pub system_prompts: HashMap<String, String>,    // 系统提示词
}

/// 注释风格
#[derive(Clone, Copy, Debug)]
pub enum CommentStyle {
    FunctionDoc,  // 文档注释（///, /** */, """）
    Inline,       // 行内注释（//, #）
}
```

### 8.3 初始化

```rust
pub fn new(
    models: HashMap<String, ModelConfig>,
    system_prompts: HashMap<String, String>,
) -> Self {
    // 1. 获取或创建 Tokio 运行时
    let runtime_handle = tokio::runtime::Handle::try_current().unwrap_or_else(|_| {
        log::debug!("No Tokio runtime found, creating one for AI service...");
        let runtime = RUNTIME.get_or_init(|| {
            tokio::runtime::Builder::new_multi_thread()
                .worker_threads(2)
                .enable_all()
                .build()
                .expect("Failed to initialize Tokio runtime for AI service")
        });
        runtime.handle().clone()
    });

    // 2. 构建 HTTP 客户端（30 秒超时）
    let http_client = reqwest::Client::builder()
        .timeout(std::time::Duration::from_secs(30))
        .build()
        .expect("Failed to create HTTP client");

    // 3. 查找第一个启用的模型作为默认
    let default_model = models
        .iter()
        .find(|(_, config)| config.enabled)
        .map(|(name, _)| name.clone());

    let config = AiServiceConfig {
        models,
        default_model,
        system_prompts,
    };

    Self {
        http_client,
        runtime_handle,
        config: Arc::new(RwLock::new(config)),
    }
}
```

### 8.4 核心 API 调用

```rust
/// 调用 OpenAI 兼容 API
async fn call_api(
    &self,
    system_prompt: &str,
    user_prompt: &str,
    max_tokens: Option<u32>,
) -> Result<String> {
    // 1. 提取配置（立即释放锁）
    let (url, model_name, api_key) = {
        let config = self.config.read().unwrap();

        let model_name = config
            .default_model
            .as_ref()
            .ok_or_else(|| anyhow!("No default AI model configured"))?;

        let model_config = config
            .models
            .get(model_name)
            .ok_or_else(|| anyhow!("Model '{}' not found", model_name))?;

        if !model_config.enabled {
            return Err(anyhow!("Model '{}' is disabled", model_name));
        }

        let url = format!(
            "{}/chat/completions",
            model_config.base_url.trim_end_matches('/')
        );

        (url, model_config.model_name.clone(), model_config.api_key.clone())
    }; // 锁释放

    // 2. 构建请求
    let request = ChatCompletionRequest {
        model: model_name.clone(),
        messages: vec![
            ChatMessage {
                role: "system".to_string(),
                content: system_prompt.to_string(),
            },
            ChatMessage {
                role: "user".to_string(),
                content: user_prompt.to_string(),
            },
        ],
        max_tokens,
        temperature: Some(0.3),  // 较低温度，更确定的输出
    };

    // 3. 执行 HTTP 请求（在 Tokio 运行时中）
    let http_client = self.http_client.clone();

    let response = self
        .runtime_handle
        .spawn(async move {
            http_client
                .post(&url)
                .header("Content-Type", "application/json")
                .header("Authorization", format!("Bearer {}", api_key))
                .body(serde_json::to_string(&request)?)
                .send()
                .await
        })
        .await
        .context("Failed to spawn HTTP request task")?
        .context("Failed to send request to AI service")?;

    // 4. 错误处理
    let status = response.status();
    if !status.is_success() {
        let error_text = response.text().await.unwrap_or_default();
        return Err(match status.as_u16() {
            401 => anyhow!("Invalid API key. Please check your config.json"),
            429 => anyhow!("API rate limit reached. Please try again later"),
            500..=599 => anyhow!("AI service error: {}", error_text),
            _ => anyhow!("API request failed ({}): {}", status, error_text),
        });
    }

    // 5. 解析响应
    let response_text = response.text().await?;
    let completion: ChatCompletionResponse =
        serde_json::from_str(&response_text)?;

    let content = completion
        .choices
        .first()
        .map(|choice| choice.message.content.trim().to_string())
        .ok_or_else(|| anyhow!("No response from AI service"))?;

    Ok(content)
}
```

### 8.5 公开方法

```rust
/// 生成代码注释
pub async fn generate_comment(
    &self,
    code: &str,
    style: CommentStyle,
) -> Result<String> {
    let (prompt_key, default_system, user_prompt, max_tokens) = match style {
        CommentStyle::FunctionDoc => (
            "doc_comment",
            "You are a code documentation expert...",
            format!("Generate documentation for the following code:\n\n{}", code),
            Some(500),
        ),
        CommentStyle::Inline => (
            "inline_comment",
            "You are a code documentation expert...",
            format!("Generate a brief inline comment for:\n\n{}", code),
            Some(100),
        ),
    };

    let system_prompt = self.get_system_prompt(prompt_key, default_system);
    self.call_api(&system_prompt, &user_prompt, max_tokens).await
}

/// 解释代码
pub async fn explain_code(&self, code: &str) -> Result<String> {
    let default_system = "You are a code explanation expert...";
    let system_prompt = self.get_system_prompt("explain", default_system);
    let user_prompt = format!("Explain what this code does:\n\n{}", code);
    self.call_api(&system_prompt, &user_prompt, Some(500)).await
}

/// 建议改进
pub async fn suggest_improvements(&self, code: &str) -> Result<String> {
    let default_system = "You are a code review expert...";
    let system_prompt = self.get_system_prompt("improve", default_system);
    let user_prompt = format!(
        "Suggest improvements for this code:\n\n{}\n\nFormat as numbered list.",
        code
    );
    self.call_api(&system_prompt, &user_prompt, Some(800)).await
}
```

### 8.6 系统提示词管理

```rust
/// 获取系统提示词（配置或默认）
fn get_system_prompt(&self, prompt_key: &str, default_prompt: &str) -> String {
    let config = self.config.read().unwrap();

    if let Some(custom_prompt) = config.system_prompts.get(prompt_key) {
        log::debug!("Using custom system prompt for '{}'", prompt_key);
        return custom_prompt.clone();
    }

    log::debug!("Using default system prompt for '{}'", prompt_key);
    default_prompt.to_string()
}
```

**可配置的提示词键**：

| 键 | 用途 |
|------|------|
| `doc_comment` | 文档注释生成 |
| `inline_comment` | 行内注释生成 |
| `explain` | 代码解释 |
| `improve` | 改进建议 |

---

## 9. ConfigWatcher - 配置监视器

### 9.1 核心职责

ConfigWatcher 监控 **配置文件变更**，实现自动热重载：

1. **文件监控**：使用 `notify` crate 监控配置文件
2. **防抖处理**：避免写入过程中多次触发
3. **自动重载**：文件变更后调用 `AgentConfigService::reload_from_file()`

### 9.2 数据结构

```rust
pub struct ConfigWatcher {
    config_path: PathBuf,
    agent_config_service: Arc<AgentConfigService>,
}
```

### 9.3 启动监控

```rust
/// 开始监控配置文件
pub async fn start_watching(self) -> Result<()> {
    let (tx, mut rx) = mpsc::channel(100);

    // 1. 在独立线程中启动文件监控
    let config_path = self.config_path.clone();
    let watcher_path = config_path.clone();

    std::thread::spawn(move || {
        if let Err(e) = Self::run_watcher(&watcher_path, tx) {
            log::error!("Config watcher error: {}", e);
        }
    });

    log::info!("Started watching configuration file: {}", config_path.display());

    // 2. 处理文件变更事件
    while let Some(event) = rx.recv().await {
        if Self::should_reload(&event) {
            log::info!("Configuration file changed, reloading: {}", config_path.display());

            // 3. 防抖延迟：等待文件写入完成
            tokio::time::sleep(Duration::from_millis(500)).await;

            // 4. 重载配置
            if let Err(e) = self.reload_config().await {
                log::error!("Failed to reload configuration: {}", e);
            } else {
                log::info!("Configuration reloaded successfully");
            }
        }
    }

    Ok(())
}
```

### 9.4 文件监控实现

```rust
/// 运行文件监控器
fn run_watcher(path: &Path, tx: mpsc::Sender<Event>) -> Result<()> {
    // 创建 notify watcher
    let mut watcher: RecommendedWatcher = notify::recommended_watcher(move |res| match res {
        Ok(event) => {
            let _ = tx.blocking_send(event);
        }
        Err(e) => {
            log::error!("Watch error: {:?}", e);
        }
    })
    .context("Failed to create file watcher")?;

    // 监控父目录（直接监控文件可能不可靠）
    let watch_path = path
        .parent()
        .unwrap_or_else(|| Path::new("."))
        .to_path_buf();

    watcher
        .watch(&watch_path, RecursiveMode::NonRecursive)
        .context("Failed to watch configuration directory")?;

    log::info!("File watcher started for: {}", watch_path.display());

    // 保持线程存活
    loop {
        std::thread::sleep(Duration::from_secs(1));
    }
}
```

**为什么监控父目录**：

- 某些编辑器使用"写入临时文件 + 重命名"的原子写入方式
- 直接监控文件可能会丢失事件
- 监控父目录更可靠

### 9.5 事件过滤

```rust
/// 判断是否需要重载
fn should_reload(event: &Event) -> bool {
    match event.kind {
        EventKind::Modify(ModifyKind::Data(_)) => true,  // 数据修改
        EventKind::Create(_) => true,                    // 文件创建
        _ => false,
    }
}
```

### 9.6 重载配置

```rust
/// 重载配置
async fn reload_config(&self) -> Result<()> {
    log::info!("Configuration file changed, reloading via AgentConfigService");

    // 委托给 AgentConfigService
    // AgentConfigService 会处理：
    // 1. 读取并解析配置文件
    // 2. 更新内部状态
    // 3. 发布 ConfigReloaded 事件
    self.agent_config_service
        .reload_from_file()
        .await
        .context("Failed to reload configuration")?;

    log::info!("Configuration reloaded successfully");
    Ok(())
}
```

---

## 10. 服务依赖关系

### 10.1 依赖关系图

```
┌──────────────────────────────────────────────────────────────────────┐
│                        服务依赖关系                                    │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│                        ┌──────────────┐                              │
│                        │   EventHub   │                              │
│                        │  (事件总线)   │                              │
│                        └──────┬───────┘                              │
│                               │                                       │
│          ┌────────────────────┼────────────────────┐               │
│          │                    │                    │               │
│          ▼                    ▼                    ▼               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐        │
│  │AgentService  │    │MessageService│    │WorkspaceSvc  │        │
│  │              │    │              │    │              │        │
│  │ ┌──────────┐ │    │ ┌──────────┐ │    │              │        │
│  │ │AgentMgr  │ │    │ │AgentSvc  │ │    │              │        │
│  │ │EventHub  │ │    │ │EventHub  │ │    │              │        │
│  │ └──────────┘ │    │ │PersistSvc│ │    │              │        │
│  └──────────────┘    │ └──────────┘ │    └──────────────┘        │
│          │            └──────────────┘            │                  │
│          │                                        │                  │
│          ▼                                        ▼                  │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    AgentConfigService                         │   │
│  │  (配置管理、热重载)                                           │   │
│  └──────────────────────────────────────────────────────────────┘   │
│          │                                        │                  │
│          ▼                                        ▼                  │
│  ┌──────────────┐                        ┌──────────────┐        │
│  │ ConfigWatcher│                        │  AiService   │        │
│  │  (文件监控)   │                        │  (AI API)    │        │
│  └──────────────┘                        └──────────────┘        │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 10.2 依赖关系表

| 服务 | 依赖的服务/组件 | 说明 |
|------|-----------------|------|
| **AgentService** | AgentManager, EventHub | 底层 Agent 管理 + 事件发布 |
| **MessageService** | EventHub, AgentService, PersistenceService | 事件订阅 + 会话管理 + 持久化 |
| **PersistenceService** | 无（独立） | 仅依赖文件系统 |
| **WorkspaceService** | EventHub | 事件发布 |
| **AgentConfigService** | AgentManager, EventHub | Agent 热重载 + 事件发布 |
| **AiService** | 无（独立） | 仅依赖 HTTP 客户端 |
| **ConfigWatcher** | AgentConfigService | 配置变更时触发重载 |

### 10.3 初始化顺序

```
1. EventHub (最先创建，所有服务共享)
        │
        ▼
2. WorkspaceService (设置 EventHub)
        │
        ▼
3. PersistenceService (独立)
        │
        ▼
4. AgentManager (底层基础设施)
        │
        ▼
5. AgentService (设置 EventHub，依赖 AgentManager)
        │
        ▼
6. MessageService (依赖 EventHub, AgentService, PersistenceService)
        │
        ▼
7. AgentConfigService (依赖 AgentManager, EventHub)
        │
        ▼
8. AiService (独立，依赖模型配置)
        │
        ▼
9. ConfigWatcher (依赖 AgentConfigService)
```

---

## 11. 设计模式与最佳实践

### 11.1 使用的设计模式

| 模式 | 应用位置 | 说明 |
|------|----------|------|
| **服务注册表** | ServiceRegistry | 服务集中管理和访问 |
| **外观模式** | AgentService, MessageService | 对底层复杂接口的简化封装 |
| **仓储模式** | WorkspaceService, PersistenceService | 数据持久化抽象 |
| **观察者模式** | EventHub 订阅 | 事件通知机制 |
| **单例模式** | AppState 中的服务 | 全局唯一实例 |
| **RAII** | `Arc<RwLock<T>>` | 自动锁管理 |

### 11.2 最佳实践

#### 11.2.1 锁管理

```rust
// 推荐：缩小锁的范围
let flush_data = {
    let mut accumulators = self.accumulators.lock().unwrap();
    // ... 操作 ...
}; // 锁在这里释放

// 在锁外执行耗时操作
if let Some(data) = flush_data {
    self.write_flush_data(session_id, data).await?;
}
```

#### 11.2.2 错误处理

```rust
// 使用 anyhow::Context 添加上下文
let config: WorkspaceConfig =
    serde_json::from_str(&content)
        .context("Failed to parse workspace config")?;

// 容错解析：失败的行跳过
match serde_json::from_str::<PersistedMessage>(&line) {
    Ok(message) => messages.push(message),
    Err(e) => {
        log::warn!("Failed to parse line in session file: {}", e);
    }
}
```

#### 11.2.3 原子写入

```rust
// 先写临时文件，再重命名
let temp_path = self.config_path.with_extension("json.tmp");
std::fs::write(&temp_path, json)?;
std::fs::rename(&temp_path, &self.config_path)?;
```

#### 11.2.4 乐观 UI 更新

```rust
// 先发布事件让 UI 显示
for block in &content_blocks {
    self.publish_user_content_block(session_id, block);
}

// 再异步发送到 Agent
let result = self
    .agent_service
    .send_prompt(agent_name, session_id, content_blocks)
    .await?;
```

---

## 12. 扩展指南

### 12.1 添加新服务

1. **在 `crates/agentx-services/src/` 创建新文件**
   ```
   crates/agentx-services/src/
   ├── my_service.rs  # 新服务
   └── lib.rs         # 导出新服务
   ```

2. **在 `lib.rs` 中导出**
   ```rust
   pub mod my_service;
   pub use my_service::MyService;
   ```

3. **在 `ServiceRegistry` 中添加**
   ```rust
   pub struct ServiceRegistry {
       // ... 现有字段
       my_service: Option<Arc<MyService>>,
   }

   impl ServiceRegistry {
       pub fn my_service(&self) -> anyhow::Result<&Arc<MyService>> {
           self.my_service
               .as_ref()
               .ok_or_else(|| anyhow::anyhow!("MyService not initialized"))
       }

       pub(crate) fn set_my_service(&mut self, service: Arc<MyService>) {
           self.my_service = Some(service);
       }
   }
   ```

4. **在 `AppState` 中初始化**
   ```rust
   // 在 set_agent_manager 或 init 中
   let my_service = Arc::new(MyService::new(/* 依赖 */));
   self.services.set_my_service(my_service);
   ```

### 12.2 扩展现有服务

1. **添加新方法**：遵循现有命名约定
2. **发布事件**：如果状态变更需要通知其他组件
3. **添加测试**：在 `#[cfg(test)]` 模块中添加测试

---

## 附录：API 速查表

### AgentService

| 方法 | 说明 |
|------|------|
| `create_session` | 创建新会话 |
| `resume_session` | 恢复现有会话 |
| `load_session` | 加载历史会话 |
| `cancel_session` | 取消会话操作 |
| `send_prompt` | 发送用户消息 |
| `get_session_info` | 获取会话信息 |
| `list_workspace_sessions` | 列出所有会话 |
| `get_agent_for_session` | 通过 session_id 查找 agent_name |
| `update_session_status` | 更新会话状态并发布事件 |
| `update_session_commands` | 更新可用命令 |
| `cleanup_idle_sessions` | 清理空闲会话 |

### MessageService

| 方法 | 说明 |
|------|------|
| `send_message_to_session` | 发送消息到会话 |
| `subscribe_session_updates` | 订阅会话更新（返回 channel） |
| `load_history` | 加载历史消息 |
| `delete_history` | 删除会话历史 |
| `init_persistence` | 初始化持久化订阅 |

### PersistenceService

| 方法 | 说明 |
|------|------|
| `save_update` | 保存会话更新 |
| `flush_session` | 刷新会话累积数据 |
| `load_messages` | 加载历史消息 |
| `delete_session` | 删除会话文件 |
| `session_file_exists` | 检查会话文件是否存在 |

### WorkspaceService

| 方法 | 说明 |
|------|------|
| `add_workspace` | 添加工作空间 |
| `remove_workspace` | 删除工作空间 |
| `list_workspaces` | 列出所有工作空间 |
| `get_active_workspace` | 获取活动工作空间 |
| `set_active_workspace` | 设置活动工作空间 |
| `create_task` | 创建任务 |
| `get_workspace_tasks` | 获取工作空间的任务 |
| `update_task_status` | 更新任务状态 |
| `set_task_session` | 关联任务与会话 |
| `remove_task` | 删除任务 |

### AgentConfigService

| 方法 | 说明 |
|------|------|
| `add_agent` | 添加 Agent |
| `update_agent` | 更新 Agent（热重载） |
| `remove_agent` | 删除 Agent |
| `list_agents` | 列出所有 Agent |
| `get_agent` | 获取 Agent 配置 |
| `validate_command` | 验证命令路径 |
| `add_model` / `update_model` / `remove_model` | 模型配置 CRUD |
| `add_mcp_server` / `update_mcp_server` / `remove_mcp_server` | MCP 服务器配置 CRUD |
| `reload_from_file` | 从文件重载配置 |

### AiService

| 方法 | 说明 |
|------|------|
| `generate_comment` | 生成代码注释 |
| `explain_code` | 解释代码 |
| `suggest_improvements` | 建议改进 |
| `update_config` | 更新配置 |
