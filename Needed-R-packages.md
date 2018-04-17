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

libs[! libs %in% libs.installed]
```