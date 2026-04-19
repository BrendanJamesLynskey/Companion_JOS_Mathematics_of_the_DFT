# Companion to *Mathematics of the Discrete Fourier Transform* by Julius O. Smith III

An interactive, animated companion to Julius O. Smith III's free online textbook
[*Mathematics of the Discrete Fourier Transform (with Audio Applications)*](https://ccrma.stanford.edu/~jos/mdft/)
&mdash; complex numbers, Euler's identity, decibels, sinusoids &amp; phasors,
geometric signal theory, the DFT derivation, the Fourier theorems, and the FFT.

**[&rarr; View the Live Guide](https://brendanjameslynskey.github.io/Companion_JOS_Mathematics_of_the_DFT/)**

---

## What's Inside

Eleven chapters walk through the mathematics of the DFT as Smith presents it,
with real-time interactive visualisations and browser audio playback throughout.

### 1 &middot; Prologue &mdash; Why This Book
Short orientation; the JOS convention ($e^{-j 2\pi k n / N}$ for the forward
transform, $1/N$ on the inverse) used consistently throughout; and a direct
pointer to the live MDFT text at CCRMA.

### 2 &middot; Complex Numbers &mdash; The Plane Beneath the DFT
Historical timeline from Bombelli (1572) through Wessel, Argand, and Gauss.
Click-to-drop complex plane with live overlays of $\bar{z}$, $1/z$, $z^2$ and
the unit circle. $|z|$ and $\arg z$ read out numerically as you drag.

### 3 &middot; Euler's Identity &mdash; Three Routes to $e^{j\theta}$
Series, ODE, and geometric proofs. Interactive $\theta$-sweep tracing the
unit circle in parallel with the partial Taylor sum; a convergence meter
showing $|e^{j\theta} - S_M(\theta)|$ on a log scale as you change $M$.

### 4 &middot; Logarithms and Decibels
Voltage vs power forms; the 20-log and 10-log decibel conventions. Interactive
converter with a log-log plot, a table of named reference points (&minus;3 dB
corner, +6 dB doubling, +96 dB of a 16-bit CD).

### 5 &middot; Sinusoids and Phasors
The counter-rotating-phasor picture of a real cosine. Four synchronised panels
showing Re, Im, $|\cdot|$, and $\arg$ of $A e^{j(2\pi f t + \phi)}$; audio
playback of the corresponding 440 Hz real cosine.

### 6 &middot; Geometric Signal Theory
Signals as vectors in $\mathbb{C}^N$, the inner product and its geometric
meaning. Three-panel projection explorer: scrub the bin index $k$ and watch
a running inner product $\sum x(n) \overline{s_k(n)}$ spiral out on the
complex plane to its final value $X(k)$.

### 7 &middot; Deriving the DFT
Full derivation of the inverse DFT from orthogonality. A head-to-tail sum
widget verifies $\sum_n e^{j 2\pi (k-l) n / N} = N\,\delta_{k,l}$ by closing
into a polygon whenever $k \ne l$ (mod $N$). Gallery of all 16 basis vectors
for $N = 16$.

### 8 &middot; Fourier Theorems
Linearity, circular shift ($\leftrightarrow$ phase rotation), convolution
$\leftrightarrow$ multiplication, and Parseval's energy identity. Click-to-demo
widget cycles through each with a time-domain panel and matching dB-scale
spectrum, with live energy readouts confirming Parseval.

### 9 &middot; The Fast Fourier Transform
History from Gauss (1805), Runge (1903), Danielson &amp; Lanczos (1942),
Cooley &amp; Tukey (1965), to Heideman&ndash;Johnson&ndash;Burrus (1984).
Derivation of the decimation-in-time identity. Radix-2 butterfly diagram for
$N = 8$ with twiddle-factor labels. $N^2$ vs $N \log N$ complexity plot with
a speedup readout.

### 10 &middot; Applications &mdash; The DFT on Real Audio
Spectrum analyser of a synthesised C major chord with playable Web-Audio
output and three timbre presets. Zero-padding vs true resolution A/B showing
how extra FFT length interpolates but does not resolve. Circular vs linear
convolution comparator with the time-aliased wrap-around visibly highlighted.

### 11 &middot; Legacy and Continuing Impact
MDFT's pedagogical downstream, cross-links to every sibling repo (the four
JOS companions and the sound-transforms family), and a ~15-entry
bibliography.

---

## Technical Details

* **Zero dependencies.** No npm, no bundler, no external libraries. All
  rendering uses the HTML Canvas API. Audio uses the Web Audio API. Math
  typesetting uses KaTeX via jsdelivr &mdash; the only third-party asset.
* **All maths computed in real time.** Every DFT, complex-plane overlay,
  Taylor partial sum, orthogonality polygon, butterfly diagram, convolution,
  and spectrum is calculated live in the browser with a hand-written radix-2
  FFT.
* **Audio playback.** Every synthesised sound can be listened to via the
  Web Audio API &mdash; generated on demand, not pre-recorded.
* **Responsive.** Canvases scale with DPR for sharp rendering on Retina/HiDPI
  displays; controls wrap for mobile.
* **Single file.** Everything lives in `index.html`.

### What's computed where

| Visualisation | Algorithm | Notes |
|---|---|---|
| Hero animation | Roots of unity orbiting with varying $N$ | Slowly varying $N$ in $[4,14]$ |
| Complex plane drop | Direct $\bar{z}$, $1/z = \bar{z}/|z|^2$, $z^2 = a^2-b^2 + j2ab$ | Drag or click |
| Euler sweep | Running Taylor partial sum $\sum (j\theta)^n/n!$ | log-scale convergence meter |
| dB converter | $r = 10^{dB/k}$ with $k\in\{10,20\}$ | Log-log plot |
| Phasor panels | Direct $A\cos(\omega t + \phi)$, etc. | 4-panel synchronised view |
| Basis projection | Running inner product traced on complex plane | User scrubs bin $k$ |
| Orthogonality check | Head-to-tail $N$-sided polygon of unit phasors | Resultant drawn in orange |
| Basis gallery | 4&times;4 stem plots for $N=16$ | All 16 basis vectors |
| Fourier theorems | Direct DFT + parameter-driven signals | Live Parseval readout |
| Butterfly diagram | Hand-drawn radix-2 DIT for $N=8$ | Bit-reversed input, twiddle labels |
| Complexity plot | $N \log_2 N$ vs $N^2$ on log-log axes | Speedup readout |
| Chord spectrum | Hann-windowed DFT of synthesised C-major | 3 timbre presets |
| Zero-padding A/B | FFT of $L$-length signal into $\{1,4,16\}L$ bins | Shows interpolation only |
| Circular vs linear conv | Direct convolution, both modes | Highlights aliased wrap-around |
| Audio synthesis | Web Audio API buffer playback | All sounds generated algorithmically |

---

## Key References

1. Smith, J. O. III (2007). *Mathematics of the Discrete Fourier Transform (with Audio Applications)*, 2nd ed. W3K Publishing. Online at [ccrma.stanford.edu/~jos/mdft/](https://ccrma.stanford.edu/~jos/mdft/).
2. Cooley, J. W. &amp; Tukey, J. W. (1965). *An Algorithm for the Machine Calculation of Complex Fourier Series.* Math. Comp., 19(90), 297&ndash;301.
3. Heideman, M. T., Johnson, D. H. &amp; Burrus, C. S. (1984). *Gauss and the History of the Fast Fourier Transform.* IEEE ASSP Magazine, 1(4), 14&ndash;21.
4. Gauss, C. F. (1866, posthumous). *Theoria Interpolationis Methodo Nova Tractata.* Werke, Band 3.
5. Runge, C. (1903). *&Uuml;ber die Zerlegung empirisch gegebener periodischer Funktionen in Sinuswellen.* Z. Math. Phys., 48.
6. Danielson, G. C. &amp; Lanczos, C. (1942). *Some Improvements in Practical Fourier Analysis and Their Application to X-ray Scattering from Liquids.* J. Franklin Inst., 233.
7. Fourier, J. B. J. (1822). *Th&eacute;orie analytique de la chaleur.* Firmin Didot.
8. Bombelli, R. (1572). *L'Algebra.* Giovanni Rossi, Bologna.
9. Wessel, C. (1799). *Om directionens analytiske betegning.*
10. Oppenheim, A. V. &amp; Schafer, R. W. (2010). *Discrete-Time Signal Processing*, 3rd ed. Pearson.
11. Smith, S. W. (1997). *The Scientist and Engineer's Guide to Digital Signal Processing.* California Technical Publishing.
12. Van Loan, C. (1992). *Computational Frameworks for the Fast Fourier Transform.* SIAM.

---

## Related Guides

### Sibling JOS companions (books 2&ndash;4 of the series)

* [Companion to *Introduction to Digital Filters*](https://github.com/BrendanJamesLynskey/Companion_JOS_Introduction_to_Digital_Filters) &mdash; IIR/FIR design, z-transforms, filter structures.
* [Companion to *Spectral Audio Signal Processing*](https://github.com/BrendanJamesLynskey/Companion_JOS_Spectral_Audio_Signal_Processing) &mdash; windows, STFT, phase vocoding, sinusoidal modelling.
* [Companion to *Physical Audio Signal Processing*](https://github.com/BrendanJamesLynskey/Companion_JOS_Physical_Audio_Signal_Processing) &mdash; waveguide synthesis, strings, winds.
* [Companion to *Audio Signal Processing in Faust*](https://github.com/BrendanJamesLynskey/Companion_JOS_Audio_Signal_Processing_in_Faust) &mdash; realising JOS DSP in the Faust language.

### Transform-family guides

* [STFT for Sound](https://github.com/BrendanJamesLynskey/STFT_for_Sound) &mdash; Short-Time Fourier Transform, phase vocoder, Griffin&ndash;Lim.
* [Constant-Q Transform for Sound](https://github.com/BrendanJamesLynskey/Constant_Q_Transform_for_Sound) &mdash; Brown &amp; Puckette's log-frequency spectrum.
* [MFCC for Sound](https://github.com/BrendanJamesLynskey/MFCC_for_Sound) &mdash; mel-frequency cepstrum.
* [MDCT for Sound](https://github.com/BrendanJamesLynskey/MDCT_for_Sound) &mdash; the transform inside MP3/AAC/Opus.
* [Wavelets for Sound](https://github.com/BrendanJamesLynskey/Wavelets_for_Sound) &mdash; Kronland-Martinet, Grossmann, Morlet.
* [Sound Transforms &mdash; History and Practical Guide](https://github.com/BrendanJamesLynskey/Sound_Transforms_History) &mdash; meta-overview.
* [Kramers&ndash;Kronig Relations](https://github.com/BrendanJamesLynskey/Kramers_Kronig_Relations) &mdash; causality, analytic signals, the Hilbert transform.

---

## License

MIT &mdash; use it however you like. Attribution appreciated but not required.
