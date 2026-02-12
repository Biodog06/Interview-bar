# 面试管理API

<cite>
**本文引用的文件**
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go)
- [api.go（路由注册）](file://go-eino-interview-agent/backend/api/router/interview/api.go)
- [api.go（Thrift接口客户端/处理器）](file://go-eino-interview-agent/backend/api/model/interview/api.go)
- [interviews.go（Thrift数据模型）](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“面试管理API”的完整接口文档，覆盖面试创建、会话管理、实时SSE流、答案提交与评估、面试记录查询等全流程能力。文档同时说明了面试引擎API、会话状态控制、事件推送机制、数据模型与评估算法接口，并给出性能优化、并发处理与错误恢复建议。

## 项目结构
后端采用分层架构，API路由通过IDL自动生成注册，面试相关逻辑集中在“mianshi”包内，结合会话管理器、SSE事件发送器与面试引擎，形成完整的面试生命周期管理。

```mermaid
graph TB
subgraph "API层"
R["路由注册<br/>api/router/interview/api.go"]
H1["面试服务处理器<br/>mianshi_service.go"]
H2["面试记录/简历服务<br/>interviews_service.go"]
end
subgraph "会话与引擎"
SM["会话管理器<br/>types.go"]
ENG["面试引擎<br/>engine.go"]
EVT["SSE事件封装<br/>events.go"]
UTL["SSE工具/心跳<br/>utils.go"]
end
subgraph "模型与服务"
THR["Thrift接口与客户端<br/>api/model/interview/api.go"]
MOD["Thrift数据模型<br/>api/model/interviews/interviews.go"]
end
R --> H1
R --> H2
H1 --> SM
H1 --> ENG
ENG --> EVT
ENG --> UTL
THR --> H1
THR --> H2
MOD --> THR
```

图表来源
- [api.go（路由注册）](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L26-L53)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L9-L50)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L23-L37)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L58-L73)
- [api.go（Thrift接口客户端/处理器）](file://go-eino-interview-agent/backend/api/model/interview/api.go#L65-L89)
- [interviews.go（Thrift数据模型）](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go#L11-L11)

章节来源
- [api.go（路由注册）](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L26-L53)

## 核心组件
- 会话管理器：负责创建、维护、清理面试会话；提供答案通道与超时/心跳保活。
- 面试引擎：驱动问题生成、等待回答、持久化对话、发布评估任务。
- SSE事件系统：统一事件格式、错误/完成/就绪/心跳事件封装。
- API处理器：提供面试流启动、答案提交、会话查询、面试结束、评估查询、简历管理等接口。
- 路由注册：基于IDL自动生成路由，集中注册面试、简历、预测、用户等模块。

章节来源
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L9-L50)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L23-L37)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L58-L73)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [api.go（路由注册）](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)

## 架构总览
面试流程通过SSE实时推送事件，前端持续接收问题与状态变更；用户提交答案后进入下一题或结束流程；结束后触发评估与主题评估消息队列任务。

```mermaid
sequenceDiagram
participant FE as "前端客户端"
participant API as "StartMianshiStream<br/>mianshi_service.go"
participant SM as "会话管理器<br/>types.go"
participant ENG as "面试引擎<br/>engine.go"
participant EVT as "SSE事件封装<br/>events.go"
FE->>API : POST /api/mianshi/stream/start
API->>SM : 创建会话并初始化
API->>FE : 设置SSE响应头并返回session_id
API->>ENG : 启动异步面试循环
loop 逐题生成
ENG->>EVT : 发送问题事件
ENG->>EVT : 发送就绪事件
FE->>API : POST /api/mianshi/answer/submit
API->>SM : 写入答案通道
ENG->>EVT : 发送进度事件
end
ENG->>EVT : 发送完成事件
API->>FE : SSE完成
```

图表来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L52-L82)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)

## 详细组件分析

### 1) 面试会话管理
- 会话创建：支持带/不带简历参数，自动填充公司与岗位信息，初始化状态与活动时间。
- 答案通道：每个会话维护一个带缓冲的通道，提交答案非阻塞写入。
- 超时与心跳：等待答案时按固定周期发送心跳事件，超时返回false。
- 会话清理：结束面试后延迟删除，避免资源竞争。

