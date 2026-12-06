# João Vitor Sampaio

I write GPU kernels and LLM inference runtimes, mostly for AMD RDNA 4.
Computer science at Estácio, graduating December 2026. Rio de Janeiro, Brazil.
[LinkedIn](https://www.linkedin.com/in/jvcsampaio)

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

## Tools

**[forgehand](https://github.com/JVCSampaio/forgehand)** is an MCP server that hands
a bounded coding task to a local model. The work runs in its own Git worktree,
touches only declared paths and runs only approved commands; the caller gets a
receipt and a patch to review instead of the whole transcript.

## Applied AI and data

- **[pergunteoee](https://github.com/JVCSampaio/pergunteoee)**: questions in
  Portuguese about factory OEE, output and downtime, answered with SQL that is
  parsed and checked before it runs on read-only DuckDB.
  [Demo in the browser](https://jvcsampaio.github.io/pergunteoee/).
- **[opsatlas](https://github.com/JVCSampaio/opsatlas)**: a tablet assistant for
  standard operating procedures on a production line. It answers from the
  procedure in force and abstains when none exists.
  [Demo](https://jvcsampaio.github.io/opsatlas/).
- **[dataforge](https://github.com/JVCSampaio/dataforge)**: incremental ingestion
  with a data-quality report per run, PostgreSQL and a FastAPI layer.

C++, HIP/ROCm, Python, SQL, Rust.
