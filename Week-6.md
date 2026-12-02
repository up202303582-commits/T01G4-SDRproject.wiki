## Week 6: From symbols to MAC frames (Decode MAC, Parse MAC, Wireshark and Socket PDU) on a real recording

After the Frame Equalizer ([Week 5](Week-5)) we have, for every OFDM symbol, 48 demodulated sub-carriers. This week closes the receiver: the bits are de-interleaved, Viterbi-decoded and descrambled, the frame check sequence (FCS) is verified, and the MAC frame is handed to the console, to a pcap file for Wireshark and to a TCP socket (Section 2.7 of the paper). Instead of the simulated transmitter, we fed the receiver with a **real 802.11a recording** made on Wi-Fi channel 100 (5.5 GHz), provided by the course (recording by Valentino Gonçalves).

### Objectives
* Explain each block of the MAC pipeline in `demo_s6_mac_pipeline.grc`.
* Run the receiver offline on a real I/Q recording with a **File Source**.
* Report what was decoded: frame types, MCS, MAC addresses, SNR and frequency offset.
* Recreate the frame delivery ratio vs. SNR figure of the paper and vary parameters (equalizer, `freq`, threshold).
* Explain where frames are lost between detection and the FCS check.

**Contents:** [How the results were obtained](#how-the-results-were-obtained) · [1. The recording](#1-the-recording) · [2. Using the recording in GRC](#2-using-the-recording-in-gnu-radio-companion-file-source) · [3. The flowgraph block by block](#3-the-flowgraph-block-by-block) · [4. Results](#4-results-on-the-real-recording) · [5. Where frames are lost](#5-where-frames-are-lost) · [6. Experiments](#6-experiments) · [7. Troubleshooting](#7-troubleshooting) · [Files](#files)

---

### How the results were obtained

We used GNU Radio 3.10.12.0 (on Ubuntu under WSL) with gr-ieee802-11 and gr-foo (branch `maint-3.10`). We made a copy of `demo_s6_mac_pipeline.grc`, `demo_s6_mac_pipeline_file.grc`, where the simulated transmitter and channel are disabled and a File Source + Throttle feed the receiver (Section 2). The console output of each run was saved to a text file and counted with `grep`; frame types and addresses were read in Wireshark.

Defaults: N_win = 48, threshold 0.56, min_plateau 2, sync_length = delay = 320, LS equalizer, `freq` = 5.5 GHz. Unless stated otherwise, "decoded" means a frame that passed the FCS check in Decode MAC. Each configuration was run once; with the Throttle and the GUI the scheduling can change slightly between runs, so differences of one or two frames are not significant.

---

### 1. The recording

| Property | Value | How we know |
| :--- | :--- | :--- |
| File | `Sample3_20MHz_Channel100.bin` (569 638 912 bytes) | `ls -l` |
| Format | **complex64** (`fc32`): float32 I, float32 Q, interleaved, little-endian, no header | Read as complex64 the values are small and finite (max \|s\| ≈ 0.19); read as int16 they make no sense (those numbers are halves of float32 values) |
| Sample rate | 20 MS/s | File name; 802.11a only decodes at 20 MS/s |
| Length | 71 204 864 samples = **3.56 s** | bytes / 8 |
| Centre frequency | Channel 100 = 5000 + 5·100 = **5500 MHz** | 802.11 5 GHz channel numbering |

The format can be checked in Python:

```python
import numpy as np
x = np.fromfile('Sample3_20MHz_Channel100.bin', dtype=np.complex64)
print(len(x), len(x) / 20e6, 's', np.abs(x).max())
```

<img src="https://github.com/user-attachments/assets/38268f6c-edb3-4863-a196-89f269884ee6" alt="Figure 1: Spectrum of the recording (spec), centred on 5500 MHz." />

*Figure 1: Spectrum of the recording (spec), centred on 5500 MHz.*

The spectrum is flat over most of the 20 MHz and falls at the edges, as expected for the 52 occupied OFDM sub-carriers (±8.3 MHz). The narrow peak at 5500 MHz is the DC offset (local oscillator leakage) of the receiver that made the recording; 802.11a leaves the DC sub-carrier empty precisely so that this does not matter.

During the **first second** of the recording nothing decodes: the level is higher and c[n] crosses the threshold many times, but the constellations are noise. We do not know the cause; it looks like the receiver was not yet settled on channel 100, or a strong non-802.11a signal was present. After that the recording is clean and all decoded frames come from that part.

---

### 2. Using the recording in GNU Radio Companion (File Source)

Starting from `demo_s6_mac_pipeline.grc`:

1. **Unzip** `Sample3_20MHz_Channel100.zip` and put the `.bin` in the same folder as the `.grc` (or note its absolute path).
2. **Disable the transmitter and the channel** (select, press `D`): `msg_strobe`, `mac_tx`, `mapper`, `hdr_gen`, `c2s_hdr`, `c2s_payload`, `tsmux`, `alloc`, `ifft`, `cp`, `pad`, `gain_block`, `channel`. Also disable the sliders that only they use: `noise`, `gain`, `payload_len`, `interval`, `pad_tail`, `encoding`.
3. **Add a File Source** (*File Operators → File Source*):
   * File: `Sample3_20MHz_Channel100.bin` (relative to the folder where the flowgraph runs) or the full path.
   * Output Type: **complex** (this is what makes GNU Radio read 8-byte fc32 samples).
   * Repeat: **No** (with Yes the same 3.56 s are decoded again and again and the pcap keeps growing).
4. **Add a Throttle** (*Misc → Throttle*), Type complex, Sample Rate `samp_rate` (20e6). Without hardware nothing limits the speed and the GUI sinks freeze; with Throttle the file plays in real time.
5. **Connect the Throttle output wherever `channel` was connected:** `d16`, input 0 of `mult`, `mag2`, input 0 of `sync_short` and `spec`. Five connections.
6. **Set `freq` = 5.5e9** (channel 100). The Frame Equalizer uses it to convert the frequency offset into the sampling offset (ε₀ = Δf/f_c, see [Week 3](Week-3#23-effect-on-decoding)). The original value 2.437e9 is channel 6 at 2.4 GHz.
7. Run. Decoded frames are printed by `msg_dbg`, `cdig_80211a.pcap` is written in the folder where the flowgraph ran, and the frames are also served on TCP port 52001.

The same steps work for other recordings if the sample rate (10 MS/s for 802.11p) and `freq` are changed. If a file is interleaved int16 (`sc16`) instead of fc32, use a File Source with Output Type *short* followed by *IShort To Complex*.

<img src="https://github.com/user-attachments/assets/da6e5ddd-3de0-47a2-bf51-8de1ef7fe88a" alt="Figure 2: The File Source version of the flowgraph." />

*Figure 2: The File Source version of the flowgraph.*

---

### 3. The flowgraph block by block

`demo_s6_mac_pipeline.grc` contains the whole chain from the previous weeks plus the MAC pipeline. The diagram below shows the path of the data when the recording is used:

```
File Source ─► Throttle ─┬─► d16 ─► conj ─┐
                         ├────────────────►mult ─► ma_c (FIR [1]*48) ─► mag_c ─┐
                         ├─► mag2 ─► ma_p (FIR [1]*64) ──────────────────────►div ─► c[n]
                         ├─► sync_short (in0; in1 = ma_c, in2 = c[n])
                         └─► spec
sync_short ─┬─► sync_long (in0) ◄── sl_delay (320) ◄─┘
            └─► ltf_mf ─► ltf_mag ─► sink_ltf
sync_long ─► s2v (64) ─► fft_rx ─► eq ─┬─► decode ─┬─► msg_dbg
                                       │           └─► parse ─┬─► pcap ─► pcap_file
                                       │                      └─► socket (TCP 52001)
                                       └─(symbols)─► const_post
```

#### 3.1 Transmitter and channel (simulation mode only)

| Block | Role |
| :--- | :--- |
| `msg_strobe` | Every `interval` ms, sends a payload of `payload_len` bytes (0x41 = "A") |
| `mac_tx` (WiFi MAC) | Builds the MPDU: 24-byte MAC header (data frame, addresses 23:23:…, 42:42:…, ff:ff:…) + payload + 4-byte FCS |
| `mapper` (WiFi Mapper) | PHY TX: scrambling, convolutional code (rate 1/2), puncturing, interleaving and mapping, for the MCS chosen in `encoding` |
| `hdr_gen` → `c2s_hdr` | SIGNAL field (RATE, LENGTH, parity, tail; always BPSK 1/2) |
| `c2s_payload` | Maps the data bits onto the 48 data sub-carriers |
| `tsmux`, `alloc`, `ifft`, `cp` | SIGNAL + DATA, preamble (STS, LTS) and pilots, 64-point IFFT, 16-sample cyclic prefix |
| `pad` (gr-foo Packet Pad2) | 500 zeros before and `pad_tail` after each frame |
| `gain_block`, `channel` | RX gain *before* the noise, then AWGN (no CFO here) |

All of this is disabled when the File Source is used.

#### 3.2 Detection, synchronisation and equalisation (Weeks 2–5)

| Block | Role | See |
| :--- | :--- | :--- |
| `d16`, `conj`, `mult`, `ma_c`, `mag_c` | a[n] = Σ s[n]·s*[n−16] over N_win = 48 (eq. 1); the moving sum is a **FIR filter with taps `[1]*48`**, mathematically the same as the Moving Average block of the paper with scale 1 | [Week 2](Week-2) |
| `mag2`, `ma_p` | p[n] = Σ \|s[n]\|² over N_win + 16 = 64 samples (FIR `[1]*64`, eq. 2) | [Week 2](Week-2) |
| `div` | c[n] = \|a[n]\| / p[n] (eq. 3); maximum 48/64 = 0.75 | [Week 2](Week-2) |
| `sync_short` | Opens the valve when c[n] > 0.56 for min_plateau + 1 samples; coarse CFO; `wifi_start` tag | [Week 2](Week-2) |
| `sl_delay`, `sync_long` | LTS matched filter, fine CFO, symbol alignment, CP removal | [Week 3](Week-3) |
| `ltf_mf`, `ltf_mag`, `sink_ltf` | Same matched filter as `sync_long`, for display (Figure 3 of the paper) | [Week 3](Week-3) |
| `s2v`, `fft_rx` | 64-sample vectors, 64-point FFT | [Week 4](Week-4) |
| `eq` (WiFi Frame Equalizer) | Channel estimate from the LTS, phase tracking with the 4 pilots, SFO correction (uses `freq`, `bw`). Decodes the **SIGNAL** field itself to learn MCS and length, and tags the first data symbol. Output: per data symbol, 48 bytes, one per data sub-carrier, each holding the **demodulated bits** (hard decision) | [Week 5](Week-5) |

#### 3.3 The MAC pipeline (this week)

| Block | Parameters | What it does |
| :--- | :--- | :--- |
| `decode` (WiFi Decode MAC) | log = True | Collects the `n_sym` symbols announced by SIGNAL, then: unpacks the bits; **de-interleaves** (the two permutations of the 802.11a interleaver); **Viterbi** decoding with de-puncturing for rate 2/3 and 3/4 (hard decisions, since the equalizer already decided the bits); **descrambles** (the scrambler seed is recovered from the first 7 bits of the SERVICE field, which are known to be zero); checks the **CRC-32 FCS** (a correct frame leaves the constant residue 0x2144DF1C = 558161692). Frames with a wrong FCS are dropped silently. Output: a PDU (metadata, MPDU without the FCS) |
| `msg_dbg` (Message Debug) | print | Prints each PDU: metadata `encoding` (0–7), `snr` (dB, from the LTS), `frequency offset` (Hz, coarse + fine), `nominal frequency`, `frame bytes` (PSDU length including FCS), `csi` (52 channel coefficients) and `dlt` |
| `tag_dbg_eq` | — | Prints the tags the equalizer puts on the first data symbol (`wifi_start` with encoding, length, SNR…) |
| `parse` (WiFi Parse MAC) | log = True | Reads the frame control, duration, addresses and sequence number, adds `type` and `duration` to the metadata and forwards the PDU. **It drops every MPDU shorter than 20 bytes** (`parse_mac.cc`: `if (frame_len < 20) return;`) |
| `pcap` (gr-foo Wireshark Connector) | tech = 127 | Adds a radiotap header (rate, channel, signal) and pcap record headers. Link type 127 = IEEE 802.11 + radiotap |
| `pcap_file` (File Sink) | `cdig_80211a.pcap`, unbuffered | The pcap file to open in Wireshark |
| `socket` (Socket PDU) | TCP server, port 52001 | Sends each PDU payload (the MPDU) to any connected client (`nc 127.0.0.1 52001`) |

An example of what `msg_dbg` printed for one frame:
```
((dlt . 105) (frame bytes . 14) (encoding . 4) (snr . 34.9785) (nominal frequency . 5.5e+09)
 (frequency offset . 22949.6) (beta . 0.654072) (csi . #[(0.354679,0.0348672) (0.437913,-0.053533) ...])
pdu length =         10 bytes (printing disabled)
************************************
```

This is a 14-byte frame (`frame bytes` counts the 4-byte FCS) at MCS 4 (24 Mb/s), with an SNR of 35 dB and a CFO of +23 kHz. `csi` holds the channel estimate of each subcarrier. The PDU itself has 10 bytes, the size of an ACK or CTS without FCS, so this frame is one of those that Parse MAC drops (section 5).

---

### 4. Results on the real recording

#### 4.1 What was decoded

**409 frames** passed the FCS check in Decode MAC (LS equalizer, `freq` = 5.5 GHz), in 3.56 s of recording.

| Frame type | Frames in the pcap (Parse MAC → pcap) | Frames with Decode MAC → pcap | MPDU size (with FCS) |
| :--- | ---: | ---: | :--- |
| Beacon (`0x08`) | 144 | 144 | 293–327 B |
| Block Ack (`0x19`) | 49 | 49 | 32 B |
| Probe Response (`0x05`) | 4 | 4 | — |
| QoS Null (`0x2c`) | 4 | 4 | 30 B |
| CTS (`0x1c`) | 0 | 100 | 14 B |
| ACK (`0x1d`) | 0 | 66 | 14 B |
| RTS (`0x1b`) | 0 | 12 | 20 B |
| VHT NDP Announcement (`0x15`) | 0 | 30 | — |
| Data (`0x20`) | 0 | 0 | |
| **Total** | **201** | **409** | |

The 208 missing frames are exactly the CTS, ACK, RTS and VHT NDP Announcements, all shorter than 20 bytes without the FCS (Section 5).

| Rate (MCS) | 6 Mb/s BPSK 1/2 | 9 Mb/s BPSK 3/4 | 12 Mb/s QPSK 1/2 | 18 Mb/s QPSK 3/4 | 24 Mb/s 16-QAM 1/2 | 36 Mb/s 16-QAM 3/4 | 48 Mb/s 64-QAM 2/3 | 54 Mb/s 64-QAM 3/4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Frames | 6 | 0 | 6 | 88 | 309 | 0 | 0 | 0 |

Three quarters of the frames use 16-QAM 1/2 (24 Mb/s) and almost all the rest QPSK 3/4 (18 Mb/s). No frame at 36, 48 or 54 Mb/s passed the FCS.

No data frame with a payload was decoded. The network is 802.11ac: the Block Acks and the VHT NDP Announcements (channel sounding before beamforming) belong to VHT data exchanges, and those data frames use HT/VHT modulation, which an 802.11a receiver cannot decode. Only the control and management frames, which are sent in the legacy 802.11a format so that every station understands them, are decodable.

#### 4.2 Who was transmitting

| Address (BSSID) | SSID | Beacons | Notes |
| :--- | :--- | ---: | :--- |
| `54:8a:ba:17:9e:0a` | hidden (no SSID) | 26 | |
| `54:8a:ba:17:9e:0b` | hidden (no SSID) | 26 | |
| `54:8a:ba:17:9e:0c` | raspberrypi | 24 | |
| `54:8a:ba:17:9e:0d` | UPorto | 21 | |
| `54:8a:ba:17:9e:0e` | hidden (no SSID) | 19 | |
| `54:8a:ba:17:9e:0f` | eduroam | 22 | Also sends/receives the Block Acks and QoS Nulls: this is the BSS with active clients |
| `80:2a:a8:78:81:a6` | (no SSID element) | 6 | A second, distant AP: the 6 Mb/s beacons at about 5 dB |

The `54:8a:ba` prefix belongs to Cisco (Wireshark shows them as `Cisco_17:9e:0x`).

The BSSIDs differ only in the last digit: most likely **one physical access point** announcing several networks (multi-SSID), each with its own beacon.

**15 other addresses** (client stations) appear as receivers of CTS/ACK/Block Ack or as senders of RTS/NDP Announcements. The most active is `5e:05:78:xx:xx:xx` (48 frames), followed by `d2:8b:e1:xx:xx:xx` (30) and `f0:18:98:xx:xx:xx` (23); the last three bytes of client addresses are masked here. Five of them (`5e:…`, `d2:…`, `72:…`, `be:…`, `56:…`) have the "locally administered" bit set (second hex digit 2, 6, A or E): they are randomised MAC addresses, as modern phones and laptops use for privacy.

One more address, `55:8a:ba:17:9e:0f`, appears as transmitter of 3 frames. It is the eduroam BSSID with the group (multicast) bit set, which is legal in 802.11ac: it is the **bandwidth signalling TA**, telling the receiver that the RTS also carries the channel width. The FCS was correct, so it is not a bit error.

#### 4.3 Preamble of a real frame

<img src="https://github.com/user-attachments/assets/824d6d4c-af72-42ad-b30f-20b89af1fa56" alt="Figure 3: c[n] of the real recording (sink_c)." />

*Figure 3: c[n] of the real recording (sink_c).*

<img src="https://github.com/user-attachments/assets/5b01ba07-ecfa-4fe9-9e5c-054dbbcb2566" alt="Figure 4: Correlation with the LTS (sink_ltf)." />

*Figure 4: Correlation with the LTS (sink_ltf).*

As in Figures 2 and 3 of the paper and in [Week 3](Week-3#44-real-signal-received-with-the-pluto), now on known 802.11a frames: c[n] rises to about 0.75 (the maximum 48/64 with our normalisation) during the STS and falls to about 0.1 when the LTS begins. The matched filter shows two narrow LTS peaks about 3.2 µs (64 samples) apart, well above the rest of the frame. To capture them, the time sinks were set to trigger mode *Normal* (c[n] at 0.7, LTS correlation at 0.3, 5 µs pre-trigger) and the File Source skipped the first second of the recording (Offset = 20 000 000 samples), where there are no valid frames.

Note that the trigger level of the LTS sink in the weekly flowgraph (40) was chosen for the simulated transmitter, whose amplitude is about 1. The recording is much weaker (peaks around 0.3 to 0.45), so with 40 the plot never triggers.

#### 4.4 Constellations, SNR and frequency offset

<img src="https://github.com/user-attachments/assets/23f82542-4392-4ddf-bb7a-66de52462c2e" alt="Figure 5: Constellation after the Frame Equalizer, about 100 symbols of 16-QAM frames from the recording." />

*Figure 5: Constellation after the Frame Equalizer, about 100 symbols of 16-QAM frames from the recording.*

The 16 clusters of 16-QAM are clearly separated. To see many symbols at once, the `symbols` port of the equalizer was connected through a *PDU to Tagged Stream* block to a constellation sink of type Complex with 4800 points; with the original *Complex Message* sink each new symbol replaces the previous one, so only 48 points are visible. While the recording plays, some frames appear as a shapeless cloud: those are the frames that fail the FCS (low SNR, or HT/VHT frames whose data is not 802.11a, see Section 5).

* **SNR** (estimated from the LTS by the equalizer): 4.3 to 35 dB, median **19.2 dB** (409 frames).
* **Frequency offset:** from −13 to +57 kHz, median **+50.7 kHz**. 381 of the 409 frames are between +45 and +55 kHz: that is the access point, at 50.7 kHz / 5.5 GHz ≈ **9.2 ppm** from the recorder's oscillator (802.11 allows ±20 ppm per device). The remaining frames form small groups at other offsets, and each group is a different transmitter, so the CFO works as a fingerprint of the device:

| CFO (kHz) | −10 to 0 | 0 to +15 | +20 to +25 | +35 to +45 | **+45 to +55** | +55 to +60 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Frames | 4 | 7 | 3 | 10 | **381** | 4 |

  <!-- counted with awk in 5 kHz bins (int() truncates towards zero, so the bins near 0 are approximate) -->

<img src="https://github.com/user-attachments/assets/6479c76c-35dc-4e2b-a906-ca346a79230d" alt="Figure 6: cdig_80211a.pcap opened in Wireshark: 201 frames (client addresses blurred)." />

*Figure 6: cdig_80211a.pcap opened in Wireshark: 201 frames (client addresses blurred).*

The pcap starts with six beacons sent within 8 ms by `Cisco_17:9e:0a` to `…:0f` (Wireshark resolves the vendor from the address), followed by Block Acks to client stations.

---

### 5. Where frames are lost

We ran the receiver once more with **Debug = True** in the Frame Equalizer and Decode MAC, and counted each debug message in the log:

| Stage | Count | Lost here | Why |
| :--- | ---: | ---: | :--- |
| Sync Short detections (`wifi_start` tags) | 3482 | — | Includes the false detections of the first second |
| Sync Long: LTS found, frame aligned | 1367 | 2115 | No pair of LTS peaks 64 samples apart: not an 802.11 preamble, or Sync Long still busy with the previous detection |
| SIGNAL field: wrong parity | | 202 | Noise or misaligned frames |
| SIGNAL field: invalid RATE | | 109 | Same; with a single parity bit, half of the random SIGNAL fields pass the parity check |
| Too long (> 1528 bytes) | | 61 | gr-ieee802-11 limits the PSDU to 1500 + 28 bytes. HT/VHT frames put a fake length in their legacy SIGNAL (up to 4095 bytes), so these are most likely 802.11n/ac frames |
| Complete frames decoded | 587 | | |
| FCS wrong | | 178 | Bit errors that Viterbi could not correct, and HT/VHT frames (their legacy SIGNAL says 6 Mb/s, but the data that follows is not 802.11a) |
| **FCS correct (PDUs out of Decode MAC)** | **409** | | |
| Passed Parse MAC (pcap, socket) | **201** | 208 | ACK and CTS (10 B without FCS), RTS (16 B) and VHT NDP Announcements (19 B) are shorter than 20 bytes |

Most of the loss happens at the very start. Only 1367 of the 3482 Sync Short detections (39 %) were confirmed by Sync Long, and of those only 409 (30 %) ended with a correct FCS. The stages in the table do not add up exactly: 1367 − 202 − 109 − 61 = 995, but only 587 frames were completed, so about 400 Sync Long detections ended without any of the messages we counted. 587 − 178 = 409 matches the number of PDUs exactly.

Note: in debug mode the Frame Equalizer prints the rates for 10 MHz channels ("3 Mbit/s" is 6 Mb/s at 20 MHz).

The last line is a **limitation of the flowgraph**, not of the radio. Parse MAC drops every MPDU shorter than 20 bytes (`parse_mac.cc`: `if (frame_len < 20) return;`), and `pcap` and `socket` are connected after `parse`, so Wireshark and the TCP socket never see the ACK, CTS and RTS frames. The reference `wifi_rx.grc` of gr-ieee802-11 connects **Decode MAC directly to the Wireshark Connector** and uses Parse MAC only for printing. With `decode` → `pcap`, our pcap had **409** frames, the same as Decode MAC, and the 208 extra frames were all ACK (66), CTS (100), RTS (12) and VHT NDP Announcements (30).

The display filter suggested in the `pcap_file` comment, `wlan.fc.type_subtype == 0x20` (data frames), shows **no** frames for this recording. Useful filters instead: `wlan.fc.type_subtype == 0x08` (beacons), `wlan.fc.type == 1` (control frames), `wlan.ssid == "eduroam"`.

---

### 6. Experiments

#### 6.1 Equalizer algorithm

Same recording, only `algo` changed. These four runs were made with `freq` = 2.437e9; Section 6.2 shows that this value makes no measurable difference here (409 vs. 410 frames with LS).

| Equalizer | LS | LMS | COMB | STA |
| :--- | ---: | ---: | ---: | ---: |
| Frames decoded | 410 | 386 | 30 | **438** |

STA (spectral-temporal averaging) decodes 7 % more than LS: it keeps updating the channel estimate along the frame with the decided data symbols, which helps the long beacons. LMS also tracks the channel, but with a fixed step, and decodes 6 % less than LS here. COMB interpolates the channel from the 4 pilots only and decodes almost nothing: on a real indoor channel the response changes across the 20 MHz (see the 52 `csi` values printed by `msg_dbg`), and 4 points are not enough to describe it. In the simulated AWGN channel of the previous weeks, where the channel is flat, the four algorithms behave much more alike.

#### 6.2 Wrong `freq` (2.437e9 instead of 5.5e9)

| `freq` | 5.5e9 (correct) | 2.437e9 (value in the original flowgraph) |
| :--- | ---: | ---: |
| Frames decoded (LS) | 409 | 410 |

No real difference. With a CFO of about 50 kHz, the equalizer assumes a sampling offset of 50 kHz / 2.437 GHz ≈ 21 ppm instead of 50 kHz / 5.5 GHz ≈ 9 ppm. Over a 300-byte 16-QAM beacon (about 2600 samples) the accumulated timing error is only about 0.03 samples, so the wrong value cannot be seen here. It only matters for large offsets (the same mechanism as the failures of [Week 3, Section 2.3](Week-3#23-effect-on-decoding)), but the correct value is still 5.5e9.

#### 6.3 Frame delivery ratio vs. SNR (recreating the paper's figure)

To measure the complete receiver, down to the FCS check, we recreated Figure 6 of the paper (PDR per encoding; Figure 5 is the same measurement for BPSK 1/2 only) with the **simulated transmitter** of `demo_s6_mac_pipeline.grc`: 100-byte payload, one frame every 50 ms, AWGN channel, about 200 frames per point. The transmitted frames have a mean power of ≈ 1 and the Channel Model adds noise of power `noise²`; since `gain` is applied before the noise, the SNR is

$$\mathrm{SNR_{dB}} = 20\log_{10}(\mathrm{gain}/\mathrm{noise})$$

We kept `noise` = 0.1 and changed `gain`. At a computed 20 dB, the `snr` printed by the receiver was 19.8 to 21.2 dB (three consecutive frames), so the formula holds to within about 1 dB.

<img src="https://github.com/user-attachments/assets/89a70d8a-cbc8-46d7-aac8-3a2455f87b5a" alt="Figure 7: Frame delivery ratio vs. SNR for each MCS." />

*Figure 7: Frame delivery ratio vs. SNR for each MCS.*

| MCS | PDR at the last point below | First measured SNR with PDR ≥ 0.9 (dB) |
| :--- | :--- | ---: |
| BPSK 1/2 (6 Mb/s) | 0.42 at 3 dB | 6 |
| BPSK 3/4 (9 Mb/s) | 0.04 at 3 dB | 6 |
| QPSK 1/2 (12 Mb/s) | 0.61 at 6 dB | 9 |
| QPSK 3/4 (18 Mb/s) | 0.85 at 9 dB | 12 |
| 16-QAM 1/2 (24 Mb/s) | 0.67 at 12 dB | 15 |
| 16-QAM 3/4 (36 Mb/s) | 0.78 at 15 dB | 18 |
| 64-QAM 2/3 (48 Mb/s) | 0.85 at 20 dB | 23 |
| 64-QAM 3/4 (54 Mb/s) | 0.40 at 20 dB | 23 |

Thresholds are known to within 3 dB (the grid step).

Each step up in rate needs more SNR: about 17 dB separate BPSK 1/2 from 64-QAM 3/4, and every curve goes from 0 to 1 within one or two steps, since one bit error fails the FCS. The paper's Figure 6 shows the same order, but it was measured over the air (802.11p), against transmission power instead of SNR, and only for BPSK and QPSK. Our figure extends it to all eight rates.

On the real recording, the median SNR (19.2 dB) would allow 36 Mb/s, so the missing 36–54 Mb/s frames are a choice of the transmitters, not an SNR limit: their fast data went as HT/VHT (Section 4.1).

#### 6.4 Detection threshold on the real recording

The threshold was studied in simulation in [Week 2](Week-2); here it is applied to real traffic. For each value we counted the Sync Short detections and the frames decoded from the whole recording (LS, `freq` = 5.5 GHz).

<img src="https://github.com/user-attachments/assets/95ec6b37-0a77-4da9-84de-732d9ac8e295" alt="Figure 8: Detections and decoded frames vs. threshold, real recording (log scale; at 0.80 both are zero)." />

*Figure 8: Detections and decoded frames vs. threshold, real recording (log scale; at 0.80 both are zero).*

| Threshold | 0.30 | 0.40 | 0.50 | **0.56** | 0.65 | 0.70 | 0.75 | 0.80 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Sync Short detections | 13 378 | 4 442 | 3 729 | **3 482** | 3 084 | 2 652 | 597 | 0 |
| Decoded frames | 250 | 410 | 415 | **409** | 404 | 404 | 207 | 0 |

Three regions are visible:

* **0.40 to 0.70: a wide plateau.** The detections fall by 40 % (4 442 → 2 652), but the decoded frames stay between 404 and 415. The frames that are dropped are false alarms, not real frames: the real preambles give c[n] ≈ 0.75 and pass any threshold in this range. The default 0.56 sits in the middle of this plateau.
* **0.30: too low.** The detections triple (13 378) and the decoded frames **fall** to 250. More detections do not mean more frames: every false alarm keeps Sync Long busy for `sync_length` = 320 samples, and a real frame that starts during that time is lost.
* **0.75 and above: too high.** 0.75 = 48/64 is the theoretical maximum of c[n] with our normalisation, so only the frames where noise pushes c[n] slightly above it are detected (597 detections, 207 frames), and at 0.80 nothing is detected at all.

---

### 7. Troubleshooting

| Symptom | Probable cause | Fix |
| :--- | :--- | :--- |
| Nothing decodes, sync tags exist | File read with the wrong type (e.g. *short*), or wrong sample rate | Output Type complex, samp_rate 20e6 |
| GUI freezes, CPU at 100 % | No Throttle | Add Throttle at `samp_rate` |
| pcap keeps growing, same frames repeated | File Source Repeat = Yes | Repeat = No |
| Nothing decodes during the first second | Normal for this recording (Section 1) | Wait, or set the File Source Offset to 20 000 000 samples |
| No ACK/CTS/RTS in Wireshark | Parse MAC drops MPDUs < 20 bytes | Connect `decode` directly to `pcap` |
| Wireshark filter shows nothing | `0x20` is data; there are no decodable data frames here | Use `0x08` (beacons) or `wlan.fc.type == 1` |
| `cdig_80211a.pcap` not found | It is written to the folder where the flowgraph was run | Look there, or give the File Sink an absolute path |
| Error "No module named ieee802_11" or "foo" | gr-ieee802-11 / gr-foo not installed for the Python that GNU Radio uses | Rebuild with `-DPYTHON_EXECUTABLE=$(which python3)` matching GNU Radio |

---

### Files
* `Semana_06/demo_s6_mac_pipeline.grc` — weekly flowgraph (simulated transmitter).
* `Semana_06/demo_s6_mac_pipeline_file.grc` — the same receiver fed by `Sample3_20MHz_Channel100.bin` (Section 2).
* `Sample3_20MHz_Channel100.zip` — the recording (credits: Valentino Gonçalves).
* `grafico_pdr.py` — plots Figures 7 and 8 from our measured CSV files (`pdr.csv`, `threshold.csv`).

### Next Steps
* Connect Decode MAC directly to the Wireshark Connector and the socket in the weekly flowgraph, so the control frames also appear.
* Capture our own recording with the ADALM-Pluto (2.4 GHz, channel 6) and compare.
* [Master flowgraph](Master-Flowgraph): integrates all weeks.
