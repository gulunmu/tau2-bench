# τ²-Bench 系统架构文档

本文档提供 τ²-Bench 的高层次系统架构概述和关键流程图。

## 目录

- [系统概述](#系统概述)
- [核心架构](#核心架构)
- [组件详解](#组件详解)
- [执行流程](#执行流程)
- [数据模型](#数据模型)
- [通信协议](#通信协议)

---

## 系统概述

τ²-Bench 是一个**双控制环境**下的对话智能体评估框架。其核心设计理念是：

- **三角色交互**：Agent（智能体）、User（用户模拟器）、Environment（环境）
- **中央协调器**：Orchestrator 协调所有角色间的通信
- **状态可恢复**：支持从任意对话历史点恢复执行
- **多模式支持**：标准对话模式、Solo 模式、Ground Truth 模式

### 设计目标

1. **真实性**：模拟真实的客户服务场景
2. **可评估性**：标准化的评估指标和任务集
3. **可扩展性**：易于添加新领域和新工具
4. **可重现性**：完整的轨迹记录和状态追踪

---

## 核心架构

### 整体架构图

```mermaid
graph TB
    subgraph "τ²-Bench System"
        O[Orchestrator<br/>中央协调器]

        subgraph "Role Layer"
            A[Agent<br/>智能体]
            U[User Simulator<br/>用户模拟器]
        end

        subgraph "Environment Layer"
            E[Environment<br/>环境]
            DB[(Database<br/>状态存储)]
            AT[Agent Tools<br/>智能体工具集]
            UT[User Tools<br/>用户工具集]
        end

        subgraph "External Services"
            LLM[LLM API<br/>语言模型服务]
        end

        subgraph "Data Layer"
            T[Tasks<br/>任务定义]
            P[Policy<br/>领域策略]
            S[Simulations<br/>执行结果]
        end
    end

    O -->|控制| A
    O -->|控制| U
    O -->|控制| E

    A <-->|对话| U
    A -->|工具调用| E
    U -->|工具调用| E

    E --> AT
    E --> UT
    E --> DB

    A -->|LLM 调用| LLM
    U -->|LLM 调用| LLM

    T -->|加载| O
    P -->|配置| A
    P -->|配置| U
    P -->|配置| E
    O -->|保存| S

    style O fill:#ff9999
    style A fill:#99ccff
    style U fill:#99ff99
    style E fill:#ffcc99
    style LLM fill:#cc99ff
```

### 三角色通信模式

```mermaid
graph LR
    subgraph "Communication Pattern"
        A[Agent]
        U[User]
        E[Environment]

        A -->|文本消息| U
        U -->|文本消息| A
        A -->|工具调用| E
        U -->|工具调用| E
        E -->|工具结果| A
        E -->|工具结果| U
    end

    style A fill:#99ccff
    style U fill:#99ff99
    style E fill:#ffcc99
```

**通信规则**：

| From Role | To Role | Message Type | Action |
|-----------|---------|--------------|--------|
| AGENT/ENV | USER | Text | User 生成响应 |
| USER/ENV | AGENT | Text | Agent 生成响应 |
| AGENT | ENV | Tool Call | Environment 执行工具 |
| USER | ENV | Tool Call | Environment 执行工具 |
| ENV | AGENT/USER | Tool Result | 返回工具执行结果 |

---

## 组件详解

### 1. Orchestrator（协调器）

**职责**：
- 消息路由和角色转换
- 状态管理（Agent State、User State、Trajectory）
- 执行控制（初始化、步进、终止）
- 协议验证和错误处理

**核心接口**：

```mermaid
classDiagram
    class Orchestrator {
        +domain: str
        +agent: BaseAgent
        +user: BaseUser
        +environment: Environment
        +task: Task
        +max_steps: int
        +max_errors: int

        +initialize() void
        +step() bool
        +run() SimulationRun
        -check_communication_error() void
    }

    class BaseAgent {
        <<interface>>
        +generate_next_message(message, state) tuple
        +get_init_state(message_history) AgentState
        +stop() void
    }

    class BaseUser {
        <<interface>>
        +generate_next_message(message, state) tuple
        +get_init_state(message_history) UserState
        +is_stop(message) bool
    }

    class Environment {
        +tools: ToolKitBase
        +user_tools: ToolKitBase
        +db: Database

        +get_response(tool_call) ToolMessage
        +set_state(data, actions, history) void
        +make_tool_call(name, requestor, kwargs) str
    }

    Orchestrator --> BaseAgent
    Orchestrator --> BaseUser
    Orchestrator --> Environment
```

### 2. Agent（智能体）

**三种实现模式**：

```mermaid
graph TD
    BA[BaseAgent<br/>基类接口]

    LA[LocalAgent<br/>本地实现抽象类]

    BA --> LA

    LA --> LLM[LLMAgent<br/>标准对话 Agent]
    LA --> Solo[LLMSoloAgent<br/>无用户交互 Agent]
    LA --> GT[LLMGTAgent<br/>Ground Truth Agent]

    LLM -->|使用场景| LLM_Use[与 User 协作完成任务]
    Solo -->|使用场景| Solo_Use[独立使用工具完成任务]
    GT -->|使用场景| GT_Use[执行预定义动作序列]

    style BA fill:#e1f5ff
    style LA fill:#b3e5fc
    style LLM fill:#4fc3f7
    style Solo fill:#4fc3f7
    style GT fill:#4fc3f7
```

**LLMAgent 系统提示构成**：

```mermaid
graph LR
    subgraph "Agent System Prompt"
        P1[Role Definition<br/>角色定义]
        P2[Domain Policy<br/>领域策略]
        P3[Tool Definitions<br/>工具说明]
        P4[Instructions<br/>执行指令]
    end

    P1 --> P2 --> P3 --> P4

    P4 --> LLM[LLM<br/>生成响应]
```

### 3. User Simulator（用户模拟器）

**架构**：

```mermaid
classDiagram
    class BaseUser {
        <<interface>>
        +generate_next_message()
        +get_init_state()
        +is_stop()
    }

    class UserSimulator {
        +tools: List~Tool~
        +instructions: UserInstructions
        +llm: str

        +generate_next_message()
        +get_init_state()
        +is_stop()
        -build_system_prompt()
    }

    class DummyUser {
        +generate_next_message()
        +get_init_state()
    }

    class UserInstructions {
        +scenario: str
        +goal: str
        +constraints: List~str~
    }

    BaseUser <|-- UserSimulator
    BaseUser <|-- DummyUser
    UserSimulator --> UserInstructions
```

**停止信号**：
- `###STOP###`: 用户满意，任务完成
- `###TRANSFER###`: 用户请求转接人工
- `###OUT-OF-SCOPE###`: 请求超出范围

### 4. Environment（环境）

**工具系统架构**：

```mermaid
graph TB
    subgraph "Environment"
        E[Environment<br/>环境管理器]

        subgraph "Tool System"
            AT[Agent ToolKit<br/>智能体工具集]
            UT[User ToolKit<br/>用户工具集]
        end

        subgraph "Database"
            DB[Domain Database<br/>领域数据库]
        end
    end

    E --> AT
    E --> UT
    AT --> DB
    UT --> DB

    subgraph "Tool Types"
        READ[READ<br/>读操作]
        WRITE[WRITE<br/>写操作]
        THINK[THINK<br/>推理操作]
        GENERIC[GENERIC<br/>通用操作]
    end

    AT -.包含.-> READ
    AT -.包含.-> WRITE
    AT -.包含.-> THINK
    AT -.包含.-> GENERIC

    style E fill:#ffcc99
    style AT fill:#ffe0b2
    style UT fill:#ffe0b2
    style DB fill:#fff3e0
```

**工具装饰器示例**：

```python
class DomainTools(ToolKitBase):
    db: DomainDB

    @is_tool(ToolType.READ)
    def get_user(self, user_id: str) -> User:
        """获取用户信息"""
        return self.db.users[user_id]

    @is_tool(ToolType.WRITE)
    def create_order(self, user_id: str, items: List[str]) -> Order:
        """创建订单"""
        order = Order(user_id=user_id, items=items)
        self.db.orders[order.id] = order
        return order
```

---

## 执行流程

### 完整执行流程图

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant A as Agent
    participant U as User Simulator
    participant E as Environment
    participant DB as Database

    Note over O: 1. 初始化阶段
    O->>E: set_state(init_data, init_actions, history)
    E->>DB: 加载初始数据
    E->>E: 执行初始化动作
    E-->>O: 初始化完成

    O->>A: get_init_state(message_history)
    A-->>O: agent_state

    O->>U: get_init_state(message_history)
    U-->>O: user_state

    Note over O: 2. 对话循环
    loop 直到达到终止条件
        alt Agent/Env → User
            rect rgb(200, 230, 200)
                O->>U: generate_next_message(msg, user_state)
                U->>U: LLM 生成响应
                U-->>O: (user_msg, new_user_state)
                O->>O: 检查停止信号
            end
        else User/Env → Agent
            rect rgb(200, 220, 255)
                O->>A: generate_next_message(msg, agent_state)
                A->>A: LLM 生成响应
                A-->>O: (agent_msg, new_agent_state)
            end
        else Agent/User → Environment
            rect rgb(255, 230, 200)
                loop 每个工具调用
                    O->>E: get_response(tool_call)
                    E->>DB: 执行工具
                    E-->>O: tool_message
                end
            end
        end

        O->>O: 检查 max_steps
        O->>O: 检查 max_errors
        O->>O: 验证通信协议
    end

    Note over O: 3. 清理阶段
    O->>A: stop()
    O->>U: stop()
    O->>O: 生成 SimulationRun
```

### 状态转换图

```mermaid
stateDiagram-v2
    [*] --> Initialize: 加载 Task

    Initialize --> AgentTurn: 初始化完成

    AgentTurn --> UserTurn: Agent 发送文本
    AgentTurn --> ToolExecution: Agent 调用工具

    UserTurn --> AgentTurn: User 发送文本
    UserTurn --> ToolExecution: User 调用工具
    UserTurn --> Terminated: User 发送停止信号

    ToolExecution --> AgentTurn: 返回结果给 Agent
    ToolExecution --> UserTurn: 返回结果给 User
    ToolExecution --> MaxErrors: 错误次数过多

    AgentTurn --> MaxSteps: 达到最大步数
    UserTurn --> MaxSteps: 达到最大步数

    Terminated --> [*]: 生成 SimulationRun
    MaxSteps --> [*]: 生成 SimulationRun
    MaxErrors --> [*]: 生成 SimulationRun

    note right of Initialize
        从 Task 加载：
        - 初始化数据
        - 初始化动作
        - 消息历史
    end note

    note right of ToolExecution
        Environment 执行工具：
        - 验证工具调用
        - 更新数据库
        - 返回结果
    end note
```

### 初始化详细流程

```mermaid
flowchart TD
    Start([开始初始化])

    LoadTask[加载 Task 定义]

    CheckHistory{有消息<br/>历史？}

    SetEnv[Environment.set_state<br/>加载数据和执行动作]

    ReplayTools[重放历史中的<br/>工具调用]

    ValidateReplay{验证重放<br/>结果一致？}

    RestoreState[从历史恢复<br/>Agent/User 状态]

    CreateState[创建新的<br/>Agent/User 状态]

    ParseLast[解析最后一条消息<br/>确定当前角色]

    SetInitial[设置初始<br/>from_role 和 to_role]

    CreateInitMsg[创建初始消息]

    Ready([初始化完成])

    Error([初始化失败])

    Start --> LoadTask
    LoadTask --> SetEnv
    SetEnv --> CheckHistory

    CheckHistory -->|是| ReplayTools
    CheckHistory -->|否| CreateState

    ReplayTools --> ValidateReplay
    ValidateReplay -->|通过| RestoreState
    ValidateReplay -->|失败| Error

    RestoreState --> ParseLast
    ParseLast --> Ready

    CreateState --> SetInitial
    SetInitial --> CreateInitMsg
    CreateInitMsg --> Ready

    style Start fill:#90caf9
    style Ready fill:#81c784
    style Error fill:#e57373
```

### Solo 模式特殊流程

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant SA as Solo Agent
    participant DU as Dummy User
    participant E as Environment

    Note over O: Solo 模式：Agent 独立完成任务

    O->>E: set_state(ticket 中的所有信息)
    Note over E: 环境包含完整的任务描述

    O->>SA: get_init_state()
    Note over SA: 系统提示包含 ticket
    SA-->>O: agent_state

    O->>DU: get_init_state()
    DU-->>O: empty_state
    Note over DU: Dummy User 不参与

    loop 直到 Agent 发送停止信号
        O->>SA: generate_next_message()
        SA->>SA: 只能生成工具调用<br/>不能生成文本
        SA-->>O: tool_calls

        O->>E: get_response(tool_calls)
        E-->>O: tool_results

        alt Agent 调用 done() 工具
            Note over O: 检测到 STOP_FUNCTION_NAME
            O->>O: 设置 done=True
        else Agent 返回 ###STOP###
            Note over O: 检测到 STOP_TOKEN
            O->>O: 设置 done=True
        end
    end

    O->>SA: stop()
    O->>O: 生成 SimulationRun
```

---

## 数据模型

### 消息类型层次结构

```mermaid
classDiagram
    class Message {
        <<abstract>>
        +id: str
        +timestamp: datetime
        +content: Optional~str~
        +role: str
    }

    class UserMessage {
        +role: "user"
        +tool_calls: Optional~List~ToolCall~~
    }

    class AssistantMessage {
        +role: "assistant"
        +tool_calls: Optional~List~ToolCall~~
    }

    class ToolMessage {
        +role: "tool"
        +tool_call_id: str
        +name: str
        +requestor: str
        +error: Optional~str~
    }

    class MultiToolMessage {
        +role: "tool"
        +tools: List~ToolMessage~
    }

    class SystemMessage {
        +role: "system"
    }

    class ToolCall {
        +id: str
        +type: "function"
        +function: FunctionCall
    }

    class FunctionCall {
        +name: str
        +arguments: str
    }

    Message <|-- UserMessage
    Message <|-- AssistantMessage
    Message <|-- ToolMessage
    Message <|-- MultiToolMessage
    Message <|-- SystemMessage

    UserMessage --> ToolCall
    AssistantMessage --> ToolCall
    ToolCall --> FunctionCall
    MultiToolMessage --> ToolMessage
```

### Task 和 Simulation 数据模型

```mermaid
classDiagram
    class Task {
        +id: str
        +initial_state: Optional~InitialState~
        +evaluation_criteria: Optional~EvaluationCriteria~
        +ticket: Optional~str~
    }

    class InitialState {
        +initialization_data: Optional~InitializationData~
        +initialization_actions: Optional~List~EnvFunctionCall~~
        +message_history: Optional~List~Message~~
    }

    class InitializationData {
        +agent_data: Optional~dict~
        +user_data: Optional~dict~
    }

    class EvaluationCriteria {
        +eval_type: str
        +conditions: List~Condition~
    }

    class SimulationRun {
        +id: str
        +task_id: str
        +messages: List~Message~
        +termination_reason: TerminationReason
        +duration: float
        +agent_cost: float
        +user_cost: float
        +reward_info: Optional~RewardInfo~
    }

    class TerminationReason {
        <<enumeration>>
        AGENT_STOP
        USER_STOP
        MAX_STEPS
        TOO_MANY_ERRORS
        AGENT_ERROR
        USER_ERROR
    }

    class RewardInfo {
        +reward: float
        +success: bool
        +details: dict
    }

    Task --> InitialState
    Task --> EvaluationCriteria
    InitialState --> InitializationData
    SimulationRun --> TerminationReason
    SimulationRun --> RewardInfo
```

### 领域配置结构

```mermaid
graph TB
    subgraph "Domain Configuration"
        Domain[Domain]

        Policy[Policy<br/>策略文档]
        Tasks[Tasks<br/>任务集]
        Tools[Tools<br/>工具定义]
        DB[Database Schema<br/>数据库模式]

        Domain --> Policy
        Domain --> Tasks
        Domain --> Tools
        Domain --> DB

        subgraph "Task Structure"
            T1[Training Split]
            T2[Test Split]
            T3[Base Split<br/>完整任务集]
        end

        Tasks --> T1
        Tasks --> T2
        Tasks --> T3

        subgraph "Tool Categories"
            AT[Agent Tools<br/>智能体工具]
            UT[User Tools<br/>用户工具]
        end

        Tools --> AT
        Tools --> UT
    end

    style Domain fill:#ff9999
    style Policy fill:#ffcc99
    style Tasks fill:#ffff99
    style Tools fill:#99ff99
    style DB fill:#99ccff
```

---

## 通信协议

### 消息验证规则

```mermaid
flowchart TD
    Start([收到消息])

    CheckEmpty{消息为空？}

    CheckBoth{同时有文本<br/>和工具调用？}

    CheckRole{from_role<br/>是什么？}

    SoloCheck{Solo 模式<br/>且 to_role=USER？}

    CheckNoText{只有工具调用<br/>无文本？}

    Valid([✓ 消息有效])
    Invalid([✗ 协议错误])

    Start --> CheckEmpty

    CheckEmpty -->|是| Invalid
    CheckEmpty -->|否| CheckBoth

    CheckBoth -->|是| Invalid
    CheckBoth -->|否| CheckRole

    CheckRole -->|AGENT| SoloCheck
    CheckRole -->|USER| Valid
    CheckRole -->|ENV| Valid

    SoloCheck -->|是| CheckNoText
    SoloCheck -->|否| Valid

    CheckNoText -->|是| Valid
    CheckNoText -->|否| Invalid

    style Valid fill:#81c784
    style Invalid fill:#e57373
```

### 消息流向规则表

| 场景 | From Role | To Role | 消息类型 | 约束条件 |
|------|-----------|---------|----------|----------|
| Agent 对话 | AGENT | USER | AssistantMessage | 文本或工具调用（互斥） |
| User 响应 | USER | AGENT | UserMessage | 文本或工具调用（互斥） |
| Agent 工具 | AGENT | ENV | AssistantMessage | 只能有工具调用 |
| User 工具 | USER | ENV | UserMessage | 只能有工具调用 |
| 工具结果 | ENV | AGENT | ToolMessage/MultiToolMessage | 工具执行结果 |
| 工具结果 | ENV | USER | ToolMessage/MultiToolMessage | 工具执行结果 |
| Solo Agent | AGENT | USER | AssistantMessage | **禁止**（除非停止信号） |
| Solo 工具 | AGENT | ENV | AssistantMessage | 只能工具调用，不能文本 |

### 错误处理流程

```mermaid
flowchart TD
    ToolCall[工具调用]

    Execute[执行工具]

    CheckError{执行成功？}

    Success[返回结果<br/>error=None]

    Failure[捕获异常<br/>error=traceback]

    CountError[错误计数 +1]

    CheckMax{错误次数<br/>> max_errors?}

    Continue([继续执行])

    Terminate([终止：TOO_MANY_ERRORS])

    ToolCall --> Execute
    Execute --> CheckError

    CheckError -->|成功| Success
    CheckError -->|失败| Failure

    Success --> Continue

    Failure --> CountError
    CountError --> CheckMax

    CheckMax -->|否| Continue
    CheckMax -->|是| Terminate

    style Success fill:#81c784
    style Failure fill:#ffb74d
    style Terminate fill:#e57373
```

---

## 扩展点

### 如何添加新领域

```mermaid
flowchart LR
    subgraph "添加新领域步骤"
        direction TB

        S1[1. 定义领域策略<br/>policy.md]
        S2[2. 实现数据库<br/>DomainDB class]
        S3[3. 实现工具集<br/>DomainTools class]
        S4[4. 定义任务<br/>tasks.jsonl]
        S5[5. 注册领域<br/>domain_registry.py]
        S6[6. 编写测试<br/>test_domain.py]

        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end

    subgraph "可选扩展"
        O1[用户工具集<br/>UserTools class]
        O2[自定义评估器<br/>Evaluator class]
        O3[Solo 模式策略<br/>policy_solo.md]
    end

    S3 -.-> O1
    S4 -.-> O2
    S1 -.-> O3

    style S1 fill:#e3f2fd
    style S2 fill:#e3f2fd
    style S3 fill:#e3f2fd
    style S4 fill:#e3f2fd
    style S5 fill:#e3f2fd
    style S6 fill:#e3f2fd
```

### 如何实现自定义 Agent

```mermaid
flowchart TD
    Base[继承 BaseAgent]

    Impl1[实现 generate_next_message<br/>生成策略]

    Impl2[实现 get_init_state<br/>状态初始化]

    Impl3[实现 stop<br/>资源清理]

    Optional{需要特殊<br/>功能？}

    Custom1[覆盖 LocalAgent 方法<br/>自定义行为]

    Custom2[添加自定义状态<br/>AgentState 子类]

    Register[注册到 agent_registry]

    Test[编写测试]

    Done([完成])

    Base --> Impl1
    Impl1 --> Impl2
    Impl2 --> Impl3
    Impl3 --> Optional

    Optional -->|是| Custom1
    Optional -->|否| Register

    Custom1 --> Custom2
    Custom2 --> Register

    Register --> Test
    Test --> Done

    style Base fill:#bbdefb
    style Done fill:#81c784
```

---

## 性能和优化

### 并发执行架构

```mermaid
graph TB
    subgraph "Batch Runner"
        BR[BatchRunner<br/>批处理管理器]

        subgraph "Worker Pool"
            W1[Worker 1]
            W2[Worker 2]
            W3[Worker N]
        end

        BR --> W1
        BR --> W2
        BR --> W3
    end

    subgraph "Tasks"
        T1[Task 1]
        T2[Task 2]
        T3[Task N]
    end

    T1 --> W1
    T2 --> W2
    T3 --> W3

    subgraph "Results"
        R1[SimulationRun 1]
        R2[SimulationRun 2]
        R3[SimulationRun N]
    end

    W1 --> R1
    W2 --> R2
    W3 --> R3

    style BR fill:#ff9999
    style W1 fill:#99ccff
    style W2 fill:#99ccff
    style W3 fill:#99ccff
```

### 缓存策略

```mermaid
flowchart TD
    LLMCall[LLM API 调用请求]

    CacheEnabled{启用缓存？}

    CheckCache[查询 Redis 缓存]

    CacheHit{缓存命中？}

    GetCached[返回缓存结果]

    CallAPI[调用 LLM API]

    SaveCache[保存到缓存]

    Return([返回结果])

    LLMCall --> CacheEnabled

    CacheEnabled -->|是| CheckCache
    CacheEnabled -->|否| CallAPI

    CheckCache --> CacheHit

    CacheHit -->|是| GetCached
    CacheHit -->|否| CallAPI

    GetCached --> Return

    CallAPI --> SaveCache
    SaveCache --> Return

    style GetCached fill:#81c784
    style CallAPI fill:#ffb74d
```

---

## 总结

τ²-Bench 采用清晰的分层架构和模块化设计，实现了：

1. **灵活的角色系统**：支持多种 Agent 和 User 模式
2. **强大的工具抽象**：简洁的装饰器式工具定义
3. **完整的状态管理**：可恢复、可重放的执行轨迹
4. **标准化评估**：统一的任务格式和评估标准
5. **高度可扩展**：易于添加新领域、新工具、新 Agent

这种架构设计使得 τ²-Bench 成为一个强大且灵活的对话智能体评估平台。
