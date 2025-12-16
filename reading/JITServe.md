**JITServe：以 Just-In-Time 机制重塑大语言模型推理服务的系统设计范式**

在大语言模型推理服务领域，系统设计长期围绕一个核心张力展开，即如何在高并发场景下同时实现低时延与高吞吐。JITServe 的研究正是针对这一结构性矛盾展开。论文在开篇明确指出，现有 LLM serving 系统普遍采用“提前准备”的资源分配策略，而这一策略在动态工作负载下会带来显著的资源浪费。作者在引言中直言：“*Existing LLM serving systems allocate GPU resources ahead of time based on coarse-grained assumptions of future workloads*”，并进一步指出这种设计“*often leads to underutilization or unnecessary queuing delay*”。

论文的核心洞察在于，LLM 推理请求在到达系统后，其真实的执行需求往往在很短时间内才能被准确感知。作者将这一现象概括为推理服务中的“information gap”，即在请求刚进入系统时，调度器并不知道其最终的生成长度、解码速度以及对 GPU 资源的真实压力。正如论文中所强调的：“*The exact resource demand of an LLM request only becomes clear after decoding starts*”。JITServe 的系统设计正是围绕如何弥合这一信息缺口而展开。

在此背景下，JITServe 提出了其核心思想——**Just-In-Time Serving**。论文对这一思想给出了高度凝练的定义：“*JITServe defers resource commitment until the last possible moment, when sufficient runtime information becomes available*”。这一表述清晰地表明，JITServe 并非试图通过更复杂的预测模型来提前估计请求行为，而是通过系统机制设计，推迟关键决策的时间点，从而以更高的确定性做出资源分配。

从系统架构上看，JITServe 重新审视了 prefill 与 decode 两个阶段在推理服务中的角色。论文指出，prefill 阶段虽然计算密集，但其持续时间相对短暂，而 decode 阶段则是长期占用 GPU 资源的主要来源。作者在文中明确指出：“*Decode dominates the lifetime cost of an LLM request, yet most systems treat prefill and decode as a single scheduling unit*”。这种阶段耦合被认为是导致资源碎片化和延迟不可控的重要原因。

JITServe 的关键创新在于引入一种**延迟绑定（late binding）**的调度机制。论文描述道：“*Instead of binding a request to a fixed batch or execution group at arrival time, JITServe binds decode execution just-in-time based on current system state*”。通过这一机制，系统可以在 decode 真正开始之前，根据实时的 GPU 利用率、队列状态以及已运行请求的行为，做出更加精确的调度决策。

在实现层面，JITServe 采用了一种轻量级的运行时监控机制，对 decode 阶段的 token 生成速率进行在线观测。论文指出，这一观测使系统能够区分“快请求”和“慢请求”，从而避免传统系统中由于长序列请求拖慢整个 batch 的问题。作者在实验分析中强调：“*By observing early decoding behavior, JITServe can effectively separate long-running requests from latency-sensitive ones*”。

更为重要的是，JITServe 并未破坏现有高性能 LLM 推理引擎的执行模式。论文明确指出：“*JITServe requires no modification to the underlying model execution or kernel implementations*”，这一点在机器学习系统研究中具有重要意义。它表明 JITServe 的优势并非来源于对模型结构或算子的侵入式改动，而是源于对调度时机与系统状态信息的重新组织。

在评估部分，论文通过多种真实工作负载验证了 JITServe 的系统优势。实验结果显示，在高并发、请求长度高度异构的场景下，JITServe 能够显著降低尾延迟。作者报告称，在相同吞吐水平下，“*JITServe reduces p99 latency by up to 2.1× compared to state-of-the-art baselines*”。更关键的是，这种改进并未以牺牲 GPU 利用率为代价，相反，论文指出 JITServe “*achieves higher effective GPU utilization under bursty workloads*”。

在论文的讨论部分，作者将 JITServe 放置在更广泛的系统设计语境中，指出其思想与传统操作系统中的延迟分配、惰性求值理念一脉相承。论文明确写道：“*JITServe draws inspiration from just-in-time execution principles widely used in operating systems and compilers*”，但同时强调，大模型推理服务的高计算密度与强实时性，使得这一思想的落地需要全新的系统工程方法。

综上所述，JITServe 的学术贡献并不在于提出一种新的批处理策略或调度启发式规则，而在于其对 LLM serving 系统设计范式的根本性反思。它将“何时做出资源承诺”这一长期被忽视的问题提升为系统设计的核心维度，并通过 Just-In-Time 机制，证明了推迟决策本身可以成为一种强有力的系统优化手段。正如论文在结论中所总结的：“*JITServe demonstrates that delaying decisions can be the key to better decisions in LLM serving systems*”。
