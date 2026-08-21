# Hi, I am Ijas

I am a cross domain systems architect. I build prototypes and proofs of concept to solve compute and memory bottlenecks, using AI as an execution engine to move fast.

I reject the standard brute force approach of throwing more compute at a problem, mainly because hardware is expensive. My process is direct: understand physical and mathematical constraints first, prototype solutions quickly, and let telemetry guide engineering decisions.

I do not build consumer UI polish. I focus on foundational architecture that makes high load systems work. When I am not solving a specific issue, I explore where systems break under pressure.

***

### Current focus

* **[ASH KV](https://github.com/Ijas14/ASH-KV)** (Work in progress)
  Tiered KV cache management for LLM inference with an 8 parameter policy surface, fault tolerant migration engine, and a hardware agnostic codec layer.

* **[InferBench](https://github.com/Ijas14/InferBench)**
  A benchmark to stress test LLM serving systems under concurrent load. The cliff finder isolates when and why an API breaks in production.

### Explorations

* **[Fluidic Equilibrium](https://github.com/Ijas14/fluidic-equilibrium-intelligence)** (Work in progress)
  Targeting the quadratic attention bottleneck. A hybrid SSM architecture combining Liquid S4, CfC, and DEQ written from scratch to test state space model limits.

* **[CKDG](https://github.com/Ijas14/cyber-kinetic-defense-grid)**
  Cyber physical attack detection running on air gapped local LLMs. Built on the thesis that statistical anomaly detection is guessing with extra math, while physical laws provide deterministic constraints.

* **[rocm doctor](https://github.com/Ijas14/rocm-doctor)**
  A zero dependency diagnostic tool for AMD ROCm installations, avoiding the guesswork in troubleshooting GPU driver setups.

***

### Engineering principles

* **Contract first design:** Systems without clear boundaries accumulate technical debt quickly.
* **Telemetry verification:** Assumptions about hardware, drivers, or outputs must be backed by benchmark telemetry.
* **Rapid prototyping:** Architecture design and bottleneck profiling take priority, while automated tooling handles repetitive boilerplate.

***

**Contact:** [ijasdatai12@gmail.com](mailto:ijasdatai12@gmail.com)
Open to discussing architectural constraints, fault tolerant systems, and hardware behavior under heavy load.
