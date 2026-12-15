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

If you maintain a port, add it to this table.
