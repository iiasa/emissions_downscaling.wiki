Our downscaling methods track changes in country-level emissions (E) by assuming that the emissions intensity (EI=E/GDP) 
converges to the regional emissions intensity in that scenario's convergence year. As indicated by _input/mappings/convergence_year_mapping.csv_, the convergence year is always after 2100. This means we must extrapolate regional GDP and emissions in order to calculate (1) emissions intensity in the convergence year then (2) the emissions intensity growth rate (see Equations 2 & 2a in _Downscaling Methods_). 

For countries whose 2100 emissions are positive, we extrapolate emissions using the following equation:

![](http://mathurl.com/y99geuba.png)

For countries whose 2100 emissions are negative, we extrapolate emissions using the following equation:

![](http://mathurl.com/y9s7ysqw.png)

For all countries, we extrapolate GDP using the following equation:

![](http://mathurl.com/ybnejfgy.png)