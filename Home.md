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
If you maintain a port, add it to this table.
