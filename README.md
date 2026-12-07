<div align="center">

# 🧭 llm-portfolio

### LLM 工程作品集

<br>

<p>
  从零手搓 Transformer，到 LoRA 微调、GRPO 强化学习、AWQ 量化部署 ——<br>
  把大模型工程链路一段一段跑通，并留下可复现、可被追问的记录。
</p>

<p>
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-From%20Scratch-ee4c2c?style=flat" />
  <img alt="LoRA" src="https://img.shields.io/badge/LoRA%20%2F%20PEFT-Fine--Tuning-4c8bf5?style=flat" />
  <img alt="GRPO" src="https://img.shields.io/badge/GRPO-Agentic%20RL-d94a45?style=flat" />
  <img alt="AWQ" src="https://img.shields.io/badge/AWQ-INT4%20Quantization-7b5cd6?style=flat" />
</p>

<p>
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-Orchestration-1c3c3c?style=flat" />
  <img alt="RAGAS" src="https://img.shields.io/badge/RAGAS-Evaluation-6f42c1?style=flat" />
  <img alt="SwanLab" src="https://img.shields.io/badge/SwanLab-Experiment%20Tracking-258f4b?style=flat" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-306998?style=flat" />
</p>

<p>
  <a href="#-项目介绍">项目介绍</a> ·
  <a href="#-关键结果">关键结果</a> ·
  <a href="#-总览速览">总览速览</a> ·
  <a href="#-一大模型架构">大模型架构</a> ·
  <a href="#-二模型训练微调">训练微调</a> ·
  <a href="#-三强化学习">强化学习</a> ·
  <a href="#-六其他知识">其他知识</a> ·
  <a href="#-关于我">关于我</a>
</p>

<p>
  <a href="https://github.com/pk7j7sqryy-ops/llm-portfolio">
    <img alt="visitors" src="https://komarev.com/ghpvc/?username=pk7j7sqryy-ops%2Fllm-portfolio&amp;label=visitors&amp;color=1283c3&amp;style=flat" />
  </a>
</p>

</div>

---

## 📌 项目介绍

&emsp;&emsp;这是一份**面试作品地图**。我把 GitHub 上公开的仓库按技术方向重新归档，方便面试官在 3 分钟内判断我做过什么、做到了多深。这个仓库主要做三件事：

1. **把链路跑通**：从 Transformer 的每一层，到 LoRA 微调、GRPO 强化学习、AWQ 量化部署，每一段都有能跑的代码和真实的训练记录。
2. **把指标摆出来**：每个项目都写清了基线 → 结果的对比数字，显存降了多少、RPS 涨了多少、pass@1 翻了几倍，全部可复现、可被追问。
3. **把工程细节留下**：数据怎么构建、reward 怎么设计、量化后精度怎么对齐、压测怎么压，这些容易在面试里被问住的环节都落在仓库里。

&emsp;&emsp;每个项目标注了：**一句话简介 + 核心技术点 / 亮点 + 可点击跳转**。下面先给一张关键结果速览，再按方向逐项展开。

> *&emsp;&emsp;我做了 6 年安全工程师，转大模型方向最难的不是啃论文，而是「没有卡」。动辄 4 卡、8 卡的训练方案，训推一体的高耦合框架，光把环境配通就能劝退大半人。*

> *&emsp;&emsp;后来接触到远程训练 API 这类基础设施，才第一次在单卡甚至无卡的环境里，把 LoRA 微调、GRPO 强化学习、AWQ 量化部署这一整条链路真跑通了。跑通之后我发现，论文里最核心的东西往往只有几行公式，剩下的工程噪声是可以剥掉的。*

> *&emsp;&emsp;所以我把做过的东西都留在这里：能跑通的代码、能复现的实验配置、能被追问的指标数字。这里的每个项目都在回答同一个问题 —— 这件事，我做到了多深。*

> ⚠️ 说明：账号下另有少量 **fork** 的参考仓库（`agentic-rl-lab`、`deepseek-harness`、`awesome-*` 等），属学习参考资料而非个人原创作品，故不纳入以下清单。

---

## 📈 关键结果

