# Awesome Modern Reinforcement Learning

**155 curated papers** · **2015–2026** · [Interactive Paper Explorer & BibTeX](https://yedeheng.github.io/Awesome-Modern-RL/) · [Taxonomy](#taxonomy-overview) · [Reading List](#curated-reading-list) · [BibTeX](papers/modern_rl.bib) · [CSV](papers/papers_catalog.csv) · [CC BY 4.0](LICENSE)

---

## Overview

A curated taxonomy and reading list of modern reinforcement learning organized along three structural axes: **Prior Competence**, **Evaluator Fidelity**, and **Transition Access**. Algorithmic primitives such as Monte Carlo tree search (MCTS), value estimation, clipped policy ratios, offline conservatism, and self-play recur across game self-play, world models, offline RL, preference post-training, verifiable-reward reasoning, and interactive agents, yet their operating assumptions shift substantially across domains. This repository groups 155 primary papers (2015–2026) into overlapping technical regimes, paired with synchronized BibTeX and CSV catalogs.

<p align="center" id="taxonomy-overview">
  <img src="assets/modern_rl_taxonomy.png" alt="Methodological lineages versus cross-era functional analogies across four overlapping eras of modern reinforcement learning" width="100%" />
</p>
<p align="center">
  <em><strong>Taxonomy Overview.</strong> Methodological lineages (solid arrows) versus cross-era functional analogies (dashed arrows) across four overlapping regimes of modern reinforcement learning.</em>
</p>

---

## Core Conceptual Summary

Grouping systems by algorithmic family alone obscures why identical update rules succeed in one domain and stall in another. The table below places four overlapping regimes into a shared optimization frame, comparing where the **prior**, **evaluator**, and **transitions** come from and which assumption breaks at each boundary.

| Era | Prior Competence | Evaluator Fidelity | Transition Access | Signature Methods | Primary Failure Boundary |
|---|---|---|---|---|---|
| **Era I (2016–2018)**<br>Self-Play & Deep RL Foundations | Human demonstrations (AlphaGo) or none beyond game rules (AlphaGo Zero) | Exact terminal game win/loss, MCTS visit counts, or fixed arcade scores | Exact, cheap, resettable board or arcade simulator | AlphaGo, AlphaGo Zero, AlphaZero, ExIt, A3C, PPO, Rainbow, RND | Confined to exact deterministic simulators; intrinsic exploration proxies can decouple from task success |
| **Era II (2018–2022)**<br>Large-Scale RL, World Models & Offline RL | Task-specific neural encoders; in offline RL, a logged behavior distribution | Designed/shaped rewards, learned dynamics predictions, or observed returns | Distributed online simulation, learned latent imagination, or static logged datasets | SAC, TD3, IMPALA, Dual-Clip PPO, Dreamer, MuZero, CQL, IQL, Decision Transformer | Compounding world-model rollout bias; out-of-support extrapolation in offline backups; multi-agent non-stationarity |
| **Era III (2020–2023)**<br>Preference Post-Training (RLHF & Direct Alignment) | Broad web-scale pretrained language policy + supervised reference policy | Learned preference reward models ($r_\phi$) from human or AI comparisons | Autoregressive token-prefix transitions (plus browser tool steps in WebGPT) | InstructGPT, Constitutional AI, RLAIF, DPO, Online/Iterative Alignment | Reward-model Goodhart overoptimization under sustained KL pressure; offline preference distribution shift |
| **Era IV (2023–Present)**<br>Verifiable-Reward RL for Reasoning & Interactive Agents | Broad pretrained language/multimodal policy + recipe-dependent cold-start SFT | Programmatic verifiers, unit tests, process reward models (PRMs), or task checkers | Generated reasoning traces or live multi-turn web/code POMDP trajectories | RLTF, DeepSeekMath/GRPO, DeepSeek-R1, DAPO, EntroPIC, Search-R1, ProAct, OpenWebRL | Narrow verifier coverage; sparse credit and long-horizon entropy/rollout collapse; elicitation vs. new capability (`pass@k`) |

---

## Quick Navigation

| Section | Focus | Papers |
|---|---|---:|
| [Foundational Context & Surveys](#foundational-context--surveys) | Pre-2016 baselines (DQN, TRPO) and prior RL / RLHF surveys | 5 |
| [Era I (2016–2018): Self-Play & Deep RL Foundations](#era-i-20162018-self-play--deep-rl-foundations) | MCTS self-play, policy gradients, distributional RL, intrinsic exploration | 19 |
| [Era II (2018–2022): Large-Scale RL, World Models & Offline RL](#era-ii-20182022-large-scale-rl-world-models--offline-rl) | Off-policy control, distributed MARL, world models, offline RL | 62 |
| [Era III (2020–2023): Preference Post-Training (RLHF & Direct Alignment)](#era-iii-20202023-preference-post-training-rlhf--direct-alignment) | Reward modeling, KL-anchored RLHF, reward hacking, DPO | 15 |
| [Era IV (2023–Present): Verifiable-Reward RL for Reasoning & Interactive Agents](#era-iv-2023present-verifiable-reward-rl-for-reasoning--interactive-agents) | Verifiers, PRMs, GRPO/RLVR, test-time scaling, web and code agents | 31 |
| [Real-World Applications Outside Games & Text](#real-world-applications-outside-games--text) | Robotics/VLA, traffic, finance, chip placement, clinical care, geometry | 14 |
| [Frontier & Open Problems](#frontier--open-problems) | `pass@k` elicitation, entropy control, implicit curriculum, RLVR theory | 9 |
| **Total** | **2015–2026 primary literature** | **155** |

Utilities: [Open-Source RL Frameworks](#open-source-rl-frameworks) · [Data & BibTeX](#data--bibtex) · [Contributing](#contributing) · [Citation](#citation) · [License](#license)

---

## Curated Reading List

All 155 entries are synchronized across `README.md`, [`papers/papers_catalog.csv`](papers/papers_catalog.csv), and [`papers/modern_rl.bib`](papers/modern_rl.bib). Within each section, papers are ordered chronologically by publication year and alphabetically by title.

### Foundational Context & Surveys

*Pre-2016 baseline contrasts (DQN, TRPO) and prior surveys covering deep RL algorithmic families, offline RL, and preference-based RLHF.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2015 | Human-Level Control through Deep Reinforcement Learning | Volodymyr Mnih et al. | Nature | [DOI:10.1038/nature14236](https://doi.org/10.1038/nature14236) |
| 2015 | Trust Region Policy Optimization | John Schulman et al. | ICML | [PMLR](https://proceedings.mlr.press/v37/schulman15.html) |
| 2017 | Deep Reinforcement Learning: A Brief Survey | Kai Arulkumaran et al. | IEEE Signal Processing Magazine | [DOI:10.1109/MSP.2017.2743240](https://doi.org/10.1109/MSP.2017.2743240) |
| 2020 | Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems | Sergey Levine et al. | arXiv | [arXiv:2005.01643](https://arxiv.org/abs/2005.01643) |
| 2025 | A Survey of Reinforcement Learning from Human Feedback | Timo Kaufmann et al. | TMLR | [arXiv:2312.14925](https://arxiv.org/abs/2312.14925) |

### Era I (2016–2018): Self-Play & Deep RL Foundations

*Exact-simulator MCTS self-play, expert iteration, asynchronous and clipped policy gradients, distributional value estimation, and intrinsic exploration.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2016 | Asynchronous Methods for Deep Reinforcement Learning | Volodymyr Mnih et al. | ICML | [arXiv:1602.01783](https://arxiv.org/abs/1602.01783) |
| 2016 | Deep Exploration via Bootstrapped DQN | Ian Osband et al. | NeurIPS | [arXiv:1602.04621](https://arxiv.org/abs/1602.04621) |
| 2016 | High-Dimensional Continuous Control Using Generalized Advantage Estimation | John Schulman et al. | ICLR | [arXiv:1506.02438](https://arxiv.org/abs/1506.02438) |
| 2016 | Mastering the Game of Go with Deep Neural Networks and Tree Search | David Silver et al. | Nature | [DOI:10.1038/nature16961](https://doi.org/10.1038/nature16961) |
| 2017 | A Distributional Perspective on Reinforcement Learning | Marc G. Bellemare et al. | ICML | [arXiv:1707.06887](https://arxiv.org/abs/1707.06887) |
| 2017 | Curiosity-driven Exploration by Self-supervised Prediction | Deepak Pathak et al. | ICML | [arXiv:1705.05363](https://arxiv.org/abs/1705.05363) |
| 2017 | Hindsight Experience Replay | Marcin Andrychowicz et al. | NeurIPS | [arXiv:1707.01495](https://arxiv.org/abs/1707.01495) |
| 2017 | Mastering the Game of Go without Human Knowledge | David Silver et al. | Nature | [DOI:10.1038/nature24270](https://doi.org/10.1038/nature24270) |
| 2017 | Proximal Policy Optimization Algorithms | John Schulman et al. | arXiv | [arXiv:1707.06347](https://arxiv.org/abs/1707.06347) |
| 2017 | Thinking Fast and Slow with Deep Learning and Tree Search | Thomas Anthony et al. | NeurIPS | [arXiv:1705.08439](https://arxiv.org/abs/1705.08439) |
| 2018 | A General Reinforcement Learning Algorithm that Masters Chess, Shogi, and Go through Self-Play | David Silver et al. | Science | [DOI:10.1126/science.aar6404](https://doi.org/10.1126/science.aar6404) |
| 2018 | Deep Reinforcement Learning that Matters | Peter Henderson et al. | AAAI | [arXiv:1709.06560](https://arxiv.org/abs/1709.06560) |
| 2018 | Distributional Reinforcement Learning with Quantile Regression | Will Dabney et al. | AAAI | [arXiv:1710.10044](https://arxiv.org/abs/1710.10044) |
| 2018 | Implicit Quantile Networks for Distributional Reinforcement Learning | Will Dabney et al. | ICML | [arXiv:1806.06923](https://arxiv.org/abs/1806.06923) |
| 2018 | Noisy Networks for Exploration | Meire Fortunato et al. | ICLR | [arXiv:1706.10295](https://arxiv.org/abs/1706.10295) |
| 2018 | Rainbow: Combining Improvements in Deep Reinforcement Learning | Matteo Hessel et al. | AAAI | [arXiv:1710.02298](https://arxiv.org/abs/1710.02298) |
| 2019 | Exploration by Random Network Distillation | Yuri Burda et al. | ICLR | [arXiv:1810.12894](https://arxiv.org/abs/1810.12894) |
| 2019 | Go-Explore: a New Approach for Hard-Exploration Problems | Adrien Ecoffet et al. | arXiv | [arXiv:1901.10995](https://arxiv.org/abs/1901.10995) |
| 2020 | Never Give Up: Learning Directed Exploration Strategies | Adrià Puigdomènech Badia et al. | ICLR | [arXiv:2002.06038](https://arxiv.org/abs/2002.06038) |

### Era II (2018–2022): Large-Scale RL, World Models & Offline RL

*Off-policy actor–critics, distributed multi-agent self-play, sim-to-real transfer, learned latent world models, fixed-dataset offline conservatism, hierarchy, and engineering infrastructure.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2016 | Continuous Control with Deep Reinforcement Learning | Timothy P. Lillicrap et al. | ICLR | [arXiv:1509.02971](https://arxiv.org/abs/1509.02971) |
| 2016 | Generative Adversarial Imitation Learning | Jonathan Ho & Stefano Ermon | NeurIPS | [arXiv:1606.03476](https://arxiv.org/abs/1606.03476) |
| 2016 | RL²: Fast Reinforcement Learning via Slow Reinforcement Learning | Yan Duan et al. | arXiv | [arXiv:1611.02779](https://arxiv.org/abs/1611.02779) |
| 2017 | FeUdal Networks for Hierarchical Reinforcement Learning | Alexander Sasha Vezhnevets et al. | ICML | [arXiv:1703.01161](https://arxiv.org/abs/1703.01161) |
| 2017 | Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks | Chelsea Finn et al. | ICML | [arXiv:1703.03400](https://arxiv.org/abs/1703.03400) |
| 2017 | Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments | Ryan Lowe et al. | NeurIPS | [arXiv:1706.02275](https://arxiv.org/abs/1706.02275) |
| 2017 | The Option-Critic Architecture | Pierre-Luc Bacon et al. | AAAI | [arXiv:1609.05140](https://arxiv.org/abs/1609.05140) |
| 2018 | Addressing Function Approximation Error in Actor–Critic Methods | Scott Fujimoto et al. | ICML | [arXiv:1802.09477](https://arxiv.org/abs/1802.09477) |
| 2018 | Counterfactual Multi-Agent Policy Gradients | Jakob Foerster et al. | AAAI | [arXiv:1705.08926](https://arxiv.org/abs/1705.08926) |
| 2018 | Data-Efficient Hierarchical Reinforcement Learning | Ofir Nachum et al. | NeurIPS | [arXiv:1805.08296](https://arxiv.org/abs/1805.08296) |
| 2018 | Deep Reinforcement Learning in a Handful of Trials Using Probabilistic Dynamics Models | Kurtland Chua et al. | NeurIPS | [arXiv:1805.12114](https://arxiv.org/abs/1805.12114) |
| 2018 | Distributed Prioritized Experience Replay | Dan Horgan et al. | ICLR | [arXiv:1803.00933](https://arxiv.org/abs/1803.00933) |
| 2018 | IMPALA: Scalable Distributed Deep-RL with Importance Weighted Actor-Learner Architectures | Lasse Espeholt et al. | ICML | [arXiv:1802.01561](https://arxiv.org/abs/1802.01561) |
| 2018 | QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning | Tabish Rashid et al. | ICML | [arXiv:1803.11485](https://arxiv.org/abs/1803.11485) |
| 2018 | Sim-to-Real: Learning Agile Locomotion for Quadruped Robots | Jie Tan et al. | RSS | [arXiv:1804.10332](https://arxiv.org/abs/1804.10332) |
| 2018 | Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor | Tuomas Haarnoja et al. | ICML | [arXiv:1801.01290](https://arxiv.org/abs/1801.01290) |
| 2018 | Value-Decomposition Networks For Cooperative Multi-Agent Learning | Peter Sunehag et al. | AAMAS | [arXiv:1706.05296](https://arxiv.org/abs/1706.05296) |
| 2018 | World Models | David Ha & Jürgen Schmidhuber | arXiv | [arXiv:1803.10122](https://arxiv.org/abs/1803.10122) |
| 2019 | Behavior Regularized Offline Reinforcement Learning | Yifan Wu et al. | arXiv | [arXiv:1911.11361](https://arxiv.org/abs/1911.11361) |
| 2019 | Benchmarking Batch Deep Reinforcement Learning Algorithms | Scott Fujimoto et al. | arXiv | [arXiv:1910.01708](https://arxiv.org/abs/1910.01708) |
| 2019 | Dota 2 with Large Scale Deep Reinforcement Learning | OpenAI et al. | arXiv | [arXiv:1912.06680](https://arxiv.org/abs/1912.06680) |
| 2019 | Grandmaster Level in StarCraft II Using Multi-Agent Reinforcement Learning | Oriol Vinyals et al. | Nature | [DOI:10.1038/s41586-019-1724-z](https://doi.org/10.1038/s41586-019-1724-z) |
| 2019 | Learning Agile and Dynamic Motor Skills for Legged Robots | Jemin Hwangbo et al. | Science Robotics | [arXiv:1901.08652](https://arxiv.org/abs/1901.08652) |
| 2019 | Learning Latent Dynamics for Planning from Pixels | Danijar Hafner et al. | ICML | [arXiv:1811.04551](https://arxiv.org/abs/1811.04551) |
| 2019 | Learning to Control Self-Assembling Morphologies: A Study of Generalization via Modularity | Deepak Pathak et al. | NeurIPS | [arXiv:1902.05546](https://arxiv.org/abs/1902.05546) |
| 2019 | Off-Policy Deep Reinforcement Learning without Exploration | Scott Fujimoto et al. | ICML | [arXiv:1812.02900](https://arxiv.org/abs/1812.02900) |
| 2019 | Quantifying Generalization in Reinforcement Learning | Karl Cobbe et al. | ICML | [PMLR](https://proceedings.mlr.press/v97/cobbe19a.html) |
| 2019 | Solving Rubik's Cube with a Robot Hand | OpenAI et al. | arXiv | [arXiv:1910.07113](https://arxiv.org/abs/1910.07113) |
| 2019 | The StarCraft Multi-Agent Challenge | Mikayel Samvelyan et al. | AAMAS | [arXiv:1902.04043](https://arxiv.org/abs/1902.04043) |
| 2019 | When to Trust Your Model: Model-Based Policy Optimization | Michael Janner et al. | NeurIPS | [arXiv:1906.08253](https://arxiv.org/abs/1906.08253) |
| 2020 | AWAC: Accelerating Online Reinforcement Learning with Offline Datasets | Ashvin Nair et al. | arXiv | [arXiv:2006.09359](https://arxiv.org/abs/2006.09359) |
| 2020 | Conservative Q-Learning for Offline Reinforcement Learning | Aviral Kumar et al. | NeurIPS | [arXiv:2006.04779](https://arxiv.org/abs/2006.04779) |
| 2020 | D4RL: Datasets for Deep Data-Driven Reinforcement Learning | Justin Fu et al. | arXiv | [arXiv:2004.07219](https://arxiv.org/abs/2004.07219) |
| 2020 | Dream to Control: Learning Behaviors by Latent Imagination | Danijar Hafner et al. | ICLR | [arXiv:1912.01603](https://arxiv.org/abs/1912.01603) |
| 2020 | Emergent Tool Use From Multi-Agent Autocurricula | Bowen Baker et al. | ICLR | [arXiv:1909.07528](https://arxiv.org/abs/1909.07528) |
| 2020 | Implementation Matters in Deep Policy Gradients: A Case Study on PPO and TRPO | Logan Engstrom et al. | ICLR | [arXiv:2005.12729](https://arxiv.org/abs/2005.12729) |
| 2020 | Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model | Julian Schrittwieser et al. | Nature | [arXiv:1911.08265](https://arxiv.org/abs/1911.08265) |
| 2020 | Mastering Complex Control in MOBA Games with Deep Reinforcement Learning | Deheng Ye et al. | AAAI | [arXiv:1912.09729](https://arxiv.org/abs/1912.09729) |
| 2020 | MOPO: Model-based Offline Policy Optimization | Tianhe Yu et al. | NeurIPS | [arXiv:2005.13239](https://arxiv.org/abs/2005.13239) |
| 2020 | MOReL: Model-Based Offline Reinforcement Learning | Rahul Kidambi et al. | NeurIPS | [arXiv:2005.05951](https://arxiv.org/abs/2005.05951) |
| 2020 | Sample Factory: Egocentric 3D Control from Pixels at 100000 FPS with Asynchronous Reinforcement Learning | Aleksei Petrenko et al. | ICML | [arXiv:2006.11751](https://arxiv.org/abs/2006.11751) |
| 2020 | Towards Playing Full MOBA Games with Deep Reinforcement Learning | Deheng Ye et al. | NeurIPS | [arXiv:2011.12692](https://arxiv.org/abs/2011.12692) |
| 2021 | A Minimalist Approach to Offline Reinforcement Learning | Scott Fujimoto & Shixiang Shane Gu | NeurIPS | [arXiv:2106.06860](https://arxiv.org/abs/2106.06860) |
| 2021 | Decision Transformer: Reinforcement Learning via Sequence Modeling | Lili Chen et al. | NeurIPS | [arXiv:2106.01345](https://arxiv.org/abs/2106.01345) |
| 2021 | IQ-Learn: Inverse soft-Q Learning for Imitation | Divyansh Garg et al. | NeurIPS | [arXiv:2106.12142](https://arxiv.org/abs/2106.12142) |
| 2021 | Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning | Viktor Makoviychuk et al. | NeurIPS Datasets & Benchmarks | [arXiv:2108.10470](https://arxiv.org/abs/2108.10470) |
| 2021 | Mastering Atari Games with Limited Data | Weirui Ye et al. | NeurIPS | [arXiv:2111.00210](https://arxiv.org/abs/2111.00210) |
| 2021 | Mastering Atari with Discrete World Models | Danijar Hafner et al. | ICLR | [arXiv:2010.02193](https://arxiv.org/abs/2010.02193) |
| 2021 | Offline Reinforcement Learning as One Big Sequence Modeling Problem | Michael Janner et al. | NeurIPS | [arXiv:2106.02039](https://arxiv.org/abs/2106.02039) |
| 2021 | Phasic Policy Gradient | Karl Cobbe et al. | ICML | [arXiv:2009.04416](https://arxiv.org/abs/2009.04416) |
| 2021 | What Matters In On-Policy Reinforcement Learning? A Large-Scale Empirical Study | Marcin Andrychowicz et al. | ICLR | [arXiv:2006.05990](https://arxiv.org/abs/2006.05990) |
| 2022 | A Generalist Agent | Scott Reed et al. | TMLR | [arXiv:2205.06175](https://arxiv.org/abs/2205.06175) |
| 2022 | CleanRL: High-quality Single-file Implementations of Deep Reinforcement Learning Algorithms | Shengyi Huang et al. | JMLR | [arXiv:2111.08819](https://arxiv.org/abs/2111.08819) |
| 2022 | Human-level play in the game of Diplomacy by combining language models with strategic reasoning | Meta Fundamental AI Research Diplomacy Team (FAIR) et al. | Science | [DOI:10.1126/science.ade9097](https://doi.org/10.1126/science.ade9097) |
| 2022 | JueWu-MC: Playing Minecraft with Sample-Efficient Hierarchical Reinforcement Learning | Zichuan Lin et al. | IJCAI | [arXiv:2112.04907](https://arxiv.org/abs/2112.04907) |
| 2022 | Offline Reinforcement Learning with Implicit Q-Learning | Ilya Kostrikov et al. | ICLR | [arXiv:2110.06169](https://arxiv.org/abs/2110.06169) |
| 2022 | The Surprising Effectiveness of PPO in Cooperative, Multi-Agent Games | Chao Yu et al. | NeurIPS | [arXiv:2103.01955](https://arxiv.org/abs/2103.01955) |
| 2022 | TransDreamer: Reinforcement Learning with Transformer World Models | Chang Chen et al. | arXiv | [arXiv:2202.09481](https://arxiv.org/abs/2202.09481) |
| 2023 | Mastering the Game of No-Press Diplomacy via Human-Regularized Reinforcement Learning and Planning | Anton Bakhtin et al. | ICLR | [arXiv:2210.05492](https://arxiv.org/abs/2210.05492) |
| 2024 | Diffusion for World Modeling: Visual Details Matter in Atari | Eloi Alonso et al. | NeurIPS | [arXiv:2405.12399](https://arxiv.org/abs/2405.12399) |
| 2024 | TD-MPC2: Scalable, Robust World Models for Continuous Control | Nicklas Hansen et al. | ICLR | [arXiv:2310.16828](https://arxiv.org/abs/2310.16828) |
| 2025 | Mastering Diverse Control Tasks through World Models | Danijar Hafner et al. | Nature | [DOI:10.1038/s41586-025-08744-2](https://doi.org/10.1038/s41586-025-08744-2) |

### Era III (2020–2023): Preference Post-Training (RLHF & Direct Alignment)

*Human and AI preference reward modeling, KL-anchored policy post-training, reward-model Goodhart overoptimization, and offline direct preference alignment.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2017 | Deep Reinforcement Learning from Human Preferences | Paul F. Christiano et al. | NeurIPS | [arXiv:1706.03741](https://arxiv.org/abs/1706.03741) |
| 2019 | Fine-Tuning Language Models from Human Preferences | Daniel M. Ziegler et al. | arXiv | [arXiv:1909.08593](https://arxiv.org/abs/1909.08593) |
| 2020 | Learning to Summarize from Human Feedback | Nisan Stiennon et al. | NeurIPS | [arXiv:2009.01325](https://arxiv.org/abs/2009.01325) |
| 2021 | WebGPT: Browser-Assisted Question-Answering with Human Feedback | Reiichiro Nakano et al. | arXiv | [arXiv:2112.09332](https://arxiv.org/abs/2112.09332) |
| 2022 | Constitutional AI: Harmlessness from AI Feedback | Yuntao Bai et al. | arXiv | [arXiv:2212.08073](https://arxiv.org/abs/2212.08073) |
| 2022 | Defining and Characterizing Reward Hacking | Joar Skalse et al. | NeurIPS | [arXiv:2209.13085](https://arxiv.org/abs/2209.13085) |
| 2022 | Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback | Yuntao Bai et al. | arXiv | [arXiv:2204.05862](https://arxiv.org/abs/2204.05862) |
| 2022 | Training Language Models to Follow Instructions with Human Feedback | Long Ouyang et al. | NeurIPS | [arXiv:2203.02155](https://arxiv.org/abs/2203.02155) |
| 2023 | Direct Preference Optimization: Your Language Model is Secretly a Reward Model | Rafael Rafailov et al. | NeurIPS | [arXiv:2305.18290](https://arxiv.org/abs/2305.18290) |
| 2023 | Scaling Laws for Reward Model Overoptimization | Leo Gao et al. | ICML | [arXiv:2210.10760](https://arxiv.org/abs/2210.10760) |
| 2024 | Is DPO Superior to PPO for LLM Alignment? A Comprehensive Study | Shusheng Xu et al. | ICML | [arXiv:2404.10719](https://arxiv.org/abs/2404.10719) |
| 2024 | RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback | Harrison Lee et al. | ICML | [arXiv:2309.00267](https://arxiv.org/abs/2309.00267) |
| 2024 | Self-Rewarding Language Models | Weizhe Yuan et al. | ICML | [arXiv:2401.10020](https://arxiv.org/abs/2401.10020) |
| 2024 | Tulu 3: Pushing Frontiers in Open Language Model Post-Training | Nathan Lambert et al. | arXiv | [arXiv:2411.15124](https://arxiv.org/abs/2411.15124) |
| 2024 | Understanding the performance gap between online and offline alignment algorithms | Yunhao Tang et al. | arXiv | [arXiv:2405.08448](https://arxiv.org/abs/2405.08448) |

### Era IV (2023–Present): Verifiable-Reward RL for Reasoning & Interactive Agents

*Programmatic verifiers, process reward models, critic-free group-relative policy gradients (RLVR), test-time compute scaling, interactive tool/web POMDP agents, and generative world models.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2022 | Solving Math Word Problems with Process- and Outcome-Based Feedback | Jonathan Uesato et al. | arXiv | [arXiv:2211.14275](https://arxiv.org/abs/2211.14275) |
| 2022 | STaR: Bootstrapping Reasoning With Reasoning | Eric Zelikman et al. | NeurIPS | [arXiv:2203.14465](https://arxiv.org/abs/2203.14465) |
| 2023 | ReAct: Synergizing Reasoning and Acting in Language Models | Shunyu Yao et al. | ICLR | [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) |
| 2023 | RLTF: Reinforcement Learning from Unit Test Feedback | Jiate Liu et al. | TMLR | [arXiv:2307.04349](https://arxiv.org/abs/2307.04349) |
| 2023 | Self-Consistency Improves Chain of Thought Reasoning in Language Models | Xuezhi Wang et al. | ICLR | [arXiv:2203.11171](https://arxiv.org/abs/2203.11171) |
| 2023 | Toolformer: Language Models Can Teach Themselves to Use Tools | Timo Schick et al. | NeurIPS | [arXiv:2302.04761](https://arxiv.org/abs/2302.04761) |
| 2024 | AgentBench: Evaluating LLMs as Agents | Xiao Liu et al. | ICLR | [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) |
| 2024 | DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models | Zhihong Shao et al. | arXiv | [arXiv:2402.03300](https://arxiv.org/abs/2402.03300) |
| 2024 | Genie: Generative Interactive Environments | Jake Bruce et al. | ICML | [arXiv:2402.15391](https://arxiv.org/abs/2402.15391) |
| 2024 | Learning to Reason with LLMs | OpenAI | OpenAI | [OpenAI](https://openai.com/index/learning-to-reason-with-llms/) |
| 2024 | Let's Verify Step by Step | Hunter Lightman et al. | ICLR | [arXiv:2305.20050](https://arxiv.org/abs/2305.20050) |
| 2024 | Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations | Peiyi Wang et al. | ACL | [arXiv:2312.08935](https://arxiv.org/abs/2312.08935) |
| 2024 | More Agents Is All You Need | Junyou Li et al. | TMLR | [arXiv:2402.05120](https://arxiv.org/abs/2402.05120) |
| 2024 | OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments | Tianbao Xie et al. | NeurIPS | [arXiv:2404.07972](https://arxiv.org/abs/2404.07972) |
| 2024 | SWE-bench: Can Language Models Resolve Real-World GitHub Issues? | Carlos E. Jimenez et al. | ICLR | [arXiv:2310.06770](https://arxiv.org/abs/2310.06770) |
| 2024 | WebArena: A Realistic Web Environment for Building Autonomous Agents | Shuyan Zhou et al. | ICLR | [arXiv:2307.13854](https://arxiv.org/abs/2307.13854) |
| 2025 | Absolute Zero: Reinforced Self-play Reasoning with Zero Data | Andrew Zhao et al. | arXiv | [arXiv:2505.03335](https://arxiv.org/abs/2505.03335) |
| 2025 | DAPO: An Open-Source LLM Reinforcement Learning System at Scale | Qiying Yu et al. | arXiv | [arXiv:2503.14476](https://arxiv.org/abs/2503.14476) |
| 2025 | DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning | DeepSeek-AI et al. | Nature | [DOI:10.1038/s41586-025-09422-z](https://doi.org/10.1038/s41586-025-09422-z) |
| 2025 | Kimi k1.5: Scaling Reinforcement Learning with LLMs | Kimi Team et al. | arXiv | [arXiv:2501.12599](https://arxiv.org/abs/2501.12599) |
| 2025 | R1-Searcher: Incentivizing the Search Capability in LLMs via Reinforcement Learning | Huatong Song et al. | arXiv | [arXiv:2503.05592](https://arxiv.org/abs/2503.05592) |
| 2025 | s1: Simple Test-Time Scaling | Niklas Muennighoff et al. | arXiv | [arXiv:2501.19393](https://arxiv.org/abs/2501.19393) |
| 2025 | Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning | Bowen Jin et al. | arXiv | [arXiv:2503.09516](https://arxiv.org/abs/2503.09516) |
| 2025 | WALL-E: World Alignment by Neurosymbolic Learning Improves World Model-Based LLM Agents | Siyu Zhou et al. | NeurIPS | [arXiv:2504.15785](https://arxiv.org/abs/2504.15785) |
| 2025 | WebDancer: Towards Autonomous Information Seeking Agency | Jialong Wu et al. | NeurIPS | [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2025/file/af043aee9cb137785d93195c6cf4cd96-Paper-Conference.pdf) |
| 2025 | WebExplorer: Explore and Evolve for Training Long-Horizon Web Agents | Junteng Liu et al. | arXiv | [arXiv:2509.06501](https://arxiv.org/abs/2509.06501) |
| 2025 | What's Behind PPO's Collapse in Long-CoT? Value Optimization Holds the Secret | Yufeng Yuan et al. | arXiv | [arXiv:2503.01491](https://arxiv.org/abs/2503.01491) |
| 2026 | OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web Agents | Rui Yang et al. | arXiv | [arXiv:2606.02031](https://arxiv.org/abs/2606.02031) |
| 2026 | ProAct: Agentic Lookahead in Interactive Environments | Yangbin Yu et al. | ECCV | [arXiv:2602.05327](https://arxiv.org/abs/2602.05327) |
| 2026 | WALL-EVE: World Alignment with Rule Learning in Visual Environments | Siyu Zhou et al. | ECCV | [DOI:10.1007/978-3-032-37372-4_32](https://doi.org/10.1007/978-3-032-37372-4_32) |
| 2026 | WebCoder: Scaling General Frontend Development with Artifact-Grounded Agentic Reinforcement Learning | Zijun Dou et al. | arXiv | [arXiv:2610.23104](https://arxiv.org/abs/2610.23104) |

### Real-World Applications Outside Games & Text

*Deployment domains testing where cheap faithful evaluators and queryable transitions enable RL versus where imitation, supervision, or symbolic verification dominate: robotics and VLA, traffic control, finance, chip floorplanning, clinical care, formal theorem proving, and constrained control.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2017 | Constrained Policy Optimization | Joshua Achiam et al. | ICML | [arXiv:1705.10528](https://arxiv.org/abs/1705.10528) |
| 2018 | Learning Dexterous In-Hand Manipulation | OpenAI et al. | arXiv | [arXiv:1808.00177](https://arxiv.org/abs/1808.00177) |
| 2018 | QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation | Dmitry Kalashnikov et al. | CoRL | [arXiv:1806.10293](https://arxiv.org/abs/1806.10293) |
| 2018 | The Artificial Intelligence Clinician learns optimal treatment strategies for sepsis in intensive care | Matthieu Komorowski et al. | Nature Medicine | [DOI:10.1038/s41591-018-0213-5](https://doi.org/10.1038/s41591-018-0213-5) |
| 2019 | CoLight: Learning Network-level Cooperation for Traffic Signal Control | Hua Wei et al. | CIKM | [arXiv:1905.05717](https://arxiv.org/abs/1905.05717) |
| 2020 | FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance | Xiao-Yang Liu et al. | arXiv | [arXiv:2011.09607](https://arxiv.org/abs/2011.09607) |
| 2021 | A graph placement methodology for fast chip design | Azalia Mirhoseini et al. | Nature | [DOI:10.1038/s41586-021-03544-w](https://doi.org/10.1038/s41586-021-03544-w) |
| 2022 | Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning | Nikita Rudin et al. | CoRL | [arXiv:2109.11978](https://arxiv.org/abs/2109.11978) |
| 2023 | Diffusion Policy: Visuomotor Policy Learning via Action Diffusion | Cheng Chi et al. | RSS | [arXiv:2303.04137](https://arxiv.org/abs/2303.04137) |
| 2023 | RT-1: Robotics Transformer for Real-World Control at Scale | Anthony Brohan et al. | RSS | [arXiv:2212.06817](https://arxiv.org/abs/2212.06817) |
| 2023 | RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | Anthony Brohan et al. | CoRL | [arXiv:2307.15818](https://arxiv.org/abs/2307.15818) |
| 2024 | Open X-Embodiment: Robotic Learning Datasets and RT-X Models | Open X-Embodiment Collaboration et al. | ICRA | [arXiv:2310.08864](https://arxiv.org/abs/2310.08864) |
| 2024 | Real-World Humanoid Locomotion with Reinforcement Learning | Ilija Radosavovic et al. | Science Robotics | [DOI:10.1126/scirobotics.adi9579](https://doi.org/10.1126/scirobotics.adi9579) |
| 2024 | Solving olympiad geometry without human demonstrations | Trieu H. Trinh et al. | Nature | [DOI:10.1038/s41586-023-06747-5](https://doi.org/10.1038/s41586-023-06747-5) |

### Frontier & Open Problems

*Theoretical and empirical studies investigating capability elicitation versus new learning (`pass@k`), long-horizon entropy collapse, guided exploration, and the boundaries of reward-only hypotheses.*

| Year | Paper | Authors | Venue | Link / ID |
|:---:|---|---|---|---:|
| 2021 | Reward is enough | David Silver et al. | Artificial Intelligence | [DOI:10.1016/j.artint.2021.103535](https://doi.org/10.1016/j.artint.2021.103535) |
| 2025 | Can GRPO Help LLMs Transcend Their Pretraining Origin? | Kangqi Ni et al. | arXiv | [arXiv:2510.15990](https://arxiv.org/abs/2510.15990) |
| 2025 | Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? | Yang Yue et al. | NeurIPS | [arXiv:2504.13837](https://arxiv.org/abs/2504.13837) |
| 2025 | EntroPIC: Towards Stable Long-Term Training of LLMs via Entropy Stabilization with Proportional-Integral Control | Kai Yang et al. | arXiv | [arXiv:2511.15248](https://arxiv.org/abs/2511.15248) |
| 2026 | A Relative-Budget Theory for Reinforcement Learning with Verifiable Rewards in Large Language Model Reasoning | Akifumi Wachi et al. | arXiv | [arXiv:2602.01523](https://arxiv.org/abs/2602.01523) |
| 2026 | Guided-RLVR: Guided Exploration in Reinforcement Learning with Verifiable Rewards | Bo Yang et al. | arXiv | [arXiv:2610.37041](https://arxiv.org/abs/2610.37041) |
| 2026 | On the Emergence of Implicit Curriculum in RLVR Learning Dynamics | Yu Huang et al. | arXiv | [arXiv:2602.14872](https://arxiv.org/abs/2602.14872) |
| 2026 | Provable Benefits of RLVR over SFT for Reasoning Models: Learning to Backtrack Efficiently | Stanley Wei & Juno Kim | arXiv | [arXiv:2606.22938](https://arxiv.org/abs/2606.22938) |
| 2026 | When Is Compositional Reasoning Learnable from Verifiable Rewards? | Daniel Barzilai et al. | arXiv | [arXiv:2602.07992](https://arxiv.org/abs/2602.07992) |

---

## Open-Source RL Frameworks

Widely used open-source codebases spanning large-scale LLM post-training (RLHF / RLVR / agentic RL) and classic/deep RL research:

| Framework | Focus | Representative Algorithms | Engine / Backend | Repository |
|---|---|---|---|---|
| **veRL** | Scalable LLM RL & RLVR post-training | PPO, Dual-Clip PPO, GRPO, DAPO, ReMax, RLOO | Ray, FSDP / Megatron-LM, vLLM / SGLang | [verl-project/verl](https://github.com/verl-project/verl) |
| **OpenRLHF** | Distributed RLHF & reasoning post-training | PPO, GRPO, REINFORCE++, RLOO, DPO | Ray, DeepSpeed ZeRO, vLLM | [OpenRLHF/OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) |
| **TRL** | General-purpose LLM alignment & RLVR | SFT, DPO, PPO, GRPO, RLOO, Online DPO | PyTorch, Accelerate / DeepSpeed, vLLM | [huggingface/trl](https://github.com/huggingface/trl) |
| **SkyRL** | Modular multi-turn agentic RL & RLVR | PPO, GRPO, DAPO | Ray, FSDP / Megatron-LM, vLLM / SGLang | [skyrl-project/SkyRL](https://github.com/skyrl-project/SkyRL) |
| **AReaL** | Asynchronous decoupled RL for reasoning & agents | PPO, GRPO, DAPO, Dr. GRPO | PyTorch, FSDP / Megatron-LM, SGLang / vLLM | [areal-project/AReaL](https://github.com/areal-project/AReaL) |
| **slime** | Megatron-native LLM & agent RL post-training | PPO, GRPO, GSPO, DAPO | Ray, Megatron-LM, SGLang | [THUDM/slime](https://github.com/THUDM/slime) |
| **Tianshou** | Modular deep & offline RL library | DQN, Rainbow, PPO, SAC, TD3, CQL | PyTorch, Gymnasium / PettingZoo | [thu-ml/tianshou](https://github.com/thu-ml/tianshou) |
| **CleanRL** | Single-file reproducible RL baselines | DQN, C51, PPO, SAC, TD3, RND | PyTorch / JAX, Gymnasium / EnvPool | [vwxyzjn/cleanrl](https://github.com/vwxyzjn/cleanrl) |

---

## Data & BibTeX

- **[`papers/modern_rl.bib`](papers/modern_rl.bib)**: 7-bit ASCII BibTeX catalog covering all 155 papers, grouped by taxonomy section and ordered chronologically to match `README.md`, with direct DOI or arXiv URLs on every entry.
- **[`papers/papers_catalog.csv`](papers/papers_catalog.csv)**: UTF-8 (LF) CSV table (`cite_key`, `year`, `category`, `title`, `authors`, `venue`, `doi_or_url`) with full author lists.
- **[`assets/modern_rl_taxonomy.png`](assets/modern_rl_taxonomy.png)**: High-resolution taxonomy diagram mapping methodological lineages versus cross-era functional analogies.

**Using with LaTeX / Overleaf.** Upload `papers/modern_rl.bib` to your project root and include it with:

```latex
\bibliographystyle{plainnat}
\bibliography{modern_rl}
```

**Filtering the CSV catalog in Python.** For example, to list all Era IV papers published in 2025 or later:

```python
import csv

with open("papers/papers_catalog.csv", encoding="utf-8") as f:
    era4_recent = [
        r for r in csv.DictReader(f)
        if r["category"].startswith("Era IV") and int(r["year"]) >= 2025
    ]
```

---

## Contributing

Issues and pull requests are welcome for metadata corrections, venue updates (for example, promoting an `arXiv` preprint to its archival conference or journal), or additions of primary papers that mark a clear shift in prior competence, evaluator fidelity, or transition access.

When adding a paper via pull request, update all three files (`README.md`, `papers/papers_catalog.csv`, and `papers/modern_rl.bib`) in chronological order using this format:

```markdown
| 2025 | Paper Title | First Author et al. | NeurIPS | [arXiv:2501.00000](https://arxiv.org/abs/2501.00000) |
```

```bibtex
@inproceedings{author2025shorttitle,
  author       = {Last, First and Coauthor, Second},
  title        = {Paper Title},
  booktitle    = {Proc. NeurIPS},
  year         = {2025},
  url          = {https://arxiv.org/abs/2501.00000}
}
```

---

## Citation

If this catalog is useful in your work, you may cite the repository as follows (metadata also provided in [`CITATION.cff`](CITATION.cff)):

```bibtex
@misc{ye2026awesomemodernrl,
  author       = {Ye, Deheng},
  title        = {Awesome Modern Reinforcement Learning},
  year         = {2026},
  howpublished = {\url{https://github.com/YeDeheng/Awesome-Modern-RL}},
  note         = {Curated taxonomy, reading list, and BibTeX catalog}
}
```

---

## License

Distributed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) license.
