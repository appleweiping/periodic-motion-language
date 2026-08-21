# Local Reference and Visual-System Audit

**Generated**: 2026-08-21 23:20:25 +08:00

**Scope**: `recommend paper/` 中 5 篇用户提供论文，以及上一 TempoRAC 稿件的最终 PDF、活跃 PPTX 与 ARIS 证据链

**Method**: 每篇 PDF 逐页文本读取、关键页面实际渲染检查、表格/公式/实验规格交叉核对
**Authority**: `0`。本文档是 research-lit 输入证据，不是 novelty verdict、方法冻结、实验许可或投稿完成声明。

## Executive Findings

当前原始设想：

`skeleton sequence -> motion encoder -> periodic decomposition -> n periodic tokens -> text encoder/alignment -> semantic periodic representation`

不能直接作为投稿贡献。三个最强先例分别占据了它的主要组成：

1. **CountLLM (CVPR 2025)** 已实现 `video encoder -> periodicity transformer + n learnable queries -> n periodic representations/tokens -> LLM + text prompt -> count`。仅把 RGB encoder 换成 skeleton encoder 会被视为输入模态替换。
2. **LangPose (WACV 2026)** 已实现 `2D skeleton sequence -> MotionBERT-style encoder -> global motion token <-> BERT text encoder -> shared motion-language representation`。仅把一个 global token 扩展为多个 token，仍像普通 token expansion。
3. **DeepPhase (TOG/SIGGRAPH 2022) 与 WaMo (ACM MM 2026)** 分别占据多通道 amplitude/frequency/offset/phase 运动分解，以及 joint-wise wavelet multi-frequency motion-text alignment。因而“周期分解 + 文本对齐”本身也不新。

若继续，dominant contribution 必须转向可验证的**结构化周期语义**，例如每个 token 对应确定的周期实例或成分，并显式携带 frequency/period、phase、amplitude、time support、body-part support、confidence、trend/residual 中的若干项；同时需要直接评价 query-conditioned count/localization/phase 或 fine-grained periodic retrieval，证明它不能被 generic queries、global motion token 或普通 wavelet features 替代。

---

## 1. CountLLM: Towards Generalizable Repetitive Action Counting via Large Language Model

- **文件**: `recommend paper/2503.17690v2.pdf`
- **SHA-256**: `073e8bd9edda27926612026578318cda2c28141ea4a0473ada55dce8705119f2`
- **出处**: CVPR 2025；11 页。
- **任务**: RGB 视频上的 repetitive action counting，被改写为固定 periodic prompt 条件下的 VQA/自回归数值生成。

### 方法闭环

- Video Swin 或 VideoMAE 输出帧级视频特征。
- 12 层 periodicity transformer 使用 **64 个固定数量的 learnable queries**，经 cross-attention 得到 `n` 个 periodic representations。
- projector 把它们映射为 LLM 维度的 periodic tokens，与文本 token 拼接后送入 Vicuna-7B。
- 输出格式 `[abcd,e,f]`：四位十进制 count，加首尾 incomplete-cycle 二值标记；长视频通过相邻 clip 的边界逻辑合并。
- 三阶段训练：WebVid-10M semantic alignment、RAC periodicity alignment、instruction tuning；视频 encoder 与 LLM attention 使用 LoRA rank 16。

### 实验规格与结果

- 数据：RepCount、UCFRep、Countix、OVR-Kinetics。
- stage 1：16 帧、10 epochs；stage 2：50 epochs；stage 3：32 帧、50 epochs；测试 clip 固定 32 帧。
- 硬件：8 × NVIDIA A100。
- VideoMAE 版本：RepCount `0.162 MAE / 0.639 OBO`；UCFRep `0.116 / 0.839`；Countix `0.215 / 0.801`。
- OVR-Kinetics：`0.26 MAE / 0.65 OBO`。
- 去 periodicity description：`0.305 / 0.476`；去 decimal string：`0.392 / 0.387`；无 alignment：`0.402 / 0.368`；无 periodicity transformer：`0.498 / 0.260`。

