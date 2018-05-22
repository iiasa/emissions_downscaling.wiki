Welcome to the emissions_downscaling wiki!

These routines take IAM model emissions data in [IAMAC spreadsheet format](https://github.com/iiasa/emissions_downscaling/wiki/Input-File-Format) and do two things:
* Downscale from native IAM regions to country level
* Map those country level emissions to a global, spatial grid, and export those into netCDF files in CMIP6 standard format.

User input can specify to run just downscaling, or downscaling & gridding. See [Running the system](https://github.com/iiasa/emissions_downscaling/wiki/Running-the-system) for a quick guide to getting started. 

# Downscaling Methodology
In addition to reformatting historical emissions, GDP, and population data, our [downscaling methodology]() depends on [extrapolating]() emissions and GDP beyond 2100. 

# Gridding
The gridding routine is based off of [CEDS Module G](https://github.com/JGCRI/CEDS/wiki/User_Guide#7-module-g).

