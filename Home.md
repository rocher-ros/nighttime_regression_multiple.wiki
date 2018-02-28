# Introduction
The night time regression is a method used to calculate the gas transfer velocity in streams. The theory is that once photosynthesis ceases during the day, the oxygen concentration rises with a rate that is proportional to the reareation coefficient. Then, performing a linear regression  between the oxygen deficit and the rate of change of oxygen as independent variable, the slope of the regression is equal to the reareation coefficient, which is the gas transfer velocity not corrected by the depth. 
See the article "Primary production in Flowing waters" by Howard T. Odum for further details and a full theory.

## Some details
Several implementations use the whole night period, such as the function in the R package "StreamMetabolizer" (I couldn't find the details of the function), which causes weak regressions and often negative values. As an example, using that function produces this result:
![](https://github.com/gmrocher/nighttime_regression_multiple/blob/master/images/k_r2_m6_normal.png)


With R2 usually below 0.4, and many negative slopes which causes untrustable data. 
This function performs the regression for a shorter period of time (4h by default), and several of them during the night, in order to capture the precise instant when the O2 concentration drops . This improves vastly the results, with R2 usually higher than 0.6, and better relationships with predictors such as discharge.
![](https://github.com/gmrocher/nighttime_regression_multiple/blob/master/images/k_r2_m6_good.png)


In order to visually explore the regressions, the function also makes a plot (optionally) with the time series of O2, deltaO2, light and the regression.
![](https://github.com/gmrocher/nighttime_regression_multiple/blob/master/images/2016-07-11.png)

Then, selecting the days with the regressions that have an R2>0.7 (or any threshold), I cross them with discharge data and obtain a decent rating curve of k vs discharge, than can be used to interpolate daily k values.
 
![](https://github.com/gmrocher/nighttime_regression_multiple/blob/master/images/M6_good.png)

Comparing the values obtained with k600 from other methods (few propane releases, hydrulics equation as in Raymond 2012), obtained similar values.

## Disclaimer
Developed by G. Rocher-Ros (2017), for internal use at Umeå University. Any third party use is under the users' responsability. For any questions contact gerardrocher (at) gmail (dot) com

