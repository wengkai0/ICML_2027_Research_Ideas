# ICML 2027 选题详情

[返回综合排名](./README.md)

<a name="idea-offline-rl-reset-distributions"></a>

## 1. 离线强化学习的重启分布评测

Evaluating Offline Reinforcement Learning Across Reset Distributions

离线强化学习 · Datasets, Evaluations and Benchmarks · 85.0/100 · 首轮 4 / 总计 20 H100 卡时

仓库机器人从充电位出发能送货，从故障后停下的位置重新出发却可能困住。选策略时，两种起点可能给出相反的排序。

### 中英摘要

离线强化学习可以从运行日志中选择控制策略，但系统在故障后可能从常规评测未覆盖的状态恢复。我们检验，仅改变可达起点是否就会逆转策略排序，并在匹配目标距离后检验日志动作支持是否可以解释这一差异。为隔离重启因素，我们构建同目标、等时长的配对基准，并用重启选择后悔衡量选错策略的代价。针对估值缺少行为证据的重启状态，我们设计局部扣罚的策略选择方法，并与只更换重启样本的估值方法比较。这项研究旨在确定离线策略的评测结论在什么条件下可以用于故障恢复。

Offline reinforcement learning selects control policies from logged experience, yet a system may resume after an interruption from states absent from its standard evaluation. We test whether changing only the reachable start states reverses policy rankings, and whether logged action support explains the effect after matching goal distance. We construct a paired benchmark with shared goals and rollout horizons, and use reset selection regret to quantify the cost of choosing a policy at standard resets. We design a selection rule that penalizes uncertain values in poorly supported reset states and compare it with evaluation that simply changes the initial-state sample. The study aims to determine when offline policy evaluations inform recovery decisions.

### 验证与查新

**隐藏前提**　常规离线评测在基准规定的起点分布上选策略。现实中的重新上线起点由先前运行或人工接管决定，照常规起点选出的策略可能缺少接管后的恢复能力。

**待验证现象**　固定离线日志、环境、目标与评测长度，仅将起点从标准重置分布换成运行中可达的恢复起点，策略名次会逆转。逆转随起点附近的日志动作支持下降而增大，单纯的路径距离增加不足以解释它。

**机制与控制**　在共同目标下从同一参考控制器记录可重置状态。恢复起点和安慰剂起点按最短路距离和距离目标的方向分层，合成环境可额外正交控制动作支持和距离。用全状态重置和等剩余时长避免把动量丢失、时钟重启或任务更难误作机制。

**统计设计**　用 OGBench 的 PointMaze 与 AntMaze 状态和一套有限状态迷宫，训练日志、起点选择集和最终 rollout 分离。同一起点、目标和外部扰动评测所有候选策略，按地图任务和起点簇分层配对 bootstrap 给出 95% CI。按训练种子重跑，按任务报告结果，为动作支持估计加状态密度和目标距离对照。

**小基准**　约 3 张地图 × 6 个目标 × 32 个配对起点，8–12 个策略快照。保留标准重置和可达恢复重置，按起点簇及目标分割开发与测试。基线为标准重置排名、行为克隆、离线目标条件 IQL、FQE 和使用测试 rollout 的上限参考。

**对应修复**　将重启状态样本作为 FQE 的初始状态，并只在动作支持稀薄的起点簇扣减基于 bootstrap 的不确定度。对照同量重启样本的普通 FQE、全局扣罚和密度单独排序，分辨收益来自知道起点还是来自局部扣罚。

**决策阈值**　有限迷宫先验证已知逆转和零效应两个对照。两个真实仿真族都须在至少一个预注册支持档出现 ≥8 个百分点 RSR，且跨任务合并的 95% CI 下界 >2 个百分点。若支持作用在距离匹配后消失，停止机制稿。

**投稿定位**　强化学习评测，评测对象是起始分布条件下的策略选择，而非发布新迷宫。可迁移产物为可复用的标准重启和恢复重启协议及可验证的选择代价。

**重合风险**　动作覆盖与整体任务难度高度相关。若无法用全状态重置并在两个仿真族隔离二者，结论限于支持匹配的合成任务。恢复方法研究已存在，贡献须落在固定策略池的决策代价和评测协议。

**二次查新**　OGBench 已比较多任务训练日志和评测目标，ROID 已针对分布外状态训练恢复策略。可独立检验的是冻结同一策略池，只更换经参考控制器实际到达的可重置状态，同时固定目标、时限和任务距离。若普通恢复训练即可在同一实验下消除选择后悔，改成负结果分析。

**指标**　重启选择后悔（Reset Selection Regret）。RSR = max_π J_recovery(π) − J_recovery(π_standard)，其中 π_standard 仅在独立标准重置集选出。J 为成功率，单位是百分点，越小越好。报告目标重置样本有限时的选择后悔与 oracle 名次差。 使用带精确值函数的迷宫构造已知名次逆转。重启分布相同且候选排序无抽样误差时 RSR 为零。用双份 rollout 分开估计候选上限与性能，监控 max 的选择偏差。

**算力**　4 + 12 + 4 H100 卡时（首轮、正式、预留）。H100 上以 2 个迷宫族、轻量 MLP 和公开离线数据训练，共用数据管线与候选快照。预试最多 4 卡时，正式约 8 卡时训练和 4 卡时 FQE，仿真 rollout 另计约 40–80 CPU 小时，预留 4 卡时补种子。

### Figure 1 与参考图

- **a**　画同一条送货路线的标准起点和受扰后的恢复起点，固定目标和剩余时长。

- **b**　按日志动作支持画同一批策略在两种重启条件下的成对成功率及 95% CI，预试前只绘实验设计。

- **c**　在恢复起点对照标准选择、起点感知与起点感知加局部扣罚的后悔率，附测试任务数。

