### IC-Cache：通过 In-Context Caching 实现高效大模型在线服务的系统性研究

近年来，大语言模型（LLM）的在线部署面临着一个日益突出的系统性矛盾：一方面，用户对响应质量的期望不断逼近甚至超过最先进的大模型能力；另一方面，推理成本、延迟和算力供给的约束使得“始终使用最大模型”在现实系统中不可持续。IC-Cache 正是在这一背景下提出，其核心贡献在于重新思考“历史请求”在在线 LLM 服务中的角色，并将其从传统的语义缓存或 KV 缓存对象，提升为一种**可用于实时能力增强（live capability augmentation）的系统资源**。

论文在引言中明确指出其基本立场：“Rather than risking off-topic responses, we argue that historical request-response pairs can be repurposed as in-context examples, prepended to new requests to enable live LLM capability augmentation.” 这一表述清晰地揭示了 IC-Cache 与传统 semantic caching 的根本区别：历史响应不再被视为“可直接复用的答案”，而是作为**示例（demonstrations）**参与新的推理过程，从而利用大模型已生成的高质量响应，去引导小模型在上下文中进行模仿与泛化。

从系统角度看，这一转变极具深意。论文通过对真实数据集的统计分析指出，在线 LLM 服务中请求之间存在广泛的语义相似性，“more than 70% of the requests have at least one other request with a cosine similarity greater than 0.8”。然而，作者同时强调，直接基于相似度返回缓存结果会严重损害质量，“if we select the most similar request and return its cached response, the win rate compared to generating a response using the same model drops from 50% to 18%”。这一定量结果为 IC-Cache 的设计提供了关键动机：相似性是机会，但“直接复用”是错误的利用方式。

IC-Cache 的系统设计建立在 in-context learning（ICL）的理论与实践基础之上。论文明确指出，小模型在高质量示例的引导下，不仅可以模仿输出格式，还能部分复现大模型的推理路径：“This augmentation allows smaller models to mirror not only surface-level answer patterns but also the reasoning trajectories of larger models.” 这一观察使 IC-Cache 的目标不再局限于系统层面的吞吐或延迟优化，而是直接介入了**质量—效率权衡曲线**的塑形。

在整体架构上，IC-Cache 被设计为位于现有 LLM serving 系统之上的一层增强模块。作者在概述中写道：“Extending the prevalent semantic caching architecture in today’s LLM deployments, we introduce IC-Cache, an in-context caching LLM serving system.” 该系统由三个高度协同的核心组件构成：Example Selector、Request Router 和 Example Manager。它们共同支撑了 IC-Cache 在在线环境中的自适应行为。

Example Selector 负责从历史请求中挑选“高效用示例”。论文强调，示例选择不能仅基于语义相似性，而必须综合考虑示例质量、多样性以及目标模型的能力边界。这一判断源于作者对随机示例的对照实验结果：图 4(a) 显示，随机示例会显著拉低模型表现，而精心选择的 in-context 示例则可以带来显著质量提升。正如论文所言，“small LLMs with well-selected in-context examples can significantly improve response quality, while random examples degrade performance due to distractions”。

Request Router 是 IC-Cache 在系统层面最具“智能调度”意味的组件。其核心任务是在多个模型之间动态路由请求，在质量、延迟与系统负载之间寻找最优平衡点。论文采用多臂老虎机（MAB）模型来实现这一目标，并指出该设计天然具备应对分布漂移的能力：“Unlike a static classifier that would degrade as the query distribution drifts from its training data, the bandit model continuously learns from recent requests.” 这一点在现实生产环境中尤为重要，因为用户兴趣与请求模式本身就是非平稳的。

Example Manager 则承担着长期系统演化的责任。它不仅管理示例缓存的生命周期，还会通过异步重放请求来持续提升示例质量。论文明确指出，其淘汰策略并非简单的 LRU，而是“aware of the cost and time to live of each query and response pair”，并通过带衰减因子的效用估计，确保缓存内容始终贴合当前请求分布。

在实验评估部分，IC-Cache 的系统价值被多维度地量化。作者展示了在 Gemini、Gemma、Qwen 和 DeepSeek 等多个模型家族上的一致收益。其中一个尤为引人注目的结果是，小模型在 IC-Cache 的加持下，能够在部分数据集上超越大模型：“on certain datasets, IC-Cache enables smaller models to achieve win rates exceeding 50%, showing that with examples, they can outperform larger models.” 这一结论在传统“模型规模决定上限”的认知框架中具有明显的颠覆性。

从系统效率角度看，IC-Cache 不仅提升质量，还显著改善了成本与吞吐表现。论文报告称，在 Alpaca 数据集上，“it achieves a 2.8× throughput improvement with no quality degradation”，而在 Gemma-2-2B 对比 Gemma-2-27B 的实验中，P50 延迟降低了 75–83%。这些结果共同表明，IC-Cache 并非通过牺牲延迟换取质量，而是在两者之间创造了新的 Pareto 前沿。

更进一步，论文将 IC-Cache 与 RAG 以及监督微调（SFT）进行了系统比较。作者发现，尽管 RAG 和 SFT 都能在一定程度上提升质量，但 IC-Cache 在在线适应性和跨域泛化方面表现更优。正如文中所述：“IC-Cache’s live LLM capability augmentation allows the model to leverage information from the larger model without modifying its own weights, adapting to new domains while preserving its original knowledge.” 这一特性使 IC-Cache 在快速变化的在线环境中具备显著优势。

综上所述，IC-Cache 的核心贡献并不局限于某一个具体优化技巧，而在于提出并验证了一种新的系统范式：将历史请求视为一种可持续演化的、可被调度和管理的“能力资源”，并通过 in-context learning 将其转化为实时质量提升的手段。从 MLSys 的角度看，该工作成功地将模型能力、在线学习与系统调度三者紧密耦合，为未来大模型服务系统的设计提供了一个极具启发性的方向。
