# US Dental Cost Index by State (2026)

Estimated average price of one complete dental implant in each of the 50 U.S. states and the District of Columbia, with a Restorative Cost Index (100 = national average, $4,507). Compiled by the Real Dental Costs Data & Research Team. This is pricing and market research, not medical advice.

## Correction notices

- **October 25, 2026. The single-implant figures are an editorial estimate (edition 2026.1), not collected prices.** Earlier versions of this page called them observed, genuine or independently collected. That was wrong. Their state ranking was validated against the ASQ360°/CareCredit Average Procedural Cost Study (Spearman 0.945, n = 51). Their dollar levels were not verified. The values are unchanged.
- **October 26, 2026. The `cost_of_living_index` column is withdrawn.** It had no documented source, so the correlation of 0.835 built on it is withdrawn too. The `affordability_score` column is retired because one of its components had no documented source.
- **July 13, 2026. Per-state veneer and braces figures and the "composite" index of version 1 were retracted.** They were derived from the implant series by fixed multipliers (0.25 and 0.80), not observed. Discard version 1.

Full record: https://realdentalcosts.com/en/data-corrections/

## Columns

| Column | Unit | Description |
|---|---|---|
| `rank` | | 1 = lowest index |
| `state`, `code` | | Jurisdiction and USPS code |
| `implant_avg_usd` | USD | Estimated average price of one complete implant (editorial estimate, not collected) |
| `restorative_index` | index | State estimate divided by the national average, times 100 |

The index compares restorative care only. It says nothing about braces or veneers.

## Provenance

| Item | Value |
|---|---|
| Origin | Real Dental Costs editorial estimate, no third-party figure in the file |
| Edition and period | 2026.1, 2025 to 2026 |
| Nature | Estimated, not collected prices |
| License | CC BY 4.0 |

## Source and citation

- Current file: https://realdentalcosts.com/data/us-dental-cost-index-2026.csv
- Methodology: https://realdentalcosts.com/en/methodology/
- **Archived record.** The Zenodo deposit (concept DOI [10.5281/zenodo.20531728](https://doi.org/10.5281/zenodo.20531728)) stays the permanent citation and is kept unchanged. Its description carries the October 25 notice; its version 2.0.0 file still contains the two columns removed since.
- How to describe the implant column: "Real Dental Costs editorial estimate, edition 2026.1".
- License: CC BY 4.0, attribute to [Real Dental Costs](https://realdentalcosts.com/).
