# Research Brief

## Problem Statement

研究骨架序列中的重复运动与周期结构如何被编码为可解释、可组合、能与自然语言语义对齐的表示，并用于具备跨动作、跨速度、跨视角或跨数据集泛化能力的视频/运动理解任务。

当前工作假设是：与其只回归一个周期长度或重复次数，不如把运动分解成多个周期 token，再让这些 token 与文本语义空间对齐，从而表示“什么动作在重复、以何种节律重复、局部阶段如何变化”。这仍是待验证假设，不是已冻结贡献。

## Initial Architecture Hypothesis

`skeleton sequence -> motion encoder -> periodic decomposition module -> n periodic tokens -> text encoder/alignment -> semantic periodic representation`

需要通过文献和小规模实验决定的关键设计包括：周期 token 的定义与数量、分解域（时域/频域/多尺度/相位）、文本监督来源、对齐目标，以及最终任务是重复计数、周期定位、动作语义理解、检索、问答还是多任务组合。

## Context

- 目标 venue：ICASSP。
- 参考输入：`recommend paper/` 下 5 篇论文，涵盖重复动作计数、骨架语言监督、语言对齐姿态估计、人类运动 VLM 和文本驱动运动生成/编辑。
- 质量目标：实验规格、基线完整性、消融、泛化评估、可复现性和作图质量至少达到参考论文水平，并在主张所需的证据维度上超过它们。
- 图形交付：Introduction/Motivation 与 Method Architecture 分工明确；最终用 Codex 内嵌 PowerPoint 工作流输出可编辑矢量源，并进行逐页实际渲染 QA。

## Constraints

- 研究流程：严格遵循项目本地 ARIS 流水线和证据门槛。
- 模型策略：所有语义生成与评审参与者统一使用 `gpt-5.6-sol`，禁止 Claude 或其他模型家族。
- 审查含义：同家族语义评审只能记为 provisional；deterministic gate 可接受执行或完整性状态。
- 实验门槛：文献、novelty、任务定义和研究合同冻结前不得启动 GPU 主实验。
- 公开仓库：建立独立 public GitHub 仓库并持续提交；第三方论文 PDF 不直接再分发。
- 写作语言：过程文档以中文为主，投稿 LaTeX 与图中文字使用规范学术英文。

## Minimum Convincing Evidence

- 与最接近的周期/重复动作计数、骨架语言、motion-language 与通用 VLM 方法做公平比较。
- 至少包含跨数据集或跨动作泛化，而不仅是同分布随机划分。
- 明确证明周期 token 不只是额外参数：需要替代分解、token 数量、文本对齐、无文本、无周期、时域/频域等消融。
- 对计数、周期定位或语义理解的每个主张分别绑定指标与数据切片。
- 报告参数量、训练/推理成本、随机种子、方差或置信区间以及失败案例。
- 所有表格数字必须可追溯到冻结配置与原始结果文件。

## Non-Goals

- 不因“VLM”标签而强行采用超大生成模型或与任务无关的视觉输入。
- 不把 Introduction 图画成网络结构缩略图，也不把 Architecture 图简化成口号海报。
- 不在没有实验支持时声称通用视频理解、因果解释或开放世界泛化。
- 不通过省略强基线、使用不一致输入或不对等预训练来制造提升。

## Open Decisions

- 主任务和主 benchmark：计数、周期定位、检索/分类、问答，或其中一个主任务加辅助任务。
- 输入：2D skeleton、3D skeleton，或二者兼容；是否允许 RGB teacher 或只在训练期使用语言 teacher。
- 文本监督：动作标签扩展、LLM 生成描述、人工描述、视频字幕或现有 motion-language 数据。
- 周期分解：显式频谱/小波/自相关、可学习 filter bank、phase-aware attention 或混合方案。
- 预训练与冻结策略：文本编码器、motion encoder、轻量适配器的可训练范围。
- 可用算力、数据许可和最终时间表。

## Immediate Next Step

完整逐页审计 5 篇本地参考论文与上一论文的图形/ARIS 资产；随后做近两年外部检索和 novelty 攻击，再提交候选任务定义与方法选择，不直接进入实现。
