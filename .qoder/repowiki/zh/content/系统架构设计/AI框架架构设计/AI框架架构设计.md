# AI框架架构设计

<cite>
**本文引用的文件**
- [main.go](file://go-eino-interview-agent/backend/chatApp/main.go)
- [config.go](file://go-eino-interview-agent/backend/chatApp/config/config.go)
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go)
- [get_mianshi_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_mianshi_info_tool.go)
- [get_resume_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_resume_info_tool.go)
- [school_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/school_comprehensive_agent.go)
- [social_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/social_comprehensive_agent.go)
- [go_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/specialized/go_agent.go)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go)
- [resume.go](file://go-eino-interview-agent/backend/chatApp/agent/resume/resume.go)
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go)
- [init.go](file://go-eino-interview-agent/backend/internal/eino/milvus/init.go)
- [retriever.go](file://go-eino-interview-agent/backend/internal/eino/milvus/retrieval/retriever.go)
- [embedding.go](file://go-eino-interview-agent/backend/internal/eino/milvus/storage/embedding.go)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go)
- [register.go](file://go-eino-interview-agent/backend/api/router/register.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向面试智能体系统，系统性阐述基于 Eino 框架的 AI 框架架构设计与实现。内容涵盖智能体组件设计、提示词模板系统、工具集成体系、AI 工作流编排（生命周期、调度与状态管理）、智能体类型设计（综合面试、专项面试、预测推荐、简历分析），以及工具系统架构（外部 API 集成、PDF 解析、Milvus 向量检索）。同时提供架构图与组件交互图，帮助读者快速理解智能体、工具与数据流之间的关系。

## 项目结构
后端采用 Go 语言实现，核心位于 backend 目录，围绕 Eino 框架组织：
- chatApp：智能体与工具实现、会话与运行时
- internal：内部服务与基础设施（Milvus 向量检索、嵌入、文档分割、索引等）
- api：HTTP 接口与路由注册
- mcpserver：MCP 服务（可选扩展）

```mermaid
graph TB
subgraph "后端"
A["chatApp<br/>智能体与工具"]
B["internal<br/>Milvus与嵌入服务"]
C["api<br/>HTTP接口与路由"]
D["mcpserver<br/>MCP服务"]
end
subgraph "外部系统"
E["OpenAI/Volc Ark 模型"]
F["Milvus 向量数据库"]
G["PDF 工具(pdftotext)"]
end
A --> E
A --> F
A --> G
C --> A
B --> F
```

**图表来源**
- [main.go](file://go-eino-interview-agent/backend/chatApp/main.go#L25-L123)
- [init.go](file://go-eino-interview-agent/backend/internal/eino/milvus/init.go#L42-L143)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L114-L124)

**章节来源**
- [main.go](file://go-eino-interview-agent/backend/chatApp/main.go#L1-L189)
- [register.go](file://go-eino-interview-agent/backend/api/router/register.go#L11-L16)

## 核心组件
- Eino 框架层：通过 Eino ADK 创建与运行智能体，支持工具节点、消息迭代与事件流。
- 智能体层：综合面试智能体、专项面试智能体、预测推荐智能体、简历分析智能体。
- 工具层：PDF 解析工具、Milvus 检索工具、简历/面试记录查询工具。
- 向量检索层：Milvus 管理器、嵌入服务、文档分割、索引与检索服务。
- API 层：面试引擎、会话管理、SSE 实时流、路由注册。

**章节来源**
- [school_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/school_comprehensive_agent.go#L14-L47)
- [social_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/social_comprehensive_agent.go#L14-L47)
- [go_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/specialized/go_agent.go#L14-L47)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [resume.go](file://go-eino-interview-agent/backend/chatApp/agent/resume/resume.go#L14-L108)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L132-L143)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L114-L124)

## 架构总览
整体架构以 Eino 框架为核心，智能体通过提示词与工具完成任务编排；外部系统包括模型服务（OpenAI/Volc Ark）、Milvus 向量数据库与本地 PDF 工具。API 层负责会话管理与实时事件推送。

```mermaid
graph TB
subgraph "智能体层"
IA["综合面试智能体"]
IS["专项面试智能体"]
IP["预测推荐智能体"]
IR["简历分析智能体"]
end
subgraph "工具层"
T1["PDF解析工具"]
T2["Milvus检索工具"]
T3["简历查询工具"]
T4["面试记录查询工具"]
end
subgraph "外部系统"
M["模型服务(OpenAI/Volc Ark)"]
V["Milvus向量库"]
P["PDF工具(pdftotext)"]
end
IA --> M
IS --> M
IP --> M
IR --> M
IR --> T1
T1 --> P
IA --> T3
IS --> T3
IA --> T2
IS --> T2
T2 --> V
```

**图表来源**
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L114-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L132-L143)
- [get_resume_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_resume_info_tool.go#L36-L47)
- [get_mianshi_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_mianshi_info_tool.go#L38-L49)

## 详细组件分析

### Eino 框架集成与使用
- 模型创建：通过封装用户模型与密钥解密，构造 OpenAI 兼容模型，支持 Volc Ark 等后端。
- 智能体创建：使用 ADK 创建 ChatModelAgent，配置指令、工具、最大迭代次数。
- 运行器：通过 Runner 执行消息迭代，消费事件流输出。

```mermaid
sequenceDiagram
participant U as "用户"
participant R as "Runner"
participant A as "ChatModelAgent"
participant M as "模型服务"
participant T as "工具"
U->>R : "发送消息"
R->>A : "Run(messages)"
A->>M : "Generate(消息)"
M-->>A : "返回输出"
A->>T : "调用工具(可选)"
T-->>A : "返回工具结果"
A-->>R : "事件流输出"
R-->>U : "SSE/控制台输出"
```

**图表来源**
- [main.go](file://go-eino-interview-agent/backend/chatApp/main.go#L63-L122)
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)

**章节来源**
- [main.go](file://go-eino-interview-agent/backend/chatApp/main.go#L25-L123)
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)

### 提示词模板系统
- 综合面试智能体：针对校招/社招场景，分别提供不同指令，强调对候选人能力的全面评估。
- 专项面试智能体：聚焦具体技术栈（如 Go、Java、MySQL、Redis、MQ），指令强调专业深度。
- 预测推荐智能体：指令约束生成固定数量的题目，返回标准 JSON，包含重点考察、思考路径、参考答案与可能追问。
- 简历分析智能体：指令强制使用 PDF 解析工具，按步骤提取关键信息并返回标准 JSON。

**章节来源**
- [school_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/school_comprehensive_agent.go#L14-L47)
- [social_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/social_comprehensive_agent.go#L14-L47)
- [go_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/specialized/go_agent.go#L14-L47)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [resume.go](file://go-eino-interview-agent/backend/chatApp/agent/resume/resume.go#L14-L108)

### 工具集成系统
- PDF 解析工具：封装 pdftotext CLI，支持本地绝对路径与分页/合并模式，返回结构化结果。
- Milvus 检索工具：封装检索器服务，统一输出文档列表、数量与错误信息。
- 简历/面试记录查询工具：DAO 层查询数据库，返回结构化数据供智能体使用。

```mermaid
classDiagram
class PDFToTextTool {
+ConvertPDFToText(ctx, req) *PDFToTextResult
+CreatePDFToTextTool() tool.InvokableTool
}
class MilvusRetrieverTool {
+GetMilvusRetriever(ctx, query) string
+GetMilvusRetrieverTool() tool.InvokableTool
}
class GetResumeInfoTool {
+GetResumeInfo(ctx, req) *GetResumeInfoResponse
+GetResumeInfoTool() tool.InvokableTool
}
class GetMianshiInfoTool {
+GetMianshiInfo(ctx, req) *GetMianshiInfoResponse
+GetMianshiInfoTool() tool.InvokableTool
}
```

**图表来源**
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L114-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L132-L143)
- [get_resume_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_resume_info_tool.go#L36-L47)
- [get_mianshi_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_mianshi_info_tool.go#L38-L49)

**章节来源**
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L48-L143)
- [get_resume_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_resume_info_tool.go#L21-L47)
- [get_mianshi_info_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/get_mianshi_info_tool.go#L23-L49)

### AI 工作流编排设计
- 智能体生命周期管理：通过 ADK 创建 Agent，Runner 执行 Run 迭代，事件流输出，支持最大迭代限制。
- 任务调度机制：面试引擎按序生成问题，每次生成一道，等待用户回答后再生成下一道；最多限定问题数量，历史上下文保留有限条目。
- 状态管理策略：会话管理器维护问题计数、答案等待与心跳；SSE 推送问题、就绪、进度与完成事件；完成后发布评估与主题评估消息。

```mermaid
sequenceDiagram
participant Eng as "面试引擎"
participant Svc as "智能体服务"
participant Ag as "智能体"
participant SSE as "SSE写入器"
participant MQ as "消息队列"
loop "逐题生成"
Eng->>Ag : "RunInterviewWithCallback(提示词)"
Ag-->>Eng : "回调返回JSON问题"
Eng->>SSE : "发送问题事件"
Eng->>SSE : "发送就绪事件"
Eng->>SSE : "等待回答(带心跳)"
Eng->>SSE : "发送进度事件"
end
Eng->>SSE : "发送完成事件"
Eng->>MQ : "发布评估报告消息"
Eng->>MQ : "发布主题评估消息"
```

**图表来源**
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L230)

**章节来源**
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L39-L291)

### 智能体类型设计
- 综合面试智能体：校招与社招两类，依据候选人群体差异调整指令与评估侧重点。
- 专项面试智能体：按技术栈细分（Go、Java、MySQL、Redis、MQ），指令聚焦专业深度与实战经验。
- 预测推荐智能体：根据简历与岗位要求生成预测题目，返回结构化 JSON，包含重点考察、思考路径、参考答案与追问。
- 简历分析智能体：强制使用 PDF 解析工具，提取基本信息、教育背景、工作经历、技术栈、项目经验、技能、证书等，并给出推荐难度与关注领域。

```mermaid
classDiagram
class SchoolComprehensiveAgent {
+NewSchoolComprehensiveAgent(userId, needResumeTool) Agent
}
class SocialComprehensiveAgent {
+NewSocialComprehensiveAgent(userId, needResumeTool) Agent
}
class GoSpecializedAgent {
+NewGoSpecializedAgent(userId, needResumeTool) Agent
}
class PredictionAgent {
+NewPredictionAgent(userId) Agent
}
class ResumeParserAgent {
+NewResumeParserAgent(userId) Agent
}
```

**图表来源**
- [school_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/school_comprehensive_agent.go#L14-L47)
- [social_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/social_comprehensive_agent.go#L14-L47)
- [go_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/specialized/go_agent.go#L14-L47)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [resume.go](file://go-eino-interview-agent/backend/chatApp/agent/resume/resume.go#L14-L108)

**章节来源**
- [school_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/school_comprehensive_agent.go#L14-L47)
- [social_comprehensive_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/comprehensive/social_comprehensive_agent.go#L14-L47)
- [go_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/interview/specialized/go_agent.go#L14-L47)
- [prediction_agent.go](file://go-eino-interview-agent/backend/chatApp/agent/prediction/prediction_agent.go#L25-L65)
- [resume.go](file://go-eino-interview-agent/backend/chatApp/agent/resume/resume.go#L14-L108)

### 工具系统架构
- 外部 API 集成：通过统一的模型工厂创建 ChatModel，支持 Volc Ark 等后端，具备错误分类与重试策略。
- PDF 解析工具：调用 pdftotext CLI，参数校验、文件存在性检查、超时处理与结构化结果返回。
- Milvus 向量检索工具：封装检索器服务，支持过滤表达式、TopK、度量类型与向量转换器；提供工具包装与统一输出格式。

```mermaid
flowchart TD
Start(["开始"]) --> CheckAPI["检查API密钥与URL"]
CheckAPI --> CreateModel["创建ChatModel"]
CreateModel --> ToolCall{"是否需要工具调用?"}
ToolCall --> |是| ExecTool["执行工具(如PDF解析/Milvus检索)"]
ExecTool --> ToolOK{"工具执行成功?"}
ToolOK --> |否| HandleErr["记录错误并回退"]
ToolOK --> |是| NextStep["继续下一步"]
ToolCall --> |否| NextStep
NextStep --> End(["结束"])
HandleErr --> End
```

**图表来源**
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L48-L143)

**章节来源**
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L39-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L48-L143)

## 依赖分析
- 模块耦合：智能体依赖模型工厂与工具；工具依赖外部系统（模型、Milvus、PDF 工具）；API 层依赖智能体服务与消息队列。
- 外部依赖：Eino 框架、Milvus SDK、Volc Ark Embedding、pdftotext CLI。
- 配置管理：集中于配置文件与环境变量展开，模型工厂读取用户模型与密钥。

```mermaid
graph LR
A["智能体"] --> B["模型工厂(openAi)"]
A --> C["工具集"]
C --> D["PDF解析"]
C --> E["Milvus检索"]
B --> F["外部模型服务"]
E --> G["Milvus"]
```

**图表来源**
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L114-L124)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L132-L143)

**章节来源**
- [config.go](file://go-eino-interview-agent/backend/chatApp/config/config.go#L34-L73)
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L19-L109)

## 性能考虑
- 超时与重试：简历解析与 LLM 生成采用分层超时与指数退避重试，避免长时间阻塞。
- 工具执行：PDF 解析与 Milvus 检索均设置超时与错误处理，防止阻塞主流程。
- 检索优化：Milvus 检索配置 TopK、度量类型与向量转换器，减少无关结果。
- 并发与资源：HTTP 客户端禁用 KeepAlive 与强制 HTTP/1.1，降低连接问题风险。

**章节来源**
- [resume_service.go](file://go-eino-interview-agent/backend/chatApp/agent/service/resume_service.go#L55-L214)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L69-L112)
- [retriever.go](file://go-eino-interview-agent/backend/internal/eino/milvus/retrieval/retriever.go#L47-L89)
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L64-L109)

## 故障排查指南
- API 密钥与模型：检查密钥长度、BaseURL 清洗与模型 ID 规范；错误分类包括配额不足、速率限制、上下文超限等。
- 工具执行：PDF 工具需安装 pdftotext 并确保文件路径正确；Milvus 检索需确认集合、度量类型与 TopK 配置。
- 会话与事件：SSE 写入失败或超时需检查网络与心跳间隔；消息队列发布失败需检查 MQ 配置。
- 日志定位：模型工厂与工具均输出调试信息，便于定位请求 URL、Body 预览与响应状态。

**章节来源**
- [openAi.go](file://go-eino-interview-agent/backend/chatApp/chat/openAi.go#L84-L109)
- [pdfParserTool.go](file://go-eino-interview-agent/backend/chatApp/tool/pdfParserTool.go#L82-L93)
- [milvus_retriever_tool.go](file://go-eino-interview-agent/backend/chatApp/tool/milvus_retriever_tool.go#L54-L73)
- [engine.go](file://go-eino-interview-agent/backend/api/handler/interview/mianshi/engine.go#L158-L173)

## 结论
该系统以 Eino 框架为核心，构建了可扩展的智能体与工具体系，结合 Milvus 向量检索与外部模型服务，实现了从简历解析、面试生成到评估发布的完整工作流。通过清晰的提示词模板、严格的工具集成与稳健的错误处理，系统在复杂面试场景中具备良好的稳定性与可维护性。

## 附录
- 配置文件位置与加载：配置文件路径通过源码路径推导，确保跨执行目录一致性。
- 路由注册：Hertz 自动生成路由注册，统一接入面试相关接口。

**章节来源**
- [config.go](file://go-eino-interview-agent/backend/chatApp/config/config.go#L34-L73)
- [register.go](file://go-eino-interview-agent/backend/api/router/register.go#L11-L16)