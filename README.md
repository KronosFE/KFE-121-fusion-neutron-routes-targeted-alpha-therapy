# KFE-121: Fusion-Neutron Routes to Targeted Alpha-Therapy Precursors (Ac-225 and Ra-223)

- **Paper:** [10.5281/zenodo.24613596](https://doi.org/10.5281/zenodo.24613596)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> Targeted alpha therapy delivers short-range, high-LET alpha particles to cancer cells, and its two clinical precursors, actinium-225 and radium-223, are in chronic short supply, actinium-225 drawn from a finite legacy thorium-229 stock and radium-223 from a reactor-fed generator. This original record sets out, on established public nuclear data, how the Hyperion breeder, a compact spherical tokamak whose mission is tritium breeding and which is first a bright 14.1 MeV neutron source, bears on both. At the public canon design point it runs a fusion power of 85.04 MW at a gain of 3.076, and about 0.800 of that power (67.79 MW) leaves as DT neutrons, an order of 3e19 neutrons per second. The central observation is a spectrum fork on a single radium-226 feedstock. Under fast neutrons, 226Ra(n,2n)225Ra, a reaction with a threshold near 6.4 MeV and a broad cross-section maximum of order 2 b between 9 and 13 MeV, makes radium-225 (14.9 d) that decays to actinium-225 (9.92 d), a channel thermal reactors cannot reach. Under thermal neutrons, the same radium-226 captures, 226Ra(n,gamma)227Ra at 12.8 b, feeding the 227Ac/227Th/223Ra generator that supplies radium-223 (11.43 d). One feedstock, two therapeutic alpha emitters, the neutron spectrum choosing the product. Each precursor decays through a cascade of four net alpha particles and is in clinical use, actinium-225 as actinium-225 PSMA-617 for prostate cancer and radium-223 as radium-223 dichloride for bone metastases. A conceptual order-of-magnitude saturation activity from A = N sigma phi is of order 400 GBq per gram of radium-226 at a fast flux of order 1e14, clearly labelled as an estimate and not a measured yield or plant capacity. The honest limit is the actinium-227 isotopic impurity co-made by capture, which a hard 14 MeV spectrum suppresses but does not remove, together with the demands of radium targetry. All nuclear data are cited to the ENDF/B, TENDL-2021 and JENDL-4.0 evaluations, the IAEA libraries, and the NNDC and DDEP decay data. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; precursor production is a co-product of its neutron economy. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`fusion-neutron-routes-to-targeted-alpha-therapy-precursors-ac.pdf`](fusion-neutron-routes-to-targeted-alpha-therapy-precursors-ac.pdf) | The paper, print-clean PDF |
| [`fusion-neutron-routes-to-targeted-alpha-therapy-precursors-ac.html`](fusion-neutron-routes-to-targeted-alpha-therapy-precursors-ac.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-121%20%E2%80%94%20fusion-neutron-routes-targeted-alpha-therapy-ac-225-ra-223/fusion-neutron-routes-to-targeted-alpha-therapy-precursors-ac.html)) |
| [`KFE-121_package/`](KFE-121_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-121_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-121_LICENSE-DATA`](KFE-121_package/KFE-121_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-121_package
sh KFE-121_verify.sh       # check every file against its SHA-256 checksum
sh KFE-121_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-121_REPRODUCE.md`](KFE-121_package/KFE-121_REPRODUCE.md).
Provenance and validation: [`KFE-121_PROVENANCE.md`](KFE-121_package/KFE-121_PROVENANCE.md).
Field definitions: [`KFE-121_DATA_DICTIONARY.md`](KFE-121_package/KFE-121_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Fusion-Neutron Routes to Targeted Alpha-Therapy Precursors (Ac-225 and Ra-223)*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24613596

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
