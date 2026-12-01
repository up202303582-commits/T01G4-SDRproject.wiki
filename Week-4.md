# Week 4: OFDM Sync Long (Symbol Alignment) & Stream to Vector

Week 3 showed that Sync Long removes the frequency offset and finds the two LTS peaks. This week looks at the second half of its job: **symbol alignment**. Sync Long has to cut the sample stream at exactly the right sample so that every 64-sample block handed to the FFT is one OFDM symbol, with its cyclic prefix removed. *Stream to Vector* then packs those blocks into vectors (Section 2.4 of the paper; **WiFi Sync Long** and `blocks_stream_to_vector` in gr-ieee802-11 `maint-3.10`).

Week 3 already covers why "+64" appears (1.1), why a matched filter is used here and not in detection (1.2), the frequency-offset correction (2) and the delayed input (3). This page builds on those sections and does not repeat them. It adds measurements on the running receiver: how sharp the alignment peaks are in noise, how long the search window must be, **how exact the alignment must be** (including an explanation of the two failing delays that Week 3 left open), and what Stream to Vector does to the stream and its tags.

## Objectives

* Explain how symbol alignment works (algorithm logic) and look at the code that implements equation 6 of the paper.
* Explain why the alignment uses a matched filter but frame detection does not, with measurements.
* Explain why 64 is added in equation 7, with measurements.
* Explain what the Stream to Vector block does.
* Measure how precise the alignment has to be, and why.

