# Agent-Venus 35BA3B · Q5_K_M · ShaetherLm Kit for Strata on Windows

**35B parameters (3B active) | 16 GB VRAM | 32 GB RAM | 133K context.**

**Local AI for agent tools, coding and long conversations on Windows.** Run the original inclusionAI Agent-Venus model, using bartowski’s Q5_K_M GGUF and an experimental community conversion for Strata. The kit is separate from the ShaetherLm application.

[**Discover ShaetherLm 1.7.0 and get the Windows kit v1.0 →**](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.7.0/ShaetherLm_Strata_Agent-Venus-35BA3B-Q5_K_M_Windows_Kit_v1.0.zip.sha) · [Hugging Face model card](https://huggingface.co/sebast242/Agent-Venus-35BA3B-Q5-K-M-STRATA) · [Explore the workspace](https://huggingface.co/spaces/sebast242/ShaetherLm)

## Configuration

| | Reference configuration |
| --- | --- |
| Model | Agent-Venus-35BA3B · MoE 35B total / 3B active |
| Quantization | Q5_K_M · native text inference |
| Runtime | Strata 0.2.44 · Control 0.1.96 · q4-lite CUDA 13 engine 0.1.94 |
| Starter context | 133,120 tokens · KV int8 · High reasoning effort |
| Reference PC | Windows 11 · RTX 5070 Ti 16 GB · 32 GB RAM |
| Download / disk | ~42.4 GB downloaded · **115 GiB free SSD** during installation |
| Local API | `http://127.0.0.1:8199/v1` |
| Model ID | `agent-venus-35ba3b-q5-k-m` |

## Real local session

<a href="images/agent-venus-q5-k-m-console.png"><img src="images/agent-venus-q5-k-m-console.png" alt="Strata Console showing Agent-Venus Q5_K_M running locally at 65.7 tokens per second engine run average, 103190 tokens of context and 15.2 GiB VRAM" width="100%"></a>

*Click to enlarge the Strata Console capture.*

| Observed in the screenshot | Value |
| --- | ---: |
| Engine run average (generation) | 65.7 tok/s |
| Last five requests (generation) | 50.6–64.7 tok/s |
| Last request context | 103,190 / 133,120 tokens |
| VRAM usage | 15.2 / 15.9 GiB |
| Total system RAM usage | 28.1 / 31.9 GiB |

This is a real session snapshot with XHigh reasoning and substantial prompt-cache reuse, not a standardized benchmark or a guarantee of speed on another machine. The starter profile uses High reasoning.

## Real-world coding test: Godot

In a local ShaetherLm session, Agent-Venus Q5_K_M extended an existing 3D reconstruction of the Great Pyramid of Giza from a 35 m to a 50 m descending passage, preserving the exterior, entrance and collisions. The next task added warm lighting and moved the player spawn closer to the entrance. Both changes were verified with actual player movement, automated checks and a manual F5 playtest, in approximately 14 and 12 minutes respectively. This is a practical example with an existing project and reusable tools, not a standardized coding benchmark.

## Get started

1. Download ShaetherLm and the **Agent-Venus Q5_K_M Windows Kit v1.0** ZIP from the [release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0). Extract the kit into a new writable SSD folder.
2. Run `INSTALL.cmd`. It downloads the pinned GGUF and runtime, verifies checksums, converts the weights locally, and checks the offline launch plan. Installation does not start inference.
3. In ShaetherLm, select **Settings → Connection → Strata**, choose the kit folder and start the server. Alternatively launch `START.cmd` and use the local compatible API. Choose one launch method and stop other local Strata servers first.
4. Keep **Read images** off. This kit is **text-only**, with no Loop adapter, native vision projector or desktop automation. Use a separate test Workspace for agent commands.

[English illustrated guide](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.7.0_Guide_EN.pdf) · [Guide français](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.7.0_Guide_FR.pdf)

## Vision and computer use (upstream Agent-Venus)

The original Agent-Venus model is multimodal and is trained for screenshot-based computer use. The kit's included README links to the upstream model and GGUF repository. For the visual capabilities and desktop action tools, see:

- **Vision:** [original model and setup](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) · [GGUF vision projector (F16)](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/blob/c851f85043b1b617f42638578c31ad9e7c210896/mmproj-Agent-Venus-35BA3B-f16.gguf) · [BF16 projector](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/blob/c851f85043b1b617f42638578c31ad9e7c210896/mmproj-Agent-Venus-35BA3B-bf16.gguf).
- **Computer use (CUA):** [official Agent-Venus CUA skill](https://github.com/inclusionAI/Agent-Venus/blob/main/skills/agent-venus-cua/SKILL.md) · [19 desktop tool definitions](https://github.com/inclusionAI/Agent-Venus/blob/main/codebook/osworld-verified/tools.json). The upstream guide includes a synthetic blue-button test that checks structured coordinates without clicking anything on the real desktop.

These are capabilities of the upstream model, available through a compatible multimodal runtime and a separately integrated, user-authorized desktop tool executor. **The current ShaetherLm Strata Windows kit v1.0 is text-only; it does not install a projector or expose these desktop tools.** Native vision and desktop control have not yet been validated in this kit. Keep Read images off when using this particular server.

<details>
<summary>Conversion, integrity and recovery</summary>

The original Q5_K_M GGUF is retained. The installer normalizes singleton dimensions, prepares the 40-layer trunk, excludes the MTP block and extracts the PLE table with byte verification. To accommodate Strata's matching gate/up tensor types, twelve expert projections are requantized to Q8_0. This adaptation is lossy; it is not an official model release or an unchanged quantization. The expert profile starts neutral and learns locally.

Reuse a verified original by placing `Agent-Venus-35BA3B-Q5_K_M.gguf` in the kit's `models` folder before installation. The expected size is 41,774,162,080 bytes and SHA-256 is `8850629d285f40015131b6c8365755263384cda1481cb8ad1a88c086b0b1c46f`. The distributable ZIP does not contain model weights, runtime binaries or private settings.

Use `START.cmd --check` to validate the launch plan without loading the GPU. See the included README for download recovery and installation details.

</details>

## Credits and sources

- [Original inclusionAI Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) · [bartowski GGUF, pinned revision](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/tree/c851f85043b1b617f42638578c31ad9e7c210896) · both model cards declare Apache 2.0.
- [Strata 0.2.44](https://github.com/Niko1221/Strata/releases/tag/v0.2.44) · [q4-lite CUDA 13 engine 0.1.94](https://github.com/Niko1221/Strata/releases/tag/v0.2.42).
- [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm) · optional proprietary freeware client.

Community deployment kit prepared by **Sébast242**. Upstream projects remain credited to their respective authors.
