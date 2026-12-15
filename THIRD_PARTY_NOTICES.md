# Third-Party Notices & Colorimetry Attributions

**Campus Palette** is distributed under the [MIT License](LICENSE) with **zero runtime `npm` dependencies**.

Its build-time and interactive colorimetry tooling (`scripts/color-science.js`, `scripts/generate-explorer.js`, and `analysis/color_math.R`) implements the following published, standard, and permissively licensed color-science models from scratch:

## 1. OKLab & OKLCH Perceptual Color Space

- **Author:** Björn Ottosson (2020)
- **Reference:** *A perceptual color space for image processing* — <https://bottosson.github.io/posts/oklab/>
- **License:** Public Domain / MIT License
- **Usage:** Perceptual lightness (`L`), chroma (`C`), hue (`h`) synthesis, gamut mapping, perceptual mixing (`oklchMix`), and polarity-aware lightness difference (`oklabDeltaL`, `|ΔL|`).

## 2. WCAG 2.1 Relative Luminance & Contrast Ratio

- **Organization:** World Wide Web Consortium (W3C)
- **Reference:** *Web Content Accessibility Guidelines (WCAG) 2.1* — <https://www.w3.org/TR/WCAG21/>
- **Status:** W3C Recommendation (open technical standard)
- **Usage:** Relative luminance and AA (`≥ 4.5:1`) / AAA (`≥ 7.0:1`) contrast ratio verification across all 20 foreground/syntax roles and 16 ANSI terminal slots per theme.

## 3. CIEDE2000 (`ΔE₀₀`) Color-Difference Formula

- **Standard / Authors:** Commission Internationale de l'Éclairage (CIE); Gaurav Sharma, Wencheng Wu, and Edul N. Dalal (2005)
- **Reference:** *The CIEDE2000 color-difference formula: Implementation notes, supplementary test data, and mathematical observations*, *Color Research & Application* 30(1): 21–30 — <https://doi.org/10.1002/col.20070>
- **Status:** Published international colorimetry standard (`kL = kC = kH = 1`)
- **Usage:** Intra-theme syntax-role distinctness auditing (`ΔE₀₀ ≥ 8.5`), pairwise inter-campus similarity distances, Classical MDS projection, and nearest chromatic sibling recommendations.

## 4. Color Vision Deficiency (CVD) Simulation Matrices

- **Authors:** Gustavo M. Machado, Manuel M. Oliveira, and Leandro A. F. Fernandes (2009)
- **Reference:** *A Physiologically-based Model for Simulation of Color Vision Deficiency*, *IEEE Transactions on Visualization and Computer Graphics* 15(6): 1291–1298 — <https://doi.org/10.1109/TVCG.2009.113>
- **Status:** Published peer-reviewed physiological dichromacy model
- **Usage:** Full-severity protanopia, deuteranopia, and tritanopia linear-RGB simulation matrices for build-time syntax collision auditing and live Interactive Explorer previews.