### 复现与科学缺口

- 未给 batch、optimizer、learning rate、训练时长、query/projector dimension、随机种子或误差条。
- 固定 64 个 query 没有可验证的 frequency/phase/body-part/cycle-instance 语义。
- 输出只含 count 和 clip-boundary 标记，不含周期位置、相位、周期长度或多成分解释。
- 7B LLM 与 8×A100 成本高；论文自己承认需要轻量化。

### 对本项目的硬约束

- 不得把“多个 learnable periodic queries/tokens + 文本”作为主创新。
- 不得把 skeleton 替代 RGB 作为主创新。
- 必须设计与 CountLLM 的等参数 generic-query 对照，并在 count 之外评价结构化周期信息。

### 图形语言

- Fig. 2 的单一左到右流程、白底、低饱和蓝/紫/黄/绿和 token 色彩区分值得借鉴。
- 火焰/雪花图标、长 prompt 框和重复紫色 query 方块偏演示稿；新图应以真实可解释周期成分替代装饰性 token。

---

## 2. LangPose: Language-Aligned Motion for Robust 3D Human Pose Estimation

- **文件**: `recommend paper/Liao_LangPose_Language-Aligned_Motion_for_Robust_3D_Human_Pose_Estimation_WACV_2026_paper.pdf`
- **SHA-256**: `9d54395f4dea71223074b5b56ac95530ff93aefa11fc897b30a1fc60809e19c7`
- **出处**: WACV 2026；11 页，PDF 中未包含正文反复引用的 supplementary。
- **任务**: 用语言对齐预训练改善遮挡/高动态条件下的 2D-to-3D pose lifting；推理阶段删除文本编码器。

### 方法闭环

- 输入 `T x J x C` 的 2D skeleton sequence。
- 5 层 MotionBERT 式 pose encoder，加 `<POSE>` token；浅层 token 经 learnable joint pooling 得全局 motion representation。
- 3 层 pretrained BERT 的 `<CLS>` 表示作为文本分支；motion/text 做全局对比对齐。
- 预训练同时做 masked body part、masked temporal window、3D reconstruction 与 velocity；微调只保留 pose encoder 和 regression head。
- 总损失公开为 `0.5 L_con + 1 L_3D + 20 L_v`；其 modified InfoNCE 用 KL/focal 形式，但 soft target `y_j` 的构造没有闭合定义。

### 实验规格与结果

- BABEL/AMASS 预训练；两个正交相机投影到 2D；Human3.6M 与 MPI-INF-3DHP 评测。
- 单张 H100、batch 16、243 frames、AdamW、300 epochs。
- Human3.6M：`36.7 MPJPE / 31.3 P-MPJPE / 47.0 H-MPJPE`；总体不优于 RePose，但 difficult subset 最优。
- MPI-INF-3DHP：`98.9 PCK / 87.0 AUC / 15.5 MPJPE`；TCPFormer 三项均更优。
- MotionBERT baseline 到完整模型仅改善 H36M P1 `37.5 -> 36.7`，主要收益集中在困难动作 P3 `49.0 -> 47.0`。

### 复现与科学缺口

- 未给 learning rate、scheduler、weight decay、warmup、hidden dimension、正负样本数、temperature、focal gamma、mask ratio、window 范围、噪声强度、训练时长或 seeds。
- body-part mask 类别存在重叠，modified InfoNCE 没有完整软标签定义。
- H36M 使用 detected 2D，MPI 使用 GT 2D，跨表不能直接解释为跨数据集鲁棒性。
- t-SNE 同时改变 pooling 方式，不能单独把可视化差异归因于语言对齐。

### 对本项目的硬约束

- “skeleton sequence 与 text encoder 共享语义空间”已被占据。
- 必须含 LangPose/MotionBERT-style global alignment，以及同参数量 multi-token 但无 periodic decomposition 的对照。
- 文本监督必须描述周期属性或局部时序，而不能只有 action label。

