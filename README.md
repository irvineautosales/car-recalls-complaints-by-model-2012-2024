# NHTSA recalls and complaints by make, model and model year (2012-2024)

For every make, model and model year from 2012 to 2024 of 40 car and light-truck brands: how many NHTSA safety recall campaigns cover it, how many carry a "Do Not Drive" or "Park Outside" advisory, how many owner complaints were filed with NHTSA (with crash, fire, injury and death counts) and the component mentioned most often.

- **Dataset page:** https://www.irvineautosales.com/tools/car-recalls-complaints-by-model-2012-2024/
- **Publisher:** Irvine Used Cars (irvineautosales.com), Irvine, California
- **Source:** U.S. DOT National Highway Traffic Safety Administration (NHTSA), ODI recall and complaint flat files - https://www.nhtsa.gov/nhtsa-datasets-and-apis
- **Source data as of / retrieved:** NHTSA flat files of 2026-11-28 / retrieved 2026-11-28
- **Coverage:** Vehicles sold in the U.S., model years 2012-2024, 40 brands
- **License of this processed dataset:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) - please credit "Irvine Used Cars, irvineautosales.com" and link to the dataset page.
- **License of the source:** U.S. federal government work (NHTSA), public domain in the U.S.

## Files

- `nhtsa-recalls-complaints-by-model-2012-2024.csv` - 7,120 rows, 455 KB
- `nhtsa-recalls-complaints-by-model-2012-2024.json` - 7,120 rows, 2.5 MB
- `build_dataset.py` + `common.py` - the scripts that download the official source files and rebuilds everything (Python 3, standard library only).

## Data dictionary

### `nhtsa-recalls-complaints-by-model-2012-2024.csv` / `.json`

| Column | Description |
|---|---|
| `make` | Brand as NHTSA spells it (upper case). |
| `model` | Model as NHTSA spells it (upper case; e.g. F-150, CR-V). |
| `model_year` | Model year. |
| `recall_campaigns` | Number of distinct NHTSA vehicle recall campaigns that list this make/model/year. |
| `do_not_drive_campaigns` | Of those, campaigns with a "Do Not Drive" consumer advisory. |
| `park_outside_campaigns` | Of those, campaigns with a "Park Outside" advisory (fire risk). |
| `top_recall_component` | Component group named in the most recall campaigns for this model year (top level of the NHTSA component name). |
| `complaints` | Distinct NHTSA owner complaints (ODI numbers) for this make/model/year. |
| `complaints_with_crash` | Complaints that report a crash. |
| `complaints_with_fire` | Complaints that report a fire. |
| `injuries_reported` | Sum of injured persons reported in the complaints. |
| `deaths_reported` | Sum of fatalities reported in the complaints. |
| `top_complaint_component` | Component group mentioned most often in the complaints. |

## Method and caveats

- Counts are not adjusted for how many vehicles were sold: a best-selling model collects more complaints. Compare similar-volume models or use the counts as a reason to look closer, not as a reliability score.
- NHTSA complaints are unverified reports from owners; recall campaigns are official.
- A recall that covers several models or years is counted once for each make/model/year it lists.
- Only counts are published. No complaint text, VINs, names or locations are included.
- Model names follow NHTSA spelling, which sometimes splits one model into variants (e.g. 2500/3500, HYBRID). Before you buy, check open recalls on the specific car by VIN at nhtsa.gov/recalls.

## Key findings (computed from this release)

1. 7,120 make/model/model-year combinations from 40 brands, model years 2012-2024.
2. They are covered by 4,538 distinct NHTSA recall campaigns; 63 of those carry a "Do Not Drive" advisory.
3. 535,705 owner complaints were filed with NHTSA for these vehicles; 4.4% mention a crash and 1.6% a fire.
4. Most-mentioned components in complaints (all models): Engine (15.3%), Electrical System (12.7%), Power Train (11.6%), Unknown Or Other (9.6%).
5. Most complaints for a single model year (not adjusted for sales): 2012 Ford Focus (3,772); 2013 Ford F-150 (2,998); 2013 Ford Escape (2,753); 2017 Ford Escape (2,717); 2014 Jeep Cherokee (2,652).
6. 1,151 combinations (16.2%) have no recall campaign on record.

## How to cite

Irvine Used Cars (2026). *NHTSA recalls and complaints by make, model and model year (2012-2024)* (release 2026-11-28). Based on U.S. DOT National Highway Traffic Safety Administration (NHTSA), ODI recall and complaint flat files. https://www.irvineautosales.com/tools/car-recalls-complaints-by-model-2012-2024/

This dataset is provided as-is for information; it is not legal, tax or safety advice. Always confirm with the official source.
