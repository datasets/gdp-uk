UK real GDP was £2.9 trillion in 2025, measured in 2024 prices, 6.3 times its 1948 level of £470 billion. Annual UK real gross domestic product from the Office for National Statistics, measured as a seasonally adjusted chained volume series in millions of pounds (ONS series ABMI).

## Data

`data/data.csv` contains annual observations from 1948 to 2025. The source also publishes quarterly observations; this package selects only the annual rows.

- `date`: calendar year represented as December 31 in ISO date format. This is an annual observation, not a reading for that day.
- `GDP`: gross domestic product in millions of pounds, using the source's seasonally adjusted chained volume measure. This measures real output, in 2024 prices as of December 2026, rather than current-price GDP; it is not gross value added at basic prices.

The ONS can revise earlier observations and change the reference year of its chained volume series. Do not combine values from different source vintages without checking their basis. Missing observations are not zero.

## Source and licence

Source: [Office for National Statistics, Gross Domestic Product: chained volume measures: Seasonally adjusted £m, ABMI](https://www.ons.gov.uk/economy/grossdomesticproductgdp/timeseries/abmi/qna), from the Quarterly National Accounts dataset. Credit the Office for National Statistics when reusing the data.

The maintainers dedicate their packaging under the [Public Domain Dedication and License](https://opendatacommons.org/licenses/pddl/1-0/). ONS source material is available under the [Open Government Licence](https://www.ons.gov.uk/methodology/geography/licences), except where otherwise stated.

## Preparation and upkeep

Run from the repository root with Python 3 and the `requests` package installed:

```bash
python -m pip install requests
bash scripts/process.sh
```

The script downloads ABMI from the ONS, selects annual observations and writes `data/data.csv`. It does not rewrite package metadata. The existing GitHub Actions workflow runs monthly and applies the shared DataPressr data gate before committing data changes. Monthly checks do not imply monthly observations or new source values every month.
