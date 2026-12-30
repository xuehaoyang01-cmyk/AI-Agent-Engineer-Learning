# 从读懂一行商城代码到 AI Agent

## 起步路线 · 零基础

从 [第一课](notes/week01/W01-D01.md) 的 A1 开始。下面每一行可拆成多次练习。初次用 15–30 分钟试学即可，随时可以停在某个符号。先能解释示例，再自己改动一点。

| 小步 | 从商城提出的问题 | 按需引入的知识 | 能独立完成的小动作 |
|---|---|---|---|
| A1 | 商品名在哪里？ | 名字、文本、引号、const 和 = | 换成另一件商品的名称 |
| A2 | 两件商品多少钱？ | 数字、文本、乘法、显示结果 | 改数量并预测总价 |
| A3 | 怎样把名称和价格放一起？ | 对象、属性、花括号、冒号、点号 | 从同一商品读出不同属性 |
| A4 | 怎样重复算价格？ | 函数、调用、参数、return | 换一组输入，说明返回值 |
| A5 | 库存不够怎么办？ | 比较、真假、if、else | 分别测试刚好够与差一件 |
| A6 | 购物车里有多件商品怎么办？ | 数组、下标、循环 | 先取第一件，再累计两件 |
| B1 | 商品编辑页由什么组成？ | HTML 表单、输入框、按钮 | 指出按钮和表单的区别 |
| B2 | 点击后哪段代码才运行？ | 事件、普通函数、箭头写法、React 的 onClick | 用普通函数读懂同一段点击处理 |
| B3 | 点号后面为什么还有点号？ | e、currentTarget、form 逐层取值 | 分清事件、按钮、表单和输入文字 |
| B4 | 怎么从表单取出名称？ | FormData、键值对、对象、解构，分开讲 | 用一项输入说明名称和值如何对应 |
| C1 | 页面怎样向服务器提问？ | 请求、响应、JSON、等待结果、失败处理 | 在本地例子找出发送和收到的内容 |
| C2 | 起草为什么没有保存？ | 回到真实商城，观察两次请求 | 说清起草与保存的区别 |

## 进阶路线 · 保留原 16 个主题

以下是长期方向，每行可持续多周。先完成 C2 再进入主题 01，已经验证过的步骤不重复。主题 02 先用 Python 重做 A1–A6 的小例子，再接触服务框架。学习新技术先看最简实例，再逐个补齐运行和测试能力。表格右列是阶段终点。

| 主题 | 学习任务 | 可验证的产出 |
|---|---|---|
| 01 | 读现有 MERN 源码 | 讲清一次商品文案请求，独立增加一个小工具 |
| 02 | Python、异步、Pydantic、FastAPI | Express 调通 Python 健康检查 |
| 03 | 模型 API、提示词、结构化输出、重试、流式输出 | 实现双语文案，记录延迟、Token 和异常 |
| 04 | 向量、Embedding、索引与过滤 | 对比关键词、TF-IDF、BM25 和语义搜索 |
| 05 | ETL、切分、混合检索、重排、引用 | 用至少 100 题测 Recall@5、MRR、回答质量及成本 |
| 06 | 工具调用、ReAct、任务分解、停止条件 | 手写查购物车、库存及替代品的有限循环 |
| 07 | LangChain 的 create_agent、Middleware、工具与上下文 | 用框架复现主题 06 的任务，比较两种实现 |
| 08 | LangGraph、状态、检查点、线程和中断 | 确认前暂停、重启恢复，重复提交不重复执行 |
| 09 | Deep Agents、记忆、上下文压缩、AGENTS.md、SKILL.md、沙盒、MCP | 用受限工具完成长任务并解释记忆边界 |
| 10 | 多智能体、路由、交接、多模态、安全和人工监督 | 对比单与多智能体，测试权限隔离与人工审批 |
| 11 | LangSmith 数据集、实验、代码评估与模型评估 | 对齐人工评分，分开分析检索、工具和最终答案 |
| 12 | Docker、CI/CD、Agent Server、Managed Agents | 理解 graph、deployment、revision、assistant、thread、run；演示持久化、鉴权和回滚，理解多区域部署 |
| 13 | Trace、成本、耗时、Insights、Online Evals、Alerts | 定位一次失败，完成 LCAE 模考并分类复盘 |
| 14 | NVIDIA NIM、NeMo Agent Toolkit、Guardrails | 替换模型接口并测试安全规则，注明真实与模拟环境 |
| 15 | Triton、TensorRT-LLM、批处理、KV Cache、量化、Kubernetes | 对比吞吐、首 Token 延迟、P95 和成本，标注硬件限制 |
| 16 | 综合复习、架构答辩、模拟考试 | 按两份大纲列出薄弱项，判断是否具备报考条件 |

主题 01 的 6 个任务依次是按钮与表单、HTTP 请求、Express 路由、模型调用、检索规则、购物车总额工具。先用本地模式学习，在线调用由学员决定。每次练习用“预测 → 运行 → 解释 → 改一个地方 → 再验证”收尾。

## 项目与基础

按编程零基础教学。以具体问题推动，避免重新生成僵硬的整套课程。目标兼顾独立工程能力、求职作品与两项认证。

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
