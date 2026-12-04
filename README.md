# NMR exchange simulator

[![DOI](https://zenodo.org/badge/github/1476153143.svg)](https://doi.org/10.5281/zenodo.24815137)

A one-page simulator for teaching slow, intermediate and fast exchange in
host–guest NMR titrations.

**Open it:** https://masson-group-ohiouniversity.github.io/nmr-exchange-simulator/

It runs in any browser, on a phone or a computer, with nothing to install.
To use it offline, download `index.html` and open it.

## What it shows

- A titration of H + G ⇌ HG as stacked spectra, with one singlet for the host
  and one for the guest. Either species can be the titrant.
- A slider for the forward rate constant *k*: slow exchange at the left end,
  coalescence in the middle, fast exchange at the right end. The scale shows
  ΔG‡ in kcal/mol above and *k* in M⁻¹ s⁻¹ below.
- A slider for the binding constant *K*, with ΔG° above and log *K* below.
- An energy profile of H + G → HG that follows both sliders.
- Free H in blue, free G in red and the bound signals in green, each with a dot
  in the colour of its molecule. Once free and bound average into one signal,
  that signal keeps the colour of its molecule.

## The model

- Concentrations of H, G and HG at each titration point come from the 1:1
  binding equilibrium.
- Each signal is the two-site exchange lineshape (Bloch–McConnell) between its
  free and bound states. The free → bound rate is *k* × [partner] and the
  bound → free rate is *k* / *K*. The natural linewidth is 3 Hz.
- ΔG‡ is the Eyring free energy of activation of the forward step and
  ΔG° = −*RT* ln *K*, both at 25 °C with a 1 M standard state.
- The rate scale spans 3.5 decades on either side of the rate constant at which
  the signals coalesce, so it moves with *K*, the concentrations, the chemical
  shifts and the spectrometer frequency. The slider stops where ΔG‡ would fall
  below zero.

## How to cite

If you use the simulator in teaching or in published work, please cite it:

Masson, E. *NMR exchange simulator*, version 1.0.0; Zenodo, 2026.
https://doi.org/10.5281/zenodo.24815138

The "Cite this repository" button on the GitHub page gives the reference.

## License

MIT, see `LICENSE`.
