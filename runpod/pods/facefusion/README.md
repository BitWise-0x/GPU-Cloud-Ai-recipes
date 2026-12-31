<h1 align="center">
  <img src="https://img.shields.io/badge/FaceFusion-2C3E50?style=for-the-badge&logoColor=white" alt="FaceFusion"/>
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX Runtime"/>
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg"/>
  <img src="https://img.shields.io/badge/RunPod-673AB7?style=for-the-badge&logoColor=white" alt="RunPod"/>
  <br>
  <br>
  <code><strong>facefusion</strong></code>
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/FaceFusion-3.9.2-555?style=flat-square" alt="FaceFusion 3.9.2"/>
  <img src="https://img.shields.io/badge/CUDA-13.0-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA 13.0"/>
  <img src="https://img.shields.io/badge/content_analyser-on-2E7D32?style=flat-square" alt="Content analyser on"/>
  <img src="https://img.shields.io/badge/license-OpenRAIL--AS-blue?style=flat-square" alt="OpenRAIL-AS"/>
  <img src="https://img.shields.io/badge/video_GPUs-L40_%7C_L40S_first-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="L40 and L40S first for video"/>
</p>

<p align="center">
  <a href="https://github.com/facefusion/facefusion">FaceFusion</a> 3.9.2 on a RunPod GPU pod.<br>
  The face models are baked into the image, so the first job starts without downloads.
</p>

> **Use it responsibly.** FaceFusion is a face swapper. Use it only on faces
> you have consent to use, and follow FaceFusion's OpenRAIL-AS license, whose
> use restrictions apply to your image. FaceFusion's content analyser is
> active, and its models are baked in with the rest.

---

## Quick Start

```bash
cd runpod/pods/facefusion
cp pod.env.example pod.env          # set RUNPOD_IMAGE to your registry
../../pod-kit/build.sh .
../../pod-kit/pod.sh . setup
../../pod-kit/pod.sh . start photo  # stills: small cards first
../../pod-kit/pod.sh . start video  # video: NVENC cards, 24+ vCPUs per GPU
# open http://127.0.0.1:17960
../../pod-kit/pod.sh . stop
```

Outputs go to `/workspace/output`. Copy them off with `scp` (`pod.sh . status`
prints the command) before you stop the pod.

<br>

---

## What Is in the Image

