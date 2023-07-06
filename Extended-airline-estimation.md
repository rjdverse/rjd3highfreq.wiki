For this example, we use the files "usclaims.txt" and "edf.csv", provided in attachment
We explain below the different steps to estimate extended airline regression models

1. Load the package

````R
suppressPackageStartupMessages(library(rjd3highfreq))
usclaims<-read.table("usclaims.txt")
edf<-read.csv("edf.csv")
y1=log(usclaims[,1])
y2<-log(edf$y)
````

2. Estimate the regression model with an "extended airline" model as stochastic component

The user must specify the periodicities of the series (in this case, a fractional weekly period) and optionally the outliers that will be automatically detected (using the given critical value) and/or a user-defined regression matrix


````R
rslt_w1<-rjd3highfreq::fractionalAirlineEstimation(y1, periods=c(365.25/7), outliers=c("ao"), criticalValue = 6)
rslt_w2<-rjd3highfreq::fractionalAirlineEstimation(y1, periods=c(52), outliers=c("ao"), criticalValue = 6)

rslt_d1<-rjd3highfreq::fractionalAirlineEstimation(y2, periods=c(7), outliers=c("ao"), criticalValue = 6)
rslt_d2<-rjd3highfreq::fractionalAirlineEstimation(y2, periods=c(7, 365.25), outliers=c("ao"), criticalValue = 6)
````
[usclaims.txt](https://github.com/rjdemetra/rjd3highfreq/files/11969411/usclaims.txt)
[edf.csv](https://github.com/rjdemetra/rjd3highfreq/files/11969412/edf.csv)
