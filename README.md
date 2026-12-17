# Optics and Lasers: interactive apps

[![DOI](https://zenodo.org/badge/github/1499662976.svg)](https://doi.org/10.5281/zenodo.25330748)

Small browser simulations for teaching optics and lasers, made by **Gonçalo Figueira** for the course *Optics and Lasers* (MSc in Engineering Physics, Técnico Lisboa). Each app is a single self-contained HTML file: no installation, no build step, no server. They run on laptops and phones. Notation and sign conventions follow Saleh & Teich, *Fundamentals of Photonics* (fields written as e^{+iωt}, propagation factor e^{−iβz}). Developed with Claude (Anthropic); content and physics checked by the author.

**Live site:** https://goncalofigueira.github.io/optics-lasers-apps/

## The apps

| App | Topic | Worksheet |
|---|---|---|
| [Prism Bench](apps/prism-bench/) | Refraction and dispersion in a prism, measured n(λ) for eleven materials | — |
| [Dispersion Diagram Explorer](apps/dispersion-diagram-explorer/) | β(ω) of real glasses: phase velocity, group velocity, GVD | yes |
| [Spectral Phase Lab](apps/spectral-phase-lab/) | Frequency components and their sum under a spectral phase ψ(ω) | yes |
| [Anatomy of a laser pulse](apps/anatomy-of-a-laser-pulse/) | Field, spectrum and spectrogram; chirp | yes |
| [Pulse propagation in a material](apps/pulse-propagation-dispersion/) | Broadening and chirp of a Gaussian pulse in glass | yes |
| [Pumping two levels](apps/two-level-pumping/) | Rate equations and population inversion | yes |
| [Laser amplifier](apps/laser-amplifier/) | Small-signal gain and saturation | yes |
| [Laser oscillator](apps/laser-oscillator/) | Threshold, gain clamping and output coupling | yes |
| [Resonator mode explorer](apps/resonator-mode-explorer/) | Resonator stability and Gaussian modes | yes |

## Using and changing them

- **In class:** open the live link, or download a single `index.html` and open it in any browser (an internet connection is only needed for the web fonts).
- **Editing:** each app is one HTML file with its CSS and JavaScript inline. The physics sits in a few clearly named functions near the top of the script (material data, Sellmeier coefficients, model parameters), so changing a material, a range or a label does not require touching the drawing code.
- **Contributing:** issues and pull requests are welcome, especially corrections, translations and new worksheets.

## Licence

- Code: [MIT](LICENSE).
- Texts and worksheets inside the apps: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## How to cite
Figueira, G. (2026). *Optics and Lasers: interactive apps*. Zenodo. https://doi.org/10.5281/zenodo.25330748
