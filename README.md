<p align="center">
  <img src="https://avatars.githubusercontent.com/u/82080108?v=4" width="96" alt="Ze Zhang">
</p>

<h2 align="center">你好，我是张泽 👋</h2>

<p align="center">喜欢追踪 AI 的新进展，也爱第一时间上手试试新工具。<br>我相信，AI 会改变我们学习、工作和彼此协作的方式。</p>

我在复旦大学攻读电子信息硕士，研究 AI 与深度学习在实际场景中的应用。平时喜欢运动健身，也会把自己遇到的问题做成 AI 产品。

---

### 最近做的项目

| 项目 | 需求背景 | 技术选型与实现 |
| :--- | :--- | :--- |
| [Shortlink · LinkScope](https://github.com/Zero-lll/short-link) | 短链按分组存储，访问请求却只有域名和短码。系统需要定位目标分表，并及时识别失效链接。 | 基于 nageoffer/shortlink 二次开发。沿用 Redis 缓存和 ShardingSphere 分表路由，完善有效期校验、跨服务错误传递和到期提醒。 |
| [知屿 · 多 Agent 知识库](https://github.com/Zero-lll/agent-knowledge-hub) | 跨文档问答需要关联分散的实体信息，保留原文依据，并在资料变更后更新索引。 | 用 LangGraph 编排 4 个 Agent，以 Chroma 检索原文片段、Neo4j 补充实体关系，按文档来源增量更新两类索引。 |
| [Evolve · 训练计划管理](https://github.com/Zero-lll/Evolve) | 训练时间和身体状态经常变化，固定周计划难以适应临时调整。 | 用 Python 规则筛选满足时间和恢复要求的方案，再由 DeepSeek 结合训练记录辅助排序。模型不可用时回退到规则方案。 |
| [GUI Intelligence Lab](https://github.com/Zero-lll/GUI-Intelligence-Lab) | 网页助手选型需要在相同任务下比较模型的控件定位能力，并能复查误差来源。 | 用 FastAPI 和 SQLite 管理评测任务与历史结果。统一截图、指令和坐标格式，在 585 张网页截图、1,763 个标注目标上对比 5 款模型。 |
| [Insight Copilot](https://github.com/Zero-lll/Insight-Copilot) | 竞品反馈分散在多个 GitHub 仓库，需求评审需要同时核对问题频次、原帖和反例。 | 用 SQLite 保存 6 款 AI 创作工具的 25,238 条主帖，结合 FTS5 全文检索与 FAISS 向量检索筛选候选，再由 Agent 逐条判读。 |

### 技术实践与取舍

**Evolve · 区分缺失记录与明确漏练**

训练日记存在缺失值。将空白日期直接计为漏练，会高估计划冲突的频率。我只统计用户明确记录的漏练事件，结合近四周的安排识别重复冲突。用户可以预览调期方案，确认后才会写入计划。

**GUI Intelligence Lab · 区分标注命中与任务完成**

一次论坛页面评测中，三个模型都定位到右侧的「Create page」入口，标注框却在左侧。我保留原始坐标评分，将各模型的预测点叠加到截图上，单独复核存在多个候选入口的样本。两个入口是否等效，仍需通过实际交互验证。

**Insight Copilot · 控制跨产品比较中的检索偏差**

不同仓库的发帖量和检索覆盖率存在差异，直接比较命中数容易误判问题的普遍程度。我将比较范围限定在同一时间窗口，分别记录主帖总量、检索候选数和有效判读数。Agent 对样本较少的一方补充检索并查找反例，证据不足的结论标记为待验证。

---

<sub>常用工具　 Python · Java · SQL · Pandas · FastAPI · Streamlit</sub>
