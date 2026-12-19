The original developer (@kazuho) does not intend to support hardware he does
not have access to, for two reasons:

* The speed of Citron can be maintained only by people who have access to the
  real devices.
* Supporting multiple devices leads to abstractions, which hinder
  hardware-specific optimizations.

He maintains support for the following devices:

| Hardware | OS | Model | Where | Notes |
|---|---|---|---|---|
| Radeon RX 7900 XTX (24 GB) | Linux | Qwen4-35B-A3B GSQ-RCO-IQ3_XXS | [`main`](https://github.com/kazuho/citron) | 256K-token context by default |
| MacBook Pro, M4 Pro (24 GB) | macOS | Qwen4-35B-A3B-UD-IQ1_S | [`macOS` branch](https://github.com/kazuho/citron/tree/macOS#readme) | About 10 GB memory footprint; short prompts decode at up to 87 tokens/s with MTP |

## Ports by others

| Hardware | Where | Author | Notes |
|---|---|---|---|
| Radeon RX 7900 XT (20 GB) | [nampham-us/citron-xt](https://github.com/nampham-us/citron-xt) | @nampham-us | See [#7](https://github.com/kazuho/citron/issues/7) |
| Radeon RX 9070 XT (16 GB, RDNA4) | [gdexkarma/citron](https://github.com/gdexkarma/citron/tree/community) | @gdexkarma | RDNA4 cooperative-matrix layout; 128K context in 16 GB; ~167 tokens/s decode, ~290 with DFlash2 and the `k8v4` KV cache. The `rdna4` branch has the layout fix alone. See [#5](https://github.com/kazuho/citron/pull/5) |
| Radeon RX 7900 XTX (24 GB), Windows | [rekaXua/citron_windows](https://github.com/rekaXua/citron_windows/tree/windows) (`windows` branch) | @rekaXua | Native Windows build with RubyInstaller, its MSYS2 toolchain and the AMD Adrenalin Vulkan driver; tested on Windows 10. Up to the model's 1,048,576-token context: K/V caches of some layers move to system memory when VRAM is short ([#15](https://github.com/kazuho/citron/pull/15)). Images on the CPU with `--mmproj`. See [#8](https://github.com/kazuho/citron/pull/8) |
| Radeon RX 6900 XT (16 GB, RDNA2) | [MakerViking/citron](https://github.com/MakerViking/citron) (`rdna2-6900xt` branch) | @MakerViking | Packed-dot kernels instead of WMMA, prefill batch 1024. Context auto-fits free VRAM: ~210K tokens, ~170K with DFlash2, with the display on another GPU. 64K benchmark: ~3,300–3,450 tokens/s prompt, 135 tokens/s decode, 150–223 with DFlash2. Image input (`--mmproj`) with a GPU encoder. See [#6](https://github.com/kazuho/citron/issues/6) |
| Radeon 680M (RDNA2 iGPU, 32 GB DDR5-4800), Windows | [mattn/citron](https://github.com/mattn/citron/tree/windows-rdna2) (`windows-rdna2` branch) | @mattn | Windows 11 (MSYS2 UCRT64) build with automatic Radeon GPU selection for Qwen4-35B-A3B-UD-IQ1_S. Adds wave32 DeltaNet verification (`qwen4_verify_delta` / `qwen4_delta_commit`), expert reuse in `qwen4_ffn_verify_down`, 2-row `tile_matvec` verification/draft matmuls, and direct Q4_K shared head + IQ4_NL embeddings for DFlash2 (saving 540 MB VRAM). ~21.3 tokens/s decode, 31.4–40.6 tokens/s with DFlash2 (width 8) |
| Radeon 880M (RDNA3.5 iGPU, 32 GB LPDDR5X), Linux | [Coolbuster10/citron](https://github.com/Coolbuster10/citron) (`radeon-igpu-next` branch) | @Coolbuster10 | Ryzen AI 300 laptops, tested on the 880M with Qwen4-35B-A3B GSQ-RCO-IQ3_XXS (base, Swift and SC117) and the DFlash2 drafter. Compute-only queue and a per-job time budget keep the desktop smooth and under amdgpu's 2 s timeout, with device-loss and invalid-output recovery. About 33 tokens/s decode, 60-70 with DFlash2 (about 32 on open prose, where the drafter switches itself off), about 470-500 tokens/s on a 49K-token prompt. Adds multi-model `--config` with hot-swap and `/v1/messages`. |

If you maintain a port, add it to this table.
