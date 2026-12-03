# Week 5: Phase Offset Correction (Pilot Tracking)

The frequency offset is estimated only **once per frame**, from the preamble, and never exactly. The error that is left keeps rotating every symbol further until the end of the frame. This week looks at how the **Frame Equalizer** removes that rotation with the four pilots (Section 2.5 of the paper; `lib/frame_equalizer_impl.cc`, gr-ieee802-11 `maint-3.10`), and at its second correction, for a **sample-clock offset**. A new Embedded Python block, the *phase probe*, shows each frame **without and with** the correction. Everything is measured in simulation (Sections 2–6) and **over the air with the ADALM-PLUTO** (Section 10).

## Objectives

* Why must the phase be corrected? Which code estimates it? How is it corrected, and which values change?
* How accurate and how noisy is the estimate, and where does it stop working, in simulation and on the PlutoSDR?

**Contents:** [Method](#how-the-results-were-obtained) · [1. Code](#1-the-phase-correction-in-the-code) · [2. Exp 0](#2-experiment-0--baseline) · [3. Exp 1](#3-experiment-1--why-the-phase-must-be-corrected) · [4. Exp 2](#4-experiment-2--does-β-measure-the-right-thing) · [5. Exp 3](#5-experiment-3--how-noisy-is-the-estimate) · [6. Exp 4](#6-experiment-4--sample-clock-offset) · [7. Flowgraph](#7-the-weekly-flowgraph) · [8. Critical analysis](#8-critical-analysis) · [9. Answers](#9-answers-to-the-week-5-questions) · [10. PlutoSDR](#10-over-the-air-with-the-plutosdr) · [Files](#files)

---

## How the results were obtained

* **Simulation:** GNU Radio 3.10.12, `demo_s5_phase.grc` (Week 4 + [Section 7](#7-the-weekly-flowgraph)), 20 MS/s, BPSK 1/2, **1000-byte payload (344 symbols)** because the phase error grows with frame length.
* **Channel:** noise (`noise`), carrier offset (`cfo_hz`) and sample-clock offset (`sfo_ppm`).
* **Residual error:** a Rotator after Sync Long adds `res_hz`, the part of the CFO the preamble "missed", so we control exactly what the pilots must remove.
* **Counting:** ~30 s per run (300–1300 frames) in `runs/<name>.log`: triggers, aligned, **decoded** (decoded % = decoded / triggers).
* **Probe:** one `PHASEPROBE` line per frame with β of every symbol, the *drift* (change of β over the frame) and the share of symbols on the *wrong side* of zero without correction. `week5_plots.py` computes all numbers below.

---

## 1. The phase correction in the code

A left-over error Δf turns each 80-sample symbol further by **step = 2π·Δf·80/fs** (20 MS/s: Δf × 2.51·10⁻⁵ rad). 1 kHz is only 0.025 rad per symbol, but 8.7 rad over 344 symbols. The four **pilots** (k = −21, −7, +7, +21; bins 11, 25, 39, 53) carry known values, so a rotation common to the whole symbol can be measured on them and removed.

| Step in `frame_equalizer_impl.cc` | Code (simplified) | Values changed |
|---|---|---|
| 1. Clock-offset ramp | bin i × exp(j·2π·n·80·(ε₀ + d_er)·(i − 32)/64) | all 64 bins, growing with i and n |
| 2. **Estimate β** | β = arg( p·(bin11 + bin25 + bin39) − p·bin53 ), p = POLARITY[(n − 2) mod 127] | none |
| 3. Drift tracking | er from consecutive pilots; d_er = 0.9·d_er + 0.1·er | none (used in step 1) |
| 4. **Remove β** | bin × exp(−jβ) | all 64 bins, same angle |
| 5. Equalize | LS / LMS / COMB / STA → 48 data values | divided by channel estimate |

**ε₀ = CFO / carrier frequency**: the equalizer does not measure the clock error, it assumes it equals the carrier error (one crystal drives both). **In short:** β removes a rotation that is the same on every subcarrier (Exp 1–3); the ramp removes one that grows across the subcarriers (Exp 4). The probe repeats steps 2 and 4 next to the equalizer (it does not apply step 1) and only measures.

---

## 2. Experiment 0 – baseline

| Run | payload | decoded | drift of β (RMS) | wrong side without correction |
|---|---|---|---|---|
| W5_base | 10 B (14 symbols) | 503 / 503 (100 %) | 0.11 rad | 0 % |
| W5_base1000 | 1000 B (344 symbols) | 510 / 510 (100 %) | **2.7 rad** | **23 %** |

With nothing injected a long frame still drifts 2.7 rad: the preamble's own error, ±310 Hz, as measured in Week 4. Harmless for 14 symbols, damaging for 344.

---

## 3. Experiment 1 – why the phase must be corrected

| res_hz (Hz) | 0 | 200 | 500 | 1000 | 2000 | 5000 | 10000 | 20000 | −2000 |
|---|---|---|---|---|---|---|---|---|---|
| predicted drift (rad) | 0 | 1.73 | 4.32 | 8.65 | 17.3 | 43.2 | 86.5 | 172.9 | −17.3 |
| measured drift (rad) | −0.37 | 1.39 | 4.15 | 8.33 | 16.9 | 43.2 | 86.1 | 172.8 | −17.7 |
| wrong side **without** correction | 23 % | 25 % | 42 % | 49 % | 50 % | 50 % | 50 % | 50 % | 50 % |
| decoded **with** correction | 510/510 | 529/529 | 780/780 | 598/598 | 500/500 | 1370/1371 | 534/534 | 819/820 | 397/397 |

![Figure 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig02_flip_vs_cfo.png)

*Figure 2: symbols on the wrong side without correction (orange) and frames decoded with it (blue).*

![Exp 1 constellations](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp1_constellations.png)

*Probe screenshots (left without β, right with β): arcs (500 Hz), then rings (≥ 1 kHz) without; always two clusters with.*

**Result.** Without correction a 1000-byte frame is lost from a few hundred hertz (from 1 kHz = guessing). With it, every frame decodes up to **20 kHz** (27.5 turns per frame), for both signs. From ~5 kHz the corrected clusters **stretch along the real axis**: the phase also turns *inside* each symbol, so energy leaks between subcarriers, which one angle per symbol cannot undo. The pilots fix slow drift; Sync Short/Long must remove most of the offset first.

---

## 4. Experiment 2 – does β measure the right thing?

β of each frame is fitted with a straight line; the preamble's own step (−0.0011 rad/symbol) is subtracted.

| res_hz (Hz) | 200 | 500 | 1000 | 2000 | 5000 | 10000 | 20000 | −2000 |
|---|---|---|---|---|---|---|---|---|
| predicted step (rad/symbol) | 0.0050 | 0.0126 | 0.0251 | 0.0503 | 0.1257 | 0.2513 | 0.5027 | −0.0503 |
| measured step | 0.0051 | 0.0131 | 0.0253 | 0.0503 | 0.1265 | 0.2514 | 0.5033 | −0.0503 |
| Δf from slope (Hz) | 204 | 523 | 1007 | 2000 | 5034 | 10005 | 20025 | −2002 |
| β scatter (rad) | 0.016 | 0.016 | 0.016 | 0.016 | 0.016 | 0.017 | 0.020 | 0.016 |

![Figure 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig01_beta_vs_symbol.png)

*Figure 1: β of one typical frame per run (solid) vs the prediction (dashed).*

![Figure 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig03_slope_check.png)

*Figure 3: Δf read back from the slope of β vs the injected Δf.*

**Result.** β matches the injected error within **0.1 %** from 2 kHz up, with the right sign (200–500 Hz: a few percent, smaller than the preamble's frame-to-frame spread). The scatter matches the four-pilot prediction and only grows at 10–20 kHz (inter-carrier interference). **The pilot sum measures exactly what the equalizer removes.**

---

## 5. Experiment 3 – how noisy is the estimate?

`res_hz` = 2000, noise 0.05 → 0.6. Expected scatter of β ≈ 1/√(2·4·SNR).

| noise | SNR | predicted scatter | measured | measured step (injected 0.0503) | decoded |
|---|---|---|---|---|---|
| 0.05 | 26.6 dB | 0.017 | 0.016 | 0.0503 ± 0.0004 | 500 / 500 |
| 0.2 | 14.7 dB | 0.065 | 0.064 | 0.0477 ± 0.0013 | 601 / 601 |
| 0.4 | 8.9 dB | 0.127 | 0.131 | 0.0424 ± 0.0035 | 345 / 345 |
| 0.6 | 5.6 dB | 0.186 | 0.207 | 0.0326 ± 0.0055 | 300 / 313 (95.8 %) |

![Figure 4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig04_noise.png)

*Figure 4: β along one frame per noise level (left); scatter of β vs prediction (right).*

![Exp 3 constellations](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp3_noise.png)

*The corrected clusters grow until they touch (0.4) and overlap (0.6).*

**Result.** The scatter follows the prediction. Even at 5.6 dB β is only 12° off (BPSK needs 90°), so the 13 lost frames are limited by SNR, not by the tracking. The step drops at high noise, but a control run at 0.6 with `res_hz` = 0 gave −0.0136 rad/symbol (the noisy preamble leaves ~−540 Hz); subtracting it gives 0.0451 ± 0.0069, within 1σ of 0.0503. β is unbiased.

---

## 6. Experiment 4 – sample-clock offset

A clock error slides the FFT window further each symbol, which turns each subcarrier by an angle **proportional to k** (Figure 5, right). The pilots at −k and +k turn in opposite directions, so **β ≈ 0**. Prediction: **A** (clock error alone, ε₀ = 0) fails once the outer subcarriers pass ~90°; **B** (with the matching carrier offset, ε₀ = ε) recovers.

| Part | sfo_ppm | cfo_hz (Hz) | ramp at k = 26 (rad) | timing drift (samples) | decoded |
|---|---|---|---|---|---|
| A | 20 | 0 | 1.4 | 0.55 | 585 / 653 (89.6 %) |
| A | 50 / 100 / 200 | 0 | 3.5 / 7.0 / 14.1 | 1.4 / 2.8 / 5.5 | **0 %** |
| B, wrong size | 20 | +306 000 (bug) | 1.4 | 0.55 | 0 % |
| B, wrong sign | 20 | +48 740 | 1.4 | 0.55 | 0 % |
| **B, matching** | 20 / 50 / 100 / 200 | −48 740 / −121 850 / −243 700 / −487 400 | 1.4 … 14.1 | 0.55 … 5.5 | **100 / 100 / 100 / 99.8 %** |

![Figure 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig05_sfo.png)

*Figure 5: decoded frames for A, wrong sign and matching B (left); phase per subcarrier at the end of a frame: a tilt (right).*

<details>
<summary><b>Probe screenshots for Experiment 4</b></summary>

![Exp 4 part A](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp4a.png)
![Exp 4 part B](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/proof_exp4b.png)

*Part A: arcs at 20 ppm, rings from 50 ppm, with and without β. Part B: the probe (no ramp) still shows rings, but the equalizer output is clean and every frame decodes.*

</details>

**Result.** A: frames are detected and aligned but the payload fails, because β cannot see a tilt. B: with the matching carrier offset **every frame decodes up to 200 ppm**, because the equalizer computes the ramp from ε₀ = CFO / 2.437 GHz. If that assumption is wrong it makes things worse: wrong sign → 0 %, wrong size → 0 %. Here a positive `sfo_ppm` pairs with a negative `cfo_hz`. **Bug found:** the Channel Model offset was set as `2π·cfo_hz/samp_rate` instead of `cfo_hz/samp_rate` (2π too large); fixed in `.grc` and `.py`.

---

## 7. The weekly flowgraph

![Figure 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig06_gui.png)

*Figure 6: `demo_s5_phase.grc` (2000 Hz, noise 0.05). Bottom: the probe constellations.*

| Addition | Blocks | Purpose |
|---|---|---|
| **res_hz** (±20 000 Hz) | Rotator between Sync Long and Stream to Vector | residual CFO (Exp 1–3) |
| **sfo_ppm** (0–200) | Channel Model `epsilon = 1 + sfo_ppm·10⁻⁶` | clock offset (Exp 4) |
| **Phase probe** | Embedded Python after the FFT, parallel to the equalizer | β per symbol, constellations without / with correction, `PHASEPROBE` log |
| Payload up to 1500 B, larger TX buffers | `payload_len`, `nsym_frame`, `min_output_buffer` 65 536 / 1024 | long frames (otherwise the TX stalls) |
| CFO fix | `freq_offset = cfo_hz / samp_rate` | `cfo_hz` in real Hz |

**Troubleshooting:** `chunks_to_symbols: Buffer too small` → larger `min_output_buffer`; `.py` edits lost → F5 in GRC regenerates it, edit only the `.py`; slider boxes show defaults → trust `findstr` and the log; clock + carrier offset decodes nothing → wrong sign (`cfo_hz = −sfo_ppm × 2437`); top plot clean but 0 % → it shows one symbol, count decoded frames.

---

## 8. Critical analysis

**What worked:** every claim is a number from the logs; β reproduced the injected error within 0.1 % and its scatter matched the prediction; the Exp 4 predictions (including the wrong-sign failure) were confirmed; a control run explained the slope at high noise, and an unexpected 0 % exposed a real flowgraph bug. The PlutoSDR (Section 10) confirmed the main results over the air.

**Limits:** the residual CFO is injected after Sync Long, so it does not affect the channel estimate like a real error; Sections 2–6 use a flat simulated channel; BPSK only; one run per setting (~1 % differences are noise); the CFO/SFO sign pairing was found experimentally; on the Pluto there is no real clock offset (one clock for TX and RX), so Exp 4 adds it in software.

---

## 9. Answers to the Week 5 questions

| Question | Short answer | Evidence |
|---|---|---|
| Why correct the phase? | The preamble always leaves a frequency error that turns each symbol further by 2π·Δf·80/fs; over a long frame this becomes many turns. Even ±310 Hz puts 23 % of a 1000-byte frame on the wrong side; from 1 kHz it is 50 %. | Exp 0, Exp 1, Sec. 10.1 |
| Code that estimates it | `frame_equalizer_impl.cc`: β = arg( p·(bin11 + bin25 + bin39) − p·bin53 ), p from the polarity sequence; drift tracked from the same pilots. | Sec. 1; Exp 2 (0.1 % sim, 0.2 % Pluto) |
| How is it corrected, which values change? | All 64 bins × e^(−jβ), the same angle on every subcarrier, before equalization. Before that, bin i is turned ∝ (i − 32)·n·(ε₀ + d_er) to remove the clock-offset tilt; ε₀ comes from the carrier offset. | Sec. 1; Exp 1–4 |

---

## 10. Over the air with the PlutoSDR

The experiments were repeated with a **real radio link** (`demo_s5_pluto.py`: TX → Pluto → air → Pluto → RX; the Week 4 Pluto setup). The probe only draws frames whose two LTS copies match, so noise triggers are not plotted.

| | Simulation | PlutoSDR |
|---|---|---|
| Sample rate / frame | 20 MS/s, 1000 B = 344 symbols | **5 MS/s**, **100 B = 44 symbols** |
| Step per symbol | Δf × 2.51·10⁻⁵ rad | Δf × 1.005·10⁻⁴ rad (**4× larger**: symbols 4× longer) |
| Noise / clock offset / CFO | sliders, Channel Model | TX attenuation (real noise) / Channel Model at the RX input / real shift of the TX carrier |
| Runs | ~30 s by hand | 50 s each, 23 runs by `run_pluto.py W5`; result = **decoded frames per 50 s** (≈ 200–240 when everything works) |

### 10.1 Exp 0–2 – residual CFO

| res_hz (Hz) | 0 | 200 | 500 | 1000 | 2000 | 5000 | 10000 | 20000 | −2000 |
|---|---|---|---|---|---|---|---|---|---|
| predicted drift (rad) | 0 | 0.88 | 2.21 | 4.42 | 8.85 | 22.1 | 44.2 | 88.5 | −8.85 |
| measured drift (rad) | −0.15 | 0.78 | 2.10 | 4.32 | 8.66 | 21.9 | 44.0 | 88.3 | −8.86 |
| wrong side without correction | 7 % | 8 % | 29 % | 63 % | 51 % | 54 % | 51 % | 51 % | 51 % |
| Δf from slope of β (Hz) | – | 200 | 506 | 1012 | 1997 | 4994 | 9980 | 19989 | −1972 |
| β scatter (rad) | 0.024 | 0.023 | 0.023 | 0.022 | 0.024 | 0.033 | 0.034 | 0.077 | 0.030 |
| decoded / 50 s | 217 | 222 | 242 | 223 | 225 | 208 | 209 | **20** | 220 |

![Figure 7](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig07_pluto_beta.png)

*Figure 7: β along one typical Pluto frame (solid) vs prediction (dashed); 4× steeper than Figure 1.*

![Figure 8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig08_pluto_slope.png)

*Figure 8: Δf read back from β (simulation and Pluto on the diagonal) and decoded frames per Pluto run.*

* **Same as in simulation:** β follows the injected error within **0.2 %** from 2 kHz up (1.4 % everywhere), with the right sign. Without correction half of the symbols are wrong from ~1 kHz; with it everything up to 10 kHz decodes as well as with no error.
* **The Pluto's own preamble error is tiny** (−0.15 rad = −31 Hz): TX and RX share one clock.
* **New limit at 20 kHz:** β is still right (88.3 of 88.5 rad) but only 20 frames decode. At 5 MS/s the subcarriers are only **78 kHz** apart, so 20 kHz is **26 %** of the spacing (6 % in simulation): strong inter-carrier interference that one angle per symbol cannot undo.
* **1000-byte frames:** only 23 decoded in 50 s, with β jumping (scatter 4.2 rad). The PC drops samples (`O`), and a long frame is likely to contain a gap, so the Pluto runs use 100-byte frames.

### 10.2 Exp 3 – noise

`res_hz` = 2000 Hz, signal lowered with the TX attenuation.

| TX att. | SNR | predicted scatter | measured | step (injected 0.2011) | decoded / 50 s |
|---|---|---|---|---|---|
| 20 dB | 25.0 dB | 0.020 | 0.024 | 0.198 | 225 |
| 30 dB | 16.8 dB | 0.051 | 0.069 | 0.199 | 203 |
| 40 dB | 10.3 dB | 0.108 | 0.164 | 0.189 | 88 |
| 45 dB | 7.3 dB | 0.152 | 0.294 | 0.189 | 7 |
| 40 dB, **res_hz = 0** (control) | 10.7 dB | 0.103 | 0.108 | 0.000 | 184 |

![Figure 9](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig09_pluto_noise.png)

*Figure 9: scatter of β vs SNR: prediction, simulation and Pluto.*

The scatter grows as the SNR falls, but with 2000 Hz it is **1.2–1.9×** the prediction, while the control **without** offset matches it (0.108 vs 0.103) and decodes twice as many frames. So on the Pluto a left-over error costs extra at low SNR; we did not find the cause. The step stays close to the injected value (no preamble error to add).

### 10.3 Exp 4 – clock offset

| ppm | 20 | 50 | 100 | 200 | 20 + wrong-sign CFO |
|---|---|---|---|---|---|
| ramp at k = 26 at frame end | 0.18 rad | 0.45 rad | 0.90 rad | 1.80 rad | 0.18 (+0.18) |
| **A** (clock only): decoded / 50 s | 179 | 193 | 139 | **29** | 192 |
| **B** matching CFO | −48.7 kHz | −122 kHz | **−244 kHz** | **−487 kHz** | – |
| **B**: decoded / 50 s | 205 | 143 | **0** | **0** | – |

![Figure 10](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig10_pluto_sfo.png)

*Figure 10: part A and B, simulation (top, 1000-byte frames) vs Pluto (bottom, 100-byte frames).*

* **A depends on frame length:** with 44 symbols the ramp is 8× smaller than with 344, so 50 ppm still decodes and decoding collapses only at 200 ppm (1.8 rad), in line with the simulation (1.4 rad → 89.6 %, 3.5 rad → 0 %). For the same reason the wrong sign is harmless here.
* **B fails at 100 and 200 ppm for a new reason:** the matching carrier offsets (−244 / −487 kHz) are outside the **±156 kHz** the preamble can measure at 5 MS/s (Week 4, Section 12.4). At 5 MS/s a crystal error above ~**64 ppm** cannot be handled at all.

### 10.4 Screenshots

![Figure 11](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/fig11_pluto_constellations.png)

*Figure 11: Pluto GUI: c_long, equalizer output (top), probe without (bottom left) and with β (bottom right). 2000 Hz: arcs → two clean clusters. 10/20 kHz: ring → clusters stretched along I (ICI). 40 dB: same, noisier. 50 ppm: crescents with and without β (a tilt). 200 ppm alone and 100 ppm + matching CFO: broken. 20 ppm + matching CFO: clean.*

<details>
<summary><b>Full-size Pluto screenshots</b></summary>

[no offset](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_base.jpg) · [1000 B](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_base1000.jpg) · [2000 Hz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_r2000.jpg) · [10 kHz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_r10000.jpg) · [20 kHz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_r20000.jpg) · [att 40, 2000 Hz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_att40_r2000.jpg) · [att 40, 0 Hz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_att40_r0.jpg) · [50 ppm](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_s50.jpg) · [200 ppm](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_s200.jpg) · [20 ppm wrong sign](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_s20c.jpg) · [20 ppm matching](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_s20cn.jpg) · [100 ppm matching](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_05/images/week5/raw/pluto_s100cn.jpg)

</details>

### 10.5 Summary

| | Simulation (20 MS/s, 344 symbols) | PlutoSDR (5 MS/s, 44 symbols) |
|---|---|---|
| β vs injected error | within 0.1 % | within 0.2 % |
| Correction works up to | 20 kHz | 10 kHz (20 kHz = 26 % of the spacing → ICI) |
| Preamble's own error | ±310 Hz | −31 Hz (one clock) |
| β scatter | matches prediction | matches without offset; 1.2–1.9× with 2 kHz at low SNR |
| Clock offset alone | fails from 50 ppm | fails at ~200 ppm (short frames) |
| + matching carrier offset | all decoded up to 200 ppm | only up to 50 ppm (±156 kHz range) |

---

## Files

| File | Content |
|---|---|
| `Semana_05/demo_s5_phase.grc` / `.py` | weekly flowgraph (with the CFO fix) |
| `Semana_05/week5_plots.py`, `week5_pluto_plots.py` | numbers and Figures 1–5 / 7–10 from the logs |
| `Semana_05/runs/W5_*.log` | simulation logs |
| `Semana_05/pluto/` | `demo_s5_pluto.py`, `demo_s5_pluto_phase_probe.py`, `run_pluto.py`, `RUN_W5_PLUTO.bat`, `p5stats.py` |
| `Semana_05/pluto/runs/P5_*` | Pluto logs and Wireshark files |
| `Semana_05/images/week5/` | figures; `proof_*` / `raw/` = GUI screenshots |

