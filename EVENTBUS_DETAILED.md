# EventBus 设计与实现详解

## 1. 概述

EventBus 是 AgentX 项目中实现**发布-订阅模式**的核心组件，用于实现组件间的松耦合通信。它是整个应用的事件中枢，连接了 Agent 进程、服务层和 UI 层。

### 1.1 核心价值

| 特性         | 说明                           |
| ---------- | ---------------------------- |
| **松耦合**    | 发布者和订阅者无需知道彼此的存在             |
| **类型安全**   | 泛型设计确保事件类型在编译时检查             |
| **过滤支持**   | 订阅时可指定过滤条件，只接收感兴趣的事件         |
| **生命周期管理** | 支持订阅/取消订阅、一次性订阅              |
| **性能监控**   | 内置统计功能，可追踪事件发布和投递数量          |
| **线程安全**   | 使用 `Arc<Mutex>` 包装，支持多线程并发访问 |

***

## 2. 架构设计

### 2.1 分层架构

```
┌──────────────────────────────────────────────────────────────────────┐
│                        EventBus 分层架构                               │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Layer 3: EventHub (应用层)                  │   │
│  │                                                              │   │
│  │  - 统一的 AppEvent 枚举类型                                   │   │
│  │  - 领域特定的订阅 API (subscribe_session_updates 等)          │   │
│  │  - 领域特定的发布 API (publish_session_update 等)             │   │
│  │  - 内置过滤逻辑 (按 session_id、agent_name 等过滤)            │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              Layer 2: EventBusContainer (线程安全层)           │   │
│  │                                                              │   │
│  │  - Arc<Mutex<EventBus<T>>> 包装                              │   │
│  │  - 线程安全的订阅/发布接口                                    │   │
│  │  - Clone 支持 (共享内部状态)                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                Layer 1: EventBus<T> (核心实现)                │   │
│  │                                                              │   │
│  │  - 泛型事件总线核心逻辑                                       │   │
│  │  - Subscriber 管理 (订阅者列表)                               │   │
│  │  - 过滤机制 (filter 谓词)                                    │   │
│  │  - 一次性订阅支持 (callback 返回 false 自动取消)              │   │
│  │  - 统计功能 (EventBusStats)                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 2.2 数据流向

```
┌──────────────────────────────────────────────────────────────────────┐
│                          事件数据流                                     │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐                                                    │
│  │  发布者       │                                                    │
│  │  (Agent进程)  │                                                    │
│  └──────┬───────┘                                                    │
│         │                                                            │
│         ▼ (publish_session_update)                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                         EventHub                               │   │
│  │  ┌────────────────────────────────────────────────────────┐ │   │
│  │  │              Subscribers (订阅者列表)                   │ │   │
│  │  │                                                          │ │   │
│  │  │  Subscriber {                                            │ │   │
│  │  │    id: SubscriptionId,                                   │ │   │
│  │  │    callback: Fn(&T) -> bool,  ←── 处理事件              │ │   │
│  │  │    filter: Option<Fn(&T) -> bool>,  ←── 过滤条件       │ │   │
│  │  │  }                                                        │ │   │
│  │  │                                                          │ │   │
│  │  │  [Subscriber 1] [Subscriber 2] [Subscriber 3] ...      │ │   │
│  │  └────────────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ▼ (遍历订阅者，检查 filter，调用 callback)                    │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │
│  │  订阅者 A     │    │  订阅者 B     │    │  订阅者 C     │         │
│  │ (Conversation)│    │ (MessageSvc) │    │ (TaskPanel)  │         │
│  │  Panel)       │    │              │    │              │         │
│  └──────────────┘    └──────────────┘    └──────────────┘         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

***

## 3. 核心实现详解

### 3.1 核心数据结构

#### 3.1.1 SubscriptionId

```rust
/// 订阅唯一标识符
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SubscriptionId(usize);

impl SubscriptionId {
    fn new() -> Self {
        // 使用原子计数器生成唯一 ID
        static COUNTER: AtomicUsize = AtomicUsize::new(0);
        Self(COUNTER.fetch_add(1, Ordering::Relaxed))
    }
}
```

**设计要点**：

- 使用 `AtomicUsize` 确保线程安全的 ID 生成
- 实现 `Copy` trait，方便传递
- 实现 `Hash` trait，可用于 HashMap 键

#### 3.1.2 EventBusStats

```rust
/// 事件总线性能统计
#[derive(Debug, Clone, Default)]
pub struct EventBusStats {
    /// 已发布的事件总数
    pub events_published: usize,
    /// 已投递到订阅者的事件总数
    pub events_delivered: usize,
    /// 当前活跃订阅数
    pub active_subscriptions: usize,
    /// 历史总订阅数
    pub total_subscriptions: usize,
}
```

**用途**：

- 监控事件总线健康状态
- 性能分析和调优
- 调试订阅泄漏问题

#### 3.1.3 Subscriber<T>

```rust
/// 订阅者结构，包含回调和过滤条件
struct Subscriber<T> {
    id: SubscriptionId,
    /// 回调函数，返回 true 保持订阅，返回 false 自动取消
    callback: Box<dyn Fn(&T) -> bool + Send + Sync>,
    /// 可选的过滤谓词，返回 true 才会调用 callback
    filter: Option<Box<dyn Fn(&T) -> bool + Send + Sync>>,
}

impl<T> Subscriber<T> {
    /// 检查是否应该通知此订阅者
    fn should_notify(&self, event: &T) -> bool {
        match &self.filter {
            Some(filter) => filter(event),
            None => true,
        }
    }

    /// 通知订阅者
    fn notify(&self, event: &T) -> bool {
        (self.callback)(event)
    }
}
```

**设计亮点**：

1. **回调返回值控制生命周期**
   - `callback` 返回 `bool` 类型
   - 返回 `true`：保持订阅
   - 返回 `false`：自动取消订阅（一次性订阅）
2. **双重过滤机制**
   - `filter`：预过滤，决定是否调用 callback
   - `callback` 返回值：后过滤，决定是否继续订阅
3. **Trait Object 动态分发**
   - 使用 `Box<dyn Fn(...)>` 允许不同类型的闭包
   - `Send + Sync` 约束确保线程安全

#### 3.1.4 EventBus<T> (核心实现)

```rust
/// 泛型事件总线核心实现
pub struct EventBus<T> {
    subscribers: Vec<Subscriber<T>>,
    stats: EventBusStats,
}

impl<T> EventBus<T>
where
    T: Clone,  // 事件需要支持 Clone，因为可能投递到多个订阅者
{
    /// 创建新的事件总线
    pub fn new() -> Self {
        Self {
            subscribers: Vec::new(),
            stats: EventBusStats::default(),
        }
    }
}
```