| 项目                | 关键指标                       | 变化                   |
| ----------------- | -------------------------- | -------------------- |
| **Text2Sql-GRPO**  | pass@1                     | 38.78% → **77.55%**（+38.77pt，翻倍） |
| **e-commerce-xr-dpo** | 客服 Agent 决策质量         | DPO 训练收益设计（未启动）        |
| **pytrio_jev**     | Intern-Decision 5 项评测平均准确率  | 76.30% → **83.37%**（+7.07%） |
| **pytrio_jev**     | AWQ INT4 参数显存             | 9.31 GiB → **4.22 GiB**（-54.7%） |
| **pytrio_jev**     | 512token / 128 并发 RPS       | 7.00 → **13.48**（+92.57%） |
| **pytrio_jev**     | P99 延迟                     | 28.03s → **9.50s**（-66.11%） |
| **js-sft**         | RAGAS 五项指标评测               | SFT 前后完整消融对比          |

---

## 🗺️ 总览速览

| 方向        | 项目                                                                                     | 一句话定位                                          |
| --------- | -------------------------------------------------------------------------------------- | ---------------------------------------------- |
| 模型架构      | [llm-arch](https://github.com/pk7j7sqryy-ops/llm-arch)                                 | draw.io 逐层拆解 Qwen3 Decoder 前向链路                |
| 模型架构      | [Transformer-From-Scratch](https://github.com/pk7j7sqryy-ops/Transformer-From-Scratch) | PyTorch 从零实现 Encoder–Decoder Transformer 并训练翻译 |
| 训练微调/部署量化 | [pytrio\_jev](https://github.com/pk7j7sqryy-ops/pytrio_jev)                            | LoRA 微调 + AWQ 量化 + 推理部署 Jev 决策模型全流程            |
| 训练微调      | [js-sft](https://github.com/pk7j7sqryy-ops/js-sft)                                     | RAG 生成侧 SFT 消融实验与 RAGAS 评测                     |
| 强化学习/GRPO | [Text2Sql-GRPO](https://github.com/pk7j7sqryy-ops/Text2Sql-GRPO)                       | GRPO 强化学习把 Text2SQL 正确率翻倍                      |
| 强化学习/DPO  | [e-commerce-xr-dpo](https://github.com/pk7j7sqryy-ops/e-commerce-xr-dpo)               | 电商客服 Agent 的 DPO 训练工作区与评测闭环设计                 |
| 其他知识      | [Three\_Monkeys\_Toolbox](https://github.com/pk7j7sqryy-ops/Three_Monkeys_Toolbox)     | AI / 安全 / Skill 工程化个人项目集合                      |
| 其他知识      | [dsh-Dynamic-Island](https://github.com/pk7j7sqryy-ops/dsh-Dynamic-Island)             | DeepSeek Harness「灵动岛」Agent 状态插件                |
| 其他知识      | [dsh-token-pet](https://github.com/pk7j7sqryy-ops/dsh-token-pet)                       | DeepSeek Harness「布布」Token 用量 + 天气插件            |

---

## 🏗️ 一、大模型架构

> 从论文公式到可运行代码 / 可视化图，把 Transformer 变体的内部结构吃透。

### 🔹 [llm-arch](https://github.com/pk7j7sqryy-ops/llm-arch)

用 draw.io（`.drawio`）逐层拆解主流大模型内部结构，把 Transformer 变体从论文公式落成一张张能看清**数据流与维度变化**的架构图。

- **核心技术点 / 亮点**
  - 完成 **Qwen3 单个 Decoder Layer 完整前向链路**：`TokenID → Embedding → Self-Attention → FFN/MoE → logits`
  - 拆解 `W_Q / W_K / W_V` 投影、RoPE 旋转位置编码、`QKᵀ` 打分 → Softmax → 加权 `V`
  - 标注 **MLA 低秩压缩**（`K'/V'` 128→8 压缩 KV 缓存）与 **MoE 稀疏激活**（路由概率）
  - 预留 DeepSeek-V4 / DeepSeek-R1 后续架构

### 🔹 [Transformer-From-Scratch](https://github.com/pk7j7sqryy-ops/Transformer-From-Scratch)

用 PyTorch 从零实现 Encoder–Decoder Transformer，以英中翻译为完整训练与推理任务，走通数据预处理 → 训练 → 评估 → 服务全流程。

- **核心技术点 / 亮点**
  - 手写 Token Embedding、正弦位置编码、Scaled Dot-Product Attention、多头自注意力、Cross-Attention
  - 实现 Padding / Causal Mask、残差连接、LayerNorm、FFN、Encoder/Decoder 堆叠
  - Label Smoothing、训练循环、checkpoint、贪心解码
  - 基于 OPUS-100 英中语料完成翻译任务，并封装 **FastAPI 推理接口**

---

## 🎯 二、模型训练微调

> 监督微调（SFT）落地到真实业务场景，并用评测闭环验证效果。

### 🔹 [pytrio\_jev](https://github.com/pk7j7sqryy-ops/pytrio_jev)

决策模型（Jev）全流程工程实践，走通「数据 → 基线 → 训练 → 评估 → 部署 → 量化」六大环节，覆盖 LoRA 微调、AWQ 量化与推理部署。

- **核心技术点 / 亮点**
  - 2160 条数据、2 epoch（312 步）LoRA 微调，对齐 Intern-Decision 榜单 5 项评测平均准确率 **76.30% → 83.37%（+7.07%）**
  - **AWQ INT4 量化**：参数显存 9.31 GiB → 4.22 GiB（**-54.7%**）
  - 512token / 128 并发压测：RPS **7.00 → 13.48（+92.57%）**，P99 延迟 28.03s → 9.50s（**-66.11%**）
  - 覆盖温度校准、量化后精度评估、部署一致性对齐等工程细节

### 🔹 [js-sft](https://github.com/pk7j7sqryy-ops/js-sft)

针对智库 RAG 知识库生成侧引入 SFT 的完整消融实验记录：数据构建 → LoRA 训练 → RAGAS 五项指标评测 → 结论复盘。

- **核心技术点 / 亮点**
  - 沿 **RAGAS 五项指标**（Faithfulness / Answer Relevancy / Context Precision / Context Recall / Answer Correctness）做前后对比
  - 完整实验链路：`sft-data.py` 从真实 RAG 回答采集 prompt 生成 ShareGPT JSONL → PyTRIO 执行 LoRA SFT
  - 生成「参考内容不足」拒绝样本提升鲁棒性，梯度裁剪（grad norm）等配置带单元测试
  - 输出 HTML 指标对比报告（跨实验折线图 + 相邻实验差值标注）

---

## 🚀 三、强化学习

> Agentic RL：用 GRPO 拉准确率、DPO 对齐偏好，把真实任务的决策质量提上去。

### 🔹 [Text2Sql-GRPO](https://github.com/pk7j7sqryy-ops/Text2Sql-GRPO)

围绕 Text-to-SQL 的 GRPO 强化学习实验链路：从现有 DataAgent 采集 SQL 生成 prompt 与 gold 结果，独立多次采样分析奖励分布，再在线采样训练 LoRA 策略模型。

- **核心技术点 / 亮点**
  - **GRPO 后 pass@1 从 38.78% → 77.55%（+38.77pt，翻倍）**，pass@8 达 79.59%
  - LangGraph 编排 DataAgent + PyTRIO 训练客户端，基座模型 `Qwen/Qwen3.5-4B`
  - SQLAlchemy async + asyncmy 连接 MySQL，训练奖励在库上执行 SQL / `EXPLAIN` 并读结果
  - SwanLab 全程记录训练曲线，实验可复现

### 🔹 [e-commerce-xr-dpo](https://github.com/pk7j7sqryy-ops/e-commerce-xr-dpo)

电商客服 Agent 的 **DPO 训练工作区**：用评测找出「模型值得训练的问题」，再用同题对照证明训练收益。以订单与物流为主场景，对齐客服最终回复的四种决策（`ANSWER` / `CLARIFY` / `DECLINE` / `REQUEST_HANDOFF`），基座 `Qwen3.5-4B`、全程不启用 JEV。（v0.1 设计稿，训练尚未启动）

- **核心技术点 / 亮点**
  - 一套可落地的**评估指标体系**：任务成功率、工具选择/参数/调用准确率、无依据作答率、误拒率、转人工召回/精确率、事实准确率等，并定义指标与标注字段、运行字段的映射关系
  - **四类数据分区隔离**：业务回归集 / 训练开发集 / 独立 holdout / 高风险门禁集，训练调参前冻结 holdout，避免数据泄漏
  - 单条样本字段草案（`expected_types` / `allowed_tool_sequences` / `required_tools` / `success_criteria` 等）与「规则判分优先 + 人工抽验兜底」的评估方式
  - **安全门禁**：越权或未经允许的写操作不算进平均分，确认发生一次即不通过

---

## 🧠 四、推理

> 推理优化与部署实践沉淀在 `pytrio_jev` 中（AWQ 量化、吞吐/延迟压测），本方向暂无独立仓库。

---

## 📦 五、量化

> 量化优化实践沉淀在 `pytrio_jev` 中（AWQ INT4、显存 -54.7%、RPS +92.57%），本方向暂无独立仓库。

---

## 🛠️ 六、其他知识

> 工具链沉淀：安全背景 × AI 工程化，以及面向 DeepSeek Harness 生态的插件开发。

### 🔹 [Three\_Monkeys\_Toolbox](https://github.com/pk7j7sqryy-ops/Three_Monkeys_Toolbox)

个人 AI / 安全 / Skill 工程化项目集合，融合 6 年安全工程师背景与 AI 工具化沉淀。

- **核心技术点 / 亮点**
  - **Agent Skill 集合**：跨 TRAE / Claude Code / Codex / Cursor / Cline 兼容，一键安装
  - 自研 `interview-question-tracker`（技术问答自动归档面试题集）、`redact-sensitive-paths`（推送前脱敏）、`daily-study-digest`（主动复盘）等技能
  - **3Monkeys Sentinel**：AI 网络安全 Agent（双层检测 + Agent 推理循环）
  - Ailearn 离线学习系统（SM-2 间隔重复 + 本地 Ollama AI 辅助）

### 🔹 [dsh-Dynamic-Island](https://github.com/pk7j7sqryy-ops/dsh-Dynamic-Island)

DeepSeek Harness（DSH）「灵动岛」插件：页面顶部居中的 Agent 状态活窗，苹果灵动岛式交互。

- **核心技术点 / 亮点**
  - 折叠胶囊 + 状态色联动（运行中绿 / 待审批黄 / 出错红 / 空闲灰）
  - **token 实时指标**：输入 / 输出 / 总消耗、上下文占用率（>80% 黄、>95% 红告警）
  - 多会话隔离、跟随 `--dsw-alias-*` 主题令牌亮暗自适应、一键导出 JSON 统计

### 🔹 [dsh-token-pet](https://github.com/pk7j7sqryy-ops/dsh-token-pet)

DeepSeek Harness（DSH）插件：会话头部右上角嵌入卡通「布布」玩偶，实时展示 Token 用量 + 天气。

- **核心技术点 / 亮点**
  - 卡通用量小部件：上下文占用进度条、输入/输出/缓存读写明细、上下文构成拆解
  - IP 定位（ipwho.is）+ Open-Meteo 实时天气 + 3 天预报 + 极端天气预警（雨雪粒子动画）
  - 内联 SVG 玩偶表情随用量变化，Token 零请求（复用宿主投影），跟随主题色自适应

---

## 📊 技术栈总览

| 领域      | 涉及技术                                                              |
| ------- | ----------------------------------------------------------------- |
| 深度学习    | PyTorch、Transformers、LoRA / PEFT                                  |
| 强化学习    | GRPO、PyTRIO、Agentic RL                                            |
| 编排 / 工程 | LangGraph、LangChain、FastAPI、SQLAlchemy、MySQL、Qdrant、Elasticsearch |
| 评测      | RAGAS、SwanLab、pass@k、RPS / P99 压测                                 |
| 量化 / 部署 | AWQ INT4、显存优化、吞吐/延迟调优                                             |
| 前端 / 插件 | DeepSeek Harness（DSH）、Cordis、原生 JS、SVG                            |

---

## 🙌 关于我

- **sunqiyu** · 北京 · LLM / RAG / Agent 开发者
- 6 年安全工程师背景，现深耕 **AI + 安全** 方向
- 关注方向：大模型架构、训练微调、Agentic RL、推理部署与量化
- GitHub：[github.com/pk7j7sqryy-ops](https://github.com/pk7j7sqryy-ops)

---

<div align="center">

**感谢浏览，欢迎 Star ⭐ 交流**

</div>
