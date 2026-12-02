# Awesome Representation Interpretability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**From Hidden-State Reading to Training-Free Steering and Representation-Guided Weight Control.**

A curated list of frontier lab research blogs, foundational papers, and open-source tools focused on understanding and controlling foundation models through their **internal representations and hidden states**.

Unlike broad mechanistic interpretability lists, this repository is organized around a three-stage progression:
1. **Pure Interpretation (Read-Only):** Understanding representation geometry, decomposing features/neurons, and probing internal states.
2. **Training-Free Intervention:** Modifying hidden states at inference time without altering model weights.
3. **Representation-Guided Parameter-Level Intervention:** Using hidden-state insights to guide permanent weight updates, editing, or unlearning.

---

## Metadata Legend

Each entry is tagged along three axes for rapid lookup:
- **Regime:** `Read-Only` · `Training-Free` · `Param-Level`
- **Target:** `Neuron` · `Direction` · `Subspace` · `SAE-Feature`
- **Site:** `Residual` · `MLP` · `Attn` · `Weights`

---

## Contents
- [Frontier Labs & Research Hubs](#-frontier-labs--research-hubs)
- [Part I: Pure Interpretation (Read-Only)](#-part-i-pure-interpretation-read-only)
  - [1.1 Representation Geometry & Subspaces](#11-representation-geometry--subspaces)
  - [1.2 Neurons, Features & Dictionary Learning](#12-neurons-features--dictionary-learning)
  - [1.3 Probing & Internal State Decoding](#13-probing--internal-state-decoding)
- [Part II: Training-Free / Inference-Time Intervention](#-part-ii-training-free--inference-time-intervention)
  - [2.1 Global Activation Steering & Feature Clamping](#21-global-activation-steering--feature-clamping)
  - [2.2 Selective & Conditional Intervention](#22-selective--conditional-intervention)
- [Part III: Representation-Guided Parameter-Level Intervention](#-part-iii-representation-guided-parameter-level-intervention)
  - [3.1 Closed-Form Editing & Weight Orthogonalization](#31-closed-form-editing--weight-orthogonalization)
  - [3.2 Representation-Guided Fine-Tuning & Unlearning](#32-representation-guided-fine-tuning--unlearning)
  - [3.3 Localized Neuron & Subspace Updating](#33-localized-neuron--subspace-updating)
- [Part IV: Evaluation, Failure Modes & Tools](#-part-iv-evaluation-failure-modes--tools)
- [Contributing](#-contributing)

---

## 🏢 Frontier Labs & Research Hubs

| Organization | Primary Hub / Blog | Core Focus in Representation Interpretability |
| :--- | :--- | :--- |
| **Anthropic** | [Transformer Circuits](https://transformer-circuits.pub/) · [Alignment Science](https://alignment.anthropic.com/) | Superposition, SAEs, Neuron Basis Interpretability, Sleeper Agent Probes, Steering |
| **OpenAI** | [OpenAI Research](https://openai.com/research/) | TopK SAEs, Scaling Laws for Dictionary Learning, Automated Interpretability |
| **Google DeepMind** | [Mechanistic Interpretability](https://deepmind.google/research/) | Gemma Scope (JumpReLU SAEs), Open-Weight Feature Suites, Pragmatic Interp |
| **EleutherAI** | [EleutherAI Blog](https://blog.eleuther.ai/) | Open-Source SAE Tooling, Automated Feature Explanations, Representation Geometry |

---

## 🔍 Part I: Pure Interpretation (Read-Only)
*Observing, decomposing, and decoding information encoded in hidden states without altering model behavior.*

### 1.1 Representation Geometry & Subspaces
- **[Blog] [Anthropic 2022]** [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html)
  - `Regime: Read-Only` · `Target: Subspace` · `Site: Residual`
  - *TL;DR:* Demonstrates how feature sparsity drives neural networks to pack more features than dimensions in almost-orthogonal directions, explaining polysemanticity.
- **[Paper] [ICML 2024]** [The Linear Representation Hypothesis and the Geometry of Large Language Models](https://arxiv.org/abs/2311.03658)
  - `Regime: Read-Only` · `Target: Direction / Subspace` · `Site: Residual`
  - *TL;DR:* Formalizes the Linear Representation Hypothesis by introducing a causal inner product that connects binary concepts to linear directions in representation space.

### 1.2 Neurons, Features & Dictionary Learning
- **[Blog] [Anthropic 2026]** [Returning to the Neuron Basis for Interpretability, Part 1](https://alignment.anthropic.com/2026/neuron-basis-theory/)
  - `Regime: Read-Only` · `Target: Neuron` · `Site: MLP`
  - *TL;DR:* Revisits individual MLP neurons using J-lens readouts, showing that true multi-concept neurons are rarer than assumed and individual neurons retain consistent meaning across layers.
- **[Blog] [Anthropic 2024]** [Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html)
  - `Regime: Read-Only / Training-Free` · `Target: SAE-Feature` · `Site: Residual`
  - *TL;DR:* Scales Sparse Autoencoders to a frontier production model, extracting millions of monosemantic features spanning concepts, languages, and safety-relevant behaviors.
- **[Paper] [OpenAI 2024]** [Scaling and Evaluating Sparse Autoencoders](https://arxiv.org/abs/2406.04093)
  - `Regime: Read-Only` · `Target: SAE-Feature` · `Site: Residual`
  - *TL;DR:* Introduces TopK SAEs and scaling laws for training sparse dictionaries up to 16M latents on GPT-4 activations.
- **[Paper] [DeepMind 2024]** [Gemma Scope: Open Sparse Autoencoders Everywhere All At Once on Gemma 2](https://arxiv.org/abs/2408.05147)
  - `Regime: Read-Only` · `Target: SAE-Feature` · `Site: Residual / MLP / Attn`
  - *TL;DR:* Releases a comprehensive suite of JumpReLU SAEs trained across every layer and sublayer of Gemma 2 models.

### 1.3 Probing & Internal State Decoding
- **[Paper] [2023]** [Eliciting Latent Predictions from Transformers with the Tuned Lens](https://arxiv.org/abs/2303.08112)
  - `Regime: Read-Only` · `Target: Subspace` · `Site: Residual`
  - *TL;DR:* Trains lightweight affine translators per layer to decode intermediate residual states into vocabulary distributions more faithfully than the raw Logit Lens.
- **[Paper] [2023]** [Representation Engineering: A Top-Down Approach to AI Transparency (RepE)](https://arxiv.org/abs/2310.01405)
  - `Regime: Read-Only / Training-Free` · `Target: Direction` · `Site: Residual`
  - *TL;DR:* Introduces population-level representation reading (LAT) to monitor high-level cognitive states such as honesty, emotion, and power-seeking.
- **[Blog] [Anthropic 2024]** [Simple Probes Can Catch Sleeper Agents](https://www.anthropic.com/research/probes-catch-sleeper-agents)
  - `Regime: Read-Only` · `Target: Direction` · `Site: Residual`
  - *TL;DR:* Shows that simple linear probes trained on internal activations can detect backdoored and deceptive model behaviors with high AUROC.

---

## 🎛️ Part II: Training-Free / Inference-Time Intervention
*Directly manipulating hidden states during the forward pass to steer, ablate, or restore behaviors with zero weight updates.*

### 2.1 Global Activation Steering & Feature Clamping
- **[Blog] [Anthropic 2026]** [Returning to the Neuron Basis for Interpretability, Part 2](https://alignment.anthropic.com/2026/neuron-basis-applications/)
  - `Regime: Training-Free` · `Target: Neuron` · `Site: MLP`
  - *TL;DR:* Applies neuron-basis interpretability to practical safety and steering tasks via inference-time neuron interventions.
- **[Paper] [NeurIPS 2024]** [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717)
  - `Regime: Training-Free / Param-Level` · `Target: Direction` · `Site: Residual`
  - *TL;DR:* Demonstrates that refusal across diverse open-weight LLMs is mediated by a single residual-stream direction that can be ablated to bypass refusal or added to induce it.
- **[Paper] [ACL 2024]** [Steering Llama 2 via Contrastive Activation Addition (CAA)](https://arxiv.org/abs/2312.06681)
  - `Regime: Training-Free` · `Target: Direction` · `Site: Residual`
  - *TL;DR:* Computes steering vectors from contrastive prompt pairs and adds them to the residual stream at inference time to control sycophancy, hallucination, and survival instinct.
- **[Paper] [2023]** [Steering Language Models With Activation Engineering (ActAdd)](https://arxiv.org/abs/2308.10248)
  - `Regime: Training-Free` · `Target: Direction` · `Site: Residual`
  - *TL;DR:* Uses single-pair activation differences to shift generation style, sentiment, and topic without fine-tuning.

### 2.2 Selective & Conditional Intervention
- **[Preprint] [2026]** J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration *(Add link)*
  - `Regime: Training-Free` · `Target: Subspace` · `Site: Residual`
  - *TL;DR:* Performs selective, training-free refusal restoration in J-space to defend against prefill attacks while preserving benign utility.
- *(Add more conditional steering, sparse gating, and defense-specific inference interventions here)*

---

## 🔧 Part III: Representation-Guided Parameter-Level Intervention
*Using hidden-state geometry, causal tracing, or activation targets to guide persistent weight updates—eliminating inference-time overhead.*

### 3.1 Closed-Form Editing & Weight Orthogonalization
- **[Paper] [ICLR 2025 Oral]** [AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://arxiv.org/abs/2410.02355)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: MLP / Weights`
  - *TL;DR:* Projects weight perturbations onto the null space of preserved knowledge representations before updating MLP weights, significantly reducing catastrophic forgetting during sequential edits.
- **[Paper] [NeurIPS 2022]** [Locating and Editing Factual Associations in GPT (ROME)](https://arxiv.org/abs/2202.05262)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: MLP / Weights`
  - *TL;DR:* Uses causal tracing on hidden states to locate factual recall in mid-layer MLPs, then applies a closed-form rank-one weight update.
- **[Paper] [ICLR 2023]** [Mass-Editing Memory in a Transformer (MEMIT)](https://arxiv.org/abs/2210.07229)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: MLP / Weights`
  - *TL;DR:* Extends ROME to update thousands of factual associations simultaneously by distributing closed-form weight updates across multiple critical MLP layers.
- *(Note: Weight Orthogonalization from Arditi et al., 2024 also fits here—permanently projecting out the refusal direction from all weight matrices writing to the residual stream.)*

### 3.2 Representation-Guided Fine-Tuning & Unlearning
- **[Paper] [2024]** [Improving Alignment and Robustness with Circuit Breakers (Representation Rerouting)](https://arxiv.org/abs/2406.04313)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: Weights`
  - *TL;DR:* Directly optimizes model weights using a hidden-state loss that reroutes representations of harmful requests away from normal generation manifolds, robustly blocking jailbreaks.
- **[Paper] [ICML 2024]** [The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning (RMU)](https://arxiv.org/abs/2403.03218)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: Weights`
  - *TL;DR:* Introduces Representation Misdirection for Unlearning (RMU), which fine-tunes weights to steer hidden states of hazardous topics toward random directions while retaining benign representations.
- **[Paper] [NeurIPS 2024]** [ReFT: Representation Finetuning for Language Models](https://arxiv.org/abs/2404.03592)
  - `Regime: Param-Level` · `Target: Subspace` · `Site: Residual`
  - *TL;DR:* Bridges steering and PEFT by learning low-rank, task-specific interventions directly on frozen hidden representations rather than updating full weight matrices.

### 3.3 Localized Neuron & Subspace Updating
- *(Ready for papers on activation-guided neuron pruning, safety-critical subnetwork fine-tuning, and localized weight surgery.)*

---

## 📊 Part IV: Evaluation, Failure Modes & Tools

### Benchmarks & Critical Evaluations
- **[Paper] [2025]** [AxBench: Steering LLMs? Even Simple Baselines Outperform Sparse Autoencoders](https://arxiv.org/abs/2501.17148)
  - *TL;DR:* Establishes a rigorous benchmark comparing SAEs, probing, and prompting/fine-tuning baselines on concept detection and model steering.

### Open-Source Libraries
- **[TransformerLens](https://github.com/TransformerLensOrg/TransformerLens)** — Standard PyTorch library for caching and hooking internal activations of transformer models.
- **[nnsight](https://github.com/ndif-team/nnsight)** — Flexible framework for inspecting and intervening on any PyTorch model, including remote execution on frontier-scale open models.
- **[SAELens](https://github.com/jbloomAus/SAELens)** — End-to-end library for training, analyzing, and evaluating Sparse Autoencoders.
- **[pyreft](https://github.com/stanfordnlp/pyreft)** — Official library for training and applying Representation Finetuning (ReFT) interventions.
- **[Neuronpedia](https://www.neuronpedia.org/)** — Interactive web platform for browsing SAE features, live activation steering, and attribution graphs.

---

## 🤝 Contributing

Contributions are welcome! To keep this repository focused and high-signal:
1. Only submit work centered on **internal representations, hidden states, neurons, or representation-guided weight control**.
2. Include the metadata line (`Regime`, `Target`, `Site`) and a concise one-sentence `*TL;DR:*`.
3. Place the entry in the appropriate stage (Part I, II, or III).
