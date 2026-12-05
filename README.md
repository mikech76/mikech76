### Michael Chechin — GPU compute for big numeric data

I studied at Tomsk State University's Radiophysics Faculty (1998), in the Department
of Mathematical Logic and Design, and since 1997 I have built government portals, a
freight exchange, CRM and billing systems, and led a small development team. GPU
numerics is my main hobby now: Python and WGSL/WebGPU, where the rule is the same:
measure it, then claim it.

The GPU work is heavier: **large numeric workloads on the GPU**. Python on the host,
WGSL kernels on the device, arrays too big to loop over in Python, a little data
science on top, and AI coding agents where they genuinely save days.

The habit that does not change: **no claim without a script that prints the number on
your machine** — and the accuracy column standing next to the speed column.

**Selected work**

1. **[numfast](https://github.com/numfast/numfast)** — my own framework. Kernel and
   extension architecture for numeric computing: one WGSL source, several drivers
   (Vulkan, D3D12, Metal, plus an OpenGL fallback), a runtime that stays frozen while
   extensions are mounted on top of it. This is the base everything else stands on.

2. **[sutro-problems](https://github.com/mikech76/sutro-problems)** — work on the
   [Sutro Group](https://docs.google.com/document/d/1B9867EN6Bg4ZVQK9vI_ZqykZ5HEtMAHJ7zBGGas4szQ/edit)'s
   energy-efficient learning benchmarks: small reproducible problems (matmul, sparse
   parity, MNIST), fixes to their task data, and runs against their record tables.

3. **[numfast_stumpy](https://github.com/numfast/numfast_stumpy)** — a GPU backend for
   STUMPY's matrix profile that does not need CUDA. WGSL through wgpu, so it runs on AMD,
   Intel and Apple silicon: **22–24× faster than `stumpy.stump`** on one machine, and
   STUMPY's own 276 tests still pass. [Live demo →](https://numfast.github.io/numfast_stumpy/)

**What this is good for**

- *"Our GPU path is slower than our CPU path"* — almost always one kernel launch per item; there is a fix
- *"We need this on a Mac / on AMD / on a laptop without CUDA"* — that is the whole point of WGSL
- Porting a quadratic loop to the GPU: all-pairs distance, sliding dot product, cross-correlation
- Auditing a published speed or accuracy claim — same data, one script, a table
- Batch numeric work where the data no longer fits in comfortable Python loops

**How I work**

I build with AI coding agents — the harness is mine, the results are not taken on trust.
Every number above comes from a script in the repository that anyone can run, and every
port is checked against the project's own test suite before I show it to anyone. That is
the part I would like to be judged on.

**Contact** — mikech76@gmail.com · Telegram [@mikech76](https://t.me/mikech76)

`Python` · `WGSL` / WebGPU · `wgpu` · `numpy` · `PHP / Laravel` · `PostgreSQL / MySQL`
