# API接口文档

<cite>
**本文档引用的文件**
- [go-eino-interview-agent/backend/api/router/register.go](file://go-eino-interview-agent/backend/api/router/register.go)
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go)
- [go-eino-interview-agent/backend/api/router/interview/middleware.go](file://go-eino-interview-agent/backend/api/router/interview/middleware.go)
- [go-eino-interview-agent/backend/api/handler/interview/user_service.go](file://go-eino-interview-agent/backend/api/handler/interview/user_service.go)
- [go-eino-interview-agent/backend/api/handler/interview/interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go)
- [go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go)
- [go-eino-interview-agent/backend/api/handler/interview/prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go)
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go)
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go)
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml)
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts)
- [go-eino-interview-agent/backend/api/model/user/user.go](file://go-eino-interview-agent/backend/api/model/user/user.go)
- [go-eino-interview-agent/backend/api/model/interviews/interviews.go](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go)
- [go-eino-interview-agent/backend/api/model/mianshi/mianshi.go](file://go-eino-interview-agent/backend/api/model/mianshi/mianshi.go)
- [go-eino-interview-agent/backend/api/model/prediction/prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go)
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
本文件为面试智能体系统的完整API接口文档，覆盖用户管理、面试管理、简历管理、预测推荐四大模块的RESTful接口设计与实现细节。文档遵循HTTP方法与URL模式规范，明确认证方式、参数规范、返回值定义、错误处理策略，并提供API调用示例、SDK使用指南与客户端集成方案。同时说明API版本控制、速率限制、安全考虑、错误状态码说明、调试工具使用与性能优化建议。

## 项目结构
后端基于Hertz框架，采用路由注册与中间件机制组织API；前端通过Next.js配置统一API基础路径，便于跨域与代理转发。配置文件集中管理服务、数据库、Redis、安全与第三方服务参数。

```mermaid
graph TB
subgraph "后端"
R["路由注册<br/>router/register.go"]
IR["面试路由组<br/>router/interview/api.go"]
MW["JWT中间件<br/>internal/middleware/jwt.go"]
RESP["统一响应封装<br/>api/response/response.go"]
US["用户服务处理器<br/>handler/interview/user_service.go"]
IS["面试服务处理器<br/>handler/interview/interviews_service.go"]
MS["面试引擎处理器<br/>handler/interview/mianshi_service.go"]
PS["预测服务处理器<br/>handler/interview/prediction_service.go"]
CFG["配置文件<br/>config.yaml"]
end
subgraph "前端"
FE_CFG["API配置<br/>frontend/src/config/api.ts"]
end
R --> IR
IR --> MW
IR --> RESP
IR --> US
IR --> IS
IR --> MS
IR --> PS
FE_CFG --> IR
CFG --> MW
```

**图表来源**
- [go-eino-interview-agent/backend/api/router/register.go](file://go-eino-interview-agent/backend/api/router/register.go#L11-L15)
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L32-L78)
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L13-L53)
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts#L1-L23)

**章节来源**
- [go-eino-interview-agent/backend/api/router/register.go](file://go-eino-interview-agent/backend/api/router/register.go#L11-L15)
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml#L1-L129)
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts#L1-L23)

## 核心组件
- 路由注册与分组：通过IDL生成的路由文件按模块分组，统一挂载至根路径。
- 中间件体系：JWT认证中间件负责令牌提取、校验与用户上下文注入；路由白名单配置公共接口。
- 统一响应：封装标准响应结构，自动映射业务码到HTTP状态码。
- 服务处理器：各模块处理器绑定路由，执行业务逻辑并返回统一响应。
- 配置中心：集中管理服务、数据库、Redis、CORS、JWT等配置项。

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/middleware.go](file://go-eino-interview-agent/backend/api/router/interview/middleware.go#L13-L36)
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L32-L78)
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L13-L53)

