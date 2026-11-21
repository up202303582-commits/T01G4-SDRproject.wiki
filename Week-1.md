<html>
<body>
<!--StartFragment--><h1 dir="ltr">Week 1: Frame detection circuit</h1>

<p dir="ltr">This week the construction of the 802.11a receiver began, starting with the frame detection circuit. The work consisted of building, in GNU Radio Companion, the chain of blocks that the paper "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio" (Bloessl et al., SRIF 2013, Section 2.2) uses to detect the start of a frame, and of reproducing the graph of its Figure 2 in order to understand faithfully what each block does.</p>

<h2 dir="ltr">Objectives</h2>

<ul dir="ltr">
<li>Build the frame detection circuit of the paper and identify the blocks that compute the autocorrelation, the power and the normalised coefficient.</li>
<li>Obtain a graph like Figure 2 of the paper (the correlation coefficient c[n] during a frame) from a signal whose content is known.</li>
<li>Study the effect of the window length Nwin on that graph.</li>
</ul>

<h2 dir="ltr">Background used</h2>

<p dir="ltr"><stron
<img width="1417" height="774" alt="fig2_annotated" src="https://github.com/user-attachments/assets/8766ca91-8a44-4773-ae78-f6d114fd1e32" />
g>The signal.</strong> The receiver works at 20 Msps with a 64-point FFT. An OFDM symbol is 80 samples (16 of cyclic prefix and 64 of data). A frame starts with the <em>short training sequence</em> (STS): a pattern of 16 samples repeated 10 times, 160 samples in total (8 µs). It is followed by the long training sequence (LTS) and by the signal and data fields.</p>

<p dir="ltr">OFDM places the data symbols on orthogonal sub-carriers (spacing Δf = 1/T_OFDM = 20 MHz / 64 = 312.5 kHz) and generates the time signal with an IFFT, a cyclic prefix (guard interval) is prepended to each symbol. The STS is generated the same way, but only with sub-carriers that are multiples of 4 (k = 4m, indices ±4 … ±24). Then</p>

<p dir="ltr">x[n+16] = (1/64) Σ X[k] e^{j2πkn/64} · e^{j2π·4m·16/64} = x[n], because e^{j2πm} = 1,</p>

<p dir="ltr">i.e. a comb of sub-carriers spaced D apart gives a time signal with period N/D = 64/4 = 16 samples. This periodicity is what the detection circuit exploits.</p>

<p dir="ltr"><strong>Why detection is done in the time domain.</strong> The FFT can only be applied once the receiver knows where an OFDM symbol starts, so the first task is to find the start of the frame without it. The paper uses the autocorrelation of the STS instead of a matched filter because a matched filter would need 16 complex multiplications per input sample instead of one (footnote 3 of the paper); the matched filter is used later, when less data has to be processed.</p>

<h2 dir="ltr">Work done</h2>

<h3 dir="ltr">The detection circuit</h3>

<p dir="ltr">Since the STS repeats every 16 samples, s[n] is similar to s[n+16]. The circuit computes, over a sliding window of Nwin samples:</p>

<ul dir="ltr">
<li>autocorrelation with lag 16: a[n] = Σ conj(x[k−16]) · x[k]</li>
<li>power: p[n] = Σ |x[k]|² over the same window</li>
<li>normalised coefficient: <strong>c[n] = |a[n]| / p[n]</strong> (equations 1 to 3 of the paper)</li>
</ul>

<p dir="ltr">Inside the STS every product conj(x[k−16])·x[k] is ≈ |x|², a real positive number, so the terms add up coherently and c ≈ 1. In noise or data the phases are random, the terms cancel and c stays small. Normalising by the power makes c independent of the absolute signal level, so one threshold serves weak and strong frames.</p>


<ul dir="ltr">
<li>The plateau with both windows inside the STS has <strong>145 − Nwin</strong> samples; for Nwin ≥ 145 it no longer exists, because the window is larger than the STS.</li>
<li><strong>Small Nwin:</strong> fast response, but more noise outside the frame, hence more false alarms.</li>
<li><strong>Large Nwin:</strong> smoother curve with less noise, but the rise is slower and the plateau shorter, which delays the detection and shortens the window in which the threshold can be crossed.</li>
<li>Nwin = 48 is a compromise between the two, and is the value chosen in the paper.</li>
</ul>

<img width="708" height="456" alt="result_gnuradio_cn" src="https://github.com/user-attachments/assets/a380ac16-09eb-4e82-9813-df3ef15a75e4" />

<img width="1417" height="774" alt="fig2_annotated" src="https://github.com/user-attachments/assets/80da9419-ac86-49a4-b7f4-177ba621102f" />
<img width="1417" height="754" alt="fig2_tail_comparison" src="https://github.com/user-attachments/assets/24701a26-cda9-4980-a252-473072dcf4ae" />


<h2 dir="ltr">Limitations observed</h2>

<ul dir="ltr">
<li>The circuit only looks for the repetition of the STS: any signal with period 16 can trigger it.</li>
<li>The detection only produces a number c[n]; deciding that there is a frame needs a threshold and a minimum number of consecutive samples above it (three in the paper). That is the role of the next block, OFDM Sync Short (Week 2).</li>
<li>Per the paper, the number of samples passed on after detection is fixed, and a second frame arriving shortly after the first (for example a CTS after an RTS) is not detected.</li>
</ul>

<h2 dir="ltr">7. Files</h2>

<ul dir="ltr">
<li><code dir="ltr">files/gen_sts.py</code> generates both test signals and computes c[n] in numpy (a reference to compare with GNU Radio).</li>
<li><code dir="ltr">files/sts_test.cfile</code> STS followed by silence (760 complex float32 samples).</li>
<li><code dir="ltr">files/frame_test.cfile</code> STS followed by OFDM-like symbols (1400 samples).</li>
<li><code dir="ltr">files/wifi_detect.grc</code> the detection flowgraph. The <code dir="ltr">File Source</code> path is relative; if you get "can't open file", use the full path. To use the second signal, change the file name in the <code dir="ltr">File Source</code>.</li>
</ul>

<h2 dir="ltr">8. Next steps</h2>

<p dir="ltr">Week 2: the OFDM Sync Short block, the meaning of its thresholds, how changing them affects detection, and a case where the approach breaks.</p><!--EndFragment-->
</body>
</html>
