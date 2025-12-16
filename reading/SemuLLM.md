《Improving the End-to-End Efficiency of Offline Inference for Multi-LLM Applications Based on Sampling and Simulation》

论文研究的根本动机源于一个被长期忽视但在实际系统中极为关键的问题，即多大语言模型应用在离线推理场景下的端到端效率问题。作者在引言中明确指出：“While a lot of works have focused on the efficiency of single-LLM application… multi-LLM applications receive less attention, particularly in offline inference scenarios.”这一判断准确地揭示了现有研究在系统层面的结构性空白。与在线服务强调单请求延迟不同，离线多模型应用的核心目标是最小化整体完成时间，这一目标直接决定了算力成本与实验迭代效率。

在系统设定上，论文聚焦于单机多 GPU 环境，并将多模型并行推理问题抽象为两个高度耦合的决策：其一是“determining which LLMs to run concurrently each time”，其二是“selecting a parallelism strategy to use for each LLM”。作者明确指出该联合优化问题是 NP-hard 的，并强调朴素策略之所以失败，是因为“the running time for a model to complete a set of requests depends on the request workload and the selected parallelism strategy, and they lack an accurate model of the running time”。这段论述从系统建模的角度指出，推理时间并非 GPU 数量的线性函数，这是后续所有方法设计的逻辑起点。

论文最具原创性的贡献在于其提出的 sampling-then-simulation 成本模型。作者并未试图预测每一个请求的输出长度，而是基于统计分布进行整体建模，其关键观察是：“the output length of an LLM generally follows a distribution irrelevant to the concrete request”。这一经验性结论来自大规模实证分析，并通过 eCDF 曲线展示了在不同输入长度与任务类别下输出长度分布的高度一致性。该观察在系统意义上极为重要，因为它将原本难以预测的自回归生成过程转化为可采样的随机变量，从而显著降低了建模复杂度。

在此基础上，作者提出通过“randomly sample the output lengths for the given requests under the eCDFs”，并结合请求调度策略，对整个推理过程进行离散事件仿真。论文明确指出：“as long as we know the request scheduling policy of an LLM engine… we can simulate the running requests participating in every inference iteration”。这一模拟并非粗粒度的黑盒估计，而是逐 iteration 重构运行请求数、序列长度以及计算负载，为后续的精细化延迟建模奠定基础。

在单次迭代延迟建模方面，论文将推理过程分解为模型计算、输入准备与输出采样三部分，并强调“we choose to divide the per-iteration latency into three parts to model the main contributing factors”。每一部分均被建模为与请求数和 token 规模相关的线性函数，并通过离线 profiling 得到参数。这种建模方式在系统研究中体现出高度的工程理性，其目标并非绝对精确，而是“accurate enough to guide scheduling decisions”。实验结果也印证了这一点，作者指出在一个典型案例中，“the real running time is 127 seconds, which is almost the same as the estimation”。

在问题形式化层面，论文将多 LLM 应用抽象为计算图，其中“each node represents an LLM and each edge represents the data dependency between LLMs”。这一建模方式使作者能够自然地表达模型级流水线并行，并为调度算法提供可操作的约束条件。基于此，作者定义了执行阶段的概念，并将整体优化目标形式化为最小化所有阶段持续时间之和。论文给出的严格表述是：“find the best application execution plan Φ… such that the total stage duration is minimized”。

针对 NP-hard 的调度问题，论文提出了一种受 Optimus 启发的贪心搜索算法。该算法的核心思想是“iteratively select the model and the execution plan with the highest per-GPU throughput increase”。值得注意的是，作者并未简单追求单模型吞吐最大化，而是显式优化全局 GPU 利用率，这一点在多模型推理场景下尤为关键。论文还强调以“the first-model-finish time as the natural boundary of an execution stage”，从而避免 GPU 空闲，这一设计直接回应了系统层面的资源碎片化问题。

在系统实现层面，SemuLLM 被设计为包含 planning 与 running 两个阶段的完整框架。尤其值得关注的是其动态调整机制，论文指出：“if the order in which the LLMs complete their requests is not as the scheduling estimates… SemuLLM will dynamically adjust the execution stages”。这一机制体现了作者对模型误差不可避免性的清醒认识，也使系统在实际运行中具备鲁棒性。

大量实验结果系统性地验证了该方法的有效性。在多种应用场景下，论文报告“1.0-2.4× end-to-end speedups compared to the competitors”，并进一步通过消融实验表明“不 allowing preemption would make the throughput 1.0-1.4× lower”。这些结果共同说明，在多 LLM 离线推理中，调度策略本身与模型规模同样重要。

总体而言，SemuLLM 的学术价值不仅体现在具体算法或系统实现上，更体现在其方法论层面。论文通过统计建模、离散仿真与系统调度的有机结合，为多大模型离线推理提供了一条可扩展、可解释且工程可行的系统路径。这一工作清晰地表明，在大模型时代，系统层面的优化已不再是简单的算力堆叠问题，而是一项需要概率建模、调度理论与系统工程深度融合的综合性研究课题。