## 架构总览
系统采用前后端分离架构，后端提供RESTful API，前端通过统一基础路径调用。JWT用于认证，CORS允许跨域访问，配置文件集中管理密钥与第三方服务。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Front as "前端应用"
participant API as "后端API"
participant JWT as "JWT中间件"
participant Handler as "处理器"
participant Resp as "统一响应"
Client->>Front : "发起请求"
Front->>API : "携带Authorization头"
API->>JWT : "校验令牌"
JWT-->>API : "注入用户上下文"
API->>Handler : "路由匹配并调用"
Handler-->>Resp : "构造响应"
Resp-->>Front : "返回JSON响应"
Front-->>Client : "展示结果"
```

**图表来源**
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L32-L78)
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L29-L53)

## 详细组件分析

### 用户管理API
- 登录
  - 方法与路径：POST /api/user/login
  - 请求体：用户名/邮箱与密码
  - 响应：包含token与用户信息
  - 认证：无需登录（白名单）
- 注册
  - 方法与路径：POST /api/user/register
  - 请求体：注册信息
  - 响应：包含token与用户信息
  - 认证：无需登录（白名单）
- 获取个人资料
  - 方法与路径：GET /api/user/profile
  - 请求体：空
  - 响应：用户资料
  - 认证：需要JWT
- 更新个人资料
  - 方法与路径：PUT /api/user/profile
  - 请求体：更新字段
  - 响应：更新后的资料
  - 认证：需要JWT
- 忘记密码
  - 方法与路径：POST /api/user/password/forgot
  - 请求体：邮箱
  - 响应：发送重置邮件提示
  - 认证：无需登录（白名单）
- 重置密码
  - 方法与路径：POST /api/user/password/reset
  - 请求体：token与新密码
  - 响应：重置成功提示
  - 认证：无需登录（白名单）
- 微信登录
  - 方法与路径：GET /api/user/wechat/login
  - 响应：微信登录链接
  - 认证：无需登录（白名单）
- 微信回调
  - 方法与路径：GET /api/user/wechat/callback
  - 查询参数：code等
  - 响应：token与用户信息
  - 认证：无需登录（白名单）

参数与返回值定义参考用户模型定义文件。

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L65-L100)
- [go-eino-interview-agent/backend/api/handler/interview/user_service.go](file://go-eino-interview-agent/backend/api/handler/interview/user_service.go#L212-L382)
- [go-eino-interview-agent/backend/api/router/interview/middleware.go](file://go-eino-interview-agent/backend/api/router/interview/middleware.go#L13-L36)
- [go-eino-interview-agent/backend/api/model/user/user.go](file://go-eino-interview-agent/backend/api/model/user/user.go#L11-L156)

### 面试管理API
- 启动面试流（SSE）
  - 方法与路径：POST /api/mianshi/stream/start
  - 请求体：面试类型、难度、领域、职位、公司、简历ID等
  - 响应：SSE流，事件类型包括session_id、start、question、done等
  - 认证：需要JWT
- 提交答案
  - 方法与路径：POST /api/mianshi/answer/submit
  - 请求体：session_id、answer或动作（quit/continue）
  - 响应：接收状态与问题索引
  - 认证：需要JWT
- 获取会话信息
  - 方法与路径：GET /api/mianshi/session/info
  - 查询参数：session_id
  - 响应：会话状态、计时与统计
  - 认证：需要JWT
- 结束面试
  - 方法与路径：POST /api/mianshi/interview/end
  - 请求体：session_id
  - 响应：时长、结束时间、题目统计
  - 认证：需要JWT
- 获取面试评估
  - 方法与路径：GET /api/mianshi/evaluation
  - 查询参数：report_id
  - 响应：评估报告
  - 认证：需要JWT
- 获取答题记录
  - 方法与路径：GET /api/mianshi/answer-record
  - 查询参数：report_id
  - 响应：答题记录
  - 认证：需要JWT
- 获取面试记录
  - 方法与路径：GET /api/interview/records
  - 查询参数：page、page_size
  - 响应：面试记录列表与总数
  - 认证：需要JWT

SSE事件结构与问题数据结构详见模型定义文件。

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L23-L47)
- [go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi_service.go#L25-L300)
- [go-eino-interview-agent/backend/api/handler/interview/interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L26-L53)
- [go-eino-interview-agent/backend/api/model/mianshi/mianshi.go](file://go-eino-interview-agent/backend/api/model/mianshi/mianshi.go#L11-L191)
- [go-eino-interview-agent/backend/api/model/interviews/interviews.go](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go#L11-L141)

### 简历管理API
- 上传简历（PDF）
  - 方法与路径：POST /api/resume/upload
  - 表单字段：resume（文件）
  - 响应：简历ID与消息
  - 认证：需要JWT
- 获取默认简历
  - 方法与路径：GET /api/resume/default
  - 请求体：空
  - 响应：默认简历信息
  - 认证：需要JWT
- 获取简历列表
  - 方法与路径：GET /api/resume/list
  - 查询参数：page、page_size
  - 响应：简历列表与总数
  - 认证：需要JWT
- 获取指定简历
  - 方法与路径：GET /api/resume/:resume_id
  - 路径参数：resume_id
  - 响应：简历详情
  - 认证：需要JWT
- 更新简历
  - 方法与路径：PUT /api/resume/:resume_id
  - 路径参数：resume_id
  - 请求体：fileName等
  - 响应：更新成功消息
  - 认证：需要JWT
- 删除简历
  - 方法与路径：DELETE /api/resume/:resume_id
  - 路径参数：resume_id
  - 响应：删除成功消息
  - 认证：需要JWT
- 设置默认简历
  - 方法与路径：POST /api/resume/set-default
  - 请求体：resume_id
  - 响应：设置成功消息
  - 认证：需要JWT

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L54-L63)
- [go-eino-interview-agent/backend/api/handler/interview/interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L390)

### 预测推荐API
- 开始预测
  - 方法与路径：POST /api/prediction/start
  - 请求体：resume_id、prediction_type、language、job_title、difficulty、company_name（可选）
  - 响应：预测结果
  - 认证：需要JWT
- 获取预测列表
  - 方法与路径：GET /api/prediction/list
  - 查询参数：分页参数
  - 响应：预测记录列表
  - 认证：需要JWT
- 获取预测详情
  - 方法与路径：GET /api/prediction/:id
  - 路径参数：id
  - 响应：预测详情
  - 认证：需要JWT

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L48-L53)
- [go-eino-interview-agent/backend/api/handler/interview/prediction_service.go](file://go-eino-interview-agent/backend/api/handler/interview/prediction_service.go#L17-L96)
- [go-eino-interview-agent/backend/api/model/prediction/prediction.go](file://go-eino-interview-agent/backend/api/model/prediction/prediction.go#L11-L80)

### 认证与安全
- 认证方式：JWT（Authorization: Bearer {token}），支持从Header、查询参数、Cookie提取。
- 白名单：登录、注册、忘记密码、重置密码、微信登录、微信回调等无需认证。
- CORS：允许跨域，配置允许的方法与头部。
- 密钥与过期：JWT密钥与过期时间在配置文件中设置。

**章节来源**
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L32-L78)
- [go-eino-interview-agent/backend/api/router/interview/middleware.go](file://go-eino-interview-agent/backend/api/router/interview/middleware.go#L13-L36)
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml#L39-L49)

### 参数规范与返回值定义
- 统一响应结构：code、message、data
- HTTP状态码映射：根据业务码映射到标准HTTP状态码
- 请求体绑定与校验：处理器内使用BindAndValidate进行参数绑定与校验
- 文件上传：简历上传仅支持PDF，限制大小与类型

**章节来源**
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L13-L118)
- [go-eino-interview-agent/backend/api/handler/interview/interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L94-L162)

### 错误处理策略
- 400：请求参数无效
- 401：未授权（令牌缺失、格式错误、失效）
- 403：禁止访问
- 404：资源不存在
- 500：服务器内部错误
- 自定义错误：根据业务错误映射HTTP状态码

**章节来源**
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L55-L88)

### API调用示例与SDK使用
- 前端基础路径：NEXT_PUBLIC_API_BASE_URL，默认为相对路径 /api
- 示例端点：
  - 启动面试流：POST /api/mianshi/stream/start
  - 结束面试：POST /api/mianshi/interview/end
  - 提交答案：POST /api/mianshi/answer/submit
  - 获取答题记录：GET /api/interview/answer-record
  - 登录：POST /api/user/login
  - 注册：POST /api/user/register
  - 获取个人资料：GET /api/user/profile

**章节来源**
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts#L1-L23)

### 客户端集成方案
- 基础路径配置：通过环境变量NEXT_PUBLIC_API_BASE_URL设置
- 跨域配置：CORS允许Origin、Content-Type、Authorization等头部
- 认证头：在每次请求中添加Authorization: Bearer {token}
- SSE处理：面试流采用Server-Sent Events，需在浏览器端正确处理事件流

**章节来源**
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts#L1-L23)
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml#L43-L48)

### API版本控制、速率限制与安全
- 版本控制：当前路由未体现版本号，建议在URL中加入/v1、/v2等前缀以支持多版本并行
- 速率限制：当前未实现显式限流，建议在网关或中间件层引入限流策略（如基于IP或用户ID）
- 安全：JWT密钥与过期时间在配置文件中管理；建议定期轮换密钥并启用HTTPS

**章节来源**
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml#L40-L42)

## 依赖关系分析

```mermaid
graph TB
A["路由注册<br/>router/register.go"] --> B["面试路由组<br/>router/interview/api.go"]
B --> C["JWT中间件<br/>internal/middleware/jwt.go"]
B --> D["统一响应<br/>api/response/response.go"]
B --> E["用户处理器<br/>handler/interview/user_service.go"]
B --> F["面试处理器<br/>handler/interview/interviews_service.go"]
B --> G["面试引擎处理器<br/>handler/interview/mianshi_service.go"]
B --> H["预测处理器<br/>handler/interview/prediction_service.go"]
I["前端API配置<br/>frontend/src/config/api.ts"] --> B
J["配置文件<br/>config.yaml"] --> C
```

**图表来源**
- [go-eino-interview-agent/backend/api/router/register.go](file://go-eino-interview-agent/backend/api/router/register.go#L11-L15)
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L32-L78)
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L13-L53)
- [go-eino-interview-agent/frontend/src/config/api.ts](file://go-eino-interview-agent/frontend/src/config/api.ts#L1-L23)

**章节来源**
- [go-eino-interview-agent/backend/api/router/interview/api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L103)

## 性能考虑
- SSE流：面试过程采用SSE推送，注意浏览器端连接复用与断线重连策略
- 文件上传：限制PDF大小与类型，避免过大文件影响性能
- 缓存：结合Redis缓存热点数据（如用户模型配置）
- 日志：合理设置日志级别与路径，避免IO瓶颈
- 超时：Hertz框架读写超时与空闲超时已在配置中设置

**章节来源**
- [go-eino-interview-agent/backend/config.yaml](file://go-eino-interview-agent/backend/config.yaml#L24-L31)

## 故障排查指南
- 认证失败：检查Authorization头格式与令牌有效性
- 参数错误：确认请求体字段与类型，查看400错误详情
- 资源不存在：确认ID与权限，检查404错误
- 服务器错误：查看500错误堆栈，定位具体处理器与服务

**章节来源**
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L55-L88)
- [go-eino-interview-agent/backend/internal/middleware/jwt.go](file://go-eino-interview-agent/backend/internal/middleware/jwt.go#L186-L214)

## 结论
本API文档系统性地梳理了面试智能体系统的用户管理、面试管理、简历管理与预测推荐四大模块的接口设计与实现要点。通过JWT认证、统一响应与中间件体系，确保了接口的一致性与安全性。建议后续引入版本控制与速率限制，并持续优化SSE与文件上传的性能体验。

## 附录

### API端点一览
- 用户管理
  - POST /api/user/login
  - POST /api/user/register
  - GET /api/user/profile
  - PUT /api/user/profile
  - POST /api/user/password/forgot
  - POST /api/user/password/reset
  - GET /api/user/wechat/login
  - GET /api/user/wechat/callback
- 面试管理
  - POST /api/mianshi/stream/start
  - POST /api/mianshi/answer/submit
  - GET /api/mianshi/session/info
  - POST /api/mianshi/interview/end
  - GET /api/mianshi/evaluation
  - GET /api/mianshi/answer-record
  - GET /api/interview/records
- 简历管理
  - POST /api/resume/upload
  - GET /api/resume/default
  - GET /api/resume/list
  - GET /api/resume/:resume_id
  - PUT /api/resume/:resume_id
  - DELETE /api/resume/:resume_id
  - POST /api/resume/set-default
- 预测推荐
  - POST /api/prediction/start
  - GET /api/prediction/list
  - GET /api/prediction/:id

### 错误状态码说明
- 200：成功
- 400：请求参数无效
- 401：未授权
- 403：禁止访问
- 404：资源不存在
- 500：服务器内部错误

**章节来源**
- [go-eino-interview-agent/backend/api/response/response.go](file://go-eino-interview-agent/backend/api/response/response.go#L90-L118)