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

### Limitations Observed
* **Fixed Maximum Window (540 symbols):** Frames longer than 43,200 samples (≈ 1,602 bytes at BPSK 1/2) are cut off before the end, causing FCS errors.
* **Close Back-to-Back Frames (MIN_GAP = 480):** Any frame arriving less than 24 µs (480 samples) after a previous trigger is ignored. In the original paper (without re-triggering), most CTS frames after an RTS were missed.
* **Sensitivity to DC Offset & Interference:** A constant DC offset yields c[n] ≈ 1 even in silence, causing continuous false triggers unless DC removal is applied beforehand.

---

### Files
* demo_s2_sync_short.grc / demo_s2_sync_short.py — GNU Radio Companion flowgraph and Python script extending Week 1 (with Decimating FIR Filters matching Figure 1 of the paper) with the OFDM Sync Short valve and Tag Debug output to inspect wifi_start tags and failure modes.
<img width="527" height="117" alt="image" src="https://github.com/user-attachments/assets/a8b73c19-502b-4ffd-bcbd-6d6a671d8200" />

### Next Steps
* **Week 3:** Study the OFDM Sync Long block (Sections 2.3 and 2.4) for fine frequency offset correction and matched-filter symbol alignment.

