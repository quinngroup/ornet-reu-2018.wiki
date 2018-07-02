## SpatialDE: Overview of Results Given
The dataframe and subsequent csv file that results from running SpatialDE contains around 18 columns of various information. This is information on each column.
###  Results Columns
* FSV - fraction of variance explained by spatial variation
* M - the number of hyperparameters (parameter whose value is set before the learning process begins in machine learning) of a given model (featured in BIC equation)
* g - the name of the gene
* l - a parameter indicating the distance scale a gene changes expression over (determines the distance at which observations stop covarying)
* max_delta - the parameter delta is the ratio s2_e / s2_t, where s2_e is the observation noise and s2_t is the noise explained by covariance in time or space
* max_ll - maximum log-likelihood of GP model as a function of delta (likelihood is the plausibility of a model parameter value, given observed data, log likelihood is just the natural log of the likelihood)
* max_mu_hat - ML estimate of bias mu, function of delta
* max_s2_t_hat -  ML estimate of structured noise, function of delta
* model - 3 options: general spatial model using squared exponential covariance function (SE), a GP prior with periodic covariance function (PER), and a GP prior with linear covariance function (linear)
* n - the number of samples (featured in BIC equation)
* s2_FSV -  standard error of Fraction Spatial Variance
* s2_logdelta
* time
* BIC - Bayesian information criterion (BIC = log(N)⋅M −2⋅LL); a criterion for selecting between models (lowest BIC is preferred); based in part on likelihood function
* max_ll_null - maximum log likelihood of null model (as used in LLR)
* LLR - log-likelihood ratio (the test allows estimation of the significance of the spatial variance component); the ratio of an alternative model, h1, which includes spatial and non-spatial components, to the null model, h0, which does not include the spatial variance component
* pval - significance of spatial variation (i.e., spatial differential expression)
* qval - signifance after correcting for multiple testing