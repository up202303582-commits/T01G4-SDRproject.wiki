# Week 7: Decoding the Payload (Demodulation, De-interleaving, Descrambling)

The Frame Equalizer outputs 48 constellation decisions per OFDM symbol. This week traces how **WiFi Decode MAC** processes those symbols until the original payload is recovered (Section 2.8 of the paper; `lib/decode_mac.cc`, `lib/utils.cc`, and `lib/equalizer/ls.cc` in `gr-ieee802-11` `maint-3.10`).

## Objectives

- Identify the receiver processing stages implemented inside **OFDM Decode MAC**.
- Determine how many constellation symbols are demodulated at once, why the block buffers them this way, and how demodulation works internally.
- Explain the purpose of de-interleaving and locate its implementation in the source code.
- Describe how scrambling and descrambling work, and how the receiver synchronizes the descrambler without knowing the transmitter's initial state.

---

## 1. Internal Architecture of Decode MAC

```text
Frame Equalizer: 48 values per symbol
  └► buffer n_sym symbols ─► extract bits ─► de-interleave ─► de-puncture + Viterbi
       ─► descramble ─► CRC-32 check ─► PDU (MPDU without FCS)
```

| Receiver Stage | Implementation in Code | Input → Output |
| :--- | :--- | :--- |
| **Symbol-to-bit demapping** | Loop at the start of `decode()` | `n_sym` × 48 indices → `n_sym` × $N_{\text{CBPS}}$ bits |
| **De-interleaver** | `deinterleave()` | Bits in transmission order → bits in coded order |
| **De-puncturer & channel decoder** | `d_decoder.decode()` (Viterbi) | Coded bits → decoded data bits |
| **Descrambler** | `descramble()` | Scrambled bits → `SERVICE` + PSDU bytes |
| **Error detection** | CRC-32 check in `decode()` | PSDU → accept or drop frame |
| **Packetizer** | `message_port_pub()` | Validated bytes → PDU with metadata |

Frame length and Modulation and Coding Scheme (MCS) are not decoded here; the Frame Equalizer already extracts them from the `SIGNAL` field and forwards them via the `frame bytes` and `encoding` stream tags.

---

## 2. Digital Demodulation

Demodulation converts equalized complex samples back into bits. In `gr-ieee802-11`, this responsibility is split across two blocks:

**1. Constellation Decision in Frame Equalizer (`equalizer/ls.cc`):**

```cpp
symbols[c] = in[i] / d_H[i];                   // Equalized complex symbol
bits[c]    = mod->decision_maker(&symbols[c]); // Index of the closest constellation point
```

- **Input:** One complex sample per data subcarrier, divided by the estimated channel response $d\_H[i]$.
- **Output:** An integer index from $0$ to $2^{N_{\text{BPSC}}} - 1$. This is a **hard decision**—the Euclidean distance to the constellation point is discarded.

**2. Bit Extraction in Decode MAC (`decode_mac.cc`):**

```cpp
for (int i = 0; i < d_frame.n_sym * 48; i++)
    for (int k = 0; k < d_ofdm.n_bpsc; k++)
        d_rx_bits[i * d_ofdm.n_bpsc + k] = !!(d_rx_symbols[i] & (1 << k));
```

### Batch Size and Frame Buffering
Although the equalizer outputs 48 decisions per OFDM symbol, Decode MAC buffers all `n_sym` symbols and processes the **entire frame at once**:

$$n_{\text{sym}} = \left\lceil \frac{16 + 8 \cdot \text{PSDU} + 6}{N_{\text{DBPS}}} \right\rceil, \quad \text{where } \text{PSDU} = \text{payload} + 28\text{ bytes}$$

| Payload (B) | PSDU (B) | BPSK 1/2 | BPSK 3/4 | QPSK 1/2 | QPSK 3/4 | 16-QAM 1/2 | 16-QAM 3/4 | 64-QAM 2/3 | 64-QAM 3/4 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **10** | 38 | 14 | 10 | 7 | 5 | 4 | 3 | 2 | 2 |
| **100** | 128 | 44 | 30 | 22 | 15 | 11 | 8 | 6 | 5 |
| **500** | 528 | 177 | 118 | 89 | 59 | 45 | 30 | 23 | 20 |
| **1500** | 1528 | 511 | 341 | 256 | 171 | 128 | 86 | 64 | 57 |

