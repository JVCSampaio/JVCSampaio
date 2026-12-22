# João Vitor Sampaio

**Independent researcher & research engineer** · Rio de Janeiro, Brazil

[Research website](https://jvcsampaio.github.io/) · [ORCID 0009-0007-5090-0524](https://orcid.org/0009-0007-5090-0524) · [Publications & software](#publications-and-software) · [Contact](mailto:costa.sampaio163@gmail.com)

I design quantum error-correcting codes and build fast decoders and simulators to test them. One question connects much of my work: how much syndrome history does a decoder need to recover reliably? I publish distance certificates, circuit-level simulations and experiments that changed my mind.

I also write GPU kernels for language model inference on AMD hardware.

[Quantum error correction](#quantum-error-correction-and-fault-tolerance) · [Quantum simulation](#quantum-simulation) · [High-performance computing](#high-performance-computing)

## Publications and software

| Work | Material |
| --- | --- |
| Koszul4D-QEC | [Software v0.3.1](https://doi.org/10.5281/zenodo.25004501) · [Preprint v2 archive](https://doi.org/10.5281/zenodo.25101527) · [Revised preprint (PDF)](https://github.com/JVCSampaio/koszul4d-qec/releases/download/preprint-v2/koszul4d_preprint.pdf) · [LaTeX source](https://github.com/JVCSampaio/koszul4d-qec/blob/main/paper/koszul4d_preprint.tex) |
| Single-shot escape and homological dimensional jumping | [Preprint source and verification suite](https://github.com/JVCSampaio/koszul4d-singleshot-escape) |
| QuditStim v0.1.1 | [Zenodo software archive · DOI 10.5281/zenodo.25513451](https://doi.org/10.5281/zenodo.25513451) |
| Koszul4D Trinomial v0.1.0 | [Zenodo software archive · DOI 10.5281/zenodo.25513495](https://doi.org/10.5281/zenodo.25513495) |
| Single-Shot Escape 0.2.4 | [Zenodo software archive · DOI 10.5281/zenodo.25513551](https://doi.org/10.5281/zenodo.25513551) |
| PACF 8f34f5716b23 | [Zenodo software archive · DOI 10.5281/zenodo.25513573](https://doi.org/10.5281/zenodo.25513573) |
| Squid9070 7d5c4ee93270 | [Zenodo software archive · DOI 10.5281/zenodo.25513622](https://doi.org/10.5281/zenodo.25513622) |
| Odd-Lens-QEC v0.1.0 | [Zenodo software archive · DOI 10.5281/zenodo.24917152](https://doi.org/10.5281/zenodo.24917152) |

## Quantum error correction and fault tolerance

### [Koszul4D-QEC](https://github.com/JVCSampaio/koszul4d-qec)

I studied four cyclic codes with 12 logical qubits each. I certified distances of **7 and 8** for the 126- and 144-qubit instances. For 180 and 216 qubits, the certified intervals are **8–10 and 8–12**.

![Measured CPU p99 latency. On Koszul 144, 50.80 ms for BpLsdDecoder and 3.25 ms for AVX2. On Hadamard 96, 11.32 ms and 0.36 ms.](charts/decoder-latency.svg)

The two-layer streaming experiment times the baseline from Python and the AVX2 decoder inside C++. These measurements include different call overheads. In a separate 100-round experiment, metacheck guidance increased failure counts in both sectors. The [revised paper](https://github.com/JVCSampaio/koszul4d-qec/releases/tag/preprint-v2) explains the limits of the single-round results.

[Timing data](https://github.com/JVCSampaio/koszul4d-qec/blob/main/docs/v03_reviewer_audit.json) · [Verification script](https://github.com/JVCSampaio/koszul4d-qec/blob/main/scripts/verify_all_fast.py)

### [Koszul4D Single-Shot Escape](https://github.com/JVCSampaio/koszul4d-singleshot-escape)

I study transitions between codes of different dimensions. The repository pairs X- and Z-sector circuit-distance certificates with fault witnesses and Monte Carlo estimates of logical failure rates.

### [Koszul4D Trinomial](https://github.com/JVCSampaio/koszul4d-trinomial)

I use trinomial checks to explore how many logical qubits a code can carry while keeping syndrome extraction shallow. The [reference data](https://github.com/JVCSampaio/koszul4d-trinomial/tree/main/data) accompany a 13-layer CNOT schedule and algebraic checks of logical gates.

### [Odd-Lens-QEC](https://github.com/JVCSampaio/odd-lens-qec)

I combine exact distance searches, Stim circuit generators and a C++20 BP+OSD-0 decoder. For the 81-qubit lens code, changing the order of the CNOT gates raises the measured star-hook distance from 3 to 4 in the enumerated fault model.

[Run the verification suite](https://github.com/JVCSampaio/odd-lens-qec/blob/main/scripts/verify_all_2min.py) · [Archived release on Zenodo](https://doi.org/10.5281/zenodo.24917152)

## Quantum simulation

### [QuditStim](https://github.com/JVCSampaio/quditstim)

I built a qutrit circuit simulator that tracks 256 experiments at once using two AVX2 bitplanes. The Python package includes the native C++ engine for Windows and Linux on x86-64 processors with AVX2 and BMI1.

![Simulation throughput for five qutrit codes. Surface distance 3 reached 1,269 million shots per second for one cycle and 640 million for two.](charts/qutrit-throughput.svg)

Try a noiseless memory experiment after [installing the package](https://github.com/JVCSampaio/quditstim/releases/tag/v0.1.1).

```python
from quditstim import QuditCode

code = QuditCode.builtin("pg23")
run = code.simulate(p=0, cycles=2, shots=4096, threads=1)
print(run.audit_passed, run.fails_corr, run.shots)  # True 0 4096
```

[Benchmark data](https://github.com/JVCSampaio/quditstim/blob/v0.1.1/benchmarks/bench_results.json) · [Wheel tests](https://github.com/JVCSampaio/quditstim/actions/runs/49038188326)

### [PACF · Compact fermionic encodings](https://github.com/JVCSampaio/fermion-parity-qec)

How many qubits does it take to simulate interacting fermions and still detect a single-qubit error? I study two-dimensional fermion-to-qubit mappings for the Fermi–Hubbard model. The project combines distance-two algebraic certificates with Stim simulations of local syndrome extraction.

## High-performance computing

### [Squid9070](https://github.com/JVCSampaio/squid9070)

I built a C++20/HIP inference engine for the Radeon RX 9070 XT. I use memory bandwidth, cache residency and token latency to decide which kernels to optimize. The [experiment log](https://github.com/JVCSampaio/squid9070/blob/main/EXPERIMENTS.md) includes designs that made inference slower.

A [six-run KAT-Coder benchmark](https://github.com/JVCSampaio/squid9070/blob/main/benchmarks/kat-2026-12-12.json) reached **169.92 tokens/s** at batch size one. After building the engine, use the local GGUF to repeat the test and save the timings and model hash.

```powershell
python scripts\reproduce.py kat --model "D:\models\KAT-Coder-V2.5-Dev-APEX-dynamic-v2.gguf"
```

[Benchmark protocol and results](https://github.com/JVCSampaio/squid9070/blob/main/BENCHMARKS.md) · [Numerical checks](https://github.com/JVCSampaio/squid9070/blob/main/QUALITY.md)

### [RDNA4-AMD-Infer · Deployment](https://github.com/JVCSampaio/rdna4-amd-infer)

My fork of [SaloQT’s deployment toolkit](https://github.com/SaloQT/rdna4-amd-infer) collects Windows and Linux setup instructions for serving local models on a 16 GB RX 9070 XT. For my own kernel experiments, see [Squid9070](https://github.com/JVCSampaio/squid9070).

### [llama.cpp · Proposed HIP optimization](https://github.com/ggml-org/llama.cpp/pull/33207)

In [PR #33207](https://github.com/ggml-org/llama.cpp/pull/33207), I proposed a register-only way to apply packed signs to IQ2 and IQ3 grid values. I checked the arithmetic against a byte-wise reference on an RX 9070 XT across all five grid tables.

## Collaboration

[Email me](mailto:costa.sampaio163@gmail.com) about independent reproductions, sponsored research, industrial R&D partnerships or research engineering roles.

**Tools** · C++20 · Python · HIP/ROCm · SIMD/AVX2 · Stim · Rust
