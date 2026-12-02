<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/banner-oneiron-night.png">
  <img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/banner-oneiron-day.png" width="830" alt="oneiron. Open-source memory engine for AI agents.">
</picture>

Oneiron is an open-source memory engine for AI agents, written in Rust. An agent saves memories to a local vault and
recalls them in a later session. Each saved entry records where it came from. Embed Oneiron as a Rust library, or run
its daemon and connect over HTTP or MCP.

Oneiron is pre-release. There is no release yet, so you build it from source:
[quickstart](https://github.com/oneiron-dev/oneiron#agent-quickstart).

## Projects

<p><a href="https://github.com/oneiron-dev/oneiron"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-oneiron.png" width="390" alt="Oneiron. Long context memory engine for AI agents. Agents save and recall memories in a local vault over HTTP or MCP. Pre-release." title="oneiron"></a> <a href="https://github.com/oneiron-dev/oneiron-hub"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-oneiron-hub.png" width="390" alt="oneiron-hub. Default skill library for Oneiron vaults, read by the engine as its first skill hub." title="oneiron-hub"></a> <a href="https://github.com/oneiron-dev/swarm-memory"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-swarm-memory.png" width="390" alt="Swarm memory. The logs of 46 AI agents over 535 days in the AI Village, read with Oneiron and turned into a book you scroll. Every line cites its source. AI Swarm Dynamics Hackathon, 2026." title="swarm-memory"></a> <a href="https://github.com/oneiron-dev/muse-glimmer-afterglow"><img src="https://raw.githubusercontent.com/oneiron-dev/.github/main/profile/assets/card-muse-glimmer-afterglow.png" width="390" alt="Muse Glimmer Afterglow. A personal Muse Glimmer that learns your facts and procedures while you sleep. Meta AI Developer Hackathon entry." title="muse-glimmer-afterglow"></a></p>

- **[oneiron](https://github.com/oneiron-dev/oneiron)**: the memory engine. Agents save and recall memories in a local
  vault over HTTP or MCP. Pre-release.
- **[oneiron-hub](https://github.com/oneiron-dev/oneiron-hub)**: the default skill library for Oneiron vaults, read by
  the engine as its first skill hub.
- **[swarm-memory](https://github.com/oneiron-dev/swarm-memory)**: the logs of 46 AI agents over 535 days in the AI
  Village, read with Oneiron and turned into a book you scroll. Every line cites its source. AI Swarm Dynamics
  Hackathon, 2026.
- **[muse-glimmer-afterglow](https://github.com/oneiron-dev/muse-glimmer-afterglow)**: a personal Muse Glimmer that
  learns your facts and procedures while you sleep. Meta AI Developer Hackathon entry.
- **[afterglow](https://github.com/oneiron-dev/afterglow)**: run Muse Glimmer 30B on a 4090 or a Mac, snapshot its KV
  cache, and retrain it at night (the tools made before that hackathon).

## Models on Hugging Face

- **[Granite 4.2 8B DFlash2 draft](https://huggingface.co/oneiron-dev/granite-4.2-8b-dflash2-GGUF)**: a 0.44 GB
  speculative-decoding draft for IBM Granite 4.2 8B in llama.cpp. On 52 held-out prompts it decodes at 1.66× plain
  decode speed (one request at a time, one RTX 4090); open chat gains nothing (0.97×).
- **[Afterglow DFlash drafter](https://huggingface.co/oneiron-dev/afterglow-dflash-drafter)**: Meta's DFlash drafter
  for Muse Glimmer 30B, tuned on agent turns. It is not faster overall than Meta's own file (1.58× against 1.62× over
  the target alone); it is a starting point for retraining.

Website: [oneiron.dev](https://oneiron.dev). Code: [github.com/oneiron-dev](https://github.com/oneiron-dev). Models: [huggingface.co/oneiron-dev](https://huggingface.co/oneiron-dev). Write to us: contact@oneiron.dev.