**泛型约束** **`T: Clone`** **的原因**：

- 一个事件可能需要投递到多个订阅者
- 每个订阅者可能需要独立的事件副本
- 避免共享引用带来的生命周期问题

### 3.2 核心方法实现

#### 3.2.1 subscribe - 基础订阅

```rust
/// 订阅事件
///
/// # 参数
/// - `callback`: 回调函数，接收事件引用，返回 bool 控制是否保持订阅
///
/// # 返回
/// - `SubscriptionId`: 可用于后续取消订阅
pub fn subscribe<F>(&mut self, callback: F) -> SubscriptionId
where
    F: Fn(&T) -> bool + Send + Sync + 'static,
{
    let id = SubscriptionId::new();
    let subscriber = Subscriber {
        id,
        callback: Box::new(callback),
        filter: None,  // 无过滤条件
    };

    self.subscribers.push(subscriber);
    self.stats.active_subscriptions += 1;
    self.stats.total_subscriptions += 1;

    log::trace!("[EventBus] New subscription: {:?}", id);
    id
}
```

**使用示例**：

```rust
// 永久订阅，持续接收事件
let id = bus.subscribe(|event: &TestEvent| {
    println!("Received: {:?}", event);
    true  // 返回 true 保持订阅
});

// 一次性订阅，接收一次后自动取消
let id = bus.subscribe(|event: &TestEvent| {
    println!("Received once: {:?}", event);
    false  // 返回 false 自动取消订阅
});
```

#### 3.2.2 subscribe\_with\_filter - 带过滤的订阅

```rust
/// 带过滤条件的订阅
///
/// # 参数
/// - `callback`: 事件处理回调
/// - `filter`: 过滤谓词，返回 true 才会调用 callback
pub fn subscribe_with_filter<F, P>(
    &mut self, 
    callback: F, 
    filter: Option<P>
) -> SubscriptionId
where
    F: Fn(&T) -> bool + Send + Sync + 'static,
    P: Fn(&T) -> bool + Send + Sync + 'static,
{
    let id = SubscriptionId::new();
    let subscriber = Subscriber {
        id,
        callback: Box::new(callback),
        filter: filter.map(|f| Box::new(f) as Box<dyn Fn(&T) -> bool + Send + Sync>),
    };

    self.subscribers.push(subscriber);
    self.stats.active_subscriptions += 1;
    self.stats.total_subscriptions += 1;

    log::trace!("[EventBus] New subscription: {:?}", id);
    id
}
```

**使用示例**：

```rust
// 只接收 id > 5 的事件
bus.subscribe_with_filter(
    |event: &TestEvent| {
        println!("Received filtered: {:?}", event);
        true
    },
    |event: &TestEvent| event.id > 5,  // 过滤条件
);
```

#### 3.2.3 subscribe\_once - 一次性订阅

```rust
/// 订阅单次事件，接收后自动取消
///
/// 使用 `Arc<Mutex<Option<F>>>` 包装 FnOnce，使其可以被多次调用
/// （实际上只会调用一次，然后 take 走）
pub fn subscribe_once<F>(&mut self, callback: F) -> SubscriptionId
where
    F: FnOnce(&T) + Send + Sync + 'static,
{
    // 使用 Arc<Mutex> 包装 FnOnce，使其可以在 Fn 中被调用
    let callback_cell = Arc::new(Mutex::new(Some(callback)));
    
    self.subscribe(move |event| {
        // 第一次调用时 take 走闭包并执行
        if let Some(cb) = callback_cell.lock().unwrap().take() {
            cb(event);
            false  // 自动取消订阅
        } else {
            false  // 已经执行过，保持取消状态
        }
    })
}
```

**设计技巧**：

`FnOnce` 只能被调用一次，但 `subscribe` 需要 `Fn`（可多次调用）。解决方案：

1. 使用 `Arc<Mutex<Option<F>>>` 包装 `FnOnce`
2. 第一次调用时 `take()` 取出闭包并执行
3. 后续调用时 `take()` 返回 `None`，直接返回 `false`

**使用示例**：

```rust
bus.subscribe_once(|event: &TestEvent| {
    println!("This will only be called once: {:?}", event);
});

bus.publish(event1);  // 会调用
bus.publish(event2);  // 不会调用，已自动取消
```

#### 3.2.4 unsubscribe - 取消订阅

```rust
/// 取消订阅
///
/// # 返回
/// - `true`: 找到并移除了订阅
/// - `false`: 订阅不存在
pub fn unsubscribe(&mut self, id: SubscriptionId) -> bool {
    if let Some(pos) = self.subscribers.iter().position(|s| s.id == id) {
        self.subscribers.remove(pos);
        self.stats.active_subscriptions = self.stats.active_subscriptions.saturating_sub(1);
        log::trace!("[EventBus] Unsubscribed: {:?}", id);
        true
    } else {
        log::warn!("[EventBus] Subscription not found: {:?}", id);
        false
    }
}
```

**注意事项**：

- 使用 `saturating_sub` 避免 underflow
- 订阅不存在时记录 warn 日志，便于调试

#### 3.2.5 publish - 发布事件

```rust
/// 发布事件到所有订阅者
///
/// 流程：
/// 1. 遍历所有订阅者
/// 2. 检查 filter（如果有）
/// 3. 调用 callback
/// 4. 如果 callback 返回 false，标记为待移除
/// 5. 批量移除一次性订阅者
pub fn publish(&mut self, event: T) {
    self.stats.events_published += 1;

    let mut to_remove = Vec::new();

    for subscriber in &self.subscribers {
        if subscriber.should_notify(&event) {
            self.stats.events_delivered += 1;

            // 如果 callback 返回 false，标记为待移除
            if !subscriber.notify(&event) {
                to_remove.push(subscriber.id);
            }
        }
    }

    // 批量移除一次性订阅者（避免遍历中修改集合）
    for id in to_remove {
        self.unsubscribe(id);
    }

    log::trace!(
        "[EventBus] Published event to {} subscribers",
        self.subscribers.len()
    );
}
```

**关键设计决策**：

1. **延迟移除**
   - 不在遍历过程中直接修改 `subscribers` 向量
   - 先收集需要移除的订阅者 ID，遍历结束后批量移除
   - 避免迭代器失效问题
2. **事件 Clone**
   - 方法签名是 `publish(&mut self, event: T)` 而不是 `&T`
   - 但 `T: Clone` 约束确保可以复制
   - 实际上 `callback` 接收 `&T`，所以不需要在 publish 时 clone
3. **统计更新时机**
   - `events_published`：进入方法时立即更新
   - `events_delivered`：每个订阅者成功通知后更新

### 3.3 线程安全包装

#### 3.3.1 EventBusContainer<T>

