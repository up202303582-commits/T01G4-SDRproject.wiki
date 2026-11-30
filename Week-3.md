## Week 3: OFDM Sync Long (Frequency Offset Correction & Symbol Alignment)

After the Sync Short valve opens, the stream is still not usable: the samples are **rotated by a carrier frequency offset** and we do not know where each OFDM symbol starts. The OFDM Sync Long block (Sections 2.3 and 2.4 of the paper; **WiFi Sync Long** in gr-ieee802-11 `maint-3.10`) solves both with one operation: correlating the received window with the known *Long Training Sequence* (LTS).

### Objectives
* Understand the block OFDM Sync Long (Section 2.3) and its state machine.
* Explain the frequency offset correction algorithm: where it is implemented and which parameters could be varied.
* Explain why there is a delayed input and what happens when it is changed.
* Reproduce Figure 3 of the paper (the two LTS matched-filter peaks).

**Contents:** [How the results were obtained](#how-the-results-were-obtained) · [1. The block](#1-the-ofdm-sync-long-block) · [2. Frequency offset correction](#2-the-frequency-offset-correction-algorithm) · [3. The delayed input](#3-why-is-there-a-delayed-input-could-you-change-it) · [4. Experiments in GRC](#4-experiments-in-gnu-radio-companion-wifi_loopbackgrc) · [5. Our Pluto flowgraph](#5-review-of-our-pluto-flowgraph-framedecodinggrc) · [6. The weekly flowgraph](#6-the-weekly-flowgraph-demo_s3_sync_longgrc) · [7. Troubleshooting](#7-troubleshooting) · [Files](#files)

---

### How the results were obtained

Sections 1–3 use a scripted simulation, so they can be repeated without a Pluto. Section 4 repeats the experiments by hand in GNU Radio Companion, and one capture uses the Pluto. We used GNU Radio 3.10.9 and gr-ieee802-11 (`maint-3.10`) on Ubuntu 24.04. The receive chain is the same as in `wifi_phy_hier.grc`: Delay 16, conjugate and multiply, moving sums, divide, Sync Short, Sync Long, FFT, Frame Equalizer and Decode MAC. It was built in a Python script (`scripts/sim.py`) so that each parameter could be swept automatically; tables and figures come from `scripts/semana3.py`.

* Transmitter: reference TX of gr-ieee802-11 (`wifi_phy_hier`), BPSK 1/2, 100-byte payload, 100 frames per test point (30 in the fine delay sweep), separated by 4000 zero samples.
* Channel: carrier frequency offset (CFO), optionally a matching sampling frequency offset (SFO, see 2.3), and white Gaussian noise. Sample rate 20 MS/s.
* "Decoded" = frames leaving Decode MAC with a correct checksum. The CFO estimate is read from the `wifi_start` tag put by Sync Long.
* Defaults: threshold 0.56, min_plateau 2, N_win = 48, sync_length = delay = 320.

Each configuration was run once with the same random payloads and noise seed, so differences of one or two frames are not significant.

---

### 1. The OFDM Sync Long block

Sync Long comes after Sync Short and has two inputs:

| Input | Content |
| :--- | :--- |
| **in0** | Samples let through by Sync Short. The coarse frequency correction is already applied, and the first sample of each detection carries a `wifi_start` tag with that coarse estimate |
| **in1** | The same stream, **delayed by `sync_length` samples** (Delay block in the flowgraph) |

The block is a small state machine (`lib/sync_long.cc`):

| State | What it does |
| :--- | :--- |
| **SYNC** | For the first `sync_length` samples after a detection, it correlates in0 with the known 64-sample LTS. This is the matched filter of Section 2.4. Each correlation value is stored with its index |
| **search_frame_start()** | Sorts the correlation values and looks at the 4 largest. If two of them are 64 samples apart (63 or 65 also accepted), they are the two LTS repetitions. The earlier index is the frame start, and the phase difference between the peaks gives the **fine frequency offset** |
| **COPY** | From the frame start, reads the **delayed** input. Outputs the 128 LTS samples, then for every 80-sample OFDM symbol drops the 16-sample cyclic prefix and keeps 64 samples. Every output sample is multiplied by e^(j·n·Δω_fine). A `wifi_start` tag with the total offset is put on the first output sample (the Frame Equalizer uses it) |
| **RESET** | When the next `wifi_start` arrives, pads with zeros up to a multiple of 64 so that *Stream to Vector* stays aligned, and goes back to SYNC |

The output is a stream of 64-sample blocks (LTS, LTS, SIGNAL, DATA, …) without cyclic prefix and with the frequency offset removed, ready for the FFT. That is why it connects directly to `blocks_stream_to_vector(64)`.

#### 1.1 Symbol alignment (Section 2.4): the "+64"

With the peaks found, the first data symbol starts at

$$n_P = \max(N_P) + 64$$

The "+64" is not arbitrary: the matched-filter peak occurs when the 64-coefficient window lies completely over one LTS repetition, so the last peak is 64 samples before the end of the LTS, and the end of the LTS is the start of the SIGNAL symbol.

#### 1.2 Why a matched filter here and autocorrelation in detection

| | Detection (STS) | Alignment (LTS) |
| :--- | :--- | :--- |
| Operation | s[n]·s*[n−16]: 1 complex multiplication per sample | Σₖ s[n+k]·LT[k], k = 0..63: 64 multiplications per sample |
| Samples processed | **All** (continuous 20 Msps) | Only ≤ 540 symbols per detected frame |
| Precision | Enough to open the window | Sample-accurate |
| Needs the known sequence? | No | Yes (fixed LTS) |

The paper is explicit: a matched filter would be more robust for detection, but would cost 64× more CPU where the stream is continuous. It is only used where the stream is already reduced by the valve.

---

### 2. The frequency offset correction algorithm

#### 2.1 Why it is needed

The oscillators of transmitter and receiver are never at exactly the same frequency. A difference Δf rotates each sample by an extra 2π·Δf/fs, so s[n] becomes s[n]·e^(j2πΔf·n/fs). In OFDM this:

1. **destroys the orthogonality** between sub-carriers (inter-carrier interference): within one 3.2 µs symbol, 100 kHz accumulates 2π·10⁵·3.2·10⁻⁶ ≈ 2 rad;
2. **rotates the constellation** from symbol to symbol: even a 1 kHz residual rotates ≈ 1.4° per symbol, ≈ 29° after 20 symbols;
3. comes with a **sampling frequency offset** if the sample clock shares the crystal: a phase that grows linearly with the sub-carrier index and with time.

The standard allows ±20 ppm per device, which at 5.8 GHz is up to ±232 kHz between two devices. The Pluto's oscillator is specified at ±25 ppm, about ±61 kHz at 2.437 GHz.

#### 2.2 Where it is implemented

The paper only uses the short training sequence (Eq. 4 and 5). The current code corrects in **two stages**, and the equalizer also uses the result:

| Stage | Where | Estimate | Correction |
| :--- | :--- | :--- | :--- |
| **Coarse** (STS) | `lib/sync_short.cc` (WiFi Sync Short) | `d_freq_offset = arg(a[n]) / 16`, where a[n] is the moving sum over N_win of s[n]·s*[n−16] (input 1 of the block), taken at the sample where the plateau is detected. Eq. 4 | `out = in · exp(−j·Δω·n)` for every copied sample (Eq. 5) |
| **Fine** (LTS) | `lib/sync_long.cc`, `search_frame_start()` | `d_freq_offset = arg(first · conj(second)) / 64`, from the matched-filter outputs at the two LTS peaks (64 samples apart). It measures what is left after the coarse correction | `out = in_delayed · exp(j·n·Δω)` |
| **Sampling offset** | `lib/frame_equalizer_impl.cc` | Reads the total offset from the `wifi_start` tag and assumes the sample clock has the same relative error as the carrier: ε₀ = Δf / f_c | Phase ramp across the sub-carriers that grows with the symbol index |

Estimates are in rad/sample; Δf = Δω·fs/(2π). Using the argument of the **sum** of products instead of the mean of the arguments weights strong samples more, which makes it robust to noise (the reason given in the paper).

**Range.** The argument is only known in (−π, π]:

* coarse: \|Δf\| < fs/(2·16) = **625 kHz** at 20 MS/s;
* fine: residual \|Δf\| < fs/(2·64) ≈ **156 kHz**.

The fine stage is about 4× more precise (4× longer baseline) but has 4× less range, which is why the order is mandatory: **coarse first, then fine**. The coarse stage easily brings the error below 156 kHz.

Figure 2 shows the total estimate against the true offset. It is correct up to ±600 kHz and wraps just after 625 kHz: +650 kHz is estimated as about −600 kHz, the ambiguity predicted above.

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/66bd2439-7003-4218-aa76-06f8135e34ac" />


#### 2.3 Effect on decoding

Figure 1: frames decoded (of 100) as the CFO grows (SNR 20 dB).

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/de0cab30-f77d-4f82-b2f1-118cd29ff973" />


| CFO (kHz) | 0 | 100 | 200 | 300 | 400 | 500 | 600 | 620 | 650 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CFO only, SNR 20 dB | 100 | 100 | 100 | 100 | 99 | 0 | 0 | 0 | 0 |
| CFO only, SNR 10 dB | 100 | 100 | 100 | 100 | 68 | 0 | 0 | 0 | 0 |
| CFO + matching SFO, SNR 20 dB | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 91 | 0 |
| CFO + matching SFO, SNR 10 dB | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 76 | 0 |
| CFO only, SFO compensation off, SNR 20 dB | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 88 | 0 |

With only a frequency offset in the channel, decoding stopped between 400 and 500 kHz, well before 625 kHz. The estimate was still correct (Figure 2), so the problem was not in Sync Short or Sync Long but in the **Frame Equalizer**. It assumes carrier and sample clock come from the same oscillator, so it "corrects" a sampling offset of Δf/f_c. At 500 kHz and 2.437 GHz that is 205 ppm, about 0.8 samples over a 100-byte frame. Our channel had no such sampling offset, so the equalizer added an error instead of removing one. We confirmed it two ways:

* adding a matching sampling offset to the channel (resampling by 1 + Δf/f_c, as `wifi_loopback.grc` does with *epsilon*);
* setting the equalizer's `freq` parameter to a huge value, so that ε₀ ≈ 0.

In both cases all frames decoded up to 600 kHz and failed only at the theoretical 625 kHz. The 400–500 kHz failure is an artefact of a physically inconsistent channel; in a real radio, where both offsets come from the same crystal, the limit is about ±600 kHz.

**This matters for testing with one Pluto.** If the same Pluto transmits and receives, both chains share one oscillator, so CFO ≈ 0. Shifting the TX frequency by hand creates a CFO *without* sampling offset (the "CFO only" case), so we expect failures at about 400–500 kHz, not 625 kHz.

#### 2.4 Accuracy of the estimate

<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/810b2b6e-feee-473d-b67a-aaa0870e6791" />


| SNR (dB) | 5 | 10 | 15 | 20 | 30 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RMS error (Hz), N_win = 48 | 3547 | 1987 | 1121 | 632 | 200 |

The error falls by about √10 per 10 dB, as expected for an estimator averaged over noise. It is **the same for N_win = 32, 48 and 64**, because the final value is coarse + fine: the fine stage (two 64-sample LTS, independent of N_win) sets the accuracy, and the coarse stage only has to land within ±156 kHz. Even 632 Hz of residual gives ≈ 40° of phase drift over a 100-byte frame (3520 samples), which is why the pilot-based phase correction of the equalizer (Section 2.5, [Week 4](Week-4)) is still needed.

N_win does matter for **detection**: with N_win = 16, c[n] ≤ 16/32 = 0.5, below the 0.56 threshold, so no frame was detected at all. With N_win = 32 the maximum is 0.67, and at 5 dB only 53 of 100 frames were detected (see [Week 2](Week-2)).

#### 2.5 Which parameters could you vary?

| Parameter | Where | Effect on frequency offset correction |
| :--- | :--- | :--- |
| `window_size` (N_win) | Moving sums before Sync Short | Number of products averaged in Eq. 4; also changes the maximum of c[n] and therefore detection (2.4) |
| `threshold`, `min_plateau` | Sync Short | *When* the coarse estimate is taken; a later trigger moves the LTS later inside the Sync Long window (3.2) |
| Delay 16 | Before the conjugate | Must equal the STS period; any other value breaks both detection and Eq. 4 |
| `sync_length` and the delay of in1 | Sync Long and the Delay block | Size of the LTS search window; the two must be equal (Section 3) |
| `freq`, `bw` of the Frame Equalizer | Frame Equalizer | Convert the CFO into the assumed sampling offset ε₀ = Δf/f_c; a wrong `freq` gives a wrong SFO correction (2.3, 4.1) |
| Sample rate / bandwidth | Pluto source | The range is ±fs/32; must be 20 MS/s for 802.11a |
| Constants 16 and 64, the "top 4 peaks", the 63/65 tolerance | C++ code | Need recompiling the module |

---

### 3. Why is there a delayed input? Could you change it?

#### 3.1 Why it is there

Sync Long only knows where the frame starts after it has correlated the first `sync_length` samples and found the two LTS peaks. A GNU Radio block cannot go back in its input stream: those samples have already been consumed. So the same stream is fed a second time, delayed by exactly `sync_length`. When the block switches to COPY its counter restarts at 0, and `in_delayed[i]` is exactly the i-th sample after the detection. The block can therefore start outputting at `d_frame_start` (the start of the first LTS) as if it had gone back in time.

**Design rule:** delay = sync_length.

#### 3.2 Changing the value

**Only the delay** (sync_length = 320). If delay ≠ sync_length, every output symbol is shifted by Δ = delay − sync_length samples. Figure 3 (SNR 30 dB, 30 frames per point):

<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/63e8a7a7-a5d4-4aaf-a319-67032fd4b15f" />


* From 319 to 327 every frame was decoded; the default 320 is inside that range.
* A delay slightly **larger** than sync_length reads a few samples earlier, inside the 16-sample cyclic prefix. That only adds a linear phase across the sub-carriers, which the channel estimate from the (equally shifted) LTS absorbs, so most values up to about +15 still work.
* A delay **smaller** makes the FFT window run into the next symbol (inter-symbol interference), and most values fail.
* Outside about ±16 samples, nothing decodes.
* Between those limits the results are irregular (e.g. 328 and 336 fail while their neighbours work); we could not explain those individual values. The clear conclusion is that **the delay must equal sync_length**, and the block gives no warning when it does not.

**Both together** (sync_length = delay). Figure 4:

<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/f50cb898-5ae9-4c3a-a26a-74a20e61c802" /> 


| sync_length | 64 | 100 | 120 | 140 | 160 | 180 | 200 | 240 | 320 | 480 | 640 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Decoded (of 100) | 0 | 0 | 0 | 3 | 81 | 0 | 0 | 100 | 100 | 100 | 100 |

With the Sync Long log on, the first LTS peak was found about **170 samples after the detection**, so the second is at about 234. The window must contain both peaks, so sync_length must exceed ≈ 234 (plus how late the detection was). Below that, `search_frame_start()` finds no pair 64 apart and falls back to frame start = sync_length, which is wrong. The 81 frames at 160 are a coincidence: smaller peaks from the 16-periodic STS happened to be 64 apart.

A longer window is not free: it adds latency, and since samples are only copied after the window, two frames closer than sync_length can interfere. The 802.11a SIFS is 16 µs, exactly 320 samples at 20 MS/s.

---

### 4. Experiments in GNU Radio Companion (`wifi_loopback.grc`)

We repeated the two practical questions by hand in GRC with `wifi_loopback.grc` (BPSK 1/2, SNR 15 dB, 10-byte payload, LS estimation). This example uses **10 MHz bandwidth** (802.11p), so the coarse estimator's limit is fs/32 = **312.5 kHz**. The `epsilon` slider applies a carrier offset of ε·5.89 GHz and the matching sampling offset (resampler 1+ε); we widened its range from ±20 to ±100 ppm.

#### 4.1 A bug in the example: `frequency = 5.9e6`

In the original example the **WiFi PHY Hier** block has `frequency: 5.9e6` (5.9 MHz), while the channel uses 5.89 GHz. The equalizer uses this value for ε₀ = Δf/f_c, so the sampling-offset correction is about **1000× too large**. At 20 ppm (118 kHz) the constellation becomes a ring (the symbols rotate more and more along the frame); from 40 ppm nothing is left. The carrier offset itself was estimated correctly; the equalizer destroyed the frame. It is the same effect as the "CFO only" curve of Figure 1, much stronger. (It also explains the payload-size failure seen in [Week 2](Week-2#payload-size-and-the-loopback-frequency-bug).)

<img width="1440" height="540" alt="image" src="https://github.com/user-attachments/assets/88b34835-88e7-4245-8c7e-57223479bec0" />


#### 4.2 Frequency offset with the corrected example (`frequency = 5.89e9`)

<img width="1440" height="540" alt="image" src="https://github.com/user-attachments/assets/4859b3cb-5a6c-4c28-937b-f36a91640f11" />


| ε (ppm) | CFO (kHz) | Constellation |
| :--- | :--- | :--- |
| 0 | 0 | Two clean points at ±1 |
| 20 | 118 | Clean |
| 40 | 236 | Clean |
| 50 | 295 | Clean |
| 60 | 353 | Destroyed |
| 70 | 412 | Destroyed |

The receiver works up to 295 kHz and fails from 353 kHz, which brackets the theoretical 312.5 kHz.

Past the limit the points are not random: they form groups rotated by about ±90°. The coarse estimate wraps around (+353 kHz is read as 353 − 625 = −272 kHz), leaving a 625 kHz residual, which at 10 MHz is exactly **4 sub-carriers** (156.25 kHz each). Each sub-carrier lands on another one, and the cyclic prefix adds a phase step from symbol to symbol.

#### 4.3 Changing the delayed input of Sync Long

In `wifi_phy_hier.grc` we changed the Delay feeding Sync Long's second input from `sync_length` to `sync_length + Δ`, regenerated the hier block and ran the loopback with ε = 0.

<img width="1440" height="540" alt="image" src="https://github.com/user-attachments/assets/de2e4f30-f0f0-4503-980b-75f6450e4646" />


| Δ = delay − sync_length | Constellation | Explanation |
| :--- | :--- | :--- |
| +5 | Clean | FFT window moves 5 samples back, inside the 16-sample cyclic prefix |
| +10 | Clean | Still inside the cyclic prefix |
| +20 | Spread, still separable | 4 samples of the *previous* symbol enter the window (ISI ≈ 4/64, about 12 dB) |
| −5 | More spread than +20 | 5 samples of the *next* symbol enter the window |
| −20 | Destroyed | 20 samples of the next symbol |

The effect is **asymmetric**. A positive shift reads part of the cyclic prefix, which is a copy of the end of the symbol: only a linear phase, removed by the channel estimate. A negative shift has no such protection (there is no guard interval at the end of a symbol). This agrees with the simulation in 3.2.

#### 4.4 Real signal received with the Pluto

With the corrected flowgraph (`framedecoding_semana3.grc`), the Pluto at 2.437 GHz captured a real Wi-Fi frame from a nearby device. The c[n] plateau lasts about 8 µs (the STS) and reaches about 0.7, close to the 48/64 = 0.75 maximum: the same behaviour as Figure 2 of the paper.

<img width="526" height="502" alt="image" src="https://github.com/user-attachments/assets/bbbdf327-8939-43ea-8e3a-8ce4c8b76429" />

---

### 5. Review of our Pluto flowgraph (`framedecoding.grc`)

While preparing the Pluto test we found several issues in our Week 1 flowgraph and checked them in the same simulation (CFO 50 kHz, 100 frames):

| Configuration | SNR 20 dB | SNR 10 dB | SNR 5 dB |
| :--- | :--- | :--- | :--- |
| As sent: power window 48, threshold 0.8, sync_length 240 | 54 decoded (146 detections) | 100 | 81 |
| Power window 48, threshold 0.56, sync_length 240 | 22 (178 detections) | 94 (106) | 100 |
| **Corrected: power window 64 (= 48+16), threshold 0.56, sync_length 320** | **100** | **100** | **99** |

1. **Power summed over 48 samples instead of 48 + 16.** The autocorrelation uses s[n] and s[n−16], but the power only s[n]. At the end of every frame the delayed samples are still signal while the current ones are already noise, so c[n] jumps far above 1 and triggers a false detection. More SNR means bigger jumps, which is why the old version got *worse* at high SNR. The original `wifi_rx` uses `window_size + 16` for exactly this reason, which is also why c[n] cannot exceed 0.75 there.
2. **sync_length = 240** leaves only about 6 samples of margin after the second LTS peak (3.2). Any later detection (lower SNR, higher threshold, larger min_plateau) loses the frame. 320 is the default.
3. **samp_rate = 1 MS/s.** 802.11a needs 20 MS/s.
4. **URI `usb:1.2.5`** only exists on the PC where the file was made; `ip:192.168.2.1` works on any PC.

These are corrected in `framedecoding_semana3.grc`, which also adds plots of c[n] and of the spectrum, and a Message Debug block to print the decoded frames.

---

### 6. The weekly flowgraph (`demo_s3_sync_long.grc`)

Self-contained (no hardware): the Week 2 flowgraph plus Sync Long, the delayed branch, a probe of the matched filter (Figure 3), and FFT + equalizer to see whether the alignment is right.

| Block | Role | What to look at |
| :--- | :--- | :--- |
| Transmitter, `gain_block`, `channel` | As in Week 2 | — |
| Detection chain + `sync_short` | As in Week 2 (Decimating FIR Filters with taps `[1]*N_win` and `[1]*(N_win+16)`, as in Figure 1 of the paper) | `sink_c`, `tag_dbg_short` |
| `sl_delay` | Delayed copy of the Sync Short output (slider `delay`) | Must equal `sync_length` |
| `sync_long` | SYNC/COPY state machine (slider `sync_length`) | `tag_dbg_long`: one tag per aligned frame, value = total CFO in rad/sample |
| `ltf_mf` → `ltf_mag` → `sink_ltf` | FIR filter with the same 64 LTS coefficients as `sync_long.cc` (`LONG`), applied to the Sync Short output | **Figure 3**: two narrow peaks 64 samples (3.2 µs) apart; the STS does not correlate with the LTS |
| `s2v` → `fft_rx` → `v2s_pre` → `const_pre` | 64-point FFT of each aligned symbol | Constellation before the equalizer (64 bins, including nulls and pilots) |
| `eq` → `const_post` | Frame Equalizer (LS) | 48 data points after the equalizer: tight clusters when the alignment is right, a cloud when it is not |
| `spec` | Spectrum of the received signal | — |

Measured with this flowgraph (4 s ≈ 40 frames, BPSK 1/2, noise 0.01, θ = 0.56; decoding counted with the master):

| sync_length (delay = sync_length) | 200 | 216 | **224** | 240 | 320 | 480 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Frames decoded | 0 | 0 | **36** | 36 | 36 | 36 |

| delay (sync_length = 320) | 0 | 160 | 240 | 300 | **320** | 340 | 400 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Frames decoded | 0 | 0 | 0 | 0 | **35** | 20 | 0 |

The minimum sync_length here is 224, consistent with the ≈ 234-sample position of the second LTS peak measured in 3.2 (in this flowgraph Sync Short's input is not delayed by 16, so its copied window starts 16 samples later in the frame and the LTS peaks appear about 16 samples earlier in the Sync Long window). The pair (sync_length 320, delay 240), which appears in many lab flowgraphs, does **not** work.

### 7. Troubleshooting

| Symptom | Probable cause | Check | Fix |
| :--- | :--- | :--- | :--- |
| Tags exist, but the constellation is noise | delay ≠ sync_length | Compare the two values | Make them equal |
| No Sync Long tag | sync_length below ≈ 224 (20 MHz) | Reduce it further and see it get worse | Use 320 |
| No LTS peaks in `sink_ltf` | Very weak signal or huge CFO | Look at `sink_c` | Raise gain / reduce CFO |
| Constellation rotates along the frame | Large residual CFO, or wrong equalizer `freq` | Tag value in Hz; equalizer `freq` | See 4.1 and Week 4 (pilots) |
| Works at 10 MHz, fails at 20 MHz | Time constants are doubled | Recompute 160/320 | Scale sync_length with fs |

A wrong delay is a good debugging exercise: separate "does not detect" (Week 2: no tags) from "detects but does not align" (Week 3: tags exist, constellation is a cloud, nothing decodes).

---

### Files
* `Semana_03/demo_s3_sync_long.grc` — weekly flowgraph (sections 6–7).
* `Semana_03/README_Semana03.md` — notes in Portuguese.
* Simulation scripts (not yet in the repository): `scripts/sim.py` (receiver chain), `scripts/semana3.py` (all tables and figures), `scripts/artigo.py` (paper figures).
* `framedecoding_semana3.grc` — corrected Pluto flowgraph (section 5).

### Next Steps
* **[Week 4](Week-4):** FFT, phase correction with the pilots and constellations (Sections 2.5 and 2.6).
