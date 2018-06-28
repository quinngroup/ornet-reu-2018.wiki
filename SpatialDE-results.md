## SpatialDE: Overview of Results Given
The dataframe and subsequent cvs file that results from running SpatialDE contains around 18 columns of various information. This is information on each column.
###  Results Columns
* FSV - Fraction of variance explained by spatial variation
* M - M is the number of hyperparameters of a given model (featured in BIC equation)
* g - The name of the gene
* l - A parameter indicating the distance scale a gene changes expression over
* max_delta - The parameter delta is the ratio s2_e / s2_t, where s2_e is the observation noise and s2_t is the noise explained by covariance in time or space.
* max_ll - Log-likelihood of GP model as a function of delta (LL is the log marginal likelihood of the data)
* max_mu_hat - ML Estimate of bias mu, function of delta.
* max_s2_t_hat -  ML Estimate of structured noise, function of delta
* model
* n - N is the number of samples (featured in BIC equation)
* s2_FSV -  standard error of Fraction Spatial Variance
* s2_logdelta
* time
* BIC - Bayesian information criterion (BIC = log(N)⋅M −2⋅LL)
* max_ll_null
* LLR - log-likelihood ratio (the test allows estimation of the significance of the spatial variance component)
* pval - significance of spatial variation, The P-value for spatial differential expression
* qval - Signifance after correcting for multiple testing