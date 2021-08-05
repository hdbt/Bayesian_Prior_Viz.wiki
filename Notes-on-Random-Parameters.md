### [beta](https://de.wikipedia.org/wiki/Beta-Verteilung)
* shape parameter 1: 0.5
* shape parameter 2: 0.5
### [Cauchy](https://de.wikipedia.org/wiki/Cauchy-Verteilung)
* Range: 10
* location Parameter: 0
* scale Parameter: 1
### [Exponential](https://de.wikipedia.org/wiki/Exponentialverteilung)
* Range: 10
* Rate Parameter: 0.5
### [Gamma](https://de.wikipedia.org/wiki/Gammaverteilung)
* Range: 10
* Shape parameter: 1
* Rate parameter: 0.5
### [HalfCauchy](https://stats.stackexchange.com/questions/237847/what-are-the-properties-of-a-half-cauchy-distribution)
* Range: 10
* location parameter: 0
* scale parameter: 1
### [Inverse-Chi-Squared](https://en.wikipedia.org/wiki/Inverse-chi-squared_distribution)
* Range: 10
* shape Parameter: 2
* scale Parameter: 1
### [LogitNnormal](https://en.wikipedia.org/wiki/Logit-normal_distribution)
* Range: 10
* mu parameter: 1
* SD: 1
### [LogNormal](https://de.wikipedia.org/wiki/Logarithmische_Normalverteilung)
* Range: 10
* Mean of log: 0
* SD of log: 1
### [Normal](https://de.wikipedia.org/wiki/Normalverteilung)
* Range: 10
* Mean: 0
* SD: 1
### [t-verteilung](https://de.wikipedia.org/wiki/Studentsche_t-Verteilung)
* Range: 10
* Mode (mean?): 0
* SD: 1
* df:3 
### [Uniform](https://de.wikipedia.org/wiki/Stetige_Gleichverteilung)
* Range: 10
* Lower Bound: 0
* Upper Bound: 1



`   dist<-if(input$distType=='Continuous'){``
       ``switch(input$dist,``
              ``Normal = dnorm,``
              ``Uniform = dunif,``
              ``LogNormal = dlnorm,``
              ``Exponential = dexp,``
              ``Gamma=dgamma,``
              ``t = dst,``
              ``Beta=dbeta,``
              ``Cauchy=dcauchy,``
              ``HalfCauchy=dCustomHalfCauchy,``
              ``InverseGamma=dinvgamma,``
              ``InverseChiSquared=dCustomInverseChiSquared,``
              `LogitNormal=dlogitnorm,`
              `dnorm) `