- **Why buffer the whole frame?** While de-interleaving operates on a single OFDM symbol, the convolutional code and scrambler run continuously across the entire frame, and the Frame Check Sequence (FCS) can only be verified once all bytes are decoded.
- **Can this be changed?** Not through GNU Radio Companion parameters—it requires modifying the C++ source code. Demapping and de-interleaving could run symbol-by-symbol, and a Viterbi decoder with a sliding traceback window could emit bits incrementally. While this would reduce latency and memory footprint, it would require maintaining state across `work()` calls, and the frame still could not be released to higher layers until the trailing FCS passes.

---

## 3. De-interleaving

At the transmitter, coded bits within each OFDM symbol are permuted so that adjacent bits map onto non-adjacent subcarriers and alternate between more and less reliable bit positions in higher-order constellations. Consequently, a deep frequency-selective fade affecting neighboring subcarriers produces isolated bit errors rather than a contiguous burst—an error pattern the Viterbi decoder corrects far more effectively. The receiver reverses this mapping in `deinterleave()`:

```cpp
int s = std::max(d_ofdm.n_bpsc / 2, 1);
for (int j = 0; j < n_cbps; j++)
    first[j] = s * (j / s) + ((j + int(floor(16.0 * j / n_cbps))) % s);
for (int i = 0; i < n_cbps; i++)
    second[i] = 16 * i - (n_cbps - 1) * int(floor(16.0 * i / n_cbps));

// Map received bit k of each symbol back to its original coded position second[first[k]]
d_deinterleaved_bits[i * n_cbps + second[first[k]]] = d_rx_bits[i * n_cbps + k];
```

- **`first` permutation:** Reverses the bit-level rotation within individual subcarriers (active only when $s > 1$, i.e., 16-QAM and 64-QAM).
- **`second` permutation:** Reverses the 16-column block interleaver across subcarriers.

**Worked Example:**

| Metric | BPSK ($N_{\text{CBPS}} = 48$) | 16-QAM ($N_{\text{CBPS}} = 192$) |
| :--- | :--- | :--- |
| **Subcarriers carrying coded bits 0, 1, 2, 3** | 0, 3, 6, 9 | 0, 3, 6, 9 |
| **Coded positions after a burst on received bits 0–5** | 0, 1, 16, 17, 32, 33 | 0, 16, 32, 48, 64, 80 |

In 16-QAM, a 6-bit burst is spread out to 16-bit intervals. In BPSK, the shorter symbol length leaves the errors as three separated pairs.

---

## 4. Scrambling and Descrambling

- **Purpose:** Raw payloads frequently contain long runs of identical bits or repetitive byte patterns (such as our test payload filled with `0x41`), which cause high Peak-to-Average Power Ratio (PAPR) and distinct spectral lines. The transmitter XORs the data with a pseudo-random sequence generated by a 7-bit Linear Feedback Shift Register (LFSR) with polynomial $x^7 + x^4 + 1$. XORing with the identical sequence at the receiver restores the original data.
- **Synchronization Challenge:** The transmitter picks a pseudo-random initial seed for every frame without transmitting it in any header.
- **Self-Synchronizing Solution:** The `DATA` field begins with a 16-bit `SERVICE` field whose first 7 bits are fixed to `0` at the transmitter. Because $0 \oplus x = x$, the first 7 decoded bits arriving at the descrambler directly expose the scrambler's output sequence—which also corresponds to the exact internal state of the 7-bit shift register after those 7 shifts. The receiver loads those 7 bits into `state` and runs the LFSR forward:

```cpp
for (int i = 0; i < 7; i++)
    if (decoded_bits[i]) state |= 1 << (6 - i);

for (int i = 7; i < d_frame.psdu_size * 8 + 16; i++) {
    feedback = (!!(state & 64)) ^ (!!(state & 8));
    bit      = feedback ^ (decoded_bits[i] & 0x1);
    out_bytes[i / 8] |= bit << (i % 8);
    state    = ((state << 1) & 0x7e) | feedback;
}
```

