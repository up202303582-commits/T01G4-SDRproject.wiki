# Week 4: OFDM Sync Long (Symbol Alignment) & Stream to Vector

Week 3 showed that Sync Long removes the frequency offset and finds the two LTS peaks. This week covers its second job, **symbol alignment**: cutting the stream at exactly the right sample so that every 64-sample block sent to the FFT is one OFDM symbol without its cyclic prefix. *Stream to Vector* then packs these blocks into vectors (Section 2.4 of the paper; **WiFi Sync Long** and `blocks_stream_to_vector` in gr-ieee802-11 `maint-3.10`).

Week 3 already explains the "+64" (1.1), the matched filter (1.2), the CFO correction (2) and the delayed input (3); they are not repeated. This page adds measurements on the running receiver, first in simulation (Sections 2–7) and then **over the air with the ADALM-PLUTO** (Section 12).

## Objectives

* Explain how symbol alignment works and the code for equation 6.
* Explain why alignment uses a matched filter but detection does not, and why 64 is added in equation 7.
* Explain what Stream to Vector does.
* Measure how precise the alignment must be, in simulation and on the PlutoSDR.

**Contents:** [Method](#how-the-results-were-obtained) · [1. Algorithm](#1-the-alignment-algorithm-and-the-code-for-equation-6) · [2. Exp 1](#2-experiment-1--matched-filter-peaks-in-noise) · [3. Exp 2](#3-experiment-2--how-long-must-the-search-window-be) · [4. Exp 3](#4-experiment-3--how-exact-must-the-alignment-be) · [5. Exp 4](#5-experiment-4--coarse-vs-fine-frequency-estimate) · [6. Exp 5](#6-experiment-5--is-alignment-ever-the-bottleneck) · [7. Exp 6](#7-experiment-6--stream-to-vector) · [8. Flowgraph](#8-the-weekly-flowgraph) · [9. Troubleshooting](#9-troubleshooting) · [10. Critical analysis](#10-critical-analysis) · [11. Answers](#11-answers-to-the-week-4-questions) · [12. PlutoSDR](#12-over-the-air-with-the-plutosdr) · [Files](#files)

---

## How the results were obtained

All results come from the running receiver in GNU Radio Companion (3.10.12, Radioconda, Windows). `demo_s4_sync_long.grc` is the team's master flowgraph plus the probes in [Section 8](#8-the-weekly-flowgraph).

* **TX:** gr-ieee802-11 chain inside the flowgraph; 10-byte payload, BPSK 1/2 unless stated; 500 + 4000 zero samples around each frame.
* **Channel:** Channel Model with white noise (`noise` voltage), optional CFO, no multipath; 20 MS/s. SNR ≈ 20·log10(1/noise): 0.05 → 26 dB, 0.3 → 10.5 dB, 0.6 → 4.4 dB.
* **RX defaults:** threshold 0.56, min_plateau 2, `sync_length` = delay = 320, LS equalizer.
* **Counting:** each run (20–30 s, 300–500 frames) is saved to `runs/<name>.log`, and four lines are counted:

| Count | Log line | Meaning |
|---|---|---|
| triggers | `Tag Debug: short` | Sync Short detected a frame |
| aligned | `Tag Debug: long` | Sync Long output a frame |
| SIGNAL read | `decode_mac :info` | SIGNAL field decoded |
| **decoded** | `VERBOSE PDU DEBUG PRINT` | frame passed the checksum |

"Decoded %" = decoded / triggers. SNR and frequency offset are read from the same PDU lines. Baseline: **505 / 505 / 505 / 505 = 100 %**. The noise generator has a fixed seed, so identical settings give identical per-frame SNRs; this showed that two early 64QAM runs (+1, +4) were copies of τ = 0, and they were discarded. Each setting was run once, so ~1 % differences are not significant.

---

## 1. The alignment algorithm and the code for equation 6

The Sync Short trigger only says *"a frame is near here"*: it fires a few dozen samples into the short training sequence, at a position that changes per frame. The FFT needs the exact first sample of each symbol, which the long training sequence (LTS) provides: two identical 64-sample copies (T1, T2) after a 32-sample guard (GI2).

**Step 1 – matched filter** (equation 6):

$$c[n] = \sum_{k=0}^{63} s[n+k]\,LT^*[k]$$

When the window lies exactly on T1 or T2, all 64 products add in phase and $|c[n]|$ forms a sharp peak; elsewhere it stays small. The two peaks are exactly **64 samples** apart ([Figure 1](#fig1)).

**Step 2 – pick the pair.** Sync Long stores $c[n]$ for `sync_length` samples after the trigger and looks for two of the four largest peaks that are 64 apart:

```cpp
// simplified from lib/sync_long.cc (gr-ieee802-11, maint-3.10)
void search_frame_start() {
    d_cor.sort(compare_abs);                  // largest |c[n]| first
    std::vector<std::pair<gr_complex,int>> vec(d_cor.begin(), d_cor.end());
    d_frame_start = SYNC_LENGTH;              // fallback if no pair is found
    for (int i = 0; i < 3; i++) {             // only the 4 largest peaks
        for (int k = i + 1; k < 4; k++) {
            int diff = abs(vec[i].second - vec[k].second);
            if (diff == 64 || diff == 63 || diff == 65) {
                d_frame_start = std::min(vec[i].second, vec[k].second);   // = T1
                d_freq_offset = arg(first * conj(second)) / diff;         // fine CFO (Week 3)
                if (diff == 64) return;
            }
        }
    }
}
```

The matched filter is a `fir_filter_ccc` with the stored `LONG` taps (`d_fir.filterN(...)` in the SYNC state).

**Step 3 – cut the stream** (COPY state, delayed input, Week 3 Section 3):

```cpp
int rel = d_offset - d_frame_start;
if (rel >= 0 && (rel < 128 || ((rel - 128) % 80) > 15)) {   // keep T1+T2, then drop each 16-sample CP
    out[o++] = in_delayed[i] * exp(gr_complex(0, d_offset * d_freq_offset));
}
```

The first 128 samples are T1 and T2; then of every 80 samples the 16 CP samples are dropped. The paper's $n_P = \max(N_P) + 64$ (equation 7) and the code's "first peak + 128" are the same sample.

| If… | then… | tested in |
|---|---|---|
| noise hides the peaks | wrong pair or fallback | Exp 1, 5 |
| `sync_length` ends before T2 | wrong pair or fallback | Exp 2 |
| the cut is a few samples off | FFT window misaligned | Exp 3 |
| the stream is not cut in multiples of 64 | every FFT mixes two symbols | Exp 6 |

---

## 2. Experiment 1 – matched-filter peaks in noise

A probe was added next to Sync Long: the same LTS matched filter, normalised by the power over 64 samples (perfect match = 1), shown in a time sink triggered at 0.8.

<a name="fig1"></a>
![Figure 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig01_clong_measured.png)

*Figure 1: `c_long[n]` at noise 0.05. T1 and T2 reach 1.0, 3.2 µs (64 samples) apart. The side peak (~0.5) 64 samples before T1 comes from GI2, a copy of the second half of the LTS.*

| noise | SNR | T1 | T2 | side peak | T1 → T2 | predicted √(SNR/(1+SNR)) |
|---|---|---|---|---|---|---|
| 0.05 | 26 dB | 1.00 | 1.00 | 0.53 | 3.19 µs | 0.999 |
| 0.30 | 10.5 dB | 0.96 | 0.96 | 0.50 | 3.05 µs* | 0.96 |
| 0.60 | 4.4 dB | 0.87 | 0.84 | 0.50 | 3.05 µs* | 0.86 |

\* cursor resolution about ±0.2 µs; expected 64 / 20 MHz = 3.2 µs.

![Figure 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig02_peaks_vs_noise.png)

*Figure 2: measured peaks against √(SNR/(1+SNR)): the signal adds coherently, the noise only adds to the normalising power.*

**Observations:** even at 4.4 dB the peaks stay at 0.84–0.87, far above the c_long noise floor (0.2–0.3), thanks to the 18 dB processing gain of a 64-sample coherent sum. Sync Short's c[n] (Week 2) is a flat plateau that only says *"there is a frame"*; the matched filter gives a sharp peak on one exact sample.

---

## 3. Experiment 2 – how long must the search window be?

`sync_length` (= delay) swept finely, counting aligned and decoded frames separately.

| sync_length | triggers | aligned (tag) | decoded | decoded % |
|---|---|---|---|---|
| 160 | 323 | 323 | 0 | 0 % |
| 192 | 271 | 271 | 0 | 0 % |
| 208 | 313 | 313 | 0 | 0 % |
| 210 | 353 | 353 | 0 | 0 % |
| 217 | 335 | 335 | 0 | 0 % |
| **220** | 317 | 317 | **317** | **100 %** |
| 223 | 323 | 323 | 323 | 100 % |
| 224 | 462 | 462 | 462 | 100 % |
| 240 | 317 | 317 | 317 | 100 % |
| 256 | 315 | 315 | 315 | 100 % |
| 320 (default) | 294 | 294 | 294 | 100 % |
| 480 | 317 | 317 | 317 | 100 % |

![Figure 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig03_sync_length.png)

*Figure 3: every frame is tagged at every length, but decoding only works from 220 on.*

<details>
<summary><b>Proof: console counts for Experiment 2</b></summary>

![console counts for Experiment 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/proof_exp2_counts.png)

</details>

**Observations**
* **The edge is between 217 and 220.** Below it T2 is outside the window. T1 and the GI2 side peak are *also* 64 apart, so `search_frame_start()` takes the side peak as the start (**64 samples too early**) or falls back to `sync_length`. Nothing decodes.
* **A tag is not proof of alignment:** the block tags a "frame" even in the fallback case, with no warning. Only the decoded count shows the failure.
* So T2's peak sits ~218 samples after the trigger and T1 ~154; since the LTS starts 192 samples into the preamble, the trigger fires ~38 samples into the STS. The default 320 leaves ~100 samples of margin.
* Week 3 found 81 % at 160 (chance pairs of STS peaks); we got 0 %. Trigger timing depends on threshold, min_plateau and noise; not investigated further.

---

## 4. Experiment 3 – how exact must the alignment be?

A live slider `delay_offset` = τ sets Sync Long's delay to `sync_length + τ`. **Positive** τ starts each FFT window τ samples *early* (inside the CP); **negative** τ starts it *late* (into the next symbol). Week 3 saw failures at delays 328 and 336 (τ = +8, +16) without an explanation.

| τ | BPSK 1/2 | 64QAM 3/4 | receiver SNR | constellation (BPSK) |
|---|---|---|---|---|
| −16, −8 | gone | – | – | collapsed to the centre |
| −4 | 299/299 = **100 %** | 0/418 = **0 %** | 9.5 dB | blurred |
| −2 | 186/319 = **58 %** | 0/296 = **0 %** | 4.6 dB | rotated |
| −1 | 298/298 = 100 % | 203/515 = **39 %** | 16.6 dB | almost clean |
| **0** | 302/302 = 100 % | 310/310 = 100 % | 26.7 dB | clean |
| +1 | 319/319 = 100 % | – | 21.4 dB | clean |
| +2 | 313/313 = 100 % | 179/305 = **59 %** | 22.1 dB | clean |
| +4 | 330/330 = 100 % | – | 26.2 dB | clean |
| **+8** | **0/455 = 0 %** | **0 %** | – | rotated per frame, ×7 |
| +12 | 323/323 = 100 % | 286/333 = **86 %** | 24.1 dB | clean |
| **+16** | **0/316 = 0 %** | **0 %** | – | rotated, ×3 |
| +20 | 183/305 = **60 %** | 0/351 = **0 %** | 23.8 dB | blurred |
| +24 | gone | – | – | cloud |

Noise 0.05, LS equalizer. "–" = not measured (the 64QAM +1/+4 runs were invalid, see Method).

![Figure 4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig04_delay_offset.png)

*Figure 4: decoded fraction vs τ (bars BPSK, diamonds 64QAM) and the predicted pilot-sum size (grey); red ✕ = sum exactly zero.*

![Figure 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig05_constellations_bpsk.png)

*Figure 5: BPSK constellations per τ. At +8 the points sit at ±7, at +16 at ±3.*

<details>
<summary><b>Proof: console counts and full-size screenshots</b></summary>

![console counts for Experiment 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/proof_exp3_counts.png)

BPSK: [−16](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_m16.png) · [−8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_m8.png) · [−4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_m4.png) · [−2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_m2.png) · [−1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_m1.png) · [0](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_0.png) · [+4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p4.png) · [+8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p8.png) · [+8 (2)](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p8_hold.png) · [+12](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p12.png) · [+16](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p16.png) · [+20](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p20.png) · [+24](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_bpsk_delay_p24.png) — 64QAM: [0](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_64qam_delay_0.png) · [−20](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/gui_64qam_delay_m20.png)

</details>

### 4.1 Expected: the CP makes the tolerance asymmetric

* **τ > 0 (early):** the window still holds one whole symbol, circularly shifted = a phase ramp across subcarriers. The LTS gets the same ramp, so the channel estimate removes it: +1 to +12 decode 100 %.
* **τ < 0 (late):** the window takes |τ| samples of the next symbol (ISI). The SNR shows it: 26.7 → 16.6 dB at −1 → 9.5 dB at −4.
* **τ > 16:** past the CP, ISI from the previous symbol (+20 = 60 %, +24 gone).
* **64QAM is far less tolerant** (points ~0.3 apart): 39 % at −1, 0 % where BPSK still decodes 58–100 % (−2, −4, +20), and 59 % / 86 % at +2 / +12 ([Figure 7](#fig7)).

<a name="fig7"></a>
![Figure 7](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig07_constellations_64qam.png)

*Figure 7: 64QAM at τ = 0 (8×8 grid) and τ = −20 (round cloud, ±4 axis).*

### 4.2 Unexpected: two holes inside the CP

The CP argument predicts 0 … +16 all work, but **+8 and +16 decode 0 %** while +4 and +12 decode 100 % (repeated three times, and with every equalizer). At +8 the constellation rotates to a new angle each frame.

**Our explanation: the pilots cancel.** The equalizer (`frame_equalizer_impl.cc`) estimates a common phase β per symbol from the pilots k = −21, −7, +7, +21. For the two LTS symbols this happens *before* any channel estimate exists, so the timing ramp 2π·k·τ/64 is still there. The four LTS pilot terms then sum to

$$\left|\sum\right| = 4\,\left|\cos(14\theta)\,\cos(7\theta)\right|, \qquad \theta = \frac{\pi\tau}{32}$$

which is **exactly zero at τ = 8, 16, 24**:

![Figure 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig06_pilot_phasors.png)

*Figure 6: the four pilot phasors and their sum (red) for τ = 0, 4, 8, 12, 16.*

With a zero sum, β is the angle of the noise, different on T1 and T2, so the two copies are de-rotated by different random angles before averaging. The channel estimate becomes too small and randomly rotated: exactly the rotated, ×3–×7 frames we saw. The same idea explains the irregular values:

| τ | pilot sum (of 4) | ISI? | result |
|---|---|---|---|
| +1, +2 | 0.6, 0.7 | no | 100 % |
| +8, +16 | **0** | no | **0 %** |
| −1 | 0.6 | 1 sample | 100 % |
| −2 | 0.7 | 2 samples | **58 %** (small sum + ISI) |
| −4 | 2.6 | 4 samples | **100 %** (large sum survives) |
| +20 | 1.1 | 4 samples | **60 %** |

This is why −2 is *worse* than −4; Week 3's simulation shows the same (318: 14/30, 316: 30/30, 340: 10/30, failures at 328/336). With the **COMB** equalizer (pilots 14 subcarriers apart) the tolerance shrinks to ~2 samples, where the ramp between pilots reaches π. **Caveat:** consistent with every measurement, but not confirmed inside `frame_equalizer_impl.cc`.

**Conclusion:** alignment must be exact; a few samples early is the only safe direction, and even there some shifts fail without any warning.

---

## 5. Experiment 4 – coarse vs fine frequency estimate

The full CFO sweep is in Week 3. One frame at CFO = 0 shows what each stage adds (f = ω · 20·10⁶ / 2π):

| CFO set | Coarse (Sync Short tag) | Total after fine stage (Sync Long tag) | Decoded |
|---|---|---|---|
| 0 kHz | 0.00149614 rad/sample = **4.76 kHz** | −0.0001982 rad/sample = **−0.63 kHz** | 505/505 |

The fine estimate (lag 64, 4× longer than lag 16) cuts the error ~7.5×. Statistics over all frames: [Figure 9](#fig9); real offsets on the Pluto: [Section 12.4](#124-exp-4--real-carrier-offset).

---

## 6. Experiment 5 – is alignment ever the bottleneck?

| noise | SNR | triggers | aligned | decoded | % | CFO error (RMS) |
|---|---|---|---|---|---|---|
| 0.05 | 26.6 dB | 467 | 467 | 467 | 100 % | 302 Hz |
| 0.10 | 20.7 dB | 360 | 360 | 360 | 100 % | 612 Hz |
| 0.20 | 14.7 dB | 320 | 320 | 320 | 100 % | 1228 Hz |
| 0.30 | 11.2 dB | 308 | 308 | 308 | 100 % | 1843 Hz |
| 0.40 | 8.9 dB | 311 | 311 | 311 | 100 % | 2454 Hz |
| 0.50 | 7.0 dB | 302 | 302 | 302 | 100 % | 3078 Hz |
| 0.60 | 5.6 dB | 339 | 339 | 338 | 99.7 % | 3563 Hz |

![Figure 8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig08_snr.png)

*Figure 8: aligned and decoded frames vs SNR.*

<a name="fig9"></a>
![Figure 9](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig09_cfo_error.png)

*Figure 9: CFO error vs SNR; this page and Week 3 agree within a few percent.*

<details>
<summary><b>Proof: counts and per-frame SNR / offset</b></summary>

![console counts for Experiment 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/proof_exp5_counts.png)
![SNR example](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/proof_exp5_snr_example.png)

</details>

**Observations:** aligned = triggers in every row down to 5.6 dB, so **alignment never failed**; the first failure is one SIGNAL field at 5.6 dB, as the 18 dB matched-filter gain predicts. The CFO error grows with the noise voltage (~300 Hz per 0.05) and matches Week 3 (612 vs 632 Hz at ~20 dB), far inside the ±156 kHz fine range. The SNR estimate reads ~1 dB high at every level. The slider stops at 0.6, before detection fails (~0 dB, Week 2).

---

## 7. Experiment 6 – Stream to Vector

`blocks_stream_to_vector(64)` packs 64 consecutive samples into one vector (one FFT input), so the item rate drops by 64. A Tag Debug after it (`s2v`) was compared with the one after Sync Long:

| frame | offset after Sync Long (samples) | after Stream to Vector (vectors) | samples ÷ 64 | tag value (both) |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | −0.0001982 |
| 2 | 4480 | 70 | **70** | 0.000128767 |
| 3 | 8960 | 140 | **140** | −3.4362e-05 |
| 4 | 13440 | 210 | **210** | −3.33446e-05 |

285 / 285 / 285 frames tagged after Sync Short, Sync Long and Stream to Vector; all 285 decoded.

<details>
<summary><b>Proof: Tag Debug output</b></summary>

![Tag Debug output for Experiment 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/proof_exp6_tags.png)

</details>

**Observations**
* **It only regroups:** vector offset = sample offset ÷ 64 and the tag keeps its value; no sample is changed.
* **Every frame starts on a multiple of 64**, because Sync Long pads its output with zeros to a multiple of 64 before the next frame. Otherwise every FFT of a frame would mix two symbols, like a wrong `delay_offset`.
* The spacing can be checked by hand: 128 + 0.8·(6021 − 320 − 154 − 128) ≈ 4463, padded to **4480** = 70 vectors.
* (The `s2v` line is sometimes printed before `long`: separate threads, only the offsets matter.)

---

## 8. The weekly flowgraph

![Figure 10](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig10_gui.png)

*Figure 10: `demo_s4_sync_long.grc` (BPSK 1/2, noise 0.05): received signal, c[n], the new c_long probe and the constellation.*

| Addition | Blocks | Purpose |
|---|---|---|
| **c_long probe** | `fir_filter_xxx` (taps `ltf_taps`) → magnitude, divided by √(moving average of \|x\|², 64) → time sink | normalised LTS matched filter (Exp 1) |
| `ltf_taps` | `np.conj(np.fft.ifft(np.fft.ifftshift(ltf_freq))[::-1])`, normalised | matched-filter taps |
| **delay_offset** | QT GUI Range −32…32; delay = `int(sync_length) + int(delay_offset)` | shift the FFT window (Exp 3) |
| **Tag Debugs** | `short`, `long`, `s2v` (vlen 64), key `wifi_start` | counts and offsets (Exp 2–6) |
| logs | Decode MAC / Parse MAC `log = True` | decoded count, SNR, CFO |
| channel | `freq_offset = cfo_hz/samp_rate` (fixed in Week 5: it was 2π× too large; all Week 4 simulation runs used cfo_hz = 0, so no result changes) | noise and CFO |

---

## 9. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Missing Block key: filter_fir_filter_xxx` | id in GNU Radio 3.10 is `fir_filter_xxx` | rename the id |
| .py edits disappear | F5 / save in GRC regenerates the .py | finish .py edits first; or run only the .py |
| Slider box shows the old value | display uses the slider's own default | trust `findstr` and the log SNR |
| Run saved under the wrong name | log named before the value was changed | `findstr /c:"self.delay_offset = delay_offset" demo_s4_sync_long.py` before each run |
| "64QAM" run shows two clusters | regeneration reset `encoding` to 0 | check `encoding: 7` count = decoded count |
| Aligned count doubled | `s2v` Tag Debug also prints `Source: sync_long` | count `Tag Debug: long` |
| 100 % tags but 0 decoded | window too short, or a hole in τ | always count decoded frames |

```bat
for %p in ("Tag Debug: short" "Tag Debug: long" "decode_mac :info" "VERBOSE PDU DEBUG PRINT") do @(findstr /c:"%~p" runs\<name>.log | find /c /v "")
```

---

## 10. Critical analysis

**What worked:** counting frames instead of judging plots revealed tags without decoding (Exp 2) and the 0 % holes at +8/+16 (Exp 3). The pilot-sum formula predicted the +16 hole before it was measured and explains Week 3's 328/336 failures and the −2 vs −4 order. Two setups (Week 3 script, Week 4 GRC) give the same CFO-error curve, and the Pluto (Section 12) reproduces the main trends on real hardware.

**Limits**
* Sections 2–7 use a flat simulated channel (no multipath, no sampling offset); Section 12 adds a real link but only in one room, with one Pluto.
* One payload size per setup, one run per point (~300–470 frames): differences below ~1 % are noise.
* The pilot explanation (4.2, 12.3) is not confirmed in the C++ code; neither is the Week 3 difference at `sync_length` 160.
* 64QAM +1/+4 still need a valid simulation run; the noise sweep stops at 0.6.

---

## 11. Answers to the Week 4 questions

| Question | Short answer | Evidence |
|---|---|---|
| How is symbol alignment done? | Matched filter with the 64-sample LTS, keep the 4 largest peaks, take the pair 64 apart; output from T1, keep 128 samples, then drop 16 / keep 64 per symbol. | Sec. 1, Fig. 1, Exp 2 |
| Why a matched filter here, not in detection? | Sample-exact, noise-robust peak (≈ 18 dB gain) but 64 multiplications per sample; detection runs on the whole stream and only needs "is there a frame". | Exp 1, Exp 5 |
| Code for equation 6 | `d_fir.filterN()` and `search_frame_start()` in `lib/sync_long.cc` | Sec. 1 |
| Why + 64 in equation 7? | A peak marks the *start* of an LTS copy, so last peak + 64 = start of SIGNAL (the code: first peak + 128). | Sec. 1, Exp 2 |
| What does Stream to Vector do? | Packs 64 samples into one vector; rate ÷ 64, tag offsets ÷ 64; works because Sync Long pads frames to multiples of 64. | Exp 6 |

---

## 12. Over the air with the PlutoSDR

Experiments 2–5 were repeated with a **real radio link**: same TX and RX chain, but the frames go through an ADALM-PLUTO (Pluto Sink → air → Pluto Source) instead of the Channel Model. Exp 1 is visible in the screenshots (c_long peaks ≈ 0.95); Exp 6 is software only and was not repeated.

### 12.1 Setup

| | Simulation | PlutoSDR |
|---|---|---|
| Flowgraph | `demo_s4_sync_long.grc` | `demo_s5_pluto.py` (Channel Model and Throttle disabled) |
| Carrier / rate | – / 20 MS/s | 2.437 GHz / **5 MS/s** |
| Frame | 10 B, BPSK 1/2 | 100 B, BPSK 1/2 (64QAM 3/4 where stated) |
| Level | `noise` | TX attenuation (20 dB), RX gain 40 dB |
| Detection | threshold 0.56, min_plateau 2 | threshold 0.56, **min_plateau 40** |
| CFO | Channel Model | real shift of the **TX carrier** |
| Runs | by hand | 40 s each, by `run_pluto.py` |

* **min_plateau 40:** with 2, real noise bumps (10–25 samples above threshold) caused thousands of false triggers; a real STS stays above it for ~100 samples. Threshold 0.8 gave zero triggers (real c[n] peaks at ~0.75).
* **run_pluto.py** writes one value into a copy of the .py, runs it 40 s and saves `runs/P4_<name>.log` and `.pcap`, so a log can never carry the wrong setting.
* **Counting:** about 33 PC overflows (`O`) per run and noise triggers make "decoded %" meaningless, so the measure is **decoded frames per 40 s** (≈ 160–230 when everything works; ±15 % between runs is normal). SIGNAL read = decoded in every run.
* Seven settings were repeated while taking screenshots (`P4s_*`, `P4s2_*`) and gave the same result (e.g. τ = +8: 144, 193, 352/75 s; τ = −2: 0, 0).

### 12.2 Exp 2 – search window

| sync_length | 160 | 192 | 208 | 217 | 220 | 224 | 240 | 480 |
|---|---|---|---|---|---|---|---|---|
| Simulation decoded | 0 % | 0 % | 0 % | 0 % | **100 %** | 100 % | 100 % | 100 % |
| Pluto decoded / 40 s | **0** | **212** | 234 | 209 | 220 | 194 | 163 | 215 |

![Figure 11](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig11_pluto_sync_length.png)

*Figure 11: simulation (top) vs Pluto (bottom).*

The edge moved from 217→220 to **160→192**. min_plateau 40 makes Sync Short fire ~38 samples later, so T2 is now ~218 − 38 ≈ **180** samples after the trigger. The edge depends on the trigger, not the radio. At 160 Sync Long still tagged 774 "frames", none decoded.

### 12.3 Exp 3 – alignment precision

| τ | −16 | −8 | −4 | −2 | −1 | 0 | +1 | +2 | +4 | +8 | +12 | +16 | +20 | +24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sim. BPSK | 0 | 0 | 100 % | 58 % | 100 % | 100 % | 100 % | 100 % | 100 % | **0** | 100 % | **0** | 60 % | 0 |
| **Pluto BPSK** | 0 | 0 | 169 | **0** | **0** | 177 | 160 | 143 | 161 | **144** | 170 | **167** | **13** | 0 |
| Pluto SNR (dB) | – | – | 10.4 | – | – | 25.0 | 21.8 | 21.5 | 23.5 | 18.9 | 20.7 | 19.7 | 27.7 | – |
| Sim. 64QAM | | | 0 % | 0 % | 39 % | 100 % | | 59 % | | 0 | 86 % | 0 | 0 | |
| **Pluto 64QAM** | | | | | **0** | 164 | | 102 | | | 113 | | | |
| pilot sum (of 4) | – | – | 2.6 | 0.7 | 0.6 | 4 | 0.6 | 0.7 | 2.6 | 0 | 1.1 | 0 | 1.1 | 0 |

Pluto values = decoded frames per 40 s; empty = not measured.

![Figure 12](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig12_pluto_delay_offset.png)

*Figure 12: simulation (top) vs Pluto (bottom); red 0 = nothing decoded.*

* **Same:** early (inside the CP) works, late and beyond the CP fail; 64QAM is more fragile (60–70 % of the τ = 0 count at +2/+12, 0 at −1).
* **Different:** the **+8 / +16 holes are gone** (144 and 167 frames), **−1 and −2 fail completely**, and +20 almost dies (13).
* **Our explanation** (not proven): the pilot sum is exactly zero only if the four pilots have the same amplitude. Over the air each pilot also gets its own gain and phase from the Pluto's filters, antennas and room, so the sum at +8/+16 is small but **not zero** and β is usable (the lower SNR at +8 fits). The real filters also spread each symbol, adding ISI, which breaks the offsets with a small sum **and** ISI (−1, −2, +20), while −4 (large sum) survives, as in simulation.
* **Conclusion:** on air the safe range is **0 … +16**; one sample late already loses every frame.

### 12.4 Exp 4 – real carrier offset

The Pluto uses one reference clock for TX and RX (it reads +20 Hz at cfo_hz = 0), so the offset was created by moving the TX carrier. Medians over all frames, f = ω · 5·10⁶ / 2π.

| TX offset | coarse | fine / total | coarse error | fine error | decoded / 40 s |
|---|---|---|---|---|---|
| 0 | −15 Hz | 20 Hz | – | – | 177 |
| +20 kHz | 19 231 | 19 959 | −769 Hz | −41 Hz | 157 |
| +50 kHz | 49 802 | 49 969 | −198 Hz | −31 Hz | 155 |
| +100 kHz | 99 725 | 99 886 | −275 Hz | −114 Hz | 194 |
| −100 kHz | −99 791 | −99 828 | +209 Hz | +172 Hz | 171 |
| +140 kHz | 139 732 | 139 894 | −268 Hz | −106 Hz | 165 |
| **+170 kHz** | **−142 278** | **−142 224** | wrapped | wrapped | **0** |

![Figure 13](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig14_pluto_cfo.png)

*Figure 13: estimated vs set offset; grey band = ±fs/32.*

Up to ±140 kHz the offset is measured within 0.1–0.2 % and every frame decodes; the fine stage is always closer than the coarse one. **+170 kHz is read as −142 kHz** and nothing decodes: the lag-16 coarse estimator only sees ±π = **±fs/32 = ±156 kHz** at 5 MS/s, so 170 kHz wraps to 170 − 312.5 = −142.5 kHz (measured −142.3), and the fine stage (±fs/128 = ±39 kHz) cannot repair it. This is Week 3's predicted limit (±625 kHz at 20 MS/s), measured on hardware.

### 12.5 Exp 5 – signal level

On air the noise cannot be set, so the signal was lowered with the TX attenuation.

| TX att. | SNR | triggers | aligned | decoded / 40 s | CFO error (RMS) |
|---|---|---|---|---|---|
| 10 dB | 29.8 dB | 504 | 480 | 171 | 69 Hz |
| 20 dB | 22.5 dB | 1898 | 1870 | 161 | 304 Hz |
| 40 dB | 9.9 dB | 1207 | 1207 | 82 | 618 Hz |
| 55 / 65 / 75 dB | – | 1178 / 693 / 494 | 1178 / 692 / 489 | **0** | – |

![Figure 14](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig13_pluto_tx_att.png)

*Figure 14: receiver SNR and decoded frames vs TX attenuation.*

Decoding stops between 40 and 55 dB; at 9.9 dB about half the frames still decode (simulation: 99.7 % at 5.6 dB), likely because of filter ISI and 2.4 GHz interference on top of the noise. At 55–75 dB Sync Short and Sync Long still fire 500–1200 times on noise and Wi-Fi, so on air **only decoded frames count**. The SNR does not fall 1 dB per dB (probably TX→RX coupling on the board; not investigated).

### 12.6 Constellations and Wireshark

![Figure 15](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/fig15_pluto_constellations.png)

*Figure 15: GUI during the Pluto runs (c_long probe, constellation after the equalizer, phase probe without/with pilot correction). τ = 0 and +8 give equally tight BPSK clusters; +20 spreads them; 64QAM shows a clean 8×8 grid; at +170 kHz there is no structure (±4 axis).*

Every decoded frame is also written to the run's `.pcap`: `P4s2_Q0.pcap` (64QAM) has **323** packets and `P4_cfo0k.pcap` **177**, the same as the decoded counts; each packet is 141 bytes (17 radiotap + 24 MAC + 100 payload). A Wireshark screenshot is on the Week 5 page.

<details>
<summary><b>Full-size Pluto screenshots</b></summary>

[τ = 0](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_d0.jpg) · [τ = +8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_dp8.jpg) · [τ = +20](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_dp20.jpg) · [64QAM](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_q0.jpg) · [CFO +100 kHz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_cfo100k.jpg) · [CFO +170 kHz](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_04/images/week4/raw/pluto_cfo170k.jpg)

</details>

### 12.7 Summary and Pluto problems

| | Simulation | PlutoSDR |
|---|---|---|
| Shortest `sync_length` | 220 | 160–192 (later trigger) |
| Safe τ | −4…+4, +12 (holes at +8, +16) | 0…+16, no holes; −1, −2 fail |
| CFO range | ±625 kHz at 20 MS/s | ±156 kHz at 5 MS/s |
| Weakest decodable | 5.6 dB, 99.7 % | 9.9 dB, ~50 % |
| Triggers / tags | ≈ frames | include noise; only decoded counts |

| Problem | Fix |
|---|---|
| Pluto blocks red (USB address changed) | `iio.get_pluto_uri()`, called **once** |
| "Invalid packet size, expected 32768 and got 8421"; frames cut | TX buffer = one padded frame, `4901 + 80·nsym_frame` |
| Fixes in the .py lost | run only the .py, never F5 in GRC |
| Thousands of false triggers / none at threshold 0.8 | min_plateau 40, threshold 0.56 |
| Phase probe showed clouds | probe draws only frames whose two LTS copies match (coherence ≥ 0.7) |
| Fewer frames than sent (`O` overflows) | compare decoded counts between runs |

---

## Files

| File | Content |
|---|---|
| `Week_04/demo_s4_sync_long.grc` | weekly flowgraph (master + probes) |
| `Week_04/week4_plots.py`, `week4_pluto_plots.py` | draw Figures 2–4, 6, 8, 9 and 11–14 from the measured numbers |
| `Week_04/runs/*.log` | simulation logs (E2_sl*, E3_*, E3Q_*, E5_n*, E6_s2v) |
| `Week_04/pluto/` | `demo_s5_pluto.py`, `demo_s5_pluto_phase_probe.py`, `run_pluto.py`, `RUN_W4_*.bat`, `p4stats.py` |
| `Week_04/PLUTO_runs_1/`, `Week_04/PLUTO_runs_1 (2)/` | Pluto logs and Wireshark files (`P4_*`, `P4s_*`, `P4s2_*`), split in two folders because of GitHub's 100-file upload limit |
| `Week_04/images/week4/` | all figures; `proof_*` = console screenshots; `raw/` = full-size GUI screenshots |