### 图形语言

- Fig. 1 上下双流、共享左到右方向、短距离中央对齐节点值得借鉴。
- 该图没有 regression head、3D output 和 pretrain/fine-tune 边界，不能作为完整 Architecture Figure；新图不得用 abbreviation box 修补关键数据流。

---

## 3. Pose2Lang3D: Distilling 3D Reasoning from 2D Skeletons via Language Supervision

- **文件**: `recommend paper/Rongali_Pose2Lang3D_Distilling_3D_Reasoning_from_2D_Skeletons_via_Language_Supervision_CVPRW_2026_paper.pdf`
- **SHA-256**: `286923f6dd06479768cd1dc1483faf62f99335e38e107ea98ed4b38c7a1612ea`
- **出处**: CVPR Workshop 2026；10 页。
- **任务**: 训练期用 3D skeleton 与语言，把 3D 推理蒸馏到测试期仅 2D skeleton 的 pose VQA/captioning。

### 方法与报告数字

- 2D PoseFormer、3D ST-GCN、CLIP text；U-Net 去噪后做 2D/3D/caption 对齐和 global-local distillation，再接 MiniGPT/Vicuna。
- Human3.6M 中约 80K pose pairs；描述来自人工模板，问题由 LLaVA-1.5-7B 生成；MPII/MS COCO 跨数据集评测。
- 报告 MPII `83.2 accuracy / 76.3 F1 / 45.1 BLEU-4 / 0.38 SPICE`；MS COCO `79.5 / 72.8 / 41.3 / 0.34`。

### 严重闭环问题

- 训练公式中的 local/global features 来自 3D teacher，但推理图删除 3D 路径，未解释 2D-only inference 如何获得这些量。
- 门控 `G` 被定义后未使用；`tilde F^C` 未定义。
- 不同表中的同一 2D-only 配置 SPICE 不一致；正文与表格 runtime 冲突；主指标在 SPICE/CIDEr 间切换。
- 未给 optimizer、LR、batch、epochs、loss weights、硬件、prompt、split 或评测匹配规则。

### 使用边界

这篇可作为“2D/3D skeleton-language distillation”和 temporal gap 的旁证，但不能作为实验完整度金线，也不能继承其不闭合的数据流。

### 图形语言

- Introduction 的共享输入、existing/proposed 同层输出对比有正确叙事职责。
- 聊天气泡、云朵 callout、长句和双阅读方向违反本项目克制学术风格。
- Architecture 的模态色一致，但跨页长线、交叉连接与缺少 train-only 边界不可照搬。

---

## 4. HMVLM: Human Motion Vision Language Model via MoE LoRA

- **文件**: `recommend paper/NeurIPS-2025-hmvlmhuman-motion-vision-language-model-via-moe-lora-Paper-Conference.pdf`
- **SHA-256**: `74be15eef3a5dbc0567ff21de8492e876d94860f6e21c3988f5db0c101ece758`
- **出处**: NeurIPS 2025；29 页。
- **任务**: 统一 text-to-motion generation、monocular pose estimation 与 motion-video understanding，并用 zero LoRA expert 缓解 catastrophic forgetting。

### 方法闭环

- instruction/prompt 经 CLIP text encoder，2 层 gating MLP 输出专家权重。
- 多个 LoRA expert 按权重混合；zero expert 固定为零，保留 foundation-model 原始路径。
- motion tokenizer 先做 spatial Transformer，再用 5 个 body-part parameters 独立关注/量化身体部位；motion 再按时间卷积压缩。
- 损失包含 next-token prediction、zero-expert gating loss，以及 tokenizer reconstruction/embedding/commitment loss。

### 实验规格与结果

