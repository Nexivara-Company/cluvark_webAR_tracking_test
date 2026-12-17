<div align="center">

# Cluvark WebAR Tracking · Operating-Envelope Spec & Test Rig

**Card-tracked browser AR ([cluvark.com](https://cluvark.com))**

![Status](https://img.shields.io/badge/status-draft_v0.2-1f8a4c)
![Rig](https://img.shields.io/badge/rig-SO--ARM101-2f6fb0)
![Stage 0](https://img.shields.io/badge/stage_0-synthetic_replay_built-6a4ce2)
![Tracker](https://img.shields.io/badge/tracker-MindAR_1.2.5-555555)

<img src="stage0_glare_tilt_demo.gif" width="800" alt="Stage 0 synthetic replay: a glossy Cluvark card tilting through strong glare, with MindAR tracker output (magenta) against render ground truth (green) and per-frame metrics"/>

</div>

---

**Owner:** Diego (Nexivara) · **Status:** Draft v0.2, Dec 2026 · **Product:** Cluvark CR80 NFC/QR card → browser AR (Three.js/WebGL2)

**Contents:** [1 Goal](#1-goal) · [2 Operating envelope](#2-operating-envelope-initial-targets-to-be-validated) · [3 Staged approach](#3-staged-approach) · [4 Rig design](#4-rig-design) · [5 Test procedure](#5-test-procedure-outline) · [6 Risks](#6-key-risks--open-items) · [7 Stage 0 harness](#7-stage-0-harness-cluvark-stage0)

---

## 1. Goal
Define the conditions under which the card-tracked WebAR experience must work (light, card pose, card speed). Then prove it with a repeatable, robot-driven test bench. No vendor publishes minimum lux, maximum tilt or maximum speed limits for image tracking, so these limits have to be **measured**.

## 2. Operating envelope (initial targets, to be validated)
| Parameter | Nominal | Full performance | Degraded (no catastrophic failure) |
|---|---|---|---|
| Illuminance at card | 300 lux | 100–2,000 lux | 20–100 / 2,000–20,000 lux |
| Card–camera distance | 20 cm | 12–30 cm | 30–40 cm (track only) |
| Out-of-plane tilt | 0° | 0–40° | 40–60° |
| In-plane rotation | any | 0–360° | — |
| Occlusion (thumb) | 0% | ≤15% | ≤30% |
| Translation speed | 0 | ≤10 cm/s @ ≥100 lux | ≤25 cm/s @ ≥300 lux |
| Angular speed | 0 | ≤30°/s @ ≥100 lux | ≤90°/s @ ≥300 lux |
| Tremor | 8 Hz ±0.5° | 6–12 Hz ±1° | — |
| Light source | flicker-free | incl. 50 Hz mains LED | glare within ±20° of mirror angle |

Lux and speed are linked: lower light means longer exposure and more motion blur. Speed limits are therefore stated per lux band.

**Pass criteria:** detection ≥95% within 1.0 s; median time-to-first-detection ≤0.5 s; ≤1 tracking loss/min; re-acquisition ≤0.5 s; static jitter ≤1 mm / ≤0.5° RMS at 20 cm; registration lag ≤100 ms; ≥24 fps across a 10-min thermal soak.

## 3. Staged approach
0. **Synthetic + replay CI (built, Dec 2026 — see §7).** Blender-rendered and field-recorded videos fed through Chrome's fake camera under Playwright. Exact ground truth; runs on every build. Regression gate, not spec validation.
1. **Static lit bench.** Dark enclosure, dimmable flicker-free LEDs, lux meter. Sweeps lux × distance × tilt × glare on real iOS and Android phones.
2. **Motion (SO-ARM101).** Repeatable speed, tilt and rotation sweeps, plus trajectory replay.
3. **Industrial arm (e.g. UFactory Lite 6).** Only if customer-grade pose and latency evidence is needed.

## 4. Rig design

![Cluvark WebAR tracking test rig: SO-ARM101 with stereo fiducial ground truth, annotated sketch with legend and camera views](cluvark_test_rig_sheet.png)

*Annotated sketch of the planned rig (Blender render, `cluvark_test_rig_sheet.png`): numbered legend, plus phone POV, both reference cameras, the 240 fps camera, end-effector detail and top view.*

- **Motion source: SO-ARM101** (6× Feetech STS3215, 12 V). Good for repeatable motion. Not trusted as a measuring instrument: about 1° backlash per joint, about ±0.3 mm single-servo repeatability, heat build-up in long runs.
  - **Prep work:** high-infill prints, torqued fasteners, rigid breadboard mount; screen each servo for backlash; correct supply voltage; kinematic and hand-eye calibration; per-joint PID tuning; approach every static pose from the same direction; duty-cycle runs with temperature logging; hardware e-stop on the 12 V line.
  - **Workspace (from the URDF IK):** card nominal ~0.32 m from the base at 0.22 m height. The 5-DoF arm tilts the card about a horizontal axis only and reaches upward tilts (0–60°) best, so tilt direction relative to the card comes from roll (−90/0/90°). The phone sits on a manual rail with detents at 12/20/30/40 cm; the arm covers ±4 cm around each.
  - **Bring-up guide + code:** *SO-ARM101 Preparation Guide* (Docs) and the `so101tb` package (Ubuntu 26.04.1 LTS Server, headless; arm env on Python 3.13 via uv, LeRobot 0.7.0 for setup/calibration only; camera env on system Python 3.14 with apt Picamera2).
- **End effector:** matte-black CR80 holder gripping the card by its edges (back left open for tags), clip-on silicone thumb occluder.
- **Ground truth (see Annex A, `specs/refcam-spec.md`):** two hardware-triggered mono IMX296 global-shutter cameras on a Raspberry Pi 5, ~80° apart, under strobed 850 nm light behind 850 nm band-pass filters, so the ground truth is unaffected by test lux and invisible to the phone. Targets: an AprilTag grid on the back of each test card (primary), plus the 35 mm fiducial cube (conditioning at steep tilts). Goal ≤0.1 mm / ≤0.05°. Arm encoders fill the gaps between frames.
- **Latency:** an Insta360 X5 in single-lens 1080p120 films the phone screen and the card side by side at the same image height. Arm sweeps are cross-correlated with the tracked overlay motion. A photodiode on an on-screen flash patch is planned for sub-millisecond routine runs.
- **Sync & logging:** a GPIO sync LED fires at the start of each trajectory. The phone streams per-frame state and pose (found/lost, 4×4 pose, fps, `requestVideoFrameCallback` timestamps) over WebSocket to the host PC.
- **Calibration:** ChArUco board for stereo, phone-camera and hand-eye calibration. The phone mount stays rigid between calibration and test.

## 5. Test procedure (outline)
1. Calibrate; record lux and colour temperature at the card plane before each block.
2. Run one-factor-at-a-time sweeps around nominal, then a fractional-factorial set of corner cases.
   - **Factors:** lux {5, 20, 100, 300, 1000, sun}; distance {12–40 cm}; tilt {0–60°}; speed {0–40 cm/s, 0–120°/s}; tremor; glare; occlusion.
   - **Devices:** iPhone Pro (watch for lens switching), older iPhone, Pixel, mid-range Samsung.
3. Detection trials are cold starts. Use about 59 trials per cell to claim ≥95% success at 95% confidence (29 trials for ≥90%).
4. Outputs: pass/fail heatmaps per device, CDFs of detection and re-acquisition time, jitter and lag plots. Report structured per ISO/IEC 18520.

## 6. Key risks & open items
- The 86 mm card is below Vuforia's recommended 12 cm target width, so the detection band will be narrow. iPhone close-focus and lens switching happen in exactly that range.
- Glossy cards cause glare; a matte or soft-touch laminate is a candidate product decision.
- A robot gripper is not a hand. Keep a small human field protocol with telemetry to calibrate the speed ranges.
- The Insta360's real frame rate (no dropped or interpolated frames) must be confirmed with an LED-blink test.
- MindAR assumes a fixed 45° vertical FOV; pose accuracy depends on passing the real phone FOV (Stage 0 `--true-fov`).

## 7. Stage 0 harness (`cluvark-stage0`)

![Stage 0 glare and tilt demo: synthetic replay of a glossy card under strong glare while tilting, with MindAR tracker output against ground truth](stage0_glare_tilt_demo.gif)

*Stage 0 demo, `D01_glare_tilt_turn__GLARE_STRONG`: glossy card, 300 lux, 4000 K, glare x4, tilting through the mirror angle. Green is render ground truth, magenta is the MindAR output; the side panel shows camera state, glare hotspot and corner error per frame (played at 0.5x).*

**Pipeline:** catalog (YAML) → render plans → Blender Cycles renders (card, thumb, glare light, backgrounds) → phone camera simulator (AE program, rolling shutter, exposure-integrated motion blur, 50 Hz flicker banding, shot/read noise, ISP, CCT/AWB, vignetting, AF defocus) → MP4 master + per-frame ground truth → Y4M with a 16-bit frame code → Chrome `--use-file-for-fake-video-capture` under Playwright → probe logs found/lost + corners/pose per frame → metrics, gate, JUnit + HTML report.

- **Conditions:** 22 geometries (distance, tilt X/Y, roll, frame position, 15/30% thumb occlusion, translation and angular speed, 8/12 Hz tremor, handheld phone, glare on glossy 0/10/20° and matte, near focus, clutter with distractor cards, re-acquisition, dark background, outdoor) × 15 camera variants (5–20,000 lux, 2700/6500 K, 50 Hz flicker, glare gain, AWB off, noisy sensor) × 3 device profiles. Suites: smoke (2 clips), regression (14, CI), envelope (61).
- **Field videos:** `stage0 field --video clip.mp4 --labels clip.csv` → pseudo ground truth by SIFT + MAGSAC homography to the anchor; labels give presence and segment names.
- **Metrics:** TTFD per episode, missed episodes, tracked rate after acquisition, false positives, losses/min (≥10 s), re-acquisition, corner error (% diagonal), PnP pose error, static jitter, lag.
- **Modes:** `spec` (fails on any envelope gate miss) and `regression` (CI; fails only when worse than the accepted baseline). Replay is lockstep and bit-identical between runs.
- **Inputs pending:** real card print → `assets/anchor/card_face.png` (replaces placeholder), field phone videos + label CSVs. Rebuild renders and baseline after the anchor swap.
- **First smoke run (placeholder anchor, MindAR 1.2.5):** static 300 lux corner error 0.47 px; TTFD 0.53 s (300 lux) / 0.80 s (20 lux) while sliding in; fast exit at 300–370 px/s gives alternating stale poses up to 83 px off; 20 lux static corner p95 11 px.
- **Costs:** Cycles CPU (2 cores) ~3.2 s per sub-frame state → envelope ≈ 17–18 h on CPU, so render on a GPU; replay ~42 s per 7 s clip.
- **Limits:** bypasses real AE/AF, rolling-shutter hardware, iOS Safari and thermal behaviour.
