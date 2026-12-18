# AIStudy · 人工智能交互式图解课程

一份**能读完、能串起来**的人工智能学习路线图：每页都是**自包含的单文件 HTML**，离线可读，配大白话类比、图解和可动手的交互演示，页末还有带解析的自测题。

从「一个神经元怎么学习」出发，一路走到 CNN / RNN / Transformer、生成模型、强化学习、大语言模型，再到 RAG、Agent 等工程实践；另含经典机器学习与大模型进阶两条支线。

## 快速开始

直接用浏览器打开总目录：

```text
courses/index.html
```

若想让交互演示更稳定，可在仓库根目录起一个本地服务：

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/courses/
```

无需安装依赖，所有样式与脚本都内联在 HTML 中。

## 目录结构

```text
AIStudy/
├── README.md          # 本说明文件
├── .gitignore         # 排除本地视频产物 mp4/ 与编辑器文件
├── courses/           # 全部课程页（27 个单文件 HTML，库内主体）
│   ├── index.html     # 总目录 / 学习地图 —— 建议从这里开始
│   ├── llm-track.html # 大模型进阶支线总览
│   └── ...            # 各课程页，相互之间用相对链接串联
└── mp4/               # 本地视频化试点产物，仅在本地保留，不入库
```

根目录只保留说明文件；课程页统一放在 `courses/`，页间相对链接（如 `agent.html`、`index.html#roadmap`）在移动后仍然有效。

## 学习地图

### 主线：深度学习 → 大模型

| 阶段 | 课程页 | 时长 | 讲什么 |
| --- | --- | --- | --- |
| 01 基础 | [神经网络基础](courses/nn-basics.html) | 4h | 神经元、激活、损失、反向传播 |
| 02 训练 | [训练与优化](courses/training.html) | 4h | 优化器、归一化、正则化、指标 |
| 03 分支 | [卷积神经网络](courses/cnn.html) / [序列模型](courses/sequence.html) / [时间序列 AI](courses/time-series.html) | 各 3h | 局部感受野与 CV 任务地图；RNN/LSTM/seq2seq；趋势季节与按时间回测 |
| 04 核心 | [Token 与 Embedding](courses/token.html) / [Transformer](courses/transformer.html) | 3h / 5h | 文字如何变成向量；注意力、多头与完整架构 |
| 05 生成 | [生成模型](courses/generative.html) | 4h | 自回归 / VAE / GAN / 扩散 |
| 06 决策与应用 | [强化学习](courses/rl.html) / [大语言模型](courses/llm.html) | 3h / 4h | 从奖励中学习；预训练、SFT、RLHF、MoE、多模态与 AGI |

### 支线 A：经典机器学习

[K 近邻](courses/knn.html) · [线性模型](courses/linear.html) · [决策树](courses/decision-tree.html) · [集成学习](courses/ensemble.html) · [朴素贝叶斯](courses/naive-bayes.html) · [聚类与降维](courses/clustering.html) · [搜索与优化](courses/search.html)

这些模型方法层面并未过时：随机森林仍是表格竞赛常胜将军，KNN 的「找最近邻」是理解 ANN 检索的基础，PCA 仍是降维默认动作。

### 支线 B：大模型进阶

| 课程页 | 时长 | 讲什么 |
| --- | --- | --- |
| [预训练工程](courses/llm-training.html) | 4h | Scaling、数据、并行、联邦、稳定性 |
| [微调](courses/fine-tune.html) | 4h | SFT、LoRA、迁移学习、数据配比 |
| [蒸馏](courses/distillation.html) | 3h | 软标签、师生、拒绝采样 |
| [推理与部署](courses/llm-inference.html) | 4h | 采样、KV Cache、量化、成本 |
| [RAG](courses/rag.html) | 4h | 分块、向量索引（HNSW/IVFFlat）、BM25 混合检索、重排、生成与评估 |
| [Agent 开发](courses/agent.html) | 4h | ReAct、工具调用、Agent Skills、MCP 协议、记忆、多 Agent 协作与 Harness |
| [评测与对齐](courses/llm-eval.html) | 3h | 基准、Judge、奖励模型、安全 |

[总览页](courses/llm-track.html) 把这条支线串成一条路线。

## 建议排期（大模型进阶支线，约 4 周）

| 周 | 主题 | 动手任务 |
| --- | --- | --- |
| 1 | llm-training + fine-tune | 算一次 7B 模型训练显存；用 LoRA 微调一个小模型 |
| 2 | distillation + llm-inference | 用大模型生成的数据蒸馏更小的学生模型；算 KV Cache 并用 vLLM 跑本地模型，对比温度与 top-p |
| 3 | rag + agent | 搭本地文档 RAG（分块 + 向量索引 + BM25 混合检索 + 重排）；给 Agent 接 2 个工具与 1 个 MCP server，试写一个 Skill，并记录 trace |
| 4 | llm-eval | 建最小业务评测集，加 LLM Judge 双向评审与安全红队用例集 |

时间只是参考：零基础可拉到 16 周，有工程背景 4 周也够。重要的是每周都有可运行的产物。

## 页面特色

- **大白话 + 图解**：先建立直觉，再上公式与工程细节。
- **可交互演示**：ReAct 循环、参数校验、混合检索打分、重排对比、成功率计算器等。
- **交叉链接**：每页末尾「关联的知识」把前后知识点接成一张网。
- **自测题**：点选项立刻看解析，用于检验是否真的懂了。

## 最近更新

- **Agent 页**：新增 Agent Skills（`SKILL.md`、渐进披露、与 tool/prompt 的区别）与 MCP 协议讲解（JSON-RPC 2.0、`initialize` 握手、capabilities 协商、常用 method 与安全边界）。
- **RAG 页**：新增向量索引章节（HNSW 分层近邻图与 `M`/`efConstruction`/`efSearch`，IVFFlat 倒排桶与 `nlist`/`nprobe`，PQ 压缩），BM25 与混合检索含可交互打分演示。

## 关于 `mp4/`

`mp4/` 是「课程页 → 无人出镜视频课」的本地试点产物（约 138MB），仅在本地保留，**未提交到 Git**，已由 `.gitignore` 排除。其中 `mp4/scripts/build_video.py` 读取 `courses/time-series.html` 生成视频，需要本地安装 Python 依赖与 Chromium。

## 说明

仅供学习交流；页面内数值均为教学示意，外链资料的版权归原作者所有。