- Vicuna-7B-v1.5，另测 Gemma-2-2B-it；5 个 experts；LoRA rank 8；gating hidden 512。
- tokenizer 每部位 embedding/codebook 均 512；temporal compression 4；commitment weight 0.02。
- tokenizer AdamW，`beta=(0.9,0.99)`，LR `2e-4`；instruction tuning batch 32、micro-batch 2、LR `3e-3`、cosine。
- 单张 A800 80GB，三任务联合训练 120 小时；video understanding 均匀采样 8 帧。
- body-part tokenizer 在 HumanML3D 报 Top-3 `0.785`、MSE `0.966`，优于 whole-body tokenizer；多任务版在 T2M 和 pose 都低于单任务版。

### 局限

- motion-video understanding 主要是定性示例，没有可靠标准量化协议。
- 8-frame sampling 会漏关键姿态并产生 kneeling/squatting 等语义混淆和 hallucination。
- 不同数据集仍以 pairwise modality connection 学习，并未实现真正 any-to-any。

### 对本项目的边界

- body-part-aware encoding 可参考，但它的 token 服务于重建/生成，不是周期成分。
- 若引入 body-part token，必须证明它与 period/phase/time-support 绑定，而不是复刻五部位 VQ codebook。

### 图形语言

- 白底和稳定模态色可借鉴；Fig. 2/3 的线和小字过密，Fig. 6/11 不适合双栏主图。

---

## 5. MotionMaster: Generalizable Text-Driven Motion Generation and Editing

- **文件**: `recommend paper/Jiang_MotionMaster_Generalizable_Text-Driven_Motion_Generation_and_Editing_CVPR_2026_paper.pdf`
- **SHA-256**: `18cae7971aebb66c6d3ecac163c1962b9da842923fb426c8af5df3385b739e97`
- **出处**: CVPR 2026；11 页。
- **任务**: 文本驱动的人体运动生成、长序列组合与局部编辑，不是 motion understanding 或 RAC。

### 方法与结果

- MotionGB 从约 400 小时人工验证 MoCap 出发，通过 temporal concatenation、body-part composition 与 24 类 fine-grained adjustment 扩增到 10,000 小时。
- FSQ tokenizer 使用 local coordinate、yaw change、joint position/velocity 监督；Qwen2.5-VL 将 motion token 纳入词表，并用独立 RoPE counter。
- 报告 single generation semantic `9.88`、physical `8.75`，long sequence `7.50/7.05`，editing `9.10/8.65`；editing diversity 低于多项基线。
- tokenizer global position `9.53 cm`、velocity `15.3 cm/s` 最佳，但 local rotation `7.55 degrees` 明显不如 MoMask `3.77 degrees`。

### 复现缺口

- PDF 多处残留 `??`；未给主模型规模、optimizer、LR、batch、epochs/steps、GPU 数量/训练时间、FSQ levels/dimension、loss weights、judge prompt/repeats/CI 或 user-study protocol。
- 10,000 小时主要来自组合/编辑扩增，不等于独立真实采集。
- 摘要若干相对提升无法从当前表格唯一复算。

### 对本项目的边界

- 可借 local coordinate/yaw normalization、joint-local dynamics 和 velocity/global consistency。
- 不得迁移 Gemini generation 分数、IK 或生成 decoder 作为“理解”证据。

### 图形语言

- 真实 skeleton sequence、蓝/橙稳定任务色和低饱和数据构建阶段可借鉴。
- 蛇形箭头、密集小字和结果海报式布局不可用于本项目 Architecture。

---

## 6. Newly Identified Closest External Work

本节记录本地五篇之外、在本轮外部检索中已经确认必须进入 novelty check 的工作。更完整去重表将在 `IDEA_REPORT` 的 literature landscape 中固化。

### DeepPhase: Periodic Autoencoders for Learning Motion Phase Manifolds

- **出处**: ACM TOG / SIGGRAPH 2022。
- **核心占位**: 用 periodic autoencoder 把 unstructured motion 分成多通道周期函数；显式参数包含 phase、frequency、amplitude、offset，并可表达不同身体区域的非同步周期。
- **意义**: 本项目不能声称首次获得可解释的多维 phase/frequency motion decomposition。必须增加语言可查询性、周期实例级证据或全新任务/发现。

