# Indicators & Data Source

The pipeline pulls six core indicators to evaluate country profiles:

1. **NY.GDP.PCAP.CD**: GDP per capita (current US$)
2. **SP.DYN.LE00.IN**: Life expectancy at birth, total (years)
3. **SP.DYN.IMRT.IN**: Mortality rate, infant (per 1,000 live births)
4. **SL.UEM.TOTL.ZS**: Unemployment, total (% of total labor force) (modeled ILO estimate)
5. **SE.SEC.ENRR**: School enrollment, secondary (% gross)
6. **IT.NET.USER.ZS**: Individuals using the Internet (% of population)

All data is fetched dynamically via the [World Bank API (v2)](https://data.worldbank.org/).