- [Benchmarks for Deep Off-Policy Evaluation · Figure 1](https://arxiv.org/pdf/2103.16596#page=2)。同一构图上下对比单策略估值与多候选择优。用于 Fig. 1a，把两行改成标准起点与恢复起点，右端保留同一策略池及最终选择。

- [OGBench: Benchmarking Offline Goal-Conditioned RL · Figure 3](https://arxiv.org/html/2410.20092#:~:text=Datasets%20must%20be%20noisy%20enough)。展示专家动作噪声强度与两类离线任务成功率。用于 Fig. 1b，把横轴改为重启状态的日志动作支持，纵轴保留同一任务的成对成功率，加 95% CI。

### 最接近的工作

- [OGBench: Benchmarking Offline Goal-Conditioned RL](https://arxiv.org/abs/2410.20092)（2025）。提供目标条件离线 RL 仿真、算法和能力诊断。本题保持日志和策略固定，显式改变可达的重启分布，并评估策略选择代价。

- [Benchmarks for Deep Off-Policy Evaluation](https://arxiv.org/abs/2103.16596)（2021）。给出固定数据与候选策略池的离线评估任务。本题借用策略池思想，考察起始分布是否使同一候选排序失效。

- [Recovering from Out-of-sample States via Inverse Dynamics in Offline Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/7a0f7e9d9b42b26e5bfc9ba4c6e5287c-Abstract-Conference.html)（2023）。通过逆动力学使所学策略在分布外状态回到日志支持。本题评测已有策略在可达重启状态上的排序，局部扣罚仅用于选择。

### 后续线索

- [OGBench: Benchmarking Offline Goal-Conditioned RL](https://arxiv.org/html/2410.20092#S9) · 作者后续 · §9 Research Opportunities。作者明确把测试时泛化列为开放问题，并问能否用非层次模型利用子目标结构达到类似泛化效果。 先不改控制器，在相同候选池、地图和目标下只改运行中可达起点，检验哪些现有策略的泛化结论依赖默认重置。

<a name="idea-persistent-shortfall-forecasting"></a>

## 2. 持续短缺事件的概率时序评估

Probabilistic Forecasting of Persistent Shortfalls

概率预测 · General · 84.0/100 · 首轮 0 / 总计 6 H100 卡时

电网如果连续几小时缺电，备用设备可能耗尽；同样多的短缺分散在一天里，设备却可能在间隙补充。

### 中英摘要

电网需要为连续缺电准备备用资源，因为相同总量的短缺可以分散出现，也可以持续数小时。逐小时预测和日总量可以同时准确，但无法单独确定设备要连续工作多久。我们检验这种信息缺口是否让常用指标错过决定备用成本的预测错误，并用边缘和总量固定的轨迹重排隔离持续性。我们构建基于公开电网日志的小型基准，以持续短缺的概率为评价对象，并在固定逐时分布时补回被忽略的时间依赖。跨市场的检验将测量这种修复对预测风险和备用决策的价值。

Grid operators set reserves for sustained shortfalls, since the same daily deficit can arrive as scattered interruptions or a continuous shortage. Accurate hourly and daily forecasts alone can leave the duration of a shortfall unresolved. We test whether conventional metrics miss errors that change reserve costs, using trajectory rearrangements that preserve the hourly marginals and daily total. We construct a compact benchmark from public grid records and restore temporal dependence while preserving the hourly predictive distributions. Cross-market evaluation assesses whether this correction improves event forecasts and reserve decisions.

### 验证与查新

**隐藏前提**　按每小时评价区间和按每天评价总量，都允许同样的短缺小时以完全不同的顺序出现，进而掩盖备用容量的失效风险。

**待验证现象**　保留逐小时预测分布与每日累计缺口时，单独改变短缺的持续结构会使既有评估近乎持平，但导致基于联合预测的备用策略代价明显不同。

**机制与控制**　两个等概率循环位移的二元四步序列 1100 与 1010，逐时短缺概率和总量完全相同；前者有机会连续两小时短缺，后者没有。真实轨迹检验按季节和净负荷变化幅度配对，时间重排作为主要消融，无储能恢复间隙的策略作为预注册安慰剂。

**统计设计**　使用 EIA-930 两个区域的公开小时级负荷和风光产出，与德国 SMARD 实际负荷和风光产出。定义相对预测前冻结的日前计划代理值的短缺阈值并在验证期固定，以不重叠预测日构造 24 小时事件。配对按区域、周作移动块 bootstrap，并报告基础发生率、预测时间点截断与相同分场景的逐时/日总量表现。

**小基准**　两个独立市场数据源，目标 1,000 个未见过的区域-日，近年做时间测试、早期校验，固定 2、3、4 小时运行事件。基线包括逐时独立重采样、Gaussian copula、历史残差块和简单时序场景预测、直接预测最长时长的二分类或序数头。公开数据生成协议和评估索引。

**对应修复**　先冻结逐时概率和电力基线，再按近期天气与负荷状态选择相似残差块，对逐时样本做秩重排恢复时间耦合。与同场景数的独立重排、固定 copula 和全动态预测比较，同时记录每日总量分布是否改变。

**决策阈值**　多地区中至少两个地区检出方向一致的持续事件损失差，相对改善达 10% 且区域—周配对区间下界大于 0；逐时及日总量基线差异需落入预注册 ±2% 的等效区间。若在至少两种备用代价设定下决策代价无区分，停止推广。

**投稿定位**　主贡献是时序联合结构诊断及仅后处理修复，适合 General；若模型改进有限、验证协议最强，可改评 Datasets, Evaluations and Benchmarks。

**重合风险**　2026 年已对可再生能源持续干旱做多阈值刻画与储能规划，连续时长作为事件属性已有。评分变换也是已有框架。贡献限于固定逐时分布和累计短缺评估后比较概率预测、备用代价差及可复现的修复，且须与直接预测持续事件的基线同预算。

**二次查新**　资源充裕度文献已用持续时间衡量停电风险，也已给过相同未供电量而运行结构不同的示例。贡献限定为对现成概率预测做等逐时分布、等日总量的配对检验，和持续事件概率如何改变固定设备约束下的备用决策。事件 Brier 分数沿用标准形式，创新点是目标事件、对照和实证结果。

**指标**　持续短缺概率损失（Persistent Shortfall Probability Loss）。对每个预测日，L 为小时净短缺超过预定阈值的最长连续时长，取 (1/|K|)Σ_{k∈K}[P(L≥k)−1(Lobs≥k)]²，K={2,3,4} 小时，量纲为 0–1，越低越好。事件变换使用已知 Brier 形式。 上述循环反例可解析地分开两个分布。在每个备用容量档位核对损失变化是否预示独立的策略代价，安慰剂中不依赖恢复间隙的成本需近似不变。

**算力**　0 + 4 + 2 H100 卡时（首轮、正式、预留）。分位数回归、块重放与备用策略计算在 CPU，估约 20–40 CPU 核时。GPU 用于可选小型时序模型三种子校验，超预算先移除昂贵场景模型。

### Figure 1 与参考图

- **a**　(a) 画 1100 和 1010 两轨，附同一总量和各时点 50% 的解析示意。

- **b**　(b) 横轴连续短缺时长，纵轴联合预测概率与观察发生率，绘制真实区域日置信区间。

- **c**　(c) 横轴预留容量，纵轴实际启用成本或未服务量，用相同边缘校准的场景预测展示决策差异。

- [Proper scoring rules for multivariate probabilistic forecasts based on aggregation and transformation · Figure 1](https://ascmo.copernicus.org/articles/11/23/2025/index.html)。并排显示不同边缘评分对已控预测误差的灵敏度。Figure 1(a) 将多个评分面板压成一个边缘及总量相同的小插图，旁边画两条轨迹。

- [Proper scoring rules for multivariate probabilistic forecasts based on aggregation and transformation · Figure 2](https://ascmo.copernicus.org/articles/11/23/2025/index.html)。对照变异函数与局部能量分数在不同相关范围与平滑假设下的变化。Figure 1(b) 借其多条件并列，把横轴替换成持续小时、纵轴换成实测与预测超限概率。

### 最接近的工作

- [Probabilistic day-ahead forecasting of system-level renewable energy and electricity demand](https://www.nature.com/articles/s41467-026-69015-w)（2026）。研究系统尺度的日前风光与电力需求概率预测，提供此场景的相邻方法；本题固定逐时与总体量评估，考察最长持续短缺和备用决策受损。

- [Proper scoring rules for multivariate probabilistic forecasts based on aggregation and transformation](https://ascmo.copernicus.org/articles/11/23/2025/index.html)（2025）。给出多变量预测的聚合与变换评分框架，包含风速情形；本题借该形式评连续短缺，创新压力落在可隔离的预测失败和容量后果。

- [Evaluating time-to-event forecasts under fixed-horizon right-censoring](https://arxiv.org/abs/2603.14835)（2026）。处理固定窗口对事件首次发生时间的右删失。本题的目标是完整行动窗口内的最长运行时长和备用供能。

- [Multi-threshold time series analysis enables characterization of variable renewable energy droughts in Europe](https://doi.org/10.1038/s43247-026-03251-2)（2026）。按多个阈值从能源长序列刻画干旱的频率、持续长度和严重程度。本题只做短窗预测的配对反事实，考察边缘分数无差异时两种预测的行动效用。

- [Long-duration electricity storage needs for coping with Dunkelflaute events in Europe](https://www.nature.com/articles/s41467-026-72681-5)（2026）。在欧洲长期能源场景中量化低风光事件和跨区域储能需求；本题关注已确定日前代理计划后的小时级短缺时长概率与等预算现场代理决策。

- [Resource Adequacy Metrics Explainers](https://author-msites.epri.com/resource-adequacy/metrics/metrics-explainers)（2023）。EPRI 展示期望未供电量相同的系统仍可有不同持续结构。可借其对设备决策的解释，概率预测需另验证两个边缘固定条件。

### 后续线索

- [Proper scoring rules for multivariate probabilistic forecasts based on aggregation and transformation](https://ascmo.copernicus.org/articles/11/23/2025/index.html) · 作者后续 · §7 Conclusions，末段。作者将严格适当性和对特定结构错误的区分能力在理论上是否存在取舍列为开放问题。 暂不解一般性理论问题，构造同逐时边缘、同累计短缺的两个分布，验证针对持续时间的变换在实际备用成本上能否区分。

<a name="idea-joint-graph-sampling"></a>

## 3. 图小批量采样中的联合证据保留

Joint Evidence Retention in Graph Mini-Batch Sampling

图学习 · General · 83.5/100 · 首轮 2 / 总计 10 H100 卡时

预测两人是否会合作时，需要同时看到两人各自和同一位合作者的记录。两条记录分别经常被采到，仍可能很少同时可见。

### 中英摘要

图模型通过只读取部分邻居来降低计算量，但一次推断常需要同时看到两条相关记录。单个邻居被采中的概率无法表明这些记录能否在同一个小批次中出现。我们检验联合可见率在边际概率不变时是否仍能解释链接预测差异，并构建可精确计算采样概率的小图和按时间划分的真实图基准。实验将用预算匹配的配对采样和阴性任务检验证据机制，并评估共同邻居的联合采样。该研究旨在明确缩小图训练和推断成本时哪些结构信息需要被一起保留。

Graph models reduce computation by reading only a subset of neighbors, but a prediction can require two related observations to be present together. The inclusion probability of an individual neighbor does not describe whether those observations appear in the same mini-batch. We test whether joint visibility explains differences in link prediction at fixed marginal inclusion, using graphs with exact sampling probabilities and temporally split real networks. We construct budget-matched samplers and negative controls to assess the mechanism and evaluate coupled sampling of shared neighbors. The study aims to identify which structural information must be retained together when reducing graph learning costs.

### 验证与查新

**隐藏前提**　小批量图模型通过采样减少消息传递开销。若调参只看节点或单边被采到的概率，就可能看漏依赖一组关联边的证据。重新给单边加权也无法补全一次采样中不存在的路径。

**待验证现象**　保持每条边的边际可见概率和采样预算不变时，改变同一证据路径上两条边的联合可见率，会改变模型对闭合及时间序列关系的判断。具有相同采样节点数的模型可能因此学到不同结构。

**机制与控制**　用四条候选边的对称小图，构造两种每次采两条边的分布。两种方案对每条边的可见概率都是 1/2，其中一种共采路径，另一种拆散路径。真图中对两个查询节点的邻域共用随机序，按固定两个端点扇出成对抽样，以各端点均匀采样保持边际；比较对历史共同邻居耦合和对度数匹配的随机邻居耦合。

**统计设计**　在合成独立图实例、历史合作时间窗和带时间戳的交互网络上，以独立图、根节点块或图时间块作配对单位。报告配对效应和聚类 bootstrap 95% CI。采样时删除目标边和之后的记录，复核边际 inclusion、边数、度分布、峰值显存和真实耗时。

**小基准**　600 个无捷径小图，外加公开 ogbl-collab 与 CollegeMsg 各一个受限时间切片，总规模控制在约 5 万条历史边。按图族及未来时间拆分。对照边预算匹配的独立邻居采样、GraphSAINT 和全邻域模型，分别报告历史上有、无两跳证据的未来链接。

**对应修复**　在两个端点上相关地抽取历史共同邻居，并用同边际随机对照作为退化方案。抽样只用预测时可见的邻域缓存，计算完整交集的代价也计时。若交集扫描太贵，测试截断的度匹配候选及随着命中率变化的收益。

**决策阈值**　预实验中严格等边际的合成版本应有至少 10 个百分点的结构判定差，且单边对照差不超过 2 个百分点。真实数据在相同边预算下须增加联合保留并改善未来链接判断，预注册的配对 95% CI 不能跨零，端到端采样时间增加不得超过 15%。

**投稿定位**　研究图神经网络采样设计和预测所需的信息，属于通用机器学习和可扩展图学习。

**重合风险**　图统计已研究联合包含概率，PeNS 和 HGNN-CNA 已证明高阶与共同邻居有用。独特贡献有赖于展示预算与单边边际均匹配时，联合纳入仍解释真实预测差。报告显式共同邻居计数等廉价图核基线及采样预处理成本。

**二次查新**　PeNS 已诊断高阶信息丢失并注入伪邻居，HGNN-CNA 也用共同邻居筛样。核心必须是固定每条真实边的边际入样率和小批预算，只改变任务所需两条边的共现率，并检验闭合关系的效果。与本库的时序图关系失效题分别操纵训练采样和已观察状态，使用不同数据生成过程与目标。

**指标**　联合路径保留率（Joint Witness Retention）。对存在可核验历史两跳路径的查询，计算一次采样后至少一条完整历史路径可见的概率，再对查询等权平均。单位百分比，越高越好。同报各边的边际保留概率，检验变化来自相关性。 在四边小图上对照概率精确值，在真图上用逐查询重复采样核验估计。报告其与全邻域到采样回退错误的关系。对纯单边判定任务、随机路径及未来缺少两跳证据的任务做阴性对照。

**算力**　2 + 6 + 2 H100 卡时（首轮、正式、预留）。2 层 GraphSAGE/GIN 和几十万以下历史边，主阶段约 60 次短程训练，每条上限 6 分钟。图构造、历史邻域处理与多种采样估计约 30 CPU 核时，预留 2 卡时核对较大片段。

### Figure 1 与参考图

- **a**　画同一四边小图，两种抽样共享相同单边边际。把每次可见边高亮，读者能一眼数出完整两跳路径。

- **b**　显示真实合作时间窗中同样的边际概率分布和不同的联合保留率，画聚类置信区间。

- **c**　在边数和实际处理时间两种预算下画全邻域差距，并在无两跳证据对照中显示变化。

- [GRAPES: Learning to Sample Graphs for Scalable Graph Neural Networks · Figure 1](https://arxiv.org/pdf/2310.03399v3#page=2)。原图用节点颜色和两跳展开展示选邻居的过程。借给 Figure 1(a)，左右使用完全同样的节点和单边概率，颜色只突出两条证据是否一起出现。

- [GRAPES: Learning to Sample Graphs for Scalable Graph Neural Networks · Figure 4](https://arxiv.org/pdf/2310.03399v3#page=11)。原图绘制采样数量与分类精度及区间。借给 Figure 1(c)，横轴改为实际处理边数或端到端采样耗时，纵轴改为未来链接预测与全邻域模型的差距。

### 最接近的工作

- [GRAPES: Learning to Sample Graphs for Scalable Graph Neural Networks](https://arxiv.org/html/2310.03399v3)（2025）。训练可学习的图采样器预测节点纳入概率，主要用节点分类评价。这项设计固定单边纳入率并操控见证路径的联合纳入。

- [Counting Motifs with Graph Sampling](https://proceedings.mlr.press/v75/klusowski18a.html)（2018）。推导特定图抽样机制下估计模体数量的最优界。这里看同一查询中的联合可见如何改变链接预测模型。

- [FLASH: Flexible Learning of Adaptive Sampling from History in Temporal Graph Neural Networks](https://ijcai.org/proceedings/2026/476)（2026）。证明某些动态图上的最近邻截断无法学习，并以时间与属性调整采样。这里需要在相同边际的不同相关抽样下直接验证联合证据。

- [From Compression to Construction: Pseudo Neighbor Augmentation Sampling for Dynamic Link Prediction](https://ijcai.org/proceedings/2026/585)（2026）。PeNS 已指出截断邻域会丢高阶及时间上下文，并注入额外伪邻居。这里锁定边数和单边采样概率，不增加信息源，只改变真实证据的共现依赖。

- [High-order Graph Neural Networks with Common Neighbor Awareness for Link Prediction](https://arxiv.org/abs/2504.18758)（2025）。通过多跳共同邻居的相关分数加强动态链接预测。这里将这种建模收益与抽样收益区分开，通过完全等边际设计测量联合纳入对采样模型的增量。

### 后续线索

- [GRAPES: Learning to Sample Graphs for Scalable Graph Neural Networks](https://arxiv.org/pdf/2310.03399v3#page=11) · 作者后续 · §7 Known Limitations and Future Work。作者明确提出更深入地研究 GRAPES 所采样子图的性质。已有分析包括节点分布等初步描述。 把子图性质具体化为两跳历史证据的联合纳入概率，在节点或边的边际、联合证据和下游预测之间做严格受控的实验。

<a name="idea-tabular-measurement-resolution"></a>

## 4. 观测精度变化下的表格预测

Tabular Prediction Under Shifts in Measurement Resolution

表格学习 · General · 83.0/100 · 首轮 3 / 总计 16 H100 卡时

模型用精确到小数点后的传感器记录训练，换一次设备后只收到整数。每条记录仍有数值，但精确度变化可能改变决策可靠性。

### 中英摘要

表格预测模型从过去的测量记录学习，之后可能部署在记录精度不同的设备上。我们检验，对同一组低精度查询使用高精度训练上下文，是否会造成超出观测本身信息损失的额外预测误差。我们构建训练和测试精度彼此独立的配对基准，并在可以计算最优解的任务上分解两种损失。我们设计依据每个查询的观测分辨率调整上下文、对可行细粒度值做平均的预测方法。这项研究旨在厘清观测精度变化如何影响跨设备复用的表格预测。

Tabular predictors learn from historical measurements and may then be deployed on devices that report at a different resolution. We test whether a high-resolution training context incurs avoidable prediction error on identical coarse queries, beyond the information lost when recording those queries. We construct a paired benchmark that varies context and query resolution independently and separate the two losses on tasks with known optimal predictions. We design a predictor that adapts the context to the query resolution and averages over compatible finer values. The study aims to clarify how changes in measurement resolution affect tabular prediction across devices.

### 验证与查新

**隐藏前提**　表格模型通常按同一列训练和使用，默认每条数值都以相同分辨率记录。离线评测只人为降测试精度时，误差同时包含必然的信息损失和模型未适配带来的损失。

**待验证现象**　在完全相同的低精度测试行上，高精度上下文的预测相对同精度上下文有额外对数损失。差距在有决策边界穿越的网格单元更大，且无法通过 IID 测量噪声解释。

**机制与控制**　预注册特征量化的网格宽度和原点。对同一训练/测试划分交叉干预上下文精度和查询精度，增加同误差方差的零均值噪声、同边际的随机舍入和固定舍入安慰剂。对有底层生成真值的任务计算低精度 Bayes 解作为不可恢复信息损失参照。

**统计设计**　取 10–12 个 OpenML 官方表格任务，限制为连续特征占主导的二分类，额外加 MAGIC Gamma Telescope 公共粒子辨识任务检验仪器变量的人工重编码。按数据集和独立训练划分层级 bootstrap，对同一测试行作配对；将网格按训练分布固定并禁止用测试标签选择宽度。

**小基准**　每任务约 512–2,048 上下文行、512–1,024 测试行，三档量化宽度和三个训练拆分。留出数据集和设备域。基线为 TabPFN、TabICLv2、CatBoost 与带离散分箱的 logistic，比较维持精度、匹配精度和训练时抖动。

**对应修复**　对每个查询分辨率保留共享训练上下文的匹配量化视图，同时从已知舍入区间内抽样细粒度候选并做概率平均。用同次数的随机模型集成、粗化对齐单项和均匀抖动区分分辨率匹配与边界积分的贡献。

**决策阈值**　预试两种基础模型 ≥6 个独立公开数据集，至少一种主模型在两档相邻宽度都出现 RML ≥0.015 nats/样本，按任务聚类的 95% CI 下界 >0，且随机噪声安慰剂无法复制。否则停止主张有特定机制。

**投稿定位**　研究训练与测量通道不同条件下的表格泛化，既有可分解的统计主张也有可直接运行的轻量纠正方案。

**重合风险**　传统计量误差已有跨设备、异质误差实证。本题范围是确定、有已知网格的粗化以及冻结表格模型的上下文适配。若真实跨精度的开放记录不足，论文需把人为量化的结论明确限制到受控观测通道。

**指标**　精度错配损失（Resolution Mismatch Loss）。RML = mean[ℓ(p(y|C_fine,x_coarse),y) − ℓ(p(y|C_coarse,x_coarse),y)]，ℓ 是以自然对数计的交叉熵，单位 nats/样本。正值表示精度错配增损，越小越好。两项使用同样的标签、记录、样本量及推理预算。 用有精确低精度 Bayes 解的合成表区分总损失和可恢复损失。报告 Brier、等量数据稀释和普通分箱对照，检验新指标是否仅反映基线刻意变强或极端概率。

**算力**　3 + 10 + 3 H100 卡时（首轮、正式、预留）。TabPFN 和 TabICLv2 使用冻结权重和短小上下文，同任务只缓存三档测试查询，CPU 跑树模型。H100 预试 3 卡时，正式约 8 卡时模型计算加 2 卡时消融，3 卡时保留给域外测试。

### Figure 1 与参考图

- **a**　显示同一测试行由 2.7 量化为 3 的例子，画训练上下文高精度、同精度两个分支和相同低精度测试行。

- **b**　展示网格宽度对可恢复错配损失的作用与真实量化 Bayes 损失参照。

- **c**　用配对点展示分辨率对齐和区间平均对查询预测、尤其分界附近样本的修复幅度。

- [TabICLv2: A Better, Faster, Scalable, and Open Tabular Foundation Model · Figure 3](https://arxiv.org/html/2602.11139#:~:text=SSMax%20variants%20mitigate%20attention%20fading)。并列显示受控二维分类的固定测试点与决策边界，以及随扰动强度改变的指标。用于 Fig. 1a–b，改用同一低精度查询显示网格跨过边界，横轴是量化宽度。

- [Noise Immunity in In-Context Tabular Learning · Figure 4](https://arxiv.org/pdf/2604.04868#page=8)。固定被测 TabPFN，用增加无关特征的剂量显示分类和注意力指标。用于 Fig. 1b，把剂量改为同批查询的量化宽度，只保留预测损失分解与匹配方差噪声。

### 最接近的工作

- [Impact of predictor measurement heterogeneity across settings on the performance of prediction models: A measurement error perspective](https://doi.org/10.1002/sim.8183)（2019）。跨设置预测的传统异质测量误差研究。本题固定同一查询，区分训练上下文错配和信息损失，关注已知离散化网格对冻结预测器的影响。

- [Noise Immunity in In-Context Tabular Learning: An Empirical Robustness Analysis of TabPFN's Attention Mechanisms](https://arxiv.org/abs/2604.04868)（2026）。测量无关／相关特征及标注噪声对 TabPFN 的影响。本题考察同一列在上下文和查询中物理记录精度不匹配的机制。

- [TabICLv2: A better, faster, scalable, and open tabular foundation model](https://arxiv.org/abs/2602.11139)（2026）。提供开放的强预测基线和多样合成预训练。本题在冻结权重的部署条件下评测分辨率错配及无新训练的适配。

- [Do Tabular Foundation Models Know Physics? Contamination, Units, and the Deterministic Limit](https://arxiv.org/abs/2609.02766)（2026）。评测物理方程数据上的单元信息和确定性预测。本题保持单位，已知数字量化只作用于指定分支，以相同测试值比较训练上下文的错配。

### 后续线索

- [TabICLv2: A Better, Faster, Scalable, and Open Tabular Foundation Model](https://arxiv.org/html/2602.11139#S8) · 作者后续 · §8 Limitations。作者把处理分布漂移明确留给后续研究，未指定漂移的具体成因。 把泛化问题缩成唯一改变已知量化网格的上下文和查询精度，并用相同低精度查询分解信息损失与错配。

<a name="idea-repeat-alert-fairness"></a>

## 5. 重复预警中的累积误报公平性

Fairness Auditing of Repeated False Alerts

公平审计 · Datasets, Evaluations and Benchmarks · 82.5/100 · 首轮 0 / 总计 0 H100 卡时

两个班的系统每周误报率一样，一个班每次找不同学生，另外一个班却反复把同一群低风险学生叫去核查。

### 中英摘要

学校用每周预警安排有限的辅导名额，通常比较不同学生群体当周的误报率。即使这些误报率相同，系统仍可能每周反复叫到同一批学生。我们检验错误身份的持续性是否改变公平结论，并通过保持周误报数、课程和资格窗口的重排支持这一判断。我们构建小型纵向审计基准，定义重复误报超额，并设计结合预警历史的额外复核准则。等名额的重放实验将检验该准则能否减少重复预警并维持对高风险学生的识别。

Schools use weekly risk alerts to allocate limited advising time and often compare weekly false-positive rates across student groups. Equal weekly rates can still leave the same students repeatedly flagged. We test whether persistence in who is misclassified changes fairness conclusions, using permutations that preserve weekly totals, course, and eligibility. We construct a compact longitudinal audit benchmark, measure repeat alert burden, and design a history-aware alert rule. Equal-capacity replay evaluates whether the rule reduces repeat alerts while preserving detection of students at risk.

### 验证与查新

**隐藏前提**　逐周比较误报率控制当周总误报量，默认这些误报在各自人群中分摊相近。重复预警可能反复占用同一个人的注意力和支持资源。

**待验证现象**　匹配每周误报总数、观察时长和整体退出风险后，错误身份的跨周持久性仍会使不同学生群体的重复误报负担不等，改变审计排名。

**机制与控制**　预先定义共同资格窗口与固定合格结局，在群体×课程×风险分层内逐周重排误报身份。保留原始周×群体误报数与每个人有效窗口，藉此隔离跨期错误相关性。安慰剂为没有学生历史的第一周和独立误报生成器。

**统计设计**　用 OULAD 公开课程参与、学生和退出时间构造周度滚动预警。按课程开课期和学生分组去除泄漏，训练窗、阈值和审计窗严格顺序。以每位学生为聚类单位，跨课程分块报告配对区间；稀疏交叉群体只报告宽区间或合并分析。

**小基准**　OULAD 课程记录的 4–8 周预警窗口，挑至少 4 个可用于独立留出的课程开课期。拆分索引、历史记录、固定每周配额，以及逻辑回归、HGB、简单时间特征模型和逐周公平审计。保留相关与边缘误报控制的合成基准。

**对应修复**　加入历史递增的重复预警惩罚，同时允许高风险明显变化的个案再次进入队列。与逐周阈值平权、固定每日冷却期和无历史基线比较，匹配周配额并检验退出案例召回不劣。

**决策阈值**　预设关键群体中，至少一组的配对区间下界显示每 100 人多 3 次超额重复，两个未见开课期方向一致。修复只有在等配额下减少至少 20% 超额、且退出召回下降的 95% 上界小于 2 个百分点才进入下一阶段。

**投稿定位**　主要贡献是纵向公平审计对象、独立统计设计与可重放基准，适合 Datasets, Evaluations and Benchmarks。

**重合风险**　OULAD 近邻分别已有容量与子群审计、多个时间截面的预警。贡献只来自个人级误报历史保留后的人级集中性与等配额审计，不能以滚动预测作为新点。历史日志没有支持辅导效果和学生主观负担的因果识别。

**指标**　重复误报超额（Excess Repeat Alert Burden）。对群体 g 内最终未退出且具有同样周数的学生，取 100×E[(F_i−1)_+] 减去配平周×群体与资格约束的置换期望，F_i 为窗口内误报次数；单位为每 100 名学生超过首次的误报次数，越高表示越集中。 置换测试控制边缘周率，合成例给闭式真值；在固定风险命中数时检验它是否预测重复接触人数与辅导名额被同人占用的重放代价。

**算力**　0 + 0 + 0 H100 卡时（首轮、正式、预留）。公开教育表格、树模型、时间特征与 ID 置换均在 CPU，预计 15–40 CPU 核时。用独立模块/开课期重放支撑跨课程验证。

### Figure 1 与参考图

- **a**　(a) 学生×周的两张误报栅格，每周列计数相同，一张分散、一张集中。

- **b**　(b) 横轴群体，纵轴相对资格匹配置换的重复超额，用配对区间和逐周误报率作对照。

- **c**　(c) 横轴休整或惩罚程度，纵轴重复超额与退出召回，标出相同辅导配额的区域。

- [Calibrated early-warning models with fairness auditing and selective prediction for course withdrawal risk: Evidence from OULAD · Supplementary Figure S3](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0352867#pone.0352867.s011)。参考阈值下持出组的 HGB 混淆矩阵热图。Figure 1(a) 把热图行列改为学生×周，以相同列和直接显示哪些人反复误报。

- [Calibrated early-warning models with fairness auditing and selective prediction for course withdrawal risk: Evidence from OULAD · Table 5](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0352867#pone.0352867.t005)。固定风险名次或置信覆盖时报告预警量、精度和召回。Figure 1(c) 用同样的资源配额组织方法对照，把响应量换成重复误报超额和退出案例召回。

### 最接近的工作

- [Calibrated early-warning models with fairness auditing and selective prediction for course withdrawal risk: Evidence from OULAD](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0352867)（2026）。同数据上用固定早期窗口研究容量、阈值和子群误报；本题将同一人的重复预警作为基本审计对象。

- [Statistical Inference for Fairness Auditing](https://www.jmlr.org/papers/v25/23-0739.html)（2024）。用 bootstrap 做许多子群的统计保证，并可容纳自定义评价量；本题显式构造保留各周边缘率的身份持续性估计对象。

- [Open University Learning Analytics dataset](https://www.nature.com/articles/sdata2017171)（2017）。给出开放课程轨迹及数据结构以便重复验证；本题按同一学生构造预警历史并复用数据源。

- [Explainable Early Warnings for Dropout in Distance Education Through Longitudinal Assessment Trajectories: Evidence from the Open University Learning Analytics Dataset](https://www.mdpi.com/2306-5729/11/11/281)（2026）。同数据上构造三个时间截面的风险集，处理学生跨期重叠并报告容量受限预警；本题固定逐时误报边缘率，显式以学生跨周复发的错误定位审计。

### 后续线索

- [Calibrated early-warning models with fairness auditing and selective prediction for course withdrawal risk: Evidence from OULAD](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0352867) · 作者后续 · Discussion，Future work 段。作者明确建议将审计扩至交叉、小规模群体，并用多学期聚合和区间；还建议检验实际预警干预及潜在意外后果。 先检验每周汇总是否漏掉同一个人反复被误报的暴露问题，在多个开课期拟合区间并保持辅导名额一致。

<a name="idea-flux-identifiability-in-neural-operators"></a>

## 6. 守恒神经算子的通量可辨识性

Flux Identifiability in Conservative Neural Operators

科学机器学习 · General · 82.2/100 · 首轮 3 / 总计 17 H100 卡时

两个房间的总水量变化一模一样，水仍可能从不同通道流动。若代理模型要用于决定关闭哪条通道，这一差别会改变行动。

### 中英摘要

守恒神经算子可以快速预测物理量如何随时间变化，而控制与诊断有时还需要知道物理量流经哪些位置。我们检验，在状态预测和守恒都准确时，仅靠状态监督的代理是否仍会产生不准确的内部通量。我们构建带参考面通量的基准，并把状态误差无法检测的闭环流动与会改变状态的误差分开。我们设计优先覆盖不确定循环的测点选择方法，检验少量新增观测能否降低闭环误差。这项研究旨在确定何时可以依据守恒代理进行与通量相关的科学决策。

Conservative neural operators can rapidly predict how physical quantities evolve, while control and diagnosis may also require knowing where those quantities flow. We test whether state-supervised surrogates can predict incorrect internal fluxes despite accurate states and conservation. We construct a benchmark with reference face fluxes and separate closed-loop flow errors invisible to state predictions from errors that change those predictions. We design a sensor placement rule targeting uncertain circulation and test whether a few observations reduce those errors. The study aims to determine when conservative surrogates can support flux-dependent scientific decisions.

### 验证与查新

**隐藏前提**　神经 PDE 代理常用状态误差及守恒误差验证模型。状态变化只约束通量的离散散度，闭合环路中增减成对的流，单靠这些观测仍可留下多种解释。

**待验证现象**　仅监督密度轨迹时，守恒代理在保持相似状态误差的条件下，可能对内部通量作出不同预测。误差集中在散度算子的循环零空间，在有边界及本构约束后是否仍剩下足以影响决策的误差，是主要检验。

**机制与控制**　用有限体积更新写出 u_next = u−Bf，构造闭合环流 c 满足 Bc=0，又与已知边界通量相容。显式划分梯度/散度可见部分与循环自由度。仿真对照比较无通量监督、稀疏通量观测和守恒加本构约束，相同场误差下估计循环分量。

**统计设计**　在两个有高精度数值真值的非生物域验证，首选带壁面二维平流扩散与浅水流。训练与评测按速度场、几何或边界参数划分，跨轨迹种子配对 bootstrap 95% CI。若第二域缺可靠面通量，从保守数值求解器重放而不以连续场插值冒充面通量真值。

**小基准**　约 480 条 32² 或 64² 网格轨迹，第二域可先保留为 80 条留出轨迹。每条记录状态场、内部面真值、已知边界条件与可配置的稀疏通量观测。FNO 作为场误差参照，保守局部网络和 FluxNet 式模型比较通量误差与采样部署需求。

**对应修复**　在固定边界及已知本构约束下定义可行循环基。对于线性化测量，测点矩阵乘循环基后列满秩才能消除全部局部歧义，少量测点只承诺降低任务相关的分量。比较不确定方向驱动布点、带列主元 QR 的几何布点、随机布点、额外状态观测以及最小能量规范。各方法同测量数量，按真实面通量和局部路径过流估计比较。

**决策阈值**　先在已知闭环中验证分解精确。两类物理域中至少一种在匹配状态误差和已知边界条件后得到 CFE ≥0.10，跨场种子 CI 下界 >0.03，并且 ≤1% 面的选择性观测相较随机测点降低至少 15% 相对误差。否则缩成谱分析或停。

**投稿定位**　有简洁线性可辨识命题、跨物理域的小规模诊断和传感器设计。科学场景提供真实结构，研究贡献可推广到守恒式学习问题。

**重合风险**　零空间是已知线性代数事实。创新要依赖本构约束后仍有实际误差、一基准拿到正确内部面通量，以及可复现的同成本测点改进。只有构造闭环不能支持方法论文。

**二次查新**　2026 年已有工作得到一维周期有限体积的通量规范自由度，也已有工作用唯一的表示学习散度为零的物理场。本题仅保留二维、有壁或空间不均匀情形下的未观测面通量、由此改变的局部决策，以及等预算布点。需要纳入已有本构约束和最小能量通量基线。若二者已经消除有决策意义的差异，就停止。

**指标**　循环通量歧义误差（Cycle-Flux Error）。CFE = ||P_ker(B_int)(f_hat−f*)||₂ / (||f*||₂+ε)。B_int 是固定边界条件下的内部面关联算子，投影限定到可行循环子空间。CFE 无量纲，越小越好，另报面通量单位下的路径积分误差。 对真值加可控闭合环流时，状态和守恒误差保持恒定，CFE 随剂量单调上升。对纯散度误差，CFE 应接近零而状态误差升高。用面通量直接积分与闭合环流投影交叉验证。

**算力**　3 + 10 + 4 H100 卡时（首轮、正式、预留）。小网格有限体积数据可在 CPU 并行，预计 35–65 CPU 小时。H100 预试 3 卡时，正式 10 卡时训练低容量 FNO 与保守局部基线及测点消融，预留 4 卡时用于第二域重复。

### Figure 1 与参考图

- **a**　示例画网格同一时刻的相同密度，分别标两套流向不同的内环箭头及完整边界条件。

- **b**　画匹配状态误差后不同训练种子的循环误差分布和守恒误差，理论零点单独标注。

- **c**　画随机和方向敏感的测点位置，并用真实回放比较在等测量数量下的歧义。

- [CLNO: Conservative Local Neural Operator for Compressible Flow Prediction · Figure 1](https://arxiv.org/pdf/2610.16040#page=4)。局部子域、共享界面通量和守恒状态重建的工作流。用于 Fig. 1a，只取相邻单元和箭头，画两个状态相同而内部环流不同的示意。

- [CLNO: Conservative Local Neural Operator for Compressible Flow Prediction · Figure 2](https://arxiv.org/pdf/2610.16040#page=10)。状态真值、两个模型与各自时空误差在同一布局中比较。用于 Fig. 1b，把面板改为同范围的状态误差图与循环通量误差箭头，并在实际仿真后填值。

### 最接近的工作

- [FluxNet: Learning Capacity-Constrained Local Transport Operators for Conservative and Bounded PDE Surrogates](https://proceedings.mlr.press/v306/lan26c.html)（2026）。表征邻接单元之间的累计运输并保证离散守恒。本题比较真实通量及散度不可见的自由度，检验运输表征何时可以解释。

- [CLNO: Conservative Local Neural Operator for Compressible Flow Prediction](https://arxiv.org/abs/2610.16040)（2026）。用局部平均状态演化与细尺度重建守恒预测。本题固定守恒与状态误差，评测局部通量观测的辨别额外价值。

- [Flux-form spatiotemporal neural operators for coarse-grained dynamics of multiscale PDEs](https://arxiv.org/abs/2608.18148)（2026）。用通量散度形式构建守恒演化，并以状态轨迹的长时准确性和统计保真度验证。可作为状态预测强基线。

- [Learning in the Transverse Subspace: A Minimal Representation for Divergence-Free Operator Learning](https://arxiv.org/abs/2609.35884)（2026）。为已观测的散度为零向量场选择唯一潜表示。这里的输入是标量状态与边界数据，目标是识别未观测的真实面通量。

- [Exact Finite-Horizon Memory, Conditioning, and Dissipative Decay in Coarse Upwind Finite-Volume Prediction](https://arxiv.org/html/2608.08633#S8)（2026）。已分析一维周期网格的常值面通量自由度和粗网格未来可观测性，应作为理论近邻。本题测量二维内部循环分量的误差及测点成本。

### 后续线索

- [CLNO: Conservative Local Neural Operator for Compressible Flow Prediction](https://arxiv.org/pdf/2610.16040#page=16) · 作者后续 · §5 Discussion and conclusion，第 16 页。作者说明局部分区的积分守恒并不强制重建场逐点满足控制方程，并提出局部物理损失或可微校正。 把物理失配具体化为散度不可见的内部面环流，将本构约束与有限面观测设为可证伪的竞争修复。

<a name="idea-rare-example-batch-clipping"></a>

## 7. 批次梯度裁剪对稀有样本的更新影响

Rare-Example Updates under Batch Gradient Clipping

随机优化 · General · 82.0/100 · 首轮 3 / 总计 24 H100 卡时

同一张罕见鸟类照片贡献的梯度没变，却可能因为和哪些常见类别照片同批而被更多削弱。

### 中英摘要

梯度裁剪把过大的更新限制在可控范围内，通常根据整批样本的合成梯度来决定缩放。对同一个稀有样本，参与合成的常见样本不同，可能使它得到不同的学习权重。我们检验这种同批效应是否压制稀有类别的更新，并用固定梯度、匹配范数和训练中的配对批次把它与噪声水平区分开。我们构建包含可解析案例和两类图像数据的长尾基准，并设计在全局范数限制内保留稀有梯度贡献的方案。实验将检验模型能否在等耗时下维持稳定性并改善低频类别表现。

Gradient clipping stabilizes training by limiting the aggregate update from each batch. For a rare example, this rule can assign a different effective learning weight depending on which common examples share its batch. We test whether this dependence suppresses rare-class learning using norm-matched gradient interventions and paired training runs. We construct a long-tail benchmark with analytical examples and image data, then design an update that reserves part of the gradient norm budget for rare classes. Compute-matched tests examine whether this treatment preserves stability while improving rare-class learning.

### 验证与查新

**隐藏前提**　全局梯度裁剪稳定训练，常用总梯度范数和整体误差评估。范数取决于样本梯度的向量和，整体稳定无法量化同批样本对稀有类别更新的影响。

**待验证现象**　稀有样本的梯度保持率会被同批常见样本的强方向系统性压低；在固定训练例序和参数的局部实验中，重配批次的影响大于同等随机噪声，并能解释未配平裁剪实验中的部分尾部误差。

**机制与控制**　冻结模型和稀有梯度 r，更换范数匹配的常见梯度 h，比较梯度同向、正交和反向三组。统一计算 g=r+h，再乘 min(1,τ/||g||₂)。随后以相同图像暴露量训练，做批次搭配×是否裁剪的交互差分；从未触发裁剪的步作为负对照。 对等范数、等损失分位的常见样本做同样的跨批重配，比较稀有和常见样本的有效权重差。单一批次内的全局裁剪系数对所有样本相同。

**统计设计**　CIFAR-100 人工长尾版和 iNaturalist 公开图像中预先冻结的轻量视觉特征，按类划分频率档、固定训练随机种子与调参预算。报告种子内配对的尾部召回变化和置信区间，另按类自助报告异质性；实测同时记录裁剪率、常见类表现、实际优化步长和处理样本数。

**小基准**　二维可解析梯度合成器、CIFAR-100-LT 两个预定义长尾强度、iNaturalist 约 12,000 个图像的可复现索引，ResNet-32 和冻结骨干的分类头分别检验。比较全局裁剪、无裁剪、换阈值、逐样本裁剪与类别平衡、平方根和等暴露量的配平批次。

**对应修复**　对含稀有类的步拆出其梯度分量，先在固定额度内保留一部分，再沿其余梯度方向缩放到全局范数上界。比较头尾分量估计开销、同范数与同 wall-clock 的逐样本裁剪，明确有动量时该约束约束的是输入梯度。

**决策阈值**　至少两个长尾强度中，稀有梯度保留差的配对 95% 区间上界低于 −5 个百分点，并且搭配×裁剪交互的尾部召回损失下界超过 1 个百分点。若修复在匹配总耗时下尾部收益不足 1 个百分点，保留机制研究而不主张优化器增益。 若常见样本对同一操纵的有效权重差与稀有样本相当，限定结论为一般批次组成效应。

**投稿定位**　针对常用随机优化操作研究样本组成的机制，可解析控制、真实训练和复杂度比较三者配套，主类型 General。

**重合风险**　2026 年已有在同 CIFAR-100-LT 上的批次采样比较；重尾分析、逐样本和参数组裁剪也已有。若等类暴露的夹角配对与裁剪开关无法形成可复现的交互，论点退化为采样或向量运算。方法额外计算和稀有分组质量必须算入证据。

**二次查新**　最新长尾采样和逐样本裁剪研究已分别改变采样概率与裁剪对象。这里保持各类曝光和既有全局裁剪顺序，要求稀有类负向效应在已匹配范数与损失的常见样本对照中仍可识别，且从优化步延伸到独立测试表现。

**指标**　稀有梯度保留差（Rare-Gradient Retention Gap）。100×E[s(r,h_aligned)−s(r,h_orthogonal)]，其中 s=min(1,τ/||r+h||₂)，匹配 h 的长度并复用 r；单位百分点。越负代表与常见梯度对齐时稀有贡献的额外衰减越大。 在冻结参数的合成梯度中有可计算真值；在完整训练按均值损失归一化，并在裁剪关闭时回零。检验该差是否能跨配置预测尾部召回损失。

**算力**　3 + 17 + 4 H100 卡时（首轮、正式、预留）。主实验以 CIFAR 规模 ResNet-32 的约 24 次短训练为主，iNaturalist 冻结一次特征后只训小头。用 3 卡时首轮测吞吐，超出则缩减次要阈值网格，保留配对种子和独立数据。

### Figure 1 与参考图

- **a**　(a) 一个不变的稀有向量与两个不同常见向量合成，标出裁剪圆和各自缩放后的稀有箭头。

- **b**　(b) 横轴同批梯度夹角，纵轴保留率，绘制匹配范数的实测散点与区间。

- **c**　(c) 画同耗时下尾部召回与总体准确率，检验修复是否提高尾部表现并保持稳定。

- [Robust and Fast Training via Per-Sample Clipping · Figure 1](https://arxiv.org/pdf/2605.02701#page=7)。以不同重尾噪声情形并排显示三种优化方案的收敛。Figure 1(b) 借其并排受控情形布局，把噪声档改成范数匹配的梯度夹角，把纵轴改为稀有贡献保留率。

- [Robust and Fast Training via Per-Sample Clipping · Figure 3 / Table 1](https://arxiv.org/pdf/2605.02701#page=7)。对照 CIFAR-100 真实训练的训练/验证准确率和用时。Figure 1(c) 用实测墙钟时间对比不同裁剪方式，换成头部准确率和尾部召回。

### 最接近的工作

- [From Optimization to Generalization under Heavy-Tailed Data: The Role of Gradient Clipping](https://proceedings.mlr.press/v306/shestakov26a.html)（2026）。分析重尾数据下梯度裁剪的优化和泛化；这里固定范数与边缘频率，观察样本配对形成的方向依赖。

- [Robust and Fast Training via Per-Sample Clipping](https://arxiv.org/abs/2605.02701)（2026）。分析逐样本裁剪的重尾鲁棒性与 CIFAR-100 表现；本题把逐样本裁剪作为基线，检验固定全局规则对稀有梯度的同批效应。

- [Why Adaptive Optimizers Underestimate Rare Tokens](https://arxiv.org/abs/2609.37535)（2026）。研究自适应矩估计对罕见 token 的影响；本题先用 SGD 隔离同批裁剪，再用自适应优化器查外推。

- [Mini-batch Sampling Strategies for Long-Tailed Image Classification: An Empirical Study on CIFAR-100-LT](https://arxiv.org/abs/2609.16365)（2026）。在同架构、同长尾设定比较四类采样策略和梯度偏差。本题固定类暴露量，先切换匹配范数的同批角度，再测对全局裁剪的交互。

### 后续线索

- [Robust and Fast Training via Per-Sample Clipping](https://arxiv.org/html/2605.02701v2#S5) · 作者后续 · §5 Conclusion。作者明确指出固定阈值在实测中可能更好，并询问逐样本剪裁用固定阈值能否得到最优收敛率。 固定阈值和范数，仅检验全局裁剪中的同批方向对稀有样本的影响，再比较局部修复，无需给最优收敛率证明。

<a name="idea-revised-target-online-learning"></a>

## 8. 在线学习中的目标值重复修订

Online Learning with Repeated Target Revisions

在线学习 · General · 82.0/100 · 首轮 0 / 总计 4 H100 卡时

一个月的就业增量先报初值，后来连续修订两次。如果每次发布都作为新训练样本，模型会把同一个月当成三个独立月份。

### 中英摘要

在线模型会在新的统计数字发布后更新，但一次发布既可能增加一个观测，也可能修订同一个旧观测。将所有版本依次作为新样本可能放大修订频繁时期的权重，使已经被替代的数值继续影响模型。我们检验这种影响是否独立于首次发布延迟，并通过保持最终值和发布时点来区分重复加权与早期误值的残留。我们构建由官方历史版本生成的重放基准，并用逐记录修订校正来保持训练信息最新。真实数据和受控重复实验将检验这种校正何时在给定更新时间内优于追加或延迟训练。

Online models update when new statistics are released, but a release may either add an observation or revise one already used for training. Treating every revision as fresh supervision can overweight frequently revised periods and preserve the effects of superseded values. We test whether these effects survive control for the initial reporting delay, distinguishing repeated weighting from stale target values at fixed final outcomes and release dates. We construct a replay benchmark from official vintages and design a record-level correction that updates the available target without counting it twice. Replay tests examine when this treatment improves learning under a fixed update-time budget.

### 验证与查新

**隐藏前提**　流式监督更新把一次标签到达当成一条新证据，通常没有区分新记录与旧记录的新版本。修订频繁的时期会被重复加权，旧值的更新影响还可能与新值相叠。

**待验证现象**　在最终标签、首次发布滞后及数据流保持不变时，修订次数的异质性会使追加式在线学习偏离一记录一权重的可行参考；只重放近期修订能否恢复取决于修订年龄。

**机制与控制**　固定每条记录的首次发布、最终版本和最终发布时间，只增删中间版本。分开两种干预：插入原值重复发布，同时改变中间修订幅度但保持版本数。前者隔离重复加权，后者隔离历史误值残留。等修订次数的样本流与一次性静态纠错作对照。

**统计设计**　用 ALFRED 与 Philadelphia Fed 实时数据集的不重叠就业、工资、产出序列构造带发布日期的逐周更新日志。预测特征冻结在原预测时间；同一月份在某日之前只可读取该日已发布的版本；固定 12 个月版本为事后评价标签。按年份及序列块做配对区间。经济序列共享冲击，按共同年份重抽样，报告以发行流程为单位的留一验证。

**小基准**　约 8–12 条有足够发布历史的月度或季度指标，一个公开的观测期—版本表，以及可解析的岭回归合成数据。前期时段选配置，后期时段顺序验证；基线为追加、只看首次、等固定确认才训练、定期完整复算，以及相同版本可用性的逐条替换参考。

**对应修复**　在线岭回归给定原记录特征，使用同一记录权重对 Xᵀy 加 x·(y_new−y_old)，XᵀX 不增；对非线性小模型缓存低维嵌入，以版本替换或短重放减少历史影响。与等时延的全量复算、最新标签增量微调及一步负梯度纠错比较。

**决策阈值**　两类不同的修订流程中方向一致，追加相对同信息替换的超额损失合并至少 5%，按年配对的 95% 下界大于 0；实时修订法在等更新时间下至少收回 30% 额外损失。若效果只出现在人工重复发布，或当前版本的定期重训在等更新时间已消除差距，停止推广。

**投稿定位**　主问题是流式监督数据中观测与修订的区分，明确可解析在线校正、训练动态与行为统计，适合 General。

**重合风险**　在线标签延迟、静态错误数据纠正和经济版本可见性均有相邻工作。若没有重复更新的独立机制和同信息同预算改进，增量主要是预处理。公开经济数据用于评估算法，避免推导政策或投资结论。

**指标**　修订重复学习代价（Revision Replay Excess Loss）。100×Σ(L_append−L_replace)/ΣL_replace，其中 L 为在同预测起点、同发布信息下对 12 月后目标值的标准化平方误差，单位为相对百分比，越高表示同一记录重复训练的额外代价。分母过小时按预注册规则报告绝对差。 固定同一最终值及版本时间的重复发布应在一记录一权重的参考法中完全无效。另报告等待确认的迟滞损失与更新时延，检验指标不会以不接收新数据获利。

**算力**　0 + 3 + 1 H100 卡时（首轮、正式、预留）。实体版本重放、在线岭回归和统计以 CPU 为主，预估 15–40 CPU 核时。GPU 只做受控小 MLP 和诊断复现，无需训练时序基础模型。

### Figure 1 与参考图

- **a**　(a) 一个观测期与同一数值的三条发布日期连线，给出追加三次与版本替换一次的训练权重。

- **b**　(b) 横轴中间版本的追加次数或修订年龄，纵轴等终版、等发布日期的超额误差，独立年份区间待实验填写。

- **c**　(c) 横轴允许更新时间，纵轴到 12 月版本的损失，同时画出首次即训练、等确认、替换和复算。

- [Forget or Fine-tune? A Comparative Study of Machine Unlearning Strategies for Noisy Label Correction · Figure 1](https://arxiv.org/pdf/2608.30046#page=1)。并列训练、重新训练和遗忘纠正流程。Figure 1(a) 用同一日期序列和带版本键的三次发布代替静态表，显示同一个月的不同训练计数。

- [Corrective Machine Unlearning · Figure 1](https://arxiv.org/pdf/2402.14015#page=2)。并排展示去掉已识别的删除数据与彻底清除受污染数据的差别。Figure 1(c) 借同一金标准排布，把可见版本固定，替换不同训练更新与耗时，避免把未来终版用作在线参考。

### 最接近的工作

- [Label Delay in Online Continual Learning](https://arxiv.org/abs/2312.00923)（2024）。研究只有一个标签在延迟后可见，并用记忆重放缓解；本题研究同一记录有多次可用但会被替换的目标，以及版本追加造成的重复权重。

- [Forget or Fine-tune? A Comparative Study of Machine Unlearning Strategies for Noisy Label Correction](https://arxiv.org/abs/2608.30046)（2026）。对训练完毕的图像模型比较静态标签纠正策略；本题将订正次数和时间在线随机化，标签修订的先后都能影响模型。

- [MACROCAST: A Vintage-Consistent Time Series Foundation Model for Real-Time Macroeconomic Forecasting](https://arxiv.org/abs/2606.28670)（2026）。处理版本一致的可用性和未来信息泄漏；本题在相同可用版本、相同模型和相同测试观测下，隔离更新账本的追加或替换。

### 后续线索

- [Forget or Fine-tune? A Comparative Study of Machine Unlearning Strategies for Noisy Label Correction](https://arxiv.org/html/2608.30046) · 作者后续 · Conclusion 末段。作者提出比较更大骨干、考虑误判为脏标的数据，以及扩充遗忘特定评价和开放集目标。 在小模型做输入无误或原值不变的重复发布负对照，检验更新能否区分实际修订与无变化记录。重复发布和版本流是本研究的延伸。

<a name="idea-annotation-source-dependence"></a>

## 9. 共享标注示例对主动复核的影响

Shared Instruction Examples in Active Re-Annotation

主动学习 · General · 80.5/100 · 首轮 0.5 / 总计 3.5 H100 卡时

两位标注员都把模糊照片中的猫认成了狗。若两人先看过同一张容易误导的示例，再花一次标注预算可能只会重复旧错误。

### 中英摘要

主动学习在预算不足时复核最不确定的训练标签，这依赖不同人能为同一问题带来不同证据。若标注人员从相同示例学会了同一种误判，增加一票可能既不纠错，也让系统过早停止核验。我们检验等难度样本中共享示例是否降低第二票的净纠错价值，并通过随机分配规则等价的演示与不相关类别的对照来识别这一效应。我们构建带来源记录的小型复核基准，并设计按错误来源分配下一票的采样规则。等预算下的纠错和独立测试表现将检验这种规则能否改善训练数据的标签质量。

Active learning spends scarce annotation effort on uncertain labels, assuming that a new reviewer brings new evidence. Reviewers trained on the same examples may repeat the same mistake, leaving the error intact while making it easier to stop reviewing. We test whether shared instruction examples reduce the corrective value of a second annotation by randomly assigning rule-equivalent demonstrations and using unrelated categories as controls. We construct a small re-annotation benchmark with recorded instruction sources and design a query policy that prioritizes independent evidence. Equal-budget correction and held-out learning tests assess the value of accounting for instruction sources.

### 验证与查新

**隐藏前提**　重复复核通常把不同人员的判断当成新证据，但团队往往共用示例和作业说明，表面一致可能掩盖有共同来历的错判。

**待验证现象**　在单人准确率和图像难度匹配时，同示例组的第二票纠正常见混淆的概率更低；有关联的错误会让不确定性驱动的采样提前停止复核。

**机制与控制**　把两套等长、规则一致的演示集随机分配给标注员，交换关键边界示例，其余内容固定。对同一图片构造同示例与跨示例的不同人员二票配对，按首票和任务难度分层。示例与目标类别无关的类别作安慰剂。模拟贝塔二项相关噪声与仅有单人精度差异两种生成过程。

**统计设计**　先用客观图像粗类标签和 CIFAR-10H 原始人类投票确定难度范围，再做约 1,200 张图片、48 名经同意的标注员、约 4,800 条判断的随机实验。主结果按图片与标注员双向聚类或作随机化检验，报告首票错误条件下的二次纠正率差及 95% 区间，同时分别报告首票错误率和复核造成的错误引入。把每个示例所在类排除出它自己的测试集，并固定类别配额。

**小基准**　约 1,200 张可仲裁的图像，实例、标注员、演示图片三类 ID 带匿名拆分索引。保留 3 种规则等价的任务设置和共同难例；以随机复核、熵复核、模型无关的主动标注策略、GroupAnno 的聚合作基线。只发布去标识的研究记录和可再生索引。

**对应修复**　用按示例源折减后的预期纠错收益决定复核谁。高混淆、同源一致的案例优先交给另一套等价示例的人员；与只增加人数、只换个人以及事后做 GroupAnno 聚合比较。

**决策阈值**　预注册主比较。若两套任务中的方向一致，且合并后的每 100 次复核净增益至少 5 个、双向聚类 95% 下界大于 0、单人正确率差异处于 ±2 个百分点的等效区间，则做下游学习；若首票难度或示例规则理解无法配平，先停因果结论。

**投稿定位**　主贡献是主动复核的采样机制和随机识别，适合 General。标注人的独立性是可控制的学习资源，结论可跨任务复核。

**重合风险**　GroupAnno 已验证群体相关偏差。2026 年的标注测量框架已分解情境噪声与关系匹配，MA³S 已研究复核冗余。区别应来自演示来源随机化、第二票边际纠错收益与同预算抽样，外推限于可仲裁标签。

**指标**　跨示例复核净增益（Cross-Example Review Gain）。100×{E[1(复核后答对)−1(首票答对)|跨示例]−E[1(复核后答对)−1(首票答对)|同示例]}，以每 100 次复核新增正确标签计，正值越大说明跨示例复核越有价值。复核后使用预注册的同一聚合决策。 检验指标是否预测同成本训练的干净测试集效用，在与演示无关的安慰剂类上接近零，并在提高随机错误但保持来源独立时与来源相关效应区分。

**算力**　0.5 + 2 + 1 H100 卡时（首轮、正式、预留）。GPU 仅用于冻结小型视觉特征和轻量分类头，约 12 次短跑；查询策略和统计主要在 CPU。主要成本是约 36 标注人时，启动需先确认招募和标注同意。

### Figure 1 与参考图

- **a**　(a) 同一模糊的猫图和相同首票，用两条分支表示来自同一或另一套演示的独立标注员。

- **b**　(b) 同人群、同首票难度下显示复核净增益和置信区间，安慰剂类别作空心点，待实测填入。

- **c**　(c) 横轴复核次数，纵轴独立测试表现，连同等预算基线呈现。

- [Revisiting Active Learning under (Human) Label Variation · Figure 1](https://arxiv.org/pdf/2507.02593#page=1)。传统主动学习闭环和纳入标注差异后的额外步骤。借其在查询处加分支的构图，Figure 1(a) 只保留同一图片、共享或不同的演示与第二票。

- [Toward Annotator Group Bias in Crowdsourcing · Figure 1](https://aclanthology.org/2022.acl-long.126.pdf#page=5)。GroupAnno 图模型把群组偏差与个体偏差分层。借箭头表达共享来源回流到同类错误，Figure 1(b) 则换为演示随机分组下的实测净值。

### 最接近的工作

- [MA³S: Model-Agnostic Active Annotation Strategy for Crowdsourcing](https://proceedings.mlr.press/v306/zhang26bv.html)（2026）。使用在线不确定性与近邻图减少重复标签和相似样本冗余；这里研究条件于同一个样本时，两票是否共享错误来源。

- [Toward Annotator Group Bias in Crowdsourcing](https://aclanthology.org/2022.acl-long.126/)（2022）。验证群体相关偏差并提出概率聚合。这里随机化演示来源，估计额外复核的纠错增益，并前置到采样决策。

- [NUTMEG: Separating Signal From Noise in Annotator Disagreement](https://aclanthology.org/2025.emnlp-main.144/)（2025）。用 Bayesian 模型保留意见差异、分离标注噪声。这里仅测试可仲裁任务，用演示随机化区别制度同源错误。

- [From Ground Truth to Measurement: A Statistical Framework for Human Labeling](https://arxiv.org/abs/2604.07591)（2026）。实证分解标注任务的样本难度、个体偏差、情境噪声和关系配合；本题将演示共享做成随机操控，并考察下一次付费复核的收益。

### 后续线索

- [Revisiting Active Learning under (Human) Label Variation](https://arxiv.org/html/2507.02593) · 作者后续 · §4.3 Annotator Selection Function，§5 Conclusion。作者明确将人选纳入主动学习循环，指出采样函数还需选择具体的标注员，呼吁进一步做实证。 缩到有可仲裁答案的图像复核，用演示随机化单独检验两票共享来源的代价，避开把主观标签差异当错误。

<a name="idea-queue-policy-transport"></a>

## 10. 容量匹配下的排队策略跨站点评估

Transporting Queueing Policies across Capacity-Matched Sites

因果策略学习 · General · 80.5/100 · 首轮 0 / 总计 0 H100 卡时

两个客服点平均来电量、人工班次和平均时长都一样。如果长电话集中在来电高峰，一个站点学到的优先级规则换到另一个站点可能适得其反。

### 中英摘要

客服系统常把在一个站点验证过的排队规则用于流量与人力相近的站点。相同的平均负荷仍可能掩盖重要差异，因为长业务是否集中在高峰会改变每次排序给其他用户造成的等待。我们检验匹配平均负荷和服务时长分布后，改变这种聚集是否会逆转策略选择，并用可完全重放的双站实验估计反转代价。我们构建由真实服务日志参数化的小型基准，并设计用短期目标随机试验校正策略选择的分层估计。研究将明确何时复用已有策略仍需目标站点的拥塞证据。

Service teams often transfer queueing policies between sites with similar traffic and staffing. Equal average load can conceal whether long jobs arrive together at peak times, changing how each decision delays other customers. We test whether this concentration reverses policy rankings after matching load and service-time marginals, using paired queue replays to estimate the cost of a reversal. We construct a compact benchmark grounded in service logs and design a stratified correction using a short randomized trial at the target site. The study assesses when transporting a policy requires evidence about target congestion.

### 验证与查新

**隐藏前提**　常见的跨站点策略验证匹配流量规模与服务容量，再把源站点的策略排序带到目标站点；客户之间互相占用服务时间，隐藏的到达与服务时长耦合改变了外溢效应。

**待验证现象**　服务时长与瞬时到达强度的耦合可以在相同平均负荷、相同时长边缘分布和相同优先类配额下改变策略胜负；目标站点的短期整队列随机切换能发现这种翻转。

**机制与控制**　在可完全重放的离散事件服务模型中保持每类来电数、服务时长直方图、班次、随机到达模板相同，只在同类中交换服务时长与时点，形成高峰长单集中和分散两站。负对照为低利用率和服务时长在所有窗口固定；分别分析切换后的残留队列时长。

**统计设计**　用 Technion SEE Lab 的匿名银行客服逐通话数据抽取真实到达、服务耗时与弃接日志，早期周拟合形状，后续未用周锁定重放轨迹。用同一输入的配对队列日 bootstrap 估计每千通未达 SLA 的策略差，用随机切换模拟验证置信区间覆盖。历史日志用于检查流量形状，不用于宣称真实换策略的因果效果。

**小基准**　小型队列生成器、约 200 对完整可重放的工作日场景、每种目标型至少 30 对联合观测。基线包括先来先服务、按预测工时优先、类别优先、只按平均利用率校正、利用全目标随机试验的上界参考。

**对应修复**　用小规模目标站点整队列切换估计峰谷时段的相对策略效果，再用联合到达和服务形状分层运输，只有臂覆盖时给决策区间。与同开销不分层切换、仅用目标容量作校正和选择无条件安全策略比较。

**决策阈值**　若 3 个预注册耦合强度中至少 2 个的配对 95% 下界显示反转损失超过每千通 10 个，低利用率安慰剂损失不超过每千通 5 个，且受限切换可收回至少 30% 的平均损失，则继续。真实日志若无法稳定重构时长与窗口，保留理论+模拟且缩窄主张。

**投稿定位**　核心是干扰下策略价值的可运输性、反例和代价可估计性，适合 General；若后续可证明识别界且理论为主，可重判 Theory。

**重合风险**　已有同站拥塞下的 switchback 推断、状态依赖服务时间模型和资源约束策略优化。贡献应来自固定边缘的双站运输反例与最小目标测量。真实日志验证仅覆盖服务过程建模，不证明现场策略效果。

**指标**　跨站策略反转损失（Policy Reversal Loss）。L_T(π_S)−min_{π∈Π} L_T(π)，L_T 为每 1,000 通超过预设等待阈值或弃接的通话数，π_S 为源站点选中的策略。越小越好；同时报告相对于同一对策略的符号是否反转。 双站随机重放提供策略价值真值；相同站点的重复采样给假阳性基线，检查跨站效应是否随排队机制的关闭而消失。

**算力**　0 + 0 + 0 H100 卡时（首轮、正式、预留）。离散事件模拟、策略树/回归均在 CPU，预计约 20–60 CPU 核时。用最小双站反例先验证识别，再并行场景和重抽样，不需要 GPU。

### Figure 1 与参考图

- **a**　(a) 两条真实形状或合成示意时间线的均值相同，标明长电话在峰段集中或分散。

- **b**　(b) 横轴服务时长与高峰的耦合强度，纵轴两策略的 SLA 差，用配对实测区间标出零线及持平处。

- **c**　(c) 横轴目标试验窗口，纵轴反转损失，比较平均负荷校正、等预算切换和拥塞分层。

- [Experimenting Under Stochastic Congestion · Figure 1](https://arxiv.org/pdf/2302.12093#page=3)。用箭头展示来客、等待队列、服务口及离开。Figure 1(a) 保留队列流向，在上方叠加等均值到达轨迹与长电话集中或分散。

- [Causal Inference under Interference through Designed Markets · Figure 1](https://arxiv.org/pdf/2504.07217#page=30)。排列直接效应和全局效应以展示估计偏差。Figure 1(b) 使用同一零线上的成对点，只画匹配平均负荷下源/目标策略的每千通 SLA 差和区间。

### 最接近的工作

- [Experimenting Under Stochastic Congestion](https://arxiv.org/abs/2302.12093)（2023）。研究用队列结构改进同一系统的随机试验及策略梯度估计。这里改变研究对象为站点间的策略排序运输，控制平均容量与边缘分布。

- [Causal Inference under Interference through Designed Markets](https://arxiv.org/abs/2504.07217)（2025）。利用市场机制识别含外溢的需求侧干预，研究在同一机制下的估计。本题用服务时长与需求峰值的联合差异构造目标站点反转。

- [Constrained Stochastic Policy Targeting under Heterogeneous Partial Interference](https://arxiv.org/abs/2611.18444)（2026）。在部分干扰及资源或结果约束下优化随机策略。本题以目标站点短随机切换验证在共用队列中政策反转的局部校正。

- [Translating Empirical State-Dependent Service Times Into Queueing Models](https://journals.sagepub.com/doi/10.1177/10591478241309662)（2025）。研究如何把随队列状态变化的经验服务时间用于模型，指出状态和测量时机的重要性。本题固定服务时长边缘，用时间耦合构造策略选择反转并验证少量目标试验。

### 后续线索

- [Causal Inference under Interference through Designed Markets](https://arxiv.org/pdf/2504.07217#page=32) · 作者后续 · §7 Discussion。作者提出需要研究具有供给方反应或战略行为的机制，并探索结合因果模型与制度结构的稳健估计。 先固定人员供给与顾客行为，检验跨站服务强度耦合能否单独改变策略胜负。若成立，再把反应模型放到敏感性分析。

- [Experimenting Under Stochastic Congestion](https://arxiv.org/html/2302.12093) · 研究推演 · §2 Model，队列示意与服务速率设定。原图所示模型让入队者以相同处理速率被服务。把时长分布与到达相位的相关性作为训练到部署的修饰因素，是本题的推演。 用相同边缘分布、不同依赖结构的站点对来检验这一点，报告目标切换的最小标定量。

<a name="idea-federated-client-boundaries"></a>

## 11. 联邦优化对客户端边界的敏感性

Client Boundary Sensitivity in Federated Optimization

联邦学习 · Negative Results · 80.0/100 · 首轮 2 / 总计 12 H100 卡时

同一机构把现有数据从一个逻辑客户端迁到两个进程，所有记录都还在。这一部署变更仍可能改变全局模型的更新方向和算法排名。

### 中英摘要

联邦学习系统会调整数据由哪些进程处理，即使参与训练的记录没有变化。我们检验，仅重划逻辑客户端的边界是否会改变全局模型更新和算法表现。我们构建固定记录、权重和梯度计算预算的配对基准，用单步聚合的不变性对照多步更新的偏差。我们评估已有控制变量与机构级参考梯度是否能够减弱这种敏感性，并量化额外通信费用。这项研究旨在明确哪类划分应纳入联邦优化的可复现评测。

Federated systems can change which processes handle training records even when the records themselves are unchanged. We test whether redrawing logical client boundaries alone changes the global model update and the relative performance of optimization algorithms. We construct a paired benchmark with fixed records, weights, and gradient budgets, and use single-step aggregation invariance to validate differences that arise after multiple local steps. We evaluate established control variates and an organization-level gradient reference, accounting for their communication costs. The study aims to identify which partition choices matter for reproducible federated optimization.

### 验证与查新

**隐藏前提**　样本加权聚合常被理解为近似优化同一批数据。每个客户端多步更新后，每条梯度已在不同参数点计算，仅维持记录和权重相同不足以保持训练动力学。

**待验证现象**　在全参与、同步、冻结记录与总梯度访问次数的条件下，重划客户端边界会在多步本地训练中改变全局更新和测试表现，尤其在原机构内部的子组梯度方向不一致时。单步且按样本加权时该影响应消失。

**机制与控制**　以机构或写作者作为固定簇，再对每个簇等大小地拆分逻辑客户端。用全批梯度的一步条件作解析零效应对照，另以 IID 随机拆分对照按符号/主题拆分。每客户端每步扫一遍本地数据，使两种划分每轮样本梯度调用总数相等，聚合权重固定为记录数。分析二阶项的 Hessian–梯度配对。

**统计设计**　FEMNIST 写作者与一种 FedScale 自然分组任务，另外用可解异质二次函数识别机制。样本和初始化固定，对同一初始参数、随机种子和簇进行反事实重放。按种子和数据簇配对统计 95% CI，并报告跨数据集方向，不将多轮更新当独立样本。

**小基准**　每个自然任务约 50–100 个可拆分原客户端，匹配 1×、2× 与 4× 逻辑划分，选 1、2、5 个本地步数，固定训练数据与测试集。比较集中式 SGD、FedAvg、FedNova、SCAFFOLD，同时按相同通信字节追加实际预算切片。

**对应修复**　允许同一物理机构内的逻辑客户端在多步训练前共享机构级参考梯度，并以各自与机构参考的梯度差作轻量控制变量。对照标准 SCAFFOLD、减少本地步数和相同预算的机构内共享权重。若已有方法消除主要偏移，以负结果和公平仿真设置为主要贡献。

**决策阈值**　解析和数值单步零效应必须成立。两个真实任务中至少一个多步条件 PUD ≥0.1，同时至少 2 个百分点的准确率变化或稳定算法名次翻转，且在等梯度调用次数下 95% CI 排除零。只有更新距离变化且没有决策后果时停止。

**投稿定位**　目标函数和本地更新路径的分离可给出理论可检验预测。有严格零效应对照，实证可明确揭示固定数据下的报告条件。

**重合风险**　FedNova、SCAFFOLD 等已充分研究异质性与客户端漂移，不能把漂移本身作为创新。需要报告机构级身份真实可见的条件和同样本调用下实用排序变化。若已有方法完全修复，则贡献聚焦划分敏感性评测。 已有预印本报告不同客户端数的相对表现会变，本题必须验证实际可控的嵌套重划分，更新偏差也需要关联到有实质幅度的决策影响。

**指标**　划分更新偏差（Partition Update Discrepancy）。PUD = ||Δ_split−Δ_unsplit||₂/(||Δ_reference||₂+ε)，Δ_reference 为同轮固定数据上一阶集中更新，度量单轮梯度轨迹偏移，无量纲，越小越稳定。截除参考范数过小的轮次并单列报告。 在完整参与、单步、相同归一化及线性聚合时用解析恒等式验证 PUD≈0。用已知二次曲率与梯度方差控制项核对增长趋势，并检验 PUD 能否预测公共测试集表现差和名次变化。

**算力**　2 + 7 + 3 H100 卡时（首轮、正式、预留）。使用二次函数 CPU 实验、小型 CNN 和浅层文本模型回放客户端，预试 2 卡时。正式 7 卡时覆盖 2 个真实任务的主要对照和种子，3 卡时预留等通信费用复核，约 20–35 CPU 小时用于模拟和分组。

### Figure 1 与参考图

- **a**　画同一机构四条记录分别由一个客户端和两个逻辑客户端处理，样本、权重和访问次数逐一对齐。

- **b**　画单步理论零偏差和多步操作的估计差异，给同数据集的误差区间。

- **c**　比较在稳定与重划条件下的算法排名及控制办法效果，严格按固定测试集报告。

- [Tackling the Objective Inconsistency Problem in Heterogeneous Federated Optimization · Figure 1](https://arxiv.org/pdf/2007.07481#page=2)。用参数空间箭头对照相同与不同本地步数时的全局偏移。用于 Fig. 1a，把干预换成数据记录相同的两种逻辑客户端拆分，固定每轮梯度调用。

- [SCAFFOLD: Stochastic Controlled Averaging for Federated Learning · Figure 1](https://arxiv.org/pdf/1910.06378#page=4)。使用两个客户端的局部轨迹对照 FedAvg 漂移和控制变量。用于 Fig. 1b–c 对照单步理论零差、多步拆分与机构参考梯度，并另画真实配对区间。

### 最接近的工作

- [FedScale: Benchmarking Model and System Performance of Federated Learning at Scale](https://proceedings.mlr.press/v162/lai22a)（2022）。提供真实分组、系统轨迹和统一评测。本题在固定记录、机构和成本的同一轨迹上干预逻辑客户端边界。

- [SCAFFOLD: Stochastic Controlled Averaging for Federated Learning](https://arxiv.org/abs/1910.06378)（2020）。指出非 IID 下的本地漂移并用控制变量缓解。本题验证固定样本组成时，重划客户端是否足以引发可观察排序变化。

- [Tackling the Objective Inconsistency Problem in Heterogeneous Federated Optimization](https://arxiv.org/abs/2007.07481)（2020）。分析客户端本地步数不同时聚合导致的目标偏差。本题使所有客户端本地步数相同，保持总梯度成本并改变边界。

- [Local Performance vs. Out-of-Distribution Generalization: An Empirical Analysis of Personalized Federated Learning in Heterogeneous Data Environments](https://arxiv.org/abs/2510.24503)（2025）。在 10 与 100 个客户端时观察到个性化方法表现不稳定。本题把同一原机构的嵌套边界作为干预，严格固定记录、梯度调用次数和测试集。

### 后续线索

- [Local Performance vs. Out-of-Distribution Generalization: An Empirical Analysis of Personalized Federated Learning in Heterogeneous Data Environments](https://arxiv.org/html/2510.24503#:~:text=VI%20Conclusion) · 作者局限 · §VI Conclusion。作者报告 APFL 在 10 个客户端中常有优势，但在 100 个时未保持，并表示需要在更复杂、更现实的数据环境中继续比较 FL／PFL。 冻结物理机构、记录和梯度计算量，成对重划同一机构的逻辑客户端，检验规模引起的排名变化是否能在边界独立变化时重现。

<a name="idea-representation-dependence-in-verification"></a>

## 12. 生成验证对有效解法分布的影响

Solution Distribution Distortion in Verified Generation

生成模型 · General · 78.5/100 · 首轮 4 / 总计 20 H100 卡时

两个算式用同一策略，只是交换加号两边的顺序。如果筛选器偏爱其中一种写法，发布的有效样本可能丢掉某些解题策略。

### 中英摘要

生成系统使用自动验证器筛选候选，在存在多种有效解法时，验收也会决定哪些解法能够留下。我们检验，在整体通过率相同的情况下，仅改变同一候选的等价表述，是否会改变筛后有效解法的组成。我们构建可精确判断正确性与解法类型的配对基准，利用冻结生成候选池将验收偏差与生成偏差分开。我们设计规范化和等价评分集成，并在匹配误放率、有效通过率和推理费用后比较解法分布。这项研究旨在解释如何评价以多样的正确解为目标的生成系统。

Generative systems use automatic verifiers to filter candidates, and acceptance can determine which valid solution strategies remain. We test whether equivalent changes in how fixed candidates are written alter the retained solution distribution at matched acceptance rates. We construct a paired benchmark with exact checks of validity and solution identity, and freeze candidate pools to separate verification bias from generation bias. We design acceptance rules based on canonicalization and averaging equivalent scores, and compare solution distributions at matched false acceptance, valid acceptance, and inference cost. The study aims to clarify how to evaluate generative systems intended to preserve diverse correct solutions.

### 验证与查新

**隐藏前提**　生成系统用自动验收过滤候选，通常用总体通过率衡量收益。不同有效解法可能以不同表述出现，近似验证器对表述的偏好即使不改变总体通过率，也可能改变有效解法所占比例。

**待验证现象**　冻结同一个生成候选池，匹配有效和无效候选的整体通过率后，近似验证器会改变有效解法的分布。对同一候选只改写表层表达，应能改变这种分布失真，从而将验证效应和生成器原有偏好区分开。

**机制与控制**　对冻结生成器的同一候选执行括号冗余、规定操作数置换与等价序列化，并用精确求值和规范化 AST 验证正确性与解法 ID 一致。向未参与训练的表达样式留出，把候选生成概率固定，再独立切换验证阈值。无语义保持的重写作为应该改变判断的阳性对照。 若第 c 个解法类在冻结候选池的频率为 p(c)，近似验证的通过率为 a(c)，筛后频率为 p(c)a(c)/E_p[a]。检验相同总体通过率下，类条件通过率的波动是否由等价呈现造成。

**统计设计**　用可枚举的小数列算式问题和公开 DeepMind Mathematics Dataset 的可解析算术子任务，混合在域正误候选和外域表述。样本层按题目簇而非改写字符串重复计数，预注册 3 个变换家族并报告分层配对 bootstrap 的 95% CI。验证器分两类，避免单个提示格式解释全部现象。

**小基准**　约 1,200 道题，每题 16–32 冻结候选，每个候选保留 2–4 个可证等价版本，按数值区间和变换组合留出。基线为精确求值、近似判别器、标准表述直接过滤及固定接受率随机过滤。

**对应修复**　先规范化可解析的变换，对其他已认证的等价改写做固定小数目的均值验收。与同评分调用成本的常规集成、阈值调节和只用规范版比，冻结有效样本比例后比较解法覆盖与误放。

**决策阈值**　两个验证器至少一个在两个独立题族中，匹配误放和有效通过率后相对均匀筛选噪声底高出 ≥5 个 TV 百分点，聚类 95% CI 下界 >2。等价集成若无法在同预算下降低 20% 相对失真，保留诊断并停止方法线。

**投稿定位**　生成系统的统计行为、推理时选择和评测。可对冻结候选实施精确反事实，并衡量在同接受率下群体分布发生的变化。

**重合风险**　2026 年 Beyond the Answer Key 已证实数学验证对非规范等价解敏感。等价翻转仅作为机制探针，贡献须建立于多解任务中实测的筛后分布偏移、匹配成本和通过率下的修复。结构化任务有完备验证器时，精确筛选是参考上限。

**指标**　有效解法筛选失真（Valid Solution Selection Distortion）。VSSD = 100 × (1/2)Σ_c |p_screen(c)−p_oracle(c)|。两分布均在冻结候选池的真正有效条目上计算，并按题均权；精确参照从有效候选均匀筛到与近似方法同样通过数。单位为总变差百分点，越小越好。题内配对等价验收翻转率作为机制量。 在固定候选池中植入相同整体接受率但不同类条件接受率的验证器，检查是否按解析选择公式重建失真。有限样本下报告均匀筛选的 TV 噪声底，并匹配误放率和有效候选通过率。

**算力**　4 + 12 + 4 H100 卡时（首轮、正式、预留）。从 1–3B 冻结模型离线生成候选一次，使用两个轻量验证器对同一候选重用批处理。H100 预试 4 卡时，正式约 7 卡时用于候选与验证、5 卡时用于匹配成本评测，预留 4 卡时测试另一生成器。

### Figure 1 与参考图

- **a**　显示同一个算式的两个等价写法，先标精确验证同为有效，再标近似验证节点的两次判断，未运行前仅画设计。

- **b**　按表述变换和冻结阈值呈现真实同题配对翻转率及 95% CI，附精确验证器的理论零值。

- **c**　横向比较精确等量筛选、原筛法和规范化筛法的真实有效解法组成，在同误放率、有效通过率和评分费用下标出分布失真。

- [Beyond the Answer Key: Robustness Evaluation of Large Language Models for Step-Level Mathematical Verification · Figure 1](https://arxiv.org/pdf/2608.28725#page=1)。按模型呈现规范与扰动解答在结果判定、轨迹验证和首错定位上的差异。用于 Fig. 1b 的同候选配对验证，只画等价翻转与区间，避免把已知敏感性写作新结果。

- [Are we really tilting? The mechanics of reward guidance in flow and diffusion models · Figure 12](https://arxiv.org/html/2606.02884#:~:text=Checkerboard%20guidance)。多个同坐标二维棋盘分布并列对照，直接呈现解析参照与实际引导的模式选择。用于 Fig. 1c，改为离散解法类同序占比，比较精确等量筛选、近似验收和修复。

### 最接近的工作

- [Beyond the Answer Key: Robustness Evaluation of Large Language Models for Step-Level Mathematical Verification](https://arxiv.org/abs/2608.28725)（2026）。已有受控数学习题表明验证器在非规范等价轨迹表现退化。本文限于冻结多解候选池的筛后组成，以及在相同通过率下如何保持真实有效解法覆盖。

- [Are we really tilting? The mechanics of reward guidance in flow and diffusion models](https://arxiv.org/abs/2606.02884)（2026）。研究粒子近似引入的分布倾斜，并区分模态内与模态间错误。本题固定候选和生成过程，干预等价表述以测试验收器本身。

- [Lookahead Sample Reward Guidance for Test-Time Scaling of Diffusion Models](https://proceedings.mlr.press/v306/kim26bo.html)（2026）。提高依赖奖励的生成推理效率并用 GenEval 测量效果。本题将接受率相同下的等价翻转和解法分布作为独立评测。

- [Calibrated Test-Time Guidance for Bayesian Inference](https://arxiv.org/abs/2602.22428)（2026）。确定后验正确性受采样权重近似影响。本题以确切的算式等价反事实识别近似验证器引起的选择效应。

### 后续线索

- [Beyond the Answer Key: Robustness Evaluation of Large Language Models for Step-Level Mathematical Verification](https://arxiv.org/html/2608.28725#:~:text=Limitations%20and%20Future%20Work) · 作者后续 · §IV-D Limitations and Future Work。作者明确建议将精确轨迹评测扩到有条件分支、多个解或证明的数学问题。 只选可枚举、可求值且存在多个解法类的任务，验证相同接受率下筛选是否改变有效解法组成。

<a name="idea-data-loading-exposure"></a>

## 13. 就绪优先数据加载中的学习率加权曝光偏差

Learning-Rate-Weighted Exposure in Readiness-First Data Loading

训练数据系统 · General · 78.5/100 · 首轮 2 / 总计 10 H100 卡时

加速训练的数据加载器先送小图片、大图片随后补齐。即使一轮结束后每张图都看过，需要较久预处理的图也可能总碰上更小的更新幅度。

### 中英摘要

训练系统常把准备好的数据尽快送给加速器，以减少等待。即使一轮内消费的样本完全相同，较难加载的数据也可能反复被推迟到学习率更低的训练阶段。我们检验这种排序是否改变不同样本组获得的更新权重，并用实测数据延迟的成对回放区分延迟相关性与学习率的作用。为平衡代表性和速度，我们构建可重放的数据加载基准，并设计限制批次被推迟幅度的调度规则。这项研究将澄清训练数据管线的效率提升在何种条件下会改变模型实际接收的训练信号。

Training systems send ready batches to accelerators promptly to reduce idle time. Even if an epoch consumes exactly the same examples, slower examples may repeatedly reach the model during stages with smaller updates. We test whether this reordering changes the update weight given to different groups and use paired replay of measured preprocessing delays to isolate the role of learning-rate schedules. To balance representation and speed, we construct a replayable loading benchmark and design a policy that limits how far ready batches can overtake others. The study aims to clarify when a faster input pipeline changes the learning signal delivered to the model.

### 验证与查新

**隐藏前提**　完整 epoch 中样本计数相同，常被用来证明加载策略没有影响训练分布。若预处理快慢与样本属性相关，同一批数据的消化顺序会改变它们遇到的学习率、参数状态和早停之前的有效曝光。

**待验证现象**　相同已消费样本序列集合与训练步数下，就绪优先产生随学习率阶段变化的组别曝光差。若延迟标签被打乱、或学习率近似恒定，学习率加权分量应明显收缩。最终泛化影响须经验检验。

**机制与控制**　先记录真实图像解码和增强时间，再用同一延迟向量重放，分别保留、打乱以及反转与分组的关联。固定每个样本的增强结果、初始权重、目标更新数和完整 epoch；分开报告固定进度与固定墙钟。用同一原样本顺序配恒定学习率，隔离日程表交互。

**统计设计**　用 iNaturalist 子集和 COCO 小图像分类/多标签子集，记录真实解码耗时并按分辨率与类别分开汇报。跨 6 个配对训练种子和固定数据分片重复，按源图像事件和训练种子分层聚类，报告暴露差、组别泛化和吞吐/利用率的配对 95% CI。

**小基准**　两组各约 1 万张训练图片、约 2 千张测试图片，附样本标签、预处理延迟、原读入序号、就绪序号与更新步。不发布原始图像副本。比较 PyTorch FIFO、就绪优先、重放打乱、同步窗口和受限乱序。

**对应修复**　只允许就绪样本在有界视窗中越位，超出界限时安排延迟样本到更早队列，按来源或预处理耗时分桶，无需真实类别。与增加预取、等预算加 CPU worker 和固定 FIFO 比较，并在吞吐与曝光差平面报告 Pareto 曲线。

**决策阈值**　先用真实延迟重放，若两个数据集中均未见至少 1 个百分点的预注册分组曝光差，且固定墙钟的训练前缀也无明显偏差，停止。主实验要求受限乱序消除至少一半曝光差并保留至少一半相对 FIFO 的吞吐增益，同时检验关联泛化效应。

**投稿定位**　把机器学习系统中的预处理调度与统计学习的更新权重联系起来，可用独立干预和固定计算预算检验。

**重合风险**　PyTorch 已公开提醒乱序可能引起分布偏移，MinatoLoader 也在两项任务评估了慢样本比例与训练迭代的关系。本题成立须证明学习率阶段和真实分组的交互足够大，并与已有慢样本比例统计区分。若效应只出现在注入长睡眠的场景，缺乏实际意义。

**指标**　更新权重曝光差（Update-Weighted Exposure Gap）。以 W_g=∑_t η_t n_(g,t)/n_t ÷ ∑_t η_t 表示组 g 学习率加权的批内比例。计算同训练进度下就绪优先的 W_g 减 FIFO 的 W_g，单位百分点，绝对值越小越接近参照方案。 固定学习率且大小相等的完整批次全被消费时，指标应等于零。用人工可控的延迟配对检验方向，同时记录逐层梯度贡献，说明它是更新权重曝光的可解释代理，最终泛化仍由独立测试判断。

**算力**　2 + 6 + 2 H100 卡时（首轮、正式、预留）。真实解码和加载顺序生成约 25 CPU 核时。主阶段用预训练 ResNet-18 与 ViT-Tiny 微调 48 个短训练分支，每条上限约 7.5 分钟，合计 6 H100 卡时。使用单卡并固定 CPU 亲和性，保留 2 卡时复核端到端吞吐。

### Figure 1 与参考图

- **a**　并行 worker 同时处理两类样本，展示同一组图片被 FIFO 与就绪优先放到不同更新时刻。

- **b**　将实际日程表叠到两条前缀曝光曲线上，右半部分用打乱延迟关联的对照消除混淆。使用实测曲线或明确标作机制示意。

- **c**　展示有界乱序的吞吐与曝光差曲线，并给出独立训练种子的效应区间。

- [MinatoLoader: Accelerating Machine Learning Training Through Efficient Data Preprocessing · Figure 1(a)](https://arxiv.org/pdf/2509.10712v2#page=1)。原图按 CPU/GPU 流程定位慢样本造成的等待。借给 Figure 1(a)，改为同一批任务的 FIFO 和就绪优先双轨，保留真实批 ID 及原定顺序。

- [MinatoLoader: Accelerating Machine Learning Training Through Efficient Data Preprocessing · Figure 11(c) · PDF 版](https://arxiv.org/pdf/2509.10712v2#page=12)。原图按训练迭代展示慢样本在输入中的占比。借给 Figure 1(b)，将纵轴换成同进度下的累计学习率加权占比差，再叠加实际学习率；比较打乱延迟和恒定学习率对照。

### 最接近的工作

- [MinatoLoader: Accelerating Machine Learning Training Through Efficient Data Preprocessing](https://arxiv.org/abs/2509.10712)（2026）。优先组装预处理较快的样本，提高 GPU 利用率并测慢样本比例随迭代的变化。这里固定完整样本计数，估计真实来源分组与随阶段变化的学习率加权曝光。

- [Pecan: Cost-Efficient ML Data Preprocessing with Automatic Transformation Ordering and Hybrid Placement](https://www.usenix.org/system/files/atc24-graur.pdf)（2024）。主要通过变换重排与混合放置降低计算成本。这里隔离的是训练样本进入参数更新的顺序。

- [torch.utils.data](https://docs.pytorch.org/docs/stable/data.html)（2026）。官方实现允许取消 FIFO，并明确警告不平衡数据下可能发生偏斜。该提示给出工程动机，研究问题是完整消费后的更新权重、因果机制及补偿成本。

### 后续线索

- [MinatoLoader: Accelerating Machine Learning Training Through Efficient Data Preprocessing](https://arxiv.org/html/2509.10712v2) · 研究推演 · §5.6 Sensitivity Analysis / Batch composition analysis。作者在两项任务和批大小 4 的条件下比较慢样本在批次中的比例及其随迭代的变化。报告的代表性以预处理速度为分组，未估计学习率加权的类别或来源曝光。 在同样完整样本数下，把速度与自然分组关联，并交叉改变真实延迟和学习率日程。若 MinatoLoader 原实现也没有出现该偏差，它可当重要阴性基线。

<a name="idea-temporal-edge-invalidation"></a>

## 14. 时序图学习中的关系失效

Explicit Edge Invalidation in Temporal Graph Learning

时序图学习 · Datasets, Evaluations and Benchmarks · 77.5/100 · 首轮 2 / 总计 12 H100 卡时

百科页面刚移除了一个链接，模型过去看过这条边很多次。只记住历史出现记录的模型，可能继续把已删除链接排在推荐首位。

### 中英摘要

时序图模型依据历史互动预测关系，但编辑、取消或撤回能够改变一条已经存在的关系。我们检验，在历史活跃程度相近时，主流模型是否能随显式失效及时改变对关系延续的估计。我们构建匹配保留与失效边的区间基准，利用后续实际状态衡量模型对失效事件的响应。我们设计可由撤销关闭边通道的记忆更新，并以再次激活的关系检查它是否仍能保留有用的历史。这项研究将为同时包含点事件和持续关系的动态图建立更贴近任务的评测协议。

Temporal graph models use interaction histories to forecast relationships, yet an edit, cancellation, or revocation can change the status of an existing link. We test whether models revise their survival estimates after explicit invalidation when earlier activity is matched. We construct an interval benchmark pairing retained and invalidated links and measure the forecast response against subsequent observed states. We design a memory update that closes an invalidated edge channel and use reactivated links to check whether useful history remains available. The study aims to support evaluation on dynamic graphs that contain both instantaneous events and persistent relations.

### 验证与查新

**隐藏前提**　事件流预测常用历史出现或最近交互作为未来关系的线索。持久关系还会收到显式的撤销事件，只按同样的时间戳推进模型可能持续高估这类边。

**待验证现象**　在预测下一时点的关系状态时，维持有效与已经显式失效的历史边，在近期出现次数相同的条件下需要不同预测。无法表征撤销的模型将低估二者的生存概率差，放弃撤销信息会使该缺口增大。

**机制与控制**　在生成的区间图中构造同源节点、同上次激活时刻和相同历史长度的匹配边，以独立规则产生撤销与后续重激活。对真实图做事件符号条件随机置换，保留时间和事件计数。分别检验撤销符号作用和重复出现之后自然过期造成的共变。

**统计设计**　先在公开 WikiLinkGraphs 快照核实可观测的边区间，显式失效定义为一次已知快照中的边消失，并以连续有效快照排除删除后重定向、页面终止和抽取缺页。用语言版本留出和时间前推测试，源页面与日期块双重聚类 bootstrap；给出合成干预和真实匹配对各自的 95% CI。 观测时点按快照发布或原日志明确记录的事件时点，禁止把事后发现的删除回填到更早预测切点。

**小基准**　从 2–3 种语言版本各抽样约 3,000 源页面，取曾出现边中的失效与保留匹配对。加可生成真值的区间图以及含再次激活的子集。基线包括最后状态、年龄匹配生存模型、EdgeBank、TGN，固定相同观测窗口和候选集合。

**对应修复**　为记忆增加显式的有效位，以撤销事件关闭已存在的边通道，并保留离线的静态节点表征给再次激活评分。用最后状态、同参数时钟衰减和将撤销编码为普通交互的模型区分改进来源。

**决策阈值**　真实数据先审计 100 对边，标签质量低于 95% 就缩到可追踪修订。至少两个语言版本有 ≥1,000 匹配对，且至少一个时序 GNN 的 IRG 相比可见事件符号的最后状态基线高 ≥5 个百分点，合并 95% CI 下界 >0。若最后状态达到新方法全部收益，按评测贡献处理。

**投稿定位**　切入时序图的基本建模单位。评测协议明确事件和状态的关系，提供可迁移到关系有效期数据的切片和模型对照。

**重合风险**　WikiLinkGraphs 的年度快照不能给删除精确时刻。时间语义限定到快照可见后，并将自然缺页和重定向排除。已有负采样工作利用历史边作困难负例，本题要独立检验有撤销信息的关系生存。 2026 年重新整理的 Dutch Wiki interval 数据只保留最终删除的边，不能作为生存评测母体。精确计时另用未经此预筛的原事件流，或仅将该子集用于删边时刻核验。

**指标**　失效响应缺口（Invalidation Response Gap）。IRG = 100 × |E[p_active−p_removed] − E[y_active−y_removed]|，同一匹配对在同一预测间隔的有效概率差与观测频率差作比较。单位为百分点，越小越好。同步报告带符号偏差和匹配对内排序。 随机删边和周期重连两种已知生成流程分别检查根本无需衰减与必须快速衰减两种情形。对真实快照按预测间隔报告 IRG，并以只用最后状态和相同 AUC 的校准器排查指标只在重述总体校准。

**算力**　2 + 7 + 3 H100 卡时（首轮、正式、预留）。每种语言截取页面子图并用稀疏时间边表，主要开销是公开快照 CPU 索引和清洗，预计 25–45 CPU 小时。H100 预试 2 卡时，正式 7 卡时覆盖两类轻量时序模型和配对消融，保留 3 卡时补重激活切片。

### Figure 1 与参考图

- **a**　以公开快照中实际增删过的链接画一条关系时间轴，同时画一条最近活跃程度相当的保留边。

- **b**　画不同预测间隔下保留边与失效边的概率差，再叠实测生存差与 95% CI。

- **c**　画显式有效位的更新和再次激活分支，标出该分支对失效缺口与重激活误报的影响。

- [Towards Better Evaluation for Dynamic Link Prediction · Figure 2](https://arxiv.org/pdf/2207.10128#page=5)。用时间轴上的双色计数区分历史重复边和新边。用于 Fig. 1a，收敛为两条真实 wiki 关系轨迹，以实线有效区间和失效符号标示保留与移除，避免密集多图。

- [Towards Better Evaluation for Dynamic Link Prediction · Figure 1](https://arxiv.org/pdf/2207.10128#page=2)。同一任务在不同负采样方案下的算法名次变化。用于 Fig. 1c，把采样设置改成是否看得到显式撤销，将排序变化附在 IRG 差异与真实重激活误报旁。

### 最接近的工作

- [Temporal Graph Benchmark for Machine Learning on Temporal Graphs](https://arxiv.org/abs/2307.01026)（2023）。系统化评测多种时序事件和节点任务。本题用显式关系状态对比，固定候选后考察退出有效状态的响应。

- [WikiLinkGraphs: A Complete, Longitudinal and Multi-Language Dataset of the Wikipedia Link Networks](https://arxiv.org/abs/1902.04298)（2019）。提供九种语言的年度链接快照和重定向处理。本题把纵向状态构造成配对失效测试，并估计模型的条件响应。

- [Towards Better Evaluation for Dynamic Link Prediction](https://arxiv.org/abs/2207.10128)（2022）。提出用历史边构造困难负样本并用 EdgeBank 揭示复现记忆。本题关注模型接收撤销信号之后对关系生存的更新。

- [VITA: Versatile Time Representation Learning for Temporal Hyper-Relational Knowledge Graphs](https://arxiv.org/abs/2505.11803)（2025）。把起止、期限和恒久性编码给事实补全模型。本题将撤销视为到预测时点才收到的事件，保留未知的后续关系生存结果。

- [Temporal Leakage Distorts the TGB Node Affinity Leaderboard: A Point-in-Time Audit](https://arxiv.org/abs/2611.30289)（2026）。发现输入使用测试查询时尚未完全确定的节点亲和标签，修正后榜单变化。本题依此审计撤销事件何时真正可用，主要问题是撤销已可见之后的关系生存差。

### 后续线索

- [Towards Better Evaluation for Dynamic Link Prediction](https://arxiv.org/pdf/2207.10128#page=19) · 作者后续 · Appendix D Limitations，第 19 页。作者点出单一过去／未来切点的局限，建议采用多切点等更强调时间的设置，甚至预测边的确切发生时间。 在留出的多个时间切点先读失效事件，再计算不同未来间隔的关系生存，避免把所有历史负边混作一类。

- [Temporal Graph Benchmark for Machine Learning on Temporal Graphs](https://arxiv.org/pdf/2307.01026#page=10) · 作者局限 · §6 Conclusion，Limitations 段。作者说明 TGB 主要覆盖 streaming 设置，并提醒特定应用可能需要不同的测试更新制度。 单列已知的失效事件与仍可更新的模型状态，为离散快照和显式撤销流定义不同评测口径。

<a name="idea-civil-time-forecasting"></a>

## 15. 时钟切换下的时间序列预测

Time Series Forecasting Across Civil-Time Transitions

时间序列 · Datasets, Evaluations and Benchmarks · 77.2/100 · 首轮 2 / 总计 10 H100 卡时

时钟拨回后，某个地区会经过两个当地 01:00。电力调度仍需要对每个实际小时给出独立负荷预测。

### 中英摘要

小时预测用于电力等服务的调度，它需要同时对应连续流逝的时间和当地人的工作作息。时钟切换暂时改变二者的对应关系，我们检验模型是否因此在同一组实际小时上产生额外的相位误差。我们构建真实切换与普通周末的配对基准，并通过春秋相反方向的切换和无切换区域检验机制。我们设计以物理小时推进、以当地时刻校正的预测方法，检验能否降低超额误差。这项研究旨在确定通用时序评测如何覆盖包含民用日历的运行场景。

Hourly forecasts support services such as electricity scheduling, where elapsed time and local human activity both matter. Clock transitions temporarily change the relation between these two time axes, and we test whether models consequently incur excess phase error on the same physical hours. We construct a paired benchmark with real transitions and ordinary weekends, using opposite spring and fall shifts and regions without transitions to test the mechanism. We design an elapsed-time forecaster with a civil-time correction and evaluate whether it reduces the excess error. The study aims to determine how general forecasting evaluation should account for operational calendars.

### 验证与查新

**隐藏前提**　规则采样模型可以用固定 24 步或 168 步找前一周期的相同位置，但营业、交通或用电节律按当地时刻变化，夏令时迁移时物理步数与民用时刻暂时脱钩。

**待验证现象**　基于固定步数的模型在时钟切换窗口额外产生定向相位误差。春秋切换的偏移方向应相反，并集中在有强民用节律的序列。日历感知局部校正应能在保持相同真实目标小时的条件下缓解误差。

**机制与控制**　全部实际目标由 UTC 唯一定址，用时区规则生成目标时刻、UTC 偏移和重叠小时序号。对同起点交叉对比固定滞后与当地时刻滞后，以及同特征数的伪时钟切换。另比较临近普通周末和无时钟切换区域，同方向天气和节假日作为对照变量。

**统计设计**　用美国 EIA-930 小时负荷数据抽取纽约、PJM、新英格兰等具备明确时区的调度区，并预留无切换地域作安慰剂。按切换事件、年份和区域生成配对误差，用整个切换日期块一起重采各区域，另做年份与调度区双聚类敏感性分析，避免把同一天的多个区域视作独立。检查数据库报告时钟、天气匹配与 Chronos 预训练截点的不确定性。

**小基准**　约 40–70 个真实区域×切换事件单元，各包含一段 72 小时窗口和两个邻近普通周末。按年份和区域拆分，对相同物理小时运行季节朴素、规则窗口深度模型、Chronos-2 与当地时刻残差模型。可保留一个相同样本规格的新数据发布后验证集。

**对应修复**　保留以真实小时推进的预测主干，从使用当地星期和时刻的历史邻居构造残差校正，分别为重复的两个小时保留偏移信息。和只添加日历特征、只用季节基线及固定 UTC 滞后使用同一验证费用对照。

**决策阈值**　预试确认至少 30 个区域×切换观测单元、10 个独立日期块及 5 个年份。若两模型的合并 CTEE 下界无法超过参考负荷 0.5 个百分点，或春秋相位偏移方向无法在两个区域复现，停止以时钟为机制的稿件。

**投稿定位**　关注通用时间序列模型中采样坐标和任务坐标的不一致，数据来自电网，主要贡献可迁移至共享民用作息的预测任务。

**重合风险**　已有研究指出季节基线选择会改变 Chronos 在电力负荷预测上的收益。若该研究完整覆盖重复小时和物理／民用坐标干预，新颖性下降。首版应验证生产地理分组和天气是否足以解释效果，应用边界限定为有人类节律的小时数据。

**二次查新**　西班牙电力研究已做夏令时有无的负荷情景对照，2025 年的智能电表评测也明确对齐了时钟。新贡献必须是冻结预测器、在完全相同的 UTC 目标上正交干预时间索引和日历表示，并在不同地区验证春秋符号反转。若完整审计只发现重复小时去重或数据对齐错误，降为工程勘误。

**指标**　时钟切换超额误差（Clock-Transition Excess Error）。CTEE = 100 × [MAE_switch − mean(MAE_matched)] / L_ref，L_ref 为该区域对照周末的平均真实负荷。各模型在同事件上配对后报告 CTEE，单位为参考负荷百分点，越低越好。另报告方向随切换翻转的相位偏差。 用一个已知按当地作息产生的合成负荷时钟和一个纯 UTC 过程验证灵敏性与特异性。以同一数据处理管线在无时钟切换区域置入伪事件，检验季节性和偶发高峰是否错误触发。

**算力**　2 + 5 + 3 H100 卡时（首轮、正式、预留）。仅在切换窗口和匹配周末做小批 Chronos-2 推理，浅层残差模型主要用 CPU。H100 预试 2 卡时、正式最多 5 卡时用于两主干和诊断，另留 3 卡时跑留出年份和模型检验。

### Figure 1 与参考图

- **a**　画同一个预测窗口的 UTC 与当地时间轴，明确两次 01:00 各对应哪个真实小时和固定滞后指向。

- **b**　用真实数据绘制模型在春秋事件与普通周末的相位误差，统一目标小时并给配对区间。

- **c**　比较校正前后的超额误差与无切换安慰剂，说明收益集中于何种序列。

- [Chronos-2: From Univariate to Universal Forecasting · Figure 1](https://arxiv.org/pdf/2510.15821#page=2)。并排区分目标序列、已知协变量、时间索引和未来掩码。用于 Fig. 1a 仅取输入部分，画同一目标的 UTC 索引、当地时刻与两个 01:00 对应关系。

- [How Seasonal Reference Choice Changes the Apparent Gains of Chronos Models in Electricity Load Forecasting · Figure 1](https://arxiv.org/pdf/2611.29653#page=5)。以同模型、同预测期展示相对两种季节参考的中位误差增益。用于 Fig. 1c，比较相同目标小时下 UTC 滞后与当地日历校正的超额误差，追加事件聚类区间。

### 最接近的工作

- [GIFT-Eval: A Benchmark For General Time Series Forecasting Model Evaluation](https://arxiv.org/abs/2410.10393)（2024）。统一多数据集与粒度的预测评测。本题在相同真实小时上成对操作时间表示，评测局部的时钟切换影响。

- [Chronos-2: From Univariate to Universal Forecasting](https://arxiv.org/abs/2510.15821)（2025）。支持将已知未来协变量提供给统一预测模型。本题把当地时刻视为不同于采样索引的已知协变量，检验它是否解释方向反转的相位误差。

- [How Seasonal Reference Choice Changes the Apparent Gains of Chronos Models in Electricity Load Forecasting](https://arxiv.org/abs/2611.29653)（2026）。比较不同日和周季节参考对 Chronos 收益估计的影响。本题专门隔离真实夏令时事件、重复小时和物理时间坐标，在同目标上配对。

- [The Effect of Daylight Saving Time on Spanish Electrical Consumption](https://itise.ugr.es/Springer2019/paper_217.pdf#page=7)（2020）。用电网运营商的预测软件比较有无夏令时的用电情景，已经展示实际负荷的时点迁移。拟议实验冻结物理目标时点，估计模型时钟表示带来的额外相位误差。

- [A cross-dimensional analysis of data-driven short-term load forecasting methods with large-scale smart meter data](https://doi.org/10.1016/j.enbuild.2025.115909)（2025）。对大规模智能电表负荷比较多种预测器，预处理已对齐夏令时。以此时钟对齐流程作为最低基线。

- [Leakage-aware benchmarking of temporal data preparation for hourly energy forecasting](https://doi.org/10.1016/j.rineng.2026.110791)（2026）。已有统一滚动切分下的日历预处理和配对检验。新实验聚焦重复小时、同实际目标与假切换安慰剂，保留时点可用性规则。

### 后续线索

- [How Seasonal Reference Choice Changes the Apparent Gains of Chronos Models in Electricity Load Forecasting](https://arxiv.org/html/2611.29653#S5) · 作者后续 · §5 Discussion and Threats to Validity 末段。作者明说更强的验证应提前固定新的测试负荷时期、加入不同家族的基础模型，并预先确定基线、预测起点和统计设定。 预注册按区域／年份划分的切换窗口、匹配周末和安慰剂，加入非 Chronos 家族，测试误差是否在春秋反向。

<a name="idea-stale-test-time-updates"></a>

## 16. 异步测试时自适应的过期梯度代价

Stale Gradients in Asynchronous Test-Time Adaptation

测试时自适应 · General · 77.0/100 · 首轮 2 / 总计 10 H100 卡时

摄像头从白天进入夜间后，短任务先提交了夜间校正。一项更早启动的慢任务随后用旧模型计算的梯度更新同一模型，可能撤回刚学到的校正。

### 中英摘要

视觉服务可以在后台用未标记输入更新模型，同时继续回答新请求。一项更新可能排队期间遇到环境切换，于是它依据的模型与提交时的模型已经不同。我们检验这种参数过期能否解释相同更新时限下的输出退化，并从同一提交状态出发，对相同数据重算梯度来分离参数和数据过期。为量化代价，我们构建带版本与时刻记录的小型切换流，并设计只为高风险更新花费重算预算的策略。该研究旨在明确面向实时服务的自适应如何兼顾响应速度和更新可靠性。

Vision services can adapt to unlabeled inputs in the background while continuing to answer new requests. A domain change during an update can leave the parameters it read different from the parameters that receive it. We test whether this parameter staleness explains prediction degradation at fixed commit times, using the same adaptation data to separate stale gradients from stale observations. We construct a compact benchmark of domain switches with versioned update traces and design a policy that spends recomputation only on high-risk commits. The study aims to clarify how real-time adaptation can maintain both responsiveness and reliable updates.

### 验证与查新

**隐藏前提**　线上自适应用联合服务或后台更新维持低延迟。用完成时间、批内容和已提交更新数衡量成本，默认同一数据计算出的更新可以直接应用到任意较新的模型，忽略了梯度所依赖的参数版本。

**待验证现象**　锁定更新数据、优化设置、提交顺序和可见时间后，仅把梯度计算的参数版本换成旧快照，也会在环境切换后增加独立查询上的损失。参数过期受到模型变化的方向影响，因此同样的版本距离不必造成同样的损失。

**机制与控制**　从同一个当前快照分叉，对完全相同的无标签适应批分别在旧版本和当前版本算梯度，再在相同虚拟提交时刻应用到当前模型。将旧域/新域更新数据与旧/当前参数交叉，分离数据年龄与参数年龄。冻结编码器和归一化缓冲，只更新轻量头部或适配器。用不换域及已保存相同参数的伪旧版本作阴性对照。 决定参数年龄的是读写之间有多少次其他更新实际提交，与队列等待毫秒数分开记录。

**统计设计**　按天气或场景切换构建原始图像或视频段，以源图或完整独立片段分层，不把连续帧当独立样本。先按预先设定的数据流在模拟提交轨迹上测单次操作的配对损失，再用单卡小模型和两条后台队列在真实计时下估计策略收益。主区间按独立流重抽样，报告配对 95% CI，分类标签只用于离线评价。

**小基准**　36 条 200 至 400 样本的小流，包含 ImageNet-C 的切换对照与公开 SHIFT 的场景序列。分类用紧凑 ResNet 头，SHIFT 使用固定低分辨率分割骨干和轻量头。按破坏或条件家族及完整场景拆开发/测试。基线覆盖串行新鲜梯度、异步直接提交、延迟缩放、DC-ASGD、同预算跳过和减少后台并发。

**对应修复**　提交时用实际参数漂移而非排队时间决定是否修正。根据小型无标签探针近似版本漂移导致的梯度变化，按预算衰减或重算高风险更新。对比版本差衰减、标准延迟补偿与统一拒绝旧更新，确保在相同前台时限和后台算力约束下比较。

**决策阈值**　先跑 12 条流。在至少一类真实切换中，切换后 32 个独立查询的旧版本超额 NLL 点估计至少 0.03 nats，且流级配对 95% CI 下界高于零，再开主实验。若效果只来自过时数据、同算力的年龄衰减便足够，或策略使前台 p95 推理时间增加超过 5%，则收回方法主张。

**投稿定位**　切入异步优化与非平稳环境下的在线泛化。固定提交时点的干预将更新版本过期与时间成本的已有评估解耦。

**重合风险**　异步 SGD 的过期梯度及补偿已有成熟理论，近期 TTA 已研究时延排名和已提交历史。价值取决于分离读取快照、数据年龄与版本提交，再证明实际域切换下的影响比已有延迟缩放或补偿难以解释。

**指标**　过期提交代价（Stale Commit Penalty）。对每个共享提交锚点 t，计算随后 K 个未参加此轮无标签适应的查询在使用旧梯度与当前梯度后真实标签的平均 NLL 差，再以独立流平均。单位 nats/样本或像素，正值越高代表过期代价越大。两种任务分开。 同一快照和提交延迟下的伪旧版本应为零。用同样快照不同更新数据估计数据老化的独立代价。补报梯度夹角、真实帧率、准确率与 p95 推理延迟，验证干预是否只单纯减少更新次数。

**算力**　2 + 6 + 2 H100 卡时（首轮、正式、预留）。冻结编码器，缓存诊断中可复用的中间特征并使用小型分类/分割头。主阶段预算按两模型共 48 条配置与流组合，每条上限约 7.5 分钟计算。CPU 重放、分片与 bootstrap 约 16 核时，预留 2 卡时运行无特征缓存的实机时延校验。

### Figure 1 与参考图

- **a**　画白天到夜间换域，顶部是前台查询，底部是后台读模型、算梯度和提交的三个时点。明确背景梯度依据哪个版本。

- **b**　从相同提交前快照分叉，同一适应数据在旧版本或当前版本上求梯度，再在同一时点写入。用下一组真实查询的两次损失差隔离参数版本。

- **c**　画提交代价随版本漂移的斜率和预注册置信区间，再给固定延迟约束下的质量变化。只填正式实测。

- [Tempora: Characterising the Time-Contingent Utility of Online Test-Time Adaptation · Figure 2](https://theyoungkwon.github.io/papers/articles/sreeram_tempora_icml26.pdf#page=3)。原图用统一时间轴画输入、预测和计算开销。借给 Figure 1(a)，加后台梯度读取和提交两种事件、当前版本与读版本标号，横轴用相对域切换的真实毫秒。

- [RW-TTT: Batched Serving for Request-Owned Test-Time Training State · Figure 1](https://arxiv.org/pdf/2605.28053#page=4)。原图分开读版本、候选写入与提交。借给 Figure 1(b)，换成共享状态的旧读与当前读两分支，突出相同提交点及同一批独立查询。

### 最接近的工作

- [Tempora: Characterising the Time-Contingent Utility of Online Test-Time Adaptation](https://proceedings.mlr.press/v306/sreeram26a.html)（2026）。在时间约束下评估 TTA 的预测效用并揭示方法排序不稳。研究草案固定提交时间，检验后台梯度选择不同读版本时的因果效应。

- [Beyond Update Counts: A Control Map for Evaluating Test-Time Model Updates](https://arxiv.org/abs/2610.36109)（2026）。记录答复前的提交历史，并证明相同更新次数会掩盖差异。这里固定提交顺序、时间和数据标识，新增梯度开始计算时的参数版本这一处理变量。

- [RW-TTT: Batched Serving for Request-Owned Test-Time Training State](https://arxiv.org/abs/2605.28053)（2026）。为请求私有可变状态定义 READ/WRITE 和版本保护。这里是多次更新共用一个适应模型，研究异步累积中的读版本过期效应。

- [Asynchronous Stochastic Gradient Descent with Delay Compensation](https://proceedings.mlr.press/v70/zheng17b.html)（2017）。建立针对迟到梯度的经典补偿并验证训练加速。这里的科学问题是非平稳测试流中，固定提交轨迹后版本漂移的独立代价及实时补偿成本。

### 后续线索

- [Tempora: Characterising the Time-Contingent Utility of Online Test-Time Adaptation](https://theyoungkwon.github.io/papers/articles/sreeram_tempora_icml26.pdf#page=9) · 作者后续 · §5 Discussion / Future Work。作者提出把时间效用评估与更真实的持续非平稳流相结合，以模拟复杂部署。论文主实验采用分段独立同分布评估。 将复杂部署缩到一次可标记的场景切换和少量并发后台更新。锁定可用数据和提交时点，实验只设置参数读版本的新旧。

<a name="idea-feature-comissingness-shift"></a>

## 17. 固定边缘缺失率下的共同缺失漂移

Co-Missingness Shift at Fixed Marginal Missing Rates

缺失数据学习 · Datasets, Evaluations and Benchmarks · 76.5/100 · 首轮 0 / 总计 4 H100 卡时

每只传感器仍有 10% 时间失效，但互为补充的两只现在常一起掉线。按列的可用率仪表盘显示正常，模型有效信息已经减少。

### 中英摘要

许多学习系统用单个传感器的缺失率监控数据质量。即使这些比例不变，多个关键通道如果开始一起缺失，模型也可能失去做出判断所需的互补信息。我们检验共同缺失是否在单列缺失和单行缺失数都固定时降低可靠性，并通过对真实传感记录施加匹配遮蔽识别这种影响。我们构建可重放的小基准，并设计针对共同缺失的训练遮蔽与监控方法。跨受试者和实验批次的评估将检验模型能否抵抗这种普通可用率监控无法区分的变化。

Learning systems often monitor data quality using the missing rate of individual sensors. Even at unchanged rates, the failure of several complementary channels together can remove information needed to make a decision. We test whether co-missingness degrades reliability when feature missing rates and per-record missing counts are held fixed, using matched masks on measured signals. We construct a compact replayable benchmark and design training perturbations and monitoring for joint outages. Held-out subjects and experimental batches assess whether the treatment protects predictions under this change.

### 验证与查新

**隐藏前提**　常用缺失监控检查单列缺失比例或每行缺失总数，难以判断最关键的互补传感器是否同时消失。

**待验证现象**　控制每列缺失率、每行缺失数、标签比例和真实读数，用同批行的掩码交换改变共同缺失结构，会降低同一个模型的表现，而且降幅随关键传感器对的共同缺失而变。

**机制与控制**　用保行和列度数的 2×2 掩码交换，在条件分层内提高预注册互补传感器共同缺失，复用原始实测行。用训练阶段定义的低价值传感器对作为负对照。再将关闭一对通道和分别关闭通道作成可解析的二值示例。

**统计设计**　在公开 UCI Human Activity Recognition 的加速度/陀螺仪和 UCI Gas Sensor Array Drift 的传感器特征上做成对遮蔽。分离受试者或实验批次，测试掩码形状独立于学习，按受试者与批次块报告配对置信区间。核查真实设备遥测可用时再做自然退化复测；公开实验初始主张是对原始信号的受控遮蔽。

**小基准**　两个真实传感器任务，约 10,000 个可重放的行/窗口，8 种掩码模式和一个解析例。配套行列度固定算法、训练测试拆分、树模型、显式缺失指示、随机遮蔽训练、缺失规避学习、StableMiss 和随机/全掩码遥测对比。

**对应修复**　将固定缺失预算分给训练期筛出的少数关键通道对，用这些对的双缺失计数触发抽查；已有的新掩码生成则启用结构化训练。以 StableMiss、缺失率监控、全掩码监控、随机配对遥测与普通数据增强作对照，同时衡量每 100 个记录上传的计数成本。

**决策阈值**　两数据源独立组上的同率共同缺失损失至少 3 个百分点，聚类配对 95% 下界大于 0，低价值安慰剂控制在 1 个百分点以内。修复需收回至少三分之一，并维持正常掩码表现下降小于 1 个百分点。 若稀疏成对遥测在 5% 误报率下未比同开销随机配对多发现至少 15 个百分点的高风险漂移，或 StableMiss 已收回等量损失，则放弃单独成稿。

**投稿定位**　主贡献是缺失模式漂移的配对可辨识检验、预警所需的最小遥测与真实信号评估，归到 Datasets, Evaluations and Benchmarks。

**重合风险**　紧邻的 StableMiss 附录 H 已按匹配名义缺失档比较 MCAR 与 MAR，并给出预测修正。只有逐行与逐列缺失数在配对样本中都精确固定、同时证实稀疏成对遥测可在同误报率下发现高风险漂移，才保留贡献；若无差异则停止独立成稿。

**指标**　同率共同缺失损失（Fixed-Marginal Co-Missingness Loss）。100×平均{1[关键通道成组遮蔽时判断错]−1[度数匹配的分散遮蔽时判断错]}，在相同原始行和预先设定的互补对比较；单位百分点，越低越稳健。 独立噪声对、无缺失和解析例用于校准，训练期遮蔽增益需在不同测试批复现。用相同总弃判率下的可运行风险检查是否只是把错误换成拒判。

**算力**　0 + 3 + 1 H100 卡时（首轮、正式、预留）。主要任务可用 CPU 树模型和固定协方差模拟，预计约 15–45 CPU 核时。GPU 仅给一维小网络的复现和三种子验证，使用公开预提取特征可进一步减少算力。

### Figure 1 与参考图

- **a**　(a) 成组或分散遮蔽的两张传感矩阵，两边的行和、列和相同，高亮关键通道关断的共现。

- **b**　(b) 横轴关键对共同缺失率，纵轴配对误差差，展示粒度匹配、安慰剂对及真实记录实验。

- **c**　(c) 横轴正常模式保留性能，纵轴连带缺失风险，展示结构化遮蔽方法的同算力对照。

- [Prediction with Incomplete Data under Agnostic Mask Distribution Shift · Figure 4](https://arxiv.org/pdf/2305.11197#page=11)。以掩码实例对照多种缺失机制。Figure 1(a) 用同样的矩阵视角，只画行列和完全相等且关键通道的共同缺失不同的两张掩码。

- [Domain Adaptation under Missingness Shift · Figure 2](https://proceedings.mlr.press/v206/zhou23b/zhou23b.pdf#page=7)。在合成和半合成数据上画缺失率变化与归一化误差。Figure 1(b) 把横轴替换为关键对共同缺失率，纵轴换成同率配对错误差。

### 最接近的工作

- [Prediction with Incomplete Data under Agnostic Mask Distribution Shift](https://arxiv.org/abs/2305.11197)（2023）。允许掩码漂移，附录 H 表 10–11 已比较匹配名义缺失档下的 MCAR/MAR。本题必须在相同真实记录上严格固定各列缺失率和每条记录缺失数，并检验最少遥测可发现高风险共同失效。

- [Domain Adaptation under Missingness Shift](https://proceedings.mlr.press/v206/zhou23b.html)（2023）。提出缺失机制漂移，并分析缺失指示和线性校正条件；本题对行列约束下的成组共同失效给必要监控证据。

- [Prediction models that learn to avoid missing values](https://proceedings.mlr.press/v267/stempfle25a.html)（2025）。通过正则少依赖缺失特征，并用多种真实数据检验；本题比较依赖替代特征的模型在替代通道也共同消失时的行为。

- [Missingness-Aware Conformal Prediction Under Cross-Hospital Distribution Shift](https://arxiv.org/abs/2609.30781)（2026）。发现医院级组份权重与误差可造成合并的缺失分组覆盖排名反转；本题在传感分类上固定行列度，改变关键通道的共同缺失结构。

### 后续线索

- [Domain Adaptation under Missingness Shift](https://arxiv.org/html/2211.02093) · 作者后续 · Discussion，真实 eICU 段和 Beyond the UCAR setting 段。作者将寻找真实数据试验台与检查假设违背的敏感性列为后续，并建议允许漏测依赖其他协变量或采用新的图结构。 固定所有行列缺失度来分离掩码结构，先在真实传感器读数的可重复遮蔽中检验，再决定是否接入自然故障日志。

<a name="idea-preemption-spillovers"></a>

## 18. 连续批处理中的抢占延迟外溢

Preemption Spillovers in Continuous Batching

推理调度 · General · 75.0/100 · 首轮 2 / 总计 13 H100 卡时

两份长报告争用显存时，正在流式回答的短问题可能一并卡住，即使它从未被抢占。

### 中英摘要

共享推理服务把多份回答一起生成，因此一份回答恢复运行时可能拖慢仍在输出的其他回答。现有服务指标很难分辨普通拥堵与恢复旧任务所造成的额外停顿。我们检验恢复计算是否会系统性拖慢从未被抢占的请求，并用同一批请求的配对回放和单卡干预定位原因。为测量这部分延迟，我们构建小型突发流量基准，并设计同时考虑输出时限与恢复进度的预算策略。研究将回答推理服务能否在保持吞吐量的同时控制由任务恢复转嫁给其他用户的延迟。

Shared inference services generate several responses together, so resuming one response can interrupt the delivery of others. Aggregate latency metrics make it difficult to distinguish ordinary congestion from the cost of recovering preempted work. We test whether recovery systematically stalls requests that were never preempted, using paired trace replay and single-GPU interventions to isolate the mechanism. We construct a burst benchmark for measuring this spillover and design a recovery policy that considers both streaming deadlines and recovery progress. The study asks whether serving systems can limit delays imposed on other users while maintaining throughput.

### 验证与查新

**隐藏前提**　请求级延迟和吞吐量记录了谁变慢，却难以区分顺序等待、抢占直接损失与恢复抢占任务时占用同一批 GPU 的间接损失。这个区别会影响团队应该限流、调优重新计算，还是修改恢复策略。

**待验证现象**　对到达和输出长度相同的多租户流量，恢复抢占任务时的重复计算会增加未被抢占请求的输出停顿。超出平均负载所能解释的停顿集中在具有高恢复成本的抢占事件之后。

**机制与控制**　记录每一轮恢复计算的工作量与前后批次。对同一快照强制同一次抢占，在确定性回放中只去掉恢复计算的服务时间，同时保留到达、令牌需求和显存分配。用同规模但位置随机的普通计算作为安慰剂，另外在实机中随机分配恢复预算做干预验证。

**统计设计**　以独立突发窗口为配对单位，按相同请求和 token 进度连接两次回放。先对公开 Azure LLM 推理负载的到达和长度结构重放，再做相同平均负载且突发相位对换的合成窗口。报告窗口级 bootstrap 95% CI 及在算子时间模型误差变动后的区间，按持续请求与因干预改变抢占状态的请求分别报告。

**小基准**　60 个短窗口，覆盖三种突发形状和两档显存压力，按完整时间段拆出 20 个开发窗口和 40 个测试窗口。用 Qwen2.5-3B-Instruct 与 Mistral-7B-Instruct 的单卡事件采样标定回放。比较默认连续批处理、预留显存、限制在途请求数、静态恢复限额与按需策略。

**对应修复**　给重复计算单列每轮预算，并按已在流式输出请求的时间余量和待恢复任务的等待时间动态调节。与同等吞吐约束下的限流、静态限额以及只保护受抢占请求的年龄优先策略比较。报告被抢占方的等待，检查收益是否转为其负担。

**决策阈值**　先做 12 个窗口。只有至少一个模型在严重但可恢复负载上，外溢延迟点估计达到无恢复代价的中位 16-token 窗口时长的 10%，且配对 95% CI 下界高于零，才展开。主实验要求两模型方向一致，并且干预降低外溢时吞吐损失不超过 3%，受抢占方 p95 等待增加不超过 5%。

**投稿定位**　主贡献是连续批处理的可归因延迟测量及同预算调度策略，直接对应 ICML 的机器学习系统与评估方法。

**重合风险**　Stint 已分析受抢占方的恢复和停顿，Cascade 与 ICML 2026 尾部调度已处理显存压力下的优先级。单独的跨请求重算效应须解释这些已知统计解释不到的停顿。若既有策略或静态限流以相同吞吐得到同样效果，方法贡献不足。

**二次查新**　参考仓库 Idea 15.5 已提出跨多引擎的公平抢占与代价计费。Stint、Cascade 和 Beyond Prediction 已提供抢占及延迟相关近邻。这里固定单引擎、同抢占时点和显存政策，比较是否重算对未被抢占者的净影响，并用同分配但无需重算的干预排除队列变化。得不到隔离效应就停。

**指标**　抢占外溢延迟（Preemption Spillover Delay）。对锚点前已进入解码且在两遍回放中都未被抢占的请求，取接下来固定 16 个 token 的到达间隔之和，计算实际恢复与移除恢复计算两遍之差。窗口内平均后报告窗口均值与尾分位，单位毫秒/请求，越低越好。 用预置可控恢复工时确认该指标响应外溢，同时确认关闭恢复后的零效应。用真实 GPU 施加恢复预算验证方向。另报所有请求端到端延迟与固定窗口内删失比例，避免因只看稳定未抢占子集而放大或掩盖总体收益。

**算力**　2 + 8 + 3 H100 卡时（首轮、正式、预留）。单 H100，约 2 小时用于 12 个实机窗口与校准，主阶段按 2 个模型 × 3 个干预或基线配置 × 约 1 小时实机重放，再用 2 小时收集算子剖析。其余策略网格与独立窗 bootstrap 用约 25 CPU 核时，卡时预留 3 小时用于复跑。

### Figure 1 与参考图

- **a**　一条时间轴显示两个长请求发生抢占和恢复，此时第三个短请求有输出间隔。提案阶段画事件关系，实测后替换为原始记录。

- **b**　从同一状态分叉，保持后续到达和显存分配，只移除恢复计算的耗时，标明第三个请求的延迟差是测量对象。

- **c**　画吞吐约束下的受抢占方 p95 等待与未被抢占方外溢延迟，加入窗口级置信区间和限流基线。

- [Making Preemption Productive in Long-Output LLM Serving · Figure 2(b)](https://arxiv.org/pdf/2611.20106v1#page=2)。原图按时间画已被抢占请求的暂停与新增 token。借给 Figure 1(a)，并排增加同批未被抢占请求的轨道，横轴统一为相对抢占时间，恢复段和 token 交付都用实机事件。

- [Making Preemption Productive in Long-Output LLM Serving · Figure 5](https://arxiv.org/pdf/2611.20106v1#page=7)。原图追踪请求经过等待、状态恢复和受保护解码。借给 Figure 1(b)，换成共同状态后分为真实恢复与无恢复计算两路，突出第三方请求交付时间的差异。

### 最接近的工作

- [FastServe: Iteration-Level Preemptive Scheduling for Large Language Model Inference](https://www.usenix.org/conference/nsdi26/presentation/wu-bingyang)（2026）。以 token 为抢占粒度并主动转移中间状态，优化整体延迟和吞吐。这里测同一次抢占恢复对未被抢占请求的净影响。

- [Making Preemption Productive in Long-Output LLM Serving](https://arxiv.org/abs/2611.20106)（2026）。Stint 保留被抢占请求的 KV 并限制其等待，修复长输出请求反复停顿。这里的被解释对象是同批没有遭遇抢占的其他请求。

- [Cascade: Exploiting SLO-Aware Latency Budget for Fair and High Goodput LLM Inference Serving](https://arxiv.org/abs/2608.06557)（2026）。统一延迟余量调度请求和 KV 状态。这里先通过配对干预估计跨请求的恢复代价，再根据受影响请求的输出余量限制恢复。

- [Beyond Prediction: Tail-Aware Scheduling for LLM Inference](https://proceedings.mlr.press/v306/li26n.html)（2026）。已在突发与显存压力下研究尾部延迟，并联合优先级与缓存感知抢占。这里需要利用同一个抢占锚点和等显存回放，直接估计未被抢占方因重算而承担的延迟。

### 后续线索

- [Making Preemption Productive in Long-Output LLM Serving](https://arxiv.org/pdf/2611.20106v1#page=17) · 作者后续 · §6.11 Where Do the Gains Come From?。作者建议在 IMO-AnswerBench 上逐个加入 Stint 机制，以归因整套系统的吞吐收益。现有受控比较使用了更小或不同负载。 保留逐项干预，把范围缩到恢复重算对未被抢占请求的影响。固定到达和同一个抢占锚点，单独改变一次恢复的服务时间。

<a name="idea-adapter-interface"></a>

## 19. 低秩适配器组合中的中间表示兼容性

Intermediate Representation Compatibility in Low-Rank Adapter Composition

参数高效迁移 · General · 70.5/100 · 首轮 3 / 总计 16 H100 卡时

一个适配器能正确识别金额，另一个能正确换算货币。前者习惯输出整数分，后者接收小数元，单测全过的两项技能仍可能给出错误总价。

### 中英摘要

开发者通过组合独立训练的适配器，为共享模型增加需要多项技能才能完成的任务。两项技能的单测即使通过，它们仍可能对同一中间结果使用不同约定，使组合后的错误难以定位。我们检验这种可逆的表示错配是否构成独立的失败来源，并构建保持中间语义与任务难度的配对基准。通过交换接口约定并规范化同一个预测值，我们将量化有多少失败能够由少量校准样本挽回。该研究旨在为独立模型部件的迁移和集成提供可验证的兼容性条件。

Developers combine independently trained adapters to give a shared model tasks that require multiple skills. Even when both skills pass their own tests, they may use different conventions for the same intermediate result, obscuring the source of composition failures. We test whether reversible representation mismatches constitute a distinct failure mode and construct paired tasks that hold semantics and difficulty fixed. By swapping interface conventions and normalizing the same prediction, we estimate how many failures can be recovered with a small calibration set. The study aims to establish testable compatibility conditions for integrating independently trained model components.

### 验证与查新

**隐藏前提**　单任务测试通常按语义判对，默认独立训练的两个模型部件对等价中间表示使用相同约定。端到端失败时，仅凭最终正确率无法区分约定冲突、上游技能退化和合并后的权重干扰。

**待验证现象**　在输出语义、两项单测准确率和合并秩匹配时，可逆地改变上游输出约定与下游输入约定的兼容性，仍会系统性改变组合成功率。若错误主要由中间接口触发，规范化等价表示就能在低成本下恢复这些样本。

**机制与控制**　采用 2×2 交叉设计，将生产者训练为两种等价表示之一，将消费者训练为接收两种之一。固定语义算子和测试输入，随机交换单位或符号编码，使约定兼容性变化独立于技能难度。完整模型分别接原始中间值、规范化预测值、标准答案和保持格式但扰动语义的对照值。

**统计设计**　用成对可执行测试核验中间量语义、最终值和模型单测。以原始程序或表格为配对聚类抽样单位，在两模型族报告兼容性及规范化干预的交互效应和 95% CI。真实检验使用公开 FinQA 中显式出现单位或表格格式的程序，由确定性脚本生成同语义的输入形式并核验中间量。

**小基准**　600 对可执行组合题，涵盖基准中的单位换算、集合编码、键值映射和多字段查表。按运算模板与数据来源双重拆分。比较单任务 LoRA、CAT、Task Arithmetic、逐阶段路由、同预算联合校准，以及无金标和有金标的桥接。

**对应修复**　给适配器附与领域无关的中间表示约定，接入阶段只用 8–16 个校准对拟合约定变换。对仍存在内部合并干扰的样本，评估显式两阶段解码与单合并模型的质量和延迟权衡，并将校准数据同样提供给联合 LoRA 基线。

**决策阈值**　在开发集试验中，匹配约定相对错配须提高组合成功率至少 8 个百分点，且两项单测的差异分别不超过 2 个百分点。主实验若规范化挽回率在真实题子集的聚类 95% CI 跨零，或收益完全来自多一次模型调用，则降低优先级。

**投稿定位**　把参数高效适配器重用中的系统性失败转为能干预的函数组合问题，主贡献是可验证机制与校准方案。

**重合风险**　已有研究展示了格式对齐对 LoRA 复用的重要性，本题的窗口是保持语义与单技能能力固定后的交叉识别。如果错配只出现在人工格式，或在没有显式可验中间表示的任务上无法推广，影响面较窄。

**指标**　接口规范化挽回率（Interface Normalization Recovery）。在隔离测试中两技能均通过且上游中间语义正确的样本上，100 × 平均[规范化预测值后的终答正确指示量 − 原始预测值后的终答正确指示量]。单位百分点，正值越高表示可恢复的兼容性损失越多。 由程序验证规范化保持语义，使修复不会受标准答案泄漏影响。应在一致接口的阴性对照接近零，在人造错配里为正，并同步报告满足前置条件的覆盖率、整体组合成功率与金标上限。

**算力**　3 + 10 + 3 H100 卡时（首轮、正式、预留）。使用两族 1.5B–3B 开放模型和短序列，模型保持冻结。预计主阶段每族约 4 小时训练 8 个短程 LoRA 或基线，再用 2 小时推理评测。题目生成和执行器检查约 15 CPU 核时，单卡预留 3 小时给额外训练种子。

### Figure 1 与参考图

- **a**　同一个价格分别写成 1100 分和 11 元，两个单技能检验通过，但连接处采用不一致的约定。

- **b**　可逆地重编码中间值，分别改变生产者和消费者约定，展示可拆分的接口失败、单技能失败与权重干扰。

- **c**　预留匹配/错配和规范化的配对效果及置信区间，同时显示功能与延迟；只在有真实测量后填写。

- [LoRA Soups: Merging LoRAs for Practical Skill Composition Tasks · Figure 1](https://aclanthology.org/2025.coling-industry.55.pdf#page=2)。原图并列比较 CAT、线性合并和数据混合。借用并排共享输入的布局画 Figure 1(b)，三列替换成约定一致、约定错配、预测值规范化，并标出固定的适配顺序。

- [LoRA Soups: Merging LoRAs for Practical Skill Composition Tasks · Figure 2](https://aclanthology.org/2025.coling-industry.55.pdf#page=4)。原图用任务示例把二元技能具体化。借给 Figure 1(a)，把样例换成同一个金额的元和分两种编码，并放上程序可核验的一次换算。

### 最接近的工作

- [LoRA Soups: Merging LoRAs for Practical Skill Composition Tasks](https://aclanthology.org/2025.coling-industry.55/)（2025）。构造实际的多技能组合任务，并用 CAT 优化合并。这里对同一组合题的中间表示做可逆干预，分辨具体损失来源。

- [When Does LoRA Reuse Work? Theoretical Limits and Mechanisms for Recycling LoRAs Without Data Access](https://openreview.net/pdf?id=lVqUJlsnRy)（2026）。分析两跳推理中提示对齐与逻辑整合的限制，已指出格式迁移是重要因素。这里需要额外证明中间约定的兼容性可在单技能能力不变时独立改变真实组合结果。

- [MoLoRA: Composable Specialization via Per-Token Adapter Routing](https://proceedings.mlr.press/v306/shah26d.html)（2026）。在单序列内按 token 路由，以组合多个专长。这里固定技能分配，研究上游输出与下游输入的语义等价编码。

### 后续线索

- [LoRA Soups: Merging LoRAs for Practical Skill Composition Tasks](https://aclanthology.org/2025.coling-industry.55.pdf#page=7) · 作者后续 · §6 Conclusion。作者提出把 CAT 从两项技能组合推广到包含更多技能的任务。 先用两个技能和一道边界定位接口错配，证据成立后用三个技能、两道接口复验。一次只改变一道接口的可逆编码，同时固定运算语义和各技能的隔离能力。

<a name="idea-diffusion-relation-recovery"></a>

## 20. 扩散模型早停中的晚期空间关系修复

Late Spatial Relation Recovery in Early-Exit Diffusion

生成模型 · General · 70.5/100 · 首轮 3 / 总计 18 H100 卡时

图已经几乎不变，可是原提示要求红杯在蓝杯左边。结束降噪看似省时，也可能正好跳过最后一次改变这个关系的更新。

### 中英摘要

图像生成系统可以在画面趋于稳定后提前结束降噪，以减少计算。一个画面看起来几乎未变时，里面的两个对象仍可能刚好需要移动才能满足提示中的空间关系。我们检验晚期更新能否在全局质量近似不变时修复这些关系，并用同随机种子的可截断轨迹和独立人工核验定位原因。为估计跳过这些步骤的代价，我们构建小型关系基准，并设计将额外计算集中到关系接近判定边界的图像上的早停规则。该研究将帮助确定生成系统在履行结构约束时何时可以安全减少计算。

Image generators can reduce compute by stopping denoising once the image appears stable. Even when little changes visually, two objects may still need to move for the output to satisfy the requested spatial relation. We test whether late updates repair such relations while global quality remains nearly unchanged, using paired sampling trajectories and independent human checks. We construct a compact relation benchmark and design an exit rule that spends additional computation near uncertain relation boundaries. The study aims to establish when generative systems can reduce computation while maintaining structural constraints.

### 验证与查新

**隐藏前提**　图像变化量、感知质量或预测误差常决定能否少跑几步。它们聚合所有像素和语义维度，对任务是否依赖某一对小物体的相对位置并不敏感。

**待验证现象**　有可检测的对象时，即使低步长附近全局状态趋稳，部分接近关系判定边界的样本仍会被末段更新修复。风险集中在关系余量小的轨迹，且不同于对象未生成导致的失败。

**机制与控制**　保存同 prompt 和随机初始噪声的预测 x₀ 轨迹，之后从拟停止步骤保留、跳过或替换末段的真实更新。控制全局质量、对象置信度和两对象大小。以位置相反、语义等难度的同模板 prompt 打散位置先验，并使用无关系整图质量作对照。

**统计设计**　组合可解析的两物体空间描述和人写真实提示。按基础提示和种子聚类，报告配对恢复/破坏不平衡、各方向关系和额外 GPU 时间的 95% CI。用 120 张盲审图估计检测器误判，并分别报告检测失败、关系被修复及关系被破坏。

**小基准**　400 个双对象提示和 160 个源自公开 GenEval/真实文本提示的提示子集，合计 560 个提示，每个两个种子。按物体组合和关系词划分开发与测试。比较同计算预算的固定步、全局变化早停、轻量质量预测和完整采样参考。

**对应修复**　给早停逻辑加入局部有符号关系余量和短步预测。如果某个关系余量接近零或趋势不稳，只为这些种子增采样步。用蒸馏中间潜变量的轻量探头近似检测器，与总预算相同的再等待一步、阈值移动和均匀额外步比较。

**决策阈值**　在开发集上先要求全局变化符合早停条件且对象稳定的子集，净关系修复率至少 5 个百分点，prompt 组级 95% CI 下界高于零，人审方向一致。主实验要求两模型的 Pareto 前沿有可复现的省时或质量收益，计入探头与解码成本。

**投稿定位**　研究生成模型的自适应计算与输出约束，主张以成对轨迹和机制干预支持。

**重合风险**　CoBind 的结构性控制和近期图像质量早停已覆盖通用的分阶段关系与加速问题，而且现有证据表明多数全局布局早期形成。此处仅检验少数已检测到对象的近边界轨迹。若效应来自初始布局或检测阈值抖动，应停止。

**指标**　晚期关系净修复率（Late Relation Net Recovery）。以 C(t) 和 C(T) 表示同轨迹的候选早停与全程终点是否满足预先指定关系。在两个时点都可靠检测到对象的配对集合上，计算 100 × 平均[C(T)−C(t)]。单位百分点，正值表示提前停止净损失更多正确关系。另列恢复与破坏及可检测覆盖率。 使用坐标真值的简单场景校准和人类盲评复查。单独报告只跨过检测阈值的样本、尺度变化及在两时点均稳定识别的关系。完整采样只有与提示和标注一致时才被视为正确。

**算力**　3 + 12 + 3 H100 卡时（首轮、正式、预留）。Stable Diffusion 1.5 与 PixArt-Σ 可在单 H100 推理。两模型合计约 2,240 条可截断轨迹，每轨迹含中间解码和检测平均预算 14 秒约 8.7 小时，其余 3.3 小时用于重启、末段分支和计时。另约 4 人时核对 120 张图，指标分析约 12 CPU 核时。

### Figure 1 与参考图

- **a**　同种子图像并排呈现早停、中间和末段的对象位置，用箭头标出和提示对应的左/右关系。出结果前使用占位示意框。

- **b**　用上下对齐的两条轨迹展示全图变化量与对象中心带符号距离，画出关系由错至对穿越的零线。

- **c**　固定总推理毫秒后画通过关系测试与模型端质量，注明检测失败率和标注置信区间。

- [Efficient Text-to-Image Generation: An Adaptive Step Schedule Controller for Diffusion Models · Figure 1](https://arxiv.org/pdf/2609.16572v1#page=1)。原图展示不同提示与种子下的去噪步差异。借给 Figure 1(a)，固定同一提示和种子，把列改为同轨迹的多次截断，在实测图上标记对象中心和要求关系。

- [Efficient Text-to-Image Generation: An Adaptive Step Schedule Controller for Diffusion Models · Figure 3](https://arxiv.org/pdf/2609.16572v1#page=3)。原图绘制全局噪声估计余弦距离及其导数随步数变化。借给 Figure 1(b)，主图保留全局变化指标和停止线，副图对齐同一横轴绘制两个对象的带符号距离和零线。

### 最接近的工作

- [Toward Early Quality Assessment of Text-to-Image Diffusion Models](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Toward_Early_Quality_Assessment_of_Text-to-Image_Diffusion_Models_CVPR_2026_paper.pdf)（2026）。用 U-Net 中期特征评估质量，实现候选剪枝和提前停止。本研究量化同一轨迹上末段是否仍能改变单个对象关系，区分质量评分相同的配对。

- [Efficient Text-to-Image Generation: An Adaptive Step Schedule Controller for Diffusion Models](https://arxiv.org/abs/2609.16572)（2026）。依据扩散估计误差自适应选步，并在 COCO 与 DiffusionDB 验证。这里检验输入约束的离散关系变化能否补充全局误差所漏掉的选步信号。

- [AdaDiff: Adaptive Step Selection for Fast Diffusion Models](https://ojs.aaai.org/index.php/AAAI/article/download/33075/35230)（2025）。从文本复杂度学习逐样本计算步数。这里保持提示和初始噪声固定，识别哪些单轨迹在临近停止时仍有关系修复。

- [CoBind: Stage-Aware Compositional Binding for Training-Free Text-to-Image Generation](https://arxiv.org/abs/2607.16307)（2026）。已有分阶段关系约束和空间关系 ablation，先约束布局再放松结构指导。本题保持同一标准采样轨迹、对象可见和全局稳定条件，专测后段自然更新是否跨过关系零线及早截断因果代价。

### 后续线索

- [Efficient Text-to-Image Generation: An Adaptive Step Schedule Controller for Diffusion Models](https://arxiv.org/html/2609.16572v1) · 作者后续 · §5 Conclusion。作者指出梯度阈值需要手工调节，建议研究自适应阈值和学习得到的收敛准则。 把收敛目标缩到可坐标核验的文本关系，先证明小幅局部变化确实影响满足率，再试轻量关系余量探头。用同成本再跑一步检验探头是否值得。
