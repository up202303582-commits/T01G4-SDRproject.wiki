# Week 5: Phase Offset Correction (Pilot Tracking)

The frequency offset is estimated only **once per frame**, from the preamble, and never exactly. The error that is left keeps rotating every symbol a little more until the end of the frame. This week looks at how the **Frame Equalizer** removes that rotation with the four pilots (Section 2.5 of the paper; `lib/frame_equalizer_impl.cc`, gr-ieee802-11 `maint-3.10`), and at the second correction in the same block, for a **sample-clock offset**.

A new Embedded Python block, the *phase probe*, shows each frame's constellation **without and with** the correction, so its effect can be seen and counted.

## Objectives

* Why must the phase be corrected? (question 1)
* Which code estimates the phase offset? (question 2)
* How is it corrected, and which values change? (question 3)
* How accurate and how noisy is the estimate, and where does it stop working?

**Contents:** [Method](#how-the-results-were-obtained) · [1. The code](#1-the-phase-correction-in-the-code) · [2. Exp 0](#2-experiment-0--baseline) · [3. Exp 1](#3-experiment-1--why-the-phase-must-be-corrected) · [4. Exp 2](#4-experiment-2--does-β-measure-the-right-thing) · [5. Exp 3](#5-experiment-3--how-noisy-is-the-estimate) · [6. Exp 4](#6-experiment-4--sample-clock-offset) · [7. Flowgraph](#7-the-weekly-flowgraph) · [8. Troubleshooting](#8-troubleshooting) · [9. Critical analysis](#9-critical-analysis) · [10. Answers](#10-answers-to-the-week-5-questions) · [Files](#files)

---

## How the results were obtained

All results come from the running receiver in GNU Radio 3.10.12 (Radioconda, Windows), flowgraph `demo_s5_phase.grc` = Week 4 + the additions in [Section 7](#7-the-weekly-flowgraph).

* **Frames:** BPSK 1/2, **1000-byte payload (344 data symbols)**, because the phase error grows with frame length.
* **Channel:** noise (`noise`), carrier offset (`cfo_hz`), and new: sample-clock offset (`sfo_ppm`). 20 MS/s.
* **Residual error:** a Rotator after Sync Long adds `res_hz` that the preamble estimate "missed", so we control exactly what the pilots must remove.
* **Counting:** ~30 s per run (300–1300 frames), logged to `runs/<name>.log`, counted as in Week 4: triggers, aligned, **decoded** (decoded % = decoded / triggers).
* **Probe output:** one `PHASEPROBE` line per frame with β of every symbol, the *drift* (change of β over the frame) and the share of symbols that would be on the *wrong side* of zero without correction. `week5_plots.py` turns these into the numbers below.

Settings were edited in the `.py` and checked with `findstr`. **The GUI slider boxes always show their defaults, not the `.py` values.**

---

## 1. The phase correction in the code

A left-over error Δf turns each 80-sample symbol further by

```
step = 2π · Δf · 80 / 20 MHz = Δf × 2.513·10⁻⁵ rad per symbol
```

1 kHz is only 0.025 rad per symbol, but 8.7 rad over 344 symbols. Week 4 measured the preamble error at about 0.3 kHz RMS (26 dB) to 3.6 kHz (5.6 dB).

The **pilots** (k = −21, −7, +7, +21; bins 11, 25, 39, 53) carry known values 1, 1, 1, −1 times a polarity sign p that changes every symbol. A rotation common to the whole symbol also turns the pilots, so it can be measured and removed.

| Step in `frame_equalizer_impl.cc` | Code (simplified) | Values changed |
|---|---|---|
| 1. Clock-offset ramp | bin i × exp(j·2π·n·80·(ε₀ + d_er)·(i − 32)/64) | all 64 bins, growing with i and n |
| 2. **Estimate β** | β = arg( p·(bin11 + bin25 + bin39) − p·bin53 ), p = POLARITY[(n − 2) mod 127] | none |
| 3. Drift tracking | er = arg(Σ pilotₙ·conj(pilotₙ₋₁))·bw/(2π·freq·80); d_er = 0.9·d_er + 0.1·er | none (used in step 1) |
| 4. **Remove β** | bin × exp(−jβ) | all 64 bins, same angle |
| 5. Equalize | LS / LMS / COMB / STA → 48 data values | divided by channel estimate |

**ε₀ = CFO / carrier frequency**, from the `wifi_start` tag. The equalizer does not measure the clock error; it assumes it equals the carrier error, as when one crystal drives both.

**In short:** β removes a rotation that is **the same on every subcarrier** (left-over CFO, Exp 1–3). The ramp removes one that **grows across the subcarriers** (clock offset, Exp 4).

**The probe** repeats steps 2 and 4 next to the real equalizer and outputs the 48 data subcarriers **without** ("Sem correcao de fase") and **with** ("Com correcao de fase") e^(−jβ). It only measures; decoding uses the original equalizer. It does **not** apply step 1.

---

## 2. Experiment 0 – baseline

`res_hz` = 0, `sfo_ppm` = 0, noise 0.05 (26.6 dB).

| Run | payload | decoded | drift of β (RMS) | wrong side without correction |
|---|---|---|---|---|
| W5_base | 10 B (14 symbols) | 503 / 503 (100 %) | 0.11 rad | 0 % |
| W5_base1000 | 1000 B (344 symbols) | 510 / 510 (100 %) | **2.7 rad** | **23 %** |

With **nothing injected**, a long frame still drifts by 2.7 rad. This is the preamble's own error: ±0.0077 rad/symbol = **±310 Hz**, matching Week 4's 0.3 kHz. Harmless for 14 symbols, damaging for 344.

---

## 3. Experiment 1 – why the phase must be corrected

Payload 1000 B, noise 0.05, `res_hz` 200 Hz … 20 kHz and −2000 Hz.

| res_hz (Hz) | predicted drift (rad) | measured drift (rad) | wrong side **without** correction | triggers | aligned | decoded **with** correction |
|---|---|---|---|---|---|---|
| 0 | 0 | −0.37 | 23 % | 510 | 510 | 510 (100 %) |
| 200 | 1.73 | 1.39 | 25 % | 529 | 529 | 529 (100 %) |
| 500 | 4.32 | 4.15 | 42 % | 780 | 780 | 780 (100 %) |
| 1000 | 8.65 | 8.33 | 49 % | 598 | 598 | 598 (100 %) |
| 2000 | 17.3 | 16.9 | 50 % | 500 | 500 | 500 (100 %) |
| 5000 | 43.2 | 43.2 | 50 % | 1371 | 1371 | 1370 (99.9 %) |
| 10000 | 86.5 | 86.1 | 50 % | 534 | 534 | 534 (100 %) |
| 20000 | 172.9 | 172.8 | 50 % | 820 | 819 | 819 (99.9 %) |
| −2000 | −17.3 | −17.7 | 50 % | 397 | 397 | 397 (100 %) |

(One frame missing at 5 and 20 kHz = cut off when closing the window.)

![Figure 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig02_flip_vs_cfo.png)

*Figure 2: symbols on the wrong side without correction (orange) and frames decoded with it (blue). From 1 kHz on, no correction = guessing.*

![Exp 1 constellations](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp1_constellations.png)

*Probe screenshots (left without β, right with β). Uncorrected, the clusters turn into arcs (500 Hz) and then a ring (≥ 1 kHz). Corrected, always two clusters at ±1.*

**Result.** Without correction a 1000-byte frame is lost from a few hundred hertz. With it, every frame decoded up to **20 kHz** (27.5 turns per frame), for both signs.

**The limit.** From ~5 kHz the corrected clusters **stretch along the real axis** (0.5–1.6 at 20 kHz). The phase also turns *inside* each symbol (0.4 rad across the FFT window at 20 kHz), including in the LTS used for the channel estimate, so energy leaks between subcarriers. One angle per symbol cannot undo that. BPSK survives; 64QAM would not. The pilots fix slow drift, but Sync Short/Long must remove most of the offset first.

---

## 4. Experiment 2 – does β measure the right thing?

Same logs. β of each frame is fitted with a straight line; the preamble's own mean step (−0.0011 rad/symbol) is subtracted and the slope converted back to hertz.

![Figure 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig01_beta_vs_symbol.png)

*Figure 1: β of one typical frame per run (solid) vs the prediction (dashed).*

| res_hz (Hz) | predicted step (rad/symbol) | measured step | difference | β scatter (rad) | Δf from slope (Hz) |
|---|---|---|---|---|---|
| 200 | 0.0050 | 0.0051 | +2.0 % | 0.016 | 204 |
| 500 | 0.0126 | 0.0131 | +4.6 % | 0.016 | 523 |
| 1000 | 0.0251 | 0.0253 | +0.7 % | 0.016 | 1007 |
| 2000 | 0.0503 | 0.0503 | 0.0 % | 0.016 | 2000 |
| 5000 | 0.1257 | 0.1265 | +0.7 % | 0.016 | 5034 |
| 10000 | 0.2513 | 0.2514 | 0.0 % | 0.017 | 10005 |
| 20000 | 0.5027 | 0.5033 | +0.1 % | 0.020 | 20025 |
| −2000 | −0.0503 | −0.0503 | +0.1 % | 0.016 | −2002 |

![Figure 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig03_slope_check.png)

*Figure 3: Δf read back from the slope of β vs the injected Δf.*

**Result.** β matches the injected error within **0.1 %** from 2 kHz up, with the right sign. At 200–500 Hz the injected step is smaller than the preamble's frame-to-frame spread, hence a few percent. The scatter (0.016 rad) matches the four-pilot prediction and only grows at 10–20 kHz (inter-carrier interference). **The pilot sum measures exactly what the equalizer removes.**

---

## 5. Experiment 3 – how noisy is the estimate?

`res_hz` = 2000, noise 0.05 → 0.6. Expected scatter of β with four pilots ≈ 1/√(2·4·SNR).

| noise | SNR | predicted β scatter (rad) | measured | measured step (injected 0.0503) | triggers | aligned | decoded |
|---|---|---|---|---|---|---|---|
| 0.05 | 26.6 dB | 0.017 | 0.016 | 0.0503 ± 0.0004 | 500 | 500 | 500 (100 %) |
| 0.2 | 14.7 dB | 0.065 | 0.064 | 0.0477 ± 0.0013 | 601 | 601 | 601 (100 %) |
| 0.4 | 8.9 dB | 0.127 | 0.131 | 0.0424 ± 0.0035 | 345 | 345 | 345 (100 %) |
| 0.6 | 5.6 dB | 0.186 | 0.207 | 0.0326 ± 0.0055 | 313 | 313 | 300 (95.8 %) |

![Figure 4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig04_noise.png)

*Figure 4: β along one frame per noise level (left); scatter of β vs prediction (right).*

![Exp 3 constellations](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp3_noise.png)

*The corrected clusters grow until they touch (0.4) and overlap (0.6).*

**Result.** The scatter of β follows the prediction. Even at 5.6 dB, β is only 12° off (a BPSK error needs 90°), so the 13 lost frames at 0.6 are limited by SNR, not by phase tracking.

**Slope at high noise.** The measured step drops as noise rises (−35 % at 0.6). A control run at 0.6 with `res_hz` = 0 (W5_n06_r0) gave **−0.0136 ± 0.0041** rad/symbol: at this SNR the preamble itself leaves about −540 Hz. Subtracting it gives **0.0451 ± 0.0069**, within 1σ of 0.0503. β is unbiased; it tracks the injected error plus the preamble's.

---

## 6. Experiment 4 – sample-clock offset

`res_hz` = 0, noise 0.05, `sfo_ppm` 20 … 200. A clock error slides the FFT window a bit further each symbol, which turns each subcarrier by an angle **proportional to k** (Figure 5, right): ±1.4 rad at k = ±26 by the end of the frame at 20 ppm, ±14 rad at 200 ppm. The pilots at −k and +k turn in opposite directions, so **β ≈ 0**.

Prediction: **A** (clock error alone, ε₀ = 0) fails once the outer subcarriers pass ~90°; **B** (with the matching carrier offset, ε₀ = ε) recovers.

| Part | sfo_ppm | cfo_hz (Hz) | log | ramp at k = 26 (rad) | timing drift (samples) | β scatter (rad) | triggers | aligned | decoded |
|---|---|---|---|---|---|---|---|---|---|
| – | 0 | 0 | W5_base1000 | 0 | 0 | 0.016 | 510 | 510 | 510 (100 %) |
| A | 20 | 0 | W5_s20 | 1.4 | 0.55 | 0.027 | 653 | 653 | 585 (89.6 %) |
| A | 50 | 0 | W5_s50 | 3.5 | 1.4 | 1.7 | 492 | 492 | 0 (0 %) |
| A | 100 | 0 | W5_s100 | 7.0 | 2.8 | 2.4 | 432 | 432 | 0 (0 %) |
| A | 200 | 0 | W5_s200 | 14.1 | 5.5 | 2.4 | 1090 | 1090 | 0 (0 %) |
| B, wrong size | 20 | +306 000 (bug) | W5_s20_cfo306k | 1.4 | 0.55 | 0.027 | 657 | 657 | 0 (0 %) |
| B, wrong sign | 20 | +48 740 | W5_s20c | 1.4 | 0.55 | 0.027 | 506 | 506 | 0 (0 %) |
| **B, matching** | 20 | −48 740 | W5_s20cn | 1.4 | 0.55 | 0.027 | 548 | 548 | **548 (100 %)** |
| **B, matching** | 50 | −121 850 | W5_s50cn | 3.5 | 1.4 | 1.7 | 1183 | 1183 | **1183 (100 %)** |
| **B, matching** | 100 | −243 700 | W5_s100cn | 7.0 | 2.8 | 2.5 | 511 | 511 | **511 (100 %)** |
| **B, matching** | 200 | −487 400 | W5_s200cn | 14.1 | 5.5 | 2.4 | 618 | 618 | **617 (99.8 %)** |

![Figure 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig05_sfo.png)

*Figure 5: decoded frames for A, wrong sign and matching B (left); phase per subcarrier at the end of a frame (right): a tilt, so the pilots cancel in pairs.*

![Exp 4 part A](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp4a.png)

*Part A: arcs of ±80° at 20 ppm, rings from 50 ppm, the same with and without β.*

![Exp 4 part B](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp4b.png)

*Part B: the probe (bottom, no ramp correction) shows rings; the equalizer output (top) is clean and every frame decodes when the offset matches. The top plot shows one early symbol, so it also looks clean with the wrong sign.*

**Result A.** Prediction confirmed: frames are detected and aligned, but the payload fails (89.6 % at 20 ppm, 0 % from 50 ppm). β cannot see the tilt; from 50 ppm opposite pilots cancel and β becomes random.

**Result B.** With the matching carrier offset **every frame decodes up to 200 ppm**. The equalizer computes the clock error from the carrier offset (ε₀ = CFO / 2.437 GHz) and removes the ramp. If that assumption is wrong it makes things worse: wrong sign → 20 ppm drops from 89.6 % to **0 %**; wrong size (306 kHz → 126 ppm assumed) → 0 %. In this channel model a positive `sfo_ppm` pairs with a negative `cfo_hz`.

**Bug found.** The flowgraph set the Channel Model offset as `2π·cfo_hz/samp_rate`, but the block expects `cfo_hz/samp_rate`, so `cfo_hz` was 2π too large (Sync Long measured 306 kHz instead of 48.7 kHz). Fixed in `.grc` and `.py`. All earlier runs used `cfo_hz` = 0, so no other result changes.

---

## 7. The weekly flowgraph

![Figure 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig06_gui.png)

*Figure 6: `demo_s5_phase.grc` (2000 Hz, noise 0.05). Bottom: the new probe constellations. Slider boxes show defaults.*

| Addition | Blocks | Purpose |
|---|---|---|
| **res_hz** (±20 000 Hz) | Rotator between Sync Long and Stream to Vector | residual CFO (Exp 1–3) |
| **sfo_ppm** (0–200) | Channel Model `epsilon = 1 + sfo_ppm·10⁻⁶` | clock offset (Exp 4) |
| **Phase probe** | Embedded Python after the FFT, parallel to the equalizer | β per symbol, constellations without / with correction, `PHASEPROBE` log |
| Two constellations | QT Constellation Sinks, 16 512 points (one frame) | "Sem / Com correcao de fase" |
| Payload up to 1500 B | `payload_len`, `nsym_frame` | long frames |
| Larger TX buffers | `min_output_buffer` 65 536 (mapper, chunks-to-symbols, header gen., mux, CP) / 1024 (allocator, IFFT) | frames > ~250 B otherwise stall |
| CFO fix | `freq_offset = cfo_hz / samp_rate` | `cfo_hz` in real Hz |

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `chunks_to_symbols: Buffer too small` | larger TX `min_output_buffer` (table above) |
| Probe plot shows a dot / few points | probe outputs only frame symbols; sink size 16 512 |
| `.py` edits disappear | F5 in an open GRC regenerates the `.py`: close GRC, edit the `.py` only |
| Slider boxes show 0 / 10 bytes | they show defaults: trust `findstr` and the log |
| Run under the wrong name | `findstr` before each run; identical settings give identical per-frame values (fixed noise seed) |
| CFO 2π too large | `freq_offset = cfo_hz / samp_rate` |
| Clock + carrier offset decodes nothing | wrong sign: here `cfo_hz = −sfo_ppm × 2437` |
| Top plot clean but 0 % decoded | it shows one symbol: count decoded frames |

```bat
findstr /c:"self.res_hz = res_hz" /c:"self.noise = noise" /c:"self.payload_len = payload_len" /c:"self.sfo_ppm = sfo_ppm" /c:"self.cfo_hz = cfo_hz" demo_s5_phase.py
python -u demo_s5_phase.py > runs\<name>.log 2>&1
for %p in ("Tag Debug: short" "Tag Debug: long" "VERBOSE PDU DEBUG PRINT") do @(findstr /c:"%~p" runs\<name>.log | find /c /v "")
```

---

## 9. Critical analysis

**What worked well**
* Every claim is a number from the logs. Pictures alone would have misled us (clean top plot at 0 % in Exp 4).
* β reproduced the injected error within 0.1 %, and its scatter matched the four-pilot prediction at every noise level.
* The Exp 4 predictions were written before the runs and confirmed, including the wrong-sign failure.
* A control run explained the slope at high noise, and an unexpected 0 % exposed a real flowgraph bug.

**Limits**
* The residual CFO was injected after Sync Long, so it does not affect the channel estimate like a real error (except the ICI at 20 kHz).
* Simulated channel: flat, white noise, no multipath or phase noise.
* BPSK only; the stretched clusters at 5–20 kHz would matter for 16/64QAM.
* One run per setting; differences below ~1 % are not significant.
* The equalizer's drift loop also turns part of a residual CFO into a clock-ramp correction (20 kHz ≈ 8 ppm); its share in the 20 kHz stretch was not separated.
* The CFO/SFO sign pairing was found experimentally, not from the Channel Model source.

---

## 10. Answers to the Week 5 questions

| Question | Short answer | Evidence |
|---|---|---|
| Why correct the phase? | The preamble always leaves a frequency error that turns each symbol further by 2π·Δf·80/20 MHz. Over a long frame this becomes many turns. Even the preamble's own ±310 Hz puts 23 % of a 1000-byte frame on the wrong side; from 1 kHz it is 50 % (guessing). | Exp 0, Exp 1, Fig. 2 |
| Code that estimates it | `frame_equalizer_impl.cc`: β = arg( p·(bin11 + bin25 + bin39) − p·bin53 ), p from the polarity sequence; drift tracked from the same pilots (`er`, `d_er`). | Sec. 1; Exp 2 (within 0.1 %) |
| How is it corrected, which values change? | All 64 bins × e^(−jβ): the same angle on every subcarrier, before equalization. Before that, bin i is turned by a phase ∝ (i − 32)·n·(ε₀ + d_er), removing the clock-offset tilt; ε₀ comes from the carrier offset. | Sec. 1; Exp 1–3 (β); Exp 4 (ramp: 0 % → 100 % only with matching CFO) |

---

## Files

| File | Content |
|---|---|
| `Semana_05/demo_s5_phase.grc` / `.py` | weekly flowgraph and generated script (with the CFO fix) |
| `Semana_05/week5_plots.py` | all numbers and Figures 1–5 from the logs: `python week5_plots.py runs images/week5` |
| `Semana_05/runs/W5_*.log` | console logs of every run |
| `Semana_05/images/week5/` | figures; `proof_*.png` = GUI screenshots |
