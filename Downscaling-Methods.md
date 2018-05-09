## Linear downscaling method for land/agriculture related sectors 

The linear downscaling method is used for land/agriculture related sectors. These sectors are: Agricultural Waste Burning, Agriculture, Forest Burning, Grassland Burning, Peat Burning. Linear downscaling means that the fraction of regional emissions in each country are calculated for the base years (currently averaged over the previous 10-years for land-use emission sectors) and this stays constant over time for future emissions downscaling. 

## IPAT downscaling method for energy related sectors 

The IPAT downscaling method is based on the convergence method proposed by [*van Vuurren et al.(2007)*](https://www.sciencedirect.com/science/article/pii/S0959378006000501). The method first calculates emissions intensity in the base and convergence years using emissions (E) and GDP as follows: 

 (1) ![](https://latex.codecogs.com/gif.latex?EI_{t}&space;=&space;E_{t}/GDP_{t})  

See [Convergence Year Extrapolation](https://github.com/iiasa/emissions_downscaling/wiki/Convergence-Year-Extrapolation) for how we calculate E & GDP in the convergence year.

Also see below [Adjustments to Zero Base Year Emissions Intensities](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methods#adjustments-to-zero-base-year-emissions-intensities).

Then, calculate the emissions intensity growth rate. For countries with E>0 in the convergence year, we use the following equation:

(2) ![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;(\frac{EI_{R,CY}}{EI_{C,BY}})^{1/(CY-BY)})

[Modeling CO2 Emissions](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methods#modeling-co2-emissions) details modifications to equations 2.  

[Modeling Decreasing Emissions](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methods#modeling-decreasing-emissions) explains when and how we use two growth rates to capture mid-century increases in emissions.

For each time-step, we use the emissions intensity growth rate to calculate the preliminary emissions intensity. For case I, we use the following equation: 

(3) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}EI_{\_grC}) 

[Modeling CO2 Emissions](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methods#modeling-co2-emissions) details modifications to equations 3.  

Next we convert preliminary emissions intensities to preliminary emissions:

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



### Adjustments to Zero Base Year Emissions Intensities

In order to produce non-zero emissions trajectories for countries whose base year emissions are zero, we make adjustments to those countries' calculated Emissions Intensities. Without this adjustment, countries with zero emissions in the base year would have zero-valued downscaled emissions for the entire modeling period (See equations 1 & 2). 

We make adjustments to countries that have zero-valued base year emissions and have non-zero regional emissions. After adjusting these base year country-level emissions intensity values, the calculation proceeds as normal.

Adjusted emissions intensity values are calculated as 1/3 the minimum value among the other countries in the same IAM region. This means we cannot make any adjustments to countries whose regional emissions is zero. We also don't adjust emissions intensities for industrial sectors in order to reflect the low likelihood of industrial development in small island nations.

The adjusted values for zero-valued base year emissions intensities come from the following equation:

![](http://mathurl.com/y86nrp73.png)

### Modeling CO2 Emissions 
_*this also applies to any emissions that are zero or negative in the convergence year*_

Equation 2 becomes

(2a) ![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;\frac{EI_{R,CY}&space;-&space;EI_{C,BY}}{EI_{C,BY}}&space;*&space;\frac{1}{CY-BY}) 

Equation 3 becomes

(3a) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}&space;&plus;&space;EI^*_{C,t-1}&space;*&space;EI_{\_grC}) 

### Modeling Decreasing Emissions

When emissions at the end of the modeling period have fallen below base year emissions, the emissions intensity growth rate is a negative number, if one growth rate is calculated for the entire modeling period. Using a negative growth rate in downscaling emissions would fail  to capture any mid-century increases in emissions. Therefore, calculating and applying emissions intensity growth rates depends on whether emissions reach their peak value before the end of the modeling period. 

If emissions increase or decrease monotonically through 2100, we use a single growth rate in downscaling the modeling period, where the convergence year is indicated for SSP in _input/mappings/convergence_year_mappings.csv_. The parameters used in this calculation are given by : 

![](http://mathurl.com/ycssfjsy.png) where f() is either equation 2 or 2a, depending on convergence year emissions.

If emissions reach some peak value then decrease before 2100, we use two growth rates. 

The first one applies until the peak year. This growth rate is calculated using the following parameters:

![](http://mathurl.com/ycfd5zqa.png) where PY is the peak year and d = 2100 - CY.

The second growth rate applies from the peak year until the end of the modeling period. This growth rate is calculated using the following parameters:

![](http://mathurl.com/ycf5ssya.png)

Countries with zero-valued base year emissions that are unaffected by the adjustments outlined in [Adjustments to Zero Base Year Emissions](https://github.com/iiasa/emissions_downscaling/wiki/Downscaling-Methods/_edit#adjustments-to-zero-base-year-emissions-intensities) have a growth rate of zero. 

Countries in a region whose IAM emissions are a constant non-zero value over the modeling period have their emissions intensity growth rate set to zero in order to maintain the constant emissions output of the IAM. 