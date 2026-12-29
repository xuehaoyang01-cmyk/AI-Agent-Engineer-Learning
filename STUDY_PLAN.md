# 学习路线

## 16 周主线

每周 6 天、每天 3–4 小时为原始预算，可拆成多个短任务。各周都可根据独立验收结果调整。

| 周 | 学习任务 | 可验证的产出 |
|---|---|---|
| 01 | 读现有 MERN 源码 | 讲清一次商品文案请求，独立增加一个小工具 |
| 02 | Python、异步、Pydantic、FastAPI | Express 调通 Python 健康检查 |
| 03 | 模型 API、提示词、结构化输出、重试、流式输出 | 实现双语文案，记录延迟、Token 和异常 |
| 04 | 向量、Embedding、索引与过滤 | 对比关键词、TF-IDF、BM25 和语义搜索 |
| 05 | ETL、切分、混合检索、重排、引用 | 用至少 100 题测 Recall@5、MRR、回答质量及成本 |
| 06 | 工具调用、ReAct、任务分解、停止条件 | 手写查购物车、库存及替代品的有限循环 |
| 07 | LangChain 的 create_agent、Middleware、工具与上下文 | 用框架复现第 6 周任务，比较两种实现 |
| 08 | LangGraph、状态、检查点、线程和中断 | 确认前暂停、重启恢复，重复提交不重复执行 |
| 09 | Deep Agents、记忆、上下文压缩、AGENTS.md、SKILL.md、沙盒、MCP | 用受限工具完成长任务并解释记忆边界 |
| 10 | 多智能体、路由、交接、多模态、安全和人工监督 | 对比单与多智能体，测试权限隔离与人工审批 |
| 11 | LangSmith 数据集、实验、代码评估与模型评估 | 对齐人工评分，分开分析检索、工具和最终答案 |
| 12 | Docker、CI/CD、Agent Server、Managed Agents | 理解 graph、deployment、revision、assistant、thread、run；演示持久化、鉴权和回滚，理解多区域部署 |
| 13 | Trace、成本、耗时、Insights、Online Evals、Alerts | 定位一次失败，完成 LCAE 模考并分类复盘 |
| 14 | NVIDIA NIM、NeMo Agent Toolkit、Guardrails | 替换模型接口并测试安全规则，注明真实与模拟环境 |
| 15 | Triton、TensorRT-LLM、批处理、KV Cache、量化、Kubernetes | 对比吞吐、首 Token 延迟、P95 和成本，标注硬件限制 |
| 16 | 综合复习、架构答辩、模拟考试 | 按两份大纲列出薄弱项，判断是否具备报考条件 |

第 1 周的 6 个任务依次是按钮与表单、HTTP 请求、Express 路由、模型调用、检索规则、购物车总额工具。先用本地模式学习，在线调用由学员决定。每次练习用“预测 → 运行 → 解释 → 改一个地方 → 再验证”收尾。

## 项目与基础

以初学 Agent 的水平教学。以具体问题推动，避免重新生成僵硬的整套课程。目标兼顾独立工程能力、求职作品与两项认证。

若主分支有更新，以实际学习版本为准。React 与 Express 保留，Python 服务逐步增加。已有本地规则、关键词检索、可选 DeepSeek、查单、取消预览、顾客确认和商家审批。没有线上退款。向量检索、多智能体、LangSmith 等是后续目标。

| 功能 | 先读的源码 |
|---|---|
| 起草与保存 | client/merchant.jsx 的 generate、save → client/main.jsx 的 api → server/app.js 的 /api/admin/description → server/assistant.js 的 draft |
| 顾客问答 | client/Assistant.jsx 的 ask → /api/assistant → plan、retrieve、answer |
| 订单取消 | owned、preview_cancel → submit → /api/assistant/confirm → 商家订单路由 |
| 测试与语言 | tests/shop.test.js、tests/assistant.test.js、tests/language.test.js、client/language.jsx、client/messages.js |

## 官方复习入口

- [LCAE 指南](https://pub-dffa5f25c09c49488e245c43fcd4d0b5.r2.dev/exam_guide.pdf) · [先修课程](https://academy.langchain.com/bundles/lcae-prerequisite-courses) · [模拟题](https://academy.langchain.com/courses/lcae-practice-exam)
- [NCP-AAI 大纲](https://www.nvidia.com/en-us/learn/certification/agentic-ai-professional/) · [学习手册](https://dam-cdn.nvd.orangelogic.com/AssetLink/64tei188l3tt132l265u1ipjoexdl1p5.pdf)

LCAE 构建、测试、部署、监控各占四分之一。NCP-AAI 按架构、开发、评估、部署、规划与记忆、知识与数据、NVIDIA 平台、运维、安全治理、人机监督十个领域复习。报考前重查官网，学习周期不自动等于达到报考水平。
