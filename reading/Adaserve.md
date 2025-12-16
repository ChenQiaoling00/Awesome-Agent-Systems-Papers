**AdaServe：面向多 SLO 场景的大模型推理系统的核心思想与系统性分析**

近年来，大语言模型在交互式对话、代码补全、复杂推理与数据处理等场景中被广泛部署，但这些应用在推理阶段呈现出显著不同的时延与吞吐需求。AdaServe 的研究正是建立在这一现实背景之上。论文在引言中明确指出：“*Modern large language model (LLM) applications exhibit diverse service-level objectives (SLOs)*”，并进一步强调，不同应用对响应速度的要求存在数量级差异，例如“*coding copilots demand much quicker output, tens of tokens in less than 400ms*”，而总结或推理类任务则允许更高延迟 。

论文的核心问题在于，现有 LLM serving 系统几乎全部建立在连续批处理（continuous batching）的范式之上，这种范式虽然能提升 GPU 利用率，却在多 SLO 场景下存在结构性缺陷。作者明确指出：“*continuous batching treats all requests uniformly, making it difficult to customize service for individual SLOs*”，并进一步指出在高并发场景中，“*increasing batch size improves throughput but sacrifices latency*”，从而导致对时延敏感请求的大规模 SLO 违约 。

在此基础上，AdaServe 将研究视角从“如何提高平均吞吐”转向“如何在满足异构 SLO 的前提下最大化系统有效吞吐（goodput）”。论文将该问题形式化为一个受约束优化问题，在每一次 decoding iteration 中，同时追求两个目标：“*(1) to meet the various TPOT SLO requirements of different requests in the batch and (2) to maximize the number of tokens accepted by the LLM during verification*” 。这一表述清晰地揭示了 AdaServe 的理论出发点：SLO 约束并非附加条件，而是优化目标本身的核心组成。

在方法层面，AdaServe 的关键技术基础是 speculative decoding，但论文明确指出，现有 speculative decoding 方法在系统层面存在三大不足：其一，缺乏对 GPU 硬件验证能力上限的显式建模；其二，只追求最大解码速度而忽略“解码速度应与 SLO 精确匹配”；其三，假设工作负载静态不变。作者在文中强调：“*Existing SD methods generally focus on maximizing decoding speed. However, within the context of multi-SLO serving, the primary objectives are SLO attainment*” 。

为解决这些问题，AdaServe 首先提出了一个理论上全局最优的 token tree 构造算法。该算法基于一个关键定理，即“*The expected number of accepted tokens equals the sum of path probabilities over all nodes in the token tree*”，形式化为
“*E[acc(T)] = Σ_{v∈T} f(v)*” 。这一结果使得原本难以处理的随机验证过程转化为可优化的确定性目标，从而为多请求、多 SLO 的联合优化提供了理论基础。

然而，作者清醒地认识到理论最优算法在真实系统中难以直接落地。因此，AdaServe 的真正创新在于其工程化实现——SLO-customized speculative decoding。该机制采用一种明确分离的流水线结构，即论文所描述的“*speculate-select-verify pipeline*”，其中“*the speculator first generates a candidate token tree for each request; AdaServe then selects the subset of tokens to verify with the LLM*” 。这种将“生成候选”与“资源分配决策”解耦的设计，被作者认为是降低 draft model 开销、实现细粒度控制的关键。

在选择阶段，AdaServe 明确以 SLO 为一等约束。论文指出，对于每个请求，系统计算一个最低期望接受 token 数阈值，并确保“*the cumulative approximated path probabilities … reaches or exceeds A_cap(ri)*”，从而在概率意义上满足 TPOT SLO 。当资源不足时，系统“*prioritizes slower requests—those with larger A(ri)*”，体现了其明确的 SLO 感知调度策略。

在系统设计层面，AdaServe 进一步结合 GPU 架构特性进行优化。论文指出 CUDA Graph 对降低 kernel launch overhead 至关重要，但其前提是计算形状保持不变。AdaServe 通过动态但受控的 depth 与 width 调节，使得“*decoding shapes and workloads remain unchanged across iterations with the same number of active requests*”，从而实现 CUDA Graph 的高效复用 。这一设计体现了作者对机器学习系统中“算法—系统—硬件”协同的深刻理解。

实验结果从系统角度有力地验证了 AdaServe 的设计合理性。论文指出，在多种真实与合成负载下，AdaServe “*reduces the number of SLO violations by up to 4.3×*” 并且 “*improves goodput by up to 1.9× compared to the best performing baselines*” 。更重要的是，当严格 SLO 请求比例上升时，传统连续批处理系统性能急剧恶化，而 AdaServe “*maintains stable SLO attainment in all scenarios*”，显示出其在多 SLO 场景下的鲁棒性 。

综上所述，AdaServe 的学术价值并不仅在于提出了一种新的 speculative decoding 变体，而在于其重新定义了 LLM serving 系统的优化目标。正如论文在结论中所言：“*AdaServe is the first LLM serving system explicitly designed for multi-SLO serving*”，并通过理论建模、算法设计与系统实现的紧密结合，展示了在异构服务目标下实现高效推理的一条可行路径 。从机器学习系统研究的角度来看，AdaServe 是一次将概率建模、调度理论与 GPU 系统工程深度融合的代表性工作。
