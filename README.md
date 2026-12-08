# João Vitor Sampaio

Independent computer scientist developer & quantum error correction explorer. I write GPU kernels and LLM inference runtimes, mostly for
AMD RDNA 4. Rio de Janeiro, Brazil.

## GPU and inference

**[squid9070](https://github.com/JVCSampaio/squid9070)** is an LLM inference engine
in C++20 and HIP built for one card, the RX 9070 XT. At batch size 1 it decodes a
35B mixture-of-experts model at 174.91 tokens/s, 2.06× stock `llama.cpp` HIP on
the same GPU, with logits matched against `llama.cpp`. It also documents what
RDNA 4 and the Windows driver do to a single-user workload: allocation-level
residency demotion, a 12.4 GiB eviction cliff, graph launches that sit unflushed.

**[llama.cpp#33207](https://github.com/ggml-org/llama.cpp/pull/33207)** (open):
register-only sign negation for the IQ2 and IQ3 quant formats in the HIP backend.
22.4 % fewer vector ALU instructions on RDNA 4, bit-exact over every grid and sign
combination, compiled for six AMD targets from RDNA 2 to MI300X.

## Quantum error correction

**[odd-lens-qec](https://github.com/JVCSampaio/odd-lens-qec)** is a header-only C++20
min-sum BP + OSD-0 decoder with Python bindings, an exact bitmask minimum-distance
certifier, and Stim circuit generators for compact qLDPC codes: 3D lens-space codes
`[[81, 3, 5]]` and `[[153, 3, 6]]`, and a non-abelian two-block group algebra code
`[[96, 8, 8]]`.

**[koszul4d-qec](https://github.com/JVCSampaio/koszul4d-qec)** is a family of 4D
Koszul single-shot qLDPC codes with `k = 12` and no 4-cycles, including
`[[126, 12, 7]]` and `[[144, 12, 8]]` with exact distance, interleaved Stim
circuits, and an AVX2 decoder that runs eight BP instances side by side in SIMD
registers without falling back to OSD.

C++, HIP/ROCm, Python, Stim, Rust.
