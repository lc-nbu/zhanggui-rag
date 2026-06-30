# 架构与实现说明

本文根据当前源码整理，只描述能够由代码或配置直接验证的能力。开发笔记中的计划项和通用 RAG 理论没有包装成已完成结果。

## 1. 系统边界

掌柜智库围绕两条独立但衔接的 LangGraph 工作流构建：

- **导入工作流**将 PDF/Markdown 转换为可检索的混合向量，并持久化至 Milvus；
- **查询工作流**识别问题关联的产品/主体，并行获取多个来源的候选证据，融合精排后生成答案。

FastAPI 提供文档上传、任务状态、查询、SSE 和会话历史接口。MinIO 存放文档及图片，MongoDB 保存对话历史，Neo4j 提供可选的图查询来源。

## 2. 导入工作流

入口文件：`app/import_process/agent/main_graph.py`

| 节点 | 代码职责 |
| --- | --- |
| `node_entry` | 初始化状态、检查文件类型，并决定 PDF 或 Markdown 分支 |
| `node_pdf_to_md` | 调用 MinerU 上传并轮询解析任务，下载 Markdown 结果 |
| `node_md_img` | 扫描 Markdown 图片，结合上下文调用视觉模型生成描述，并上传 MinIO |
| `node_document_split` | 按 Markdown 标题层级切分；递归拆分长章节、合并短章节并保留层级元数据 |
| `node_item_name_recognition` | 使用 LLM 识别文档主体/产品名，将名称向量化并写入对应集合 |
| `node_bge_embedding` | 批量生成 BGE-M3 稠密向量和稀疏向量 |
| `node_import_milvus` | 创建集合和索引、按主体清理旧数据并写入新 chunks |

Milvus 中的 chunk 包含正文、标题、父标题、源文件、主体名称、分片编号以及 dense/sparse 向量。稠密索引使用 HNSW + COSINE，稀疏索引使用 `SPARSE_INVERTED_INDEX`。

## 3. 查询工作流

入口文件：`app/query_process/agent/main_graph.py`

1. `node_item_name_confirm` 从问题中提取并校准主体名称；置信度不足时反问或拒答。
2. 进入并行分支：
   - `node_search_embedding`：原始/改写问题的混合向量检索；
   - `node_search_embedding_hyde`：先生成假设性答案，再进行向量检索；
   - `node_query_kg`：查询 Neo4j；
   - `node_web_search_mcp`：通过 MCP 调用 Web Search。
3. `node_rrf` 将不同来源规范化、去重并使用 Reciprocal Rank Fusion 融合。
4. `node_rerank` 使用 Cross-Encoder 对候选证据进行二次相关性评分。
5. `node_answer_output` 控制上下文长度、组装 Prompt、调用 LLM，并将文本与相关图片通过 SSE 输出。

## 4. Web 与状态管理

- 导入服务使用 FastAPI `BackgroundTasks` 执行耗时入库图，通过 `/status/{task_id}` 返回节点进度。
- 查询服务同时支持同步回答和异步 SSE；流式模式先创建会话队列，再由 `/stream/{session_id}` 消费事件。
- `/history/{session_id}` 读取 MongoDB 会话记录，也提供清理接口。

当前任务状态保存在进程内结构中，适合原型和单进程演示；多实例部署应替换为 Redis、消息队列或持久化任务系统。

## 5. 关键设计取舍

### 结构感知切片，而非固定窗口

Markdown 标题树提供天然语义边界。项目保留 `title`、`parent_title` 和 `file_title`，同时对极端长度做递归拆分/短块合并，在上下文完整性与模型输入限制之间折中。

### Dense + sparse 混合表示

BGE-M3 同时覆盖语义相似性和关键词精确匹配。Milvus 分别建立稠密与稀疏索引，避免只依赖单一召回信号。

### 多路召回后再融合精排

原始查询、HyDE、图数据和 Web Search 的覆盖面不同。RRF 先在不同评分尺度之间做稳健融合，Cross-Encoder 再做更昂贵的精排，将成本集中在较小候选集上。

### SSE 而非等待完整回答

文档解析和多路检索都可能耗时。后台任务和 SSE 能让前端及时显示进度或 token，而不阻塞请求连接。
