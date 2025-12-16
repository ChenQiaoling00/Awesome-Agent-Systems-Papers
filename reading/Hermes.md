《Efficient Serving of LLM Applications with Probabilistic Demand Modeling》
**基于概率需求建模的大语言模型应用服务系统：Hermes 的系统抽象、方法论创新与学术意义**

随着大语言模型逐渐从“单次推理请求”演进为由多次 LLM 调用与非 LLM 任务协同构成的复杂应用，传统以请求为基本单位的推理服务系统在效率与可扩展性方面暴露出根本性局限。论文在开篇即指出：“**a single LLM request is often deficient for many real-world problems**”，并进一步强调真实应用往往需要“**a set of correlated LLM and non-LLM tasks—which collaborate to address a realistic problem**”，作者将其明确定义为 LLM application，这一概念本身即构成了本文的系统研究前提。

论文的核心问题意识在于：现有 LLM 服务系统将应用的资源需求视为不可知的黑箱。作者明确指出，“**Existing serving systems treat the resource demands of LLM applications as a blackbox, compromising end-to-end efficiency**”，并将由此导致的两个问题——排队顺序不当与后端冷启动延迟——视为应用完成时间（Application Completion Time, ACT）居高不下的根源。这一判断将研究焦点从模型推理加速转向系统级调度与资源管理。

论文提出的根本性洞察在于，尽管 LLM 应用在运行时表现出高度动态性，但其需求并非完全不可预测。作者强调，“**while LLM applications exhibit substantial demand dynamicity, it does not mean that the serving system has to be demand-agnostic**”，并指出应用层视角为需求感知提供了现实可能性。这一观点标志着本文在方法论上的关键转折，即从“需求不可知”走向“概率可建模”。

在此基础上，论文提出了 Probabilistic Demand Graph（PDGraph）这一核心建模抽象。PDGraph 并非简单的任务 DAG，而是一种同时刻画功能单元、资源消耗分布及控制流不确定性的概率图模型。作者对该建模范式的描述极具系统性：“**A PDGraph organizes the diverse functional units of a LLM application with a graph structure: each node describes the demand quantity with a distribution function, and records downstream dependencies with an associated branch-taking probability**”。这一抽象首次将“概率分布”而非确定值作为系统调度的基本输入。

在需求建模层面，论文强调分布建模而非均值建模的重要性。作者明确指出，简单记录平均需求是“over-assertive”的，并不足以支撑系统级最优决策。通过大量实证分析，论文展示了不同应用功能单元在 token 长度与并行度上的统计稳定性，并指出“**demand volume is to some extent an inner property based on the usage scenario of an LLM application**”。这一结论为离线 profiling 的合理性提供了经验支撑。

然而，Hermes 并未止步于静态 profiling，而是进一步引入在线估计精化机制。论文指出，“**the runtime execution information—the posterior knowledge—is also valuable for refining the estimation results**”，并通过相关性分析揭示了上下游功能单元之间在输入长度、输出长度与并行度上的统计依赖关系。这种基于相关性的条件分布更新，使 PDGraph 从静态先验模型演化为动态后验估计框架。

在调度算法层面，Hermes 的一个关键创新在于对经典 SRTF 策略的系统性否定。作者指出，当需求是随机变量而非确定值时，“**scheduling applications under the classical shortest-remaining-time-first algorithm … is no longer optimal**”。为此，Hermes 引入 Gittins policy 作为调度核心，并明确强调其理论最优性：“**Gittins policy has been proven optimal in scheduling jobs with unknown demands but known demand distributions**”。这一选择将 Hermes 的调度策略牢固地建立在随机调度理论之上，而非经验启发式。

论文进一步指出，Gittins index 的本质在于对“即时完成概率”与“资源消耗成本”的权衡，其调度决策能够根据运行进展动态更新优先级，从而避免期望值调度在长尾场景中的失效。这一分析表明，Hermes 并非简单“使用更复杂的调度算法”，而是从理论层面重新匹配了需求不确定性的系统假设。

在后端管理方面，Hermes 将 PDGraph 的预测能力扩展到预热决策。论文指出，“**with the demand information recorded in PDGraph, during the execution of a functional unit, we can prewarm the backends needed by its downstream units prior to their arrival**”。这一机制突破了现有方法只能对“已进入等待队列的请求”进行反应式预热的限制，使预热首次具备前瞻性。

尤为重要的是，作者并未忽视预热带来的资源浪费风险，而是明确提出存在“trade-off”，并通过参数化形式引入“expected prewarming effectiveness”作为系统调控旋钮。这种将系统策略暴露为可调参数的设计，体现出成熟的系统工程思维。

在实验评估中，Hermes 在多种模型规模与负载强度下均表现出显著优势。论文总结称，“**Hermes can reduce the average application completion time by over 70% and the P95 completion time by over 80%**”，并指出其性能已接近 oracle 调度器。这一结果表明，概率需求建模并未因不确定性而削弱系统性能，反而成为优化的关键杠杆。

从更宏观的学术视角看，Hermes 的真正贡献并不局限于某一具体系统实现，而在于其方法论转变。论文在结论中强调，“**the key to efficient serving of LLM applications is to obtain accurate demand information**”，并通过 PDGraph 证明：在生成式、不确定性主导的工作负载中，系统设计依然可以建立在可建模、可推理的结构之上。这一思想为未来 LLM 系统研究提供了清晰方向，即从“请求中心”走向“应用中心”，从“确定调度”走向“概率感知调度”。
