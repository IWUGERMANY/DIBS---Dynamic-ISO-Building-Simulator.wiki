This page presents the main findings of the validation using the data set of 464 non-domestic buildings of the on-site inspection phase of the Project ENOB:dataNWG: Research Database of Germany's Non-Domestic Building Stock ([www.datanwg.de](www.datanwg.de)). A summary of the DIBS model methodology applied, the validation data set and the validation results are published in the proceedings of the BauSIM 2022 Conference in Weimar (available approximately in October 2022). The following validation results act as supplementary information for that publication.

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

|Catregory|Consumption Mean [kWh/m2a]|Demand Mean [kWh/m2a]|Bias [kWh/m2a]|PBias [%]|MAE [kWh/m2a]|MAPE [%]|
|:--------|:-------------------------|:--------------------|:-------------|:--------|:------------|:-------|
|BHRC|29.51|57.19|27.69|93.84|39.76|262.19|
|OAGB|31.82|25.7|-6.12|-19.24|24.84|24815.45|
|RaUT|35.23|39.61|4.38|12.43|24.25|749.78|
|HC|56.41|123.33|66.92|118.63|132.21|837.56|
|CuLe|43.23|44.22|0.99|2.29|41.63|178.02|
|Trade|28.91|19.23|-9.68|-33.48|19.8|112.29|
|PWWO|38.65|78.78|40.13|103.82|63.43|452.84|
|Sch|52.21|22.44|-29.78|-57.04|43.25|177.11|
|SF|40.11|29.3|-10.81|-26.95|29.5|98.09|
|TU|40.88|24.19|-16.69|-40.83|27.48|72.51|
|ALL|41.04|45.05|4.02|9.8|45.23|4768.6|

<br/><br/>

Last edit: 2022.03.10