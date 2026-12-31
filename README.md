# 你好，我是 imimpp 👋

软件工程背景，专注 LLM 应用开发（RAG / Tool Calling / Text-to-SQL），正在寻找 AI 应用开发方向的机会，随时到岗，地点不限。

## 代表项目

**[kb-qa-rag](https://github.com/imimpp/kb-qa-rag)** — 面向广西医保经办服务指南的检索增强问答系统。手写完整 RAG 链路，保留实验记录与可复现脚本。

**在线演示**：<https://guangxi-medical-qa.app.workbuddy.host/?sharecode=XIYOE6KAVB>

- **LLM 调用与工具调用底座**：基于 OpenAI SDK 实现原生 Function Calling 回路；表达式安全执行采用 `ast` 解析 + 默认拒绝白名单；超时/限流分类重试、失败原因回填；支持流式输出与 token 成本统计。
- **文档解析**：43 份经办指南 docx 转为结构化 block；合并单元格按对象身份去重，模板占位符精确隔离，避免误伤正文中的合法脱敏数据。
- **检索链路**：向量 + BM25 混合召回 → RRF 融合 → Rerank 精排 → MMR 去重；支持多跳问题拆解并接入生产链路。
- **评测与服务**：40 题离线检索评测（20 条真实提问 + 20 条定向补充），问题向量冻结以复现；FastAPI 在线问答返回带出处的回答，页面支持编号点击定位出处，并限制问题长度、并发和调用频率。

**[QueryWeaver](https://github.com/imimpp/QueryWeaver)** — 自然语言到 MySQL 真实查询结果的全栈问数工作台。

- **五阶段 Agent 链路**：LLM 关键词抽取 → MySQL 元数据字段召回 → LLM 生成 SQL → `sqlglot` 只读解析与 `EXPLAIN` 校验 → 数据仓库执行，LangGraph 编排并通过 SSE 流式回传各阶段结果。
- **安全与展示**：拦截写操作、DDL、多语句与跨库访问，限制 200 行结果与 10 秒超时；Vue 3 + TypeScript 工作台展示召回字段、SQL 高亮、错误详情与动态结果表，支持空结果、停止等待、重跑和历史切换。
- **部署基线**：提供 Docker 与 Compose 配置、匿名演示限流和请求日志，非 root 容器运行。

## 技能栈

- **LLM 应用开发**：RAG 全链路 · Function Calling / Tool Calling · Text-to-SQL · 结构化输出 · 流式调用 · Prompt 设计
- **检索与编排**：混合召回（向量 + BM25）· RRF · Rerank · MMR · 多跳查询 · LangGraph · 离线评测
- **工程能力**：Python · FastAPI · OpenAI SDK · MySQL · Vue 3 / TypeScript · 引用溯源 · 重试与成本控制 · Docker
