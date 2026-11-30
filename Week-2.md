## Week 2: OFDM Sync Short (Frame Decision & Valve)

This week we added the OFDM Sync Short block from the paper *"An IEEE 802.11a/g/p OFDM Receiver for GNU Radio"* to the detection chain. While Week 1 computed the continuous correlation metric c[n], Week 2 uses it to decide when a frame starts, estimate the coarse frequency offset, and act as a valve that forwards only valid frame samples to the rest of the receiver.

### Objectives
* Understand how the OFDM Sync Short block works internally (state machine and ports).
* Understand the meaning of its parameters (threshold and min_plateau) and how they affect frame detection.
* Identify the structural limitations of this detection method and demonstrate cases where it fails.

---

### Background & Block Operation

| Feature / Port | Value / Role | Explanation |
| :--- | :--- | :--- |
| **Port 0 (in)** | Complex signal s[n] | Incoming baseband samples from the channel |
| **Port 1 (abs)** | Complex autocorrelation a[n] | Used to estimate the coarse Carrier Frequency Offset (CFO): ω = arg(a[n]) / 16 |
| **Port 2 (in_cor)** | Normalised correlation c[n] | Decision metric compared against the threshold |
| **SEARCH State** | Waits for trigger | Counts consecutive samples where c[n] > threshold. Triggers when count reaches min_plateau + 1 |
| **COPY State** | Valve open (540 symbols) | Inserts the wifi_start tag (carrying coarse CFO), corrects frequency offset, and copies up to 43,200 samples (2.16 ms) |
| **MIN_GAP** | 480 samples (24 µs) | Minimum samples copied before the block allows a re-trigger for a second overlapping frame |

---

### Work Done: Triggering & Tag Inspection

The flowgraph connects the autocorrelation detector from Week 1 (using Decimating FIR Filter blocks as in Figure 1 of the paper) into the OFDM Sync Short block, followed by a Tag Debug block to inspect the generated wifi_start tags in the console:

* **Trigger Condition:** When c[n] stays above threshold for min_plateau + 1 consecutive samples, the valve opens and attaches a wifi_start tag to the exact start sample.
* **Coarse CFO Estimation:** The value printed with the wifi_start tag is the estimated frequency offset in rad/sample (multiplying by fs / 2π converts it to Hz, with a maximum range of ±625 kHz).
* **Normalization Ceiling:** Because a[n] is averaged over Nwin = 48 samples while p[n] is averaged over Nwin + 16 = 64 samples, the maximum theoretical plateau of c[n] is 48 / 64 = 0.75.

---

### Experimental Observations

| Parameter / Test Case | Observed Effect | Theoretical Explanation |
| :--- | :--- | :--- |
| **Baseline (threshold = 0.56, min_plateau = 2)** | One wifi_start tag is printed in the console per transmitted frame (~10 tags/s); tag value is near 0 rad/sample (noise residual). | The flat plateau (≈ 0.75) easily crosses 0.56 for more than 3 consecutive samples. |
| **Threshold between 0.45 and 0.75** | Almost identical number of detected frames (binary behavior). | Because the STS plateau is flat, any threshold below the 0.75 ceiling triggers reliably at good SNR. |
| **Threshold >= 0.78 (e.g., 0.80)** | **Total detection failure:** 0 tags generated even though the plateau is visible in c[n]. | Exceeds the theoretical maximum c_max = Nwin / (Nwin + 16) = 0.75. |
| **Low Threshold (e.g., 0.30) with noise** | **False alarms:** console floods with multiple wifi_start tags per frame and random triggers on noise. | Noise spikes cross the low threshold, wasting downstream processing on invalid data. |
| **Varying min_plateau (1 to 6)** | No noticeable change at high SNR; higher values reduce false triggers in noisy channels. | The plateau is ~97 samples wide, so requiring 2 to 7 samples makes little difference unless c[n] is noisy. |
| **Low Ganho RX (e.g., 0.01) + high noise** | c[n] drops below threshold and tags stop appearing in the console. | Normalisation removes amplitude dependence, but low SNR still destroys phase coherence. |
| **Zero Silêncio (pad_tail = 0)** | Consecutive frames still trigger separate tags as long as spacing > 480 samples. | Modern gr-ieee802-11 allows re-triggering after MIN_GAP (480 samples), unlike the fixed-window version in the paper. |

