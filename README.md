# 👋 Hi, I'm Ijas

I am a cross-domain systems architect. I build prototypes and proofs-of-concept that solve hard bottlenecks, and I use AI as an execution engine to build them fast. 

I fundamentally reject the industry's default brute-force paradigm of throwing more compute at a problem (mostly because GPUs are too expensive). My philosophy is simple: **understand the physical and mathematical constraints first, prototype the solution in days, and let telemetry win the arguments.** 

I don't build the polished 1.0 product. If you're looking for CSS animations, I'm the wrong guy. I build the foundational architecture that makes the product possible. When I don't have a specific problem to solve, I run on pure curiosity—usually looking for exactly where systems break under pressure.

---

### ⚡ The Core (Current Focus)

* **[ASH-KV](https://github.com/Ijas14/ASH-KV) (Work in Progress)** 
  Tiered KV cache management for LLM inference. Built because LLMs shouldn't eat VRAM for breakfast. Features a custom 4-bit quantization layer that mathematically isolates structural spikes to retain reasoning without brute-forcing scale.
* **[InferBench](https://github.com/Ijas14/InferBench)** 
  A benchmark built specifically to stress-test LLM serving systems under concurrent load. The signature "cliff finder" pinpoints exactly when and why an API will inevitably catch fire in production.

### 🧪 Curiosity & Explorations

* **[Fluidic Equilibrium](https://github.com/Ijas14/fluidic-equilibrium-intelligence) (Work in Progress)** 
  Fighting the quadratic attention bottleneck. A hybrid SSM architecture (Liquid-S4 + CfC + DEQ) implemented completely from scratch just to see how far state space models can really go.
* **[CKDG](https://github.com/Ijas14/cyber-kinetic-defense-grid)** 
  Cyber-physical attack detection running on air-gapped local LLMs. Built on the thesis that statistical anomaly detection is just guessing with extra math, whereas physics provides deterministic constraints.
* **[rocm-doctor](https://github.com/Ijas14/rocm-doctor)** 
  A zero-dependency diagnostic tool for AMD ROCm installations. Because diagnosing GPU drivers shouldn't require a guessing game and a blood sacrifice.

---

### ⚙️ How I operate
* **Contract-First Design:** Code without strict boundaries is just technical debt waiting to happen. 
* **Trust, but Verify:** I don't trust assumptions about hardware, drivers, or model outputs until the telemetry proves it.
* **Rapid Prototyping:** I direct the AI to write the boilerplate so I can spend my time designing the architecture and profiling the bottlenecks.

<br/>

📫 **Reach out:** [ijasdatai12@gmail.com](mailto:ijasdatai12@gmail.com) | Always open to talking about hard architectural constraints, inference optimization, or what happens when you push hardware past its limits.