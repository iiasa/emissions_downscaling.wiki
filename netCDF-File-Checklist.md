# Checklist before using netCDF files

Users should check a number of items before using or distributing netCDF files produced by this software.
* Check that the system ran and that new netCDF files were produced (the file metadata :history item will contain the creation date.)
* Checksum files are created for each netCDF. A sample of files should be checked to assure that global totals are equal to the checksum file totals.
* Visually check emission maps to verify that the sector order, where this is relevant, matches the metadata
* Visually check a sample of maps for: unexpected hot spots or data holes
* Check the diagnostic line graphs produced by the system for unexpected discontinuities or other issue
* Metadata: Check that the names of the files, creation location, institution name, and version numbers have been set appropriately in the metadata.
* If a new dataset has been created, then the version number should be incremented. This currently a manual setting inside the system.