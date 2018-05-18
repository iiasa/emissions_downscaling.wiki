Your input IAM data file should be saved as an `xlsx` in the directory `input/IAM_emissions/'. It should have the following columns (capitalization doesn't matter):
* `Model`
* `Scenario`
* `Region`
* `Variable`
* `Units` (Emissions should be reported in 'Mt' exclusively)
* years (see below)

Your file should be saved in 'wide'-format, meaning each year's data is stored in its own column. Your input file should have the following year-columns : 2015, 2020, 2030, 2040, 2050, 2060, 2070, 2080, 2090, 2100. Our system interpolates the IAM data so that downscaling outputs annual, country-level emissions.

If necessary, your input data file can hold multiple scenarios, multiple models, or both. 

Your variables should follow IIASA-style formatting. For example, if you were downscaling from CEDS9 sectors using model data of the type Harmonized-DB, your variables should look something like `CEDS+|9+ Sectors|Emissions|CO2|Energy Sector|Harmonized-DB`. This is important for our sector-mapping files to work properly. 