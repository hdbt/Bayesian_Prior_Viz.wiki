### [beta](https://de.wikipedia.org/wiki/Beta-Verteilung)
* shape parameter 1: 0.5 5 1 2 2
* shape parameter 2: 0.5 1 3 2 5
### [Cauchy](https://de.wikipedia.org/wiki/Cauchy-Verteilung)
* Range: 10
* location Parameter: 0
* scale Parameter: 1
### [Exponential](https://de.wikipedia.org/wiki/Exponentialverteilung)
* Range: 10
* Rate Parameter: 0.5 0.2
### [Gamma](https://de.wikipedia.org/wiki/Gammaverteilung)
* Range: 10
* Shape parameter: 1   2
* Rate parameter:  0.5 2
### [HalfCauchy](https://stats.stackexchange.com/questions/237847/what-are-the-properties-of-a-half-cauchy-distribution)
* Range: 10
* location parameter: 0
* scale parameter: 1
### [Inverse-Gamma](https://en.wikipedia.org/wiki/Inverse-gamma_distribution)
* Range: 10
* shape Parameter: 2
* scale Parameter: 1
### [Inverse-Chi-Squared](https://en.wikipedia.org/wiki/Inverse-chi-squared_distribution)
* Range: 10
* df: 3
### [LogitNnormal](https://en.wikipedia.org/wiki/Logit-normal_distribution)
* Range: 10
* mu parameter: 1
* SD: 1 3 2 0.5
### [LogNormal](https://de.wikipedia.org/wiki/Logarithmische_Normalverteilung)
* Range: 10
* Mean of log: 0
* SD of log: 1 0.1 10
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



***


##  Parameter Variable Names

* `n = Range`
* `normal_mu = Mean`
* `normal_sigma = Standard deviation`
* `uniform_a = Lower Bound`
* `uniform_b = Upper Bound`
* `lognormal_mu = Mean of log`
* `lognormal_sigma = Standard deviation of log`
* `exponential_rate = Rate parameter`
* `gamma_shape = Shape Parameter`
* `gamma_rate = Rate parameter`
* `t_mu = mode`
* `t_sigma = sigma parameter`
* `t_nu = degrees of freedom`
* `beta_a = Shape Parameter 1`
* `beta_b = Shape Parameter 2`
* `cauchy_location = location parameter`
* `cauchy_scale = scale parameter`
* `halfcauchy_location = location parameter`
* `halfcauchy_scale = scale parameter`
* `inversegamma_shape = shape parameter`
* `inversegamme_scale = scale parameter`
* `inversechisquared_df = degrees of freedom`
* `logitnormal_mu = mu parameter`
* `logitnormal_sigma = sigma parameter`

***

## Strategy for updating semi-random parameters
update input via JS on UI

     tags$script("
     Shiny.addCustomMessageHandler('rhm_click', function(value) {
     //Shiny.setInputValue('dist', 'Normakl');
     Shiny.setInputValue('n', value[0]);
     Shiny.setInputValue('normal_mu', value[1]);
     Shiny.setInputValue('normal_sigma', value[2]);
     Shiny.setInputValue('uniform_a', value[3]);
     Shiny.setInputValue('uniform_b', value[3]);
     Shiny.setInputValue('lognormal_mu', value[3]);
     Shiny.setInputValue('lognormal_sigma', value[3]);
     Shiny.setInputValue('exponential_rate', value[3]);
     Shiny.setInputValue('gamma_shape', value[3]);
     Shiny.setInputValue('gamma_rate', value[3]);
     Shiny.setInputValue('t_mu', value[3]);
     Shiny.setInputValue('t_sigma', value[3]);
     Shiny.setInputValue('t_nu', value[3]);
     });
     "),

Input values are generated as a list feeded through the sessions Handler

    observeEvent(input$dist, {
       session$sendCustomMessage("rhm_click", list(100,2,4,8))
       print(" observed!")
    })

distribution is set via a reactive `dist`object.

    data <- reactive({
      #rewrite to random process ----
      
      print(structure(input$n)) 
      
     dist<-#if(input$distType=='Continuous'){
        dnorm
       # switch(input$dist,
       #        Normal = dnorm,
       #        Uniform = dunif,
       #        LogNormal = dlnorm,
       #        Exponential = dexp,
       #        Gamma=dgamma,
       #        t = dst,
       #        Beta=dbeta,
       #        Cauchy=dcauchy,
       #        HalfCauchy=dCustomHalfCauchy,
       #        InverseGamma=dinvgamma,
       #        InverseChiSquared=dCustomInverseChiSquared,
       #        LogitNormal=dlogitnorm,
       #        dnorm)
     #}
     #
     #   else if (input$distType=='Discrete'){
     #   switch(input$dist1,
     #          Bernoulli=dbern,
     #          BetaBinomial=dCustomBetaBinomial,
     #          Binomial=dbinom,
     #          DiscreteUniform=dunifdisc,
     #          Poisson=dpois,
     #          NegativeBinomial=dnbinom,
     #          dbern)
     # } else if (input$distType=='Multivariate'){
     #   switch(input$dist2,
     #          MultivariateNormal=dmvnorm,
     #          MultivarateT=dmvt,
     #          dmvnorm)
     # }
    })
   