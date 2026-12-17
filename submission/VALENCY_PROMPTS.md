# Using Valency MCP for the literature grounding (no install needed)

Where: claude.ai (web) or ChatGPT, with Valency connected per https://docs.valency.io/guides/claude/ (or /guides/chatgpt/). Verify first with:
`Use Valency to list the sources it can search.`

For each prompt below: paste it into a NEW chat, then copy the whole answer (including the paper titles, authors, years and DOIs/links) back into this session. I will only keep a reference if it comes with a title and a DOI/link, and I will say in each summary exactly which claim a source supports. If Valency returns nothing relevant, say so; do not keep a reference the tool did not return.

Always add to the end of each prompt: "Cite only papers that Valency returned, with title, authors, year and DOI or link. If a claim is not supported by what you found, say so."

## 3.9 physics audit (most valuable: supports F1)
1. `Use Valency to find the standard parametrisations of electron scattering factors for neutral atoms (Peng 1996 / Peng-Ren-Dudarev-Whelan, Lobato and Van Dyck 2014, Kirkland) and papers that tabulate the electron scattering factor at zero angle for C, O, Si, Ti, Sr and Au. Which paper gives f_e(0) for Si and Au?`
2. `Use Valency to find sources for the two-beam extinction distance of Au 111, Au 200, Si 111 and SrTiO3 100 at 200 kV, and for the relation xi = pi*Vc/(lambda*|F|). Give published values in nm.`
3. `Use Valency to find sources on kinematically forbidden reflections (110, 310) in fcc gold or silicon [001] electron diffraction, and when they appear in finite or defective particles.`
4. `Use Valency to find sources showing that HAADF-STEM intensity of SrTiO3 [001] increases with specimen thickness (atom counting, thickness quantification).`

## 2.1 ferroelectric domain dynamics
5. `Use Valency to find papers on PFM hysteresis loops that look inverted or counter-clockwise because of electrostatic contributions, charge injection or surface potential, and how to distinguish them from true ferroelectric switching.`
6. `Use Valency to find papers on time-dependent relaxation of ferroelectric/ferroelastic domain walls in PZT ceramics studied by PFM, including stretched-exponential relaxation and creep-law motion.`
7. `Use Valency to find papers on ferroelastic twin or domain periods of about 200-300 nm in PZT or similar ceramics, and on pinning of domain walls by grain boundaries.`

## 1.22 correlative microscopy
8. `Use Valency to find papers on shape-from-shading or surface height reconstruction from four-quadrant backscattered electron detectors and its comparison with AFM, including its accuracy limits for features below 10 nm.`
9. `Use Valency to find papers on registration of SEM and AFM images, and on backscatter contrast between Cu and Zn in brass.`

## 3.19 know when to stop
10. `Use Valency to find papers on measuring carbide area fraction in high-chromium cast iron by SEM image segmentation, and on how SE versus BSE contrast and dwell time affect it.`
11. `Use Valency to find papers on the HCCI SEM dataset (Bachmann, Stiefel, Mueller, Muecklich) and on uncertainty or selective prediction for microstructure segmentation under specimen shift.`

## 1.9 and 3.7 (TEM)
12. `Use Valency to find papers on estimating defocus and astigmatism from Thon rings / CTF fitting (for example CTFFIND4 and Gctf), including the effect of the envelope function.`
13. `Use Valency to find sources for the TEM focal spread formula Delta = Cc*sqrt((dE/E)^2 + (dV/V)^2 + (2 dI/I)^2) and for the statement that energy spread and chromatic aberration cannot be separated from the temporal-coherence envelope alone.`

## 3.8 and 1.10
14. `Use Valency to find papers on automated aberration measurement and correction from Ronchigrams in STEM.`
15. `Use Valency to find papers on distinguishing beam damage, instrument drift and specimen change in time series of electron microscopy images.`

## How I will use the answers (and how to describe it honestly)
- Each summary gets a short "Literature grounding" section: one line per source, stating which of my claims it supports, contradicts or does not address.
- Where a source disagrees with a finding (for example a published f_e or extinction distance that matches the twin better than my reference), the finding is revised, not hidden.
- The main `README.md` gets one sentence on how Valency was used (which questions, how many sources kept). Say only what happened. The prize is judged on how well Valency helped the project.
