# Week 8: Frame Decoding and a Real Access Point (PlutoSDR)

This week has two parts. First, the last stage of the receiver: **OFDM Decode MAC** (Section 2.8 of the paper), which turns the 48 equalized points of each OFDM symbol into a MAC frame. Second, the guide's real-world test: run the receiver next to **real Wi-Fi access points** and check whether it sees their frames (paper, Section 3 *Interoperability*). We use the team master flowgraph (`master__4_`) on the **ADALM-PLUTO** at 20 MS/s, on the channel the laptop is using. We ran one 200 s live capture with Wireshark and 30 sweep runs of 45 s each.

## Objectives

* How does Decode MAC go from 48 constellation points to bytes? What does each sub-step do, and why does it work on one whole OFDM symbol at a time?
* Can our 802.11a receiver see the frames of a real network? Which frames does it decode, which does it miss, and why?
* How do the RX gain, the detection threshold and the other receiver settings change that result?

**Contents:** [Method](#how-the-results-were-obtained) · [1. Decoding](#1-the-decoding-section-28) · [2. Live capture](#2-live-capture-on-a-real-network) · [3. Lost frames](#3-where-frames-are-lost) · [4. RTS/CTS](#4-rtscts-the-papers-known-limitation) · [5. Sweeps](#5-parameter-sweeps) · [6. Critical analysis](#6-critical-analysis) · [7. Answers](#7-answers-to-the-week-8-questions) · [Files](#files)

---

## How the results were obtained

* **Flowgraph:** `master_w8.grc` is `master__4_` with three changes. The Pluto is opened over **USB** (`uri = ''`). The *log* option of Frame Equalizer and Decode MAC is on. The statistics block prints one line per decoded frame: `W8FRAME <type> <bytes> <SNR> <CFO> <TA> <RA>`.
* **Radio:** PlutoSDR, 20 MS/s, 20 MHz bandwidth. The frequency is the **laptop's own Wi-Fi channel**, read with `netsh`: **channel 6 = 2.437 GHz**. The Pluto cannot tune to 5 GHz, so 2.4 GHz is the only option.
* **Network:** the laptop was connected (802.11ax) to a phone hotspot on channel 6. The building's access points (SSIDs *ASK4 WiFi*, *XIOR Asprela Staff*) also use channel 6. No traffic was generated on purpose; everything decoded is real traffic in the air.
* **Runs:** `run_w8b.py` builds a copy of `master_w8.py` with the settings of each run.
  * **LIVE:** 200 s, with the pcap piped live into Wireshark (used for the screenshots).
  * **SWEEP:** 45 s per run. Base runs (all defaults) are repeated between groups, because the traffic changes from minute to minute.
* **Counting** (`week8_analysis.py`, from the logs):
  * **SIGNAL valid** = `frame_equalizer` log lines (the rate and parity checks passed).
  * **Decoded** = `decode_mac` lines = `W8FRAME` lines (the FCS is correct; the pcap holds 766 frames, 5 `W8FRAME` lines were garbled in the log).
  * **`O`** = USB overflows.

---

## 1. The decoding (Section 2.8)

![Figure 6](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig06_decode_chain.png)

*Figure 6: the five steps inside OFDM Decode MAC (plus the FCS check), with the numbers of one CTS frame from our capture.*

The SIGNAL field (Week 6) gives the **rate** and the **length**. From those Decode MAC knows how many OFDM symbols to collect and how to read them:

| enc | Modulation | Code rate | Mb/s | bits/point N_BPSC | coded bits/symbol N_CBPS = 48·N_BPSC | data bits/symbol N_DBPS |
|---|---|---|---|---|---|---|
| 0 | BPSK | 1/2 | 6 | 1 | 48 | 24 |
| 1 | BPSK | 3/4 | 9 | 1 | 48 | 36 |
| 2 | QPSK | 1/2 | 12 | 2 | 96 | 48 |
| 3 | QPSK | 3/4 | 18 | 2 | 96 | 72 |
| 4 | 16-QAM | 1/2 | 24 | 4 | 192 | 96 |
| 5 | 16-QAM | 3/4 | 36 | 4 | 192 | 144 |
| 6 | 64-QAM | 2/3 | 48 | 6 | 288 | 192 |
| 7 | 64-QAM | 3/4 | 54 | 6 | 288 | 216 |

**Number of symbols** = ⌈(16 SERVICE + 8·length + 6 tail) / N_DBPS⌉. Example from the log: `encoding: 4 - length: 14 - symbols: 2`, because (16 + 112 + 6)/96 = 1.4 → 2.

| Step | What it does | Input → output (CTS, 24 Mb/s) |
|---|---|---|
| **Demodulation** | Each of the 48 points becomes N_BPSC **soft bits**. A soft bit is a number whose sign is the bit and whose size is the confidence. Points close to a decision boundary give small numbers, so the decoder trusts them less. | 48 points → 192 soft bits per symbol |
| **De-interleaving** | The TX permuted the N_CBPS coded bits of each symbol in two steps: (1) neighbouring coded bits are spread over subcarriers far apart, k → i = (N_CBPS/16)(k mod 16) + ⌊k/16⌋; (2) bits alternate between more and less reliable positions of the constellation point. The RX applies the inverse permutation. It uses the same table for every symbol of the frame, and the table depends only on the MCS. | 192 → 192 (re-ordered) |
| **Depuncturing + Viterbi** | The convolutional code has rate 1/2 and constraint length K = 7 (generators 133 and 171, octal). For 3/4 and 2/3 the TX removed (punctured) some coded bits. The RX puts neutral values (0 = "don't know") in their place, and Viterbi finds the most likely bit sequence. | 2 × 192 = 384 → 192 bits |
| **Descrambling** | The TX XOR-ed the data with a 127-bit pseudo-random sequence (LFSR x⁷ + x⁴ + 1) from a random start state. The first 7 SERVICE bits are always 0, so the first 7 received bits *are* the scrambler sequence, and the start state follows from them (lookup table). | 192 → 192 bits |
| **Output + FCS** | The 16 SERVICE bits, the 6 tail bits and the pad bits (here 58) are removed. The last 4 bytes are a CRC-32 over the frame. A frame with a wrong CRC is dropped; a correct one is sent as a message to the pcap/Wireshark sink and to our statistics block. | 112 bits = 14 B → 10 B frame + FCS |

**Why one OFDM symbol (48 points) at a time?** The interleaver works inside one symbol: its N_CBPS bits are spread over the 48 data subcarriers of **the same** symbol. To undo it, all 48 points of a symbol must be demodulated together. Demodulating fewer points would cut the interleaver block. Demodulating several symbols at once would not change the result, only the latency. The interleaving exists because a fade usually hits a few neighbouring subcarriers. After de-interleaving, those bad bits are spread far apart in the code sequence, where Viterbi can correct them.

---

## 2. Live capture on a real network

| | Value (200 s, channel 6) |
|---|---|
| Valid SIGNAL fields | 13 794 |
| **Frames with a correct FCS** | **761** (3.8 per second) |
| Of which beacons of real APs | 24 (SSIDs *ASK4 WiFi*, *ASK4 WiFi (802.1x)*, *XIOR Asprela Staff*) |
| SNR of decoded frames | 7.6 – 43 dB, median 18 dB |
| Carrier offset (CFO) of decoded frames | 5.6 – 28.6 kHz, median 15.6 kHz (≈ 6 ppm; different transmitters) |
| Overflows `O` | 141 (0.7 per second) |

![Figure 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig01_live_types.png)

*Figure 1: decoded frames by type, coloured by the rate in their SIGNAL field. "CF-End / other" is mostly CF-End (16-byte control frames that end a reserved time slot).*

* **Yes, we see the frames of real devices:**
  * **management:** beacons, probe requests, action frames;
  * **control:** RTS, CTS, ACK, Block Ack, CF-End;
  * **data:** QoS Null and one QoS Data frame.
* **Only three rates appear:** 6, 12 and 24 Mb/s. The beacons announce `Supported Rates 24(B), 36, 48, 54`: 24 Mb/s is a *basic rate* of this network. Control frames and beacons are sent at a basic rate, so that every station can read them. This is exactly why we can read them.
* **Almost no data frames.** The laptop's own link is **802.11ax** (229 Mb/s, `netsh`), and the APs are 802.11n/ac (HT/VHT tags in the beacon). Their data frames use HT/VHT/HE formats, which a pure 802.11a receiver cannot decode (Section 3).

### 2.1 Screenshots

![Figure 7](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig07_wireshark_beacon.png)

*Figure 7: Wireshark, live from our receiver: beacons of the building's access points. Channel 6, basic rate 24 Mb/s, and HT/VHT capabilities (an 11n/ac AP). The rate and "802.11g" shown in the radiotap header are fixed values written by our pcap block. The real rate comes from the SIGNAL field (Figure 1). Private MAC addresses are blurred.*

![Figure 8](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig08_pluto_gui.png)

*Figure 8: master GUI during the live run. c[n] stays above the threshold for ≈ 7 µs (the short preamble is 8 µs), then drops into the noise. The constellation panel is not synchronised to one decoded frame, so it mostly shows scattered points.*

![Figure 9](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig09_stats.png)

*Figure 9: our statistics window (frames per second, SNR, CFO, frames by type).*

![Figure 10](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig10_wireshark_list.png)

*Figure 10: Wireshark list: RTS → CTS → Block Ack sequences of a real exchange (addresses blurred).*

![Figure 5](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig05_snr_cfo.png)

*Figure 5: SNR and CFO of every decoded frame. The CFO stays far inside the ±312 kHz range of the short preamble (Week 4).*

<details>
<summary><b>Full-size screenshots</b></summary>

[GUI 1](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/raw/pluto_gui_1.png) · [GUI 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/raw/pluto_gui_2.png) · [GUI 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/raw/pluto_gui_3.png) · [Wireshark radio info](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/raw/pluto_ws_radio.png)

</details>

---

## 3. Where frames are lost

![Figure 2](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig02_signal_rates.png)

*Figure 2: rate field of all valid SIGNAL fields.*

* **False detections.** Six of the eight rates show almost the same count, ≈ 1170 each. That level is **noise**: a false trigger gives 24 random SIGNAL bits. They pass the check (valid rate code, 8 of 16 possible values; correct parity, 1 in 2) about 1 time in 4. Random bits also give random lengths: about 80 % of these SIGNAL fields announce frames longer than 800 bytes. About **9 300 of the 13 794** valid SIGNAL fields are noise. All of them are then dropped by the FCS, so they cost CPU time but give no wrong frames.
* **Real frames.** Only 6 and 24 Mb/s stand out above the noise level, the two rates we also decode. Most of the extra 6 Mb/s SIGNAL fields do not end in a decoded frame. A likely reason: in 802.11n/ac/ax frames, the legacy SIGNAL field (*L-SIG*) is always sent at 6 Mb/s, so that old receivers know how long to stay quiet. We decode that header correctly, but the rest of the frame is HT/VHT/HE and fails the FCS.

![Figure 3](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig03_funnel.png)

*Figure 3: from valid SIGNAL field to decoded frame.*

Of the ≈ 4 450 real frames, **17 %** are decoded. The losses have four causes:

1. **Non-OFDM-legacy formats:** HT/VHT/HE data frames.
2. **Low SNR for 16-QAM:** the SIGNAL field is BPSK ½ and survives at a few dB, but 24 Mb/s needs much more. Beacons show this well: 708 SIGNAL fields announce a 200–400-byte frame at 24 Mb/s (the beacon size), but only 24 beacons have a correct FCS.
3. **USB overflows:** a gap inside a frame breaks it.
4. **Frames longer than what Sync Short forwards** (a fixed number of samples after each detection).

---

## 4. RTS/CTS: the paper's known limitation

The paper says that Sync Short forwards a **fixed number of samples** after a detection. While the receiver is still busy with an RTS it misses the CTS that follows 16 µs (SIFS) later, so "most of the CTS frames" were lost.

| Live run | Count |
|---|---|
| RTS decoded | 89 |
| RTS **directly followed** by the matching CTS (CTS receiver = RTS sender) | **42 (47 %)** |
| CTS decoded | 261 |

We get the CTS after almost half of the RTS frames, and we see many more CTS than RTS. Two observations:

1. **Many CTS are *CTS-to-self*.** A station that wants to protect its 802.11n/ax transmission sends a CTS addressed to itself, so legacy stations stay quiet. These have no RTS before them.
2. **The re-detection problem is smaller than in the paper.** We use the current `gr-ieee802-11` (maint-3.10). As far as we can tell from the code, its Sync Short accepts a new plateau during the copy once a minimum gap has passed, instead of always forwarding a fixed block. This would explain why the CTS after an RTS is no longer lost systematically. The missing 53 % are more likely weak stations (a CTS comes from the other station) and overflows.

---

## 5. Parameter sweeps

The same live network, 45 s per run. The **base** setting (AGC *slow_attack*, threshold 0.56, N_win 48, min. plateau 2, LS) was repeated 8 times. Its spread, **116 – 479 frames** (median 210), comes only from the traffic changing. Only results outside this grey band in Figure 4 mean something.

![Figure 4](https://github.com/up202303582-commits/T01G4-SDRproject/raw/main/Week_08/images/week8/fig04_sweeps.png)

*Figure 4: (a) manual gain: decoded frames (blue) and beacons (orange); (b) threshold: false SIGNAL fields and decoded frames; (c) other settings.*

| Setting | Decoded / 45 s | Beacons | False SIGNAL / 45 s | Median SNR |
|---|---|---|---|---|
| **Base (AGC), 8 runs** | 116 – 479 (median 210) | 4 – 26 (median 12.5) | ≈ 1 960 | 14 – 28 dB |
| Manual gain 20 dB (2 runs) | 584, 344 | **0, 0** | 700 – 1 800 | 26 – 29 dB |
| Manual gain 30 dB | 514 | 44 | 1 750 | 32 dB |
| Manual gain 40 dB (2 runs) | 343, 461 | **72, 48** | 1 700 | 30 – 31 dB |
| Manual gain 50 dB | 390 | 12 | 1 920 | 23 dB |
| Manual gain 60 dB | 160 (a second run stalled at start) | 5 | 1 660 | 15 dB |
| Threshold 0.40 / 0.45 / 0.50 | 205 / 231 / 124 | 6 / 36 / 14 | **4 424 / 2 424 / 2 136** | 16 – 17 dB |
| Threshold 0.65 / 0.75 | 272 / 168 | 10 / 3 | **1 576 / 336** | 15 / 27 dB |
| N_win 32 / 64 / 96 | 163 / 187 / 151 | 13 / 11 / 18 | ≈ 2 000 | 16 – 17 dB |
| Min. plateau 10 / 40 | 333 / 302 | 32 / 15 | ≈ 2 200 | 18 dB |
| Equalizer LMS / COMB / STA | 255 / 170 / 248 | 14 / 1 / 12 | ≈ 2 000 | 19 / 42* / 19 dB |

\* COMB estimates the SNR in a different way, so its value cannot be compared with the others.

* **The gain matters most.**
  * A **manual 30–40 dB** decodes about **2×** the AGC median and **3–6×** as many beacons.
  * At **20 dB** only the strong frames of nearby devices remain (no beacon at all).
  * At **50–60 dB** strong nearby bursts clip, and the result falls again.
  * Our explanation for the AGC: it lowers the gain after each strong burst of the nearby laptop/hotspot, so the weak, distant APs that follow are lost. On a busy channel a fixed gain is better.
* **The threshold** mainly changes the **false detections**: 4 424 at 0.40 and 336 at 0.75, a factor of 13. The decoded frames stay inside the base band. At 0.75 only strong frames are kept (median SNR 27 dB). 0.56–0.65 is a good compromise. One run at 0.40 also stalled at start, and it is not clear whether the flood of false triggers was the cause.
* **N_win, min. plateau and equalizer** all stay inside the base band. With these real, short control frames the differences seen in simulation (Weeks 4–5) are smaller than the change in the traffic itself.
* **Overflows:** 24–37 per 45 s run, in every setting. They are a property of the USB link at 20 MS/s, not of the receiver settings.

---

## 6. Critical analysis

* **Interoperability is confirmed:** frames of commercial 802.11n/ac/ax devices (Huawei APs, Intel laptop, phone hotspot) are decoded with a correct FCS. The receiver is standard-compliant for the legacy OFDM part.
* **But a modern network is mostly invisible.** Data travels in HT/VHT/HE formats. What we see is the legacy "glue" around it: beacons, control frames, protection frames. The paper's 2013 test used an ad-hoc network in pure 11a/g (ERP-OFDM) mode, which is a much friendlier case.
* **Noise detections are frequent:** ≈ 47 per second at threshold 0.56. They are harmless, because the FCS removes them, but they cost CPU time. On the Pluto, where USB is already the bottleneck, that is not free.
* **Measurement limits.**
  * The traffic is not under our control, so 45 s runs vary by a factor of 4. Only large effects can be measured: the gain and the false-detection rate.
  * The pcap timestamps come from the PC, so the 16 µs RTS–CTS spacing cannot be measured. The pairing in Section 4 uses the frame order.
  * Two runs stalled right at start-up (gain 60, threshold 0.40). Their repeats worked.
  * The radiotap rate in Wireshark is a fixed placeholder.
* **The Pluto is limited to 2.4 GHz,** so the paper's 802.11a (5 GHz) test could not be repeated.

---

## 7. Answers to the Week 8 questions

**Understand the decoding (Section 2.8).**
* Decode MAC does demodulation (soft bits), de-interleaving, depuncturing + Viterbi, descrambling and the CRC-32 check (Section 1, Figure 6).
* It works on one OFDM symbol (48 points) at a time, because the interleaver permutes the bits inside one symbol.
* The scrambler start state is recovered from the 7 SERVICE bits, which are always zero.

**Try out your 802.11a receiver with a real access point. Can you see the received frames?**
* **Yes.** In 200 s on channel 6 the Pluto decoded **761 frames** with a correct FCS. They include beacons of three real SSIDs (Figure 7), RTS/CTS/ACK/Block Ack exchanges of real stations (Figure 10), probe requests and QoS frames.
* They use 6, 12 and 24 Mb/s: the network's basic rates.
* **We do not see** the actual data traffic, which is 802.11n/ax.

**Section 3 (Interoperability): paper vs. our test.**

| | Paper (USRP N210) | This work (PlutoSDR) |
|---|---|---|
| Network | ad-hoc, laptops forced to pure OFDM (11a/g ERP) | real infrastructure: 11n/ac APs, 11ax client |
| Bands | 2.4 GHz, 5 GHz (11a), 5.9 GHz (11p) | 2.4 GHz only (Pluto: 325 MHz – 3.8 GHz) |
| Frames seen | management, data, control | management + control; data almost only QoS Null |
| Rates checked | BPSK/QPSK ½ and ¾ (all supported then) | 6, 12, 24 Mb/s seen; the current blocks support all 8 |
| RTS → CTS | most CTS missed | CTS after 47 % of RTS |
| Overruns at 20 MS/s | none (Gigabit Ethernet) | 0.7 per second (USB 2.0) |

---

## Files

| File | Content |
|---|---|
| `Week_08/master_w8.grc` | team master `master__4_` + USB Pluto, logs, `W8FRAME` line |
| `Week_08/pluto/run_w8b.py`, `RUN_W8_MASTER.bat`, `RUN_W8_SWEEP2.bat` | live run + sweeps (settings changed in a copy of the generated `.py`) |
| `Week_08/pluto/wireshark_live.py` | pipes the growing pcap into Wireshark |
| `Week_08/week8_analysis.py`, `week8_plots.py` | parsing of the logs/pcaps; Figures 1–6 |
| `Week_08/pluto/runs/W8_*`, `W8b_*` | logs (and the live pcap) |
| `Week_08/images/week8/` | figures; `raw/` = full-size screenshots (private MACs blurred) |
