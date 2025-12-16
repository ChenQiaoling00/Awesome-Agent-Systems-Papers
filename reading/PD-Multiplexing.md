**Drift 与 PD-Multiplexing：面向严格 SLO 的大模型推理系统架构重构**

随着大语言模型被广泛部署于对话式 AI、工具调用、Agent 框架与复杂工作流中，推理服务的系统目标已从单一的吞吐最大化转向同时满足严格的服务等级目标（Service Level Objectives, SLO）。论文在开篇即明确指出这一根本性张力：“*Modern LLM services demand both high throughput and strict SLO guarantees*”，但与此同时，“*existing serving systems struggle due to gap between out-of-place compute partitioning and in-place memory sharing*” 。这一定性判断为全文奠定了系统问题的核心背景。

作者敏锐地观察到，当前主流 LLM serving 系统在架构层面普遍陷入两难境地。一方面，基于 out-of-place 的解耦式架构（如 prefill–decode 分离实例）能够通过独立调度满足部分 SLO 需求，但必须付出昂贵的 KV cache 迁移代价；另一方面，in-place 架构虽然保持了 KV cache 的局部性，却由于 prefill 与 decode 阶段在执行上的强耦合，难以进行细粒度的资源调度。论文在总结相关工作的局限性时直言不讳地指出：“*efficient SLO-oriented LLM serving are hindered either by the misalignment between out-of-place partitioning and in-place sharing, or by phase-coupled designs in in-place partitioning*” 。

Drift 的核心贡献正是在这一矛盾结构中提出了一条新的系统设计路径。论文提出的 **PD-Multiplexing（Prefill–Decode Multiplexing）**，其根本思想在于利用 GPU 内部的**空间复用能力**，在不改变 LLM 推理原生执行模式的前提下，实现 prefill 与 decode 阶段的**in-place 且 phase-decoupled 并行执行**。作者将这一洞察总结为：“*intra-GPU spatial multiplexing is better suited for online LLM serving, enabling both in-place and phase-decoupled partitioning*” 。

在系统架构上，Drift 被明确划分为离线建模与在线调度两大组成部分。论文指出，Drift 首先通过离线 profiling 构建 prefill 与 decode 阶段在不同算力分区下的延迟预测模型，“*Drift first profiles the prefill and decode latencies under representative workloads across various compute partitions*”，并进一步强调该模型建立在一种“*contention-free modeling method*”之上 。这一点在机器学习系统研究中尤为关键，因为空间复用下的性能干扰通常极难建模。

作者在第 3.4 节中给出了这一建模假设的理论依据，引用了 GPU 空间复用领域的一个广泛接受的原则：“*When there is no contention over compute units, only two GPU kernels that are both memory-bound will exhibit significant contention*” 。通过对 LLaMA-70B 各关键 kernel 的计算强度分析，论文进一步论证了 prefill 与 decode 在高负载下并不同时成为 memory-bound，从而为 contention-free 近似提供了工程与理论支撑。

在在线调度层面，Drift 的设计重点在于消除执行气泡（bubbles）并保障 SLO。论文明确指出，简单的 phase-level gang scheduling 会因 kernel 启动延迟、decode 提前结束以及请求长度差异而引发严重问题，例如“*bubbles exist due to slow GPU kernel launch*”以及“*SLO violations also arise due to workload skew among accepted requests*” 。为此，Drift 提出了 **adaptive gang scheduling**，通过将 prefill 阶段切分为多个 block，使调度粒度从 phase 级别细化至 block 级别。

论文对这一机制的效果进行了直观描述：“*block-wise slicing does not alter the internal execution model of the LLM, since LLMs are inherently composed of multiple transformer blocks*”，并强调这种设计使得系统可以“*preempt the prefill execution of long requests to prioritize short ones, thereby meeting the SLO targets of both*” 。这种调度方式本质上将 Transformer 的结构特性转化为系统调度的自由度，是一个典型的“模型感知型系统优化”范例。

在实验评估中，Drift 展现出显著的系统优势。论文报告，在满足 99%-ile SLO 约束的前提下，Drift 在 LLaMA-8B 与 LLaMA-70B 上分别实现了最高 **6.2× 与 17.5× 的峰值吞吐提升**，并且“*consistently meeting SLO targets*” 。更重要的是，这种提升并非以牺牲 TTFT 或 TBT 为代价，相反，论文多次强调 Drift 在严格 SLO 场景下依然保持稳定的延迟分布。

在结论部分，作者再次回到论文最初提出的系统性问题，指出 Drift 的价值并不在于某一单点优化，而在于其整体架构选择：“*Drift leverages intra-GPU spatial multiplexing to concurrently execute the prefill and decode phases, allowing a in-place and phase-decoupled design without sacrificing KV cache locality*” 。这一表述清晰地概括了 PD-Multiplexing 的本质，即在不引入跨实例通信与缓存迁移的情况下，实现真正 SLO-aware 的资源调度。

从机器学习系统研究的角度来看，Drift 的贡献在于重新定义了 LLM serving 的设计空间。它不再将 prefill 与 decode 视为必须串行或粗粒度并行的阶段，而是通过 GPU 空间复用、细粒度调度与模型感知建模，将二者转化为可以动态共存的系统实体。这一思想对于未来多模型、多 Agent、强实时性的大模型服务系统具有重要的启示意义。