```rust
/// 线程安全的 EventBus 包装器
#[derive(Clone)]
pub struct EventBusContainer<T> {
    inner: Arc<Mutex<EventBus<T>>>,
}

impl<T> EventBusContainer<T>
where
    T: Clone,
{
    pub fn new() -> Self {
        Self {
            inner: Arc::new(Mutex::new(EventBus::new())),
        }
    }

    // 所有方法都通过 lock() 获取互斥锁
    pub fn subscribe<F>(&self, callback: F) -> SubscriptionId
    where
        F: Fn(&T) -> bool + Send + Sync + 'static,
    {
        let mut bus = self.inner.lock().unwrap();
        bus.subscribe(callback)
    }

    pub fn publish(&self, event: T) {
        let mut bus = self.inner.lock().unwrap();
        bus.publish(event)
    }

    // ... 其他方法类似
}
```

**设计要点**：

1. **`Arc<Mutex<>>`** **组合**
   - `Arc`：共享所有权，支持 `Clone`
   - `Mutex`：内部可变性，线程安全
2. **`#[derive(Clone)]`**
   - 因为 `Arc` 实现了 `Clone`
   - 克隆后共享同一个内部 `EventBus`
3. **锁的使用**
   - 每个方法都调用 `lock().unwrap()`
   - 假设不会发生锁中毒（poisoning）
   - 实际生产环境可能需要更健壮的错误处理

**使用场景对比**：

| 场景    | 使用类型                   | 说明                                |
| ----- | ---------------------- | --------------------------------- |
| 单线程环境 | `EventBus<T>`          | 直接使用，无锁开销                         |
| 多线程环境 | `EventBusContainer<T>` | 线程安全，需要 `Arc<Mutex>`              |
| 应用全局  | `EventHub`             | 封装了 `EventBusContainer<AppEvent>` |

***

## 4. EventHub 应用层封装

### 4.1 设计理念

`EventHub` 是对 `EventBusContainer<AppEvent>` 的领域特定封装，提供：

1. **统一事件类型**：`AppEvent` 枚举包含所有应用事件
2. **领域 API**：如 `subscribe_session_updates`、`publish_session_update`
3. **内置过滤**：订阅方法内置过滤逻辑，简化调用方代码

### 4.2 AppEvent 枚举

```rust
#[derive(Clone, Debug)]
pub enum AppEvent {
    /// Agent 配置变更事件
    AgentConfig(AgentConfigEvent),
    /// 代码选择事件（编辑器中选中代码）
    CodeSelection(CodeSelectionEvent),
    /// 权限请求事件（Agent 请求用户权限）
    PermissionRequest(Box<PermissionRequestEvent>),
    /// 会话更新事件（Agent 发送的消息流）
    SessionUpdate(SessionUpdateEvent),
    /// 工作空间更新事件（任务、会话状态等）
    WorkspaceUpdate(WorkspaceUpdateEvent),
}
```

**设计要点**：

1. **`Box<PermissionRequestEvent>`**
   - `PermissionRequestEvent` 可能较大
   - 使用 `Box` 减少枚举变体的大小
   - 提高缓存效率
2. **`Clone`** **+** **`Debug`**
   - `Clone`：满足 `EventBus<T>` 的 `T: Clone` 约束
   - `Debug`：便于日志和调试

### 4.3 EventHub 结构

```rust
#[derive(Clone)]
pub struct EventHub {
    bus: EventBusContainer<AppEvent>,
}

impl EventHub {
    pub fn new() -> Self {
        Self {
            bus: EventBusContainer::new(),
        }
    }
}
```

**`Clone`** **的意义**：

- `EventHub` 可以被克隆，多个组件共享同一个事件总线
- 实际上是 `Arc` 的克隆，内部状态共享

### 4.4 领域特定的订阅 API

EventHub 提供了一系列针对特定事件类型的订阅方法，内置过滤逻辑。

#### 4.4.1 会话更新订阅

```rust
/// 订阅所有会话更新事件
pub fn subscribe_session_updates<F>(&self, callback: F) -> SubscriptionId
where
    F: Fn(&SessionUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        // 回调：只处理 SessionUpdate 类型的事件
        move |event| {
            if let AppEvent::SessionUpdate(event) = event {
                callback(event);
            }
            true  // 保持订阅
        },
        // 过滤：只匹配 SessionUpdate 类型
        |event| matches!(event, AppEvent::SessionUpdate(_)),
    )
}

/// 订阅特定会话的更新事件
pub fn subscribe_session_updates_for_session<F>(
    &self,
    session_id: String,  // 目标会话 ID
    callback: F,
) -> SubscriptionId
where
    F: Fn(&SessionUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::SessionUpdate(event) = event {
                callback(event);
            }
            true
        },
        // 过滤：类型匹配 + session_id 匹配
        move |event| {
            matches!(
                event,
                AppEvent::SessionUpdate(event) if event.session_id == session_id
            )
        },
    )
}

/// 订阅特定 Agent 的会话更新事件
pub fn subscribe_session_updates_for_agent<F>(
    &self,
    agent_name: String,
    callback: F,
) -> SubscriptionId
where
    F: Fn(&SessionUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::SessionUpdate(event) = event {
                callback(event);
            }
            true
        },
        move |event| {
            matches!(
                event,
                AppEvent::SessionUpdate(event)
                    if event.agent_name.as_ref().map(|n| n == &agent_name).unwrap_or(false)
            )
        },
    )
}
```

**设计模式**：

这是 **模板方法模式** 的变体：

- 固定的订阅流程（`subscribe_with_filter`）
- 可变的过滤条件（通过闭包参数传入）
- 调用方只需关心业务逻辑，无需处理 `AppEvent` 匹配

#### 4.4.2 权限请求订阅

```rust
/// 订阅所有权限请求
pub fn subscribe_permission_requests<F>(&self, callback: F) -> SubscriptionId
where
    F: Fn(&PermissionRequestEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::PermissionRequest(event) = event {
                callback(event.as_ref());  // 解引用 Box
            }
            true
        },
        |event| matches!(event, AppEvent::PermissionRequest(_)),
    )
}

/// 订阅特定会话的权限请求
pub fn subscribe_permission_requests_for_session<F>(
    &self,
    session_id: String,
    callback: F,
) -> SubscriptionId
where
    F: Fn(&PermissionRequestEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::PermissionRequest(event) = event {
                callback(event.as_ref());
            }
            true
        },
        move |event| {
            matches!(
                event,
                AppEvent::PermissionRequest(event) if event.session_id == session_id
            )
        },
    )
}
```

#### 4.4.3 工作空间更新订阅

