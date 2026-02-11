# 用户管理API

<cite>
**本文档引用的文件**
- [user.thrift](file://backend/idl/user/user.thrift)
- [user_service.go](file://backend/api/handler/interview/user_service.go)
- [jwt.go](file://backend/internal/middleware/jwt.go)
- [response.go](file://backend/api/response/response.go)
- [user.go](file://backend/internal/model/user.go)
- [user_model.go](file://backend/internal/model/user_model.go)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go)
- [user_password.go](file://backend/internal/service/user/impl/user_password.go)
- [config.go](file://backend/internal/config/config.go)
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

## 简介
本文件为用户管理API的权威技术文档，覆盖用户注册、登录、个人信息管理、密码重置、模型管理等全部用户相关接口。文档详细说明每个端点的HTTP方法、URL路径、请求参数、响应格式与错误码；阐述JWT认证机制、权限校验与安全考虑；提供完整的请求/响应示例与常见使用场景；解释用户数据模型与字段约束。

## 项目结构
用户管理API采用IDL驱动的后端架构，通过Thrift IDL定义接口契约，Hertz生成路由与处理器，服务层实现业务逻辑，中间件负责认证与权限，统一响应封装错误码与消息。

```mermaid
graph TB
subgraph "接口层"
THRIFT["Thrift IDL<br/>user.thrift"]
ROUTER["Hertz路由<br/>register.go"]
HANDLER["处理器<br/>user_service.go"]
end
subgraph "服务层"
USVC["用户服务<br/>user_impl.go"]
MSVC["模型服务<br/>user_model_impl.go"]
end
subgraph "中间件"
JWT["JWT中间件<br/>jwt.go"]
end
subgraph "数据层"
MODEL_USER["用户模型<br/>user.go"]
MODEL_MODEL["用户模型表<br/>user_model.go"]
end
subgraph "配置与响应"
CONFIG["配置<br/>config.go"]
RESP["统一响应<br/>response.go"]
end
THRIFT --> ROUTER --> HANDLER
HANDLER --> JWT
HANDLER --> USVC
HANDLER --> MSVC
USVC --> MODEL_USER
MSVC --> MODEL_MODEL
JWT --> CONFIG
HANDLER --> RESP
```

**图表来源**
- [user.thrift](file://backend/idl/user/user.thrift#L218-L315)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L1-L420)
- [jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L34-L93)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L20-L89)
- [user.go](file://backend/internal/model/user.go#L12-L28)
- [user_model.go](file://backend/internal/model/user_model.go#L33-L52)
- [config.go](file://backend/internal/config/config.go#L113-L118)
- [response.go](file://backend/api/response/response.go#L13-L118)

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L1-L316)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L1-L420)
- [jwt.go](file://backend/internal/middleware/jwt.go#L1-L215)
- [response.go](file://backend/api/response/response.go#L1-L119)
- [user.go](file://backend/internal/model/user.go#L1-L116)
- [user_model.go](file://backend/internal/model/user_model.go#L1-L243)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L1-L365)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L1-L225)
- [user_password.go](file://backend/internal/service/user/impl/user_password.go#L1-L97)
- [config.go](file://backend/internal/config/config.go#L1-L269)

## 核心组件
- 接口定义（Thrift IDL）：定义所有用户相关请求/响应结构与服务方法、路由路径。
- 处理器（Handler）：绑定请求、参数校验、调用服务层、封装统一响应。
- 服务层（User/Model）：实现业务逻辑（注册/登录/密码重置/模型增删改查等）。
- 中间件（JWT）：鉴权、提取用户信息、设置上下文。
- 数据模型（GORM）：用户与用户模型表结构及DAO方法。
- 统一响应（Response）：标准化HTTP状态码与业务码映射。

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L131-L315)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L18-L420)
- [jwt.go](file://backend/internal/middleware/jwt.go#L32-L184)
- [user.go](file://backend/internal/model/user.go#L12-L116)
- [user_model.go](file://backend/internal/model/user_model.go#L33-L243)
- [response.go](file://backend/api/response/response.go#L13-L118)

## 架构总览
用户管理API遵循“IDL → 路由 → 处理器 → 服务 → 数据层”的清晰分层，JWT中间件贯穿所有受保护接口，统一响应模块负责错误码与消息封装。

```mermaid
sequenceDiagram
participant C as "客户端"
participant H as "处理器<br/>user_service.go"
participant M as "JWT中间件<br/>jwt.go"
participant S as "服务层<br/>user_impl.go / user_model_impl.go"
participant D as "数据层<br/>user.go / user_model.go"
participant R as "响应封装<br/>response.go"
C->>H : "HTTP请求"
H->>M : "鉴权Authorization/Bearer"
M-->>H : "注入用户ID/角色"
H->>S : "调用业务方法"
S->>D : "数据库操作"
D-->>S : "返回结果"
S-->>H : "业务结果"
H->>R : "封装统一响应"
R-->>C : "JSON响应"
```

**图表来源**
- [user_service.go](file://backend/api/handler/interview/user_service.go#L214-L262)
- [jwt.go](file://backend/internal/middleware/jwt.go#L32-L78)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L34-L93)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L20-L89)
- [user.go](file://backend/internal/model/user.go#L35-L116)
- [user_model.go](file://backend/internal/model/user_model.go#L60-L243)
- [response.go](file://backend/api/response/response.go#L29-L88)

## 详细组件分析

### 用户认证与资料接口

#### 1) 用户注册
- 方法与路径：POST /api/user/register
- 请求体字段：
  - username: string（必填）
  - email: string（必填）
  - password: string（必填）
- 响应字段：
  - token: string
  - user: UserProfile
- 错误码：
  - 400: 参数校验失败
  - 500: 服务器内部错误（如用户名/邮箱重复、数据库异常）

```mermaid
sequenceDiagram
participant C as "客户端"
participant H as "Register处理器"
participant S as "UserServer"
participant D as "UserDao"
participant J as "JWT中间件"
C->>H : "POST /api/user/register"
H->>S : "Register(req)"
S->>D : "FindByUsernameOrEmail"
D-->>S : "去重检查"
S->>S : "HashPassword"
S->>D : "Create(User)"
S->>J : "GenerateToken"
S-->>H : "LoginResponse"
H-->>C : "统一响应"
```

**图表来源**
- [user_service.go](file://backend/api/handler/interview/user_service.go#L212-L236)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L34-L65)
- [user.go](file://backend/internal/model/user.go#L35-L41)
- [jwt.go](file://backend/internal/middleware/jwt.go#L80-L113)

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L131-L136)
- [user.thrift](file://backend/idl/user/user.thrift#L138-L162)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L212-L236)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L34-L65)

#### 2) 用户登录
- 方法与路径：POST /api/user/login
- 请求体字段：
  - email: string（必填）
  - password: string（必填）
- 响应字段：
  - token: string
  - user: UserProfile
- 错误码：
  - 400: 参数校验失败
  - 500: 用户不存在/密码错误/服务器异常

```mermaid
sequenceDiagram
participant C as "客户端"
participant H as "Login处理器"
participant S as "UserServer"
participant D as "UserDao"
participant J as "JWT中间件"
C->>H : "POST /api/user/login"
H->>S : "Login(req)"
S->>D : "FindByEmail"
D-->>S : "用户记录"
S->>S : "CheckPasswordHash"
S->>J : "GenerateToken"
S-->>H : "LoginResponse"
H-->>C : "统一响应"
```

**图表来源**
- [user_service.go](file://backend/api/handler/interview/user_service.go#L238-L262)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L67-L93)
- [user.go](file://backend/internal/model/user.go#L58-L71)
- [jwt.go](file://backend/internal/middleware/jwt.go#L80-L113)

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L138-L142)
- [user.thrift](file://backend/idl/user/user.thrift#L158-L162)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L238-L262)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L67-L93)

#### 3) 获取用户资料
- 方法与路径：GET /api/user/profile
- 请求体：空
- 鉴权：需要Bearer Token
- 响应字段：
  - data: UserProfile
- 错误码：
  - 401: 未授权
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L164-L170)
- [user.thrift](file://backend/idl/user/user.thrift#L144-L156)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L264-L292)
- [jwt.go](file://backend/internal/middleware/jwt.go#L136-L143)

#### 4) 更新用户资料
- 方法与路径：PUT /api/user/profile
- 请求体字段：
  - username: string（可选）
  - email: string（可选）
- 鉴权：需要Bearer Token
- 响应字段：
  - data: UserProfile
- 错误码：
  - 401: 未授权
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L172-L181)
- [user.thrift](file://backend/idl/user/user.thrift#L144-L156)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L294-L322)
- [jwt.go](file://backend/internal/middleware/jwt.go#L136-L143)

#### 5) 微信登录二维码
- 方法与路径：GET /api/user/wechat/login
- 请求体：空
- 响应字段：
  - login_url: string
- 错误码：
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L183-L186)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L337-L356)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L119-L129)
- [config.go](file://backend/internal/config/config.go#L42-L47)

#### 6) 微信登录回调
- 方法与路径：GET /api/user/wechat/callback?code=xxx&state=xxx
- 请求参数：
  - code: string（必填）
  - state: string（可选）
- 响应字段：
  - token: string
  - user: UserProfile
- 错误码：
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L188-L192)
- [user.thrift](file://backend/idl/user/user.thrift#L158-L162)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L358-L382)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L131-L157)

#### 7) 忘记密码
- 方法与路径：POST /api/user/password/forgot
- 请求体字段：
  - email: string（必填）
- 响应：空对象
- 错误码：
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L194-L197)
- [user.thrift](file://backend/idl/user/user.thrift#L199-L200)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L44-L60)
- [user_password.go](file://backend/internal/service/user/impl/user_password.go#L20-L58)

#### 8) 重置密码
- 方法与路径：POST /api/user/password/reset
- 请求体字段：
  - token: string（必填）
  - password: string（必填）
  - confirm_password: string（必填）
- 响应：空对象
- 错误码：
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L202-L207)
- [user.thrift](file://backend/idl/user/user.thrift#L209-L210)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L62-L78)
- [user_password.go](file://backend/internal/service/user/impl/user_password.go#L60-L97)

### 用户模型管理接口

#### 9) 创建用户模型
- 方法与路径：POST /api/user/create/model
- 请求体字段：
  - name: string（必填）
  - model_key: string（必填）
  - protocol: string（必填）
  - base_url: string（必填）
  - api_key: string（必填）
  - provider_name: string（必填）
  - meta_id: int64（可选）
  - default_params: string（JSON，可选）
  - config_json: string（JSON，可选）
  - scope: int32（默认7，可选）
  - status: int32（默认1，可选）
  - is_default: int32（0/1，可选）
- 鉴权：需要Bearer Token
- 响应字段：
  - state: string（success/fail）
- 错误码：
  - 401: 未授权
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L5-L19)
- [user.thrift](file://backend/idl/user/user.thrift#L218-L224)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L18-L42)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L20-L89)

#### 10) 获取用户模型列表
- 方法与路径：GET /api/user/model/list
- 查询参数：
  - status: int32（可选）
  - scope: int32（可选）
  - protocol: string（可选）
  - provider_name: string（可选）
  - keyword: string（可选）
  - page: int32（默认1，可选）
  - size: int32（默认10，最大100，可选）
- 鉴权：需要Bearer Token
- 响应字段：
  - list: UserModelItem[]
  - total: int64
  - page: int32
  - size: int32
- 错误码：
  - 401: 未授权
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L28-L37)
- [user.thrift](file://backend/idl/user/user.thrift#L59-L65)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L80-L123)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L91-L108)

#### 11) 获取用户模型详情
- 方法与路径：GET /api/user/model/details/{id}
- 路径参数：
  - id: int64（必填）
- 鉴权：需要Bearer Token
- 响应字段：
  - data: UserModelDetail
- 错误码：
  - 401: 未授权
  - 404: 模型不存在
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L69-L72)
- [user.thrift](file://backend/idl/user/user.thrift#L74-L92)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L125-L154)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L110-L115)

#### 12) 更新用户模型
- 方法与路径：PUT /api/user/model/update/{id}
- 路径参数：
  - id: int64（必填）
- 请求体字段：
  - name: string（必填）
  - model_key: string（必填）
  - protocol: string（必填）
  - base_url: string（必填）
  - api_key: string（可选，不传则不更新密钥）
  - provider_name: string（必填）
  - meta_id: int64（可选）
  - default_params: string（JSON，可选）
  - config_json: string（JSON，可选）
  - scope: int32（可选）
  - status: int32（可选）
  - is_default: int32（0/1，可选）
- 鉴权：需要Bearer Token
- 响应：空对象
- 错误码：
  - 401: 未授权
  - 404: 模型不存在
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L101-L116)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L156-L182)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L117-L199)

#### 13) 删除用户模型
- 方法与路径：DELETE /api/user/model/delete/{id}
- 路径参数：
  - id: int64（必填）
- 鉴权：需要Bearer Token
- 响应：空对象
- 错误码：
  - 401: 未授权
  - 404: 模型不存在
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L125-L127)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L184-L210)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L201-L206)

#### 14) 检查用户是否配置了模型
- 方法与路径：GET /api/user/model/check
- 请求体：空
- 鉴权：需要Bearer Token
- 响应字段：
  - configured: bool
- 错误码：
  - 401: 未授权
  - 500: 服务器内部错误

**章节来源**
- [user.thrift](file://backend/idl/user/user.thrift#L212-L215)
- [user_service.go](file://backend/api/handler/interview/user_service.go#L384-L419)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L208-L224)

### 数据模型与字段约束

#### 用户模型（user）
- 字段与约束：
  - id: 主键
  - username: 唯一、长度限制、非空
  - email: 唯一、长度限制、非空
  - password_hash: 长度限制、非空
  - role: 角色，默认"user"
  - wechat_open_id: 唯一、长度限制（可空）
  - wechat_union_id: 唯一、长度限制（可空）
  - nickname: 长度限制（可空）
  - avatar: 长度限制（可空）
  - created_at/updated_at/deleted_at: 时间戳与软删除

**章节来源**
- [user.go](file://backend/internal/model/user.go#L12-L28)

#### 用户模型表（user_model）
- 字段与约束：
  - id: 主键
  - user_id: 索引、非空
  - name: 显示名称（用户维度唯一）、非空
  - model_key: 模型标识、非空
  - protocol: 协议类型、非空
  - base_url: API基础地址、非空
  - api_key_encrypted: 加密后的API密钥、非空
  - config_json: JSON配置（可空）
  - secret_hint: 密钥脱敏提示（可空）
  - provider_name: 提供商名称、非空
  - meta_id: 关联全局model_meta.id（可空）
  - default_params: 默认参数（JSON，可空）
  - scope: 使用范围（位掩码，默认7）、非空
  - status: 状态（0=禁用,1=启用，默认1）、非空
  - is_default: 是否默认（0/1，默认0）、非空
  - created_at/updated_at: 毫秒时间戳
  - deleted: 删除状态（0/1，默认0）、非空

**章节来源**
- [user_model.go](file://backend/internal/model/user_model.go#L33-L52)

### JWT认证机制与安全考虑
- 认证方式：HTTP头 Authorization: Bearer {token}，支持X-Auth-Token、查询参数token、Cookie token备选。
- 令牌签发：HS256算法，包含用户ID、用户名、角色与标准声明（过期时间、签发时间等）。
- 中间件职责：提取与校验令牌，注入用户上下文（user_id/username/role）。
- 安全建议：
  - 生产环境务必设置强JWT密钥与合理过期时间。
  - HTTPS传输，避免令牌泄露。
  - 对敏感接口（模型管理、密码重置）严格鉴权。
  - 密钥存储采用加密与最小暴露原则。

**章节来源**
- [jwt.go](file://backend/internal/middleware/jwt.go#L32-L184)
- [config.go](file://backend/internal/config/config.go#L113-L118)

### 统一响应与错误码
- 统一响应结构：code（业务码）、message（消息）、data（数据）。
- HTTP状态码映射：根据业务码映射到标准HTTP状态码。
- 常见错误码：
  - 400: 参数校验失败
  - 401: 未授权/令牌无效
  - 403: 禁止访问
  - 404: 资源不存在
  - 500: 服务器内部错误

**章节来源**
- [response.go](file://backend/api/response/response.go#L13-L118)

## 依赖关系分析

```mermaid
classDiagram
class Handler {
+Register()
+Login()
+GetProfile()
+UpdateProfile()
+WechatLogin()
+WechatCallback()
+ForgotPassword()
+ResetPassword()
+CreateUserModel()
+ListUserModels()
+GetUserModel()
+UpdateUserModel()
+DeleteUserModel()
+CheckUserModelConfigured()
}
class UserServer {
+Register()
+Login()
+GetProfile()
+UpdateProfile()
+WechatLogin()
+WechatCallback()
+ForgotPassword()
+ResetPassword()
}
class UserModelServer {
+CreateUserModel()
+ListUserModels()
+UserModelDetail()
+UpdateUserModel()
+DeleteUserModel()
+CheckUserModelConfigured()
}
class JWTMiddleware {
+JWTMiddleware()
+GenerateToken()
+GetUserID()
}
class UserDAO {
+Create()
+FindByUsernameOrEmail()
+FindByEmail()
+FindByID()
+UpdateByID()
+FindByWechatOpenID()
}
class UserModelDAO {
+CreateUserModel()
+ListUserModels()
+GetUserModelByID()
+UpdateUserModel()
+DeleteUserModel()
+SetDefaultUserModel()
+CancelDefaultUserModel()
+GetDefaultUserModel()
+SetEnabledUserModel()
}
Handler --> JWTMiddleware : "鉴权"
Handler --> UserServer : "调用"
Handler --> UserModelServer : "调用"
UserServer --> UserDAO : "数据访问"
UserModelServer --> UserModelDAO : "数据访问"
```

**图表来源**
- [user_service.go](file://backend/api/handler/interview/user_service.go#L18-L420)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L22-L365)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L13-L225)
- [jwt.go](file://backend/internal/middleware/jwt.go#L32-L184)
- [user.go](file://backend/internal/model/user.go#L35-L116)
- [user_model.go](file://backend/internal/model/user_model.go#L60-L243)

**章节来源**
- [user_service.go](file://backend/api/handler/interview/user_service.go#L1-L420)
- [user_impl.go](file://backend/internal/service/user/impl/user_impl.go#L1-L365)
- [user_model_impl.go](file://backend/internal/service/user/impl/user_model_impl.go#L1-L225)
- [jwt.go](file://backend/internal/middleware/jwt.go#L1-L215)
- [user.go](file://backend/internal/model/user.go#L1-L116)
- [user_model.go](file://backend/internal/model/user_model.go#L1-L243)

## 性能考量
- 分页查询：模型列表默认每页10条，最大100条，避免一次性返回大量数据。
- 密钥加密：模型API Key在入库前进行加密，降低泄露风险。
- 事务与一致性：设置默认模型与取消默认模型采用事务，保证状态一致性。
- 缓存：密码重置Token使用Redis缓存，设置过期时间，减少数据库压力。
- 超时控制：微信回调HTTP客户端设置超时，避免阻塞。

[本节为通用指导，无需具体文件分析]

## 故障排查指南
- 401 未授权
  - 检查Authorization头格式是否为Bearer {token}
  - 确认令牌未过期、密钥正确
- 404 资源不存在
  - 检查模型ID是否正确
  - 确认用户对模型有访问权限
- 500 服务器内部错误
  - 查看服务日志定位具体错误
  - 检查数据库连接、Redis可用性
- 密码重置失败
  - 检查邮件服务配置
  - 确认Token是否过期（默认15分钟）

**章节来源**
- [response.go](file://backend/api/response/response.go#L55-L88)
- [jwt.go](file://backend/internal/middleware/jwt.go#L186-L214)
- [user_password.go](file://backend/internal/service/user/impl/user_password.go#L20-L97)

## 结论
本文档全面覆盖用户管理API的接口定义、实现细节、认证与安全、数据模型与约束，并提供了统一的响应规范与故障排查建议。建议在生产环境中严格配置JWT密钥与过期时间，启用HTTPS与最小权限原则，确保用户数据与密钥的安全。