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

library(rjd3toolkit)

FR_Calendar <- national_calendar(list(
  fixed_day(5,8),
  fixed_day(7, 14),
  special_day('NEWYEAR'),
  special_day('CHRISTMAS'),
  special_day('CHRISTMAS', 1),
  special_day('MAYDAY'),
  easter_day(1), # Easter Monday
  special_day('ASCENSION'),
  special_day('WHITMONDAY'),
  special_day('ASSUMPTION'),
  special_day('ALLSAINTSDAY'),
  special_day('ARMISTICE')))

hol<-holidays(FR_Calendar, "1996-01-01", length = length(y2), type = "Skip")

rslt_d1<-rjd3highfreq::fractionalAirlineEstimation(y2, periods=c(7), x=hol, outliers=c("ao"), criticalValue = 8)
rslt_d2<-rjd3highfreq::fractionalAirlineEstimation(y2, periods=c(7, 365.25), x=hol, outliers=c("ao"), criticalValue = 8)````
[usclaims.txt](https://github.com/rjdemetra/rjd3highfreq/files/11969411/usclaims.txt)
[edf.csv](https://github.com/rjdemetra/rjd3highfreq/files/11969412/edf.csv)
