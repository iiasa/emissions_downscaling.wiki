Welcome to the emissions_downscaling wiki!

These routines take IAM model emissions data in [IAMAC spreadsheet format](https://github.com/iiasa/emissions_downscaling/wiki/Input-File-Format) and does two things:
* Downscale from native IAM regions to country level
* Map those country level emissions to a global, spatial grid, and export those into netCDF files in CMIP6 standard format.

The user can specify to run just downscaling, or downscaling & gridding. See [Running the system](https://github.com/iiasa/emissions_downscaling/wiki/Running-the-system) for a quick guide to getting started. See the [downscaling methodology](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methodology)
page for further details on the methodology.


# Gridding
The gridding routine is based on the historical griding routines used in [CEDS Module G](https://github.com/JGCRI/CEDS/wiki/User_Guide#7-module-g).