```rust
/// 订阅所有工作空间更新
pub fn subscribe_workspace_updates<F>(&self, callback: F) -> SubscriptionId
where
    F: Fn(&WorkspaceUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::WorkspaceUpdate(event) = event {
                callback(event);
            }
            true
        },
        |event| matches!(event, AppEvent::WorkspaceUpdate(_)),
    )
}

/// 订阅特定工作空间的更新
pub fn subscribe_workspace_updates_for_workspace<F>(
    &self,
    workspace_id: String,
    callback: F,
) -> SubscriptionId
where
    F: Fn(&WorkspaceUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::WorkspaceUpdate(event) = event {
                callback(event);
            }
            true
        },
        move |event| {
            matches!(
                event,
                AppEvent::WorkspaceUpdate(
                    WorkspaceUpdateEvent::TaskCreated { workspace_id: wid, .. }
                        | WorkspaceUpdateEvent::TaskRemoved { workspace_id: wid, .. }
                        | WorkspaceUpdateEvent::WorkspaceAdded { workspace_id: wid }
                        | WorkspaceUpdateEvent::WorkspaceRemoved { workspace_id: wid }
                ) if wid == &workspace_id
            )
        },
    )
}
```

**复杂过滤示例**：

这个方法展示了如何对枚举的多个变体进行模式匹配：

```rust
move |event| {
    matches!(
        event,
        AppEvent::WorkspaceUpdate(
            // 匹配 4 种不同的事件变体
            WorkspaceUpdateEvent::TaskCreated { workspace_id: wid, .. }
                | WorkspaceUpdateEvent::TaskRemoved { workspace_id: wid, .. }
                | WorkspaceUpdateEvent::WorkspaceAdded { workspace_id: wid }
                | WorkspaceUpdateEvent::WorkspaceRemoved { workspace_id: wid }
        ) if wid == &workspace_id  // 守卫条件
    )
}
```

#### 4.4.4 更细粒度的订阅

EventHub 还提供了针对特定事件子类型的订阅：

```rust
/// 只订阅会话状态更新事件
pub fn subscribe_workspace_session_status<F>(&self, callback: F) -> SubscriptionId
where
    F: Fn(&String, &SessionStatus) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::WorkspaceUpdate(WorkspaceUpdateEvent::SessionStatusUpdated {
                session_id,
                status,
                ..
            }) = event
            {
                callback(session_id, status);  // 直接提取字段
            }
            true
        },
        |event| {
            matches!(
                event,
                AppEvent::WorkspaceUpdate(WorkspaceUpdateEvent::SessionStatusUpdated { .. })
            )
        },
    )
}

/// 只订阅任务相关事件
pub fn subscribe_workspace_task_events<F>(&self, callback: F) -> SubscriptionId
where
    F: Fn(&WorkspaceUpdateEvent) + Send + Sync + 'static,
{
    self.subscribe_with_filter(
        move |event| {
            if let AppEvent::WorkspaceUpdate(event) = event {
                callback(event);
            }
            true
        },
        |event| {
            matches!(
                event,
                AppEvent::WorkspaceUpdate(
                    WorkspaceUpdateEvent::TaskCreated { .. }
                        | WorkspaceUpdateEvent::TaskUpdated { .. }
                        | WorkspaceUpdateEvent::TaskRemoved { .. }
                )
            )
        },
    )
}
```

### 4.5 领域特定的发布 API

EventHub 也提供了简化的发布方法：

```rust
/// 发布会话更新事件
pub fn publish_session_update(&self, event: SessionUpdateEvent) {
    self.publish(AppEvent::SessionUpdate(event));
}

/// 发布权限请求事件
pub fn publish_permission_request(&self, event: PermissionRequestEvent) {
    self.publish(AppEvent::PermissionRequest(Box::new(event)));
}

/// 发布工作空间更新事件
pub fn publish_workspace_update(&self, event: WorkspaceUpdateEvent) {
    self.publish(AppEvent::WorkspaceUpdate(event));
}

/// 发布 Agent 配置更新事件
pub fn publish_agent_config_update(&self, event: AgentConfigEvent) {
    self.publish(AppEvent::AgentConfig(event));
}

/// 发布代码选择事件
pub fn publish_code_selection(&self, event: CodeSelectionEvent) {
    self.publish(AppEvent::CodeSelection(event));
}
```

**设计优势**：

1. **类型安全**：调用方无法发布错误类型的事件
2. **简化调用**：无需手动包装 `AppEvent::Xxx(event)`
3. **自动装箱**：`PermissionRequestEvent` 自动装箱为 `Box`

***

## 5. 批处理与防抖支持

### 5.1 概述

`batching.rs` 模块提供了两种事件处理优化策略：

| 策略             | 用途            | 适用场景        |
| -------------- | ------------- | ----------- |
| **Batching**   | 收集多个事件，批量处理   | 高频事件、减少处理开销 |
| **Debouncing** | 等待静默期后只处理最后一个 | 搜索输入、窗口大小调整 |

### 5.2 BatchedEvents - 事件批处理

```rust
/// 带时间窗口的批处理事件收集器
pub struct BatchedEvents<T> {
    events: Vec<T>,           // 收集的事件
    last_flush: Instant,      // 上次刷新时间
    batch_size: usize,        // 批量大小阈值
    time_window: Duration,    // 时间窗口阈值
}

impl<T> BatchedEvents<T>
where
    T: Clone,
{
    /// 创建批处理收集器
    /// - `batch_size`: 达到此数量立即刷新
    /// - `time_window`: 超过此时间即使数量不足也刷新
    pub fn new(batch_size: usize, time_window: Duration) -> Self {
        Self {
            events: Vec::with_capacity(batch_size),
            last_flush: Instant::now(),
            batch_size,
            time_window,
        }
    }

    /// 添加事件，可能触发刷新
    pub fn push(&mut self, event: T) -> Option<Vec<T>> {
        self.events.push(event);

        if self.should_flush() {
            Some(self.flush())
        } else {
            None
        }
    }

    /// 检查是否应该刷新
    fn should_flush(&self) -> bool {
        self.events.len() >= self.batch_size 
            || self.last_flush.elapsed() >= self.time_window
    }

    /// 手动刷新
    pub fn flush(&mut self) -> Vec<T> {
        let events = std::mem::replace(
            &mut self.events, 
            Vec::with_capacity(self.batch_size)
        );
        self.last_flush = Instant::now();
        events
    }
}
```

**双阈值策略**：

```
时间线：
─────────────────────────────────────────────────────────────►
         │         │         │         │         │
事件：    E1  E2    E3        E4  E5  E6        E7
         │         │         │         │         │
         ▼         ▼         ▼         ▼         ▼
批量1: [E1, E2]   批量2: [E3]  批量3: [E4,E5,E6]  等待...
         │         │         │         │
      数量触发   时间触发    数量触发
      (达到2个)  (超过窗口)  (达到3个)
```

**使用示例**：

