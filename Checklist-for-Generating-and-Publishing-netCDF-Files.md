## Checklist before generating new netCDF files
* If a new dataset is being created, then the version number should be incremented. This currently a manual setting inside the file `code/parameters/global_settings.R`.
* Ensure global `location` variable matches where the system is being run from.
* Ensure global `voc_speciation` variable is set correctly
* Unless intentionally debugging, make sure the `debug` flag in `exe/launch/launch_downscale_gridding.R` is set to `FALSE`


## Checklist before using netCDF files

Users should check a number of items before using or distributing netCDF files produced by this software.
* Check that the system ran and that new netCDF files were written to the directory `final-output/module-C/`. The creation date can also be found in the metadata's `history` variable.
* Confirm that global totals are equal before and after running the gridding routine. The directory `diagnostic-output/` contains difference files (these files end in `_DIFF`), a sample of which should be checked to assure that the original global totals match the gridded global totals.
* Visually check emission maps to verify that the sector order, where this is relevant, matches the metadata
* Visually check a sample of maps for unexpected hot spots or data holes.
* Check the diagnostic line graphs produced by the system for unexpected discontinuities or other issues. These are located in the `diagnostic-output/` directory and cover specific geographic areas.
* Metadata: Check that the names of the files, creation location, institution name, and version numbers have been set appropriately in the metadata. Tools such as [Panoply](https://www.giss.nasa.gov/tools/panoply/download/) or `ncdump` are helpful.