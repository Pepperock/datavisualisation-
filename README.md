# Cartography and Spatial Data Visualization

**Yuyang Zhang** · Geography, University of California, Santa Barbara

[Maps](#maps) · [Research illustrations](#research-illustrations) · [Infographic](#infographic)

I created the [five-map atlas (Chapters 1–5, PDF)](chap1-5.pdf), the [infographic on terrorist attacks in Afghanistan](afghan.png), and the [U.S. COVID-19 map](us_covid.png) for *Cartography and Data Visualization* (GEOG0162), taught by James Cheshire at University College London (UCL).

## Maps

### U.S. military deployments in 2021

[![World map of U.S. military bases with enlarged views of Europe and East Asia](assets/deployments.png)](assets/deployments.png)

Circles show the number of bases. The labels in the two regional insets distinguish base counts from personnel totals in the United Kingdom, Germany, Japan and South Korea.

### Drone strikes in Afghanistan, 2015–2018

[![Terrain map of Afghanistan with proportional symbols for reported deaths and four annual charts](assets/afghanistan.png)](assets/afghanistan.png)

I used terrain and provincial boundaries to put the locations of reported strikes in context. The four charts show how the civilian share of reported deaths varied by year.

## Research illustrations

I designed the figures below while working as a research assistant at Peking University. The linked papers credit the research teams behind each study.

### Estimating building and transport materials in 50 Chinese cities

The two green panels follow separate calculations for buildings and transport networks. The branches meet at the spatial analysis stage, where the estimates share a 500 m grid.

<p align="center">
  <a href="https://www.sciencedirect.com/science/article/pii/S2095809923002710"><img src="assets/city-stocks.png" width="575" alt="Workflow tracing building footprints and transport networks through material stock estimation and spatial analysis"></a>
</p>

[Huang et al. · Big Geodata Reveals Spatial Patterns of Built Environment Stocks Across and Within Cities in China](https://www.sciencedirect.com/science/article/pii/S2095809923002710) · [Full-size figure](assets/city-stocks.png)

### How GWRBoost combines local estimates

[![Detail of a GWRBoost diagram showing successive local models and their combined coefficients](assets/gwrboost-detail.png)](https://www.tandfonline.com/doi/full/10.1080/24694452.2026.2648327#d1e493)

This detail from my illustration shows how the same locations enter successive rounds of geographically weighted regression. The bottom row traces the contribution of each round to the final coefficient vector.

[Wang et al. · GWRBoost: A Geographically Weighted Gradient Boosting Framework for Enhanced Explainable Quantification of Spatially Varying Relationships](https://www.tandfonline.com/doi/full/10.1080/24694452.2026.2648327#d1e493) · [Full-size detail](assets/gwrboost-detail.png)

## Infographic

### Attacks, deaths and injuries in Afghanistan, 1973–2017

I paired a radial chart of annual attack counts with a stacked chart of deaths and injuries. The two views separate how often attacks occurred from the number of people harmed.

<p align="center">
  <a href="afghan.png"><img src="afghan.png" width="620" alt="Annual attack counts arranged in a circle alongside a timeline of deaths and injuries in Afghanistan"></a>
</p>

[Plotting notes in R and ggplot2](afghanistan_terror_graph/w9code.Rmd) · The source data are not included.
