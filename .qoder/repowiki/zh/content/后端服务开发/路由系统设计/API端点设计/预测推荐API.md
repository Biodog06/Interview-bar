# 预测推荐API

<cite>
**本文档引用的文件**
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go)
- [api.go](file://backend/api/router/interview/api.go)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go)
- [interface.go](file://backend/internal/service/prediction/interface.go)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go)
- [prediction.go](file://backend/api/model/prediction/prediction.go)
- [prediction.ts](file://frontend/src/services/api/prediction.ts)
- [prediction.ts](file://frontend/src/types/prediction.ts)
- [database.go](file://backend/internal/repository/database.go)
- [api.go](file://backend/api/model/interview/api.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“预测推荐API”的完整技术文档，覆盖以下能力：
- 面试题预测：基于用户简历与目标岗位、难度、语言等条件，生成预测题目及参考答案、追问建议等。
- 个性化推荐：通过AI智能体生成符合用户背景的题目序列。
- 预测结果管理：支持查询历史预测记录、查看具体预测详情。
- 数据模型与存储：定义预测请求、响应、题目实体以及持久化模型。
- 机器学习与提示词工程：通过提示词模板与LLM生成标准化JSON输出，确保可解析性与一致性。
- 性能优化：异步处理、缓存策略、批量写入与错误恢复。

## 项目结构
预测推荐API采用分层架构，前后端分离，后端以Hertz路由为核心，调用服务层，服务层通过智能体执行预测，最终落库并返回结果。

```mermaid
graph TB
FE["前端应用<br/>prediction.ts 类型定义"] --> API["Hertz 路由<br/>/api/prediction/*"]
API --> Handler["处理器<br/>prediction_service.go"]
Handler --> Service["服务实现<br/>prediction_impl.go"]
Service --> Agent["预测智能体<br/>prediction_agent.go"]
Service --> Model["数据模型<br/>prediction.go"]
Service --> DB["数据库<br/>database.go"]
```

图表来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L42)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [database.go](file://backend/internal/repository/database.go#L18-L81)

章节来源
- [api.go](file://backend/api/router/interview/api.go#L16-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)

## 核心组件
- 路由与控制器
  - POST /api/prediction/start：发起预测
  - GET /api/prediction/list：分页查询预测记录
  - GET /api/prediction/:id：查询预测详情
- 服务层
  - PredictionService接口定义预测、列表、详情三类操作
  - PredictionServiceImpl实现：简历获取、提示词构造、智能体调用、结果清洗、入库、响应构建
- 智能体
  - PredictionAgent：基于OpenAI模型，按固定JSON模板生成5道题目
- 数据模型
  - PredictRequest/PredictResponse/PredictionQuestion/PredictionRecordItem
  - 数据库模型：PredictionRecord/PredictionQuestion（GORM）
- 前端集成
  - prediction.ts：封装列表与详情接口调用
  - types/prediction.ts：定义列表项与详情响应类型

章节来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)
- [interface.go](file://backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L293)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [prediction.ts](file://frontend/src/services/api/prediction.ts#L4-L15)
- [prediction.ts](file://frontend/src/types/prediction.ts#L1-L33)

## 架构总览
预测流程从HTTP请求进入，经由路由与处理器，调用服务层，服务层通过智能体生成结构化JSON，再进行清洗与入库，最终返回给客户端。

```mermaid
sequenceDiagram
participant C as "客户端"
participant R as "Hertz路由"
participant H as "处理器"
participant S as "服务实现"
participant A as "预测智能体"
participant D as "数据库"
C->>R : POST /api/prediction/start
R->>H : 绑定并校验PredictRequest
H->>S : Predict(userID, req)
S->>S : 获取简历内容
S->>S : 构造提示词
S->>A : 创建Agent并运行
A-->>S : 返回结构化JSON
S->>S : 清洗JSON并解析
S->>D : 写入预测记录与题目
D-->>S : 成功
S-->>H : 返回PredictResponse
H-->>C : 200 OK
```

图表来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L42)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)

## 详细组件分析

### 接口定义与路由注册
- 路由注册
  - /api/prediction/start -> POST
  - /api/prediction/list -> GET
  - /api/prediction/:id -> GET
- 处理器职责
  - 参数绑定与校验
  - 从鉴权中间件提取userID
  - 调用服务层并返回JSON响应

章节来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)

### 服务层实现与预测算法
- Predict
  - 获取简历内容
  - 构造提示词（含类型、语言、岗位、难度、公司等）
  - 创建预测智能体并运行，迭代事件流收集最终消息
  - 清洗Markdown标记，解析为结构化JSON
  - 保存预测记录与题目（先主记录，再批量题目）
  - 返回RecordID与题目列表
- ListPredictions
  - 支持分页参数（page/size），按用户ID查询预测记录摘要
- GetPredictionDetail
  - 根据ID查询预测详情，校验归属（userID）

```mermaid
flowchart TD
Start(["进入Predict"]) --> LoadResume["加载简历内容"]
LoadResume --> BuildPrompt["构造提示词"]
BuildPrompt --> CreateAgent["创建预测智能体"]
CreateAgent --> RunAgent["运行智能体并收集输出"]
RunAgent --> CheckEmpty{"是否为空?"}
CheckEmpty -- 是 --> ErrEmpty["返回空响应错误"]
CheckEmpty -- 否 --> CleanJSON["清洗JSON标记"]
CleanJSON --> ParseJSON["解析为结构化结果"]
ParseJSON --> SaveMain["保存预测记录"]
SaveMain --> SaveQuestions["批量保存题目"]
SaveQuestions --> BuildResp["构建响应"]
BuildResp --> End(["返回"])
ErrEmpty --> End
```

图表来源
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)

章节来源
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L293)

### 智能体与提示词工程
- 智能体职责
  - 基于OpenAI模型
  - 固定指令：生成5道题目，严格JSON格式，不带markdown标记
  - 输出字段：question/content/focus/thinking_path/reference_answer/follow_up
- 提示词模板
  - 包含简历内容与预测维度（类型/语言/岗位/难度/公司）
  - 强制输出标准JSON数组，长度为5

章节来源
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)

### 数据模型与持久化
- API模型（Thrift）
  - PredictRequest：简历ID、预测类型、语言、岗位、难度、公司（可选）
  - PredictResponse：记录ID、题目列表
  - PredictionQuestion：题目字段与排序
  - ListPredictionRequest：分页参数
  - PredictionRecordItem：记录摘要
- 数据库模型（GORM）
  - PredictionRecord：用户ID、简历ID、类型、语言、岗位、难度、公司、创建时间
  - PredictionQuestion：外键关联记录、题目内容、重点考察、思路、参考答案、追问、排序

```mermaid
erDiagram
PREDICTION_RECORD {
bigint id PK
uint user_id
bigint resume_id
string type
string language
string job_title
string difficulty
string company
datetime created_at
}
PREDICTION_QUESTION {
bigint id PK
bigint record_id FK
text question
text content
text focus
text thinking_path
text reference_answer
text follow_up
int sort
datetime created_at
}
PREDICTION_RECORD ||--o{ PREDICTION_QUESTION : "包含"
```

图表来源
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L954-L978)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1176-L1210)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1385-L1439)
- [database.go](file://backend/internal/repository/database.go#L63-L75)

章节来源
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L954-L978)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1176-L1210)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1385-L1439)
- [database.go](file://backend/internal/repository/database.go#L63-L75)

### 前端集成与类型定义
- 列表接口：GET /prediction/list，支持page/size参数
- 详情接口：GET /prediction/:id
- 类型定义：PredictionRecordItem、ListPredictionResponse、PredictionQuestion、GetPredictionDetailResponse

章节来源
- [prediction.ts](file://frontend/src/services/api/prediction.ts#L4-L15)
- [prediction.ts](file://frontend/src/types/prediction.ts#L1-L33)

## 依赖关系分析
- 路由依赖
  - /api/prediction/* 由路由文件统一注册
- 处理器依赖
  - 依赖JWT中间件获取userID
  - 依赖响应封装模块处理错误
- 服务层依赖
  - 依赖模型DAO访问数据库
  - 依赖智能体执行预测
- 模型与数据库
  - Thrift模型用于API协议
  - GORM模型用于数据库迁移与CRUD

```mermaid
graph LR
Router["路由 api.go"] --> Handler["处理器 prediction_service.go"]
Handler --> Service["服务接口 interface.go"]
Service --> Impl["服务实现 prediction_impl.go"]
Impl --> Agent["智能体 prediction_agent.go"]
Impl --> DAO["DAO 模型 prediction.go"]
DAO --> DB["数据库 database.go"]
```

图表来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)
- [interface.go](file://backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L293)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [database.go](file://backend/internal/repository/database.go#L18-L81)

章节来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)
- [interface.go](file://backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L293)
- [prediction_agent.go](file://backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [database.go](file://backend/internal/repository/database.go#L18-L81)

## 性能考虑
- 异步与事件流
  - 智能体运行采用事件迭代器，逐步收集输出，避免阻塞
- 批量写入
  - 先保存主记录，再批量保存题目，减少事务开销
- 缓存策略
  - 可在DAO层引入Redis缓存热门简历或近期预测结果
- 日志与监控
  - 对Agent运行时长、解析失败率、数据库写入耗时进行埋点
- 错误恢复
  - 服务层对panic进行捕获并返回统一错误
- 数据库连接池
  - 合理配置最大空闲/活跃连接与生命周期，降低连接抖动

## 故障排除指南
- 常见错误
  - 未携带授权头：返回401，提示Authorization token is required
  - 参数校验失败：返回400，包含具体错误信息
  - 简历不存在：返回“resume not found”
  - Agent运行失败：返回“agent generation failed”
  - JSON解析失败：返回“failed to parse agent response”
  - 无题目生成：返回“no questions generated”
- 排查步骤
  - 检查路由是否正确注册（/api/prediction/*）
  - 核对JWT中间件是否正确注入userID
  - 查看服务层日志，定位解析与入库阶段问题
  - 确认数据库迁移是否完成，表结构是否存在
- 建议
  - 在前端增加重试与降级策略
  - 对Agent输出进行Schema校验，增强鲁棒性

章节来源
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L20-L41)
- [prediction_impl.go](file://backend/internal/service/prediction/impl/prediction_impl.go#L25-L122)
- [database.go](file://backend/internal/repository/database.go#L63-L75)

## 结论
预测推荐API通过清晰的分层设计与严格的提示词工程，实现了从简历到题目的自动化生成，并提供了完整的记录管理能力。建议后续在智能体稳定性、缓存与监控方面持续优化，以提升整体可用性与性能。

## 附录

### API清单与示例

- 预测启动
  - 方法：POST
  - 路径：/api/prediction/start
  - 请求体：PredictRequest
    - resume_id：简历ID（必填）
    - prediction_type：预测类型（必填，如校招/社招）
    - language：语言（必填，如java/go）
    - job_title：岗位（必填，如前端/后端）
    - difficulty：难度（必填，如入门/进阶）
    - company_name：目标公司（可选）
  - 响应体：PredictResponse
    - record_id：预测记录ID
    - questions：题目列表（每道题包含question/content/focus/thinking_path/reference_answer/follow_up/sort）

- 预测记录列表
  - 方法：GET
  - 路径：/api/prediction/list
  - 查询参数：page、size（默认page=1，size=10）
  - 响应体：ListPredictionResponse
    - list：记录摘要数组（包含id/created_at/job_title/difficulty/company/prediction_type/language）
    - total/page/size：总数与分页信息

- 预测详情
  - 方法：GET
  - 路径：/api/prediction/:id
  - 路径参数：id（预测记录ID）
  - 响应体：GetPredictionDetailResponse
    - id：记录ID
    - questions：题目列表（字段同上）

- 前端调用示例（概念性）
  - 获取预测列表：GET /prediction/list?page=1&size=10
  - 获取预测详情：GET /prediction/123

章节来源
- [api.go](file://backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L95)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L954-L978)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1176-L1210)
- [prediction.go](file://backend/api/model/prediction/prediction.go#L1385-L1439)
- [prediction.ts](file://frontend/src/services/api/prediction.ts#L4-L15)