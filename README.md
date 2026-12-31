# Two transiting planet candidates from TESS images

**Ori Shabtay**, independent researcher. Data release 1.1, 31 December 2026. First released on 30 December 2026.

Archived on Zenodo: [doi.org/10.5281/zenodo.25792629](https://doi.org/10.5281/zenodo.25792629), which always leads to the newest version.

These are the results of an independent search of public TESS images. **Both objects are candidates. Neither is a confirmed or validated planet, because no mass has been measured.** Nothing here has been peer reviewed. A paper with the full account is in preparation.

**Names:** TIC 249236416 and TIC 189531638 are the stars. TIC 249236416.01 and TIC 189531638.01 are the candidates that orbit them. The ending .01 is our own label, not an official number.

![Transits of both candidates](figures/fig1-transits.png)

*Both stars folded on their periods: (a) TIC 189531638 and (b) TIC 249236416. Blue: TESS, averaged. Orange: single Gaia visits. Black: transit model. Error bars are 68 % ranges.*

## Results

| | TIC 249236416.01 | TIC 189531638.01 |
|---|---|---|
| Kind | Warm Jupiter candidate of an orange dwarf | Hot super-Earth candidate of a red dwarf |
| Star | TIC 249236416 | TIC 189531638 |
| Star in Gaia DR4 | 4214863686344381056 | 5633973485684009344 |
| Period (days) | 10.171534 ± 0.000021 | 2.896139 ± 0.000004 |
| Mid-transit (BJD, TDB) | 2459916.4062 ± 0.0021 | 2459954.7739 ± 0.0014 |
| Radius | 0.95 ± 0.05 Jupiter | 1.61 ± 0.09 Earth |
| Depth at mid-transit | 1.47 ± 0.08 % | 0.188 ± 0.017 % |
| Duration (hours) | 3.02 ± 0.10 | 1.38 ± 0.05 |
| Star: radius, mass (Sun = 1) | 0.827 ± 0.034, 0.85 ± 0.05 | 0.366 ± 0.011, 0.353 ± 0.009 |
| Distance (parsec) | 386 ± 4 | 49.66 ± 0.06 |

All values are in `candidates.csv`. Errors are 68 % ranges.

## What is new, and what is not

- **TIC 249236416.01:** to our knowledge, no earlier public report gives the period of 10.17 days. The star itself was listed before, as Gaia-TROI-01058 with a period of 0.8594 days ([Binnenfeld et al. 2026](https://arxiv.org/abs/2612.03385)), and a TESS study of the Gaia candidates lists it as not seen by TESS ([Daniel 2026](https://doi.org/10.5281/zenodo.25209740)). That Gaia's list contains wrong periods is known. Two related records have restricted files that we could not read: [Cao et al. 2026](https://zenodo.org/records/25667656) and [Mitra & Cao 2026](https://zenodo.org/records/25738433).
- **TIC 189531638.01:** the signal is **not** new. [eumemic/exoplanets](https://github.com/eumemic/exoplanets) reported it on 8 October 2026 and rejected it, because its transits seemed uneven. In our tests the depth is constant, and we propose that it be considered a candidate.
- The searches for earlier reports were last repeated on 30 December 2026.

## How it was done

1. **Light curves.** Public TESS light curves were averaged with our own photometry of the full-frame images. A model of all neighbours in Gaia gives the share of the light that belongs to the target, and depths are measured against that light.
2. **Search.** At every time and duration, a smooth baseline and the depth of a transit are solved for together, so the light curve is never flattened. The single depths are then combined for every period.
3. **How the signals were found.** Neither is the product of a blind survey. TIC 189531638 was one of 120 red dwarfs chosen for calibration. The signal of TIC 249236416 became clear in a development run, after a blind comparison had been opened.
4. **Fit.** Transit model of Mandel & Agol with `batman` and `emcee`, a circular orbit, and the density of the star as a prior. For TIC 249236416 the period comes from TESS and 77 Gaia visits together.

## Tests

| Test | TIC 249236416.01 | TIC 189531638.01 |
|---|---|---|
| Signal at the fixed period and time | 11.4 times its error | 9.8 times its error |
| Strongest signal at any other phase | 3.6 | 3.6 |
| 24 comparison stars at the same times | no dip | no dip |
| 56 ways to process the images | dip in all | dip in all |
| Equal depth in all sectors | yes, differ by 1.2 times the error | yes, chance 0.59 |
| Search with independent software (TLS) | strongest at 10.1717 days | strongest at 2.89613 days |
| Second telescope | Gaia: 1.35 ± 0.11 %. ZTF: 0.98 ± 0.32 %, from 8 measurements | too shallow |
| ATLAS, rules fixed beforehand | 0.53 ± 0.45 %, too noisy for a verdict | not tested |
| False-positive probability (TRICERATOPS) | 0.040 to 0.063 | 0.018 to 0.029 |

The false-positive probabilities presume that the dip is real, and they do not count brown dwarfs. The threshold for validation is 0.015, so neither candidate is validated.

## Main doubts

- **TIC 249236416.01** can be a brown dwarf or a very small star. Gaia's velocities only limit it to less than about 110 Jupiter masses. It rests on four TESS transits and three Gaia visits. Spectra would decide.
- **TIC 189531638.01:** a background giant star lies 5.7 arcseconds from the red dwarf. The giant itself cannot be the host, but a faint eclipsing pair near the line of sight is not excluded. A blind search of the older half of the data alone does not find the signal. A sharper ground-based telescope would decide.
- Neither star has a spectrum or a high-resolution image.

## Files

| File | Content |
|---|---|
| `candidates.csv` | All values with their errors |
| `id-card-TIC….png` | One-page summary of each candidate. The planet pictures are illustrations |
| `light-curves/` | The TESS light curves used in the fits, in 10-minute steps, not flattened |
| `fits/` | Results of the transit fits. Three numbers are the 16th, 50th and 84th percentile |
| `figures/` | 1 transits; 2 period search with TLS; 3 depth and time in every sector of TIC 189531638; 4 TESS images with Gaia neighbours; 5 comparison with known planets; 6 light curve of TIC 249236416 |
| `prediction-TESS-sectors-112-113.md` | A test of TIC 189531638 on data that were not public when it was written on 29 December 2026. SHA-256 `2aec0639309407c9d2ef8636d8100e244d67441b62162ed6df04b6153dcbb342` |
| `prediction-TESS-sector-112.md` | A second, separate test of TIC 189531638, with other photometry, on sector 112 alone. It was added here on 30 December 2026, before the images were public. The two rules stand separately, and we will report both results, also if they disagree. SHA-256 `809b039e128c0fbbb3a777fb7c90432733c95dfdca266849f73e3f5fe04392f1` |
| `date-stamp/` | Statement of 30 December 2026 with its OpenTimestamps proof. The files that it names include a draft of the paper, which is not published here. Also a proof for `prediction-TESS-sector-112.md`. The statement is in Bitcoin block 982296 and the prediction in block 982311 |

## Changes in version 1.1

- The candidates are now called TIC 249236416.01 and TIC 189531638.01, on the ID cards, in the title, the tables and figure 5. No measured value has changed.
- The date stamps are now confirmed in Bitcoin.
- `prediction-TESS-sector-112.md` and its date stamp are new in the Zenodo record. They have been on GitHub since 30 December 2026.
- Version 1.0 stays available: [doi.org/10.5281/zenodo.25792630](https://doi.org/10.5281/zenodo.25792630).

## How to cite

Shabtay, O. (2026). Two transiting planet candidates from TESS images: TIC 249236416.01 (10.17 days) and TIC 189531638.01 (2.90 days) (Version 1.1) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25792629

## Use of AI tools

AI tools (Claude, Anthropic) were used to write and run the analysis programs, to search archives and literature, to interpret the results, and to draft the text and figures of this release. All measurements come from public observations. The author directed the study, set its aims and rules, decided what is reported, and takes responsibility for the content.

## Data sources and licence

TESS data come from the Mikulski Archive for Space Telescopes, Gaia data from the European Space Agency (Gaia DR4), and ground-based data from ZTF and ATLAS. Known planets in figure 5 are from the NASA Exoplanet Archive.

The text, tables and figures here are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use them, also commercially, if you credit Ori Shabtay, link to the licence and say what you changed.