```rust
// 批量大小 100，时间窗口 50ms
let mut batched = BatchedEvents::new(100, Duration::from_millis(50));

// 快速推送 150 个事件
for i in 0..150 {
    if let Some(batch) = batched.push(i) {
        println!("Flushed batch of size: {}", batch.len());
        // 输出: Flushed batch of size: 100
    }
}

// 剩余 50 个，等待时间窗口
thread::sleep(Duration::from_millis(60));

// 推送第 151 个，触发时间窗口刷新
if let Some(batch) = batched.push(150) {
    println!("Flushed batch of size: {}", batch.len());
    // 输出: Flushed batch of size: 51 (50 剩余 + 1 新)
}
```

### 5.3 Debouncer - 事件防抖

```rust
/// 事件防抖器 - 只在静默期后发射最后一个事件
pub struct Debouncer<T> {
    last_event: Option<(T, Instant)>,  // 最后一个事件及其时间
    quiet_period: Duration,             // 静默期时长
}

impl<T> Debouncer<T>
where
    T: Clone,
{
    pub fn new(quiet_period: Duration) -> Self {
        Self {
            last_event: None,
            quiet_period,
        }
    }

    /// 添加事件，可能发射之前的事件
    pub fn push(&mut self, event: T) -> Option<T> {
        let now = Instant::now();

        // 检查上一个事件是否超过静默期
        let should_emit = self
            .last_event
            .as_ref()
            .map(|(_, last_time)| now.duration_since(*last_time) >= self.quiet_period)
            .unwrap_or(false);

        let result = if should_emit {
            self.last_event.take().map(|(evt, _)| evt)
        } else {
            None
        };

        // 存储新事件
        self.last_event = Some((event, now));

        result
    }

    /// 手动发射待处理事件
    pub fn flush(&mut self) -> Option<T> {
        self.last_event.take().map(|(evt, _)| evt)
    }
}
```

**防抖原理**：

```
时间线（静默期 = 100ms）：
─────────────────────────────────────────────────────────────►
         │    │    │    │              │
事件：    E1   E2   E3   E4             E5
         │    │    │    │              │
         │    │    │    │              │
         └────┴────┴────┘              │
           间隔 < 100ms                 │
           (被合并，只保留 E4)          │
                                         │
                                         ▼
                                    间隔 > 100ms
                                    (发射 E4，存储 E5)

最终发射的事件：E4, (E5 在 flush 时发射)
```

**使用示例**：

```rust
// 静默期 100ms
let mut debouncer = Debouncer::new(Duration::from_millis(100));

// 快速输入（模拟用户打字）
for i in 0..5 {
    let result = debouncer.push(format!("query_{}", i));
    println!("Push {}: emitted {:?}", i, result);
    // 全部输出: Push N: emitted None
    thread::sleep(Duration::from_millis(10));  // 间隔 10ms < 100ms
}

// 等待超过静默期
thread::sleep(Duration::from_millis(150));

// 推送新事件，触发上一个事件的发射
let result = debouncer.push("final_query".to_string());
println!("After wait: emitted {:?}", result);
// 输出: After wait: emitted Some("query_4")

// 手动刷新最后一个
let result = debouncer.flush();
println!("Flush: emitted {:?}", result);
// 输出: Flush: emitted Some("final_query")
```

### 5.4 线程安全版本

```rust
/// 线程安全的批处理收集器
pub struct BatchedEventCollector<T> {
    inner: Arc<Mutex<BatchedEvents<T>>>,
}

/// 线程安全的防抖器
pub struct DebouncerContainer<T> {
    inner: Arc<Mutex<Debouncer<T>>>,
}
```

这些是 `BatchedEvents` 和 `Debouncer` 的线程安全包装，使用方式与 `EventBusContainer` 类似。

***

## 6. 项目中的实际应用

### 6.1 EventHub 的初始化与生命周期

#### 6.1.1 初始化位置

EventHub 在 `AppState::init()` 中创建：

```rust
// src/app/app_state.rs

impl AppState {
    pub fn init(cx: &mut App) {
        // ...
        
        // 创建共享事件总线
        let event_hub = EventHub::new();

        // 创建服务注册表，共享 event_hub
        let mut services = ServiceRegistry::new(event_hub.clone());

        // 创建 workspace service 并设置其 event_hub
        let mut workspace_service = WorkspaceService::new(config_path);
        workspace_service.set_event_hub(event_hub.clone());
        services.set_workspace_service(Arc::new(workspace_service));

        // ...
    }
}
```

#### 6.1.2 服务注册

EventHub 被注入到多个服务中：

```rust
// 设置 AgentManager 时初始化更多服务
pub fn set_agent_manager(
    &mut self,
    manager: Arc<AgentManager>,
    initial_config: Config,
    cx: &mut AppContext,
) {
    let event_hub = self.services.event_hub.clone();

    // AgentService
    let mut agent_service = AgentService::new(manager.clone());
    agent_service.set_event_hub(event_hub.clone());

    // MessageService
    let message_service = Arc::new(MessageService::new(
        event_hub.clone(),
        agent_service.clone(),
        persistence_service,
    ));

    // AgentConfigService
    let mut service = AgentConfigService::new(
        initial_config.clone(),
        config_path.clone(),
        manager.clone(),
        event_hub.clone(),
    );

    // ...
}
```

**依赖关系图**：

```
                    ┌──────────────┐
                    │   AppState   │
                    │  (全局状态)   │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ ServiceRegistry│
                    │              │
                    │ event_hub:   │
                    │   EventHub   │
                    └──────┬───────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │Workspace │    │ Message  │    │ Agent    │
    │ Service  │    │ Service  │    │ Service  │
    └──────────┘    └──────────┘    └──────────┘
           │               │               │
           └───────────────┼───────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  其他服务     │
                    │ (Config, AI) │
                    └──────────────┘
```

### 6.2 事件发布者 - Agent 进程

Agent 进程通过 `GuiClient` 发布事件：

```rust
// crates/agentx-agent/src/client.rs

pub struct GuiClient {
    agent_name: String,
    event_hub: EventHub,
    permission_tx: Arc<Mutex<HashMap<String, oneshot::Sender<PermissionOutcome>>>>,
}

// 实现 ACP 协议的 GuiCallback trait
#[async_trait]
impl acp::GuiCallback for GuiClient {
    /// 处理会话更新（Agent 发送的消息流）
    async fn session_notification(
        &self,
        args: acp::SessionNotificationParams,
    ) -> acp::Result<()> {
        let event = SessionUpdateEvent {
            session_id: args.session_id,
            agent_name: Some(self.agent_name.clone()),
            update: Arc::new(args.update),
        };

        log::debug!("[GuiClient] Publishing SessionUpdateEvent to bus");
        self.event_hub.publish_session_update(event);
        Ok(())
    }

    /// 处理权限请求（Agent 需要用户确认）
    async fn request_permission(
        &self,
        event: acp::RequestPermissionParams,
    ) -> acp::Result<acp::PermissionOutcome> {
        let (tx, rx) = oneshot::channel();
        
        // 存储发送端，等待 UI 响应
        self.permission_tx
            .lock()
            .unwrap()
            .insert(event.permission_id.clone(), tx);

        // 发布权限请求事件
        self.event_hub.publish_permission_request(event);

        // 等待用户响应
        rx.await.map_err(|_| {
            acp::Error::internal_error().data("permission request channel closed")
        })
    }
}
```

