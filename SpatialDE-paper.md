## SpatialDE: Overview of Paper Component
### Biological Background
* Genes are activated within specific tissues at specific times during development
    * If gene expression was uniform in space and time, there would only be one type of cell
* The spatial aspect of gene expression is crucial for determining function and phenotype of cells
    * Spacial localization = key determinant of cellular fate and behavior 
* Different methods for measuring gene expression in a spatial context have been established, but they vary in resolution, accuracy, and throughput
### Basics
* A method for identifying and characterizing spatially variable (SV) genes (those which significantly depend on spatial coordinates in non-linear and non-parametric ways
* Key features: unsupervised, non-parametric and non-linear expression patters, automatic histology based on spatially coexpressed genes, extremely fast
* Builds on Gaussian process regression (class of models used in geostatistics)
### How it works
* Breaks expression variability into two components:
    * Spatial variance term-explains covariance (how much two variables vary together) by pairwise distances of samples
    * Noise term-nonspatial variability
* The ratio of these two terms defines the fraction of spatial variance
* Identify significant SV genes by comparing this model to a model without the spatial variance component 
### Things to be learned
* Understand underlying spatial function, such as length scale (expected number of changes in a unit interval)
* Classify functions by identifying genes as either linear or periodic expression patterns
* Automatic expression histology (AEH): a method that groups genes into common spatial patterns (and conversely reveal histological patterns based on gene coexpression)
### Usage examples
* Include: Mouse olfactory bulb, human breast cancer tissue, mouse hippocampus, human osteosarcoma
* See paper and repository for complete summary
* In every case, identified unique genes separate from those found using methods that ignored spatial dependencies
### Summary
* Complementary to existing methods (finds additional genes, but not as many as the original methods)
* Identifies SV genes and allows biologically relevant features to be detected without a priori annotations
* Can be applied to many data sets, including temporal data from time-course experiments