---

### Choosing the threshold instead of trial and error

1. Measure c[n] for about 1 s **without frames** and take its 99.9th percentile, c₉₉.₉.
2. Measure the plateau level with frames, c_plat.
3. Choose θ in the interval [c₉₉.₉ + 3σ_c, 0.9·c_plat].

In our chain this gives θ ≈ 0.45 to 0.65. The default of the gr-ieee802-11 examples is **0.56**. The paper and its Figure 1 use 0.8, which only works when both windows are equal.

### The weekly flowgraph (`demo_s2_sync_short.grc`)

The flowgraph is self-contained: it generates 802.11a frames with the gr-ieee802-11 transmitter, passes them through a simulated channel and runs the Week 1 detector followed by Sync Short. No hardware is needed.

```
msg_strobe → mac_tx → mapper → SIGNAL hdr + payload → carrier allocator → IFFT → CP → pad
   → gain → channel (AWGN) ─┬─ delay 16 → conj ─┐
                            ├──────────────── × ─→ ma_c (N_win) ─┬─ |·| ─┐
                            ├─ |·|² → ma_p (N_win+16) ───────────┼───── ÷ → c[n] ─┐
                            └────────────────────────────────────┴─────────────── Sync Short → Tag Debug
```

| Block | Role | What to look at |
| :--- | :--- | :--- |
| `msg_strobe` → `mac_tx` → `mapper` → ... → `cp` → `pad` | 802.11a transmitter: one frame of `payload_len` bytes every `interval` ms, with `pad_tail` zero samples after it | — |
| `gain_block`, `channel` | RX gain applied **before** the noise (emulates the LNA), then AWGN | Effect of SNR |
| `d16`, `conj`, `mult`, `ma_c` | a[n] = Σ s[n]·s*[n−16] over N_win | — |
| `mag2`, `ma_p` | p[n] = Σ \|s[n]\|² over N_win + 16 | `sink_p` |
| `mag_c`, `div` | c[n] = \|a[n]\| / p[n] | `sink_c`: plateau vs noise |
| `sync_short` | The valve (SEARCH/COPY) | Number of tags per second |
| `tag_dbg_short` | Prints every `wifi_start` tag | **Tag value = coarse CFO in rad/sample** (× fs/2π gives Hz) |
| Sliders | `threshold`, `min_plateau`, `nwin`, `noise`, `gain`, `payload_len`, `interval`, `pad_tail`, `encoding` | Real-time sweep. `nwin` also changes live: GRC calls `set_taps()` on both FIR filters when the slider moves |

The Tag Debug console shows lines like this (GNU Radio 3.10 format):

```
Offset: 0  Source: sync_short  Key: wifi_start  Value: 0.00149614
```

<img width="527" height="117" alt="Tag Debug output" src="https://github.com/user-attachments/assets/a8b73c19-502b-4ffd-bcbd-6d6a671d8200" />

Without injected CFO the value is around 10⁻³ rad/sample (≈ 5 kHz, a noise residual). With `cfo_hz = 100 kHz` in the master flowgraph it rises to ≈ 0.0314 rad/sample, and 0.0314 × 20·10⁶ / 2π ≈ 100 kHz.

**Differences from the reference receiver (`wifi_phy_hier.grc`)**

| Item | This flowgraph | Reference receiver | Effect |
| :--- | :--- | :--- | :--- |
| Moving sums | Decimating FIR Filter (decimation 1, taps `[1]*N_win` and `[1]*(N_win+16)`), as in Figure 1 of the paper. Used in all weeks and in the master | The gr-ieee802-11 example uses Moving Average (`length = window_size`, `window_size + 16`, scale 1) | Same output: a FIR with all taps equal to 1 is a moving sum |
| Input 0 of Sync Short | Channel output (not delayed) | Output of Delay 16 | The copied window starts 16 samples earlier. Sync Long's search window absorbs it, but it is not the paper's wiring |