**发布流程**：

```
┌──────────────────────────────────────────────────────────────────────┐
│                      Agent 事件发布流程                                │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐                                                    │
│  │ Agent 进程    │                                                    │
│  │ (Node.js)    │                                                    │
│  └──────┬───────┘                                                    │
│         │                                                            │
│         │ stdin/stdout (JSON-RPC)                                   │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    AgentWorker (Rust 线程)                    │   │
│  │                                                              │   │
│  │  1. 解析 ACP 协议消息                                         │   │
│  │  2. 调用 GuiClient::session_notification()                   │   │
│  │  3. 或调用 GuiClient::request_permission()                   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                         EventHub                               │   │
│  │                                                              │   │
│  │  publish_session_update(SessionUpdateEvent)                  │   │
│  │  或                                                           │   │
│  │  publish_permission_request(PermissionRequestEvent)          │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.3 事件订阅者 - UI 面板

#### 6.3.1 ConversationPanel 订阅

```rust
// src/panels/conversation/panel.rs

impl ConversationPanel {
    /// 订阅会话更新
    fn subscribe_to_updates(
        &mut self,
        session_filter: Option<String>,
        window: &mut Window,
        cx: &mut Context<Self>,
    ) {
        // 获取 MessageService
        let message_service = AppState::global(cx)
            .services
            .message_service()
            .cloned();

        if let Some(message_service) = message_service {
            // 使用 MessageService 订阅（内部封装了 EventHub）
            let mut rx = message_service.subscribe_session_updates(session_filter);

            //  spawn 后台任务接收更新
            cx.spawn(async move |cx| {
                while let Some(event) = rx.recv().await {
                    // 处理事件更新
                    // ...
                }
            }).detach();
        }
    }

    /// 订阅权限请求
    fn subscribe_to_permission_requests(
        &mut self,
        session_filter: Option<String>,
        window: &mut Window,
        cx: &mut Context<Self>,
    ) {
        let event_hub = AppState::global(cx).services.event_hub.clone();

        // 创建通道
        let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel();

        // 直接使用 EventHub 订阅
        if let Some(filter_id) = session_filter.clone() {
            // 订阅特定会话的权限请求
            event_hub.subscribe_permission_requests_for_session(filter_id, move |event| {
                let _ = tx.send(event.clone());
            });
        } else {
            // 订阅所有权限请求
            event_hub.subscribe_permission_requests(move |event| {
                let _ = tx.send(event.clone());
            });
        }

        // 后台任务处理权限请求
        cx.spawn(async move |cx| {
            while let Some(event) = rx.recv().await {
                // 显示权限请求 UI
                // ...
            }
        }).detach();
    }
}
```

#### 6.3.2 MessageService 封装

MessageService 提供了更高级的订阅封装：

```rust
// crates/agentx-services/src/message_service.rs

impl MessageService {
    /// 订阅会话更新，返回 channel receiver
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
}
```

**为什么使用 Channel 封装**：

| 直接订阅                  | Channel 封装         |
| --------------------- | ------------------ |
| 回调在发布者线程执行            | 接收者可以控制执行上下文       |
| 阻塞会影响发布者              | 异步处理，不阻塞发布         |
| 需要手动管理 SubscriptionId | 可以使用 select! 合并多个流 |
| 生命周期管理复杂              | Channel 自动管理       |

**订阅流程图**：

```
┌──────────────────────────────────────────────────────────────────────┐
│                      ConversationPanel 订阅流程                        │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ConversationPanel                                                   │
│       │                                                              │
│       │ subscribe_to_updates()                                      │
│       ▼                                                              │
│  MessageService::subscribe_session_updates(session_id)              │
│       │                                                              │
│       ├───▶ 1. 创建 (tx, rx) channel                                │
│       │                                                              │
│       ├───▶ 2. event_hub.subscribe_session_updates(move |event| {  │
│       │         // 过滤 session_id (如果指定)                        │
│       │         tx.send(event.clone())  // 发送到 channel           │
│       │      })                                                      │
│       │                                                              │
│       └───▶ 3. 返回 rx (receiver)                                   │
│                                                                      │
│       ▼                                                              │
│  cx.spawn(async move |cx| {                                          │
│      while let Some(event) = rx.recv().await {                      │
│          // 在 UI 任务中处理事件                                      │
│          cx.update(|this, window, cx| {                              │
│              this.message_stream.process_update(...)                 │
│          });                                                          │
│      }                                                                │
│  }).detach();                                                         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.4 事件订阅者 - 服务层

#### 6.4.1 MessageService 持久化订阅

```rust
// crates/agentx-services/src/message_service.rs

impl MessageService {
    /// 初始化持久化订阅
    ///
    /// 订阅事件总线，自动保存消息到磁盘
    pub fn init_persistence(&self) {
        let persistence_service = self.persistence_service.clone();
        let event_hub = self.event_hub.clone();
        let agent_service = self.agent_service.clone();

        // 订阅会话更新，自动持久化
        event_hub.subscribe_session_updates(move |event| {
            let session_id = event.session_id.clone();
            let update = (*event.update).clone();
            
            // 异步保存到磁盘
            smol::spawn(async move {
                if let Err(e) = persistence_service.save_update(&session_id, update).await {
                    log::error!("Failed to persist message: {}", e);
                }
            }).detach();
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
}
```

**服务层订阅的特点**：

1. **无 UI 依赖**：不依赖 GPUI context
2. **后台处理**：使用 `smol::spawn` 异步处理
3. **跨线程**：订阅回调可能在任意线程执行
4. **生命周期长**：通常在服务创建时订阅，销毁时取消

### 6.5 完整数据流示例

让我们通过一个完整的场景来理解 EventBus 的工作方式：

#### 场景：用户发送消息，Agent 回复

