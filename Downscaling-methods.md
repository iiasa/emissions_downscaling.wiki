## Linear downscaling method for land/agriculture related sectors 

The linear downscaling method is used for land/agriculture related sectors. These sectors are: Agricultural Waste Burning, Agriculture, Forest Burning, Grassland Burning, Peat Burning. Linear downscaling means that the fraction of regional emissions in each country are calculated for the base years (currently averaged over the previous 10-years for land-use emission sectors) and this stays constant over time for future emissions downscaling. 

## IPAT downscaling method for energy related sectors 

The IPAT downscaling method is based on the convergence method proposed by [*van Vuurren et al.(2007)*](https://www.sciencedirect.com/science/article/pii/S0959378006000501). The method first calculated emission intensity for base year and convergence year using emission level(E) and GDP as follow: 

![](https://latex.codecogs.com/gif.latex?EI_{t}&space;=&space;E_{t}/GDP_{t})(1) 

_(See "Adjustments to base year emissions intensities")_

Then calculate emission intensity growth rate: 

![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;(\frac{EI_{R,CY}}{EI_{C,BY}})^{1/(CY-BY)}) (2)

Then use the emission intensity growth rate to calculate Preliminary Emission Intensity for year ![](https://latex.codecogs.com/gif.latex?t): 

![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}EI_{\_grC}) (3)

So preliminary emission level(E) can be calculated as:

![](https://latex.codecogs.com/gif.latex?E^*_{C,t}&space;=&space;EI^*_{C,t}GDP_{C,t}) (4)

Then the method calculate the difference between the regional emissions values and the sum of country emissions as: 

![](https://latex.codecogs.com/gif.latex?Diff_{R,t}&space;=&space;EI_{R,t}GDP_{R,t}&space;-&space;\sum_{C}EI^*_{C,t}GDP_{C,t})

which becomes: 

![](https://latex.codecogs.com/gif.latex?Diff_{R,t}&space;=&space;E_{R,t}&space;-&space;\sum_{C}E^*_{C,t}) (5)

So the difference share for each country can be calculated as: 

![](https://latex.codecogs.com/gif.latex?E_{\_shC,t}&space;=&space;\frac{GDP_{pcC,t}POP_{C,t}EI^*_{C,t}}{\sum_{CinR}GDP_{pcC,t}POP_{C,t}EI^*_{C,t}})

Which becomes:

![](https://latex.codecogs.com/gif.latex?E_{\_shC,t}&space;=&space;\frac{GDP_{C,t}EI^*_{C,t}}{\sum_{CinR}GDP_{C,t}EI^*_{C,t}}) (6)

Finally the country emission level can be calculated as: 

![](https://latex.codecogs.com/gif.latex?E_{C,t}&space;=&space;E^*_{C,t}&space;&plus;&space;E^*_{C,t}Diff_{R}E_{\_shC,t}) (7)

### Adjustments to Base Year Emissions Intensities

This calculation produces non-zero emissions trajectories only for sectors whose base year emissions are non-zero (See Eq. 1). In order to produce non-zero emissions trajectories for sectors whose base year emissions are zero, we make adjustments to those sectors' calculated Emissions Intensities. 

First, this adjustment isn't applied to industrial sectors. This is to reflect the low likelihood of industrial development in many small island nations 

Second, the adjustment is calculated from the set of countries' emissions for the same sector in the same IAM region. This means we cannot make an adjustment to countries whose regional emissions is also zero. 

We make adjustments to the country sectors that (1) don't fall into these two categories and (2) have zero-valued base year emissions. The adjusted values are calculated from country sectors that (1) don't fall into these two categories and (2) have non-zero-valued base year emissions. 

The adjusted values for zero-valued base year emissions intensities come from the following equation:
![](http://bit.ly/2vmTMmD)

### Carbon Dioxide*



*_Note that this form is also used for any sector/emissions where values are <= zero in the convergence year_

For CO2, in order to handle possible negative emissions in convergence year, equation (2) becomes: 

![](https://latex.codecogs.com/gif.latex?EI_{\_grC}&space;=&space;\frac{EI_{R,CY}&space;-&space;EI_{C,BY}}{EI_{C,BY}}&space;*&space;\frac{1}{CY-BY}) (2a)

And equation (3) becomes: 

![](https://latex.codecogs.com/gif.latex?EI^*_{C,t}&space;=&space;EI^*_{C,t-1}&space;&plus;&space;EI^*_{C,t-1}&space;*&space;EI_{\_grC}) (3a)

 