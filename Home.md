# Introduction
The night time regression is a method used to calculate the gas transfer velocity in streams. The theory is that once photosynthesis ceases during the day, the oxygen concentration rises with a rate that is proportional to the reareation coefficient. Then, performing a linear regression  between the oxygen deficit and the rate of change of oxygen as independent variable, the slope of the regression is equal to the reareation coefficient, which is the gas transfer velocity not corrected by the depth. 
See the article "Primary production in Flowing waters" by Howard T. Odum for further details and a full theory.

## Some details
Several implementations use the whole night period, such as the function in the R package "StreamMetabolizer", which causes weak regressions and often negative values. As an example, using that function produces this result:

With R2 usually below 0.4, and many negative slopes which causes untrustable data. 
This function performs the regression for a shorter period of time (4h by default), and several of them during the night, in order to capture the precise instant when the O2 concentration rises correctly. This improves vastly the results, with R2 usually higher than R2, and better relationships with predictors such as discharge.


In order to visually explore the regressions, the function also makes (optionally) with the time series of O2, deltaO2, light and the regression.