```
┌──────────────────────────────────────────────────────────────────────┐
│                    完整消息数据流示例                                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  阶段 1: 用户发送消息                                                 │
│  ─────────────────────                                               │
│                                                                      │
│  ┌──────────────┐                                                    │
│  │ Conversation │                                                    │
│  │    Panel     │                                                    │
│  └──────┬───────┘                                                    │
│         │                                                            │
│         │ 用户输入 "Hello"                                            │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              SendMessageToSession Action                       │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              DockWorkspace::on_action_xxx()                   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              MessageService::send_message_to_session()        │   │
│  │                                                              │   │
│  │  1. 验证会话存在                                              │   │
│  │  2. publish_user_content_block()  ←── 立即 UI 反馈           │   │
│  │  3. agent_service.send_prompt()  ←── 发送到 Agent            │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  阶段 2: Agent 回复消息                                               │
│  ─────────────────────                                               │
│                                                                      │
│  ┌──────────────┐                                                    │
│  │ Agent 进程    │                                                    │
│  │  (Node.js)   │                                                    │
│  └──────┬───────┘                                                    │
│         │                                                            │
│         │ JSON-RPC 响应                                              │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              GuiClient::session_notification()                 │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              EventHub::publish_session_update()                │   │
│  │                                                              │   │
│  │  遍历订阅者：                                                 │   │
│  │  - ConversationPanel (显示消息)                               │   │
│  │  - MessageService (持久化)                                   │   │
│  │  - TaskPanel (更新任务状态)                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│         │                                                            │
│         ├───▶ ConversationPanel: 更新消息流 UI                      │
│         ├───▶ MessageService: 保存到磁盘                            │
│         └───▶ TaskPanel: 更新任务列表                                │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

***

## 7. 测试覆盖

EventBus 实现包含完整的单元测试，位于 `core.rs` 和 `hub.rs` 的 `#[cfg(test)]` 模块中。

### 7.1 核心测试用例

```rust
// core.rs 中的测试

#[test]
fn test_subscribe_and_publish() {
    // 验证基本的订阅-发布功能
}

#[test]
fn test_subscribe_with_filter() {
    // 验证过滤功能
}

#[test]
fn test_subscribe_once() {
    // 验证一次性订阅
}

#[test]
fn test_unsubscribe() {
    // 验证取消订阅
}

#[test]
fn test_one_shot_callback() {
    // 验证 callback 返回 false 自动取消
}

#[test]
fn test_stats() {
    // 验证统计功能
}

#[test]
fn test_clear() {
    // 验证清除所有订阅
}
```

### 7.2 批处理测试

```rust
// batching.rs 中的测试

#[test]
fn test_batched_events_size_limit() {
    // 验证批量大小阈值
}

#[test]
fn test_batched_events_time_window() {
    // 验证时间窗口阈值
}

#[test]
fn test_debouncer() {
    // 验证防抖基本功能
}

#[test]
fn test_debouncer_rapid_events() {
    // 验证快速事件合并
}
```

### 7.3 运行测试

```bash
# 运行所有 EventBus 相关测试
cargo test -p agentx-event-bus

# 运行特定测试
cargo test -p agentx-event-bus test_subscribe_and_publish
```

***

## 8. 设计模式与最佳实践

### 8.1 使用的设计模式

| 模式        | 应用位置            | 说明                    |
| --------- | --------------- | --------------------- |
| **发布-订阅** | EventBus 核心     | 解耦发布者和订阅者             |
| **模板方法**  | EventHub 订阅 API | 固定流程，可变过滤条件           |
| **RAII**  | SubscriptionId  | 虽然没有自动 Drop，但 ID 管理类似 |
| **命令模式**  | 事件本身            | 事件封装了发生的事情            |
| **观察者**   | Subscriber      | 订阅者观察事件变化             |

### 8.2 最佳实践

#### 8.2.1 订阅管理

```rust
// 推荐：保存 SubscriptionId，在适当的时候取消订阅
struct MyComponent {
    subscription_id: Option<SubscriptionId>,
}

impl MyComponent {
    fn init(&mut self, event_hub: &EventHub, cx: &mut Context<Self>) {
        let entity = cx.entity();
        self.subscription_id = Some(event_hub.subscribe_session_updates(move |event| {
            // 处理事件
            true
        }));
    }
    
    fn cleanup(&mut self, event_hub: &EventHub) {
        if let Some(id) = self.subscription_id.take() {
            event_hub.unsubscribe(id);
        }
    }
}
```

#### 8.2.2 避免回调阻塞

```rust
// 不推荐：回调中执行耗时操作
event_hub.subscribe_session_updates(|event| {
    // 阻塞操作！会影响其他订阅者和发布者
    std::thread::sleep(Duration::from_secs(1));
    true
});

// 推荐：使用 channel 异步处理
let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel();

event_hub.subscribe_session_updates(move |event| {
    let _ = tx.send(event.clone());  // 非阻塞
    true
});

// 单独的任务处理
tokio::spawn(async move {
    while let Some(event) = rx.recv().await {
        // 耗时操作在这里执行
        heavy_processing(&event).await;
    }
});
```

#### 8.2.3 使用领域 API

```rust
// 不推荐：直接使用通用 subscribe，手动匹配
event_hub.subscribe(|event| {
    if let AppEvent::SessionUpdate(update) = event {
        if update.session_id == target_session {
            // 处理
        }
    }
    true
});

// 推荐：使用领域特定的订阅 API
event_hub.subscribe_session_updates_for_session(
    target_session,
    |update| {
        // 直接处理，无需匹配
    },
);
```

### 8.3 性能考虑

#### 8.3.1 事件 Clone 开销

```rust
// EventBus::publish 中，事件被传递给多个订阅者
// 每个订阅者的 callback 接收 &T，所以不需要 clone

// 但如果订阅者需要拥有事件的所有权：
event_hub.subscribe_session_updates(|event| {
    let owned_event = event.clone();  // 这里需要 clone
    // ...
    true
});

// 优化：使用 Arc 包装大事件
pub struct SessionUpdateEvent {
    pub session_id: String,
    pub agent_name: Option<String>,
    pub update: Arc<SessionUpdate>,  // 大对象用 Arc 共享
}
```

#### 8.3.2 订阅者数量

- 每个 `publish` 都会遍历所有订阅者
- 大量订阅者会影响发布性能
- 建议：使用过滤减少不必要的通知

#### 8.3.3 锁竞争

`EventBusContainer` 使用 `Mutex`，高并发场景可能有锁竞争：

```rust
// 可能的优化方向（如果需要）：
// 1. 使用 RwLock 替代 Mutex（读多写少）
// 2. 使用分片（Sharding）减少锁粒度
// 3. 使用无锁队列（Crossbeam）

// 当前实现对于大多数场景已经足够
```

***

## 9. 扩展指南

### 9.1 添加新事件类型

#### 步骤 1：定义事件类型

```rust
// crates/agentx-types/src/events.rs

#[derive(Clone, Debug)]
pub struct CodeReviewEvent {
    pub review_id: String,
    pub session_id: String,
    pub status: CodeReviewStatus,
    pub issue_count: usize,
}
```

