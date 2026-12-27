# Agent-Venus 35BA3B · Q5_K_M · Text & Vision for Windows

**35B parameters · 3B active · Tested on an RTX 5070 Ti with 16 GB VRAM and 32 GB RAM**

Run Agent-Venus locally with Strata for coding, agent tools and long conversations. The **Vision kit** also reads screenshots and images on your PC. Its BF16 image encoder runs on the CPU to leave more GPU memory for text generation.

[**Get ShaetherLm 1.7.0 and the Windows kits →**](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0) · [Hugging Face model card](https://huggingface.co/sebast242/Agent-Venus-35BA3B-Q5-K-M-STRATA) · [Explore the workspace](https://huggingface.co/spaces/sebast242/ShaetherLm)

## Install Vision v1.0

In the release assets, choose the ZIP ending in **`_VISION_Windows_Kit_v1.0.zip`**. Extract it into a **new folder** on an SSD. Choose one installation method.

| Your setup | Run in the new Vision folder | Download | Free SSD space |
| --- | --- | ---: | ---: |
| Starting from scratch | `INSTALL.cmd` | ~43.3 GB | 115 GiB |
| Already using the Agent-Venus Q5_K_M text kit | `REUSE-TEXT-KIT.cmd` | ~1.53 GB | 5 GiB |

**Reusing the text kit?** Enter its installed root folder when prompted. Vision reads the existing weights in place, so keep both folders. The servers have separate settings, logs and expert caches.

**Only need text?** Choose the ZIP ending in `Q5_K_M_Windows_Kit_v1.0.zip` and run `INSTALL.cmd` in its own folder (~42.4 GB download, 115 GiB free). [Vision SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.7.0/ShaetherLm_Strata_Agent-Venus-35BA3B-Q5_K_M_VISION_Windows_Kit_v1.0.zip.sha) · [Text SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.7.0/ShaetherLm_Strata_Agent-Venus-35BA3B-Q5_K_M_Windows_Kit_v1.0.zip.sha)

## Connect ShaetherLm

1. Download `ShaetherLm.1.7.0.exe` separately from the [release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0). Use the build that displays **On · Strata only (local)** under **Read images**.
2. Wait for the installer to verify the files and check the launch plan. Stop any running Strata server. In **Settings → Connection → Strata**, choose the folder of the kit you installed.
3. For Vision, check **Read images**, review the context and memory settings, then start Strata. Once ready, attach an image in chat or use `see_image` in a test workspace.

**Image privacy** · With Read images on, both paths use local Strata. If local analysis fails, ShaetherLm reports the error without sending the image to Groq. With the box off, image analysis uses Groq's cloud service and requires an API key. Keep it off for the text kit.

[English illustrated guide](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.7.0_Guide_EN.pdf) · [Guide français](https://github.com/sebast242-creator/ShaetherLm/blob/main/ShaetherLm_V1.7.0_Guide_FR.pdf)

## Try the blue button test

Attach `diagnostics/TEST-VISION.png` from the Vision kit and ask for the pixel coordinates of the blue button's center in the 800 × 480 image.

In one test through the local API, Agent-Venus identified both buttons and returned **(590, 160)**, the exact center of the blue button. Generation reached **79 tok/s** on that request with the BF16 projector on the CPU and no Groq call. This was a single image test. Neither kit controls the desktop or clicks buttons.

## Starter profiles

| | Vision | Text |
| --- | --- | --- |
| Context | 65,536 tokens | 133,120 tokens |
| Image encoder | BF16 · 4 CPU threads · 512 image tokens | None |
| Local API | `http://127.0.0.1:8200/v1` | `http://127.0.0.1:8199/v1` |
| Model ID | `agent-venus-35ba3b-q5-k-m-vision` | `agent-venus-35ba3b-q5-k-m` |

Both use Strata 0.2.44, Control 0.1.96 and q4-lite CUDA 13 engine 0.1.94 with int8 KV, High reasoning and no Loop adapter. The reference PC runs Windows 11. For standalone API use, run `START.cmd` instead of starting Strata from the app. Run only one server at a time.

## Real local session · Text profile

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

<details>
<summary>Vision projector and upstream desktop tools</summary>

The Vision installer downloads the [BF16 projector](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/blob/c851f85043b1b617f42638578c31ad9e7c210896/mmproj-Agent-Venus-35BA3B-bf16.gguf) automatically. The upstream [computer use guide](https://github.com/inclusionAI/Agent-Venus/blob/main/skills/agent-venus-cua/SKILL.md) and [19 desktop tool definitions](https://github.com/inclusionAI/Agent-Venus/blob/main/codebook/osworld-verified/tools.json) describe a separate integration that requires an authorized executor.

</details>

<details>
<summary>Conversion, integrity and recovery</summary>

The original Q5_K_M GGUF is retained. The installer normalizes singleton dimensions, prepares the 40-layer trunk, excludes the MTP block and extracts the PLE table with byte verification. To accommodate Strata's matching gate/up tensor types, twelve expert projections are requantized to Q8_0. This community conversion is lossy. The expert profile starts neutral and learns locally.

For a fresh installation, reuse a verified original by placing `Agent-Venus-35BA3B-Q5_K_M.gguf` in the kit's `models` folder before installation. The expected size is 41,774,162,080 bytes and SHA-256 is `8850629d285f40015131b6c8365755263384cda1481cb8ad1a88c086b0b1c46f`. Neither ZIP contains model weights, runtime binaries or private settings.

Use `START.cmd --check` to validate the launch plan without loading the GPU. See the included README for download recovery and installation details.

</details>

## Credits and sources

- [Original inclusionAI Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) · [bartowski GGUF, pinned revision](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF/tree/c851f85043b1b617f42638578c31ad9e7c210896) · both model cards declare Apache 2.0.
- [Strata 0.2.44](https://github.com/Niko1221/Strata/releases/tag/v0.2.44) · [q4-lite CUDA 13 engine 0.1.94](https://github.com/Niko1221/Strata/releases/tag/v0.2.42).
- [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm) · optional proprietary freeware client.

Community deployment kit prepared by **Sébast242**. Upstream projects remain credited to their respective authors.
