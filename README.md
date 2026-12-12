# João Vitor Sampaio

**Independent Research Engineer · Quantum error correction and high-performance computing**

Rio de Janeiro, Brazil

I design quantum error-correcting codes and build the software to test them. I also write GPU kernels for language model inference on AMD hardware. I publish the code, measurements and experiments that changed my mind.

[Revised preprint (PDF)](https://github.com/JVCSampaio/koszul4d-qec/releases/download/preprint-v2/koszul4d_preprint.pdf) · [Install QuditStim](https://github.com/JVCSampaio/quditstim#install-the-python-package) · [Run a GPU benchmark](https://github.com/JVCSampaio/squid9070#reproduce-the-kat-coder-run)

## [Koszul4D-QEC](https://github.com/JVCSampaio/koszul4d-qec)

How much syndrome history does a decoder need? I studied four cyclic codes with 12 logical qubits each. I certified distances of **7 and 8** for the 126- and 144-qubit instances. For 180 and 216 qubits, the certified intervals are **8–10 and 8–12**.

![Measured CPU p99 latency. On Koszul 144, 50.80 ms for BpLsdDecoder and 3.25 ms for AVX2. On Hadamard 96, 11.32 ms and 0.36 ms.](charts/decoder-latency.svg)

The two-layer streaming experiment times the baseline from Python and the AVX2 decoder inside C++. These measurements include different call overheads. In a separate 100-round experiment, metacheck guidance increased failure counts in both sectors. The [revised paper](https://github.com/JVCSampaio/koszul4d-qec/releases/tag/preprint-v2) explains the limits of the single-round results.

[Timing data](https://github.com/JVCSampaio/koszul4d-qec/blob/main/docs/v03_reviewer_audit.json) · [Verification script](https://github.com/JVCSampaio/koszul4d-qec/blob/main/scripts/verify_all_fast.py) · [LaTeX source](https://github.com/JVCSampaio/koszul4d-qec/blob/main/paper/koszul4d_preprint.tex)

## [QuditStim](https://github.com/JVCSampaio/quditstim)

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

## [Squid9070](https://github.com/JVCSampaio/squid9070)

I built a C++20/HIP inference engine for the Radeon RX 9070 XT. I use memory bandwidth, cache residency and token latency to decide which kernels to optimize. The [experiment log](https://github.com/JVCSampaio/squid9070/blob/main/EXPERIMENTS.md) includes designs that made inference slower.

A [six-run KAT-Coder benchmark](https://github.com/JVCSampaio/squid9070/blob/main/benchmarks/kat-2026-12-12.json) reached **169.92 tokens/s** at batch size one. After building the engine, use the local GGUF to repeat the test and save the timings and model hash.

```powershell
python scripts\reproduce.py kat --model "D:\models\KAT-Coder-V2.5-Dev-APEX-dynamic-v2.gguf"
```

[Benchmark protocol and results](https://github.com/JVCSampaio/squid9070/blob/main/BENCHMARKS.md) · [Numerical checks](https://github.com/JVCSampaio/squid9070/blob/main/QUALITY.md)

## [Odd-Lens-QEC](https://github.com/JVCSampaio/odd-lens-qec)

I combine exact distance searches, Stim circuit generators and a C++20 BP+OSD-0 decoder. For the 81-qubit lens code, changing the order of the CNOT gates raises the measured star-hook distance from 3 to 4 in the enumerated fault model.

[Run the verification suite](https://github.com/JVCSampaio/odd-lens-qec/blob/main/scripts/verify_all_2min.py) · [Archived release on Zenodo](https://doi.org/10.5281/zenodo.24917152)

## [llama.cpp · HIP contribution](https://github.com/ggml-org/llama.cpp/pull/33207)

I proposed a register-only way to apply packed signs to IQ2 and IQ3 grid values. I checked the arithmetic against a byte-wise reference on an RX 9070 XT across all five grid tables.

## Collaboration

I'm open to sponsored research, industrial R&D partnerships, paid proofs of concept and research engineering opportunities.

**Tools** · C++20 · Python · HIP/ROCm · SIMD/AVX2 · Stim · Rust
