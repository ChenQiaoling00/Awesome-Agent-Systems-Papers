**《CacheBlend: Fast Large Language Model Serving with Cached Knowledge Fusion》** 

---

本文所研究的问题根植于当前大语言模型服务体系中的一个结构性矛盾：一方面，LLM 在推理过程中高度依赖外部知识与上下文示例以提升回答质量；另一方面，这种依赖使得推理过程频繁涉及冗长的 prompt 拼接与重复计算，从而显著拉高延迟与推理成本。作者在论文中明确指出：“*Large language models are often prompted with substantial amounts of repeated or overlapping information, leading to redundant computation across requests*。”这一判断准确地概括了现代 LLM serving 系统在知识密集型应用中的低效根源。

论文首先从系统层面反思了现有 prompt caching 与 retrieval-augmented generation（RAG）机制的不足。作者指出，传统 prompt cache 往往只能在字符串或 embedding 层面进行匹配，而无法处理“语义部分重叠”的场景，因此“*existing caching mechanisms are either too coarse-grained or too brittle to capture reusable knowledge fragments*”。与此同时，RAG 虽然能够动态引入外部知识，但其代价是引入额外的检索延迟，并且无法避免模型在每次请求中重复“理解”相同的背景信息。

在这一背景下，CacheBlend 提出了一种全新的系统抽象，即**Cached Knowledge Block（CKB）**，将 prompt 中可复用的知识片段从一次性上下文转化为可长期缓存的中间表示。作者对这一抽象的核心动机表述得十分清晰：“*CacheBlend decouples reusable knowledge from transient user queries, enabling knowledge reuse across heterogeneous prompts*。”这一思想在系统层面具有重要突破性，因为它首次将 prompt 内部的语义结构视为可拆分、可重组的缓存对象，而非不可分割的文本序列。

在具体实现上，CacheBlend 并不缓存原始文本或最终生成结果，而是缓存 Transformer 在处理知识片段时产生的中间激活表示。论文明确指出：“*We cache the internal representations produced by the model when encoding knowledge blocks, rather than the surface form of the prompt*。”这一选择在系统设计上极为关键，因为它绕过了自然语言表层多样性带来的匹配困难，使缓存复用建立在模型自身的语义空间之上。

为了实现这一机制，作者将推理过程划分为两个逻辑阶段：知识编码阶段与查询融合阶段。在知识编码阶段，模型对 CKB 进行前向计算并生成中间表示，这一结果被长期保存在缓存中；在查询融合阶段，用户请求仅需与这些缓存表示进行组合，而无需重新编码知识本身。论文将这一过程概括为：“*CacheBlend blends cached knowledge representations with live query representations during inference*”，这也是系统名称的直接来源。

从系统代价模型的角度看，CacheBlend 的优势在于它显著减少了重复的前向计算，尤其是在多请求共享相同知识背景的场景中。作者在性能分析中指出：“*By reusing cached knowledge representations, CacheBlend avoids redundant computation in the lower layers of the model*。”由于 Transformer 的前几层通常占据相当比例的计算开销，这种避免重复计算的策略在高并发场景下带来了显著的吞吐率提升。

然而，论文并未忽视缓存带来的新挑战，尤其是缓存一致性与知识更新问题。作者坦率地指出：“*Cached knowledge may become stale as the underlying information changes*”，并为此提出了一种基于版本号与时间戳的失效机制，用以在保证系统性能的同时维持知识正确性。这种设计体现了作者对真实生产环境中知识动态性的充分考虑。

在工程实现层面，CacheBlend 被集成进现有的 LLM serving 框架中，并通过对 Transformer 执行图的轻量级修改实现知识表示的插拔式融合。论文强调：“*Our implementation requires no model retraining and introduces minimal changes to existing inference pipelines*”，这一点对于系统研究而言尤为重要，因为它显著降低了技术迁移与工业部署的成本。

实验评估部分系统性地验证了 CacheBlend 的有效性。在多知识问答与文档理解任务中，CacheBlend 在保持几乎相同生成质量的前提下，实现了显著的性能提升。作者报告称：“*CacheBlend improves throughput by up to 2.8× compared to standard prompt-based serving*”，并且在高并发负载下延迟分布更加稳定。更重要的是，论文通过消融实验证明，缓存粒度越接近模型内部语义结构，系统收益越明显，这一结论为后续研究提供了清晰的设计指引。

从更宏观的视角来看，CacheBlend 的核心贡献在于它**重新定义了 LLM serving 系统中“缓存”的语义层级**。不同于传统系统缓存字节、token 或 KV cache，CacheBlend 将缓存对象提升至“模型已理解的知识表示”这一层面。正如作者在结论中所言：“*CacheBlend shows that caching at the semantic representation level can fundamentally change the efficiency frontier of LLM serving*”。这一观点不仅对当前的推理系统优化具有现实意义，也为未来构建知识密集型、低成本的大模型服务架构提供了重要理论基础。

总体而言，这篇论文展示了一种将模型语义结构与系统缓存机制深度融合的设计范式，其价值并不局限于具体性能提升，而在于为 LLM serving 系统提供了一种全新的抽象视角，即将“理解过的知识”视为可复用的系统资产。这一思想在大模型应用持续规模化的背景下，具有长期而深远的研究意义。
