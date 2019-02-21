The methodology used to downscale emissions data from native model regions to the country level is described below.

# Linear Downscaling

The linear downscaling is used for LUC and open burning sectors:

* Agricultural Waste Burning
* Agriculture
* Forest Burning
* Grassland Burning
* Peat Burning

In each time step, the following equation is used to downscale IAM regional emissions to country-level emissions. 

![](http://mathurl.com/y9oky4qf.png)

Under this method, the proportion of emissions for each country within a native model region remains the same over time. The overall level emissions, therefore, changes over time proportionately to the trend in the harmonized IAM data for that region.

# IPAT Downscaling

The IPAT downscaling method is used for the following sectors:
* Energy Sector
* Industrial Sector
* Waste
* Residential Commercial Other
* Transportation Sector
* Solvents Production and Application

Our routine is based on the convergence method proposed by [*van Vuurren et al.(2007)*](https://www.sciencedirect.com/science/article/pii/S0959378006000501). The method first calculates emissions intensity in the base and convergence years using emissions (E) and GDP as follows: 

 (1) ![](http://mathurl.com/y8fb2zzr.png)  

Note that E & GDP [in the convergence year are extrapolated](https://github.com/iiasa/emissions_downscaling/wiki/Convergence-Year-Extrapolation) from scenario data from 2090 to 2100.

Note also that we apply a special case where [emissions intensities are zero in the base year](#adjustments-to-zero-base-year-emissions-intensities).

Then, calculate the emissions intensity growth factor. For countries with E>0 in the convergence year, we use the following equation:

(2) ![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;(\frac{EI_{R,CY}}{EI_{C,BY}})^{1/(CY-BY)})

For each time-step, we use the emissions intensity growth factor to calculate the preliminary emissions intensity (The growth factor is 1 + the annualized growth rate.). For case I, we use the following equation: 

(3) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}EI_{\_grC}) 

Next we convert preliminary emissions intensities to preliminary emissions by multiplying the previous year's emission intensity by the emission intensity growth factor:

(4) ![](https://latex.codecogs.com/gif.latex?E^*_{C,t}&space;=&space;EI^*_{C,t}GDP_{C,t}) 


At this point in the calculation, we can find the difference between the IAM regional emissions and our preliminary calculated regional emissions: 

(5) ![](http://mathurl.com/yc95auyx.png)

The share of this difference attributed to each country is given by the following proportion:

(6) ![](http://mathurl.com/ya4xyatd.png)

Finally the country emission level can be calculated as: 

(7) ![](http://mathurl.com/y7vkxez9.png)

[Modeling Decreasing Emissions](#modeling-decreasing-emissions) explains how we use two growth rates to capture the transition from increasing to decreasing regional emission trends.

[Modeling CO2 Emissions](#modeling-co2-emissions) details modifications to equations 2 & 3 in the case of CO2 emissions, which can have negative values.  

### <a name="adjustments-to-zero-base-year-emissions-intensities">Adjustments to Zero Base Year Emissions Intensities</a>

In order to produce non-zero emissions trajectories for countries whose base year emissions are zero, we make adjustments to those countries' calculated Emissions Intensities. Without this adjustment, countries with zero emissions in the base year would have zero-valued downscaled emissions for the entire modeling period (See equations 1 & 2). 

We make adjustments to countries that have zero-valued base year emissions and have non-zero regional emissions. After adjusting these base year country-level emissions intensity values, the calculation proceeds as normal.

Adjusted emissions intensity values are calculated as 1/3 the minimum value among the other countries in the same IAM region. This means we cannot make any adjustments to countries whose regional emissions is zero. We also don't adjust emissions intensities for industrial sectors in order to reflect the low likelihood of industrial development in small island nations.

The adjusted values for zero-valued base year emissions intensities come from the following equation:

![](http://mathurl.com/y86nrp73.png)

### <a name="modeling-co2-emissions">Modeling CO2 Emissions</a>

_*this also applies to any emissions that are zero or negative in the convergence year*_

Equation 2 becomes

(2a) ![](http://mathurl.com/y9bda7mr.png) 

Equation 3 becomes

(3a) ![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}&space;&plus;&space;EI^*_{C,t-1}&space;*&space;EI_{\_grC}) 

### <a name="modeling-decreasing-emissions">Modeling Decreasing Emissions</a>
_*this applies to any CO2 emissions or emissions that are zero or negative in the convergence year*_

When emissions at the end of the modeling period have fallen below base year emissions, the emissions intensity growth rate is a negative number, if one growth rate is calculated for the entire modeling period. Using a negative growth rate in downscaling emissions would fail  to capture any mid-century increases in emissions. Therefore, calculating and applying emissions intensity growth rates depends on whether emissions reach their peak value before the end of the modeling period. 

If emissions increase or decrease monotonically through 2100, we use a single growth rate in downscaling the modeling period, where the convergence year is indicated for SSP in _input/mappings/convergence_year_mappings.csv_. The parameters used in this calculation are given by : 

![](http://mathurl.com/ycssfjsy.png) where f() is either equation 2 or 2a, depending on convergence year emissions.

If emissions reach some peak value then decrease before 2100, we use two growth rates. 

The first one applies until the peak year. This growth rate is calculated using the following parameters:

![](http://mathurl.com/ycfd5zqa.png) where PY is the peak year and d = 2100 - CY.

The second growth rate applies from the peak year until the end of the modeling period. This growth rate is calculated using the following parameters:

![](http://mathurl.com/ycf5ssya.png)

Countries with zero-valued base year emissions that are unaffected by the adjustments outlined in [Adjustments to Zero Base Year Emissions](#adjustments-to-zero-base-year-emissions-intensities) have a growth rate of zero. 

Countries in a region whose IAM emissions are a constant non-zero value over the modeling period have their emissions intensity growth rate set to zero in order to maintain the constant emissions output of the IAM. 