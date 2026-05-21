# AgentOps Monitor

AgentOps Monitor 是一个面向多 Agent 工作流的运行监控与自动评估系统。项目用于记录 Planner、Executor、Reviewer 等 Agent 节点在任务执行过程中的模型调用、Token 消耗、运行耗时、执行状态、失败原因和质量评分，并通过可视化 Dashboard 展示任务成功率、平均成本、平均耗时和 Prompt 版本效果。

## 核心功能

- Dashboard 数据看板：展示任务成功率、平均 Token 成本、平均耗时和质量评分。
- Trace 执行日志：追踪每次任务从 Planner 到 Executor 再到 Reviewer 的完整链路。
- 模型效果对比：对比 Claude、GPT、Gemini、DeepSeek 等模型的质量评分、成本和稳定性。
- Prompt 版本管理：记录不同 Prompt 版本的胜率、平均得分和失败率。
- 异常提醒：自动识别高成本、低评分、长耗时和结构化输出失败等问题。

## 技术栈

- Frontend: React / Vite / Tailwind CSS / Recharts
- Backend: FastAPI / LangGraph / SQLite or PostgreSQL
- Agent: Planner Agent / Executor Agent / Reviewer Agent / Ops Monitor

## 运行方式

```bash
npm install
npm run dev
```

本 Demo 中的 `index.html` 可直接在浏览器中打开查看静态演示效果。
