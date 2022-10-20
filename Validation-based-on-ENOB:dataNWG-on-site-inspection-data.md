This page presents the main findings of the validation using the data set of 464 non-domestic buildings of the on-site inspection phase of the Project ENOB:dataNWG: Research Database of Germany's Non-Domestic Building Stock ([www.datanwg.de](www.datanwg.de)). A summary of the DIBS model methodology applied, the validation data set and the validation results are published in the proceedings of the BauSIM 2022 Conference in Weimar ([available approximately in October 2022](https://www.researchgate.net/publication/364386249_DEVELOPMENT_OF_A_PYTHON-BASED_SIMPLIFIED_HOURLY_BUILDING_MODEL_FOR_NON-DOMESTIC_BUILDING_STOCK_OPERATIONAL_ENERGY_SIMULATIONS)). The following validation results act as supplementary information for that publication.

# Validation of space heating demand
<p align="center">
<img src="https://github.com/IWUGERMANY/DIBS---Dynamic-ISO-Building-Simulator/blob/master/doc/img/heat_boxplot_all.png" width="1000">
</p>
Validation of heating demand by comparing against measured values. (blue boxes are demand, red boxes measured values)

<br/><br/>

<p align="center">
<img src="https://github.com/IWUGERMANY/DIBS---Dynamic-ISO-Building-Simulator/blob/master/doc/img/scatterplot_heat_verbrauch_bedarf_dibs_hk_geb_trends.png" width="1000">
</p>
Scatterplot of space heating demand (x-axis) compared to measured consumption (y-axis) and trendlines for entire simulated non-domestic building population (406 buildings) and for each usage category group.

<br/><br/>

Statistical analysis of model results for space heating and their performance against measurements for the entire Stock (ALL) and individual usage categories 

|Category|Space heating energy use measured - Mean [kWh/m2a]|Space heating energy use simulated -  Mean [kWh/m2a]|Bias [kWh/m2a]|PBias [%]|MAE [kWh/m2a]|MAPE [%]|
|:-------|:-------------------------------------------------|:---------------------------------------------------|:-------------|:--------|:------------|:-------|
|BHRC|128.92|218.69|89.77|69.63|170.62|184.27|
|OAGB|124.76|112.52|-12.24|-9.81|54.65|90.69|
|RaUT|89.54|344.7|255.15|284.94|264.85|378.28|
|HC|129.52|177.98|48.46|37.41|91.35|88.8|
|CuLe|117.21|195.86|78.66|67.11|102.23|128.92|
|Trade|96.01|114.73|18.72|19.5|53.36|827.84|
|PWWO|128.5|69.77|-58.73|-45.7|101.99|153.39|
|Sch|122.55|218.59|96.04|78.37|120.84|158.33|
|SF|157.14|116.62|-40.53|-25.79|80.68|53.37|
|TU|153.7|185.93|32.23|20.97|45.41|29.63|
|ALL|125.43|149.65|24.23|19.32|99.77|165.58|

<br/><br/>

# Validation of the electricity demand (including appliances, lighting and space cooling)

<p align="center">
<img src="https://github.com/IWUGERMANY/DIBS---Dynamic-ISO-Building-Simulator/blob/master/doc/img/electricity_boxplot_all.png" width="1000">
</p>
Validation of electricity demand by comparing against measured values. (blue boxes are demand, red boxes measured values)

<br/><br/>

<p align="center">
<img src="https://github.com/IWUGERMANY/DIBS---Dynamic-ISO-Building-Simulator/blob/master/doc/img/scatterplot_electricity_verbrauch_bedarf_dibs_hk_geb_trends.png" width="1000">
</p>
Scatterplot of electricity demand (x-axis) compared to measured consumption (y-axis) and trendlines for entire simulated non-domestic building population (411 buildings) and for each usage category group.

<br/><br/>

Statistical analysis of model results for electricity and their performance against measurements for the entire Stock (ALL) and individual usage categories

|Category|Space heating energy use measured - Mean [kWh/m2a]|Space heating energy use simulated -  Mean [kWh/m2a]|Bias [kWh/m2a]|PBias [%]|MAE [kWh/m2a]|MAPE [%]|
|:-------|:-------------------------------------------------|:---------------------------------------------------|:-------------|:--------|:------------|:-------|
|BHRC|29.51|57.68|28.18|95.5|40.25|263.66|
|OAGB|31.82|26.4|-5.41|-17.0|24.66|24815.85|
|RaUT|35.23|40.37|5.14|14.59|23.84|749.76|
|HC|56.41|126.5|70.09|124.25|133.26|839.24|
|CuLe|43.23|44.55|1.32|3.05|41.88|180.52|
|Trade|28.91|19.73|-9.17|-31.72|19.59|112.2|
|PWWO|38.65|78.99|40.33|104.33|63.39|453.16|
|Sch|52.21|23.15|-29.06|-55.66|42.61|175.93|
|SF|40.11|29.37|-10.73|-26.75|29.47|98.19|
|TU|40.88|25.3|-15.58|-38.11|28.18|74.95|
|ALL|41.04|45.63|4.59|11.18|45.11|4768.9|

<br/><br/>

Last edit: 2022.03.15