Sample output from python:

LinearRegression(copy_X=True, fit_intercept=True, n_jobs=1, normalize=False)\
The coefficient for WHITE18 is 0.15975682432988245\
The coefficient for BLACK18 is -0.004947068663319465\
The coefficient for HISPANIC18 is -0.04405350102292486\
The coefficient for ASIAN18 is -0.0708662424325792\
The coefficient for AMINDIAN18 is -0.285628918025526\
The coefficient for PISLAND18 is -7.179382795711594\
The coefficient for OTHER18 is -8.659267066397106\
The coefficient for OTHERMLT18 is -5.060188886142781\
The intercept for our model is 17.177238881539836\
The R-squared  is 0.1849728840917516\

![https://github.com/gerrymandr/regress_part_pref/blob/master/WI_map.png](https://github.com/gerrymandr/regress_part_pref/blob/master/WI_map.png)

Validating w/ R:
Call:
lm(formula = USSREP14 ~ WHITE18 + BLACK18 + HISPANIC18 + ASIAN18 + 
    AMINDIAN18 + PISLAND18 + OTHER18 + OTHERMLT18, data = shp_data)

Residuals:\
    Min      1Q  Median      3Q     Max \
-379.39  -84.38  -17.18   62.09  877.23 \

Coefficients:\
             Estimate Std. Error t value Pr(>|t|)  \  
(Intercept) 17.177239   2.583217   6.650 3.17e-11 ***\
WHITE18      0.159757   0.004490  35.578  < 2e-16 ***\
BLACK18     -0.004947   0.014822  -0.334 0.738568   \ 
HISPANIC18  -0.044054   0.017915  -2.459 0.013956 *  \
ASIAN18     -0.070866   0.053467  -1.325 0.185076  \  
AMINDIAN18  -0.285629   0.063937  -4.467 8.05e-06 ***\
PISLAND18   -7.179383   2.092596  -3.431 0.000605 ***\
OTHER18     -8.659267   1.675187  -5.169 2.42e-07 ***\
OTHERMLT18  -5.060189   1.112158  -4.550 5.46e-06 ***\
---\
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1\

Residual standard error: 124.3 on 6886 degrees of freedom\
Multiple R-squared:  0.185,	Adjusted R-squared:  0.184 \
F-statistic: 195.3 on 8 and 6886 DF,  p-value: < 2.2e-16\
