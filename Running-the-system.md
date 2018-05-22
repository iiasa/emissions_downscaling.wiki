# R Package Dependencies

The following R packages are needed for running module-B scripts:
```
libs <- c( "ggplot2", "lubridate", "scales", "magrittr", "pbapply", "plyr", "dplyr", "reshape", "stringr", "XML", "readxl", 'zoo', 'tools', 'tidyr', 'digest', 'netcdf4', 'sp', "geosphere" )
```
Run this code to see what packages you need to install
```
libs.installed <-  lapply(.libPaths(), function(lib) {
  pkgs <- dir(lib)
  libs[libs %in% pkgs]
}) %>% unlist()
```

# Before running the routine

Make sure to place the IAM emissions data in the `input/IAM_emissions/` directory, and the CEDS historical emissions in `input/reference_emissions/CEDS_CMIP6_to_2015`.

# Running from the command line

The downscaling and gridding module can be run using the launchpad script `launch_downscaling_gridding.R` stored in `emissions_downscaling/exe/launchpad` folder. The launchpad script contains environment settings for each downscaling/gridding run and will source downscaling scripts and gridding scripts in correct order to produce desired outputs. 

You can invoke this script through the command line using the following script (note that the script's working directory is `emissions_downscaling/input/

```
Rscript launch_downscaling_gridding.R <model_name> <harmonization_type> IAM_emissions/input_file_name.xlsx ../final-output/module-B/ ../final-output/module-C/ <gridding_flag> <twoGrowthRates> --nosave --no-restore
```

* The `model_name` has five valid options: `GCAM4`, `REMIND-MAGPIE`, `MESSAGE-GLOBIOM`, `IMAGE`, `AIM`.  New model names must be added to input/mappings/master_config.csv 
* The `harmonization_type` has three valid options: `Harmonized`, `Harmonized-DB`, and `Unharmonized`. Note that the user is responsible for making sure the input data is of the type specified here. You will encounter an error in the first processing script of module-B if you indicate the wrong harmonization_type.
* Your input `xlsx` file should be held in `input/IAM_emissions/`. See [Input File Format](https://github.com/iiasa/emissions_downscaling/wiki/Input-File-Format).
* `module-B/` contains downscaling output. 
* `module-C/` contains gridding output. 
* The `gridding_flag` controls whether gridding module will be run or not. Use `gridding` as the `gridding_flag` value to produce gridded future emissions. Note that production of gridded output requires more memory and time than downscaling. Use any other value if you do not wish to produce gridded output. 
* `twoGrowthRates` is a logical (`TRUE` \ `FALSE`) that controls whether the routine applies two growth rates to capture mid-century increases in regional emissions. Methodology detailed [here](https://github.com/iiasa/emissions_downscaling/wiki/IPAT-Downscaling#modeling-decreasing-emissions). 

# Running from RStudio

You can also run the launchpad script line-by-line for debugging purposes in RStudio. Make sure to set the `debug` variable to `TRUE` and store the arguments usually provided via command line in the variable `args_from_makefile`. 

