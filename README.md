# Cartography and Spatial Data Visualization

This portfolio features selected [maps](#maps) from an atlas on war and conflict, an [infographic](#infographic) on terrorist attacks in Afghanistan, and [scientific illustrations](#scientific-illustrations) from two published studies.

The [full atlas (Chapters 1–5, PDF)](chap1-5.pdf), the infographic, and a [U.S. COVID-19 map](us_covid.png) were created for the 2022 *Cartography and Data Visualisation* module (GEOG0162) at University College London (UCL).

## Maps

### Chapter 2 — Drone strikes in Afghanistan, 2015–2018

[![Map of reported drone strikes in Afghanistan with shaded terrain, provincial boundaries and four annual charts](assets/afghanistan.png)](assets/afghanistan.png)

Circle size indicates the number of reported deaths at each strike location. Four charts show the civilian share of those deaths by year.

### Chapter 4 — U.S. military deployments in 2021

[![World map of U.S. military bases with enlarged views of Europe and East Asia](assets/deployments.png)](assets/deployments.png)

Larger circles indicate more U.S. bases. Insets compare base counts and troop numbers in the United Kingdom, Germany, Japan and South Korea.

### Chapter 5 — Russian redeployments in Ukraine, March–April 2022

<p align="center">
  <a href="assets/ukraine.png"><img src="assets/ukraine.png" width="640" alt="Map of Russian battalion positions in Ukraine on March 31 and April 30, 2022, with charts of reported equipment losses"></a>
</p>

Black and red diamonds mark reported positions of Russian battalion tactical groups on March 31 and April 30, respectively. The charts below the map compare equipment losses by type and track cumulative Russian losses.

## Infographic

### Attacks, deaths and injuries in Afghanistan, 1973–2017

<p align="center">
  <a href="afghan.png"><img src="afghan.png" width="620" alt="Annual attack counts arranged in a circle alongside a timeline of deaths and injuries in Afghanistan"></a>
</p>

A radial chart shows the number of attacks each year. The adjoining timeline shows how deaths and injuries varied over the same period.

[Plotting notes in R and ggplot2](afghanistan_terror_graph/w9code.Rmd) (source data not included)

## Scientific illustrations

### Estimating material stocks in 50 Chinese cities

The [workflow diagram](assets/city-stocks.png) follows two sets of estimates, one for buildings and one for transport networks. The two branches meet on a common 500 m grid for spatial analysis.

<p align="center">
  <a href="https://www.sciencedirect.com/science/article/pii/S2095809923002710"><img src="assets/city-stocks.png" width="575" alt="Workflow tracing building footprints and transport networks through material stock estimation and spatial analysis"></a>
</p>

Huang, Z., Bao, Y., Mao, R., Wang, H., Yin, G., Wan, L., Qi, H., Li, Q., Tang, H., Liu, Q., Li, L., Yu, B., Guo, Q., Liu, Y., Guo, H., & Liu, G. (2024). [Big geodata reveals spatial patterns of built environment stocks across and within cities in China](https://www.sciencedirect.com/science/article/pii/S2095809923002710). *Engineering, 34*, 143–153. <https://doi.org/10.1016/j.eng.2023.05.015>

### How GWRBoost combines local estimates

This [detail from the GWRBoost diagram](assets/gwrboost-detail.png) shows the same locations across successive rounds of geographically weighted regression. The bottom row traces how each round contributes to the final coefficients.

[![Detail of a GWRBoost diagram showing successive local models and their combined coefficients](assets/gwrboost-detail.png)](https://www.tandfonline.com/doi/full/10.1080/24694452.2026.2648327#d1e493)

Wang, H., Huang, Z., Guo, H., Yin, G., Bao, Y., Zhou, X., Gao, Y., & Li, L. (2026). [GWRBoost: A geographically weighted gradient boosting framework for enhanced explainable quantification of spatially varying relationships](https://www.tandfonline.com/doi/full/10.1080/24694452.2026.2648327#d1e493). *Annals of the American Association of Geographers, 116*(9), 2110–2128. <https://doi.org/10.1080/24694452.2026.2648327>
