# João Vitor Sampaio

**Independent researcher & research engineer** · Rio de Janeiro, Brazil

[ORCID 0009-0007-5090-0524](https://orcid.org/0009-0007-5090-0524) · [Publications & software](#publications-and-software-archives) · [Contact](mailto:costa.sampaio163@gmail.com)

I design quantum error-correcting codes and build decoders and simulators to test them.

**How much syndrome history does a decoder need to recover reliably?**

I publish distance certificates, circuit-level simulations and experiments that changed my mind. I also write GPU kernels for language model inference on AMD hardware.

[Quantum error correction](#quantum-error-correction-and-fault-tolerance) · [Quantum simulation](#quantum-simulation) · [High-performance computing](#high-performance-computing)

## Featured research

| Project | Research question | Start here |
| --- | --- | --- |
| [Koszul4D Universal Logic](https://github.com/JVCSampaio/koszul4d-universal-logic) | How can you run addressable CNOTs and magic-state injection inside a 30-logical 4D block with only +1 CNOT layer and zero excess spectator crosstalk? | [Run the certificate suite](https://github.com/JVCSampaio/koszul4d-universal-logic/blob/main/scripts/verify_all_certificates.py) |
| [Lipschitz 4D Toric Codes](https://github.com/JVCSampaio/lipschitz-4d-qec) | Can weight-6 4D toric quotients break $d^2/n = 2/3$, self-correct thermally without gadget penalties, and run in 72–90 trapped-ion qubits? | [Run the theorem verifier](https://github.com/JVCSampaio/lipschitz-4d-qec/blob/main/scripts/verify_all_theorems.py) |
| [Koszul4D-QEC](https://github.com/JVCSampaio/koszul4d-qec) | How quickly can a decoder use two layers of syndrome data? | [Run the checks](https://github.com/JVCSampaio/koszul4d-qec#quick-start) |
| [PACF · Fermionic Encodings](https://github.com/JVCSampaio/fermion-parity-qec) | How few qubits can simulate 2D spinful Fermi–Hubbard interactions with weight-2 Hubbard-$U$ and flag-free $d_{\mathrm{circ}}=2$ error detection? | [Run the verification suite](https://github.com/JVCSampaio/fermion-parity-qec/blob/main/tests/verify_all_d2.py) |
| [QuditStim](https://github.com/JVCSampaio/quditstim) | How often does recovery fail when the circuit uses three-level systems? | [Run a qutrit experiment](https://github.com/JVCSampaio/quditstim#quick-start) |

For an independent check of 3D lens-space distances and Stim circuits, [run the Odd-Lens verification suite](https://github.com/JVCSampaio/odd-lens-qec#verify-the-examples).

## Selected measurements

### Decoder latency

For the 144-qubit Koszul code, the AVX2 decoder reached **3.25 ms at the 99th percentile** with a two-layer window. The baseline includes Python call overhead, while the AVX2 timings come from inside C++. This limits direct speedup comparisons.

![Measured CPU p99 latency. On Koszul 144, 50.80 ms for BpLsdDecoder and 3.25 ms for AVX2. On Hadamard 96, 11.32 ms and 0.36 ms.](charts/decoder-latency.svg)

[Timing data](https://github.com/JVCSampaio/koszul4d-qec/blob/main/docs/v03_reviewer_audit.json) · [Verification script](https://github.com/JVCSampaio/koszul4d-qec/blob/main/scripts/verify_all_fast.py)

### Qutrit simulation throughput

On a Ryzen 5 5600, QuditStim ran **640 million two-cycle memory experiments per second** for the distance-three surface code at a physical error probability of 0.0003. Each experiment contributes to aggregate recovery counts.

![Simulation throughput for five qutrit codes. Surface distance 3 reached 1,269 million shots per second for one cycle and 640 million for two.](charts/qutrit-throughput.svg)

[Benchmark data](https://github.com/JVCSampaio/quditstim/blob/v0.1.1/benchmarks/bench_results.json) · [Wheel tests](https://github.com/JVCSampaio/quditstim/actions/workflows/wheels.yml)

## Quantum error correction and fault tolerance

### [Koszul4D Universal Logic](https://github.com/JVCSampaio/koszul4d-universal-logic)

I built and circuit-level verified a universal addressable logic stack on 4D single-shot trinomial Koszul codes (`K186 [[186, 30, 9*]]` and `K378 [[378, 36, <=12]]`): Depth-1 shifted Hodge `Fold-H`/`Fold-CZ`, complete 30/30 simple 6-regular gauging graphs, and universal **Depth-14 (+1 CNOT tick)** compression for selective $Z_0$ gauging, Surface Code ($d=5,7,9$) magic-state bridges, and 5-phase two-merge selective `CNOT`.

At $p = 10^{-3}$ (`SI1000-1x`, 50,000 shots), the $d=9$ magic bridge uses **7.19× fewer bare qubits** than a 30-logical planar Surface Code register (`695` vs. `4,996` bare; `8.68×` vs. `6,030` with $+25\%$ routing) with zero statistically significant excess spectator crosstalk against isolated bulk controls ($p_{\mathrm{Fisher}} \in [0.25, 1.00]$). Selective surgery still requires $O(d)$ rounds and $W \ge d+1$ decoding windows (whereas 4D bulk spectators hold `0 / 870,000` failures at $W=3$), and we report an explicit Pareto comparison against `IBM Gross [[144, 12, 12]]`.

[Certificate verifier](https://github.com/JVCSampaio/koszul4d-universal-logic/blob/main/scripts/verify_all_certificates.py) · [Manuscript source](https://github.com/JVCSampaio/koszul4d-universal-logic/blob/main/paper/koszul4d_universal_logic.tex)

### [Lipschitz 4D Toric Codes](https://github.com/JVCSampaio/lipschitz-4d-qec)

I generalized rotated 4D toric quotients to integer Lipschitz quaternions while preserving exact weight-6 stabilizers, degree-4 qubits, girth $>4$, and Hodge self-duality ($d_X = d_Z$). Symmetry-broken HiGHS MILP certifies `Q(2,1,1,0) = [[216, 6, 12*]]` and **`Q(2,1,1,1) = [[294, 6, 15*]]`**, exceeding the Microsoft 4D Hadamard ratio $d^2/n = 2/3$ at $d^2/n = 225/294 = 0.7653$ ($k d^2/n = 4.592$ vs. $4.000$, capturing $98.90\%$ of the continuous $d^2/n$ supremum).

Uncensored multi-threaded C++20 Davies thermal-bath KMC up to $t = 10^8$ (with `0/35` `BP+OSD-CS10` readout rescues) shows 20×–>200× longer passive memory lifetimes than the 486-qubit 4D cubic toric code at matched $w_S=6, J=1$. The repository also includes an exact non-crossing sheared $7\times 7$ AOD neutral-atom compiler (`15.38 -> 0` ghost hits, zero extra waves), heralded erasure simulations above $2.5\%$, and 1-flagged MCMR `[[54, 6, 6*]]` OpenQASM 3.0 circuits in `72`–`90` qubits (`20.6×` below break-even under trapped-ion Helios noise). All instances in this family remain fixed at $k=6$.

[Theorem verifier](https://github.com/JVCSampaio/lipschitz-4d-qec/blob/main/scripts/verify_all_theorems.py) · [Manuscript source](https://github.com/JVCSampaio/lipschitz-4d-qec/blob/main/paper/lipschitz4d_prx.tex)

### [Koszul4D-QEC](https://github.com/JVCSampaio/koszul4d-qec)

I studied four cyclic codes with 12 logical qubits each. I certified distances of **7 and 8** for the 126- and 144-qubit instances. For 180 and 216 qubits, the certified intervals are **8–10 and 8–12**.

In a separate 100-round experiment, metacheck guidance increased failure counts in both sectors. The [revised paper](https://github.com/JVCSampaio/koszul4d-qec/releases/tag/preprint-v2) explains the limits of the single-round results.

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

Try a noiseless memory experiment after [installing the package](https://github.com/JVCSampaio/quditstim/releases/tag/v0.1.1).

```python
from quditstim import QuditCode

code = QuditCode.builtin("pg23")
run = code.simulate(p=0, cycles=2, shots=4096, threads=1)
print(run.audit_passed, run.fails_corr, run.shots)  # True 0 4096
```

### [PACF · Compact fermionic encodings](https://github.com/JVCSampaio/fermion-parity-qec)

How many qubits does it take to simulate 2D spinful Fermi–Hubbard models while detecting every single-qubit circuit fault? Sharing one $X$-parity ancilla across spin layers cancels the ancilla identically out of every on-site Hubbard-$U$ interaction ($w(U) = 2$, $-50\%$ vs. GSE) at `1.500`–`1.583` qubits/spin-orbital, with flag-free Zero-Hook scheduling (`0/0` weight-1 DEM hooks in Stim 1.16.0), exact first-order $c_1$ analysis, idle-noise sensitivity audits, and exact continuous non-Clifford ($e^{-i\theta H}$) dimer verification (`1.72×`–`5.95×` lower state infidelity than GSE).

[Verification suite](https://github.com/JVCSampaio/fermion-parity-qec/blob/main/tests/verify_all_d2.py) · [Quantum manuscript source](https://github.com/JVCSampaio/fermion-parity-qec/blob/main/manuscript/pacf_d2_quantum.tex) · [Archived release on Zenodo](https://doi.org/10.5281/zenodo.25513573)

## High-performance computing

### [Squid9070](https://github.com/JVCSampaio/squid9070)

I built a C++20/HIP inference engine for the Radeon RX 9070 XT. I use memory bandwidth, cache residency and token latency to decide which kernels to optimize. The [experiment log](https://github.com/JVCSampaio/squid9070/blob/main/EXPERIMENTS.md) includes designs that made inference slower.

A [six-run KAT-Coder benchmark](https://github.com/JVCSampaio/squid9070/blob/main/benchmarks/kat-2026-12-12.json) reached **169.92 tokens/s** at batch size one. From the Squid9070 checkout, preview the benchmark command without downloading weights.

```powershell
python scripts\reproduce.py kat --dry-run
```

[Benchmark protocol and results](https://github.com/JVCSampaio/squid9070/blob/main/BENCHMARKS.md) · [Numerical checks](https://github.com/JVCSampaio/squid9070/blob/main/QUALITY.md)

### [RDNA4-AMD-Infer · Deployment](https://github.com/JVCSampaio/rdna4-amd-infer)

My fork of [SaloQT’s deployment toolkit](https://github.com/SaloQT/rdna4-amd-infer) collects Windows and Linux setup instructions for serving local models on a 16 GB RX 9070 XT. For my own kernel experiments, see [Squid9070](https://github.com/JVCSampaio/squid9070).

### [llama.cpp · Proposed HIP optimization](https://github.com/ggml-org/llama.cpp/pull/33207)

In [PR #33207](https://github.com/ggml-org/llama.cpp/pull/33207), I proposed a register-only way to apply packed signs to IQ2 and IQ3 grid values. I checked the arithmetic against a byte-wise reference on an RX 9070 XT across all five grid tables.

## Publications and software archives

| Work | Material |
| --- | --- |
| Koszul4D Universal Logic v0.1.1 | [Release v0.1.1](https://github.com/JVCSampaio/koszul4d-universal-logic/releases/tag/v0.1.1) · [LaTeX source](https://github.com/JVCSampaio/koszul4d-universal-logic/blob/main/paper/koszul4d_universal_logic.tex) · [CI verification](https://github.com/JVCSampaio/koszul4d-universal-logic/actions) |
| Lipschitz 4D Toric Codes v0.1.0 | [Repository & OpenQASM 3.0](https://github.com/JVCSampaio/lipschitz-4d-qec) · [LaTeX source](https://github.com/JVCSampaio/lipschitz-4d-qec/blob/main/paper/lipschitz4d_prx.tex) · [CI verification](https://github.com/JVCSampaio/lipschitz-4d-qec/actions) |
| PACF · Fermionic encodings | [DOI 10.5281/zenodo.25513573](https://doi.org/10.5281/zenodo.25513573) · [Quantum LaTeX source](https://github.com/JVCSampaio/fermion-parity-qec/blob/main/manuscript/pacf_d2_quantum.tex) |
| Koszul4D-QEC | [Software v0.3.1](https://doi.org/10.5281/zenodo.25004501) · [Preprint v2 archive](https://doi.org/10.5281/zenodo.25101527) · [Revised preprint (PDF)](https://github.com/JVCSampaio/koszul4d-qec/releases/download/preprint-v2/koszul4d_preprint.pdf) · [LaTeX source](https://github.com/JVCSampaio/koszul4d-qec/blob/main/paper/koszul4d_preprint.tex) |
| Koszul4D Trinomial v0.1.0 | [DOI 10.5281/zenodo.25513495](https://doi.org/10.5281/zenodo.25513495) · [LaTeX source](https://github.com/JVCSampaio/koszul4d-trinomial/blob/main/paper/koszul4d_trinomial.tex) |
| Single-Shot Escape v0.2.4 | [DOI 10.5281/zenodo.25513551](https://doi.org/10.5281/zenodo.25513551) · [Preprint source and verification suite](https://github.com/JVCSampaio/koszul4d-singleshot-escape) |
| QuditStim v0.1.1 | [DOI 10.5281/zenodo.25513451](https://doi.org/10.5281/zenodo.25513451) |
| Squid9070 · AMD inference | [DOI 10.5281/zenodo.25513622](https://doi.org/10.5281/zenodo.25513622) |
| Odd-Lens-QEC v0.1.0 | [DOI 10.5281/zenodo.24917152](https://doi.org/10.5281/zenodo.24917152) |

## Collaboration and contact

[Email me](mailto:costa.sampaio163@gmail.com) about independent reproductions, sponsored research, industrial R&D partnerships or research engineering roles.

**Tools** · C++20 · Python · HIP/ROCm · SIMD/AVX2 · Stim · OpenQASM 3.0 · HiGHS MILP · Rust
