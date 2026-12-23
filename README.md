<div align="center">

# Pandou — 死磕 FDE 超级个体

**在真实流程里定位问题、定标准、用工具固化。把 AI 塞进真实场景，技术不变成钱就是高级自嗨。**

Building AI that ships in real workflows: RAG agents, LLM privacy tooling, MCP servers.
Open to FDE / AI application internships (Hangzhou).

[![X](https://img.shields.io/badge/X-@PandouPower-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/PandouPower)
[![Email](https://img.shields.io/badge/Email-pandou41@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:pandou41@gmail.com)

`🎓 Baoding University · Artificial Intelligence · Class of 2027` `📍 Hangzhou / Baoding, China`

</div>

## 🚀 Projects

- **[kb-agent](https://github.com/PandouPower/kb-agent)** — 企业知识库 Agent：LangGraph 确定性状态机替代自由 ReAct，可评测、可拒答、可溯源；BM25/向量/混合/重排四模式对比，自建 50 题评测集 hybrid_rerank 综合 1.0000，35 条 pytest 通过。
- **[pii-gateway](https://github.com/PandouPower/pii-gateway)** — 面向 LLM 应用的可逆 PII 脱敏网关：正则 + NER 识别、OpenAI 兼容代理、SSE 流式还原、SQLite 审计不落明文；v0.1.0 已发布，52 条 pytest 通过、CI 绿。
- **[pii-bench](https://github.com/PandouPower/pii-bench)** — 中文 PII 脱敏评测集：162 条合成样本 / 220 实体，同时统计漏检与误伤，all 模式 F1 0.9795，驱动修复 2 个 bug。
- **[feishu-bitable-mcp](https://github.com/PandouPower/feishu-bitable-mcp)** — 飞书多维表格 MCP Server：5 个工具、只读模式双层拦截、token 进程内缓存，38 条 pytest 通过。
- **[mosaic-memory](https://github.com/PandouPower/mosaic-memory)** — 跨服务统一用户记忆引擎：五类记忆、置信度累加、端级权限隔离、负反馈生成约束，69 条测试通过。

## 🔧 Open-source contributions

Learning in public, one PR at a time:

- [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) — 修复缓存中间件在父组件禁用后仍返回旧缓存，挂载生产者身份改为 provider 树路径
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — 修复向量检索未按相似度降序返回；修复 Read the Docs 预览 workflow 的 SHA 固定策略
- [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) — 修复 US_NPI 仅凭 Luhn 校验误报 PII
- [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) — 修复 Jira Server/DC 上 transition assignee 字段误发

## 💼 Experience

**杭州云映视界科技有限公司** — `AIGC 制作工程师` — `2026.08 – 2026.11`

海外漫剧自动化制作流程：参与自动流 skill 设计与优化，把整条视频逐帧分析改为**切片化校验**，只截取问题片段单独修改，降低算力与时间成本；统一资产图片与剧情脚本的提示词表格口径；承担资产、音色、视频、剪辑全流程制作。参与作品全平台累计播放 **2 亿+**。

## 🛠️ Toolbox

`Python` `FastAPI` `LangGraph` `LangChain` `RAG` `MCP` `pytest` `ruff` `SQLite` `PostgreSQL` `Redis` `Docker` `GitHub Actions` `React` `Linux`

---

<div align="center">

赚钱先换脑子。过程全公开，翻车也发 → [x.com/PandouPower](https://x.com/PandouPower)

</div>
