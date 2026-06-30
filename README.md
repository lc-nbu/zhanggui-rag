# 掌柜智库：多模态企业知识库 RAG

一个基于 LangGraph 的企业文档知识库原型：将 PDF/Markdown 文档解析、切分并写入向量库，再通过混合检索、HyDE、RRF 与 Reranker 组合证据，使用 FastAPI + SSE 输出流式回答。

> 本仓库只保留可公开的源码、提示词和架构说明。真实密钥、运行日志、模型文件、向量索引、上传文档和解析产物均已排除。

![系统架构](assets/images/system-architecture.png)

## 项目亮点

- **双 LangGraph 工作流**：导入链路和查询链路分别建模，节点职责与状态流转清晰。
- **多模态文档处理**：通过 MinerU 将 PDF 转为 Markdown，并调用视觉模型生成图片摘要、上传 MinIO。
- **语义切片**：按 Markdown 标题层级拆分，递归处理过长章节并合并过短片段。
- **混合向量检索**：BGE-M3 同时生成 dense/sparse 向量，Milvus 使用 HNSW 与稀疏倒排索引。
- **多路召回**：原始查询检索、HyDE 检索、Neo4j 查询和 MCP Web Search 并行执行。
- **分层排序**：RRF 汇总多路结果，再使用 Cross-Encoder Reranker 精排。
- **流式交互**：FastAPI 后台任务配合 SSE 推送阶段进度和生成结果，并使用 MongoDB 保存会话历史。

## 端到端流程

### 文档导入

```mermaid
flowchart LR
    A[上传 PDF 或 Markdown] --> B{文件类型}
    B -->|PDF| C[MinerU 转 Markdown]
    B -->|Markdown| D[图片处理]
    C --> D
    D --> E[标题感知切片]
    E --> F[主体名称识别]
    F --> G[BGE-M3 dense + sparse]
    G --> H[写入 Milvus]
```

![文档导入工作流](assets/images/ingestion-workflow.png)

### 查询与回答

```mermaid
flowchart LR
    A[用户问题] --> B[产品/主体确认与问题改写]
    B --> C1[混合向量检索]
    B --> C2[HyDE 检索]
    B --> C3[Neo4j 查询]
    B --> C4[MCP Web Search]
    C1 --> D[RRF 融合]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E[Reranker 精排]
    E --> F[上下文组装与 LLM 生成]
    F --> G[SSE 流式输出]
```

![查询工作流](assets/images/query-workflow.jpeg)

更详细的节点职责与设计取舍见 [架构说明](docs/architecture.md)。

## 技术栈

| 层次 | 组件 |
| --- | --- |
| 工作流 | LangGraph |
| Web/API | FastAPI、Uvicorn、SSE |
| 文档解析 | MinerU、Markdown |
| Embedding | BGE-M3（dense + sparse） |
| 向量数据库 | Milvus |
| 对象存储 | MinIO |
| 重排序 | BGE Reranker / Cross-Encoder |
| 大模型 | OpenAI-compatible API、视觉模型 |
| 扩展检索 | Neo4j、MCP Web Search |
| 会话历史 | MongoDB |

## 快速开始

### 1. 前置条件

- Python 3.11+
- [uv](https://docs.astral.sh/uv/)
- 可访问的 Milvus、MinIO、MongoDB；启用知识图谱检索时还需要 Neo4j
- 可用的 OpenAI-compatible 模型服务、MinerU 服务；启用网络检索时需要 MCP 服务
- BGE-M3 与 Reranker 模型（首次下载体积较大，CPU 也可运行但速度较慢）

### 2. 安装依赖

```bash
uv sync
```

### 3. 配置你自己的密钥

```bash
cp .env.example .env
```

Windows PowerShell：

```powershell
Copy-Item .env.example .env
```

打开 `.env`，将所有 `REPLACE_WITH_YOUR_*` 替换为**你自己的**服务地址、API Key、Token、用户名或密码。至少需要按实际启用功能填写：

- `OPENAI_API_KEY`：大语言模型/视觉模型服务密钥；
- `MINERU_API_TOKEN`：PDF 解析服务 Token；
- `MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`：对象存储凭据；
- `NEO4J_PASSWORD`：使用知识图谱节点时填写；
- MCP Web Search 使用的模型平台密钥由 `OPENAI_API_KEY` 提供，服务地址填入 `MCP_DASHSCOPE_BASE_URL`。

`.env` 已被 `.gitignore` 排除，禁止将填写后的文件提交到 Git。

### 4. 启动服务

终端 1：文档导入服务（默认 `127.0.0.1:8000`）

```bash
uv run python -m app.import_process.api.file_import_service
```

终端 2：查询服务（默认 `127.0.0.1:8001`）

```bash
uv run python -m app.query_process.api.query_service
```

浏览器入口：

- 文档导入：`http://127.0.0.1:8000/import.html`
- 查询页面：`http://127.0.0.1:8001/chat.html`
- API 文档：`http://127.0.0.1:8000/docs`、`http://127.0.0.1:8001/docs`

## 主要目录

```text
app/
├── clients/                 # Milvus、MinIO、MongoDB、Neo4j 客户端
├── conf/                    # 基于环境变量的配置对象
├── import_process/          # 文档导入 LangGraph 与 FastAPI 服务
├── query_process/           # 多路检索、融合、精排、回答与查询服务
├── lm/                      # LLM、Embedding、Reranker 封装
├── tool/                    # 模型下载脚本
└── utils/                   # SSE、任务、日志与格式工具
prompts/                     # 问题改写、主体识别、HyDE、回答提示词
test/                        # 节点和工作流调试脚本
docs/                        # 架构与发布说明
assets/images/               # 精选架构图
```

## 当前边界

- 当前仓库未包含原始业务文档、模型权重、向量索引和运行输出，需要使用者自行准备有权使用的数据。
- 完整运行依赖多个外部服务；本次公开整理只完成了静态语法检查，未在全套服务环境中执行端到端测试。
- `test/` 目前以开发调试脚本为主，尚未形成自动化测试套件。
- 评估指标和 RAGAS 等内容出现在项目材料中，但源码未包含完整评估流水线，因此不宣称已有量化效果。
- 示例服务默认面向本地开发；公开部署前应收紧 CORS、加入认证、限制上传大小并完善持久化任务队列。

## 项目阅读路径

1. 本 README：理解问题、能力边界和运行方式；
2. [`docs/architecture.md`](docs/architecture.md)：查看导入/查询链路与关键取舍；
3. [`app/import_process/agent/main_graph.py`](app/import_process/agent/main_graph.py)：查看文档入库状态图；
4. [`app/query_process/agent/main_graph.py`](app/query_process/agent/main_graph.py)：查看多路检索状态图；
5. [`app/query_process/agent/nodes/`](app/query_process/agent/nodes/)：查看 HyDE、RRF、Rerank 与回答生成实现。

## License

尚未指定开源许可证。在明确代码与素材授权范围前，请勿默认复制、分发或用于商业用途。
