# 预测推荐API

<cite>
**本文档引用的文件**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go)
- [interface.go](file://go-eino-interview-agent/backend/internal/service/prediction/interface.go)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go)
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go)
- [prediction.ts](file://go-eino-interview-agent/frontend/src/services/api/prediction.ts)
- [prediction.ts](file://go-eino-interview-agent/frontend/src/types/prediction.ts)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go)
- [redis.go](file://go-eino-interview-agent/backend/internal/repository/redis.go)
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为面试题目预测与个性化推荐系统的完整API文档。系统通过简历信息与面试要求，利用AI智能体生成预测面试题目，并提供结果查询、历史记录管理等功能。文档涵盖以下方面：
- 预测算法接口与调用流程
- 推荐策略配置与结果缓存管理
- 机器学习模型调用、特征工程与概率计算
- 预测数据模型、推荐规则配置、A/B测试接口
- 性能优化、模型更新与结果验证机制
- 预测准确性评估、用户反馈收集与模型迭代接口

## 项目结构
预测推荐API位于后端服务的API层、服务层、模型层以及前端客户端之间，采用清晰的分层架构：
- API层：路由注册与HTTP接口暴露
- 服务层：业务逻辑封装与AI智能体调用
- 模型层：数据持久化与DAO访问
- 前端层：预测列表与详情查询的客户端接口

```mermaid
graph TB
subgraph "前端"
FE_List["预测列表查询<br/>GET /prediction/list"]
FE_Detail["预测详情查询<br/>GET /prediction/:id"]
end
subgraph "后端API层"
Router["路由注册<br/>/api/prediction/*"]
Handler["处理器<br/>Predict / ListPredictions / GetPredictionDetail"]
end
subgraph "服务层"
ServiceInterface["服务接口<br/>PredictionService"]
ServiceImpl["服务实现<br/>PredictionServiceImpl"]
end
subgraph "AI智能体层"
Agent["预测智能体<br/>PredictionAgent"]
end
subgraph "数据层"
Model["内部模型<br/>PredictionRecord / PredictionQuestion"]
DAO["DAO接口<br/>PredictionDao"]
DB["数据库<br/>prediction_record / prediction_question"]
Cache["Redis缓存"]
end
FE_List --> Router --> Handler --> ServiceImpl
FE_Detail --> Router --> Handler --> ServiceImpl
ServiceImpl --> Agent
ServiceImpl --> DAO --> DB
ServiceImpl --> Cache
ServiceInterface -. 定义 .- ServiceImpl
```

**图表来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L18-L95)
- [interface.go](file://go-eino-interview-agent/backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L26-L65)
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L12-L47)
- [redis.go](file://go-eino-interview-agent/backend/internal/repository/redis.go#L14-L53)

**章节来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L1-L104)
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L1-L96)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L1-L293)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L1-L66)
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L1-L110)
- [redis.go](file://go-eino-interview-agent/backend/internal/repository/redis.go#L1-L53)

## 核心组件
- 预测服务接口：定义预测、历史记录查询与详情获取三个核心方法
- 预测服务实现：负责简历读取、提示词构造、AI智能体调用、结果解析与持久化
- 预测智能体：基于OpenAI模型生成标准化JSON格式的预测题目
- 数据模型与DAO：定义押题记录与问题的数据结构，并提供数据库操作
- 路由与处理器：注册预测相关路由并绑定到具体处理器
- 前端客户端：提供预测列表与详情的查询接口

**章节来源**
- [interface.go](file://go-eino-interview-agent/backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L26-L65)
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L12-L47)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L49-L53)
- [prediction.ts](file://go-eino-interview-agent/frontend/src/services/api/prediction.ts#L4-L15)

## 架构概览
预测推荐API采用分层架构，从HTTP请求到AI智能体再到数据库存储，形成完整的预测与推荐闭环。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Router as "路由"
participant Handler as "处理器"
participant Service as "预测服务实现"
participant Agent as "预测智能体"
participant Runner as "Runner执行器"
participant Model as "内部模型/DAO"
participant DB as "数据库"
Client->>Router : "POST /api/prediction/start"
Router->>Handler : "Predict"
Handler->>Handler : "参数绑定与校验"
Handler->>Service : "Predict(userID, req)"
Service->>Model : "读取简历信息"
Service->>Agent : "创建智能体"
Service->>Runner : "构建消息并运行"
Runner-->>Service : "返回标准化JSON"
Service->>Model : "保存记录与问题"
Model->>DB : "写入数据库"
Service-->>Handler : "返回预测结果"
Handler-->>Client : "200 OK + 预测结果"
```

**图表来源**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L18-L42)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L26-L65)

## 详细组件分析

### 接口定义与路由
- 预测启动：POST /api/prediction/start
- 预测列表：GET /api/prediction/list
- 预测详情：GET /api/prediction/:id

这些路由在API层完成注册，并映射到对应的处理器函数。

**章节来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L49-L53)

### 处理器与中间件
- 参数绑定与校验：使用框架内置的BindAndValidate进行请求参数校验
- 用户鉴权：通过中间件获取用户ID，未授权时返回401
- 错误处理：统一通过响应模块处理错误

**章节来源**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L18-L95)

### 服务接口与实现
- 服务接口定义：Predict、ListPredictions、GetPredictionDetail
- 服务实现流程：
  - 读取简历信息
  - 构造提示词（包含简历内容与预测要求）
  - 创建并运行预测智能体
  - 解析AI输出为标准化JSON
  - 保存记录与问题到数据库
  - 返回预测结果

```mermaid
flowchart TD
Start(["进入Predict"]) --> LoadResume["读取简历信息"]
LoadResume --> BuildPrompt["构造提示词"]
BuildPrompt --> CreateAgent["创建预测智能体"]
CreateAgent --> RunAgent["Runner执行智能体"]
RunAgent --> ParseJSON["解析标准化JSON"]
ParseJSON --> SaveRecord["保存记录与问题"]
SaveRecord --> BuildResp["构建响应"]
BuildResp --> End(["返回结果"])
```

**图表来源**
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)

**章节来源**
- [interface.go](file://go-eino-interview-agent/backend/internal/service/prediction/interface.go#L8-L12)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L25-L211)

### 预测智能体
- 智能体职责：根据简历与预测要求生成5道标准化面试题目
- 输出格式：严格JSON格式，包含题目、重点考察、回答思路、参考答案与可能追问
- 模型选择：基于OpenAI聊天模型

**章节来源**
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L26-L65)

### 数据模型与持久化
- 押题记录模型：包含用户ID、简历ID、预测类型、语言、岗位、难度、公司等字段
- 押题问题模型：包含问题内容、重点考察、回答思路、参考答案、可能追问与排序
- DAO接口：提供创建记录、批量创建问题、按ID查询记录、按用户查询记录等操作
- 数据库表：prediction_record、prediction_question

```mermaid
erDiagram
PREDICTION_RECORD {
uint64 id PK
uint user_id
uint64 resume_id
string type
string language
string job_title
string difficulty
string company
datetime created_at
}
PREDICTION_QUESTION {
uint64 id PK
uint64 record_id FK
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

**图表来源**
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L12-L47)

**章节来源**
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L12-L110)