---

### Results

The block was studied in three environments. Each configuration was run once, so differences of one or two frames are not significant.

#### Weekly flowgraph / full simulated chain

Conditions: TX + RX simulated (decoding counted with the master flowgraph, since `demo_s2` ends at Tag Debug), 20 Msps, BPSK 1/2, 10-byte payload, 1 frame every 100 ms, 4 s (≈ 40 frames), noise 0.01, N_win = 48, sync_length = delay = 320.

| θ | Frames decoded | Interpretation |
| :--- | :--- | :--- |
| 0.40 | 37 | Detects everything; more exposed to false alarms |
| 0.56 | 36 | Practical optimum (default) |
| 0.70 | 36 | Still robust |
| 0.75 | 36 | Theoretical ceiling 48/64 |
| 0.78 | 0 | Above the ceiling: **total failure** |
| 0.80 | 0 | Total failure |

Between 0.56 and 0.75 there is **no degradation**: the plateau is flat, so the failure is all-or-nothing, not gradual. With noise 0.01 and θ = 0.56, min_plateau from 1 to 6 always decodes the same number of frames.

#### Loopback example of the module (`wifi_loopback.grc`)

Here the number of frames sent is known, so lost frames and false triggers can be counted. Each run lasted 60 s (BPSK 1/2, 10-byte payload, one frame every 300 ms). Triggers were counted from the block's debug output ("SHORT Frame"), decoded frames from "new mac frame", and frames sent from the last MAC sequence number + 1. A dash means no frame was decoded, so the number sent could not be read.

**Table 1 – SNR (threshold 0.56, min_plateau 2)**

| SNR (dB) | Frames sent | Triggers | Frames decoded |
| :--- | :--- | :--- | :--- |
| 15 | 189 | 190 | 189 |
| 10 | 193 | 194 | 193 |
| 5 | 192 | 194 | 192 |
| 0 | – | 1 | 0 |
| −5 | – | 0 | 0 |

**Table 2 – threshold (min_plateau 2)**

| Threshold | SNR (dB) | Frames sent | Triggers | Frames decoded |
| :--- | :--- | :--- | :--- | :--- |
| 0.3 | 15 | 195 | 197 | 189 |
| 0.56 | 15 | 194 | 195 | 194 |
| 0.6 | 15 | 186 | 187 | 186 |
| 0.7 | 15 | 193 | 194 | 193 |
| 0.74 | 15 | 194 | 107 | 106 |
| 0.76 | 15 | – | 0 | 0 |
| 0.8 | 15 | – | 0 | 0 |
| 0.95 | 15 | – | 0 | 0 |
| 0.3 | 5 | 194 | 201 | 183 |
| 0.56 | 5 | 194 | 195 | 193 |
| 0.8 | 5 | – | 0 | 0 |
| 0.95 | 5 | – | 0 | 0 |

**Table 3 – false triggers with almost no signal (SNR −15 dB, min_plateau 2, no frame decoded)**

| Threshold | 0.1 | 0.2 | 0.3 | 0.56 |
| :--- | :--- | :--- | :--- | :--- |
| Triggers in 60 s | 786 | 432 | 8 | 0 |

**Table 4 – min_plateau**

| min_plateau | False triggers (noise only, θ 0.2, −15 dB) | Frames sent (θ 0.56, 5 dB) | Triggers (θ 0.56, 5 dB) | Frames decoded (θ 0.56, 5 dB) |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 523 | 194 | 195 | 193 |
| 2 | 432 | 195 | 196 | 194 |
| 5 | 337 | 194 | 194 | 192 |
| 10 | 231 | 195 | 193 | 191 |
| 20 | 96 | 194 | 181 | 180 |
| 50 | 4 | 194 | 96 | 95 |

(The first column is a noise-only experiment and the other three are an experiment with real frames, so they should not be compared row by row.)

Observations:

* With θ = 0.56 all frames are detected and decoded down to 5 dB. At 0 dB the triggers disappear, so what fails is the **detection**, not the decoding. This is consistent with c ≈ 0.75·S/(S+N) falling below 0.56.
* Thresholds up to 0.7 behave like 0.56. At **0.74 only about half** of the frames are detected, and from **0.76 upwards nothing** is detected, because c[n] cannot exceed 0.75. Right at the ceiling the result depends on the noise; this is why the full simulated chain above (noise 0.01, almost no noise) still detected at 0.75.
* Lowering the threshold to 0.3 also hurts: at 5 dB, 201 triggers gave only 183 decoded frames out of 194. A possible explanation is that triggers on noise keep the block in COPY and make it miss the start of real frames (not verified).
* Raising min_plateau removes false triggers (523 → 4), but at 20 or more real frames are lost (about 14 at 20, half at 50).

#### Our own flowgraph with the PlutoSDR (real traffic)

`framedecoding.grc` (Week 1 detection blocks) with the PlutoSDR Source at 20 Msps, 2.437 GHz (channel 6), 20 MHz RF bandwidth, slow-attack gain, indoors, connected to Ubuntu in WSL2 via usbipd. The only network visible was eduroam on channel 6 (802.11n, 11 stations, 74 % channel utilisation reported by Windows). The receiver only decodes legacy OFDM (802.11a/g), so many 802.11n frames are probably detected but not decoded. In this flowgraph both sums use 48 samples, so c[n] can reach 1. Each run lasted 30 s, two runs per setting.

**Table 5 – threshold (min_plateau 2)**

| Threshold | Triggers (run 1 / run 2) | Frames decoded (run 1 / run 2) |
| :--- | :--- | :--- |
| 0.3 | 3214 / 3494 | 1 / 0 |
| 0.56 | 1414 / 1817 | 1 / 7 |
| 0.8 | 1323 / 1353 | 5 / 5 |
| 0.95 | 1082 / 1095 | 12 / 10 |

**Table 6 – min_plateau (threshold 0.3)**

| min_plateau | Triggers (run 1 / run 2) | Frames decoded (run 1 / run 2) |
| :--- | :--- | :--- |
| 0 | 3428 / 3661 | 0 / 0 |
| 2 | 3690 / 3631 | 0 / 0 |
| 5 | 3607 / 3606 | 0 / 0 |
| 10 | 3469 / 3248 | 3 / 0 |
| 20 | 2717 / 2434 | 15 / 14 |
| 50 | 1360 / 1947 | 57 / 26 |

Observations:

* Triggers fall as the threshold rises, with the largest drop between 0.3 and 0.56. Unlike the loopback, 0.8 and 0.95 still detect (> 1000 triggers), because c[n] can reach 1 here.
* Even at 0.95 there are ≈ 36 triggers per second and only 10 to 12 decoded frames. Most triggers are probably real preambles the receiver cannot decode (802.11n), but this was not verified.
* Decoded frames increase when there are fewer triggers (higher threshold or min_plateau), which fits the idea that spurious triggers make the block miss real frames.
* min_plateau 0 to 5 gives the same triggers within the run-to-run variation (≈ 10 %), and even 50 keeps most of them. Unlike pure noise, these triggers last much longer than a noise peak.
* Real traffic is not reproducible (at θ = 0.56 decoded frames went from 1 to 7 between runs), so only the trends are meaningful.

**Figure 1 – c[n] captured with the PlutoSDR**

<img width="1431" height="638" alt="week2_pluto_cn_frame" src="https://github.com/user-attachments/assets/e4d292c6-2f19-434d-b03c-43f61a0ca3af" />

<img width="1429" height="728" alt="week2_pluto_cn_noise" src="https://github.com/user-attachments/assets/e67a12fc-0163-4c24-b801-aa8907d75994" />

(a) c[n] at the output of *Divide* (20 Msps, channel 6, N_win = 48). Solid red line: threshold 0.8; dashed: time-sink trigger level 0.6. c[n] rises, stays at about 0.65–0.72 for ≈ 8 µs (the STS) and falls back to the noise level (0.1–0.3), like Figure 2 of the paper. This plateau stays below 0.8, so this frame would only trigger with θ = 0.56. (b) c[n] with no frame: between 0 and 0.35, well below both thresholds.

