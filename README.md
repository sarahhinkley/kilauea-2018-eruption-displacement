# Moving Away from the Flow: Population Change After the 2018 Eruption

<p align="center">
<img width="1200" height="720" alt="lava-fissure-hawaii" src="https://github.com/user-attachments/assets/3a6fb51b-1dff-4a96-accc-fc8460f15480" />
</p>
<p align ="center">
<a href ="https://www.theguardian.com/us-news/2018/jun/20/hawaii-volcano-eruption-kilauea-natural-wonders-destroyed-kapoho-bay">Source: The Guardian</a>
</p>

## About
In May 2018, Kīlauea erupted in lower Puna on the Big Island, destroying about 700 homes and displacing thousands of people (Houghton et al., 2021). This analysis seeks to answer this statistical question: *How did population change across Hawai'i County after the 2018 Kīlauea eruption, and did it differ by proximity to the lava flow?*

The analysis completed in this repository is intended to give a glimpse into how communities on the Big Island were affected after the eruption. 

## Repository Overview
```
kilauea-2018-eruption-displacement
├── README.md
├── _quarto.yml # tells Quarto to render blog post into docs/
├── data/       # raw data (listed in .gitignore)
├── docs/       # rendered blog post
└── reports/
    └── blog-post.qmd # containing all code, maps, figures, and written interpretation
```

## About the Data
This analysis uses two main data sources:

### American Community Survey (ACS)
The population, income, and renter and owner data come from ACS 5-year estimates for census tracts in Hawai'i County. I used data from 2013–2017 (which is entirely before the May 2018 eruption) and 2019–2023 (which is entirely after it). Each value is based on survey responses collected over five years. The data was downloaded using the `tidycensus` package, which required creating an API Key. 

### USGS Lava Flow 
The extent of the 2018 lava flow comes from U.S. Geological Survey shapefiles of the Fissure 8 lava flow (Flow A and Flow B). Fissure 8 produced most of the lava during the eruption, so the two flows were combined into one shape to represent the affected area. Each tract's distance from this shape was calculated in kilometers.

## GitHub Pages
The link to the blog post published on GitHub pages can be found [here](https://sarahhinkley.github.io/kilauea-2018-eruption-displacement/reports/blog-post.html).

## Author
Sarah A. Hinkley: [GitHub Profile](https://github.com/sarahhinkley)

## References
Dayton, Kevin. (2024). Insurance Prices Threaten An Affordable Housing Oasis in Hawaii. *Honolulu Civil Beat.* https://www.civilbeat.org/2024/10/insurance-prices-threaten-an-affordable-housing-oasis-in-hawaii/

Houghton et al. (2021). Land, lava, and disaster create a social dilemma after the 2018 eruption of Kīlauea volcano.*Nature Communications, 12(1223).* https://doi.org/10.1038/s41467-021-21455-2 

Meredith et al. (2022). Damage assessment for the 2018 lower East Rift Zone lava flows of Kīlauea volcano, Hawai'i. *Bulletin of Volcanology, 84(65), 1-23.* https://doi.org/10.1007/s00445-022-01568-2   

Neal et al. (2018). The 2018 rift eruption and summit collapse of Kīlauea Volcano. *Science, 363(6425), 367-374.* https://doi.org/10.1126/science.aav7046 

Romero, Simon. (2018). Hawaii's Volcano Country, Where Land is Cheap and the Living is Risky. *The New York Times.* https://www.nytimes.com/2018/05/25/us/hawaii-volcano-housing.html

United States Geological Survey. (1997). *Lava flow hazard zone maps.*
https://hilo.hawaii.edu/natural-hazards/volcanoes/documents/natural-hazards/volcanoes/ 

## Data Citations
Walker K, Herman M (2026). *tidycensus: Load US Census Boundary and Attribute Data as 'tidyverse' and 'sf'-Ready Data Frames.* R package version 2.0.0, https://walker-data.com/tidycensus/ 

Zoeller et al. (2020). *Kilauea 2018 lower East Rift Zone eruption - eruption shapefiles.* U.S. Geological Survey. https://doi.org/10.5066/P9S7UQKQ 
