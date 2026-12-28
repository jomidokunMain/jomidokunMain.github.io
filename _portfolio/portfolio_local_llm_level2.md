---
title: "Local LLM Deployment and Performance Benchmarking"
excerpt: "A reproducible local inference lab comparing model quality, runtime performance, GPU acceleration and resource efficiency on existing consumer hardware."
collection: portfolio
permalink: /portfolio/local-llm-systems/
order: 10
featured: true
card_title: "Local LLM Systems"
card_category: "AI engineering · Model evaluation"
card_summary: "Deploying and benchmarking local language models across inference runtimes and hardware configurations."
card_image: "/images/projects/local-llm-systems.jpg"
card_image_alt: "Local LLM inference and benchmarking workflow"
published: true
---

## Problem

Local AI can reduce cloud dependence and keep inference on controlled hardware, but a working model does not guarantee useful performance, reliable output or isolation. I investigated whether existing consumer hardware could support a practical inference environment for future edge AI and agentic systems.

## Objective

Build a reproducible testbed to evaluate how model size, inference runtime and CPU/GPU allocation affect quality, speed, memory and energy.

## My Contribution

I configured Linux/WSL2, deployed quantized models, built a reusable Python inference client, compiled llama.cpp with CUDA support and resolved a CUDA/toolchain compatibility issue. I designed controlled benchmarks and analyzed the results using **Polars and Altair**.

## Technical Approach

| Design choice             | Rationale                                                                                                             |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Ollama + Qwen3            | Establish a working local inference baseline with minimal configuration and compare 1.7B, 4B and 8B model variants.   |
| Native llama.cpp + GGUF   | Control CPU threads, context size, GPU layer offloading and sampling; verify identical model weights across machines. |
| Dedicated Ubuntu computer | Reuse an Intel i7-7700HQ, 22 GiB of Linux RAM and NVIDIA GTX 1060 (3 GiB) for accelerated inference.                  |
| Personal WSL2 environment | Retain the i7-8665U workstation for development, monitoring and analysis.                                             |

I verified local HTTP inference, then controlled the exact Qwen3:1.7B Q4_K_M weights, 4,096-token context, four CPU threads, prompts and generation settings. Each configuration completed nine measured requests (concept, arithmetic and structured output) and three sustained 256-token trials. I excluded warm-up, scored quality separately and monitored GPU utilization, memory, thermals and power, alongside a CPU-only Intel RAPL energy test.

## Architecture

**Current:** Python client → loopback HTTP API → local inference runtime → benchmark records → Polars/Altair analysis. Both computers were tested independently.

**Proposed:** Development workstation → authenticated LAN API → dedicated GPU server. Raspberry Pi, ESP32 and Arduino integration will follow; the networked architecture is not yet deployed.

[View the architecture diagram]({{ '/assets/downloads/local-llm-systems/index.html' | relative_url }}#architecture) · [Download SVG]({{ '/assets/downloads/local-llm-systems/architecture.svg' | relative_url }})

### Security considerations

I verified inference after disconnecting from the internet, kept endpoints bound to localhost and used WSL2 for development separation, not as a guarantee of security. Before LAN deployment, remaining questions include prompt privacy, authentication, access controls, dependency trust and model provenance.

## Results

| Configuration                        | Median throughput (tokens/s) | Median latency (s) |
| ------------------------------------ | ---------------------------: | -----------------: |
| Personal PC — CPU                    |                         7.34 |              7.291 |
| Dedicated PC — CPU                   |                        14.00 |              3.285 |
| Dedicated PC — Hybrid (12/29 layers) |                        27.43 |              1.479 |
| Dedicated PC — GPU (29/29 layers)    |                    **77.72** |          **0.505** |

Full GPU offload delivered **10.59× higher median generation throughput** and **93.1% lower median client latency** relative to the personal CPU baseline. The fixed-length sustained test independently reached 74.53 tokens/s on the dedicated GPU.

The model-size pilot showed a quality–speed trade-off: 4B and 8B passed 9/9 strict checks versus 3/9 for 1.7B, but were slower. A separate 4B CPU pilot produced similar median latency for Ollama and llama.cpp (10.31 vs. 10.36 s), supporting the choice of llama.cpp for control rather than demonstrated speed.

Under the distinct controlled 1.7B protocol, every configuration achieved 6/9 content-correct responses but 0/9 strict passes. Faster inference did not fix reasoning or formatting errors.

During sustained generation, gross GPU-board energy per token fell from 1.92 J (CPU-only inference) to 1.01 J (full GPU offload). This is a GPU-board measurement, not total laptop energy.

## Limitations

Small prompt sets and non-identical hardware/software environments limit generalization. CPU, OS, virtualization, compiler and thermal effects are not isolated. Paired component-energy data exist only for CPU-only inference; full-system energy is unmeasured.

Next: broader quality tests, response validation, authenticated LAN deployment, and context/concurrency scaling. The interactive estimators below translate the measurements into planning tools; they are not substitutes for measuring the target hardware.

## Interactive engineering tools

- [Model memory estimator]({{ '/assets/downloads/local-llm-systems/index.html' | relative_url }}#memory) — estimate weight and KV-cache memory, CPU/GPU placement and available headroom.
- [Power and energy estimator]({{ '/assets/downloads/local-llm-systems/index.html' | relative_url }}#energy) — compare measured component-power boundaries and project energy for a configurable workload.

## Future hardware investigations

[Hardware exploration roadmap]({{ '/assets/downloads/local-llm-systems/index.html' | relative_url }}#hardware) — planned Raspberry Pi 3 and Pi 5 experiments, ESP32/ESP32-S3 sensor and camera integration, Arduino/Nano control, and investigation of external GPU feasibility. Future studies will compare memory fit, speed, energy, accuracy and reliability across devices. No embedded or eGPU deployment is claimed yet.

## Resources

- [Complete interactive systems toolkit]({{ '/assets/downloads/local-llm-systems/index.html' | relative_url }})
- [Interactive benchmark visualization]({{ '/assets/downloads/local-llm-systems/performance.html' | relative_url }})
- [Benchmark summary data (CSV)]({{ '/assets/downloads/local-llm-systems/benchmark-summary.csv' | relative_url }})
