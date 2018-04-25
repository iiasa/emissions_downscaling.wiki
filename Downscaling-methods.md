## Linear downscaling method for land/agriculture related sectors 

The linear downscaling method is used for land/agriculture related sectors. These sectors are: Agricultural Waste Burning, Agriculture, Forest Burning, Grassland Burning, Peat Burning. Linear downscaling means that the fraction of regional emissions in each country are calculated for the base years (currently averaged over the previous 10-years for land-use emission sectors) and this stays constant over time for future emissions downscaling. 

## IPAT downscaling method for energy related sectors 

The IPAT downscaling method is based on the convergence method proposed by [*van Vuurren et al.(2007)*](https://www.sciencedirect.com/science/article/pii/S0959378006000501). The method first calculates emissions intensity in the base and convergence years using emissions (E) and GDP as follows: 

 (1) ![](https://latex.codecogs.com/gif.latex?EI_{t}&space;=&space;E_{t}/GDP_{t})  

_(See "Adjustments to base year emissions intensities")_



Then, calculate the emissions intensity growth rate: 

(2) ![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;(\frac{EI_{R,CY}}{EI_{C,BY}})^{1/(CY-BY)})

and use the emissions intensity growth rate to calculate Preliminary Emission Intensity in time step t:

(3) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}EI_{\_grC}) 

_(See "Carbon Dioxide" for modifications to Eqn's 2 & 3)_

_(See "Modeling Decreasing Emissions")_

Preliminary Emissions (E) is given by

(4) ![](https://latex.codecogs.com/gif.latex?E^*_{C,t}&space;=&space;EI^*_{C,t}GDP_{C,t}) 



At this point in the calculation, we can find the difference between the IAM regional emissions and our preliminary calculated regional emissions: 

(5) ![](https://latex.codecogs.com/gif.latex?Diff_{R,t}&space;=&space;EI_{R,t}GDP_{R,t}&space;-&space;\sum_{C}EI^*_{C,t}GDP_{C,t})

which becomes: 

![](https://latex.codecogs.com/gif.latex?Diff_{R,t}&space;=&space;E_{R,t}&space;-&space;\sum_{C}E^*_{C,t}) 



The share of this difference attributed to each country is given by the following proportion:

(6) ![](https://latex.codecogs.com/gif.latex?E_{\_shC,t}&space;=&space;\frac{GDP_{pcC,t}POP_{C,t}EI^*_{C,t}}{\sum_{CinR}GDP_{pcC,t}POP_{C,t}EI^*_{C,t}})

Which becomes:

![](https://latex.codecogs.com/gif.latex?E_{\_shC,t}&space;=&space;\frac{GDP_{C,t}EI^*_{C,t}}{\sum_{CinR}GDP_{C,t}EI^*_{C,t}}) 



Finally the country emission level can be calculated as: 

(7) ![](https://latex.codecogs.com/gif.latex?E_{C,t}&space;=&space;E^*_{C,t}&space;&plus;&space;E^*_{C,t}Diff_{R}E_{\_shC,t}) 



### Adjustments to Base Year Emissions Intensities

This calculation produces non-zero emissions trajectories only for sectors whose base year emissions are non-zero (See Eq. 1). In order to produce non-zero emissions trajectories for sectors whose base year emissions are zero, we make adjustments to those sectors' calculated Emissions Intensities. 

First, this adjustment isn't applied to industrial sectors. This is to reflect the low likelihood of industrial development in many small island nations.

Second, the adjustment is calculated from the set of countries' emissions for the same sector in the same IAM region. This means we cannot make an adjustment to countries whose regional emissions is also zero. 

We make adjustments to the country sectors that (1) don't fall into these two categories and (2) have zero-valued base year emissions. The adjusted values are calculated from country sectors that (1) don't fall into these two categories and (2) have non-zero-valued base year emissions. 

The adjusted values for zero-valued base year emissions intensities come from the following equation:

![](http://www.sciweavers.org/upload/Tex2Img_1523978640/eqn.png)

### Carbon Dioxide*

*_Note that this form is also used for any sector/emissions where values are <= zero in the convergence year_

For CO2, in order to handle possible negative emissions in convergence year, equation (2) becomes: 

(2a) ![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;\frac{EI_{R,CY}&space;-&space;EI_{C,BY}}{EI_{C,BY}}&space;*&space;\frac{1}{CY-BY}) 

And equation (3) becomes: 

(3a) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}&space;&plus;&space;EI^*_{C,t-1}&space;*&space;EI_{\_grC}) 

### Modeling Decreasing Emissions

When emissions at the end of the modeling period have fallen below base year emissions, the emissions intensity growth rate is a negative number if one growth rate is calculated for the entire modeling period. If this negative growth rate is used in downscaling near-term emissions values, our methodology doesn't capture mid-century increases in emissions. Therefore, calculating and applying emissions intensity growth rates depends on whether emissions reach their peak value before the end of the modeling period (2100). 

If emissions increase or decrease monotonically through 2100, we use a single growth rate in downscaling the modeling period, where the convergence year is indicated for SSP in input/mappings/convergence_year_mappings.csv. 

If emissions reach some peak value then decrease before 2100, we use two growth rates. The first one is positive and applied up until the year of the peak. This growth rate is calculated using the original base year and a convergence year displaced from the peak year by the value indicated in input/mappings/convergence_year_mappings.csv. The convergence year EI-value used is the EI for the peak year. The second growth rate is negative and applies to the end of the modeling period. This growth rate is calculated using the peak year as base year and the convergence year indicated for SSP in input/mappings/convergence_year_mappings.csv. 

Countries with zero-valued base year emissions that are unaffected by the adjustments outlined in "Adjustements to Zero Base Year Emissions" have a growth rate of zero. 

Countries in a region whose IAM emissions are a constant non-zero value over the modeling period have their emissions intensity growth rate set to zero in order to maintain the constant emissions output of the IAM. 