The downscaling scripts can be run using the the 'launchpad' script under exe folder. 

The launchpad script itself can be run within R by sourcing the script or invoked through command line as: 

Rscript <downscaling_launchpad.R> <model_name> <harmonization_type> <absolute_path_to_the_snapshot> <absolute_path_to_the_output_directory> --nosave --no-restore

The <harmonization_type> has three valid options: Harmonized, Harmonized-DB, and Unharmonized. 

For example:

Rscript /yourpath/emissions_downscaling/exe/launchpad/launch_downscaling.R GCAM4 Harmonized-DB /path_to_snapshot_file /directory_to_store_downscaled_results --nosave --no-restore