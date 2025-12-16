### Awesome LLM Serving & Agent Systems Reading

一个围绕 **LLM Serving / Agent 系统** 的论文阅读仓库，当前聚焦于：  
- **Agent / 工作流感知的系统抽象**  
- **多 SLO 场景下的调度与 Serving 框架**  
- **KV / Attention / 内存优化**  
- **语义缓存、知识复用与跨区域工具访问**

所有详细读书笔记位于 `reading/` 目录，对应同名 `.md` 文件。

---

### 目录

- [Agent / 工作流感知的 LLM 系统](#agent--工作流感知的-llm-系统)  
- [多 SLO & 调度 / Serving 框架](#多-slo--调度--serving-框架)  
- [KV / Attention / 内存优化](#kv--attention--内存优化)  
- [语义缓存、知识复用与跨区域工具访问](#语义缓存知识复用与跨区域工具访问)

---

### Agent / 工作流感知的 LLM 系统

- **Parrot: Efficient Serving of LLM-based Applications with Semantic Variable**（`reading/parrot.md`）  
  通过提出 **Semantic Variable** 抽象，把原本藏在 prompt 里的数据流语义显式化，在服务端恢复请求 DAG，做端到端应用级调度、前缀去冗余与算子级优化，实现最高约 11.7× 的应用级加速。

- **MegaAgent: Large-scale Autonomous LLM-based Multi-Agent System**（`reading/MegaAgent.md`）  
  以操作系统为隐喻，把复杂任务映射为进程/线程式多 Agent 层级结构，实现 **无预定义 SOP** 的动态任务分解、并行执行与分层监控，可扩展到数百个 Agent 完成复杂工程/政策制定任务。

- **Dissecting and Benchmarking LLM-based Agents (AgentTaxo)**（`reading/AgentTaxo.md`）  
  从系统视角拆解 LLM agent 设计空间，提出统一的模块化 taxonomy 与评测框架，强调记忆、规划、工具使用等组件的组合权衡，为后续 agent 系统工作提供“共同语言”和基准。

- **Agent Lightning: Train ANY AI Agents with Reinforcement Learning**（`reading/AgentLighting.md`）  
  将任意现有智能体执行抽象为统一 MDP / 轨迹接口，通过 LightningRL 与训练–执行解耦架构，把真实环境交互转化为经验数据，实现面向多框架、多任务的通用 RL 强化。

- **PIE: Prompting with Iterative Execution for Large Language Models**（`reading/pie.md`）  
  将复杂推理拆解为“生成一步 → 执行 → 反馈”的循环，把 LLM 从纯生成模型变成 execution-grounded 推理控制器，自然连接外部执行器与工具。

- **KVFlow: Efficient Prefix Caching for Accelerating LLM-Based Multi-Agent Workflows**（`reading/KVFLow.md`）  
  指出多 Agent 工作流下 LRU 式 KV 驱逐与真实执行顺序严重错配，引入 **Agent Step Graph + workflow-aware eviction + 全覆盖预取**，在 SGLang 上针对 Agent workflow 场景显著提升前缀复用效率和吞吐。

---

### 多 SLO & 调度 / Serving 框架

- **Hermes: Efficient Serving of LLM Applications with Probabilistic Demand Modeling**（`reading/Hermes.md`）  
  把 LLM application 建模为 **Probabilistic Demand Graph (PDGraph)**，通过离线/在线联合估计 demand 分布，并用 **Gittins policy** 做理论最优随机调度与预热决策，使应用完成时间平均与 P95 均可大幅下降（可达 70%+）。

- **AdaServe: Multi-SLO Aware Speculative Decoding for LLM Serving**（`reading/Adaserve.md`）  
  针对多 SLO 场景，将 speculative decoding 目标从“最大解码速度”重构为“**SLO 达成 + token 接受数最大化**”，通过 token tree 理论建模与 SLO-customized speculate-select-verify 流水线，最多可将 SLO 违约次数降低 4.3×、goodput 提升近 2×。

- **Drift / PD-Multiplexing: SLO-Guided LLM Serving with Intra-GPU Spatial Multiplexing**（`reading/PD-Multiplexing.md`）  
  提出 **Prefill–Decode Multiplexing**，在单 GPU 内做空间复用，实现 prefill/decode 的 in-place、phase-decoupled 并行；结合 contention-free 建模与 block-level adaptive gang scheduling，在严格 SLO 约束下仍可获得最高 6.2× / 17.5× 的吞吐提升。

- **JITServe: Just-In-Time Serving for LLM Inference**（`reading/JITServe.md`）  
  把 LLM 请求视为有“信息缺口”的过程，推迟资源绑定到 decode 真正开始（Just-In-Time），利用 prefill/decode 分离与早期解码行为观测，区分长尾请求与延迟敏感请求，在不改模型/算子的前提下降低 p99 延迟（最高约 2.1×）。

- **SpecRouter: Speculative Decoding as a System-level Routing Primitive**（`reading/SpecRouter.md`）  
  将 speculative decoding 从“单请求本地加速”提升为 **系统级路由问题**，通过 runtime acceptance-rate 建模与多 draft/target 组合选择，为每个请求动态选择推测路径，在异构负载下同时提升 goodput 与尾延迟表现。

- **SemuLLM: Improving the End-to-End Efficiency of Offline Inference for Multi-LLM Applications Based on Sampling and Simulation**（`reading/SemuLLM.md`）  
  面向单机多 GPU 的多 LLM 离线推理，基于输出长度分布的 sampling + simulation 成本模型与贪心调度，在多模型计算图上规划执行阶段，端到端加速可达约 1.0–2.4×。

- **TokenCake: Efficient LLM Serving via Token-Level Scheduling**（`reading/tokencake.md`）  
  把调度粒度从“请求”下沉到“token”，通过 token 级批处理与隐式抢占，在保持吞吐的同时显著降低混合负载下的 p99 延迟。

- **Equinox: Holistic Fair Scheduling in Serving Large Language Models**（`reading/Equinox.md`）  
  指出 prefill / decode 资源模式冲突导致单一 token 指标的公平共享失效，提出面向用户与运营方的双计数器 + MoPE 预测专家框架，在多租户场景下实现整体公平与高利用率兼顾的调度。

---

### KV / Attention / 内存优化

- **Ayo: Accelerating LLM Inference with Efficient Attention and KV Management**（`reading/AYO.md`）  
  系统性分析长上下文下 attention 与 KV cache 访问成为主瓶颈，引入 **语义感知 KV 裁剪** 与新的 KV 元数据结构，在不改模型与训练的前提下选择性跳过贡献小的 KV，长上下文场景中端到端延迟可下降约 2.3×。

- **HybridServe: Efficient LLM Inference with Activation Checkpointing and Hybrid Caching**（`reading/HybirdServe.md`）  
  指出基于 host offloading 的方案受限于 PCIe 带宽与 GPU 空转，提出 **Activation Cache + KV–Activation Hybrid Caching**，在激活重构与 KV 保留之间做代价建模与平衡，结合 mini-batch 调度，在单 GPU 上实现对 FlexGen 约 2× 的吞吐提升。

---

### 语义缓存、知识复用与跨区域工具访问

- **CacheBlend: Fast LLM Serving with Cached Knowledge Fusion**（`reading/CacheBlend.md`）  
  不再只缓存 prompt 文本或 KV，而是缓存 **知识片段的中间语义表示（Cached Knowledge Block）**，通过把“被模型理解过的知识”从一次性上下文变成长期资产，在知识密集场景中显著减少重复前向计算，吞吐可达 2.8× 提升。

- **IC-Cache: In-Context Caching for Live LLM Capability Augmentation**（`reading/IC-Cache.md`）  
  将历史请求-响应对从“直接复用答案”重塑为 **in-context 示例**，小模型通过 ICL 复用大模型能力；结合示例选择、bandit 式路由与示例管理，在多模型上同时获得质量提升与 2–3× 吞吐提升，部分任务上小模型甚至可超过大模型。

- **Asteria: Semantic-Aware Cross-Region Caching for Agentic LLM Tool Access**（`reading/Asteria.md`）  
  面向跨地域工具/知识访问的 Agent 系统，引入 **Semantic Element + Semantic Judger + LCFU 策略**，在保证正确性的前提下做跨区域语义缓存与预取，并通过与 Agent LLM 共置的 judger 设计，在不加 GPU 的情况下把吞吐提升到原先的约 3×。


