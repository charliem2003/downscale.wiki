Welcome to the downscale R package wiki!

The package allows a user to predict species occupancy at fine grain sizes using data from coarser grains. It employs the occupancy-area relationship (OAR, or scale-area relationship), that is the increase in the area occupied by a species as grain size increases (Kunin 1998), to translate occupancy information across scales. A map of species occupancy (black cells in the figure below) is taken at a large grain size such as atlas data (10km ×10km). The map is aggregated to larger grain sizes, a process called 'upgraining', and a model fitted to describe the relationship between the increase in occupancy with the increase in grain size (black lines and points). The model is then extrapolated to predict occupancy at a finer grain size (red lines and points)

<div class="figure" style="text-align: center">

<img src="figures/OAR.png" width="50%" />

</div>

The shape of this curve is indicative of the spatial distribution of the species: a shallow slope indicates a species with an aggregated distribution whereas a steep slope indicates a species with a dispersed pattern. If the relationship can be described for occupancies at readily-available coarse grain sizes where confidence is high and the proportion of false absences is low, then we can extrapolate the OAR to predict occupancy at the fine grain sizes necessary for conservation assessments, a process called occupancy downscaling.

The original publication of this package is:

[Marsh, C. J., Barwell, L. J., Gavish, Y., & Kunin, W. E. (2018). downscale: An R Package for Downscaling Species Occupancy from Coarse-Grain Data to Predict Occupancy at Fine-Grain Sizes. Journal of Statistical Software, Code Snippets, 86(3), 1–20. https://doi.org/10.18637/jss.v086.c03](https://www.jstatsoft.org/article/view/v086c03)

In this wiki you can also find version of the two vignettes provided in the package:

[Introduction to downscaling species occupancy](https://github.com/charliem2003/downscale/wiki/Introduction-to-downscaling-species-occupancy)

[Upgraining atlas data for downscaling](https://github.com/charliem2003/downscale/wiki/Upgraining-atlas-data-for-downscaling)

Alternatively you can view these vignettes from R through:

``` r
vignette("Downscaling", package = "downscale")
```

and

``` r
vignette("Upgraining", package = "downscale")
```