#### 步骤 2：添加到 AppEvent 枚举

```rust
// crates/agentx-event-bus/src/hub.rs

#[derive(Clone, Debug)]
pub enum AppEvent {
    // ... 现有事件 ...
    
    // 新增
    CodeReview(CodeReviewEvent),
}
```

#### 步骤 3：添加订阅和发布 API

```rust
// crates/agentx-event-bus/src/hub.rs

impl EventHub {
    // 订阅 API
    pub fn subscribe_code_review_updates<F>(&self, callback: F) -> SubscriptionId
    where
        F: Fn(&CodeReviewEvent) + Send + Sync + 'static,
    {
        self.subscribe_with_filter(
            move |event| {
                if let AppEvent::CodeReview(event) = event {
                    callback(event);
                }
                true
            },
            |event| matches!(event, AppEvent::CodeReview(_)),
        )
    }
    
    // 带过滤的订阅
    pub fn subscribe_code_review_for_session<F>(
        &self,
        session_id: String,
        callback: F,
    ) -> SubscriptionId
    where
        F: Fn(&CodeReviewEvent) + Send + Sync + 'static,
    {
        self.subscribe_with_filter(
            move |event| {
                if let AppEvent::CodeReview(event) = event {
                    callback(event);
                }
                true
            },
            move |event| {
                matches!(
                    event,
                    AppEvent::CodeReview(e) if e.session_id == session_id
                )
            },
        )
    }
    
    // 发布 API
    pub fn publish_code_review_update(&self, event: CodeReviewEvent) {
        self.publish(AppEvent::CodeReview(event));
    }
}
```

### 9.2 自定义事件总线

如果需要为特定领域创建独立的事件总线：

```rust
// 定义特定领域的事件
#[derive(Clone, Debug)]
enum EditorEvent {
    CursorMoved { line: u32, column: u32 },
    TextChanged { start: usize, end: usize },
    FileSaved { path: String },
}

// 创建特定领域的 EventHub
struct EditorEventHub {
    bus: EventBusContainer<EditorEvent>,
}

impl EditorEventHub {
    pub fn new() -> Self {
        Self {
            bus: EventBusContainer::new(),
        }
    }
    
    // 领域特定的 API
    pub fn subscribe_cursor_moved<F>(&self, callback: F) -> SubscriptionId
    where
        F: Fn(u32, u32) + Send + Sync + 'static,
    {
        self.bus.subscribe_with_filter(
            move |event| {
                if let EditorEvent::CursorMoved { line, column } = event {
                    callback(*line, *column);
                }
                true
            },
            |event| matches!(event, EditorEvent::CursorMoved { .. }),
        )
    }
    
    // ... 其他方法
}
```

***

## 10. 总结

### 10.1 核心设计亮点

1. **泛型设计**：`EventBus<T>` 支持任意事件类型，`EventHub` 封装为统一的 `AppEvent`
2. **双重过滤机制**：
   - `filter` 谓词：预过滤，决定是否调用 callback
   - `callback` 返回值：后过滤，决定是否保持订阅
3. **线程安全**：`Arc<Mutex<>>` 包装，支持多线程并发访问
4. **领域封装**：`EventHub` 提供业务友好的 API，隐藏底层匹配细节
5. **性能监控**：内置 `EventBusStats`，可追踪事件发布和投递
6. **批处理支持**：`BatchedEvents` 和 `Debouncer` 处理高频事件场景

### 10.2 架构价值

EventBus 在 AgentX 架构中扮演了关键角色：

| 方面       | 说明                                      |
| -------- | --------------------------------------- |
| **解耦**   | Agent 进程、服务层、UI 层通过事件通信，无直接依赖           |
| **可扩展性** | 添加新事件类型只需扩展 `AppEvent` 和 `EventHub` API |
| **可测试性** | 可以 mock EventHub 进行单元测试                 |
| **可观测性** | 通过 `stats()` 了解事件总线健康状态                 |

### 10.3 使用建议

1. **优先使用领域 API**：`subscribe_session_updates` 优于通用 `subscribe`
2. **避免阻塞回调**：使用 channel 异步处理耗时操作
3. **管理订阅生命周期**：保存 `SubscriptionId`，在组件销毁时取消订阅
4. **合理使用过滤**：减少不必要的事件通知，提高性能
5. **考虑事件大小**：大对象使用 `Arc` 包装，减少 clone 开销

***

## 附录：API 速查表

### EventBusContainer<T> 核心 API

| 方法                      | 签名                         | 说明       |
| ----------------------- | -------------------------- | -------- |
| `new`                   | `() -> Self`               | 创建新的事件总线 |
| `subscribe`             | `(F) -> SubscriptionId`    | 订阅事件     |
| `subscribe_with_filter` | `(F, P) -> SubscriptionId` | 带过滤的订阅   |
| `subscribe_once`        | `(F) -> SubscriptionId`    | 一次性订阅    |
| `unsubscribe`           | `(SubscriptionId) -> bool` | 取消订阅     |
| `publish`               | `(T) -> ()`                | 发布事件     |
| `stats`                 | `() -> EventBusStats`      | 获取统计信息   |
| `subscriber_count`      | `() -> usize`              | 获取活跃订阅数  |
| `clear`                 | `() -> ()`                 | 清除所有订阅   |

### EventHub 领域 API

| 事件类型        | 订阅方法                                    | 发布方法                          |
| ----------- | --------------------------------------- | ----------------------------- |
| 会话更新        | `subscribe_session_updates`             | `publish_session_update`      |
| 特定会话更新      | `subscribe_session_updates_for_session` | -                             |
| 特定 Agent 更新 | `subscribe_session_updates_for_agent`   | -                             |
| 权限请求        | `subscribe_permission_requests`         | `publish_permission_request`  |
| 工作空间更新      | `subscribe_workspace_updates`           | `publish_workspace_update`    |
| 会话状态更新      | `subscribe_workspace_session_status`    | -                             |
| 任务事件        | `subscribe_workspace_task_events`       | -                             |
| Agent 配置    | `subscribe_agent_config_updates`        | `publish_agent_config_update` |
| 代码选择        | `subscribe_code_selections`             | `publish_code_selection`      |

### 批处理 API

| 类型              | 方法                  | 说明           |
| --------------- | ------------------- | ------------ |
| `BatchedEvents` | `new(size, window)` | 创建批处理器       |
| <br />          | `push(event)`       | 添加事件，可能触发刷新  |
| <br />          | `flush()`           | 手动刷新         |
| `Debouncer`     | `new(quiet_period)` | 创建防抖器        |
| <br />          | `push(event)`       | 添加事件，可能发射上一个 |
| <br />          | `flush()`           | 手动发射待处理事件    |