```mermaid
classDiagram
class SessionManager {
+sessions : map[string]*InterviewSession
+CreateSession(...)
+CreateSessionWithDetails(...)
+GetSession(id)
+SubmitAnswer(id, answer)
+GetAnswer(id, timeout)
+ClearAnswer(id)
+DeleteSession(id)
}
class InterviewSession {
+SessionID : string
+UserID : uint
+RecordID : uint64
+ResumeId : int64
+HasResume : bool
+Type : string
+Domain : string
+Difficulty : string
+Status : string
+CompanyName : string
+PositionName : string
+AnswerChan : chan string
+CancelFunc
+StartTime : time
+LastActivity : time
+QuestionCount : int32
}
SessionManager --> InterviewSession : "管理"
```

图表来源
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L9-L50)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L52-L82)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L91-L142)

章节来源
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L52-L82)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L91-L142)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L11-L56)

### 2) 面试引擎与SSE事件
- 引擎职责：按序生成问题、等待回答、记录对话、持久化、发布评估消息。
- 事件封装：统一SSE事件格式，支持错误、完成、就绪、心跳事件。
- 心跳保活：定时发送心跳事件，避免连接中断。
- 超时控制：单题回答超时、整体流程超时，超时后终止并上报。

```mermaid
flowchart TD
Start(["开始面试"]) --> GenQ["生成问题含历史上下文"]
GenQ --> SendQ["发送问题事件"]
SendQ --> Ready["发送就绪事件"]
Ready --> Wait["等待答案带心跳"]
Wait --> |收到答案| Save["保存对话记录"]
Wait --> |超时| Err["发送错误事件并结束"]
Save --> Progress["发送进度事件"]
Progress --> Next{"是否还有题目？"}
Next --> |是| GenQ
Next --> |否| Complete["发送完成事件并发布评估任务"]
Complete --> End(["结束"])
```

图表来源
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L11-L56)

章节来源
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L11-L56)

### 3) 接口清单与规范

#### 3.1 面试流式接口（SSE）
- POST /api/mianshi/stream/start
  - 功能：启动面试流，创建面试记录与会话，返回session_id与开始事件。
  - 请求体：面试类型、难度、领域、简历ID、公司/岗位信息等。
  - 响应：SSE流，事件类型包括session_id、start、question、ready_for_answer、answer_received、error、complete、heartbeat。
  - 认证：需要JWT。
  - 并发：每个会话独立SSE流，使用io.Pipe与异步goroutine处理。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L58-L73)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)

#### 3.2 答案提交接口
- POST /api/mianshi/answer/submit
  - 功能：提交用户答案或特殊动作（如quit/continue），写入会话答案通道。
  - 请求体：session_id、answer、action（可选）。
  - 响应：返回接收状态与当前问题索引等。
  - 认证：需要JWT。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L119-L168)

#### 3.3 会话信息查询
- GET /api/mianshi/session/info
  - 功能：查询会话基本信息与统计（当前题号、已答题数、总题数、耗时等）。
  - 请求体：session_id。
  - 响应：会话对象与统计字段。
  - 认证：需要JWT。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L170-L230)

#### 3.4 结束面试
- POST /api/mianshi/interview/end
  - 功能：结束面试，更新记录状态与时长，取消SSE流，延迟删除会话。
  - 请求体：session_id。
  - 响应：时长、结束时间、题目统计等。
  - 认证：需要JWT。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L232-L300)

#### 3.5 面试评估与答案记录
- GET /api/mianshi/evaluation
  - 功能：获取或生成面试评估报告。
  - 请求体：report_id。
  - 响应：评估结果。
  - 认证：需要JWT。
- GET /api/mianshi/answer-record
  - 功能：获取或生成答案记录评估。
  - 请求体：report_id。
  - 响应：答案记录评估。
  - 认证：需要JWT。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L302-L392)

#### 3.6 面试记录查询
- GET /api/interview/records
  - 功能：分页查询面试记录。
  - 请求体：page、page_size。
  - 响应：记录列表与总数。
  - 认证：需要JWT。

章节来源
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L26-L53)

#### 3.7 简历管理接口
- POST /api/resume/upload
  - 功能：上传PDF简历并解析。
  - 请求体：multipart/form-data，字段resume。
  - 响应：简历ID与消息。
  - 认证：需要JWT。
- GET /api/resume/:resume_id
  - 功能：获取简历详情。
  - 响应：简历信息。
  - 认证：需要JWT。
