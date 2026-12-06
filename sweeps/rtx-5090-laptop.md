# RTX 5090 laptop: sweeps and studies

Deep dives for Qwen4-35B-A3B MTP on the RTX 5090 Laptop GPU (24 GB). The row and footnote live in the main [speed table](../README.md#speed-table).

Setup for every section: my RTX 5090 laptop (llama.cpp sees 23,981 MiB), Linux/CUDA, llama.cpp b13005 (`0a069810e`), unsloth UD-IQ4_XS. The desktop runs on the integrated GPU, so the 5090 holds nothing else (16 MiB in use with the server stopped). Measured Dec 6 2026.

### RTX 5090 laptop 24GB: serve.sh A/B, MTP off against MTP on
*by [@sudoingX](https://x.com/sudoingX)*

`./serve.sh --no-mtp`, then `./serve.sh` (the fast preset: 131,072 window, f16 cache), with `probe.py` against each: the is_prime chat, greedy, 512 tokens out, one warmup and then 3 runs, decode from the server's timings. VRAM from `nvidia-smi` after serve.sh's first request.

| arm | run 1 | run 2 | run 3 | median | drafts accepted | VRAM |
|---|---|---|---|---|---|---|
| MTP off | 132.54 | 134.04 | 134.04 | 134.0 | | 22,578 MiB |
| **MTP n-max 2** | 209.29 | 212.71 | 216.73 | **212.7** | 317/387 = 82% | 23,876 MiB |

- **+59% (1.59x)** at the same window and cache. The 3090's +45% ran on b12974 at an 8K window, so the gap between the two cards isn't the card alone.
- MTP takes 1,298 MiB of VRAM at this window, against 776 MiB at an 8K window on the 3090, so its cost grows with the window.
- Deeper in the window, from an earlier run of the same command: 160.68 tok/s at 130,816 deep with MTP on, 36.4 s to the first token (3,604.5 tok/s prefill), 76.2% of drafts accepted. There's no MTP-off run at that depth on this laptop yet, so treat it as a screen.

### RTX 5090 laptop 24GB: `long` steps itself down to 270,336
*by [@sudoingX](https://x.com/sudoingX)*

`./serve.sh long` asks for 278,528 with a q4_0 cache and MTP on, the validated ceiling on the 3090. The laptop has a little less VRAM to give, and serve.sh walked the window down on its own:

| window | what happened |
|---|---|
| 278,528 | loaded, but MTP's 64 MiB h_nextn buffer didn't fit, and llama.cpp moved those rows to system RAM, so serve.sh stopped it |
| 274,432 | loaded and passed `/health`, then died on the first request (`cublasCreate_v2`: the resource allocation failed) |
| **270,336** | served, 23,942 MiB in use |

`probe.py` at 270,336: 206.01 / 211.98 / 212.19 tok/s, median **212.0**, 318/383 = 83% of drafts accepted. At shallow depth the q4_0 cache with MTP runs as fast as f16 with MTP (212.7).

Both failure modes showed up on real hardware: the MTP buffer landing in system RAM at load, and the load that passes `/health` and dies on its first request. A launcher that only waits for `/health` would have handed you the 274,432 server.
