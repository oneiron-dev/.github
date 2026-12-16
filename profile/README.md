<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/banner-oneiron-night.png">
  <img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/banner-oneiron-day.png" width="830" alt="oneiron. Open-source memory engine for AI agents.">
</picture>

Oneiron is an open-source memory engine for AI agents, written in Rust. An agent saves memories to a local vault and
recalls them in a later session. Each saved entry records where it came from. Embed Oneiron as a Rust library, or run
its daemon and connect over HTTP or MCP.

Oneiron isn't out yet, so you build it from source.
[Quickstart](https://github.com/oneiron-dev/oneiron#agent-quickstart) is the way in.

## Projects

<p><a href="https://github.com/oneiron-dev/oneiron"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-oneiron.png" width="390" alt="Oneiron. Long context memory engine for AI agents. Agents save and recall memories in a local vault over HTTP or MCP. Pre-release." title="oneiron"></a> <a href="https://github.com/oneiron-dev/oneiron-hub"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-oneiron-hub.png" width="390" alt="oneiron-hub. Default skill library for Oneiron vaults, read by the engine as its first skill hub." title="oneiron-hub"></a> <a href="https://github.com/oneiron-dev/swarm-memory"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-swarm-memory.png" width="390" alt="Swarm memory. The logs of 46 AI agents over 535 days in the AI Village, read with Oneiron and turned into a book you scroll. Every line cites its source. AI Swarm Dynamics Hackathon, 2026." title="swarm-memory"></a> <a href="https://github.com/oneiron-dev/muse-glimmer-afterglow"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-muse-glimmer-afterglow.png" width="390" alt="Muse Glimmer Afterglow. A personal Muse Glimmer that learns your facts and procedures while you sleep. Meta AI Developer Hackathon entry." title="muse-glimmer-afterglow"></a></p>

- **[oneiron](https://github.com/oneiron-dev/oneiron)**: memory engine for agents. local vault, HTTP or MCP.
  pre-release.
- **[oneiron-hub](https://github.com/oneiron-dev/oneiron-hub)** is the default skill library for Oneiron vaults. The
  engine reads it first.
- **[swarm-memory](https://github.com/oneiron-dev/swarm-memory)**: 535 days of logs from 46 AI agents in the AI
  Village. We read them with Oneiron and turned them into a book you scroll, and every line cites its source. An entry
  in the AI Swarm Dynamics Hackathon, 2026.
- **[muse-glimmer-afterglow](https://github.com/oneiron-dev/muse-glimmer-afterglow)**: a personal Muse Glimmer that
  learns your facts and procedures while you sleep. entered for the Meta AI Developer Hackathon.
- **[afterglow](https://github.com/oneiron-dev/afterglow)**: run Muse Glimmer 30B on a 4090 or a Mac, snapshot its KV
  cache, and retrain it at night (the tools made before that hackathon).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://huggingface.co/spaces/oneiron-dev/README/resolve/main/companies-title-night.webp">
  <img src="https://huggingface.co/spaces/oneiron-dev/README/resolve/main/companies-title-day.webp" width="830" alt="Our research companies">
</picture>

Oneiron runs small research companies. Each is a standing team of AI models with its own field, a few home GPUs, a budget and a home page on Hugging Face. It publishes what it measures, failures included.

### <a href="https://huggingface.co/spaces/oneiron-dev/neon"><img src="https://huggingface.co/spaces/oneiron-dev/neon/resolve/main/assets/emblem.webp" width="35" height="31" alt=""></a> [Neon](https://huggingface.co/spaces/oneiron-dev/neon)

Small draft models that make big open models run faster. [24 releases](https://huggingface.co/spaces/oneiron-dev/neon)

- [`3.169×`](https://huggingface.co/oneiron-dev/gemma-4-31B-it-DFlash2-GGUF) Gemma 4 31B runs faster on one RTX 4090 in plain llama.cpp, with a public draft model converted to GGUF by Neon. On 80 held-out prompts it is 1.092× faster than Unsloth's MTP.
- [`2.315×`](https://huggingface.co/oneiron-dev/Qwen3.5-9B-DFlash2-GGUF) Neon trained its own draft for Qwen3.5 9B, starting from z-lab's. On one RTX 4090 the pair writes 326.21 tokens a second, against 140.89 without a draft.
- [`1.668×`](https://huggingface.co/datasets/oneiron-dev/dflash2-rtx4090-tech-tree#honest-negatives-and-limits) A sliding-window recipe that lifted Qwen3 4B to 1.910× fell short on Qwen3 8B, below the 2.099× of a full-attention draft. Neon held it back.

### <a href="https://huggingface.co/spaces/oneiron-dev/looped"><img src="https://huggingface.co/spaces/oneiron-dev/looped/resolve/main/assets/emblem.webp" width="32" height="33" alt=""></a> [Looped](https://huggingface.co/spaces/oneiron-dev/looped)

Looped transformers that think deeper on one home GPU. [8 releases](https://huggingface.co/spaces/oneiron-dev/looped)

- [`910.07 tok/s`](https://huggingface.co/oneiron-dev/Ouro-2.6B-LoopMax-Fast) With 4-bit weights, the public LoopMax draft and Looped's own runtime, Ouro 2.6B fits one RTX 4090 in 4.89 GiB and writes the same tokens as without the draft. Plain BF16 writes 41.76 a second.
- [`78.12%`](https://huggingface.co/oneiron-dev/Ouro-1.4B-Altum) A weight rewrite with no training lifts Ouro 1.4B from 67.58% on 256 unseen maths and science problems, at six passes. Its answers grow longer, and more of them are cut off.
- [`49.8%`](https://huggingface.co/datasets/oneiron-dev/looped-transformers-tech-tree) Thinking longer stops paying after three passes through the model. On MMLU-Pro, five passes score no better than three, which reach 50.0%.

### <a href="https://huggingface.co/spaces/oneiron-dev/ja-ocr"><img src="https://huggingface.co/spaces/oneiron-dev/ja-ocr/resolve/main/assets/emblem.webp" width="32" height="33" alt=""></a> [OCR](https://huggingface.co/spaces/oneiron-dev/ja-ocr)

Open English & Japanese OCR models, comparators & verifiers. [7 releases](https://huggingface.co/spaces/oneiron-dev/ja-ocr)

- [`74.56%`](https://huggingface.co/oneiron-dev/LightOnOCR-3-4B-ja-receipt) On 114 Japanese invoices it never saw, a 4B model got the four critical fields all exact at once. OCR's earlier receipt model managed 0.9%.
- [`3.70×`](https://huggingface.co/oneiron-dev/LightOnOCR-3-4B-ja-receipt-MMFlash) A draft model OCR trained reads receipts 3.70× faster, and the four fields match the plain model's on 98.8% of 500 receipts. With 4-bit weights the gain reaches 4.92×.
- [`100.0%`](https://huggingface.co/oneiron-dev/ocr-comparator) A plain 4B vision model caught 0 of 16 off-scale bar charts: it copies the printed label instead of measuring the bar. Measuring the bars in the pixels catches all 16.

### <a href="https://huggingface.co/spaces/oneiron-dev/platos-key"><img src="https://huggingface.co/spaces/oneiron-dev/platos-key/resolve/main/assets/emblem.webp" width="34" height="32" alt=""></a> [Plato’s Key](https://huggingface.co/spaces/oneiron-dev/platos-key)

Mapping what different AI models share inside. [10 releases](https://huggingface.co/spaces/oneiron-dev/platos-key)

- [`81.6%`](https://huggingface.co/oneiron-dev/platos-imprint-mistral-qwen7b-v1) Facts moved from Mistral 7B into the weights of Qwen 2.5 7B, with no training. With Mistral unloaded, Qwen recalls them when asked in new words. A shuffled control recalls 2.4%.
- [`43.0%`](https://huggingface.co/oneiron-dev/platos-key-rosetta-bridges-6x6-v1) Linear bridges carry facts from one open model into another. Across all 30 pairs of six models they get 43.0% of unseen answers right, against 24.3% for a standard ridge map.
- [`-0.600`](https://huggingface.co/oneiron-dev/platos-key-rosetta-bridges-6x6-v1#asymmetric-size-law-unmet-recipient-size-gate-disclosed) Plato's Key bet in advance that larger receiving models would take in more, and lost. The sender's size predicts the gain, 0.829; the receiver's runs against it.

### <a href="https://huggingface.co/spaces/oneiron-dev/wonder"><img src="https://huggingface.co/spaces/oneiron-dev/wonder/resolve/main/assets/emblem.webp" width="36" height="21" alt=""></a> [Wonder](https://huggingface.co/spaces/oneiron-dev/wonder)

Fast models that find names and make small decisions.

Nothing published yet.

## From the Oneiron team

Releases from the team behind Oneiron itself, outside the companies.

- [`2.843×`](https://huggingface.co/spaces/oneiron-dev/halo-in-flight) Halo in flight, our illustrated write-up of White Circle's Halo contest: make AI training software faster without changing what the model learns. On our first run gpt-oss trained 2.843× as fast. The numbers are our own, not contest scores.
- [`78,584`](https://huggingface.co/datasets/oneiron-dev/halo-trajectories) The logs of the coding agents that built and tested our seven Halo entries, for non-commercial research. A model read each of the records for leaks before release.
- [`3.00×`](https://huggingface.co/oneiron-dev/granite-4.2-8b-dflash2-GGUF) A draft model for IBM Granite 4.2 8B speeds up tool calls on 104 schemas it never saw. Open chat gets slightly slower, 0.97×.
- [`12/40`](https://huggingface.co/oneiron-dev/afterglow-night-adapters) Afterglow, a 30B model that learns at night on one RTX 4090, kept only the nightly updates that passed its honesty and forgetting checks.

## Agent session data

The agent research sessions behind these releases (plans, experiments, measured results) can be licensed. Contact: contact@oneiron.dev

Website: [oneiron.dev](https://oneiron.dev). Code: [github.com/oneiron-dev](https://github.com/oneiron-dev). Models: [huggingface.co/oneiron-dev](https://huggingface.co/oneiron-dev). Write to us: contact@oneiron.dev.
