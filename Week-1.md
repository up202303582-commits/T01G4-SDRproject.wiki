## Week 1: Frame detection circuit

This week the construction of the 802.11a receiver began, starting with the frame detection circuit. The work consisted of building and running, in GNU Radio Companion, the chain of blocks from the paper *"An IEEE 802.11a/g/p OFDM Receiver for GNU Radio"* to detect the start of a frame, and reproducing Figure 2 to see how the autocorrelation coefficient c[n] and average power p[n] behave under different signal and channel conditions.

### Objectives
* Build the paper's frame detection circuit and identify the blocks that compute the autocorrelation, the power, and the normalised coefficient.
* Obtain a graph like Figure 2 of the paper (c[n] and p[n] during frame reception) from a simulated IEEE 802.11a/g transmitter.
* Study the effect of the window length Nwin, RX gain, AWGN noise, MCS, payload length, and inter-frame silence on the detection metric.

---

### Background & System Parameters

| Parameter / Concept | Value / Formula | Role & Explanation |
| :--- | :--- | :--- |
| **Bandwidth & Sampling Rate** | 20 MHz / 20 Msps (Ts = 50 ns) | Baseband complex sampling rate of the receiver |
| **IFFT / FFT Size** | 64 points | Sub-carrier spacing Δf = 20 MHz / 64 = 312.5 kHz |
| **Sub-carrier Allocation** | 48 Data + 4 Pilots + 12 Null/Guard | Pilots at -21, -7, 7, 21; DC (0) and edge guard bands (-32..-27, 27..31) nulled |
| **OFDM Symbol Duration** | 80 samples (4.0 µs) | 64 data samples (3.2 µs) + 16 samples Cyclic Prefix (0.8 µs) |
| **Short Training Sequence (STS)** | 160 samples (8.0 µs) | 16-sample pattern (0.8 µs) repeated 10 times; uses only sub-carriers k = 4m (±4 to ±24), giving a period of 64 / 4 = 16 samples |
| **Time-Domain Detection** | Autocorrelation (Schmidl & Cox) | FFT cannot run before symbol alignment is known; autocorrelation needs 1 complex multiplication per sample instead of 16 for a matched filter |

---

### Work Done: Transmitter & Detection Circuit

* **Autocorrelation a[n]:** Delays the signal by 16 samples, takes the complex conjugate, multiplies by the current sample, sums over a window of Nwin samples (Decimating FIR Filter), and takes the magnitude ||.
* **Average Power p[n]:** Squares the signal magnitude (Complex to Mag^2) and sums over a window of Nwin + 16 samples (Decimating FIR Filter).
* **Normalised Coefficient c[n]:** Divides |a[n]| by p[n], keeping the output between 0 and 1.

During the STS, samples 16 positions apart match, so the terms add up coherently and c[n] stays close to 1. During noise or random data, phases cancel out and c[n] stays near 0. Dividing by p[n] makes c[n] independent of signal strength, so one threshold works for both weak and strong frames.

---

### Experimental Observations

| Parameter / Test Case | Observed Effect on c[n] and p[n] | Theoretical Explanation |
| :--- | :--- | :--- |
| **Baseline (Nwin = 48, low noise)** | In noise, c[n] ≈ 0. When the STS arrives, c[n] forms a flat plateau near 1.0 (97 samples wide), then drops to ≈ 0 during data symbols. | The 16-sample repetition of the STS separates the frame start from noise and random data. |
| **Small Nwin (e.g., 16)** | Fast rising and falling edges, but noisy curve with false spikes outside the STS. | Averaging over fewer samples filters less noise, increasing false alarms. |
| **Large Nwin (e.g., 128)** | Very smooth curve with little noise, but slow rise time and a shorter plateau. | Stronger smoothing adds delay and narrows the window available to cross the threshold. |
| **Limit case Nwin >= 145** | The flat plateau disappears completely (c[n] peaks and immediately drops). | The plateau width is 145 - Nwin samples; for Nwin >= 145, the window is larger than the usable STS overlap. |
| **Reducing Ganho RX** | Average power p[n] drops, while the c[n] plateau stays close to 1.0 (while SNR is good). | Normalising by p[n] makes detection independent of signal attenuation or distance. |
| **Increasing Ruído AWGN** | The c[n] plateau drops and fluctuates below the detection threshold (0.8). | Low SNR breaks the phase alignment between samples 16 positions apart, preventing detection. |
| **Changing MCS or Payload** | Changes the duration and power level in p[n], but does not affect the c[n] plateau. | The STS preamble is always sent the same way regardless of modulation or packet size. |
| **Reducing Silêncio (< 480)** | Consecutive frames appear very close together in the time sink. | Shows the receiver's limit when frames arrive back-to-back (e.g., a CTS right after an RTS). |

---

### Limitations Observed
* **Periodicity-only check:** The circuit only looks for a 16-sample repetition, so any periodic interference with period 16 can raise c[n].
* **No frame decision yet:** This flowgraph only plots c[n]; deciding a frame has started requires a threshold (e.g., 0.8) and at least 3 consecutive samples above it, which is done by OFDM Sync Short in Week 2.
* **Back-to-back frames:** Because the receiver copies a fixed number of samples after a detection, a second frame arriving immediately after the first (like a CTS after an RTS) is missed.

---

### Files
* demo_s1_autocorrelacao.grc / demo_s1_autocorrelacao.py — GNU Radio Companion flowgraph and generated Python script implementing the 802.11a/g TX chain, AWGN channel, and Schmidl & Cox autocorrelation detector using Decimating FIR Filter blocks matching Figure 1 of the paper.

<img width="767" height="451" alt="Captura de ecrã 2026-11-29 233710" src="https://github.com/user-attachments/assets/5b6b9e86-f35b-40ae-b558-dc92396adb29" />

### Next Steps

* **Week 2:** Study the OFDM Sync Short block, the meaning of its thresholds, how changing them affects detection, and demonstrate a case where the approach breaks.