### WaMo: Wavelet-Enhanced Multi-Frequency Trajectory Analysis for Fine-Grained Text-Motion Retrieval

- **出处**: ACM MM 2026；arXiv:2508.03343 v2。
- **核心占位**: 对每个 3D joint trajectory 做 stationary wavelet multi-scale decomposition，经 intra-/inter-frequency attention 得 low/high/multi-frequency tokens；用 learnable inverse wavelet reconstruction 与 temporal order prediction强化表示，再与 DistilBERT 文本 embedding 对齐。
- **实验**: HumanML3D/KIT-ML text-motion retrieval；decomposition level 3、latent 256、temperature 0.07、group 16、shuffle 0.25；另测 zero-shot BABEL motion classification。
- **意义**: “wavelet/frequency decomposition + text-motion retrieval”已被直接占据。新方法必须超越全局 low/high frequency features，形成可验证的 cycle/phase/body-part/time-support tokens，并用不属于普通 retrieval 的证据证明必要性。

### SINC: Towards Unified Human Motion-Language Understanding via Sparse Interpretable Characterization

- **出处**: ICLR 2025。
- **核心占位**: 把 motion 和 text concretely lexicalized 到 sparse interpretable motion-language space，并以 lexical bottlenecked masked modeling 与 contrastive pretraining实现可解释语义元素。
- **意义**: “每个维度/元素有语言意义”的宽泛主张已被占据。新项目必须把解释对象限定为结构化周期属性，而不是重复 lexical bottleneck 的通用解释性主张。

### Count What Repeats: Period-Adaptive Multi-Scale Consistency for Self-Supervised RAC

- **出处**: CVPR Findings 2026。
- **核心占位**: 从 unlabeled skeleton sequences 学习 PAMS temporal cycle consistency，多尺度对齐 phase，并以 multi-expert consensus 做 tempo-robust counting。
- **结果**: 报告 RepCount `0.129/0.842`、Countix `0.098/0.879`、UCFRep `0.208/0.686`；单 A100、约 12M Transformer encoder。
- **意义**: skeleton-only、phase alignment、tempo robustness 与自监督 RAC 都不再是空位；本项目不能把这些元素单独列作贡献。

### D2-STX: Dual-branch Video/Pose RAC

- **出处**: CVPR Findings 2026。
- **核心占位**: RGB 与 2D pose 双分支，通过 decoupled frame/joint/pixel spatial-temporal cross-attention 融合并回归 density/count。
- **意义**: 如果本项目后续加入 RGB+pose fusion，必须与该方法公平对照；仅说 pose 提供结构、RGB 提供语境不新。

---

## 7. Visual-System Audit of the Previous Paper

### Authoritative prior assets

- 最终活跃 PDF：`D:/Project/rac-aris-fullrun-icassp27/paper/main.pdf`，SHA-256 `2976344081abbceb84c4114068bd7b37100ae7aa8438d3112b5227bee442731e`。
- 性质：5 页 pre-results draft；只有 2 幅概念图，第 4 页表格均为 `PENDING`，没有真实实验 plot。
- Introduction PPTX SHA-256：`29c01239515b9e0a9870ba840de6c087b32a1d46c5687c13c9c88dfdb4383e17`。
- Architecture PPTX SHA-256：`dfa86571aa8348eda8fa22a456d49e67179e4effd95b1b3b46b3a3dce69b4593`。

### 可保留的视觉语法

- Introduction 使用共享输入，对比 naive global response 与 person-wise result，数秒内建立矛盾。
- Architecture 使用 overview + local expansion，训练路径独立于主推理流。
- 白底、深灰文字、低饱和蓝/橙/绿/紫；同级模块基本等宽、对齐。

### 必须修正的问题

