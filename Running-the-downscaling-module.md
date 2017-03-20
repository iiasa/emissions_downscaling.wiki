The downscaling scripts can be run using the the 'launchpad' script under exe folder. 

The launchpad script itself can be run within R by sourcing the script or invoked through command line as: 

Rscript path_to_the_launchpad target_iam --nosave --no-restore

For example:

Rscript /yourpath/emissions_downscaling/exe/launchpad/launch_downscaling.R GCAM4 --nosave --no-restore