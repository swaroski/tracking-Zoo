# Awesome Global Statistics & World Data — TrackingZoo

[![Website](https://img.shields.io/badge/Explore-TrackingZoo-blue)](https://trackingzoo.com) [![Data API](https://img.shields.io/badge/Data-JSON%20%26%20CSV-green)](https://trackingzoo.com/api)

A comprehensive reference for global statistics, socioeconomic indicators, public health, demographics, economic development and human well-being. Maintained by [TrackingZoo](https://trackingzoo.com), an independent data platform for exploring how people live, work, earn and survive around the world.

Use this directory to discover datasets, compare countries, explore historical trends, build data visualizations and find documented statistical sources.

## Coverage

Snapshot: December 13, 2026. See the [homepage](https://trackingzoo.com) for current totals.

| Coverage | Size |
| --- | ---: |
| Statistical indicators | 1,414 |
| Observations | 7,454,394 |
| Sovereign states | 193 |
| Cities | 12,138 |
| Statistical topic categories | 19 |
| Diseases in the disease atlas | 16 |
| Country rankings | 1,000+ |
| Historical coverage | From 1960 where available |

## Contents

- [Statistical topics](#statistical-topics)
- [Geographic directories](#geographic-directories)
- [Health, disease and conflict](#health-disease-and-conflict)
- [Interactive tools](#interactive-tools)
- [Research and education](#research-and-education)
- [Data downloads and API](#data-downloads-and-api)
- [Data sources and methodology](#data-sources-and-methodology)
- [Use cases](#use-cases)
- [Citation and licensing](#citation-and-licensing)
- [Contributing](#contributing)
- [Explore TrackingZoo](#explore-trackingzoo)

## Statistical topics

Explore the [complete topic catalogue](https://trackingzoo.com/topics) or use the [indicator index](https://trackingzoo.com/data/index.json) for individual series and metadata.

| Topic | Indicators | Examples |
| --- | ---: | --- |
| [Poverty](https://trackingzoo.com/topics/poverty) | 10 | Extreme poverty, national poverty, poverty gaps |
| [Hunger and nutrition](https://trackingzoo.com/topics/hunger) | 36 | Undernourishment, food insecurity, child nutrition, healthy diet costs |
| [Purchasing power](https://trackingzoo.com/topics/affordability) | 10 | PPP, exchange rates, real household consumption |
| [Cost of living](https://trackingzoo.com/topics/cost-of-living) | 65 | Food, housing, transport, education and healthcare prices |
| [Employment and wages](https://trackingzoo.com/topics/employment) | 132 | Unemployment, labour participation, productivity, employment by sector |
| [Housing](https://trackingzoo.com/topics/housing) | 5 | Homelessness, housing affordability, informal settlements |
| [Wealth and inequality](https://trackingzoo.com/topics/inequality) | 14 | Gini coefficient, income distribution, household income |
| [Health](https://trackingzoo.com/topics/health) | 147 | Life expectancy, mortality, vaccination, healthcare access, diseases |
| [Education](https://trackingzoo.com/topics/education) | 155 | Literacy, enrolment, attainment, learning poverty, education spending |
| [Population](https://trackingzoo.com/topics/population) | 104 | Fertility, migration, age structure, refugees, urbanization |
| [Crime and safety](https://trackingzoo.com/topics/safety) | 19 | Homicide, road safety, trafficking and violence indicators |
| [Economy](https://trackingzoo.com/topics/economy) | 395 | GDP, inflation, trade, savings, investment, sector output |
| [Government and taxes](https://trackingzoo.com/topics/government) | 134 | Public debt, tax revenues, expenditure and governance |
| [Energy](https://trackingzoo.com/topics/energy) | 27 | Electricity, renewables, fossil fuels, energy access and intensity |
| [Climate and environment](https://trackingzoo.com/topics/environment) | 76 | Emissions, air quality, forests, protected land and water resources |
| [Agriculture](https://trackingzoo.com/topics/agriculture) | 32 | Crop yields, agricultural land, food production and trade |
| [Infrastructure](https://trackingzoo.com/topics/infrastructure) | 26 | Drinking water, sanitation, railways and transport |
| [Technology](https://trackingzoo.com/topics/technology) | 22 | Internet access and digital development |
| [Human development](https://trackingzoo.com/topics/human-development) | 5 | Human development indicators |

Counts are the site's December 13 snapshot, not promises of fixed coverage. Indicators differ in geographic and temporal availability.

## Geographic directories

Use the navigation on the [TrackingZoo homepage](https://trackingzoo.com) to explore:

- **Countries:** national profiles across all major statistical domains.
- **World cities:** population histories and projections spanning 1975–2050.
- **Regions:** regional and aggregate statistics.
- **World atlas:** geographic visualization of statistical indicators.
- **Rankings:** compare countries by individual indicators, using comparable reporting years.

## Health, disease and conflict

The disease atlas distinguishes reported cases from modeled estimates where available. Its related health datasets include malaria, tuberculosis, HIV, COVID-19, measles, cholera, polio, diphtheria, pertussis, tetanus, yellow fever, mumps, rubella, leprosy and rabies indicators. The site also includes Ebola outbreak information, conflict statistics, forced displacement, child mortality, maternal health, air pollution mortality and modern slavery estimates. Coverage and definitions vary by source.

Browse the disease atlas and war-and-peace sections from the [homepage](https://trackingzoo.com), or find relevant series in [Downloads](https://trackingzoo.com/downloads).

## Interactive tools

| Resource | Purpose |
| --- | --- |
| Country comparisons | Compare multiple countries using common indicators |
| Correlation explorer | Examine relationships between variables; correlation is not causation |
| Country rankings | Order countries by comparable measures |
| World atlas | Explore geographic patterns |
| [Infographics](https://trackingzoo.com/infographics) | Visual summaries of global trends |
| Composite indices | Explore combined indicators and their methodology |
| Data explorer | Discover and inspect published statistics |
| Affordability explorer | Compare purchasing power across countries |
| Live clocks | Illustrative estimates extrapolated from published data, not live observations |

### Calculators

Available through the website's calculators and affordability sections:

- Purchasing power and equivalent income abroad
- Work-to-buy and minimum-wage purchasing power
- Global income percentile
- Housing affordability
- Food affordability
- Retirement purchasing power

Some calculators use published statistics; others use user-supplied assumptions. National averages do not represent individual households or city-level prices.

## Research and education

TrackingZoo publishes research, statistical explainers, infographics, a glossary, educational materials for children, quizzes and a weekly chart newsletter.

Research topics include changes in global poverty, hunger reduction, life expectancy, child survival, healthy diet affordability, household purchasing power and labour productivity.

- [Labour productivity infographic](https://trackingzoo.com/infographics/labour-productivity)
- [Hunger and nutrition](https://trackingzoo.com/topics/hunger)
- [TrackingZoo homepage](https://trackingzoo.com)

## Data downloads and API

- [Downloads catalogue](https://trackingzoo.com/downloads)
- [API documentation](https://trackingzoo.com/api)
- [Machine-readable indicator and entity index](https://trackingzoo.com/data/index.json)

The API provides static JSON files published with data releases. No API key is required. Core indicators are also available in CSV. CDN restrictions may apply. Respect provider-specific licences before redistribution or commercial reuse.

Base URL: `https://trackingzoo.com`

| Endpoint | Description |
| --- | --- |
| `/data/index.json` | Indicator metadata and geographic entities |
| `/data/series/{indicator}.json` | Historical values by geographic code |
| `/data/entity/{ISO3}.json` | Country or aggregate profile |
| `/data/csv/{indicator}.csv` | CSV for core indicators |
| `/data/indices/{index}.json` | Composite index values and sensitivity analysis |
| `/data/pip-global.json` | Global income distribution from World Bank PIP |
| `/data/search.json` | Site search index |

### Python example

```python
import json
from urllib.request import urlopen

url = 'https://trackingzoo.com/data/series/life-expectancy.json'
with urlopen(url, timeout=30) as response:
    data = json.load(response)

print(data['meta'])
for year, value, *flags in data['series'].get('CAN', []):
    print(year, value, flags)
```

### JavaScript example

```javascript
const response = await fetch('https://trackingzoo.com/data/series/life-expectancy.json');
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const { meta, series } = await response.json();
console.log(meta.unit, series.CAN?.at(-1));
```

### CSV example

```bash
curl --fail --location https://trackingzoo.com/data/csv/life-expectancy.csv -o life-expectancy.csv
```

Observation flags may identify estimates (`e`), forecasts (`f`) and provisional values (`p`). Treat missing observations as missing, not zero. Examples follow the published API specification; they have not been executed here.

## Data sources and methodology

TrackingZoo documents its original providers and licensing at [Data sources](https://trackingzoo.com/sources). Major sources include:

| Provider | Official resource |
| --- | --- |
| World Bank | [World Development Indicators](https://data.worldbank.org/) |
| International Monetary Fund | [IMF Data](https://data.imf.org/) |
| World Health Organization | [WHO Data](https://data.who.int/) |
| United Nations | [UN Data](https://data.un.org/) |
| Food and Agriculture Organization | [FAOSTAT](https://www.fao.org/faostat/) |
| International Labour Organization | [ILOSTAT](https://ilostat.ilo.org/) |
| OECD | [OECD Data Explorer](https://data-explorer.oecd.org/) |
| UN Development Programme | [Human Development Reports](https://hdr.undp.org/) |
| Natural Earth | [Geographic data](https://www.naturalearthdata.com/) |

Additional providers and specific datasets are documented on the source page. See [Methodology](https://trackingzoo.com/methodology) for statistical definitions, aggregation, ranking rules and calculations. Check the reporting year, units, coverage, estimate flags and original source when comparing values. Historical data can be revised by providers.

## Use cases

- **Researchers:** source documented time series for comparative research.
- **Developers:** integrate JSON and CSV into applications, dashboards and notebooks.
- **Journalists:** investigate trends and verify numbers against original sources.
- **Educators and students:** explore development, geography, economics and public health.
- **Policy analysts:** compare outcomes and identify trends across countries.
- **Individuals:** estimate relative purchasing power and affordability.

## Citation and licensing

When citing TrackingZoo, include the indicator name, geographic entity, observation year, original data provider, access date and URL. Consult the website's citation guidance and the original provider's terms.

Public availability does not imply unrestricted reuse. Dataset licences remain with the original providers; the [sources and licences page](https://trackingzoo.com/sources) describes applicable restrictions, including non-commercial restrictions on WHO data. This directory does not grant a blanket licence over third-party datasets or TrackingZoo application code.

TrackingZoo is independent and is not endorsed by its data providers.

## Contributing

Suggestions are welcome for additional indicators, official public datasets, corrections, geographic coverage, documentation and visualization ideas. Open an issue in this repository with the source URL, dataset name, geographic and historical coverage, licence and reason for inclusion. For corrections, include the affected indicator, year and supporting evidence.

This repository is intended as a public data-resource directory and API reference, not a release of the private TrackingZoo application source code.

**Explore the world in numbers at [trackingzoo.com](https://trackingzoo.com).**

## Explore TrackingZoo

### Statistical topics

- [Poverty](https://trackingzoo.com/topics/poverty)
- [Hunger and nutrition](https://trackingzoo.com/topics/hunger)
- [Purchasing power](https://trackingzoo.com/topics/affordability)
- [Cost of living](https://trackingzoo.com/topics/cost-of-living)
- [Employment and wages](https://trackingzoo.com/topics/employment)
- [Housing](https://trackingzoo.com/topics/housing)
- [Wealth and inequality](https://trackingzoo.com/topics/inequality)
- [Health](https://trackingzoo.com/topics/health)
- [Education](https://trackingzoo.com/topics/education)
- [Population](https://trackingzoo.com/topics/population)
- [Crime and safety](https://trackingzoo.com/topics/safety)
- [Economy](https://trackingzoo.com/topics/economy)
- [Government and taxes](https://trackingzoo.com/topics/government)
- [Energy](https://trackingzoo.com/topics/energy)
- [Climate and environment](https://trackingzoo.com/topics/environment)
- [Agriculture](https://trackingzoo.com/topics/agriculture)
- [Infrastructure](https://trackingzoo.com/topics/infrastructure)
- [Technology](https://trackingzoo.com/topics/technology)
- [Human development](https://trackingzoo.com/topics/human-development)

### Directories and global data

- [Homepage](https://trackingzoo.com/)
- [All topics](https://trackingzoo.com/topics)
- [Country profiles](https://trackingzoo.com/countries)
- [World cities](https://trackingzoo.com/cities)
- [Regions](https://trackingzoo.com/regions)
- [Statistics directory](https://trackingzoo.com/indicators)
- [Country rankings](https://trackingzoo.com/rankings)
- [World atlas](https://trackingzoo.com/atlas)
- [Disease atlas](https://trackingzoo.com/diseases)
- [War and peace](https://trackingzoo.com/war-and-peace)
- [Ebola outbreaks](https://trackingzoo.com/ebola)

### Interactive tools

- [Country comparisons](https://trackingzoo.com/compare)
- [Calculators](https://trackingzoo.com/calculators)
- [Correlation explorer](https://trackingzoo.com/correlation)
- [Infographics](https://trackingzoo.com/infographics)
- [Composite indices](https://trackingzoo.com/indices)
- [Affordability explorer](https://trackingzoo.com/affordability)
- [Live world clocks](https://trackingzoo.com/clocks)
- [Labour productivity infographic](https://trackingzoo.com/infographics/labour-productivity)

### Research, education and developer resources

- [Data explorer](https://trackingzoo.com/explorer)
- [Dataset downloads](https://trackingzoo.com/downloads)
- [API documentation](https://trackingzoo.com/api)
- [Data sources](https://trackingzoo.com/sources)
- [Methodology](https://trackingzoo.com/methodology)
- [How to cite](https://trackingzoo.com/cite)
- [For kids](https://trackingzoo.com/kids)
- [World quiz](https://trackingzoo.com/quiz)
- [About TrackingZoo](https://trackingzoo.com/about)