---

### Back-to-back frames: MIN_GAP = 480 samples = 24 µs

| Interval (802.11a, 20 Msps) | Samples | vs MIN_GAP |
| :--- | :--- | :--- |
| SIFS 16 µs | 320 | **< 480** |
| PIFS 25 µs | 500 | > 480 |
| DIFS 34 µs | 680 | > 480 |

The paper's version used a fixed copy window without re-trigger, and the authors wrote *"we miss most of the CTS frames as the receiver is still synced on the corresponding RTS"*. The current code mitigates this with the re-trigger after 480 samples. For RTS → CTS at 6 Mbit/s:

* RTS: 20-byte MPDU → ⌈(16 + 160 + 6)/24⌉ = 8 symbols → 16 + 4 + 8·4 = 52 µs
* CTS: 14-byte MPDU → 6 symbols → 44 µs
* The CTS starts 52 + 16 = 68 µs (1360 samples) after the RTS starts.

Since 1360 > 480, the current implementation **can** re-trigger on the CTS; the paper's version could not. It is more accurate to date the limitation than to repeat it.

### Payload size and the loopback `frequency` bug

**Payload size (loopback, BPSK 1/2, 15 dB, 30 s per run):**

| Payload (bytes) | 10 | 100 | 200 | 400 | 600 | 800 | 1000 | 1500 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Triggers | 86 | 95 | 96 | 96 | 95 | 94 | 84 | 96 |
| Frames decoded | 85 | 94 | 95 | 22 | 0 | 0 | 0 | 0 |

The block triggers about once per frame for every size, but decoding collapses between 200 and 400 bytes. A 400-byte frame is ≈ 140 symbols, far below 540, so this is **not** MAX_SAMPLES. The cause is `frequency = 5.9e6` in the loopback's WiFi PHY Hier block (it should be 5.89e9, see [Week 3](Week-3#41-a-bug-in-the-example-frequency--59e6)): the equalizer over-corrects the sampling offset by ≈ 1000×, and the phase error grows with every symbol. Confirmed in simulation (30 frames per size, 15 dB):

| Payload (bytes) | 100 | 200 | 300 | 400 | 800 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Decoded, frequency = 5.9e6 | 30 | 8 | 0 | 0 | 0 |
| Decoded, frequency = 5.89e9 | 30 | 30 | 30 | 30 | 30 |

---

### Critical analysis

* **Flat plateau → binary decision.** With high SNR any θ < 0.75 gives the same result. The value only matters near the ceiling or at low SNR.
* **The valve dominates the cost.** Every detection sends up to 43,200 samples downstream, even if the frame has 20 symbols. That is the price of not knowing the length before decoding SIGNAL.
* **The tag is the interface.** All fine synchronisation (Week 3) depends on the tag being in the right place; an error of a few samples at the trigger propagates to the symbol alignment.
* **False positives are not harmless.** Each false trigger feeds Sync Long (320+ samples) and can make the valve miss a real frame; with a low threshold, decoded frames actually go down (Tables 2 and 5).

---

### Limitations Observed
* **Fixed Maximum Window (540 symbols):** Frames longer than 43,200 samples (≈ 1,602 bytes at BPSK 1/2) are cut off before the end, causing FCS errors.
* **Close Back-to-Back Frames (MIN_GAP = 480):** Any frame arriving less than 24 µs (480 samples) after a previous trigger is ignored. In the original paper (without re-triggering), most CTS frames after an RTS were missed.
* **Sensitivity to DC Offset & Interference:** A constant DC offset yields c[n] ≈ 1 even in silence, causing continuous false triggers unless DC removal is applied beforehand.

---

### Files
* demo_s2_sync_short.grc / demo_s2_sync_short.py — GNU Radio Companion flowgraph and Python script extending Week 1 (with Decimating FIR Filters matching Figure 1 of the paper) with the OFDM Sync Short valve and Tag Debug output to inspect wifi_start tags and failure modes.

### Next Steps
* **Week 3:** Study the OFDM Sync Long block (Sections 2.3 and 2.4) for fine frequency offset correction and matched-filter symbol alignment.