### 前端集成
- 列表查询：GET /prediction/list，支持分页参数page与size
- 详情查询：GET /prediction/:id，根据ID获取预测详情
- 类型定义：前端类型与后端模型保持一致

**章节来源**
- [prediction.ts](file://go-eino-interview-agent/frontend/src/services/api/prediction.ts#L4-L15)
- [prediction.ts](file://go-eino-interview-agent/frontend/src/types/prediction.ts#L1-L33)

## 依赖关系分析
预测推荐API的依赖关系如下：

```mermaid
graph TB
Handler["处理器<br/>prediction_service.go"] --> ServiceInterface["服务接口<br/>interface.go"]
Handler --> ServiceImpl["服务实现<br/>prediction_impl.go"]
ServiceImpl --> ServiceInterface
ServiceImpl --> Agent["预测智能体<br/>prediction_agent.go"]
ServiceImpl --> Model["内部模型/DAO<br/>internal/model/prediction.go"]
ServiceImpl --> Redis["Redis缓存<br/>repository/redis.go"]
Router["路由注册<br/>api/router/interview/api.go"] --> Handler
Frontend["前端客户端<br/>frontend/src/services/api/prediction.ts"] --> Router
```

**图表来源**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L1-L96)
- [interface.go](file://go-eino-interview-agent/backend/internal/service/prediction/interface.go#L1-L13)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L1-L293)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L1-L66)
- [prediction.go](file://go-eino-interview-agent/backend/internal/model/prediction.go#L1-L110)
- [redis.go](file://go-eino-interview-agent/backend/internal/repository/redis.go#L1-L53)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L1-L104)
- [prediction.ts](file://go-eino-interview-agent/frontend/src/services/api/prediction.ts#L1-L16)

**章节来源**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L1-L96)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L1-L293)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L1-L104)

## 性能考虑
- 缓存策略：建议对热门预测结果与用户历史记录进行缓存，减少重复计算与数据库压力
- 异步处理：对于长耗时的AI生成过程，可考虑异步化并在完成后通知用户
- 数据库索引：为常用查询字段（如用户ID、简历ID、创建时间）建立索引以提升查询性能
- 分页与限制：列表查询默认分页大小与最大限制，避免一次性返回过多数据
- 资源复用：智能体与Runner的生命周期管理，避免频繁创建销毁带来的开销

[本节为通用性能指导，无需特定文件来源]

## 故障排除指南
- 参数校验失败：检查请求参数是否符合模型定义，确保必需字段齐全
- 未授权访问：确认请求头中携带有效的认证令牌
- AI智能体异常：检查模型配置与网络连通性，查看日志中的错误堆栈
- 数据库写入失败：确认数据库连接与事务状态，检查DAO层错误返回
- 缓存读写异常：验证Redis连接配置与键空间命名规范

**章节来源**
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L20-L41)
- [prediction_impl.go](file://go-eino-interview-agent/backend/internal/service/prediction/impl/prediction_impl.go#L36-L147)
- [redis.go](file://go-eino-interview-agent/backend/internal/repository/redis.go#L17-L53)

## 结论
预测推荐API通过清晰的分层架构实现了从请求处理到AI生成再到数据持久化的完整流程。系统具备良好的扩展性与可维护性，能够满足面试题目预测与个性化推荐的核心需求。后续可在缓存策略、异步处理与模型更新等方面进一步优化，以提升整体性能与用户体验。

[本节为总结性内容，无需特定文件来源]

## 附录

### API规范总览
- 预测启动
  - 方法：POST
  - 路径：/api/prediction/start
  - 请求体：PredictRequest
  - 响应体：PredictResponse
- 预测列表
  - 方法：GET
  - 路径：/api/prediction/list
  - 查询参数：page、size
  - 响应体：ListPredictionResponse
- 预测详情
  - 方法：GET
  - 路径：/api/prediction/:id
  - 响应体：GetPredictionDetailResponse

**章节来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L49-L53)
- [prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L18-L95)
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L11-L24)

### 数据模型定义
- PredictRequest：包含简历ID、预测类型、语言、岗位、难度与可选公司名称
- PredictResponse：包含记录ID与问题列表
- PredictionQuestion：包含问题、内容、重点考察、回答思路、参考答案、可能追问与排序
- PredictionRecordItem：列表展示的记录摘要

**章节来源**
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L11-L24)
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L434-L444)
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L954-L978)
- [prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L1385-L1394)

### 前端类型定义
- PredictionRecordItem：用于列表展示
- ListPredictionResponse：列表响应结构
- PredictionQuestion：问题详情
- GetPredictionDetailResponse：详情响应结构

**章节来源**
- [prediction.ts](file://go-eino-interview-agent/frontend/src/types/prediction.ts#L1-L33)

### 推荐策略配置与A/B测试
- 推荐策略：可通过调整提示词模板与模型参数实现不同策略
- A/B测试：建议引入实验组与对照组，对比不同策略下的用户满意度与命中率指标

[本节为概念性内容，无需特定文件来源]

### 模型更新与结果验证
- 模型更新：定期评估AI输出质量，必要时替换或微调模型
- 结果验证：通过人工抽样与自动化指标评估预测准确性
- 用户反馈：收集用户对预测题目的评价，持续优化提示词与策略

[本节为通用指导，无需特定文件来源]