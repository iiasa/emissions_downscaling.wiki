Our downscaling methods tracks changes in country-level emissions (E) by assuming that the emissions intensity (EI=E/GDP) 
converges to the regional emissions intensity in that scenario's convergence year. As indicated by input/mappings/convergence_year_mapping.csv, the convergence year is always after 2100. This means we must extrapolate regional GDP and emissions in order to calculate the emissions intensity growth rate. 

For countries whose 2100 emissions are positive, we use the following extrapolation method:
![] (http://mathurl.com/y99geuba.PNG)


For countries whose 2100 emissions are negative, we use the following extrapolation method:

