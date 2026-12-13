# AI Support Agent — 竞品与技术参考清单

更新：2026-12-13

以 Kapa.ai 为研究基准，持续收集企业 AI 技术支持、知识服务及 Agent 平台相关产品。纳入清单不代表已确认直接竞争关系；以下定位依据公开资料，尚未进行产品实测或同口径比较。

## 01 国内商业产品

| 企业 / 产品 | 定位 | 与 Kapa 的关系 | 研究重点 | 状态 |
|---|---|---|---|---|
| [ThinkingAI Agentic Engine](https://www.thinkingai.cn/hub/decision-guide/what-is-enterprise-ai-agent/) | 企业级 Agent 平台 | 相邻产品 | 企业系统接入、权限、审计、多步任务执行 | 待深入研究 |
| [沁诚信息 NextAI 知识库](https://www.qinchengsoft.com/products/next-ai-kb) | 企业知识服务平台，支持私有化、多模态解析与智能问答 | 知识服务能力重叠 | 复杂文档解析、多路检索、引用溯源、知识治理、Agent 集成 | 待深入研究 |

## 02 开源项目与公开技术示例

| 项目 | 定位 | 研究重点 | 状态 |
|---|---|---|---|
| [Tencent / WeKnora](https://github.com/tencent/weknora) | 开源企业知识管理框架，支持问答、任务与 Wiki | 文档理解、语义检索、Agent 与知识组织 | 待深入研究 |
| [Anthropic / Knowledge Wiki](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki) | Claude Managed Agents 知识 Wiki 技术教程，并非独立商用产品 | 将文档预先整理为 Markdown 知识库、事实溯源、冲突保留、检索成本与质量评测 | 待深入研究 |

## 03 后续比较维度

- 客户与场景：技术支持、内部知识服务或通用业务执行。
- 产品能力：知识接入、解析、检索、可信问答、渠道集成、知识运营。
- 企业交付：部署、权限、审计、集成成本与维护成本。
- 技术机制：传统 RAG、Agentic Retrieval、知识 Wiki 的适用边界。
- 价值与证据：客户案例、公开评测、实际试用、TCO。
- 自主研发：可复用组件、许可证及差异化 MVP。

本清单用于持续收集与选型，不重新打开已定稿的 [Kapa 产品分析](01-product-analysis.md)。需要深入比较时再补充证据与实验结果；当前未独立核验厂商宣传效果或完成许可证审查。
