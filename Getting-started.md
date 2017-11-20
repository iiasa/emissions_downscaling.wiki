The downscalling and gridding module can be started using launchpad script `launch_downscaling_gridding.R` stored in `./exe/launchpad` folder. 

The launchpad script contains environment settings for each downcsalling/gridding run and will source downscalling scripts and gridding scripts in correct order to produce desired outputs. 

The launchpad script can be opened in R/Rstudio and run line by line for debugging purposes. Or it can be invoked through command line in below format for production run:

```
Rscript <launch_downscaling_gridding.R> <model_name> <harmonization_type> <absolute_path_to_input_xlsx_file> <absolute_path_to_the_downscalling_output_directory> <absolute_path_to_the_gridding_output_directory> <gridding_flag> --nosave --no-restore
```

The `model_name` has five valid options: `GCAM4`, `REMIND-MAGPIE`, `MESSAGE-GLOBIOM`, `IMAGE`, `AIM`.  

The `harmonization_type` has three valid options: `Harmonized`, `Harmonized-DB`, and `Unharmonized`.

The `gridding_flag` controls whether gridding module will be run or not. If gridded future emissions are desire, use `gridding` as the `gridding_flag` value. Otherwise, any value but `gridding` will not allow gridding moudle to run. 
