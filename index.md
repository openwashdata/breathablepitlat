# breathablepitlat

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.13960698.svg)](https://zenodo.org/doi/10.5281/zenodo.13960698)
[![R-CMD-check](https://github.com/openwashdata/breathablepitlat/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/openwashdata/breathablepitlat/actions/workflows/R-CMD-check.yaml)

The goal of breathablepitlat is to demonstrate the transport of
contaminants from two pour flush, twin-pit latrines in which one pit is
lined and one is unlined.

## Installation

You can install the development version of breathablepitlat from
[GitHub](https://github.com/) with:

``` r

# install.packages("devtools")
devtools::install_github("openwashdata/breathablepitlat")
```

``` r

## Run the following code in console if you don't have the packages
## install.packages(c("dplyr", "knitr", "readr", "stringr", "gt", "kableExtra"))
library(dplyr)
library(knitr)
library(readr)
library(stringr)
library(gt)
library(kableExtra)
```

Alternatively, you can download the individual datasets as a CSV or XLSX
file from the table below.

| dataset | CSV | XLSX |
|:---|:---|:---|
| breathablepitlat | [Download CSV](https://github.com/openwashdata/breathablepitlat/raw/main/inst/extdata/breathablepitlat.csv) | [Download XLSX](https://github.com/openwashdata/breathablepitlat/raw/main/inst/extdata/breathablepitlat.xlsx) |

## Data

The package provides access to one dataset `breathablepitlat`.

``` r

library(breathablepitlat)
```

### breathablepitlat

The dataset `breathablepitlat` contains soil quality measurements (pH,
electrical conductivity, total coliform, nitrate, ammonium and
phosphorus) taken around the lined and unlined pits at two sites between
December 2021 and December 2022. It has 3132 observations and 8
variables.

``` r

breathablepitlat |> 
  head(3) |> 
  gt::gt() |>
  gt::as_raw_html()
```

| site | depth | lateral | time | test | location | values | num_test |
|:----:|------:|--------:|-----:|:----:|:--------:|-------:|:--------:|
|  1   |     1 |       1 |    0 |  pH  |   P2.A   |   7.62 |   TRUE   |
|  1   |     1 |       1 |    0 |  pH  |   P2.B   |   7.62 |   TRUE   |
|  1   |     1 |       1 |    0 |  pH  |   P2.C   |   7.62 |   TRUE   |

For an overview of the variable names, see the following table.

| variable_name | variable_type | description |
|:---|:---|:---|
| site | integer | There are two sites for the field test: site 1 and site 2. A twin-pit pour-flush pit latrine was constructed at each site. |
| depth | double | The soil samples were collected at two different depths (1 m and 1.5 m) from ground level. |
| lateral | double | The soil samples were collected from 0.5 m , 1 m, 5 m and 10 m lateral distance away from the pit. |
| time | double | This describes the time (in days) of sample collection. The water and soil samples were collected over a period of 322 days. |
| test | integer | The 6 parameters tested from the samples collected in this field test. They include pH, electrical conductivity, total coliform, nitrate, ammonia, and phosphorus. |
| location | integer | The location of the soil samples marked P1 for unlined and P2 for lined pit. A, B, C, D, E, F are locations around the pits while M is the middle point between the lined and unlined pit. |
| values | double | The values measured for said parameter |
| num_test | logical | Whether the measured value is numeric; TRUE for every row. |

## Example

Geographical location of the study site. The village locates in the
delta area adjacent to the Ganga River along the border of Fatehpur
District, Uttar Pradesh province, India.

![Map of India, Uttar Pradesh and Fatehpur District with the study
village on the Ganga River](reference/figures/Figure1.png)

Map of India, Uttar Pradesh and Fatehpur District with the study village
on the Ganga River

``` r

library(breathablepitlat)
library(tidyverse)

mean_location <- breathablepitlat |> 
  filter(!str_detect(location, "ined")) |> 
  filter(num_test=TRUE) |> 
  group_by(test, site, location) |>
  summarize(mean = mean(values, na.rm = TRUE),
            std_error = sd(values, na.rm = TRUE) / sqrt(n()),
            count=n()
            )
# Provide some example code here
ggplot(data = mean_location,
       mapping = aes(x = site,
                     y = mean,
                     fill = location)) +
  geom_col(position = position_dodge2()) +
  facet_wrap(~test, scales = "free")+
  theme_minimal() + 
  labs(title = "Contamination around pit latrines",
       subtitle = "Mean of six soil quality tests displayed by site",
       x = "Site #",
       y = "Mean values",
       fill = "Sample location around the pit",
       caption = "Data collected from Dec 2021-Dec 2022")+
    theme(panel.grid.minor = element_blank(), 
        panel.grid.major.y = element_blank())
```

![](reference/figures/README-unnamed-chunk-7-1.png)

## License

Data are available as
[CC-BY](https://github.com/openwashdata/breathablepitlat/blob/main/LICENSE.md).

## Citation

Published by openwashdata, <https://openwashdata.org>.

The schema.org metadata of the package, in machine readable form, are at
[metadata.jsonld](https://openwashdata.github.io/breathablepitlat/metadata.jsonld).

Please cite this package using:

``` r

citation("breathablepitlat")
#> To cite package 'breathablepitlat' in publications use:
#> 
#>   Zhong M, Saxena S, Schöbitz L (2024). "breathablepitlat: Breathable
#>   Laminate-Lined Pit Latrines, Fatehpur, India 2021-2022."
#>   doi:10.5281/zenodo.13960698
#>   <https://doi.org/10.5281/zenodo.13960698>.
#>   <https://github.com/openwashdata/breathablepitlat>.
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Misc{zhong_etall:2024,
#>     title = {breathablepitlat: Breathable Laminate-Lined Pit Latrines, Fatehpur, India 2021-2022},
#>     author = {Mian Zhong and Shray Saxena and Lars Schöbitz},
#>     year = {2024},
#>     doi = {10.5281/zenodo.13960698},
#>     url = {https://github.com/openwashdata/breathablepitlat},
#>     abstract = {This dataset assists with a research study aims at capturing the pathogens and contaminants from pit latrines by lining them with a hydrophobic laminate. The data are collected to demonstrate the transport of contaminants from two pour flush, twin-pit latrines in which one pit is lined and one is unlined.},
#>     keywords = {open data,washdata,sanitation,pit latrines,faecal contamination,soil quality,groundwater,India},
#>     version = {1.0.1},
#>   }
```