- Introduction 已夹入 `M_i` 和 tempo assignment，接近缩小版 Architecture。
- Architecture 的 `Track i -> Model M_i` 易被误读为每个实例一套参数；核心共享权重语义不能依赖 caption 纠正。
- 两张 PPTX 均没有原生 connector；用 line + independent triangle 拼箭头，局部移动容易断裂。
- Introduction/Architecture 在论文实际嵌入后最小字号约 `5.0/5.7 pt`，旧 144 dpi render PASS 不能证明打印可读。
- 过多 roundRect、分区卡片、虚线外框会形成 Dashboard/表格感。
- previous paper 的人物 montage 权限仍为 `SYNC-REQUIRED`，不得复制到新公共仓库。

### 新项目图形冻结要求

- Introduction 只讲“global/generic representation 看不见什么周期语义”与“本文 token 可解释/可查询什么”，不出现 backbone、loss、optimizer 或完整训练路径。
- Architecture 使用一套共享 motion encoder，文本为并行辅助流；主数据、文本对齐、训练监督使用三种固定连接语义。
- 保存 `.mjs` 构建源、editable `.pptx`、PDF/PNG render 与 media provenance；任何实际照片/帧先解决授权。
- 使用真正 connector；先画连接后画模块；端点停在边界。
- 在 ICASSP 实际嵌入尺寸检查，最终核心标签目标至少约 7–8 pt。
- 必须逐图实际渲染检查溢出、裁切、断箭、符号、灰度和安全区，不以对象列表或源码通过代替视觉 QA。

---

## 8. Experiment-Quality Floor Derived from the Audit

参考论文中大量缺失信息不能被当作可接受先例。本项目的最低实验合同应显式包含：

1. 数据许可、版本、checksum、split 与 test-access firewall。
2. 输入公平性：RGB、2D pose、3D pose、teacher information 和预训练数据逐方法列清。
3. 强基线：CountLLM generic queries；LangPose/global alignment；WaMo multi-frequency retrieval；DeepPhase-style periodic bottleneck；RAC strong baselines；同参数量 multi-token control。
4. 主任务与每个辅助任务分别绑定数据、指标和 claim；不得用 retrieval 改善代替 phase/count 证据。
5. 至少三 seed 或预声明置信区间；报告均值、样本标准差、显著性或 bootstrap CI。
6. 参数量、FLOPs、显存、训练小时数、吞吐/延迟与硬件。
7. Robustness：tempo warp、phase shift、missing/incomplete cycles、non-periodic distractor、pose noise/occlusion、body-part perturbation、跨动作/跨数据集。
8. Token 诊断：数量、排序/置换、coverage、complementarity、collapse、frequency/phase/body-part/time-support 准确性。
9. 所有 plot/table 从冻结结果 JSON/CSV 生成，数字绑定 commit/config/seed/evaluator hash；禁止手填。
10. 定性案例使用预先冻结的选择规则，同时展示成功与失败，不通过挑例制造结论。

## 9. Current Novelty Red Lines

以下候选主张应在 idea generation 阶段直接标记为高风险，而不是写成贡献：

- skeleton 替代 RGB 用于 repetitive action counting；
- learnable periodic queries 产生多个 periodic tokens；
- motion encoder 与 BERT/CLIP text encoder 做全局对齐；
- wavelet/FFT multi-frequency motion feature 再做文本检索；
- amplitude/frequency/offset/phase 多通道运动表示；
- body-part tokenization；
- 多尺度 phase consistency、tempo invariance 或 RGB-pose fusion。

仍可验证的研究空位需要同时满足任务、机制与证据的组合差异，例如：

- **language-queryable cycle/component understanding**，而不是 fixed prompt/global retrieval；
- token 对应真实周期实例或显式周期属性，而不是 generic query/low-high frequency bins；
- 在 compound/asynchronous/nonstationary motion 中按 query 选择目标成分并返回 count/phase/time support；
- 证明语言与周期结构的交互产生不可由单一 global token、普通 wavelet features 或更大 encoder 解释的增益。

这些只是下一阶段的候选 gap，不是已确认 novelty。
