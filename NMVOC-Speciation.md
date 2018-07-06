## Overview
NMVOC emissions are downscaled as a bulk species by default, however it is possible to run with NMVOC speciation as well. To specify whether speciation should be done, edit the parameter `voc_speciation` to one of the following:
* `all`  - Do NMVOC speciation along with all other emissions
* `only` - Do NMVOC speciation and no other emissions
* `none` - Do not do NMVOC speciation

### Anthropogenic Sub-species Groups
NMVOC emissions are split into the following 23 species groups for anthropogenic emissions:


|VOC_id |VOC_name |molecular weight|
|-------|---------|----------------|
|VOC1	|alcohols	|46.2	|
|VOC2	|ethane	|30	|
|VOC3	|propane	|44	|
|VOC4	|butanes	|57.8	|
|VOC5	|pentanes	|72	|
|VOC6	|hexanes_plus_higher_alkanes	|106.8	|
|VOC7	|ethene	|28	|
|VOC8	|propene	|42	|
|VOC9	|ethyne	|26	|
|VOC12	|other_alkenes_and_alkynes	|67	|
|VOC13	|benzene	|78	|
|VOC14	|toluene	|92	|
|VOC15	|xylene	|106	|
|VOC16	|trimethylbenzenes	|120	|
|VOC17	|other_aromatics	|126.8	|
|VOC18	|esters	|104.7	|
|VOC19	|ethers	|81.5	|
|VOC20	|chlorinated_hydrocarbons	|138.8	|
|VOC21	|methanal	|30	|
|VOC22	|other_alkanals	|68.8	|
|VOC23	|ketones	|75.3	|
|VOC24	|acids	|59.1	|
|VOC25	|other_voc	|68.9	|

It is assumed that isoprene (number 10) and terpenes (number 11) are not emitted in significant quantities by anthropogenic sources, and are not included in the anthropogenic split.


### Open Burning Sub-species Groups
NMVOC emissions are split into the following 25 species groups for open burning emissions:


|VOC_id |VOC_name |molecular weight|
|-------|---------|----------------|
|VOC01 |C2H6 |30.07 |
|VOC02 |CH3OH |32.04 |
|VOC03 |C2H5OH |46.07 |
|VOC04 |C3H8 |44.1 |
|VOC05 |C2H2 |26.04 |
|VOC06 |C2H4 |28.05 |
|VOC07 |C3H6 |42.08 |
|VOC08 |C5H8 |68.12 |
|VOC09 |C10H16 |136.24 |
|VOC10 |C7H8 |92.14 |
|VOC11 |C6H6 |78.11 |
|VOC12 |C8H10 |106.17 |
|VOC13 |Toluene_lump |12 |
|VOC14 |Higher_Alkenes|12 |
|VOC15 |Higher_Alkanes|12 |
|VOC16 |CH2O |30.03 |
|VOC17 |C2H4O |44.05 |
|VOC18 |C3H6O |58.08 |
|VOC19 |C2H6S |62.07 |
|VOC20 |HCN |27.02 |
|VOC21 |HCOOH |47.02 |
|VOC22 |CH3COOH |60.05 |
|VOC23 |MEK |72.11 |
|VOC24 |CH3COCHO |72.06 |
|VOC25 |HOCH2CHO |60.05 |


### Methods
The split between these 23 categories was done by extracting from the 0.5 degree gridded RETRO speciation files (retro_nmvoc_ratio.zip) downloaded from the HTAPv2 wiki web site. Sector-specific speciation profiles were extracted for each country and, where necessary, re-normalized to sum to 1. These profiles were applied to each country and sector in the CEDS emissions data. The profiles are held constant over time.

Note that these are the same species groups that were used in the CMIP5 emissions dataset (Lamarque et al. 2010).

### Aircraft VOC Speciation

Speciated VOC files for speciated aircraft emissions are not calculated due to the relatively low rate of emissions and the large size of the files that would result. A suggested speciation for aircraft emissions is provided below as used in EDGAR (thanks to Greet Maenhout). Two profiles are provided, Takeoff_landing, and Aircraft_Exhaust. We suggest, for simplicity, applying the Takeoff_landing profile to the lowest two layers (0.305 km and 0.915 km) in the aircraft emissions file.

#### Profiles for aircraft emissions	

This profile can be used for aircraft exhausts	

|VOC_species	|weight (%)|
|---------------|----------|
|Pentanes	|0.19801|
|Trimethylbenzenes	|0.510026|
|Methylbenzene		|0.642032|
|Ethane		|0.521026|
|Dimethylbenzenes	|0.448022|
|Benzene		|1.681084|
|Alkanones		|0.369018|
|Alkanols		|1.80509|
|Other alk(adi)enes/alkynes	|13.35667|
|Other alkanals	|21.9461|
|Ethene		|15.46177|
|Propane	|0.078004|
|Propene	|4.534227|
|Ethyne		|3.939197|
|Hexanes and higher	|18.11991|
|Other aromatics	|4.079204|
|Methanal		|12.31062|
	
This profile can be used for Aircraft Landing/Takeoff	

|VOC_species	|weight (%)|
|---------------|----------|
|Methanal	|15.87872	|
|Methylbenzene	|0.550253	|
|Propene	|5.154408	|
|Propane	|0.224593	|
|Pentanes	|0.213363	|
|Other aromatics	|2.930938|
|Other alkanals		|12.5772|
|Ethyne		|4.143739	|
|Other		|13.21729	|
|Ethane		|1.033127	|
|Hexanes and higher	|10.66816	|
|Ethene		|17.40595	|
|Dimethylbenzenes	|0.494104	|
|Alkanones		|3.290286	|
|Alkanols		|2.032566	|
|Other alk(adi)enes/alkynes		|8.175182	|
|Benzene		|2.010107	|

Data source: USEPA SPECIATE 4.4 database	
 http://cfpub.epa.gov/si/speciate/ 