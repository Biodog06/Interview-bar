# API集成与数据流

<cite>
**本文引用的文件**
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts)
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts)
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts)
- [frontend/src/utils/format.ts](file://frontend/src/utils/format.ts)
- [frontend/src/hooks/useAuth.ts](file://frontend/src/hooks/useAuth.ts)
- [frontend/src/store/authStore.ts](file://frontend/src/store/authStore.ts)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go)
- [backend/api/response/response.go](file://backend/api/response/response.go)
- [backend/api/handler/interview/mianshi/engine.go](file://backend/api/handler/interview/mianshi/engine.go)
- [backend/api/model/interview/api.go](file://backend/api/model/interview/api.go)
- [backend/internal/errors/errors.go](file://backend/internal/errors/errors.go)
- [backend/mcp-moduel/internal/client/common.go](file://backend/mcp-moduel/internal/client/common.go)
- [backend/chatApp/chat/openAi.go](file://backend/chatApp/chat/openAi.go)
- [backend/internal/repository/redis.go](file://backend/internal/repository/redis.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向面试智能体系统的API集成与数据流，系统性梳理前端API客户端配置（请求/响应拦截器、鉴权与错误处理）、后端统一响应格式与中间件策略、以及关键数据流设计（获取、转换、缓存）。文档同时给出用户、面试、预测三大API的集成示例与最佳实践，并总结常见问题与性能优化建议。

## 项目结构
- 前端采用Next.js + Zustand + Axios，集中于API客户端封装、路由配置、鉴权状态与格式化工具。
- 后端基于Hertz路由与Thrift模型，统一响应结构，内置JWT跳过规则与错误码体系。
- 数据流贯穿：前端Axios -> 后端路由/中间件 -> 业务处理器 -> 服务层 -> 存储/外部服务 -> SSE/JSON响应。

```mermaid
graph TB
FE["前端应用<br/>Next.js + Zustand + Axios"] --> AX["API客户端<br/>client.ts"]
AX --> RT["后端路由注册<br/>router/interview/api.go"]
RT --> MW["中间件与鉴权跳过<br/>middleware.go"]
MW --> HD["业务处理器<br/>mianshi/engine.go"]
HD --> RESP["统一响应封装<br/>response/response.go"]
RESP --> CL["客户端响应拦截器<br/>client.ts"]
```

图表来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/api/handler/interview/mianshi/engine.go](file://backend/api/handler/interview/mianshi/engine.go#L1-L291)

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts#L1-L23)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)

## 核心组件
- 前端API客户端：统一基地址、请求头注入、超时策略、响应解包与401清理、拦截器链。
- 后端路由与中间件：按IDL生成路由，JWT跳过白名单，业务分组清晰。
- 统一响应：统一结构体与状态码映射，错误码到HTTP状态的映射。
- 数据流：SSE实时流、面试对话持久化、预测列表/详情。
- 缓存：Redis缓存读写接口。

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L4-L10)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/internal/repository/redis.go](file://backend/internal/repository/redis.go#L13-L53)

## 架构总览
以下序列图展示一次典型“启动面试流”的端到端流程：前端发起请求 -> 路由匹配 -> 中间件鉴权/跳过 -> 处理器执行 -> SSE事件推送 -> 前端接收并持久化。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant AX as "API客户端(client.ts)"
participant RT as "路由(router/interview/api.go)"
participant MW as "中间件(middleware.go)"
participant HD as "处理器(engine.go)"
participant RESP as "统一响应(response.go)"
FE->>AX : "POST /api/mianshi/stream/start"
AX->>RT : "请求进入路由"
RT->>MW : "JWT鉴权跳过判断"
MW-->>RT : "放行或拒绝"
RT->>HD : "调用StartMianshiStream"
HD-->>RESP : "发送SSE事件"
RESP-->>AX : "事件流数据"
AX-->>FE : "事件回调/更新UI"
```

图表来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L44-L46)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/handler/interview/mianshi/engine.go](file://backend/api/handler/interview/mianshi/engine.go#L148-L160)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)

## 详细组件分析

### 前端API客户端与拦截器
- 基础配置：基地址、超时、Content-Type。
- 请求拦截器：自动注入Authorization与X-Auth-Token；对特定面试接口延长超时至3分钟；对登录/注册/登出等免鉴权接口跳过Token注入。
- 响应拦截器：统一解包后端响应结构，提取data；当code非200时抛出包装后的错误；401时清理本地token。
- 集成示例：预测服务通过apiClient封装GET /prediction/list与GET /prediction/:id。

```mermaid
flowchart TD
Start(["请求进入"]) --> CheckAuth["判断是否免鉴权接口"]
CheckAuth --> |是| AddHeaders["不添加Authorization"]
CheckAuth --> |否| InjectToken["注入Bearer Token与X-Auth-Token"]
InjectToken --> Timeout["根据URL设置超时"]
AddHeaders --> Timeout
Timeout --> Send["发送请求"]
Send --> Resp["收到响应"]
Resp --> CheckCode{"响应含code?"}
CheckCode --> |是且200| Extract["提取data字段"]
CheckCode --> |是且401| Clear["清除本地token"]
CheckCode --> |是且其他| Reject["reject错误对象"]
CheckCode --> |否| ReturnRaw["返回原始payload"]
Clear --> Reject
Extract --> End(["返回"])
Reject --> End
ReturnRaw --> End
```

图表来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L4-L10)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts#L1-L16)

### 后端路由与中间件
- 路由注册：按IDL生成，按/api前缀分组，细分/interview、/mianshi、/prediction、/resume、/user等域。
- 中间件：JWT跳过白名单覆盖登录、注册、微信登录/回调、密码找回/重置等公开接口；OPTIONS预检放行。
- 处理器：对应各域的具体业务方法，如启动面试流、提交答案、获取答题记录、预测列表/详情等。

```mermaid
graph TB
R["路由注册<br/>router/interview/api.go"] --> G1["/api/interview/*"]
R --> G2["/api/mianshi/*"]
R --> G3["/api/prediction/*"]
R --> G4["/api/resume/*"]
R --> G5["/api/user/*"]
MW["JWT跳过规则<br/>middleware.go"] --> R
```

图表来源
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)

章节来源
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)

### 统一响应与错误处理
- 统一响应结构：包含code、message、data；成功默认200，错误映射HTTP状态码。
- 错误码映射：业务code到HTTP状态码的映射，便于前端一致处理。
- 应用错误：内部AppError抽象，支持错误链追踪与HTTP状态派生。

```mermaid
classDiagram
class Response {
+int Code
+string Message
+interface Data
}
class ErrorFromErr {
+调用Error(Error)
}
class getHTTPStatusCode {
+根据业务码返回HTTP状态
}
Response <.. ErrorFromErr : "构造并返回"
ErrorFromErr --> getHTTPStatusCode : "查询映射"
```

图表来源
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/api/response/response.go](file://backend/api/response/response.go#L80-L88)
- [backend/api/response/response.go](file://backend/api/response/response.go#L90-L118)

章节来源
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/api/response/response.go](file://backend/api/response/response.go#L80-L88)
- [backend/api/response/response.go](file://backend/api/response/response.go#L90-L118)
- [backend/internal/errors/errors.go](file://backend/internal/errors/errors.go#L31-L177)

### 数据流设计模式
- 数据获取：前端通过apiClient封装具体接口；后端路由按域划分，处理器负责业务逻辑。
- 数据转换：后端统一响应结构，前端拦截器解包data；SSE事件在处理器侧生成，前端消费事件流。
- 数据缓存策略：后端提供Redis缓存接口（Set/Get/Del），可用于热点数据缓存与会话状态存储。

```mermaid
flowchart TD
A["前端请求"] --> B["Axios拦截器注入Token/超时"]
B --> C["后端路由匹配"]
C --> D["中间件JWT跳过/放行"]
D --> E["处理器执行业务逻辑"]
E --> F["统一响应封装"]
F --> G["前端拦截器解包/错误处理"]
G --> H["页面渲染/状态更新"]
E --> I["Redis缓存读写"]
```

图表来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/internal/repository/redis.go](file://backend/internal/repository/redis.go#L40-L53)

章节来源
- [backend/api/handler/interview/mianshi/engine.go](file://backend/api/handler/interview/mianshi/engine.go#L148-L200)
- [backend/internal/repository/redis.go](file://backend/internal/repository/redis.go#L40-L53)

### API服务模块实现
- 客户端封装：apiClient集中配置与拦截器，predictionService复用该客户端。
- 请求配置：基地址、超时、鉴权头注入、面试接口特殊超时。
- 响应处理：统一解包、错误抛出、401清理。

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L4-L10)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts#L1-L16)

### API集成示例

#### 用户API
- 登录：POST /api/user/login
- 注册：POST /api/user/register
- 获取资料：GET /api/user/profile

章节来源
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts#L18-L22)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L65-L69)

#### 面试API
- 启动面试流：POST /api/mianshi/stream/start
- 结束面试：POST /api/mianshi/interview/end
- 提交答案：POST /api/mianshi/answer/submit
- 获取答题记录：GET /api/interview/answer-record

章节来源
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts#L5-L15)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L23-L46)

#### 预测API
- 预测列表：GET /api/prediction/list
- 预测详情：GET /api/prediction/:id

章节来源
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts#L1-L16)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L49-L52)

### 数据格式化工具
- 日期时间格式化、数字格式化、文件大小格式化、文本截断等工具函数，便于前端展示。

章节来源
- [frontend/src/utils/format.ts](file://frontend/src/utils/format.ts#L1-L44)

### 错误处理策略
- 前端：拦截器内对401清理token；对非200响应抛出包装错误，便于上层统一处理。
- 后端：统一响应结构；错误码到HTTP状态映射；应用错误支持错误链追踪。

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [backend/api/response/response.go](file://backend/api/response/response.go#L80-L88)
- [backend/api/response/response.go](file://backend/api/response/response.go#L90-L118)
- [backend/internal/errors/errors.go](file://backend/internal/errors/errors.go#L31-L177)

### 重试机制
- 可重试错误判定：基于关键词匹配（超时、连接、网络、临时、不可用、502/503/504等）。
- 不可重试错误：认证/授权/禁止/未找到/参数无效/解析错误等。
- 适用场景：对外部模型API调用、网络不稳定场景下的容错。

章节来源
- [backend/mcp-moduel/internal/client/common.go](file://backend/mcp-moduel/internal/client/common.go#L161-L209)

## 依赖关系分析
- 前端Axios实例依赖拦截器链；预测服务依赖apiClient。
- 后端路由依赖中间件；处理器依赖统一响应；错误处理依赖应用错误类型。
- Thrift模型桥接不同服务客户端，便于跨服务调用。

```mermaid
graph LR
AX["apiClient(client.ts)"] --> PR["predictionService(prediction.ts)"]
AX --> RESP["response(response.go)"]
RT["router(interview/api.go)"] --> MW["middleware.go"]
RT --> HD["engine.go"]
RESP --> FE["前端拦截器(client.ts)"]
TH["model/interview/api.go"] --> SVC["服务客户端"]
```

图表来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts#L1-L16)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/api/model/interview/api.go](file://backend/api/model/interview/api.go#L1-L152)

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)
- [frontend/src/services/api/prediction.ts](file://frontend/src/services/api/prediction.ts#L1-L16)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L53)
- [backend/api/model/interview/api.go](file://backend/api/model/interview/api.go#L1-L152)

## 性能考量
- 超时策略：对面试评估/答题记录接口延长超时，避免短超时导致的中断。
- 缓存：利用Redis缓存热点数据，降低数据库压力；注意缓存键命名与过期策略。
- SSE事件：处理器按问题粒度推送事件，前端按事件流增量渲染，减少一次性大响应。
- 重试：对外部模型API调用启用可重试策略，结合退避算法提升稳定性。

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L24-L27)
- [backend/internal/repository/redis.go](file://backend/internal/repository/redis.go#L40-L53)
- [backend/api/handler/interview/mianshi/engine.go](file://backend/api/handler/interview/mianshi/engine.go#L148-L200)
- [backend/mcp-moduel/internal/client/common.go](file://backend/mcp-moduel/internal/client/common.go#L161-L209)

## 故障排查指南
- 401未授权：前端拦截器与后端统一响应均会处理；确认Token是否正确注入与是否过期。
- 路由未命中：检查路由注册与路径拼写；确认是否遗漏/api前缀或域分组。
- JWT跳过：确认请求路径是否在JWT跳过白名单中。
- SSE无事件：检查处理器是否正确发送事件；确认前端事件监听是否建立。
- 模型API错误：根据错误类型映射（配额不足、速率限制、上下文超限）进行提示与降级。

章节来源
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L36-L60)
- [backend/api/response/response.go](file://backend/api/response/response.go#L80-L88)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/chatApp/chat/openAi.go](file://backend/chatApp/chat/openAi.go#L84-L106)

## 结论
本文档系统化梳理了面试智能体系统的API集成与数据流：从前端Axios拦截器、后端路由与中间件，到统一响应与错误处理，再到SSE数据流与Redis缓存策略。通过明确的集成示例与最佳实践，可帮助团队快速、稳定地扩展与维护API层。

## 附录
- 鉴权Hook与状态：useAuth与useAuthStore用于管理登录态与用户信息。
- 数据格式化：format.ts提供常用格式化工具，便于统一展示风格。

章节来源
- [frontend/src/hooks/useAuth.ts](file://frontend/src/hooks/useAuth.ts#L1-L16)
- [frontend/src/store/authStore.ts](file://frontend/src/store/authStore.ts#L1-L31)
- [frontend/src/utils/format.ts](file://frontend/src/utils/format.ts#L1-L44)