### Mikhail Chechin · GPU numerics, measured

Full-stack engineer for 20 years (PHP / Laravel / Vue still pays the bills). For the
last year the work has been **numerical code on the GPU in Python and WGSL** — taking a
hot loop out of pure Python, restructuring it into batched GPU work, and then printing
the number instead of the claim.

That includes the boring half: the benchmark script, the accuracy column, and the
sentence that says where the result is worse.

**Selected work**

| | |
|---|---|
| **[numfast_stumpy](https://github.com/numfast/numfast_stumpy)** | A GPU backend for STUMPY's matrix profile that does not need CUDA — WGSL through wgpu, so it runs on AMD, Intel and Apple silicon. **22–24× faster than `stumpy.stump`** on one machine, and STUMPY's own 276 tests still pass. [Live demo →](https://numfast.github.io/numfast_stumpy/) |
| **[numfast](https://github.com/numfast/numfast)** | The kernel/extension framework behind it: one kernel source, several drivers, a frozen runtime |
| **[zvd_lab](https://github.com/mikech76/zvd_lab)** | Clean-room audit of a published "8×8, 5-symbol visual codec" claim — reproduced, measured, bounded. The log of hypotheses that were discarded is in the repo |
| **[sutro-problems](https://github.com/mikech76/sutro-problems)** | Small reproducible benchmark problems for the Sutro Group's energy-efficient learning research |

**How this usually helps someone**

- *"Our GPU path is slower than our CPU path"* — almost always one kernel launch per item; there is a fix
- *"We need this on a Mac / on AMD / on a laptop without CUDA"* — that is the whole point of WGSL
- Porting a quadratic loop to the GPU: all-pairs distance, sliding dot product, cross-correlation
- Auditing a published speed or accuracy claim — same data, one script, a table

**Contact** — mikech76@gmail.com · Telegram [@mikech76](https://t.me/mikech76)

`Python` · `WGSL` / WebGPU · `wgpu` · `numpy` · `PHP/Laravel`
