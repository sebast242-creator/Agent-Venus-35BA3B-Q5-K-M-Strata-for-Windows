# Agent-Venus 35BA3B · Q5_K_M · Text & Vision for Windows

**35B parameters · 3B active · Tested on an RTX 5070 Ti with 16 GB VRAM and 32 GB RAM**

Run Agent-Venus locally with Strata for coding, agent tools and long conversations. The **Vision kit** also reads screenshots and images on your PC. The BF16 image encoder uses dynamic GPU vision by default, with local CPU fallback when needed.

[**Get ShaetherLm 1.8.0 and the Vision kit →**](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0) · [Hugging Face model card](https://huggingface.co/sebast242/Agent-Venus-35BA3B-Q5-K-M-STRATA) · [Explore the workspace](https://huggingface.co/spaces/sebast242/ShaetherLm)

## Install Vision v1.3

**Current kit: Strata 0.2.49 · Control & q4-lite CUDA 13 engine 0.1.101.**

In the release assets, choose the ZIP ending in **`_VISION_Windows_Kit_v1.3.zip`**. Extract it into a **new folder** on an SSD. Choose one installation method.

| Your setup | Run in the new Vision folder | Download | Free SSD space |
| --- | --- | ---: | ---: |
| Starting from scratch | `INSTALL.cmd` | ~43.45 GB | 115 GiB |
| Already using a complete Agent-Venus Q5_K_M text or Vision kit | `REUSE-TEXT-KIT.cmd` | ~1.68 GB | 5 GiB |

**Reusing an existing text or Vision kit?** Enter the installed root folder containing the original GGUF and prepared weights when prompted. Vision reads the existing weights in place, so keep both folders. The servers have separate settings, logs and expert caches.

**Only need text?** Use the same Vision kit and leave **Read images** off. The older text kit is only needed if you choose to reuse its weights. [Vision SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Agent-Venus-35BA3B-Q5_K_M_VISION_Windows_Kit_v1.3.zip.sha)

## Connect ShaetherLm

1. Download `ShaetherLm.1.8.0.exe` separately from the [release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0). Use the build that displays **On · Strata only (local)** under **Read images**.
2. Wait for the installer to verify the files and check the launch plan. Stop any running Strata server. In **Settings → Connection → Strata**, choose the Vision kit folder.
3. For Vision, check **Read images**, review the context and memory settings, then start Strata. Once ready, attach an image in chat or use `see_image` in a test workspace.

**Image privacy** · With Read images on, both paths use local Strata. If local analysis fails, ShaetherLm reports the error without sending the image to Groq. With the box off, image analysis uses Groq's cloud service and requires an API key. Keep it off for the text kit.

[English illustrated guide](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.8.0_Guide_EN.pdf) · [Guide français](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.8.0_Guide_FR.pdf)

## Try the blue button test

Attach `diagnostics/TEST-VISION.png` from the Vision kit and ask for the pixel coordinates of the blue button's center in the 800 × 480 image.

In one test through the local API, Agent-Venus identified both buttons and returned **(590, 160)**, the exact center of the blue button. Generation reached **79 tok/s** on that request with the BF16 projector on the CPU and no Groq call. This was a single image test. The kit alone does not control the desktop or click buttons. ShaetherLm 1.8.0 provides Agent Desktop for this Vision profile; see [Try Agent Desktop](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#try-agent-desktop).

A December 31 functional test with kit v1.2 and the GPU projector also returned the exact blue-button center. The projector released its VRAM after encoding. This verifies image input, not comparative throughput.

## Vision and legacy text profiles

| | Vision | Text (previously installed) |
| --- | --- | --- |
| Context | 65,536 tokens | 133,120 tokens |
| Image encoder | BF16 · dynamic GPU (CPU fallback) · 512 image tokens | None |
| Local API | `http://127.0.0.1:8200/v1` | `http://127.0.0.1:8199/v1` |
| Model ID | `agent-venus-35ba3b-q5-k-m-vision` | `agent-venus-35ba3b-q5-k-m` |

The current Vision kit uses Strata 0.2.49, Control 0.1.101 and q4-lite CUDA 13 engine 0.1.101 with int8 KV, High reasoning, dynamic GPU Vision (CPU fallback) and no Loop adapter. Idle conversation SSD persistence is no longer enabled by default. The previously released text kit used Strata 0.2.44, Control 0.1.96 and q4-lite CUDA 13 engine 0.1.94; it remains a legacy profile. The reference PC runs Windows 11. For standalone API use, run `START.cmd` instead of starting Strata from the app. Run only one server at a time.

**Current kit validation:** offline package and launch-plan checks; this does not establish GPU inference performance.

## Local engine comparison · 0.2.47 → 0.2.49

Windows, RTX 5070 Ti (16 GB), 32 GB RAM, 138,240-token configured context. Three synthetic visible-response requests per version, roughly 12K prompt tokens and 384 generated tokens each, deterministic sampling; one run per version. Engine time excludes startup.

| Metric | 0.2.47 | 0.2.49 |
| --- | ---: | ---: |
| Prompt reading (tok/s) | 1,143.4 | 1,391.1 |
| Generation (tok/s) | 99.3 | 91.5 |
| Total engine time (s) | 43.1 | 38.5 |
| CPU vision (one image, s) | 9.17 | 10.50 |

GPU vision and dual-GPU performance were not measured; these observations do not measure answer quality or long-context retention. Keep a saved older kit if it performs better on your hardware.

## Real local session | Vision profile

<a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/qwen4%20q5%20k%20m%20venus.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/qwen4%20q5%20k%20m%20venus.png" alt="Strata Console showing Agent-Venus Q5_K_M Vision at 747.8 tok/s live prompt reading and 91.3 tok/s engine run average generation, with a 138,240-token context window" width="100%"></a>

*Agent-Venus Q5_K_M Vision. Click to enlarge the Strata Console capture.*

| Observed in the session | Value |
| --- | ---: |
| Live prompt reading | 747.8 tok/s |
| Average prompt reading (completed requests, logs) | 487.9 tok/s |
| Engine run average (generation) | 91.3 tok/s |
| Last five requests (generation) | 70.2-97.0 tok/s |
| Live request context | 75,190 / 138,240 tokens |
| VRAM usage | 15.7 / 15.9 GiB |
| Total system RAM usage | 27.6 / 31.9 GiB |

Measured on December 29, 2026 on the RTX 5070 Ti (16 GB) with 32 GB RAM, engine 0.1.97 (Strata 0.2.45), XHigh reasoning and substantial prompt-cache reuse. Average prompt reading is calculated from 65,327 new tokens over 133.883 seconds across 22 completed requests, excluding reused tokens. Generation is the console's run average. This is a real session snapshot, not a standardized benchmark or a guarantee of speed on another machine. The Vision starter profile uses 65,536 tokens and High reasoning; the session shown uses a manually configured 138,240-token context.

## Real-world coding test: Godot

In a local ShaetherLm session, Agent-Venus Q5_K_M extended an existing 3D reconstruction of the Great Pyramid of Giza from a 35 m to a 50 m descending passage, preserving the exterior, entrance and collisions. The next task added warm lighting and moved the player spawn closer to the entrance. Both changes were verified with actual player movement, automated checks and a manual F5 playtest, in approximately 14 and 12 minutes respectively. This is a practical example with an existing project and reusable tools, not a standardized coding benchmark.

<details>
<summary>Vision projector and upstream desktop tools</summary>

The Vision installer downloads the [BF16 projector](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/blob/c851f85043b1b617f42638578c31ad9e7c210896/mmproj-Agent-Venus-35BA3B-bf16.gguf) automatically. The upstream [computer use guide](https://github.com/inclusionAI/Agent-Venus/blob/main/skills/agent-venus-cua/SKILL.md) and [19 desktop tool definitions](https://github.com/inclusionAI/Agent-Venus/blob/main/codebook/osworld-verified/tools.json) describe a separate integration that requires an authorized executor.

</details>

<details>
<summary>Conversion, integrity and recovery</summary>

The original Q5_K_M GGUF is retained. The installer normalizes singleton dimensions, prepares the 40-layer trunk, excludes the MTP block and extracts the PLE table with byte verification. To accommodate Strata's matching gate/up tensor types, twelve expert projections are requantized to Q8_0. This community conversion is lossy. The expert profile starts neutral and learns locally.

For a fresh installation, reuse a verified original by placing `Agent-Venus-35BA3B-Q5_K_M.gguf` in the kit's `models` folder before installation. The expected size is 41,774,162,080 bytes and SHA-256 is `8850629d285f40015131b6c8365755263384cda1481cb8ad1a88c086b0b1c46f`. The ZIP does not contain model weights, runtime binaries or private settings.

Use `START.cmd --check` to validate the launch plan without loading the GPU. See the included README for download recovery and installation details.

</details>

## Credits and sources

- [Original inclusionAI Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) · [bartowski GGUF, pinned revision](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/tree/c851f85043b1b617f42638578c31ad9e7c210896) · both model cards declare Apache 2.0.
- [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) · [Control and q4-lite CUDA 13 engine 0.1.101](https://github.com/Niko1221/Strata/releases/tag/v0.2.49).
- [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm) · optional proprietary freeware client.

Community deployment kit prepared by **Sébast242**. Upstream projects remain credited to their respective authors.
