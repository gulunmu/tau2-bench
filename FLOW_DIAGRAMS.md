# τ²-Bench 详细流程图

本文档提供 τ²-Bench 各种场景下的详细执行流程图。

## 目录

- [标准对话模式流程](#标准对话模式流程)
- [工具调用详细流程](#工具调用详细流程)
- [状态恢复流程](#状态恢复流程)
- [评估流程](#评估流程)
- [不同模式对比](#不同模式对比)

---

## 标准对话模式流程

### 完整对话示例

以下是一个典型的 Agent-User 对话场景，用户想要创建一个任务。

```mermaid
sequenceDiagram
    autonumber

    participant O as Orchestrator
    participant A as Agent
    participant U as User
    participant E as Environment
    participant DB as Database

    Note over O,DB: 场景：用户请求创建任务

    rect rgb(240, 248, 255)
        Note over O: 初始化阶段
        O->>E: set_state(init_data, init_actions)
        E->>DB: 加载用户数据
        O->>A: get_init_state()
        A-->>O: agent_state
        O->>U: get_init_state()
        U-->>O: user_state
    end

    rect rgb(255, 250, 240)
        Note over O: 第 1 轮：Agent 问候
        Note over O: from=AGENT, to=USER
        O->>A: generate_next_message(None, agent_state)
        A->>A: LLM: 生成问候语
        A-->>O: "您好！有什么可以帮您？"
        O->>O: 更新轨迹<br/>from=AGENT, to=USER
    end

    rect rgb(240, 255, 240)
        Note over O: 第 2 轮：User 提出请求
        Note over O: from=USER, to=AGENT
        O->>U: generate_next_message("您好！...", user_state)
        U->>U: LLM: 根据 scenario 生成请求
        U-->>O: "我想创建一个任务"
        O->>O: 更新轨迹<br/>from=USER, to=AGENT
    end

    rect rgb(255, 240, 245)
        Note over O: 第 3 轮：Agent 询问详情
        Note over O: from=AGENT, to=USER
        O->>A: generate_next_message("我想创建...", agent_state)
        A->>A: LLM: 需要收集信息
        A-->>O: "好的！请告诉我任务的标题和描述"
        O->>O: 更新轨迹
    end

    rect rgb(240, 255, 240)
        Note over O: 第 4 轮：User 提供信息
        Note over O: from=USER, to=AGENT
        O->>U: generate_next_message("好的！...", user_state)
        U->>U: LLM: 提供任务信息
        U-->>O: "标题是'完成报告'，描述是'..."
        O->>O: 更新轨迹
    end

    rect rgb(255, 245, 230)
        Note over O: 第 5 轮：Agent 调用工具
        Note over O: from=AGENT, to=ENV
        O->>A: generate_next_message("标题是...", agent_state)
        A->>A: LLM: 决定调用 create_task
        A-->>O: ToolCall(create_task, user_id="123", title="完成报告", ...)

        O->>E: get_response(ToolCall)
        E->>DB: 执行 create_task
        DB->>DB: 创建任务记录
        DB-->>E: Task(id="456", ...)
        E-->>O: ToolMessage(content='{"id": "456", "status": "created"}')
        O->>O: 更新轨迹<br/>from=ENV, to=AGENT
    end

    rect rgb(255, 250, 240)
        Note over O: 第 6 轮：Agent 确认结果
        Note over O: from=AGENT, to=USER
        O->>A: generate_next_message(ToolMessage, agent_state)
        A->>A: LLM: 确认任务已创建
        A-->>O: "任务已成功创建！任务 ID 是 456"
        O->>O: 更新轨迹
    end

    rect rgb(240, 255, 240)
        Note over O: 第 7 轮：User 满意并结束
        Note over O: from=USER, to=AGENT
        O->>U: generate_next_message("任务已成功...", user_state)
        U->>U: LLM: 任务完成，发送停止信号
        U-->>O: "谢谢！###STOP###"
        O->>O: 检测到停止信号<br/>done=True
    end

    rect rgb(245, 245, 245)
        Note over O: 清理阶段
        O->>A: stop()
        O->>U: stop()
        O->>O: 生成 SimulationRun<br/>termination_reason=USER_STOP
    end
```

### 消息路由决策树

```mermaid
flowchart TD
    Start([接收上一条消息])

    CheckType{消息类型？}

    CheckRole{from_role？}

    ToUser[to_role = USER<br/>User 生成响应]

    ToAgent[to_role = AGENT<br/>Agent 生成响应]

    HasToolCall{包含<br/>tool_call？}

    ToEnv[to_role = ENV<br/>执行工具]

    ReturnToAgent[from_role = ENV<br/>to_role = AGENT]

    ReturnToUser[from_role = ENV<br/>to_role = USER]

    UpdateTraj[更新轨迹]

    CheckDone{检查终止<br/>条件？}

    Continue([继续下一步])

    Done([结束])

    Start --> CheckType

    CheckType -->|UserMessage| HasToolCall
    CheckType -->|AssistantMessage| HasToolCall
    CheckType -->|ToolMessage| CheckRole

    HasToolCall -->|有| ToEnv
    HasToolCall -->|无| CheckRole

    CheckRole -->|AGENT/ENV| ToUser
    CheckRole -->|USER/ENV| ToAgent
    CheckRole -->|ENV→AGENT| ReturnToAgent
    CheckRole -->|ENV→USER| ReturnToUser

    ToUser --> UpdateTraj
    ToAgent --> UpdateTraj
    ToEnv --> ReturnToAgent
    ToEnv --> ReturnToUser

    ReturnToAgent --> UpdateTraj
    ReturnToUser --> UpdateTraj

    UpdateTraj --> CheckDone

    CheckDone -->|未完成| Continue
    CheckDone -->|完成| Done

    style Start fill:#90caf9
    style Done fill:#81c784
    style ToEnv fill:#ffb74d
```

---

## 工具调用详细流程

### Agent 工具调用流程

```mermaid
sequenceDiagram
    participant A as Agent
    participant O as Orchestrator
    participant E as Environment
    participant TK as ToolKit
    participant DB as Database

    Note over A,DB: Agent 工具调用完整流程

    A->>A: LLM 生成响应
    A->>A: 决定调用工具

    A->>O: AssistantMessage<br/>tool_calls=[ToolCall(...)]

    Note over O: from=AGENT, to=ENV

    loop 每个 tool_call
        O->>E: get_response(tool_call)

        E->>E: 验证工具名称
        E->>E: 解析参数（JSON）

        alt 工具调用有效
            E->>TK: use_tool(tool_name, **kwargs)

            alt 工具执行成功
                TK->>DB: 读取/写入数据
                DB-->>TK: 返回结果
                TK-->>E: 返回值

                E->>E: 序列化为 JSON
                E-->>O: ToolMessage<br/>content=JSON<br/>error=None
            else 工具执行异常
                TK--xTK: 捕获异常
                TK-->>E: raise Exception

                E->>E: 捕获异常
                E->>E: 提取 traceback
                E-->>O: ToolMessage<br/>content="error"<br/>error=traceback

                O->>O: error_count += 1
            end
        else 工具调用无效
            E-->>O: ToolMessage<br/>content="Tool not found"<br/>error="Invalid tool"

            O->>O: error_count += 1
        end
    end

    O->>O: 打包为 MultiToolMessage<br/>from=ENV, to=AGENT

    O-->>A: MultiToolMessage<br/>tools=[ToolMessage, ...]

    A->>A: 解析工具结果
    A->>A: 决定下一步行为
```

### 工具类型和权限检查

```mermaid
flowchart TD
    ToolCall[收到工具调用]

    ParseArgs[解析 JSON 参数]

    ParseError{解析成功？}

    CheckRequestor{requestor<br/>是谁？}

    CheckAgent[检查 Agent 工具集]

    CheckUser[检查 User 工具集]

    SoloMode{Solo 模式？}

    CheckBoth[检查两个工具集]

    FindTool{找到工具？}

    ExecuteTool[执行工具函数]

    ToolError[返回错误消息<br/>error="Tool not found"]

    ArgError[返回错误消息<br/>error="Invalid arguments"]

    Success[返回工具结果]

    ToolCall --> ParseArgs
    ParseArgs --> ParseError

    ParseError -->|成功| CheckRequestor
    ParseError -->|失败| ArgError

    CheckRequestor -->|assistant| CheckAgent
    CheckRequestor -->|user| CheckUser

    CheckAgent --> SoloMode

    SoloMode -->|是| CheckBoth
    SoloMode -->|否| FindTool

    CheckUser --> FindTool
    CheckBoth --> FindTool

    FindTool -->|找到| ExecuteTool
    FindTool -->|未找到| ToolError

    ExecuteTool --> Success

    style Success fill:#81c784
    style ToolError fill:#e57373
    style ArgError fill:#e57373
```

### 多工具调用并行处理

```mermaid
graph TB
    subgraph "Agent 生成多个工具调用"
        TC1[ToolCall 1:<br/>get_user]
        TC2[ToolCall 2:<br/>get_orders]
        TC3[ToolCall 3:<br/>calculate_total]
    end

    subgraph "Environment 串行执行"
        direction TB
        E1[执行 get_user]
        E2[执行 get_orders]
        E3[执行 calculate_total]

        E1 --> E2 --> E3
    end

    TC1 --> E1
    TC2 --> E2
    TC3 --> E3

    subgraph "返回聚合结果"
        MTM[MultiToolMessage]

        TM1[ToolMessage 1:<br/>User 信息]
        TM2[ToolMessage 2:<br/>订单列表]
        TM3[ToolMessage 3:<br/>总金额]

        MTM --> TM1
        MTM --> TM2
        MTM --> TM3
    end

    E1 -.-> TM1
    E2 -.-> TM2
    E3 -.-> TM3

    MTM --> Agent[返回给 Agent]

    style TC1 fill:#e3f2fd
    style TC2 fill:#e3f2fd
    style TC3 fill:#e3f2fd
    style Agent fill:#99ccff
```

---

## 状态恢复流程

### 从中断点恢复执行

当系统因错误或手动停止而中断时，可以从保存的轨迹恢复执行。

```mermaid
flowchart TD
    Start([加载 SimulationRun])

    ExtractHistory[提取 message_history]

    LoadTask[加载原始 Task]

    ReplayInit[重放初始化]

    subgraph "环境状态重建"
        ReplayTools[重放工具调用]
        ValidateResults[验证结果一致性]
    end

    ExtractHistory --> ReplayTools
    ReplayTools --> ValidateResults

    ValidateError{验证通过？}

    ValidateResults --> ValidateError

    ValidateError -->|失败| Error([状态不一致错误])

    ValidateError -->|成功| ParseLast[解析最后一条消息]

    ParseLast --> DetermineRole[确定当前 from/to role]

    RestoreAgent[恢复 Agent 状态]

    RestoreUser[恢复 User 状态]

    DetermineRole --> RestoreAgent
    DetermineRole --> RestoreUser

    LoadTask --> ReplayInit
    ReplayInit --> ExtractHistory

    RestoreAgent --> Ready
    RestoreUser --> Ready

    Ready([恢复完成，继续执行])

    style Start fill:#90caf9
    style Ready fill:#81c784
    style Error fill:#e57373
```

### 状态一致性验证

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant E as Environment
    participant DB as Database

    Note over O,DB: 状态恢复验证流程

    O->>E: set_state(init_data, init_actions, message_history)

    E->>DB: 加载初始化数据
    DB-->>E: 数据加载完成

    loop 每个初始化动作
        E->>DB: 执行动作
    end

    Note over E: 开始重放工具调用

    loop 历史中的每个工具调用
        E->>E: 提取 ToolCall

        E->>DB: 执行工具
        DB-->>E: 当前结果

        E->>E: 对比历史中的 ToolMessage

        alt 结果一致
            E->>E: 继续下一个
        else 结果不一致
            E-->>O: raise ValueError("状态不一致")
            Note over O: 无法恢复，抛出错误
        end
    end

    E-->>O: 状态恢复成功

    Note over O: Agent/User 从历史恢复状态
```

---

## 评估流程

### 任务评估完整流程

```mermaid
flowchart TD
    Start([运行完成])

    GetRun[获取 SimulationRun]

    LoadCriteria[加载评估标准<br/>EvaluationCriteria]

    CheckType{评估类型？}

    FunctionBased[Function-based<br/>调用评估函数]

    ConditionBased[Condition-based<br/>检查条件]

    CustomEval[Custom<br/>自定义评估器]

    CheckType -->|function| FunctionBased
    CheckType -->|conditions| ConditionBased
    CheckType -->|custom| CustomEval

    subgraph "条件评估"
        ExtractState[提取最终状态]
        CheckConds[检查每个条件]
        AllPass{所有条件<br/>通过？}
    end

    ConditionBased --> ExtractState
    ExtractState --> CheckConds
    CheckConds --> AllPass

    AllPass -->|是| Success
    AllPass -->|否| Failure

    subgraph "函数评估"
        CallFunc[调用评估函数]
        ParseResult[解析返回值]
    end

    FunctionBased --> CallFunc
    CallFunc --> ParseResult
    ParseResult --> CheckResult{返回值？}

    CheckResult -->|True| Success
    CheckResult -->|False| Failure

    CustomEval --> Success

    Success[生成 RewardInfo<br/>success=True, reward=1.0]

    Failure[生成 RewardInfo<br/>success=False, reward=0.0]

    Start --> GetRun
    GetRun --> LoadCriteria
    LoadCriteria --> CheckType

    Success --> SaveResult
    Failure --> SaveResult

    SaveResult[保存到 SimulationRun]

    Return([返回评估结果])

    SaveResult --> Return

    style Start fill:#90caf9
    style Success fill:#81c784
    style Failure fill:#e57373
    style Return fill:#90caf9
```

### Pass@k 成功率计算

```mermaid
flowchart LR
    subgraph "任务 1"
        T1_1[Trial 1: ✓]
        T1_2[Trial 2: ✗]
        T1_3[Trial 3: ✓]
        T1_4[Trial 4: ✗]

        T1_Result[Pass@1: 1/4=25%<br/>Pass@2: 1/2=50%<br/>Pass@3: 1/1=100%]
    end

    subgraph "任务 2"
        T2_1[Trial 1: ✗]
        T2_2[Trial 2: ✗]
        T2_3[Trial 3: ✗]
        T2_4[Trial 4: ✓]

        T2_Result[Pass@1: 0/4=0%<br/>Pass@2: 0/2=0%<br/>Pass@3: 0/1=0%]
    end

    subgraph "任务 3"
        T3_1[Trial 1: ✓]
        T3_2[Trial 2: ✓]
        T3_3[Trial 3: ✓]
        T3_4[Trial 4: ✓]

        T3_Result[Pass@1: 1/4=25%<br/>Pass@2: 1/2=50%<br/>Pass@3: 1/1=100%]
    end

    subgraph "聚合结果"
        Aggregate[平均 Pass@k<br/>Pass@1: 16.7%<br/>Pass@2: 33.3%<br/>Pass@3: 66.7%]
    end

    T1_Result --> Aggregate
    T2_Result --> Aggregate
    T3_Result --> Aggregate

    style T1_1 fill:#81c784
    style T1_3 fill:#81c784
    style T2_4 fill:#81c784
    style T3_1 fill:#81c784
    style T3_2 fill:#81c784
    style T3_3 fill:#81c784
    style T3_4 fill:#81c784

    style T1_2 fill:#e57373
    style T1_4 fill:#e57373
    style T2_1 fill:#e57373
    style T2_2 fill:#e57373
    style T2_3 fill:#e57373
```

---

## 不同模式对比

### 标准模式 vs Solo 模式 vs Ground Truth 模式

```mermaid
graph TB
    subgraph "标准模式（Agent + User）"
        direction TB
        S_A[Agent]
        S_U[User Simulator]
        S_E[Environment]

        S_A <-->|文本对话| S_U
        S_A -->|工具调用| S_E
        S_U -->|工具调用| S_E

        S_Note[特点：<br/>- Agent 需要与 User 交互<br/>- User 有自己的工具<br/>- 真实模拟客服场景]
    end

    subgraph "Solo 模式（仅 Agent）"
        direction TB
        SO_A[Solo Agent]
        SO_D[Dummy User]
        SO_E[Environment]

        SO_A -.无交互.-> SO_D
        SO_A -->|仅工具调用| SO_E

        SO_Note[特点：<br/>- Agent 独立完成任务<br/>- 无用户交互<br/>- 接收完整 ticket 信息]
    end

    subgraph "Ground Truth 模式（预定义路径）"
        direction TB
        GT_A[GT Agent]
        GT_U[User Simulator]
        GT_E[Environment]

        GT_A <-->|按脚本对话| GT_U
        GT_A -->|预定义工具调用| GT_E

        GT_Note[特点：<br/>- Agent 执行预定义动作<br/>- 用于验证 User 正确性<br/>- 测试环境稳定性]
    end

    style S_A fill:#99ccff
    style S_U fill:#99ff99
    style S_E fill:#ffcc99

    style SO_A fill:#99ccff
    style SO_D fill:#dddddd
    style SO_E fill:#ffcc99

    style GT_A fill:#cc99ff
    style GT_U fill:#99ff99
    style GT_E fill:#ffcc99
```

### 不同模式的消息流对比

```mermaid
sequenceDiagram
    participant A as Agent
    participant U as User
    participant E as Environment

    Note over A,E: 标准模式

    rect rgb(240, 248, 255)
        A->>U: 文本消息
        U->>A: 文本消息
        A->>E: 工具调用
        E->>A: 工具结果
        A->>U: 文本消息
        U->>A: ###STOP###
    end

    Note over A,E: Solo 模式

    rect rgb(255, 250, 240)
        Note over U: Dummy User（不参与）
        A->>E: 工具调用 1
        E->>A: 工具结果
        A->>E: 工具调用 2
        E->>A: 工具结果
        A->>E: done() 或 ###STOP###
    end

    Note over A,E: Ground Truth 模式

    rect rgb(250, 240, 255)
        A->>U: 预定义文本 1
        U->>A: 响应
        A->>E: 预定义工具调用
        E->>A: 工具结果
        A->>U: 预定义文本 2
        U->>A: ###STOP###
    end
```

### 不同 Agent 类型的系统提示对比

```mermaid
flowchart TB
    subgraph "LLMAgent 系统提示"
        LA_1[角色：客服代表]
        LA_2[策略：domain policy]
        LA_3[工具：Agent 工具集]
        LA_4[指令：与用户交互完成任务]

        LA_1 --> LA_2 --> LA_3 --> LA_4
    end

    subgraph "LLMSoloAgent 系统提示"
        SO_1[角色：任务执行者]
        SO_2[策略：domain policy_solo]
        SO_3[工具：Agent + User 工具集]
        SO_4[Ticket：完整任务信息]
        SO_5[指令：独立完成任务]

        SO_1 --> SO_2 --> SO_3 --> SO_4 --> SO_5
    end

    subgraph "LLMGTAgent 系统提示"
        GT_1[角色：客服代表]
        GT_2[策略：domain policy]
        GT_3[工具：Agent 工具集]
        GT_4[解决步骤：预定义动作序列]
        GT_5[指令：严格按步骤执行]

        GT_1 --> GT_2 --> GT_3 --> GT_4 --> GT_5
    end

    style LA_4 fill:#99ccff
    style SO_5 fill:#ffcc99
    style GT_5 fill:#cc99ff
```

---

## 批量评估流程

### 多任务并发执行

```mermaid
flowchart TD
    Start([开始评估])

    LoadTasks[加载任务集<br/>N 个任务]

    LoadConfig[加载配置<br/>- Agent LLM<br/>- User LLM<br/>- Trials per task]

    CreatePool[创建工作池<br/>max_concurrency 个 worker]

    subgraph "任务分配"
        Queue[任务队列]

        W1[Worker 1]
        W2[Worker 2]
        W3[Worker N]

        Queue --> W1
        Queue --> W2
        Queue --> W3
    end

    subgraph "每个 Worker 执行"
        InitOrch[初始化 Orchestrator]
        RunSim[运行 simulation]
        SaveTraj[保存轨迹]
    end

    CreatePool --> Queue

    W1 --> InitOrch
    W2 --> InitOrch
    W3 --> InitOrch

    InitOrch --> RunSim
    RunSim --> SaveTraj

    SaveTraj --> CheckMore{还有任务？}

    CheckMore -->|是| Queue
    CheckMore -->|否| Collect

    Collect[收集所有结果]

    Aggregate[聚合统计<br/>- Pass@k 率<br/>- 平均成本<br/>- 平均轮数]

    GenerateReport[生成评估报告]

    SaveResults[保存到文件]

    Done([评估完成])

    Start --> LoadTasks
    LoadTasks --> LoadConfig
    LoadConfig --> CreatePool

    Collect --> Aggregate
    Aggregate --> GenerateReport
    GenerateReport --> SaveResults
    SaveResults --> Done

    style Start fill:#90caf9
    style Done fill:#81c784
```

### 结果聚合和统计

```mermaid
flowchart LR
    subgraph "原始结果"
        direction TB
        R1[任务 1<br/>4 trials]
        R2[任务 2<br/>4 trials]
        R3[任务 N<br/>4 trials]
    end

    subgraph "指标计算"
        direction TB

        M1[Pass@1 率]
        M2[Pass@2 率]
        M3[Pass@3 率]
        M4[Pass@4 率]

        M5[平均轮数]
        M6[平均 Agent 成本]
        M7[平均 User 成本]
        M8[平均执行时间]
    end

    R1 --> M1
    R2 --> M1
    R3 --> M1

    R1 --> M5
    R2 --> M5
    R3 --> M5

    subgraph "最终报告"
        Report[SimulationReport<br/>- 领域统计<br/>- 任务级统计<br/>- 失败案例分析]
    end

    M1 --> Report
    M2 --> Report
    M3 --> Report
    M4 --> Report
    M5 --> Report
    M6 --> Report
    M7 --> Report
    M8 --> Report

    subgraph "输出格式"
        JSON[JSON 文件]
        CSV[CSV 报告]
        Dashboard[Web Dashboard]
    end

    Report --> JSON
    Report --> CSV
    Report --> Dashboard

    style Report fill:#81c784
```

---

## LLM 调用流程

### Agent LLM 调用详细流程

```mermaid
sequenceDiagram
    participant A as Agent
    participant Cache as Redis Cache
    participant LLM as LiteLLM
    participant API as LLM Provider API

    Note over A,API: Agent 生成响应流程

    A->>A: 构建系统提示<br/>+ 消息历史

    A->>A: 格式化为 API 兼容消息

    alt 启用缓存
        A->>Cache: 查询缓存<br/>key=hash(messages)

        alt 缓存命中
            Cache-->>A: 返回缓存结果
            Note over A: 跳过 LLM 调用
        else 缓存未命中
            Cache-->>A: 无缓存

            A->>LLM: generate(messages, tools, model)
            LLM->>API: API 调用
            API-->>LLM: 响应

            LLM->>LLM: 解析响应<br/>计算成本

            LLM-->>A: Response + Cost

            A->>Cache: 保存到缓存
        end
    else 未启用缓存
        A->>LLM: generate(messages, tools, model)
        LLM->>API: API 调用
        API-->>LLM: 响应
        LLM-->>A: Response + Cost
    end

    A->>A: 转换为<br/>AssistantMessage

    A->>A: 更新 state
```

### LLM 调用成本追踪

```mermaid
flowchart TD
    LLMCall[LLM API 调用]

    GetResponse[接收响应]

    ExtractTokens[提取 token 使用量<br/>- prompt_tokens<br/>- completion_tokens]

    LookupPrice[查询价格表<br/>按 model 名称]

    Calculate[计算成本<br/>cost = (prompt_tokens × prompt_price)<br/>+ (completion_tokens × completion_price)]

    RecordCost[记录到消息<br/>message.cost]

    AggregateCost[聚合到 state<br/>state.total_cost]

    FinalReport[最终报告<br/>SimulationRun.agent_cost<br/>SimulationRun.user_cost]

    LLMCall --> GetResponse
    GetResponse --> ExtractTokens
    ExtractTokens --> LookupPrice
    LookupPrice --> Calculate
    Calculate --> RecordCost
    RecordCost --> AggregateCost
    AggregateCost --> FinalReport

    style Calculate fill:#ffcc99
    style FinalReport fill:#81c784
```

---

## 错误处理和重试机制

### 工具调用错误处理

```mermaid
flowchart TD
    ToolCall[工具调用]

    TryCatch[try-catch 块]

    Execute[执行工具]

    Success{执行成功？}

    ReturnSuccess[返回结果<br/>ToolMessage(error=None)]

    CatchError[捕获异常]

    ExtractTrace[提取 traceback]

    ReturnError[返回错误<br/>ToolMessage(error=traceback)]

    CountError[Orchestrator<br/>error_count += 1]

    CheckMax{error_count<br/>> max_errors?}

    Continue([继续执行])

    Terminate([终止：TOO_MANY_ERRORS])

    ToolCall --> TryCatch
    TryCatch --> Execute
    Execute --> Success

    Success -->|是| ReturnSuccess
    Success -->|否| CatchError

    ReturnSuccess --> Continue

    CatchError --> ExtractTrace
    ExtractTrace --> ReturnError
    ReturnError --> CountError

    CountError --> CheckMax

    CheckMax -->|否| Continue
    CheckMax -->|是| Terminate

    style ReturnSuccess fill:#81c784
    style ReturnError fill:#ffb74d
    style Terminate fill:#e57373
```

### LLM 调用重试机制

```mermaid
flowchart TD
    Start([LLM 调用请求])

    Attempt[尝试调用 API]

    Success{调用成功？}

    Return([返回结果])

    CheckError{错误类型？}

    RateLimit[Rate Limit 错误]
    Timeout[Timeout 错误]
    Network[Network 错误]
    Other[其他错误]

    CheckRetries{重试次数<br/>< max_retries?}

    Wait[等待<br/>exponential backoff]

    Retry[重试]

    RaiseError([抛出异常])

    Start --> Attempt
    Attempt --> Success

    Success -->|是| Return
    Success -->|否| CheckError

    CheckError -->|Rate Limit| RateLimit
    CheckError -->|Timeout| Timeout
    CheckError -->|Network| Network
    CheckError -->|Other| Other

    RateLimit --> CheckRetries
    Timeout --> CheckRetries
    Network --> CheckRetries

    Other --> RaiseError

    CheckRetries -->|是| Wait
    CheckRetries -->|否| RaiseError

    Wait --> Retry
    Retry --> Attempt

    style Return fill:#81c784
    style RaiseError fill:#e57373
    style Wait fill:#ffb74d
```

---

## Gymnasium 接口流程

### AgentGymEnv（扮演 Agent）

```mermaid
sequenceDiagram
    participant P as Player（你）
    participant Env as AgentGymEnv
    participant U as User Simulator
    participant E as Environment

    Note over P,E: 你扮演 Agent 角色

    P->>Env: env.reset()
    Env->>E: 初始化环境
    Env->>U: 初始化 User
    U->>U: 生成初始消息
    Env-->>P: observation（User 消息）

    loop 游戏循环
        P->>P: 决定动作<br/>文本或工具调用

        P->>Env: env.step(action)

        alt action 是工具调用
            Env->>E: 执行工具
            E-->>Env: 工具结果
            Env-->>P: observation（工具结果）
        else action 是文本
            Env->>U: generate_next_message()
            U-->>Env: User 响应
            Env-->>P: observation（User 消息）

            Env->>Env: 计算 reward
            Env-->>P: reward, done, info
        end
    end

    P->>Env: env.close()
```

### UserGymEnv（扮演 User）

```mermaid
sequenceDiagram
    participant P as Player（你）
    participant Env as UserGymEnv
    participant A as LLM Agent
    participant E as Environment

    Note over P,E: 你扮演 User 角色

    P->>Env: env.reset()
    Env->>E: 初始化环境
    Env->>A: 初始化 Agent
    A->>A: 生成问候语
    Env-->>P: observation（Agent 消息）

    loop 游戏循环
        P->>P: 决定动作<br/>文本或工具调用

        P->>Env: env.step(action)

        alt action 是工具调用
            Env->>E: 执行工具
            E-->>Env: 工具结果
            Env-->>P: observation（工具结果）
        else action 是文本
            Env->>A: generate_next_message()

            alt Agent 回复文本
                A-->>Env: Agent 消息
                Env-->>P: observation（Agent 消息）
            else Agent 调用工具
                A-->>Env: 工具调用
                Env->>E: 执行工具
                E-->>Env: 工具结果
                Env->>A: 传递结果
                A->>A: 继续生成
            end

            Env->>Env: 计算 reward
            Env-->>P: reward, done, info
        end
    end

    P->>Env: env.close()
```

---

## 总结

本文档展示了 τ²-Bench 在各种场景下的详细执行流程，包括：

1. **标准对话流程**：Agent-User 协作完成任务
2. **工具调用机制**：环境如何执行和返回工具结果
3. **状态恢复**：如何从中断点恢复执行
4. **评估机制**：如何计算任务成功率和 Pass@k 指标
5. **不同模式对比**：标准、Solo、Ground Truth 模式的差异
6. **批量评估**：并发执行和结果聚合
7. **错误处理**：工具错误和 LLM 调用重试
8. **Gym 接口**：交互式游戏模式的执行流程

这些流程图帮助理解 τ²-Bench 的内部运作机制，便于开发者扩展和调试系统。
