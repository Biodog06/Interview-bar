# API端点设计

<cite>
**本文档引用的文件**
- [backend/api/router/register.go](file://backend/api/router/register.go)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go)
- [backend/api/handler/interview/prediction_service.go](file://backend/api/handler/interview/prediction_service.go)
- [backend/api/response/response.go](file://backend/api/response/response.go)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go)
- [backend/api/model/user/user.go](file://backend/api/model/user/user.go)
- [backend/api/model/interviews/interviews.go](file://backend/api/model/interviews/interviews.go)
- [backend/api/model/prediction/prediction.go](file://backend/api/model/prediction/prediction.go)
- [backend/config.yaml](file://backend/config.yaml)
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts)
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
本文件面向面试智能体系统的API端点设计，覆盖用户管理、面试管理、预测推荐等核心分组，并对HTTP方法、URL模式、请求参数、响应格式进行系统化文档化。同时说明API版本控制策略与向后兼容性、认证与安全、限流与缓存策略、性能优化建议以及完整的使用示例与错误处理。

## 项目结构
后端采用Hertz框架，通过IDL生成路由注册，统一响应封装，JWT中间件负责鉴权与用户上下文注入。前端通过Axios封装请求与响应拦截器，统一处理认证头、超时与错误。

```mermaid
graph TB
subgraph "前端"
FE_API_TS["frontend/src/config/api.ts"]
FE_CLIENT_TS["frontend/src/services/api/client.ts"]
end
subgraph "后端"
ROUTER_REG["backend/api/router/register.go"]
ROUTER_INT["backend/api/router/interview/api.go"]
MWS["backend/api/router/interview/middleware.go"]
RESP["backend/api/response/response.go"]
JWT["backend/internal/middleware/jwt.go"]
subgraph "处理器"
USER_H["backend/api/handler/interview/user_service.go"]
INT_H["backend/api/handler/interview/interviews_service.go"]
PRED_H["backend/api/handler/interview/prediction_service.go"]
end
subgraph "模型"
USER_M["backend/api/model/user/user.go"]
INT_M["backend/api/model/interviews/interviews.go"]
PRED_M["backend/api/model/prediction/prediction.go"]
end
end
FE_API_TS --> FE_CLIENT_TS
FE_CLIENT_TS --> ROUTER_INT
ROUTER_REG --> ROUTER_INT
ROUTER_INT --> USER_H
ROUTER_INT --> INT_H
ROUTER_INT --> PRED_H
ROUTER_INT --> MWS
MWS --> JWT
USER_H --> RESP
INT_H --> RESP
PRED_H --> RESP
USER_H --> USER_M
INT_H --> INT_M
PRED_H --> PRED_M
```

**图表来源**
- [backend/api/router/register.go](file://backend/api/router/register.go#L11-L16)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts#L1-L23)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)

**章节来源**
- [backend/api/router/register.go](file://backend/api/router/register.go#L11-L16)
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [frontend/src/config/api.ts](file://frontend/src/config/api.ts#L1-L23)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L1-L63)

## 核心组件
- 路由注册与分组：基于IDL生成的路由注册器，按/api/{group}分组，子组如/user、/interview、/mianshi、/prediction、/resume等。
- 处理器层：各业务分组对应的Handler函数，负责绑定与校验请求、调用服务层、封装统一响应。
- 统一响应：统一的响应结构体，包含code、message、data字段，便于前后端一致处理。
- 认证中间件：JWT中间件支持多种令牌来源提取（Header、X-Auth-Token、Query、Cookie），并提供跳过白名单。
- 模型定义：Thrift生成的请求/响应模型，确保前后端契约一致。

**章节来源**
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [backend/api/model/user/user.go](file://backend/api/model/user/user.go#L11-L31)
- [backend/api/model/interviews/interviews.go](file://backend/api/model/interviews/interviews.go#L11-L50)
- [backend/api/model/prediction/prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)

## 架构总览
下图展示API端点与处理器、中间件、响应封装的关系，以及前端调用路径。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant AX as "Axios客户端"
participant RT as "路由注册器"
participant MW as "JWT中间件"
participant HD as "处理器"
participant RS as "统一响应"
FE->>AX : "发起HTTP请求"
AX->>RT : "根据URL匹配路由"
RT->>MW : "执行认证中间件"
MW-->>RT : "通过/拒绝"
RT->>HD : "调用对应处理器"
HD->>HD : "绑定/校验请求参数"
HD->>RS : "封装统一响应"
RS-->>AX : "返回JSON响应"
AX-->>FE : "解析响应数据"
```

**图表来源**
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)

## 详细组件分析

### 用户管理API
- 登录
  - 方法与路径：POST /api/user/login
  - 请求参数：见模型定义
  - 响应格式：包含token与user对象
  - 认证要求：无需登录
- 注册
  - 方法与路径：POST /api/user/register
  - 请求参数：见模型定义
  - 响应格式：包含token与user对象
  - 认证要求：无需登录
- 获取个人资料
  - 方法与路径：GET /api/user/profile
  - 请求参数：空
  - 响应格式：包含用户资料
  - 认证要求：需要JWT
- 更新个人资料
  - 方法与路径：PUT /api/user/profile
  - 请求参数：见模型定义
  - 响应格式：包含更新后的用户资料
  - 认证要求：需要JWT
- 忘记密码
  - 方法与路径：POST /api/user/password/forgot
  - 请求参数：邮箱
  - 响应格式：操作结果消息
  - 认证要求：无需登录
- 重置密码
  - 方法与路径：POST /api/user/password/reset
  - 请求参数：token与新密码
  - 响应格式：操作结果消息
  - 认证要求：无需登录
- 微信登录/回调
  - 方法与路径：GET /api/user/wechat/login, GET /api/user/wechat/callback
  - 请求参数：回调参数
  - 响应格式：包含token与user对象
  - 认证要求：无需登录
- 用户模型管理
  - 创建模型：POST /api/user/create/model
  - 列表查询：GET /api/user/model/list
  - 详情查询：GET /api/user/model/details/:id
  - 更新模型：PUT /api/user/model/update/:id
  - 删除模型：DELETE /api/user/model/delete/:id
  - 检查配置：GET /api/user/model/check
  - 认证要求：需要JWT

请求参数与响应模型参考以下文件中的Thrift定义：
- 用户模型请求：[backend/api/model/user/user.go](file://backend/api/model/user/user.go#L11-L31)
- 用户模型响应：[backend/api/model/user/user.go](file://backend/api/model/user/user.go#L773-L787)

**章节来源**
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L212-L262)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L264-L322)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L44-L78)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L337-L382)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L18-L42)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L80-L123)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L125-L154)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L156-L182)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L184-L210)
- [backend/api/handler/interview/user_service.go](file://backend/api/handler/interview/user_service.go#L384-L420)

### 面试管理API
- 获取面试记录列表
  - 方法与路径：GET /api/interview/records
  - 查询参数：page、pageSize
  - 响应格式：记录数组与总数
  - 认证要求：需要JWT
- 简历上传
  - 方法与路径：POST /api/resume/upload
  - 表单参数：resume（PDF文件）
  - 响应格式：包含简历ID与消息
  - 认证要求：需要JWT
- 获取简历详情
  - 方法与路径：GET /api/resume/:resume_id
  - 路径参数：resume_id
  - 响应格式：简历信息
  - 认证要求：需要JWT
- 获取用户简历列表
  - 方法与路径：GET /api/resume/list
  - 查询参数：page、pageSize
  - 响应格式：简历数组、总数、页码与大小
  - 认证要求：需要JWT
- 获取默认简历
  - 方法与路径：GET /api/resume/default
  - 查询参数：空
  - 响应格式：默认简历信息
  - 认证要求：需要JWT
- 设置默认简历
  - 方法与路径：POST /api/resume/set-default
  - 请求参数：resume_id
  - 响应格式：操作结果消息
  - 认证要求：需要JWT
- 更新简历
  - 方法与路径：PUT /api/resume/:resume_id
  - 请求参数：fileName（可选）
  - 响应格式：操作结果消息
  - 认证要求：需要JWT
- 删除简历
  - 方法与路径：DELETE /api/resume/:resume_id
  - 路径参数：resume_id
  - 响应格式：操作结果消息
  - 认证要求：需要JWT

请求参数与响应模型参考以下文件中的Thrift定义：
- 面试结果与事件模型：[backend/api/model/interviews/interviews.go](file://backend/api/model/interviews/interviews.go#L274-L612)
- 面试事件模型：[backend/api/model/interviews/interviews.go](file://backend/api/model/interviews/interviews.go#L614-L794)

**章节来源**
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L26-L53)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L55-L92)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L164-L201)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L203-L253)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L255-L292)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L294-L323)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L325-L359)
- [backend/api/handler/interview/interviews_service.go](file://backend/api/handler/interview/interviews_service.go#L361-L390)

### 预测推荐API
- 开始预测
  - 方法与路径：POST /api/prediction/start
  - 请求参数：resume_id、prediction_type、language、job_title、difficulty、company_name（可选）
  - 响应格式：预测结果
  - 认证要求：需要JWT
- 列表查询
  - 方法与路径：GET /api/prediction/list
  - 查询参数：分页参数
  - 响应格式：预测记录列表
  - 认证要求：需要JWT
- 获取预测详情
  - 方法与路径：GET /api/prediction/:id
  - 路径参数：id
  - 响应格式：预测详情
  - 认证要求：需要JWT

请求参数与响应模型参考以下文件中的Thrift定义：
- 押题请求模型：[backend/api/model/prediction/prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)
- 押题问题详情模型：[backend/api/model/prediction/prediction.go](file://backend/api/model/prediction/prediction.go#L434-L444)

**章节来源**
- [backend/api/handler/interview/prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L17-L42)
- [backend/api/handler/interview/prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L44-L68)
- [backend/api/handler/interview/prediction_service.go](file://backend/api/handler/interview/prediction_service.go#L70-L96)

### API版本控制与向后兼容
- 版本策略：当前路由以/api作为前缀，未显式包含版本号；建议后续在/api后增加/v1、/v2等版本段，以保持向后兼容。
- 兼容性建议：
  - 新增字段采用可选方式，避免破坏既有客户端。
  - 废弃字段保留一段时间并在响应中注明deprecated。
  - 重大变更通过新增端点实现，旧端点维持可用直至迁移完成。

[本节为通用策略说明，不直接分析具体文件]

### 认证与安全
- JWT中间件支持多来源令牌提取（Authorization Bearer、X-Auth-Token、Query token、Cookie），并提供公共路由白名单跳过。
- 前端在非免认证接口中自动附加Authorization与X-Auth-Token头，提升兼容性。
- 配置项包含JWT密钥、过期时间、CORS允许域与方法等。

**章节来源**
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [backend/api/router/interview/middleware.go](file://backend/api/router/interview/middleware.go#L13-L36)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L13-L33)
- [backend/config.yaml](file://backend/config.yaml#L39-L49)

### 统一响应与错误处理
- 统一响应结构：code、message、data。
- 错误映射：根据业务错误码映射到标准HTTP状态码。
- 常见错误：400（参数错误）、401（未授权/令牌无效）、403（禁止）、404（未找到）、500（服务器内部错误）等。

**章节来源**
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)

## 依赖关系分析

```mermaid
graph LR
ROUTER["路由注册器"] --> HANDLER_USER["用户处理器"]
ROUTER --> HANDLER_INT["面试处理器"]
ROUTER --> HANDLER_PRED["预测处理器"]
HANDLER_USER --> RESP["统一响应"]
HANDLER_INT --> RESP
HANDLER_PRED --> RESP
ROUTER --> MWS["中间件"]
MWS --> JWT["JWT中间件"]
HANDLER_USER --> MODEL_USER["用户模型"]
HANDLER_INT --> MODEL_INT["面试模型"]
HANDLER_PRED --> MODEL_PRED["预测模型"]
```

**图表来源**
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [backend/api/model/user/user.go](file://backend/api/model/user/user.go#L11-L31)
- [backend/api/model/interviews/interviews.go](file://backend/api/model/interviews/interviews.go#L274-L612)
- [backend/api/model/prediction/prediction.go](file://backend/api/model/prediction/prediction.go#L11-L24)

**章节来源**
- [backend/api/router/interview/api.go](file://backend/api/router/interview/api.go#L17-L104)
- [backend/api/response/response.go](file://backend/api/response/response.go#L13-L119)
- [backend/internal/middleware/jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)

## 性能考虑
- 限流策略：建议在网关或中间件层引入基于IP/用户ID的限流，防止滥用；可结合Redis实现。
- 缓存策略：对只读接口（如简历列表、预测详情）使用缓存，设置合理TTL；对写操作采用Cache-Aside并确保一致性。
- 超时与并发：根据配置调整Hertz读写超时；对耗时操作（如简历解析、预测）异步化并返回任务ID，前端轮询或使用SSE推送。
- 前端优化：对高频接口合并请求、减少不必要的重渲染；对大响应进行分页与懒加载。

[本节提供通用性能建议，不直接分析具体文件]

## 故障排查指南
- 401未授权
  - 检查Authorization头格式是否为Bearer {token}，确认令牌未过期。
  - 确认中间件白名单是否正确配置。
- 403禁止访问
  - 检查用户权限与角色，确认接口需要的权限级别。
- 404未找到
  - 检查URL拼写与路径参数是否正确。
- 500服务器错误
  - 查看服务日志定位异常；确认数据库连接、Redis连接与外部服务可用性。
- 前端错误处理
  - Axios拦截器中对401自动清除本地token；对业务错误码进行提示与引导。

**章节来源**
- [backend/api/response/response.go](file://backend/api/response/response.go#L55-L88)
- [frontend/src/services/api/client.ts](file://frontend/src/services/api/client.ts#L35-L60)

## 结论
本文档系统梳理了面试智能体系统的API端点设计，明确了各分组的HTTP方法、URL模式、请求参数与响应格式，并给出了认证、错误处理、版本控制与性能优化建议。建议后续引入明确的API版本号与更完善的限流/缓存策略，以支撑更大规模的生产环境。

## 附录

### API使用示例（概念性）
- 登录获取token
  - POST /api/user/login
  - 请求体：邮箱与密码
  - 成功后保存token于本地存储
- 获取个人资料
  - GET /api/user/profile
  - 请求头：Authorization: Bearer {token}
- 开始预测
  - POST /api/prediction/start
  - 请求体：简历ID、岗位类型、语言、难度等
  - 返回预测任务ID或直接结果

[本节为概念性示例，不直接分析具体文件]