| Component | Version / detail |
|---|---|
| **FaceFusion** | 3.9.2, cloned at the tag |
| **onnxruntime-gpu** | 1.31.0 (CUDA 13), no torch |
| **Models** (baked) | face swappers (hyperswap 1a/1b/1c, simswap 512, inswapper 128), detectors (yoloface, retinaface, scrfd), landmarkers (2dfan4, hrffa), recognizer, occluder and parser masks, enhancers (gfpgan, gpen 2048, codeformer), the support models every run loads, and the content analyser |
| **FFmpeg** | 8.1 with NVENC (Ubuntu 22.04's 4.4 is too old for FaceFusion 3.9) |
| **sshd, cloudflared** | access ([`docs/access.md`](../../docs/access.md)) |

> **Licenses:** model licenses vary, and several face swappers are
> non-commercial. The recipe downloads them into your own image: check each
> model's terms, and keep the image private.

<br>

---

## Photo and Video Lists

`pod.env.example` defines two GPU lists, and `start <list>` picks one.

```mermaid
graph TD
    job{"What are you<br>processing?"}

    job -->|"stills"| photo["<b>start photo</b><br>RTX 2000 Ada, A4000, 4000 Ada,<br>A4500, A5000, PRO 4000, ... L40S<br><i>small cards first</i><br><i>no vCPU floor</i>"]
    job -->|"video"| video["<b>start video</b><br>L40, L40S, 6000 Ada, 4090, 5090,<br>PRO 4500, ... A100, H100 last<br><i>NVENC cards first</i><br><i>24 vCPUs per GPU, strict</i>"]

    photo --> p_out["one frame per job:<br>no encode, little CPU work"]
    video --> v_out["decode, detect, mask, paste-back on CPU<br>swap on GPU<br>encode on NVENC"]
    classDef default fill:#fdbe45,stroke:#a96a19,stroke-width:2px,color:#0c0f0e
    classDef quiet fill:#1b221f,stroke:#2e3733,stroke-width:2px,color:#e7ece8
    linkStyle default stroke:#fdbe45,stroke-width:2px
    class p_out,v_out quiet
```

| | `photo` | `video` |
|---|---|---|
| **GPU order** | small cards with enough VRAM first | NVENC cards first; A100 and H100 (no NVENC) last |
| **vCPU floor** | none | 24 per GPU (`RUNPOD_MIN_VCPU_PER_GPU_VIDEO`), strict, so start gives up and never takes a smaller host |
| **Why** | a still is one frame: no encode, little CPU work | face detection, masks and paste-back run on the CPU, so on a host with few vCPUs the GPU waits |
| **Encoder** | n/a | `start.sh` makes `h264_nvenc` the UI's default when the GPU has one |

[`docs/gpu-selection.md`](../../docs/gpu-selection.md) covers how the floor
and the lists interact with RunPod's placement.

<br>

---

## Uploads

FaceFusion's Gradio UI sends each upload as one request.

| Path | Works at any size | Survives a dropped connection |
|---|---|---|
| SSH tunnel (`127.0.0.1:17960`) | yes | no, a drop restarts the upload |
| Cloudflare Tunnel | no, refused over 100 MB | no |
| `scp` into the pod, then use the path | yes | per file |

For large videos, copy them in and point FaceFusion at the path:

```bash
scp -P <port> clip.mp4 root@<host>:/workspace/
```

<br>

---

## Tuning for Hard Video

Starting points to try on the worst frames with `face_debugger` on (not
measured results):

| Problem | Try |
|---|---|
| Head turns toward profile, swap drops out | `--face-detector-model retinaface`, `--face-detector-score 0.35`, `--face-landmarker-model hrffa`, `--reference-face-distance 0.45` |
| Face detected but turned frames stay unswapped | raise `--reference-face-distance` by 0.05, up to 0.5, or pick the reference on a three-quarter frame |
| Hands, hair, glasses or a mic over the face | `--face-mask-types box occlusion` |
| Swap bleeds into hair or background | add `region` to the mask types; raise `--face-mask-padding` |
| Visible seam at the edge | `--face-mask-blur 0.4` to `0.5` |
| Swap blinks out for a few frames | `--face-tracker-score 0.2` to `0.3`, `--target-frame-amount 3` to `5` |
| Swap jitters on hard angles | `--face-landmarker-model hrffa`, or lower `--face-landmarker-score` |
| Wrong person swapped | `--face-selector-mode reference`, a clear frontal reference frame, lower `--reference-face-distance` |
| Close-up filling the frame | `--face-detector-margin 20`, `--face-swapper-pixel-boost 768x768` |
| Restored face looks plastic | lower `--face-enhancer-blend` to 50 to 60 |

`face_detector_angles` rotates the frame in-plane: it finds tilted or
upside-down heads, not profiles. Each angle is a full detector pass.

The tracker fills a gap of up to `target-frame-amount` missed frames whole, and
at most the middle of a longer one. It does not smooth detected faces or fix a
reference mismatch.

`--reference-face-distance` is `1 - cosine similarity` scaled to 0..1:
higher is more lenient. `one` and `many` selector modes check gender, race
and age on every frame, so `reference` is steadier for one person.

**Source photos:** 3 to 8 sharp, well-lit photos of the same person, frontal
to three-quarter view, nothing over the face, with some variety in light and
expression. Leave out profiles, blurred shots and beauty filters.

<br>

---

## Status

| Job | GPU | Input | Time | Encode |
|---|---|---|---|---|
| Video | RTX PRO 6000 | FaceFusion's example `source.jpg`, 240p 270-frame clip | about 60 s including model loading | `h264_nvenc` |
| Photo | RTX PRO 6000 | FaceFusion's example assets | about 30 s | n/a |

Both ran headless over SSH. The browser UI was not exercised.
