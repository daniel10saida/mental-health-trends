 # Mental Health Trends and Socioeconomic Factors

Daniel Saida

How did estimated depression and anxiety prevalence in Israel change between 1990 and 2017? This project compares Israel with other countries and territories, then asks whether unemployment and GDP per capita track the patterns. The goal is to see how much information an economic indicator adds when following national health trends.

## Data and scope

| Series | Source | Unit | Years used |
|---|---|---|---|
| Depression and anxiety | [Global Trends in Mental Health Disorder](https://www.kaggle.com/datasets/thedevastator/uncover-global-trends-in-mental-health-disorder) | Estimated share of the population, % | 1990–2017 |
| Unemployment | [World Bank, modeled ILO estimate](https://databank.worldbank.org/metadataglossary/world-development-indicators/series/SL.UEM.TOTL.ZS) | Share of the labor force, % | 1991–2017 |
| GDP per capita | [World Bank](https://databank.worldbank.org/metadataglossary/world-development-indicators/series/NY.GDP.PCAP.KD) | Constant 2015 US dollars per person | 1991–2017 |

The health CSV contains several tables. Only the first uses the two prevalence measures needed here. Location codes and years provide more consistent matches than names. A left join keeps the health history intact, including 1990, which falls outside the economic comparison.

## Run locally

Use Python 3 in a fresh environment. From the folder containing this README, run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open [analysis.ipynb](analysis.ipynb) in JupyterLab and run the cells in order. The default settings use KaggleHub and the [World Bank API](https://datahelpdesk.worldbank.org/knowledgebase/articles/898581-api-basic-call-structures). Both need an internet connection. If Kaggle requests authentication, use its normal sign-in flow outside the notebook.

The notebook uses pandas and NumPy to check coverage and join the sources. It displays the sample sizes, missing data and descriptive statistics, followed by two exploratory Matplotlib plots. The statistical comparisons and final interpretation are still in progress.

## Data coverage check

On 26 December 2026, both World Bank series showed an update date of 16 December 2026. Both joins preserved all 5,460 health observations across 195 locations. Israel had both economic measures for all 27 years from 1991 to 2017.

For 2017, 191 locations had GDP data and 179 had both indicators. The GDP comparison includes the 12 locations without an unemployment estimate because it only needs GDP and the health measures.

The API and the saved extracts covered the same 191 locations in 2017, but 33 GDP values differed after rounding to cents. For example, Qatar's GDP per person was 60,265.42 in the API and 64,497.70 in the saved extract, both in constant 2015 US dollars. The default analysis uses the API for both economic indicators.

## Alternative inputs

If the automatic health download is unavailable, download the dataset linked above. Save `Mental health Depression disorder Data.csv` as `mental_health_original.csv` in a folder called `inputs` next to the project folder. Set `health_source = "file"`. This setting leaves the economic API requests enabled.

For an offline comparison, also set `economic_source = "snapshot"` and save the following [Open Numbers extracts](https://github.com/open-numbers/ddf--world_bank--world_development_indicators/tree/4252d91d988efc0f116d4fa48e92357b778729e5) in that input folder.

- [Unemployment](https://raw.githubusercontent.com/open-numbers/ddf--world_bank--world_development_indicators/4252d91d988efc0f116d4fa48e92357b778729e5/datapoints/ddf--datapoints--sl_uem_totl_zs--by--economy--year.csv) saved as `sl_uem_totl_zs.csv`
- [GDP per capita](https://raw.githubusercontent.com/open-numbers/ddf--world_bank--world_development_indicators/4252d91d988efc0f116d4fa48e92357b778729e5/datapoints/ddf--datapoints--ny_gdp_pcap_kd--by--economy--year.csv) saved as `ny_gdp_pcap_kd.csv`

A saved extract can differ from current World Bank data. Check the source settings at the start of the output before comparing results from different runs. These historical, country-level estimates cannot establish individual risk or causation.