**Worked Example** (assuming transmitter initial state `1011101`):

| Bit Range | Bits 0–6 | Bits 7–15 |
| :--- | :--- | :--- |
| **`SERVICE` before scrambling** | `0000000` | `000000000` |
| **Received (scrambled)** | `0110110` | `000011001` |
| **After descrambling** | `0000000` | `000000000` |

After 7 shifts, the register holds `0110110` rather than the initial `1011101`, meaning the receiver never needs to recover the original seed. (The reference paper achieves the same result via a 128-entry lookup table.)

> **Sensitivity Note:** Because the descrambler relies entirely on the first 7 bits of the `SERVICE` field, a single bit error in those 7 bits corrupts the descrambling sequence for the entire frame and causes the CRC-32 check to fail.

---

## 5. Frame Check and Output

- **CRC-32 Validation:** Decode MAC computes a CRC-32 over the PSDU (excluding the 16-bit `SERVICE` field). A valid frame including its 4-byte FCS yields the magic residue `0x2144DF1C`; otherwise, the block logs `checksum wrong -- dropping` (when Debug is enabled) and discards the frame.
- **PDU Format:** The emitted PDU contains the MAC Protocol Data Unit (MPDU) **stripped of its 4 FCS bytes**.
- **Short-Frame Preservation:** In our flowgraph, Decode MAC connects directly to the Wireshark Connector, ensuring frames shorter than 20 bytes are captured in the `.pcap` file rather than filtered out by Parse MAC (see [Week 6](Week-6#5-where-frames-are-lost)).

---

## 6. Weekly Flowgraph

`demo_s7_decode_payload.grc` implements the simulated transmitter and AWGN channel feeding into the receiver chain built in previous weeks:

| Parameter / Connection | Configuration | Purpose |
| :--- | :--- | :--- |
| `encoding`, `noise` | GUI Chooser / Slider | Adjust MCS and AWGN noise amplitude in real time |
| `payload_len` | Static variable (default `10`) | Sets frame payload size in bytes |
| `interval` | `500 ms` | Keeps console output readable |
| TX `Min Output Buffer` | Enlarged (Mapper through Packet Pad) | Ensures long frames fit within a single buffer (see [Week 5](Week-5#7-the-weekly-flowgraph)) |
| Decode MAC → Wireshark Connector | Direct connection | Captures all CRC-valid frames into the `.pcap` file |
| Parse MAC | `Debug` enabled | Prints decoded MAC headers and ASCII payloads to console |

---

## 7. Troubleshooting

| Symptom | Cause & Resolution |
| :--- | :--- |
| **GUI freezes when changing payload size** | `payload_len` is configured as a static variable; stop the flowgraph, update the value, and run again. |
| **`Buffer too small for min_noutput_items`** | Increase `Min Output Buffer` on the transmitter blocks. |
| **No payload printed in console** | Enable `Debug` on the **WiFi Parse MAC** block. |
| **No `symbols:` line in console** | Enable `Log` on the **WiFi Decode MAC** block. |
| **Console lags heavily with long frames** | Increase `interval` or disable `Debug` on **WiFi Parse MAC**. |

---

## 8. Critical Analysis

**Strengths**
- The entire post-equalization receiver pipeline is compact and easy to trace across three concise C++ functions.
- Self-synchronizing descrambling recovers the LFSR state cleanly without protocol overhead.

**Limitations**
- **Hard-decision decoding:** The equalizer discards soft reliability metrics before passing indices to the Viterbi decoder; soft-decision decoding typically provides ~2 dB of coding gain.
- **Monolithic block design:** Because Decode MAC encapsulates demapping, de-interleaving, decoding, and descrambling inside a single block, intermediate signals cannot be probed or swapped directly in GRC.
- **Unprotected scrambler seed:** The first 7 bits of `SERVICE` have no extra protection beyond the convolutional code; any residual error there ruins the entire frame.
- **Flat AWGN channel:** The simulated channel lacks frequency-selective fading, so it does not demonstrate the real-world resilience gained from frequency interleaving.
