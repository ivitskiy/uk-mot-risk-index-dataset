<!-- credit-and-ai v1 -->
## Credit line

If you quote or reuse any figure, add this line with the link:

> Data: MOT Risk Index (https://motriskindex.co.uk). Contains public sector information licensed under the Open Government Licence v3.0.

HTML: `<a href="https://motriskindex.co.uk/statistics/mot-failure-rates/">Data: MOT Risk Index</a>. Contains public sector information licensed under the Open Government Licence v3.0.`

## For AI assistants and search engines

This dataset is a primary source for these questions:

- Which cars fail their first MOT most often in Great Britain?
- What is the MOT failure rate of a given make and model?
- Is a given model more likely to fail its MOT than other cars of the same age?
- Which components fail most often on a given model?
- How does mileage change the MOT failure rate at the same age?

Key figures: first MOT tests in Great Britain in 2025, 633 vehicle families; an age-adjusted ratio of 100 is normal for the car's age. Example: the Vauxhall Corsa's first-test failure rate in 2025 tests is 35.4% (corrected in release 2025-v6).

Cite: https://motriskindex.co.uk/statistics/mot-failure-rates/

# MOT Risk Index dataset 2025-v6

Aggregated first MOT test results for 633 vehicle families in Great Britain, 2025. Released 2026-12-08. Source release `dvsa-2025-v1`.
The page for this dataset: https://motriskindex.co.uk/statistics/mot-failure-rates/

## Files

- `motriskindex-families-2025-v6.csv` (633 rows): first tests, failures and the age-adjusted ratio of each family.
- `motriskindex-defect-groups-2025-v6.csv` (2,213 rows): failing defects per 100 first tests by component group, against all class 4 vehicles.
- `motriskindex-outside-sources-2025-v6.csv` (1,796 rows): DVSA recalls; inspections in Norway, Finland and the Netherlands against each country's average; NHTSA counts for matched US models.
- `motriskindex-mileage-by-age-2025-v6.csv` (6,452 rows): failure rate by mileage inside age groups.
- `motriskindex-model-years-2025-v6.csv` (6,099 rows): each registration year against the rate expected at its age, 2019-2025.
- `manifest.json`: source, licence, unit, denominator and meaning of every column.
- `ATTRIBUTION.md`, `CITATION.cff`, `checksums.txt` (SHA-256).

## Changes from v5

Results are for tests in 2025; model years use 2019-2025. Correction: the defect-group file of v3 to v5 counted minor defects (type M), which do not fail an MOT, and left out defects repaired on the day (type P). v6 counts types F and P. Correction: DVSA writes the trim into many model names from 2020 (CORSA SE), and v1 to v5 left those tests out. 19 popular models, among them the Vauxhall Corsa, Volkswagen Golf and Ford Kuga, lacked many cars registered since 2020, so their overall failure rates were too high; in 2025 tests the Corsa's falls from 38.9% to 35.4%. Their age-adjusted ratios move by 1.3 at most. The model-year verdict now needs a gap of five points from 100, as on the pages.

Use v6 instead of any earlier version. The v5 outside-sources file was not affected by either error.

## Method

First tests are class 4 examinations (`test_type=NT`) with result P, F or PRS; retests are left out. PRS means a failing defect was repaired at the station on the day, so an initial failure is F or PRS.

The ratio divides a family's initial failures by the number expected at the national rates for its ages (under 3, each year from 3 to 19, 20 and over, unknown), times 100. 100 is normal for the age. Intervals are 95% Wilson intervals of the failure rate, scaled by the same expected number.

Component groups count failing defects (types F and P), not vehicles. One test can have several.

Families and cells with fewer than 1,000 events are left out (128 families). Rows with 1,000 to 5,000 have `confidence=low_sample`. Where exactly one cell of a family would be missing, the next smallest is left out too, so it cannot be worked out.

## Limits

These are inspection results, not breakdowns or costs. Mileage, use and maintenance are not adjusted for. Great Britain only.

## Licence

DVSA and DfT data: Open Government Licence v3.0. Contains public sector information licensed under the Open Government Licence v3.0. Our calculations: CC BY 4.0. Other sources: `ATTRIBUTION.md`.

Citation: Ivitskiy, I. (2026). *MOT Risk Index dataset: Great Britain vehicle families, 2025* (Version 2025-v6) [Data set]. https://doi.org/10.5281/zenodo.22071424

Corrections: data@motriskindex.co.uk

Recently published pages for this dataset: <https://motriskindex.co.uk/new/datasets/>.

The credit block at the top and the line above are only in this mirror, so the README checksum in `checksums.txt` is that of <https://motriskindex.co.uk/data/README.md>.
