# João Vitor Sampaio

**Independent Research Engineer | Quantum Error Correction & High-Performance Computing**  
Rio de Janeiro, Brazil

I design quantum error-correcting codes and the decoders that run them. My research in fault-tolerant quantum computing connects algebraic code construction, exact distance certification, and circuit-level simulation. I also build GPU inference engines and measure how kernel design and memory placement affect performance on real hardware.

## Koszul4D-QEC · Fault-tolerant quantum computing

I developed a family of 4D multivariate Koszul single-shot qLDPC codes that encode 12 logical qubits. Their Tanner graphs have no 4-cycles. Exhaustive distance certification gives **`[[126,12,7]]` and `[[144,12,8]]`**. The construction supports two-sided metachecks and a depth-1 fold-transversal logical CZ.

My bounded-iteration AVX2 Relay-BP decoder runs eight decoding instances in parallel without OSD or LSD fallback. In my two-round streaming benchmarks against `ldpc.BpLsdDecoder` v2.4.1, the baseline's CPU p99 latency was **15.7×** the AVX2 decoder's on Koszul `[[144,12,8]]` and **31.2×** on the 4D Hadamard `[[96,6,8]]` code. The repository includes an INT6 fixed-point behavioral model and circuit-level experiments with up to 50,000 Stim shots per operating point.

[Preprint v0.3.1 (PDF)](https://github.com/JVCSampaio/koszul4d-qec/releases/download/v0.3.1/koszul4d_preprint.pdf) · [Source code and experimental data](https://github.com/JVCSampaio/koszul4d-qec)

## Squid9070 · High-performance AI inference

I built a C++20/HIP inference engine for the AMD Radeon RX 9070 XT. At batch size 1, it decoded KAT-Coder 35B-A3B at **174.91 tokens/s**, compared with **84.91 tokens/s** for stock llama.cpp HIP on the same GPU. The project documents custom quantized kernels, memory residency, speculative decoding, and numerical checks against llama.cpp logits.

[Source code and benchmarks](https://github.com/JVCSampaio/squid9070)

## Odd-Lens-QEC · Scientific computing and exact certification

I built a C++20/Python library for compact quantum LDPC codes. It pairs an exact minimum-distance certifier with a native decoder and Stim circuit generators. The library covers 3D lens-space codes `[[81,3,5]]` and `[[153,3,6]]`, and a non-Abelian group-algebra code `[[96,8,8]]`. It also includes audits of transversal CCZ gates across three lens-code blocks.

[Source code](https://github.com/JVCSampaio/odd-lens-qec) · [Archived release on Zenodo](https://doi.org/10.5281/zenodo.24917152)

## llama.cpp · Open-source systems engineering

I proposed a register-only SWAR optimization for sign handling in the HIP backend's IQ2 and IQ3 formats. On RDNA 4, the compiled IQ3_S kernel uses **180 vector ALU instructions, down from 232** (22.4%). I checked bit-exactness across 2,228,224 grid and sign combinations on the RX 9070 XT and tested compilation for six AMD GPU targets.

[Open upstream pull request #33207](https://github.com/ggml-org/llama.cpp/pull/33207)

## Research interests

Quantum LDPC codes, algebraic and topological code construction, hardware-efficient decoding for GPUs, FPGAs and ASICs, and quantized AI inference.

## Technical stack

C++20 · Python · HIP/ROCm · SIMD/AVX2 · Stim · Rust

## Collaboration

I'm open to sponsored research, industrial R&D partnerships, paid proofs of concept, and research engineering opportunities.