**Contents:** [How the results were obtained](#how-the-results-were-obtained) · [1. The alignment algorithm](#1-the-alignment-algorithm-and-the-code-for-equation-6) · [2. Exp 1: matched-filter peaks](#2-experiment-1--the-matched-filter-peaks-in-noise) · [3. Exp 2: search window](#3-experiment-2--how-long-must-the-search-window-be) · [4. Exp 3: alignment precision](#4-experiment-3--how-exact-must-the-alignment-be) · [5. Exp 4: coarse vs fine](#5-experiment-4--coarse-vs-fine-frequency-estimate) · [6. Exp 5: SNR](#6-experiment-5--is-alignment-ever-the-bottleneck) · [7. Exp 6: Stream to Vector](#7-experiment-6--stream-to-vector) · [8. The weekly flowgraph](#8-the-weekly-flowgraph) · [9. Troubleshooting](#9-troubleshooting) · [10. Critical analysis](#10-critical-analysis) · [11. Answers](#11-answers-to-the-week-4-questions) · [Files](#files)

---

## How the results were obtained

Every result on this page comes from the running receiver in GNU Radio Companion (GNU Radio 3.10.12, Radioconda on Windows), not from a separate script. The flowgraph `demo_s4_sync_long.grc` is the team's master flowgraph plus the Week 4 probes described in [Section 8](#8-the-weekly-flowgraph).

* **Transmitter:** gr-ieee802-11 TX chain inside the flowgraph (MAC → mapper → carrier allocator → cyclic prefixer). Payload 10 bytes (38-byte PSDU with the MAC header), BPSK 1/2 unless stated otherwise. Frames are padded with 500 zero samples in front and 4000 behind.
* **Channel:** GNU Radio *Channel Model* with white Gaussian noise (`noise` = noise voltage), optional carrier frequency offset (`cfo_hz`), no multipath and no sampling offset. Sample rate 20 MS/s. SNR ≈ 20·log10(1/noise): 0.05 → 26 dB, 0.1 → 20 dB, 0.3 → 10.5 dB, 0.6 → 4.4 dB.
* **Receiver defaults:** threshold 0.56, min_plateau 2, N_win = 48, `sync_length` = delay = 320, LS equalizer.
* **Counting:** each run lasts 20–30 s or more (about 300–500 frames) and its console output is saved to `runs/<name>.log`. Four numbers are counted per run:

| Count | Log line | Meaning |
|---|---|---|
| triggers | `Tag Debug: short` | Sync Short detected a frame |
| aligned | `Tag Debug: long` | Sync Long output a frame (`wifi_start` tag) |
| SIGNAL read | `decode_mac :info` | SIGNAL field decoded |
| **decoded** | `VERBOSE PDU DEBUG PRINT` | frame passed the checksum |

"Decoded %" on this page is always *decoded / triggers*. The receiver's own SNR estimate and the estimated frequency offset are read from the same PDU lines. A baseline run with all defaults gave **505 / 505 / 505 / 505 = 100 %**.

**Checking the runs.** The channel's noise generator has a fixed seed, so two runs with exactly the same settings produce exactly the same SNR for every frame. Comparing these values between logs showed which runs really had identical settings. As expected, all `sync_length` values from 220 to 480 give the same frames as the baseline (once T2 is in the window, the cut is identical). Unexpectedly, two early 64QAM runs labelled +1 and +4 were copies of the τ = 0 run; they were discarded.

Parameters were changed by editing the generated `demo_s4_sync_long.py` and checked with `findstr` before every run (see [Troubleshooting](#9-troubleshooting)). Each configuration was run once, so differences of about 1 % are not significant.

---

## 1. The alignment algorithm and the code for equation 6

After Sync Short opens its valve, Sync Long receives the samples that follow the trigger. The trigger only says *"a frame is somewhere near here"*. It fires a few dozen samples into the short training sequence, and that position changes from frame to frame. The FFT, however, needs the exact first sample of each symbol. The long training sequence (LTS) provides it: two identical 64-sample copies (T1, T2) after a 32-sample guard interval (GI2).

**Step 1: matched filter.** Every new sample is correlated with the known 64-sample LTS:

$$c[n] = \sum_{k=0}^{63} s[n+k]\,LT^*[k]$$

This is equation 6 of the paper: the positions $N_P$ of the largest correlation peaks. When the 64-sample window lies exactly on T1 or on T2, all 64 products add up in phase and $|c[n]|$ forms a sharp peak. Everywhere else they add up with random phases and stay small. The two peaks are exactly **64 samples** apart ([Figure 1](#fig1)).

**Step 2: pick the pair.** Sync Long stores $c[n]$ for the first `sync_length` samples after the trigger, then looks for two peaks 64 apart:

```cpp
// simplified from lib/sync_long.cc (gr-ieee802-11, maint-3.10)
void search_frame_start() {
    d_cor.sort(compare_abs);                  // largest |c[n]| first
    std::vector<std::pair<gr_complex,int>> vec(d_cor.begin(), d_cor.end());
    d_frame_start = SYNC_LENGTH;              // fallback if no pair is found
    for (int i = 0; i < 3; i++) {             // only the 4 largest peaks
        for (int k = i + 1; k < 4; k++) {
            int diff = abs(vec[i].second - vec[k].second);
            if (diff == 64 || diff == 63 || diff == 65) {   // 64 apart (±1 tolerated)
                d_frame_start = std::min(vec[i].second, vec[k].second);   // = T1
                // first/second = the correlation values at the earlier/later peak
                d_freq_offset = arg(first * conj(second)) / diff;         // fine CFO (Week 3)
                if (diff == 64) return;       // exact match: stop searching
            }
        }
    }
}
```

The matched filter itself is a `fir_filter_ccc` whose taps are the stored `LONG` array, the LTS prepared as a matched filter (`d_fir.filterN(...)` in the SYNC state).

**Step 3: cut the stream.** In the COPY state the block reads the delayed copy of the input (Week 3, Section 3) and starts writing at `d_frame_start`, which is T1:

```cpp
int rel = d_offset - d_frame_start;
if (rel >= 0 && (rel < 128 || ((rel - 128) % 80) > 15)) {   // keep T1+T2, then drop each 16-sample CP
    out[o++] = in_delayed[i] * exp(gr_complex(0, d_offset * d_freq_offset));
}
```

The first 128 samples are T1 and T2. After that, of every 80 samples the first 16 (the cyclic prefix) are dropped and 64 are kept. The paper writes the data start as $n_P = \max(N_P) + 64$ (equation 7): the second peak plus 64. The code starts at the *first* peak and skips 128, which is the same sample, because $\min(N_P) + 128 = \max(N_P) + 64$.

**What can go wrong** (each is tested below):

| If… | then… | tested in |
|---|---|---|
| noise hides the peaks | wrong pair or fallback | Exp 1, Exp 5 |
| the window `sync_length` ends before T2 | wrong pair (side peak + T1) or fallback to `sync_length` | Exp 2 |
| the cut is a few samples early or late | FFT window misaligned | Exp 3 |
| the stream is not cut into multiples of 64 | every FFT mixes two symbols | Exp 6 |

---

## 2. Experiment 1 – the matched-filter peaks in noise

**Goal:** see the two LTS peaks on the running receiver and check how much noise lowers them.

A probe was added in parallel to Sync Long: the same LTS matched filter, normalised by the signal power over the same 64 samples, so that a perfect match gives 1. It is shown in a time sink that triggers at 0.8.

<a name="fig1"></a>
![Figure 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig01_clong_measured.png)

*Figure 1: normalised matched-filter output `c_long[n]`, noise 0.05. The two peaks T1 and T2 reach 1.0 and are 3.2 µs (64 samples) apart. A smaller side peak (about 0.5) appears 64 samples before T1: there the second half of the 64-sample window covers GI2, which is a copy of the second half of the LTS, so half of the products match (0.5 in theory, 0.53 measured).*

| noise | SNR (dB) | T1 peak | T2 peak | side peak | T1 → T2 spacing | predicted √(SNR/(1+SNR)) |
|---|---|---|---|---|---|---|
| 0.05 | 26 | 1.00 | 1.00 | 0.53 | 3.19 µs | 0.999 |
| 0.30 | 10.5 | 0.96 | 0.96 | 0.50 | 3.05 µs* | 0.96 |
| 0.60 | 4.4 | 0.87 | 0.84 | 0.50 | 3.05 µs* | 0.86 |

\* read with the plot zoomed out; cursor resolution about ±0.2 µs. The expected spacing is 64 / 20 MHz = 3.2 µs.

![Figure 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig02_peaks_vs_noise.png)

*Figure 2: measured peak heights against the prediction.*

**Why √(SNR/(1+SNR)):** the normalisation divides by the received power, which is signal + noise. The matched part (the signal) adds up coherently, while the noise part only adds to the denominator. The measured peaks follow this curve within the reading accuracy.

**Observations**
* Even at 4.4 dB the peaks stay at 0.84–0.87, well above the noise floor of c_long (about 0.2–0.3). The 64-sample coherent sum gives a processing gain of 10·log10(64) ≈ 18 dB.
* For comparison, Sync Short's autocorrelation c[n] (Week 2) has a plateau that falls towards its 0.56 threshold at the same noise level. It is a flat plateau that only says *"there is a frame"*, while the matched filter gives a needle-sharp peak that marks one exact sample.

---

## 3. Experiment 2 – how long must the search window be?

**Goal:** find the shortest `sync_length` that still works, which shows where T2 sits after the trigger.

Week 3 (Figure 4) swept `sync_length` = delay in steps of 20–64 samples in simulation. Here the sweep is finer and runs on the receiver itself, and it counts **aligned** and **decoded** frames separately.

| sync_length (= delay) | triggers | aligned (tag) | decoded | decoded % |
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

![Figure 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig03_sync_length.png)

*Figure 3: aligned vs decoded frames. Every frame gets a `wifi_start` tag at every window length, but decoding only works from 220 on.*

<details>
<summary><b>Proof: console counts for Experiment 2</b> (click to expand)</summary>

Each screenshot shows the run command and the four counts (triggers, aligned, SIGNAL read, decoded). The first one shows the `findstr` check that the value in the .py was really changed. Runs 192, 210 and 320 were counted from their logs.

![console counts for Experiment 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/proof_exp2_counts.png)

</details>

**Observations**
* **The edge is between 217 and 220 samples.** Below it, T2's peak is outside the window. The largest peaks left are T1 and the GI2 side peak, and those two are *also* exactly 64 apart (Figure 1). `search_frame_start()` therefore accepts them as the pair and takes the side peak as the frame start, **64 samples too early** (and computes the fine CFO from the wrong pair). If even that pair is missing it falls back to `d_frame_start = sync_length`. Either way the cut is wrong and nothing decodes.
* **A tag is not proof of alignment.** In the fallback case Sync Long still writes a `wifi_start` tag and outputs a "frame". Counting tags alone would show 100 % at every length; only the decoded count reveals the failure. The block gives no warning. In the fallback case the fine CFO is not reset either, so `d_freq_offset` keeps the value from an earlier frame.
* So in this flowgraph T2's peak sits about 218 samples after the trigger, and T1's about 64 earlier (about 154). Since the LTS starts 192 samples into the preamble (160 STS + 32 GI2), the trigger fires about 38 samples into the short training sequence.
* Week 3 estimated the second peak at about 234 samples in its simulation and found 81 % decoded at `sync_length` 160, by chance pairs of STS peaks. We got 0 % at 160. The difference is plausible because trigger timing depends on the threshold, `min_plateau` and noise, but we did not investigate it further.
* The default of 320 leaves about 100 samples of margin for later triggers (more noise, lower threshold). Longer windows cost latency, as Week 3 explains.

---

## 4. Experiment 3 – how exact must the alignment be?

**Goal:** shift the FFT window by τ samples on purpose and measure the effect.

A live slider `delay_offset` = τ was added so that the Delay feeding Sync Long's second input is `sync_length + τ`. As Week 3 (3.2) explains, every output sample then moves by τ. A **positive** τ makes each 64-sample window start τ samples *earlier*, inside the cyclic prefix; a **negative** τ makes it start late, so it takes in samples of the next symbol.

Week 3 tested τ = ±5, ±10, ±20 with pictures only, and its fine sweep (Figure 3) showed that **delays 328 and 336 failed** while their neighbours worked, which it could not explain. Those are τ = +8 and τ = +16. Here τ was swept in small steps and every point was counted.

| τ (delay_offset) | BPSK 1/2: decoded / triggers | 64QAM 3/4 | receiver SNR (mean) | constellation (BPSK) |
|---|---|---|---|---|
| −16 | gone (not counted) | – | – | collapsed to the centre |
| −8 | gone (not counted) | – | – | collapsed to the centre |
| −4 | 299 / 299 = **100 %** | 0 / 418 = **0 %** | 9.5 dB | blurred, slightly rotated |
| −2 | 186 / 319 = **58 %** | 0 / 296 = **0 %** | 4.6 dB | rotated |
| −1 | 298 / 298 = 100 % | 203 / 515 = **39 %** | 16.6 dB | almost clean |
| **0** | 302 / 302 = 100 % | 310 / 310 = 100 % | 26.7 dB | clean |
| +1 | 319 / 319 = 100 % | not measured* | 21.4 dB | clean, slightly rotated |
| +2 | 313 / 313 = 100 % | 179 / 305 = **59 %** | 22.1 dB | clean |
| +4 | 330 / 330 = 100 % | not measured* | 26.2 dB | clean |
| **+8** | 0 / 455 = **0 %** | 0 / 316 = **0 %** | no frame decoded | rotated randomly per frame, scaled ×7 |
| +12 | 323 / 323 = 100 % | 286 / 333 = **86 %** | 24.1 dB | clean |
| **+16** | 0 / 316 = **0 %** | 0 / 322 = **0 %** | no frame decoded | rotated, scaled ×3 |
| +20 | 183 / 305 = **60 %** | 0 / 351 = **0 %** | 23.8 dB | blurred |
| +24 | gone (not counted) | – | – | cloud |

All runs at noise 0.05 (26 dB), LS equalizer. The SNR column is the receiver's own estimate for the BPSK runs, averaged over decoded frames; with perfect alignment it reads 26.7 dB. "–" = not measured.

\* The first 64QAM runs labelled +1 and +4 turned out to be identical, frame by frame, to the run at τ = 0 (see [How the results were obtained](#how-the-results-were-obtained)): the offset had not been applied, so they were discarded.

![Figure 4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig04_delay_offset.png)

*Figure 4: decoded fraction vs τ (bars: BPSK, diamonds: 64QAM) against the predicted pilot-sum size (grey dots, explained below). The red ✕ mark the offsets where that sum is exactly zero.*

![Figure 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig05_constellations_bpsk.png)

*Figure 5: constellation after the equalizer for each τ (screenshots, BPSK). Note the axis scales: at +8 the points sit at about ±7, and at +16 at about ±3.*

<details>
<summary><b>Proof: console counts for Experiment 3</b> (click to expand)</summary>

The +4 screenshot is the first of three +4 runs (356/356; the table uses the third, 330/330; all 100 %). The 64QAM runs were counted from their logs (`E3Q_*.log`; every decoded frame reports `encoding: 7`).

![console counts for Experiment 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/proof_exp3_counts.png)

</details>

<details>
<summary><b>Full-size GUI screenshots used in Figure 5 and 7</b> (click to expand)</summary>

[τ = −16](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_m16.png) · [τ = −8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_m8.png) · [τ = −4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_m4.png) · [τ = −2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_m2.png) · [τ = −1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_m1.png) · [τ = 0](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_0.png) · [τ = +4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p4.png) · [τ = +8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p8.png) · [τ = +8, second frame](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p8_hold.png) · [τ = +12](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p12.png) · [τ = +16](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p16.png) · [τ = +20](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p20.png) · [τ = +24](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p24.png)

64QAM: [τ = 0](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_64qam_delay_0.png) · [τ = −20](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_64qam_delay_m20.png)

![+8, full window](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/raw/gui_bpsk_delay_p8.png)

*τ = +8: the frame is aligned (two sharp c_long peaks) but the constellation sits at ±7 and is rotated.*

</details>

### 4.1 The expected part: the cyclic prefix makes the tolerance asymmetric

* **τ > 0 (window early, inside the CP):** the CP is a copy of the end of the symbol, so the window still holds one complete symbol, only circularly shifted. In the frequency domain that is just a phase ramp across the subcarriers. The two LTS symbols are shifted the same way, so the channel estimate contains the same ramp and removes it. This is why +1 to +12 decode 100 %.
* **τ < 0 (window late):** there is no guard at the end of a symbol, so the window takes |τ| samples of the next symbol (inter-symbol interference, ISI). The receiver's SNR estimate shows it directly: from 26.7 dB down to 16.6 dB at −1 and 9.5 dB at −4, with the channel itself unchanged.
* **τ > 16:** past the CP the window takes samples of the *previous* symbol, so ISI appears on that side too (+20 = 60 %, +24 gone).
* **64QAM is far less tolerant:** one sample of ISI (τ = −1) already costs 61 % of the frames, and at −2, −4 and +20, where BPSK still decodes 58–100 %, 64QAM decodes **nothing**. Its points are only about 0.3 apart, so the same blur pushes them into their neighbours ([Figure 7](#fig7)). At the two holes (+8, +16) it fails like BPSK. Even inside the CP it loses frames at +2 (59 %) and +12 (86 %), where BPSK is 100 %: these are offsets with a small pilot sum (0.72 and 1.08 of 4, see 4.2), so a slightly less accurate phase estimate may already be enough to break 64QAM. Both are single runs; we did not test this further.

<a name="fig7"></a>
![Figure 7](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig07_constellations_64qam.png)

*Figure 7: 64QAM 3/4 at τ = 0 (every point on the 8×8 grid; 48 points per screen cannot fill all 64 positions) and at τ = −20 (a round cloud with no grid; note the ±4 axis).*

### 4.2 The unexpected part: two holes inside the CP

The CP argument predicts that everything from 0 to +16 works. It does not: **+8 and +16 decode 0 %** while +4 and +12 decode 100 %. Repeating +4 three times (356/356, 326/326, 330/330) and +8 with each equalizer confirmed that the holes are real, not glitches. The constellation at +8 rotates to a different angle on every frame.

**Our explanation: the pilots cancel.** The frame equalizer (`lib/frame_equalizer_impl.cc`) estimates a common phase β for each symbol from the four pilot subcarriers k = −21, −7, +7, +21 (FFT bins 11, 25, 39, 53). For the two LTS symbols this happens *before* any channel estimate exists, so it works on the raw FFT output, where the timing shift is still present. A shift of τ samples rotates subcarrier k by 2π·k·τ/64. For the LTS pilots the four terms add up to

$$\left|\sum\right| = 4\,\left|\cos(14\theta)\,\cos(7\theta)\right|, \qquad \theta = \frac{\pi\tau}{32}$$

For integer τ this is exactly **zero at τ = 8, 16 and 24** and non-zero everywhere else:

![Figure 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig06_pilot_phasors.png)

*Figure 6: the four pilot phasors and their sum (red) for τ = 0, 4, 8, 12 and 16. At τ = 8 they close into a square; at τ = 16 they cancel in pairs.*

When the sum is zero, β is just the angle of the noise. It is different on T1 and on T2, so the two LTS copies are de-rotated by different random angles before they are averaged into the channel estimate. The average partly cancels, so the channel estimate is **too small and randomly rotated**. That matches what we saw: the whole frame rotated by a new angle each time and scaled up ×3 to ×7, and nothing decoded.

This one mechanism also explains the "irregular" values:

| τ | pilot-sum size (of 4) | ISI? | result |
|---|---|---|---|
| +1, +2 | 0.6, 0.7 (small) | no | 100 %: a small sum still has the right angle when there is no ISI |
| +12 | 1.1 | no | 100 % |
| +8, +16 | **0** | no | **0 %**: no angle at all |
| −1 | 0.6 | 1 sample | 100 % |
| −2 | 0.7 (small) | 2 samples | **58 %**: ISI disturbs a small sum, so the angle is often wrong |
| −4 | 2.6 (large) | 4 samples | **100 %**: ISI is larger, but so is the sum |
| +20 | 1.1 (small) | 4 samples | **60 %** |

That is why −2 is *worse* than −4 even though it has less ISI. Week 3's simulation shows the same pattern: 14/30 at delay 318 (τ = −2), 21/30 at 317 (−3), 30/30 at 316 (−4), 10/30 at 340 (+20), and the failures at 328 and 336.

Two further observations support the explanation. With the **COMB** equalizer, which interpolates the channel between the pilots (14 subcarriers apart), the tolerance shrinks to about 2 samples: degraded at +2, worse at +3, failed at +4. The phase ramp between neighbouring pilots, 2π·14·τ/64, reaches π at τ ≈ 2.3. The ±8 hole appeared with every equalizer (LS, LMS, STA, COMB), as expected if the cause is the pilot-based phase step common to all of them.

**Caveat:** this explanation agrees with every measurement here, but we did not confirm it by instrumenting `frame_equalizer_impl.cc`. Possible fixes (also untested) are to start the window 2–4 samples into the CP on purpose, to skip the pilot phase step on the LTS symbols, or to remove the timing ramp before summing the pilots.

**Conclusion:** the alignment must be exact. A few samples early is the only safe direction, and even inside the CP some shifts fail. The block itself gives no indication when this happens.

---

## 5. Experiment 4 – coarse vs fine frequency estimate

The full frequency-offset sweep is in Week 3 (Section 2, Figures 1–2) and is not repeated. Here one frame at CFO = 0 shows what each stage contributes, using the two tags:

| CFO set | Coarse (Sync Short tag) | Total after the fine stage (Sync Long tag) | Decoded |
|---|---|---|---|
| 0 kHz | 0.00149614 rad/sample = **4.76 kHz** | −0.0001982 rad/sample = **−0.63 kHz** | 505 / 505 = 100 % |

(f = ω · 20·10⁶ / 2π.) The true offset is 0. The coarse estimate (lag 16) is 4.76 kHz off. After the fine estimate (lag 64, a 4× longer baseline) the error is 0.63 kHz, about 7.5× smaller. The statistics over all frames are in Experiment 5 ([Figure 9](#fig9)).

---

## 6. Experiment 5 – is alignment ever the bottleneck?

**Goal:** raise the noise until something fails, and see *what* fails first: detection, alignment or decoding.

| noise | receiver SNR (mean) | triggers | aligned (tag) | decoded | decoded % | CFO error (RMS) |
|---|---|---|---|---|---|---|
| 0.05 | 26.6 dB | 467 | 467 | 467 | 100 % | 302 Hz |
| 0.10 | 20.7 dB | 360 | 360 | 360 | 100 % | 612 Hz |
| 0.20 | 14.7 dB | 320 | 320 | 320 | 100 % | 1228 Hz |
| 0.30 | 11.2 dB | 308 | 308 | 308 | 100 % | 1843 Hz |
| 0.40 | 8.9 dB | 311 | 311 | 311 | 100 % | 2454 Hz |
| 0.50 | 7.0 dB | 302 | 302 | 302 | 100 % | 3078 Hz |
| 0.60 | 5.6 dB | 339 | 339 | 338 | 99.7 % | 3563 Hz |

The CFO error is the RMS of the "frequency offset" field over all decoded frames (true CFO = 0). The matched-filter peak heights for 0.05 / 0.3 / 0.6 are in Experiment 1.

![Figure 8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig08_snr.png)

*Figure 8: aligned and decoded frames vs SNR.*

<a name="fig9"></a>
![Figure 9](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig09_cfo_error.png)

*Figure 9: CFO estimation error vs SNR. This page (GRC loopback) and Week 3 (scripted simulation) agree within a few percent.*

<details>
<summary><b>Proof: console counts for Experiment 5</b> (click to expand)</summary>

Counts per noise level (triggers, aligned, SIGNAL read, decoded). The SNR and frequency offset in the table come from the PDU lines of the same logs; an example is shown below.

![console counts for Experiment 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/proof_exp5_counts.png)

</details>

<details>
<summary><b>Proof: SNR and frequency offset per frame</b> (click to expand)</summary>

![SNR example](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/proof_exp5_snr_example.png)

</details>

**Observations**
* **Aligned = triggers in every row**, down to 5.6 dB: Sync Long never failed to align a frame that Sync Short detected. The first failure is in **decoding** (1 frame at 5.6 dB, SIGNAL field not read). This is what the 18 dB processing gain of the matched filter predicts ([Experiment 1](#2-experiment-1--the-matched-filter-peaks-in-noise)).
* BPSK 1/2 still decodes 99.7 % at about 5.6 dB, because it is the most robust mode of 802.11a.
* The **CFO error grows in proportion to the noise voltage** (about 300 Hz per 0.05) and matches Week 3's curve: 612 Hz at 20.7 dB here vs 632 Hz at 20 dB there, 1843 Hz at 11.2 dB vs 1987 Hz at 10 dB. Even at 5.6 dB the error (3.6 kHz) is far below the ±156 kHz range of the fine stage. The leftover phase drift is what the pilot tracking in the equalizer removes (Week 5).
* The receiver's SNR estimate reads about 1 dB higher than 20·log10(1/noise) at every level, a small, constant bias of the estimator.
* The noise slider only goes up to 0.6, so the point where detection itself fails (about 0 dB according to Week 2) was not reached.

---

## 7. Experiment 6 – Stream to Vector

**Goal:** check what Stream to Vector does to the stream and to the `wifi_start` tag.

`blocks_stream_to_vector(64)` takes 64 consecutive complex samples from Sync Long and outputs them as one vector of 64. That vector is one FFT input, so the item rate drops by 64. A third Tag Debug was added after it (`s2v`, vlen 64) and its tag offsets were compared with those of the Tag Debug after Sync Long (`long`):

| frame | offset after Sync Long (samples) | offset after Stream to Vector (vectors) | samples ÷ 64 | tag value (both) |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | −0.0001982 |
| 2 | 4480 | 70 | **70** | 0.000128767 |
| 3 | 8960 | 140 | **140** | −3.4362e-05 |
| 4 | 13440 | 210 | **210** | −3.33446e-05 |

In the same run, 285 / 285 / 285 frames were tagged after Sync Short, Sync Long and Stream to Vector, and all 285 were decoded.

**Observations**
* **Stream to Vector only regroups.** The vector offset is exactly the sample offset ÷ 64, and the tag keeps its value, so it is the same tag carried along. No samples are changed, added or removed.
* **Every frame starts on a multiple of 64** (4480, 8960, 13440). This is the RESET state of Sync Long: before it searches for the next frame it pads the output with zeros up to a multiple of 64. Without that padding, a frame could begin in the middle of a vector, and *every* FFT of that frame would mix two symbols, the same failure as a wrong `delay_offset` in Experiment 3.
* Frames are 4480 samples = 70 vectors apart, and this can be checked by hand. Each transmitted packet is 6021 samples long (frame + 500 + 4000 zeros; `packet_len` in the GUI). Sync Long spends the first 320 of them searching (no output), outputs 128 LTS samples from T1 (about 154 after the trigger), then 64 of every 80 samples until the next trigger: 128 + 0.8·(6021 − 320 − 154 − 128) ≈ 4463, padded to the next multiple of 64 = **4480**.
* The FFT block that follows (`fft_vxx`, size 64, with shift) therefore receives T1, T2, SIGNAL, DATA… as one vector each, which is what the frame equalizer expects.
* (In the log the `s2v` line is sometimes printed before the `long` line. The Tag Debug blocks run in separate threads, so the print order means nothing; the offsets do.)

<details>
<summary><b>Proof: Tag Debug output for Experiment 6</b> (click to expand)</summary>

![Tag Debug output for Experiment 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/proof_exp6_tags.png)

</details>

---

## 8. The weekly flowgraph

![Figure 10](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Semana_04/images/week4/fig10_gui.png)

*Figure 10: `demo_s4_sync_long.grc` running (BPSK 1/2, noise 0.05). Top: received signal and Sync Short's c[n]. Bottom left: the new c_long probe. Bottom right: the constellation after the equalizer.*

Added to the master flowgraph for this week:

| Addition | Blocks | Purpose |
|---|---|---|
| **c_long probe** | `fir_filter_xxx` (ccc, taps `ltf_taps`) → `complex_to_mag`; `complex_to_mag_squared` → moving average 64 → sqrt; divide → time sink (trigger 0.8) | the normalised LTS matched-filter output (Exp 1) |
| `ltf_taps` | `np.conj(np.fft.ifft(np.fft.ifftshift(ltf_freq))[::-1])`, normalised | conjugated, time-reversed LTS = matched filter |
| **delay_offset** | QT GUI Range (−32…32); Sync Long's delay = `int(sync_length) + int(delay_offset)` | shift the FFT window live (Exp 3) |
| **Tag Debugs** | `short`, `long` (after Sync Short / Sync Long), `s2v` (after Stream to Vector, vlen 64); filter `wifi_start` | count frames and compare offsets (Exp 2–6) |
| logs | Decode MAC and Parse MAC `log = True` | decoded count, SNR and CFO per frame |
| channel | Channel Model `noise_voltage = noise`, `freq_offset = 2π·cfo_hz/samp_rate` | noise and CFO (Exp 4, 5) |

---

## 9. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Missing Block key: filter_fir_filter_xxx` when opening the .grc | the FIR block's id in GNU Radio 3.10 is `fir_filter_xxx` | use the id `fir_filter_xxx` |
| Edits to the .py disappear | pressing F5 / saving in GRC regenerates the .py from the canvas | finish all .py edits first; F5 only when the canvas changes |
| The slider box shows the old value (e.g. noise 0.0500) | the slider's display comes from its own default in the .py, not from the edited variable | trust `findstr` on the .py and the SNR in the log, not the box |
| Two runs with the same settings / a run under the wrong name | log name typed before the value was changed | before every run: `findstr /c:"self.delay_offset = delay_offset" demo_s4_sync_long.py`; after: check the SNR or `encoding:` in the log |
| "64QAM" run shows two clusters | `encoding` was reset to 0 by regenerating | check `encoding: 7` count = decoded count |
| Aligned count doubled | the `s2v` Tag Debug also prints `Source: sync_long` | count `Tag Debug: long` instead of `Source: sync_long` |
| Not sure a run used the intended setting | the GUI boxes show slider defaults | compare the per-frame SNR with another log: identical values = identical settings (fixed noise seed) |
| Right-click on a plot does nothing | QT sinks use the middle mouse button for their menu | middle-click, or enable the sink's Control Panel |
| 100 % tags but 0 decoded | `sync_length` too short (fallback) or a hole in `delay_offset` | always count decoded frames, not only tags |

Counting all four numbers in one go (Windows cmd):

```bat
for %p in ("Tag Debug: short" "Tag Debug: long" "decode_mac :info" "VERBOSE PDU DEBUG PRINT") do @(findstr /c:"%~p" runs\<name>.log | find /c /v "")
```

---

## 10. Critical analysis

**What worked well**
* Counting frames from the logs, instead of judging plots, revealed two things the pictures hid: tags without decoding (Exp 2) and 0 % at +8 / +16 although +8 sometimes *looks* decodable (Exp 3).
* The pilot-sum formula predicted the +16 hole *before* it was measured, and it also explains the 328 / 336 failures and the −2 vs −4 order in Week 3's simulation.
* Two independent setups (Week 3 script, Week 4 GRC loopback) give the same CFO-error curve within a few percent.

**Limits**
* The channel is simulated: flat, white noise, CFO only. With **multipath**, part of the CP is used up by the channel's delay spread, so the "safe" early side of Exp 3 would shrink. With a **sampling offset**, the alignment drifts during long frames. Neither was tested.
* One payload size (10 bytes, 14 data symbols). Longer frames depend more on pilot tracking (Week 5).
* About 300–470 frames per point, one run each, so differences below about 1 % are noise. Exp 1 peak values are read with the cursor (about ±0.01).
* The SNR estimate shows a wide spread at τ = +1 and +2 (minimum 8–11 dB, mean above 21 dB) that we cannot explain.
* The explanation in 4.2 is consistent with all measurements but was not confirmed in the C++ code. Nor was the difference with Week 3 at `sync_length` 160.
* 64QAM was counted at nine offsets, each once; +1 and +4 still need a valid run. The noise sweep stopped at 0.6 (the slider limit), before detection fails.

---

## 11. Answers to the Week 4 questions

| Question | Short answer | Evidence |
|---|---|---|
| How is symbol alignment done? | Correlate with the known 64-sample LTS (matched filter), keep the 4 largest peaks, take the pair 64 apart; the earlier one is T1. Output from T1, keep 128 samples, then drop 16 / keep 64 per symbol. | Sec. 1; Fig. 1; Exp 2 |
| Why a matched filter here, not in detection? | It gives a sample-exact, noise-robust peak (≈18 dB gain) but costs 64 multiplications per sample. Detection runs on the full 20 MS/s stream and only needs "is there a frame" (Week 3, 1.2). Alignment only runs on the few hundred samples after each trigger. | Exp 1, Exp 5 (alignment never failed down to 5.6 dB) |
| Code for equation 6 | `d_fir.filterN()` (matched filter) and `search_frame_start()` in `lib/sync_long.cc` | Sec. 1 |
| Why + 64 in equation 7? | The peak marks the *start* of a 64-sample LTS copy, so the last peak + 64 is the end of T2 = start of SIGNAL. The code uses first peak + 128, the same sample. | Sec. 1; Exp 2 (window must contain T2) |
| What does Stream to Vector do? | Packs 64 samples into one vector (one FFT input); rate ÷ 64, tags carried with offset ÷ 64. Works because Sync Long pads each frame to a multiple of 64. | Exp 6 |

---

## Files

| File | Content |
|---|---|
| `Semana_04/demo_s4_sync_long.grc` | weekly flowgraph (master + Week 4 probes) |
| `Semana_04/week4_plots.py` | draws Figures 2, 3, 4, 6, 8, 9 from the measured numbers (edit the DATA section and run) |
| `Semana_04/runs/*.log` | console logs of every run (E2_sl*, E3_*, E3Q_*, E5_n*, E6_s2v) |
| `Semana_04/images/week4/` | all figures on this page; `proof_*.png` = console screenshots; `raw/` = full-size GUI screenshots |
