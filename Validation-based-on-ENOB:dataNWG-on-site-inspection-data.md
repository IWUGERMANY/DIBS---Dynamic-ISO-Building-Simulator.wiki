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

: Statistical analysis of model results for space heating and their performance against measurements for the entire Stock (ALL) and individual usage categories 

|Catregory|Consumption Mean [kWh/m2a]|Demand Mean [kWh/m2a]|Bias [kWh/m2a]|PBias [%]|MAE [kWh/m2a]|MAPE [%]|
|:--------|:-------------------------|:--------------------|:-------------|:--------|:------------|:-------|
|BHRC|128.92|219.56|90.64|70.31|170.58|184.21|
|OAGB|124.76|113.84|-10.91|-8.74|54.31|90.66|
|RaUT|89.54|348.15|258.61|288.81|268.25|381.61|
|HC|129.52|181.2|51.68|39.9|93.84|91.44|
|CuLe|117.21|196.76|79.56|67.88|102.41|129.44|
|Trade|96.01|115.44|19.43|20.24|53.66|854.56|
|PWWO|128.5|69.99|-58.51|-45.53|102.07|153.82|
|Sch|122.55|219.59|97.04|79.19|121.45|159.18|
|SF|157.14|118.2|-38.95|-24.79|79.96|52.95|
|TU|153.7|186.69|32.99|21.46|46.17|30.18|
|ALL|125.43|150.65|25.22|20.11|99.99|167.23|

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