# 简历管理API

<cite>
**本文档引用的文件**
- [main.go](file://go-eino-interview-agent/backend/main.go)
- [config.yaml](file://go-eino-interview-agent/backend/config.yaml)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go)
- [resume_manager_impl.go](file://go-eino-interview-agent/backend/internal/service/interviews/impl/resume_manager_impl.go)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go)
- [interviews.go](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为简历管理API的详细接口文档，覆盖简历上传、PDF解析、信息提取、简历分析等完整流程。文档面向后端开发者与前端对接人员，提供端点定义、数据模型、处理流程、错误处理与性能优化策略说明。

## 项目结构
后端采用模块化设计，核心围绕简历管理服务展开：
- API层：路由注册与HTTP处理器
- 服务层：简历管理与解析流水线
- 工具层：PDF解析工具
- 模型层：简历数据模型与DAO方法
- 配置层：应用配置与中间件

```mermaid
graph TB
subgraph "API层"
R["路由注册<br/>api/router/interview/api.go"]
H["HTTP处理器<br/>api/handler/interview/interviews_service.go"]
end
subgraph "服务层"
S["简历管理服务实现<br/>internal/service/interviews/impl/resume_manager_impl.go"]
P["简历解析服务<br/>chatApp/agent/service/resume_service.go"]
end
subgraph "工具层"
T["PDF解析工具<br/>chatApp/tool/pdfParserTool.go"]
end
subgraph "模型层"
M["简历模型与DAO<br/>internal/model/resume.go"]
end
subgraph "配置层"
C["应用配置<br/>config.yaml"]
J["JWT中间件<br/>internal/middleware/jwt.go"]
end
R --> H
H --> S
H --> P
P --> T
S --> M
C --> R
J --> R
```

**图表来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L17-L63)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L92)
- [resume_manager_impl.go](file://go-eino-interview-agent/backend/internal/service/interviews/impl/resume_manager_impl.go#L10-L16)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L47-L214)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L9-L30)
- [config.yaml](file://go-eino-interview-agent/backend/config.yaml#L1-L129)

**章节来源**
- [main.go](file://go-eino-interview-agent/backend/main.go#L29-L173)
- [config.yaml](file://go-eino-interview-agent/backend/config.yaml#L1-L129)

## 核心组件
- 简历模型与DAO：定义简历数据结构、持久化操作与查询方法
- 简历管理服务：提供上传、设置默认、更新、删除、查询等业务能力
- PDF解析工具：基于pdftotext CLI进行PDF转文本
- 简历解析服务：整合PDF解析与大模型分析，产出结构化简历数据并入库
- API路由与处理器：暴露REST端点，处理文件上传、查询、设置默认等请求

**章节来源**
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L9-L170)
- [resume_manager_impl.go](file://go-eino-interview-agent/backend/internal/service/interviews/impl/resume_manager_impl.go#L10-L262)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L47-L344)
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L55-L63)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L391)

## 架构概览
简历管理API采用“路由-处理器-服务-模型-工具”的分层架构，结合JWT鉴权与统一错误处理中间件，确保接口安全与稳定性。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Router as "路由注册"
participant Handler as "HTTP处理器"
participant Service as "简历管理服务"
participant Parser as "简历解析服务"
participant Tool as "PDF解析工具"
participant Model as "简历模型DAO"
participant DB as "数据库"
Client->>Router : "POST /api/resume/upload"
Router->>Handler : "UploadResume"
Handler->>Handler : "校验文件类型与大小"
Handler->>Handler : "保存文件至 uploads/resumes"
Handler->>Parser : "ParseResumeAndSave(userId, filePath, size)"
Parser->>Tool : "ConvertPDFToText(filePath)"
Tool-->>Parser : "PDF文本结果"
Parser->>Parser : "构造提示词并调用大模型"
Parser->>Model : "CreateResume(结构化简历数据)"
Model->>DB : "插入记录"
DB-->>Model : "返回简历ID"
Model-->>Parser : "简历ID"
Parser-->>Handler : "返回简历ID与解析结果"
Handler-->>Client : "200 OK {resume_id, message}"
```

**图表来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L55-L63)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L92)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L47-L214)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L32-L41)

## 详细组件分析

### 接口定义与端点
- 上传简历
  - 方法：POST
  - 路径：/api/resume/upload
  - 请求体：multipart/form-data，字段名为 resume，值为PDF文件
  - 成功响应：包含简历ID与消息
- 获取默认简历
  - 方法：GET
  - 路径：/api/resume/default
  - 成功响应：ResumeInfo对象
- 获取用户简历列表
  - 方法：GET
  - 路径：/api/resume/list?page=&pageSize=
  - 成功响应：简历列表与分页信息
- 获取指定简历
  - 方法：GET
  - 路径：/api/resume/:resume_id
  - 成功响应：ResumeInfo对象
- 更新简历
  - 方法：PUT
  - 路径：/api/resume/:resume_id
  - 请求体：可选字段 fileName
  - 成功响应：更新成功消息
- 删除简历
  - 方法：DELETE
  - 路径：/api/resume/:resume_id
  - 成功响应：删除成功消息
- 设置默认简历
  - 方法：POST
  - 路径：/api/resume/set-default
  - 请求体：ResumeID
  - 成功响应：设置成功消息

**章节来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L55-L63)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L391)

### 数据模型与字段定义
简历模型包含以下字段：
- id：简历ID（主键）
- user_id：用户ID（索引）
- content：简历内容（结构化JSON字符串）
- file_name：原始文件名
- file_size：文件大小（字节）
- file_type：文件类型（如pdf）
- is_default：是否默认简历（0/1）
- deleted：删除标记（0/1）
- created_at/updated_at：创建与更新时间

```mermaid
erDiagram
RESUME {
uint64 id PK
uint user_id
longtext content
string file_name
int64 file_size
string file_type
int is_default
int deleted
timestamp created_at
timestamp updated_at
}
```

**图表来源**
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L13-L24)

**章节来源**
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L9-L170)

### 处理流程与算法

#### PDF解析流程
- 输入：本地PDF文件路径
- 处理：调用pdftotext CLI，按布局提取文本
- 输出：解析结果包含成功标志、内容或分页内容、总页数、错误信息与元数据

```mermaid
flowchart TD
Start(["开始"]) --> CheckParam["校验参数<br/>file_path 是否为空"]
CheckParam --> ParamOK{"参数有效？"}
ParamOK -- "否" --> Err1["返回错误：缺少 file_path"]
ParamOK -- "是" --> CheckFile["检查文件是否存在"]
CheckFile --> FileOK{"文件存在？"}
FileOK -- "否" --> Err2["返回错误：文件不存在"]
FileOK -- "是" --> RunCLI["执行 pdftotext -layout"]
RunCLI --> ExecOK{"执行成功？"}
ExecOK -- "否" --> Err3["返回错误：CLI执行失败"]
ExecOK -- "是" --> BuildResult["构造成功结果<br/>设置 content/pages/total_pages"]
BuildResult --> End(["结束"])
Err1 --> End
Err2 --> End
Err3 --> End
```

**图表来源**
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)

**章节来源**
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)

#### 简历解析与入库流程
- 步骤1：PDF转文本（调用PDF解析工具）
- 步骤2：构造提示词并调用大模型（带重试机制与超时控制）
- 步骤3：解析大模型响应为结构化数据
- 步骤4：校验解析结果有效性
- 步骤5：将结构化数据序列化后保存到数据库

```mermaid
sequenceDiagram
participant Handler as "HTTP处理器"
participant Parser as "简历解析服务"
participant Tool as "PDF解析工具"
participant LLM as "大模型"
participant Model as "简历模型DAO"
participant DB as "数据库"
Handler->>Parser : "ParseResumeAndSave(userId, filePath, size)"
Parser->>Tool : "ConvertPDFToText"
Tool-->>Parser : "PDF文本"
Parser->>LLM : "Generate(messages)"
LLM-->>Parser : "JSON响应"
Parser->>Parser : "解析并校验结果"
Parser->>Model : "CreateResume(序列化JSON)"
Model->>DB : "插入记录"
DB-->>Model : "返回ID"
Model-->>Parser : "ID"
Parser-->>Handler : "ID + 结果"
```

**图表来源**
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L47-L214)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L32-L41)

**章节来源**
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L47-L344)

### 安全与鉴权
- JWT中间件：对简历相关端点进行鉴权，跳过登录/注册等公开端点
- CORS中间件：允许跨域请求，设置允许的方法与头部
- 文件上传安全：限制文件类型为PDF，限制文件大小不超过10MB

**章节来源**
- [main.go](file://go-eino-interview-agent/backend/main.go#L107-L125)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L94-L162)

### 错误处理与重试机制
- 统一错误处理中间件：捕获panic并返回标准错误响应
- 处理器层：针对不同业务场景返回400/401/500等状态码
- 大模型调用：最大重试次数为3次，指数退避等待（1s, 2s）
- PDF解析：超时控制与CLI执行错误捕获

**章节来源**
- [main.go](file://go-eino-interview-agent/backend/main.go#L104-L108)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L137-L174)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L82-L93)

## 依赖关系分析

```mermaid
classDiagram
class ResumeServer {
+UploadResume(ctx, userID, fileName, fileType, fileSize, content) uint64
+SetDefaultResume(ctx, userID, resumeID) error
+UpdateResume(ctx, resumeID, fileName, content) error
+DeleteResume(ctx, userID, resumeID) error
+GetResumeInfoByID(ctx, resumeID) ResumeInfo
+GetDefaultResumeInfo(ctx, userID) ResumeInfo
+ListResumeInfosByUserID(ctx, userID, page, pageSize) (list, total)
}
class Resume {
+uint64 id
+uint user_id
+string content
+string file_name
+int64 file_size
+string file_type
+int is_default
+int deleted
+time created_at
+time updated_at
}
class ResumeDAO {
+CreateResume(resume) uint64
+GetResumeByID(id) Resume
+GetResumeByUserID(userID) []Resume
+GetDefaultResumeByUserID(userID) Resume
+UpdateResume(id, updates) error
+DeleteResume(id) error
+SetDefaultResume(userID, resumeID) error
+ListResumesByUserID(userID, page, pageSize) ([]Resume, int64)
+CountResumesByUserID(userID) int64
}
ResumeServer --> ResumeDAO : "使用"
ResumeDAO --> Resume : "持久化"
```

**图表来源**
- [resume_manager_impl.go](file://go-eino-interview-agent/backend/internal/service/interviews/impl/resume_manager_impl.go#L10-L262)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L9-L170)

**章节来源**
- [resume_manager_impl.go](file://go-eino-interview-agent/backend/internal/service/interviews/impl/resume_manager_impl.go#L10-L262)
- [resume.go](file://go-eino-interview-agent/backend/internal/model/resume.go#L9-L170)

## 性能考虑
- 超时控制：解析流程总超时300秒，单次大模型请求超时90秒，避免长时间占用
- 重试机制：大模型调用采用指数退避重试，提升成功率
- 文件I/O：上传文件先写入磁盘再解析，确保解析稳定性
- 缓存与索引：简历列表按默认优先与时间倒序，减少查询成本

[本节为通用性能建议，无需特定文件引用]

## 故障排查指南
- 上传失败
  - 检查文件类型是否为PDF，大小是否超过10MB
  - 确认上传目录权限与磁盘空间
- PDF解析失败
  - 确认pdftotext工具可用且可执行
  - 检查文件路径是否正确、文件是否存在
- 大模型解析失败
  - 查看重试日志与超时信息
  - 确认提示词构造与模型配置
- 数据库异常
  - 检查数据库连接配置与表结构
  - 确认索引与约束条件

**章节来源**
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L94-L162)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L63-L93)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L137-L174)

## 结论
简历管理API通过清晰的分层设计与完善的错误处理机制，实现了从文件上传到结构化数据入库的完整闭环。结合PDF解析与大模型分析，能够稳定地提取简历关键信息并提供高质量的面试准备支持。建议在生产环境中进一步完善文件安全扫描、解析结果质量评估与缓存策略以提升整体性能与可靠性。

[本节为总结性内容，无需特定文件引用]

## 附录

### 端点一览与说明
- 上传简历：POST /api/resume/upload（multipart/form-data，字段名 resume）
- 获取默认简历：GET /api/resume/default
- 获取简历列表：GET /api/resume/list?page=&pageSize=
- 获取指定简历：GET /api/resume/:resume_id
- 更新简历：PUT /api/resume/:resume_id（可选字段 fileName）
- 删除简历：DELETE /api/resume/:resume_id
- 设置默认简历：POST /api/resume/set-default（请求体包含 ResumeID）

**章节来源**
- [api.go](file://go-eino-interview-agent/backend/api/router/interview/api.go#L55-L63)
- [interviews_service.go](file://go-eino-interview-agent/backend/api/handler/interview/interviews_service.go#L55-L391)

### 数据模型定义（ResumeInfo）
- 字段：id、user_id、file_name、file_size、file_type、is_default、created_at、updated_at

**章节来源**
- [interviews.go](file://go-eino-interview-agent/backend/api/model/interviews/interviews.go#L6299-L6320)