- GET /api/resume/list
  - 功能：分页获取用户简历列表。
  - 请求体：page、page_size。
  - 响应：简历列表与总数。
  - 认证：需要JWT。
- GET /api/resume/default
  - 功能：获取默认简历。
  - 响应：默认简历。
  - 认证：需要JWT。
- POST /api/resume/set-default
  - 功能：设置默认简历。
  - 请求体：resume_id。
  - 响应：成功消息。
  - 认证：需要JWT。
- PUT /api/resume/:resume_id
  - 功能：更新简历文件名等。
  - 请求体：file_name等。
  - 响应：成功消息。
  - 认证：需要JWT。
- DELETE /api/resume/:resume_id
  - 功能：删除简历。
  - 响应：成功消息。
  - 认证：需要JWT。

章节来源
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L391)

### 4) 数据模型与评估算法接口
- Thrift数据模型：包含消息、面试结果、面试事件等结构，支撑跨语言/进程通信与序列化。
- 评估接口：通过评估服务生成面试报告与答案记录，支持缓存命中直接返回与重新生成两种路径。

章节来源
- [api.go（Thrift接口客户端/处理器）](file://go-eino-interview-agent/backend/api/model/interview/api.go#L65-L89)
- [interviews.go（Thrift数据模型）](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go#L11-L11)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L302-L392)

## 依赖关系分析

```mermaid
graph LR
MSVC["mianshi_service.go"] --> MTYPES["types.go"]
MSVC --> MENGINE["engine.go"]
MENGINE --> MEVENT["events.go"]
MENGINE --> MUTIL["utils.go"]
MSVC --> THR["api/model/interview/api.go"]
THR --> MOD["api/model/interviews/interviews.go"]
ISRVC["interviews_service.go"] --> THR
```

图表来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [types.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/types.go#L52-L82)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)
- [events.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/events.go#L11-L34)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L58-L73)
- [api.go（Thrift接口客户端/处理器）](file://go-eino-interview-agent/backend/api/model/interview/api.go#L65-L89)
- [interviews.go（Thrift数据模型）](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go#L11-L11)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L26-L53)

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L117)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)
- [api.go（Thrift接口客户端/处理器）](file://go-eino-interview-agent/backend/api/model/interview/api.go#L65-L89)

## 性能考虑
- SSE与背压：SSE事件通过io.Pipe与flusher确保及时推送；建议前端在大量事件时合理消费，避免阻塞。
- 会话并发：每个会话独立goroutine与通道，注意高并发下的内存占用与GC压力。
- 评估异步：面试结束后发布评估消息至消息队列，避免阻塞主线程。
- 缓存命中：评估接口优先返回数据库中已存在的评估结果，减少重复计算。
- 超时与心跳：合理的超时与心跳间隔可降低无效连接占用。

## 故障排查指南
- 会话未找到：提交答案或查询会话时若session_id无效，返回404。
- 未授权：缺少JWT或用户不匹配，返回401。
- 请求参数错误：BindAndValidate失败，返回400。
- 服务器内部错误：服务异常或数据库操作失败，返回500。
- SSE连接中断：检查心跳事件是否正常，确认网络与Nginx/代理配置（如X-Accel-Buffering）。

章节来源
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L119-L168)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L170-L230)
- [mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L232-L300)
- [utils.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/utils.go#L58-L73)

## 结论
该面试管理API以SSE为核心实现实时交互，结合会话管理器与面试引擎，覆盖从面试创建、问题生成、答案收集、记录持久化到评估生成的完整闭环。通过Thrift模型与路由自动生成，具备良好的扩展性与跨语言兼容性。建议在生产环境中配合消息队列与缓存策略，进一步提升吞吐与稳定性。

## 附录

### A. 路由注册一览
- 面试模块：/api/interview/records
- 面试模块：/api/mianshi/answer/submit
- 面试模块：/api/mianshi/interview/end
- 面试模块：/api/mianshi/session/info
- 面试模块：/api/mianshi/stream/start
- 面试模块：/api/mianshi/evaluation
- 面试模块：/api/mianshi/answer-record
- 简历模块：/api/resume/upload、/api/resume/:resume_id、/api/resume/list、/api/resume/default、/api/resume/set-default、/api/resume/:resume_id（PUT/DELETE）

章节来源
- [api.go（路由注册）](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)