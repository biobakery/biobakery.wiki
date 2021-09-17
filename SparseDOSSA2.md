# 1 Installation of `sparseDOSSA2`
Install SparseDOSSA2 through GitHub:
```R
devtools::install_github("biobakery/SparseDOSSA2")
library(SparseDOSSA2)
```
We also need some tidyverse packages for utilities. These come preinstalled so we can just call the library command.
```R
library(magrittr)
library(dplyr)
library(ggplot2)
```
# 2 Simulating Realistic Micorbial Observations with SparseDOSSA2

There are 3 pre-trained datasets for use in SparseDOSSA2: Stool, Vaginal and IBD. To use any of these, set the 'template' argument as such.

The 'template' argument also accepts user-supplied data in the form of a 'fit_SparseDOSSA2' or 'fitCV_SparseDOSSA2' output. User-provided input will be covered later in the tutorial.

```R
# Using the pre-trained dataset for "Stool"
Stool_simulation <- SparseDOSSA2(template = "Stool",  # choose from "Stool", "Vaginal" or "IBD"
                                 new_features = TRUE,  # should new features be simulated
                                 n_sample = 100,  # number of samples to simulate
                                 n_feature = 100,  # number of features to simulate (when 'new_features = TRUE')
                                 verbose = TRUE)  # return detailed info

# Using the pre-trained dataset for "Vaginal"
Vaginal_simulation <- SparseDOSSA2(template = "Vaginal",  # choose from "Stool", "Vaginal" or "IBD"
                                 new_features = TRUE,  # should new features be simulated
                                 n_sample = 100,  # number of samples to simulate
                                 n_feature = 100,  # number of features to simulate (when 'new_features = TRUE')
                                 verbose = TRUE)  # return detailed info
```

## 2.1 Simulation Outputs

The 'SparseDOSSA2()' simulation returns a list of matrices that each contain important information. Let's first look at the overall structure, and note the individual elements within the 'Stool_simulation' list.

```R
str(Stool_simulation)
```
```
List of 5
 $ simulated_data    : num [1:100, 1:100] 2 0 0 0 0 0 359 35 9 0 ...
  ..- attr(*, "dimnames")=List of 2
  .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. ..$ : chr [1:100] "Sample1" "Sample2" "Sample3" "Sample4" ...
 $ simulated_matrices:List of 3
  ..$ rel     : num [1:100, 1:100] 5.21e-05 0.00 0.00 0.00 0.00 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. .. ..$ : chr [1:100] "Sample1" "Sample2" "Sample3" "Sample4" ...
  ..$ a_spiked: num [1:100, 1:100] 0.0498 0 0 0 0 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. .. ..$ : chr [1:100] "Sample1" "Sample2" "Sample3" "Sample4" ...
  ..$ a_null  : num [1:100, 1:100] 0.0498 0 0 0 0 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. .. ..$ : chr [1:100] "Sample1" "Sample2" "Sample3" "Sample4" ...
 $ params            :List of 2
  ..$ feature_param: num [1:100, 1:3] 0.153 0.987 0.993 0.989 0.942 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. .. ..$ : chr [1:3] "pi0" "mu" "sigma"
  ..$ Omega        : num [1:100, 1:100] 1 0 0 0 0 0 0 0 0 0 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
  .. .. ..$ : chr [1:100] "Feature1" "Feature2" "Feature3" "Feature4" ...
 $ template          :List of 4
  ..$ EM_fit     :List of 5
  .. ..$ fit        :List of 9
  .. .. ..$ pi0      : Named num [1:332] 0.971 0.782 0.941 0.983 0.879 ...
  .. .. .. ..- attr(*, "names")= chr [1:332] "k__Bacteria|p__Acidobacteria|c__Acidobacteriia|o__Acidobacteriales|f__Acidobacteriaceae|g__Granulicella|s__Gran"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ ...
  .. .. ..$ mu       : Named num [1:332] -1.88 -1.48 -2.66 -3.19 -2.25 ...
  .. .. .. ..- attr(*, "names")= chr [1:332] "k__Bacteria|p__Acidobacteria|c__Acidobacteriia|o__Acidobacteriales|f__Acidobacteriaceae|g__Granulicella|s__Gran"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ ...
  .. .. ..$ sigma    : Named num [1:332] 0.264 1.341 0.748 0.797 1.419 ...
  .. .. .. ..- attr(*, "names")= chr [1:332] "k__Bacteria|p__Acidobacteria|c__Acidobacteriia|o__Acidobacteriales|f__Acidobacteriaceae|g__Granulicella|s__Gran"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ "k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinomyces|s__Actino"| __truncated__ ...
  .. .. ..$ Sigma    : num [1:332, 1:332] 1 -0.00126 -0.01509 0.02095 -0.06569 ...
  .. .. ..$ Omega    : num [1:332, 1:332] 1.50 -1.45e-06 -3.19e-06 0.00 0.00 ...
  .. .. ..$ Corr_star: num [1:332, 1:332] 1 0.1222 -0.0421 -0.0224 -0.062 ...
  .. .. ..$ logLik   : num 373
  .. .. ..$ diff     : num [1:2] 9.08e-04 2.43e-06
  .. .. ..$ time     : POSIXct[1:1], format: "2020-11-24 14:33:19"
  .. ..$ lambdas    : num 0.1
  .. ..$ logLik_CV  : num [1:239, 1] 248 401 427 355 454 ...
  .. ..$ CV_folds   : int [1:239] 4 2 4 4 4 2 3 1 4 3 ...
  .. ..$ l_filtering:List of 2
  .. .. ..$ ind_feature: logi [1:332] TRUE TRUE TRUE TRUE TRUE TRUE ...
  .. .. ..$ ind_sample : logi [1:239] TRUE TRUE TRUE TRUE TRUE TRUE ...
  ..$ F_fit      :List of 3
  .. ..$ p0_sigma : num 0
  .. ..$ K_nonzero: num [1:3, 1:3] 0.559 -0.251 -0.038 -0.251 0.472 ...
  .. ..$ K_zero   : NULL
  ..$ depth_fit  : Named num [1:2] 14.88 0.82
  .. ..- attr(*, "names")= chr [1:2] "mu_depth" "sigma_depth"
  ..$ l_filtering:List of 2
  .. ..$ ind_feature: logi [1:332] TRUE TRUE TRUE TRUE TRUE TRUE ...
  .. ..$ ind_sample : logi [1:239] TRUE TRUE TRUE TRUE TRUE TRUE ...
 $ spike_metadata    :List of 3
  ..$ spike_metadata           : chr "none"
  ..$ metadata_matrix          : NULL
  ..$ feature_metadata_spike_df: NULL
```
See demo https://pcmuench.shinyapps.io/sparseDOSSA2/

### 2.1.1 `simulated_data` 

Now, let's take a brief look into each list element. The first we will look into is the `simulated_data`. This list element contains the simulated counts in the format of a Feature x Sample matrix.
```R
dim(Stool_simulation$simulated_data)
```
```
[1] 100 100
```
```R
head(Stool_simulation$simulated_data)
```
```
         Sample1 Sample2 Sample3 Sample4 Sample5 Sample6 Sample7 Sample8 Sample9 Sample10 Sample11
Feature1       2     502       0     190     221      14       0     421     214        8       66
Feature2       0       0       0       0       0       0       0       0       0        0        0
Feature3       0       0       0       0       0       0       0       0       0        0        0
Feature4       0       0       0       0      11       0       0       0       0        0        0
Feature5       0       0       0       0       0       0       0      11       0        0        0
Feature6       0       0       0       0       0       0       0      21       0        0        0
...
```
### 2.1.2 `simulated_matrices`

A list of matrices that contain: (1) the null (i.e., not spiked-in) absolute abundances; (2) spiked-in absolute abundances; and (3) normalized relative abundances
```R
# view all matrices
head(Stool_simulation$simulated_matrices)
```
```R
# Null (not spiked)
head(Stool_simulation$simulated_matrices$a_null)
```
```R
# Spiked
head(Stool_simulation$simulated_matrices$a_spiked)
```
```R
# Relative abundace
head(Stool_simulation$simulated_matrices$rel)
```
### 2.1.3 `params`

Returns the parameters used during the simulation. The parameters are provided to the 'template' argument of the 'SparseDOSSA2' function.
```R
head(Stool_simulation$params)
```
** Note:** Refer back to the "Model" Flow chart to see pi, mu, sigma, and omega in action.
### 2.1.4 `spiked_metadata`

The last portion is the `spiked_metadata` element, which we detail in section 4.
# 3 Simulating Realistic Microbial Observations using a User-supplied Template Dataset
A user may want to create realistic simulated microbial datasets based on their own data rather than one of the pre-trained templates included in SparseDOSSA2. SparseDOSSA2 provides two functions, `fit_SparseDOSSA2` and `fitCV_SparseDOSSA2`, to fit the SparseDOSSA2 model to microbial count or relative abundance observations. For these functions, as input, SparseDOSSA2 requires a feature-by-sample table of microbial abundance observations. We provide with SparseDOSSA2 a minimal example of such a dataset: a five-by-five of the HMP1-II stool study.
```R
data("Stool_subset", package = "SparseDOSSA2")
# columns are samples.
Stool_subset[1:2, 1, drop = FALSE]
```
```
                                                                                                                       700024086
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis   1671259
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus       390630
```
From the printed observations, we see that the sample with id "700024086" has 1671259 reads from Bacteroides uniformis and 390630 reads from Bacteroides ovatus.
## 3.1 Fitting a SparseDOSSA2 model to your data
`fit_SparseDOSSA2` fits the SparseDOSSA2 model to estimate the model parameters: per-feature prevalence, mean and standard deviation of non-zero abundances, and feature-feature correlations. It also estimates joint distribution of these parameters and (if input is count) a read count distribution. This will take a few minutes to run.
```R
fitted <- fit_SparseDOSSA2(data = Stool_subset,
                           control = list(verbose = TRUE))
```
```
Filtering for all-zero features/samples...
Data appears to be count table. Fitting library size distribution...
Fitting EM algorithm...
EM iteration 1
EM iteration 2
EM iteration 3
EM iteration 4
EM iteration 5
EM iteration 6
EM iteration 7
Fitting joint distribution of per-feature parameters...
```
```R
# fitted absence probabilities for first two features in zero-inflated model 
fitted$EM_fit$fit$pi0[1:2]
```
```
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis 
                                                                                                                   0.1 
   k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus 
                                                                                                                   0.1 
```
```R
# fitted mean log non-zero abundance values of the first two features
fitted$EM_fit$fit$mu[1:2]
```
```
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis 
                                                                                                             0.9572967 
   k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus 
                                                                                                             0.1045463 
```
```R
# fitted non-zero variance values of first two features
fitted$EM_fit$fit$sigma[1:2]
```
```
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis 
                                                                                                             0.1840013 
   k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus 
                                                                                                             0.6789292 
```
```R
# fitted correlation values. Notice that by default, features are considered to be independent. Decreasing `lambda` in the fitting function will change this.
fitted$EM_fit$fit$Sigma
```
```
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    0    0    0    0
[2,]    0    1    0    0    0
[3,]    0    0    1    0    0
[4,]    0    0    0    1    0
[5,]    0    0    0    0    1
```
## 3.2 Simulating microbial observations using fitted template
Now that we have a fitted SparseDOSSA2 object, we can use it as a template to generate microbial data similar to the original data that was fitted. In this case, `new_features` is set to be `FALSE`, such that the simulated features are based on the specific features from the original dataset.
```R
Stool_subset_simulation <- SparseDOSSA2(template = fitted, 
                                   n_sample = 10, 
                                   new_features = FALSE,
                                   verbose = TRUE)
```
```
new_features is FALSE, adopt per-feature parameters from template (n_feature will be ignored)...
Generating null absolute abundance matrix...
spike_metadata is "none", no metadata association will be simulated...
Generating count matrix...
```
```R
print(Stool_subset_simulation$simulated_data[1:2,1:2])
```
```
                                                                                                                       Sample1
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis   21819
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus      31567
                                                                                                                       Sample2
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_uniformis   27338
k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_ovatus      38525
```
## 3.3 SparseDOSSA2 model fitting with Cross-validation
The user can additionally achieve optimal model fitting via `fitCV_SparseDOSSA2`. They can either provide a vector of tuning parameter values (lambdas) to control sparsity in the estimation of the correlation matrix parameter, or a grid will be selected automatically. `fitCV_SparseDOSSA2` uses cross validation to select an "optimal" model fit across these tuning parameters via average testing log-likelihood. This is a computationally intensive procedure, and best-suited for users that would like accurate fitting to the input dataset, for best simulated new microbial observations on the same features as the input (i.e. not new features).
```R
#set.seed(1)
#fitted_CV <- fitCV_SparseDOSSA2(data = Stool_subset,
#                                         lambdas = c(0.1, 1),
#                                         K = 2,
#                                         control = list(verbose = TRUE))
## the average log likelihood of different tuning parameters
#apply(fitted_CV$EM_fit$logLik_CV, 2, mean)
## The second lambda (1) had better performance in terms of log likelihood,
## and will be selected as the default fit.
```
# 4 Generating spike-in datasets
## 4.1 Via the build-in settings
See demo https://pcmuench.shinyapps.io/sparseDOSSA2/ 
## 4.2 More advanced spiking

The following is a simple example for simulating longitudinal data with SparseDOSSA 2, using the "Stool" fit. 

The spiking will be done with the following characteristics:
- Two microbes are spiked, in 50 subjects each with five time points.
- The spiked microbes are associated with a case-control variable, and each is associated with its own Gaussian "random effect" variable that's shared across time points within the same subject.

```R
feature_up <- 
  "k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o__Enterobacteriales|f__Enterobacteriaceae|g__Escherichia|s__Escherichia_coli"
feature_down <- 
  "k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii"
```
```R
n_s <- 10 # 50 subjects
n_t <- 5 # 5 time points
```
Now we generate the metadata matrix for spiking that defines which samples are associated with one or more spike scenario. 

In our case, is three columns: 

- The first column is case-control variable.
- The other two are subject-specific random effects.
```R
mat_metadata <- data.frame(disease = c(rep(0, n_s * n_t/2), rep(1, n_s * n_t /2 )),
                           subject_feature_1 = rep(rnorm(n = n_s), each = n_t),
                           subject_feature_2 = rep(rnorm(n = n_s), each = n_t))
head(mat_metadata)
```
```
  disease subject_feature_1 subject_feature_2
1       0        -0.4407285          2.214395
2       0        -0.4407285          2.214395
3       0        -0.4407285          2.214395
4       0        -0.4407285          2.214395
5       0        -0.4407285          2.214395
6       0         0.1905382         -1.177451
```
In the simulated data, E. coli and F. prau will be positively and negatively associated with the case/control variable. Each will also be associated with subject effect, simulating longitudinality.
```R
head(spike_in_setup)
```
```
  metadata_datum
1              1
2              1
3              2
4              3
                                                                                                                      feature_spiked
1 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o__Enterobacteriales|f__Enterobacteriaceae|g__Escherichia|s__Escherichia_coli
2    k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii
3 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o__Enterobacteriales|f__Enterobacteriaceae|g__Escherichia|s__Escherichia_coli
4    k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii
  effect_size
1           3
2          -3
3           1
4           1
```
```R
df_metadata_spike <- spike_in_setup %>% tidyr::crossing(associated_property = c("prevalence", "abundance"))
head(df_metadata_spike, n = 20)
```
```
# A tibble: 8 × 4
  metadata_datum feature_spiked                                           effect_size associated_prope…
           <dbl> <chr>                                                          <dbl> <chr>            
1              1 k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiale…          -3 abundance        
2              1 k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiale…          -3 prevalence       
3              1 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o_…           3 abundance        
4              1 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o_…           3 prevalence       
5              2 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o_…           1 abundance        
6              2 k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o_…           1 prevalence       
7              3 k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiale…           1 abundance        
8              3 k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiale…           1 prevalence   
```
Now we perform the simulation where we specify these two matrices which we have generated above
```R
set.seed(49)
sim <- SparseDOSSA2::SparseDOSSA2(
    template = "Stool",
    n_sample = nrow(mat_metadata), 
    new_features = FALSE,
    spike_metadata = "both",
    metadata_matrix = as.matrix(mat_metadata), 
    feature_metadata_spike_df = df_metadata_spike,
    verbose = FALSE)
```
Now we can visualize the count values of the (up) spiked features
```R
spiked_mat <- sim$simulated_data
spiked_up <- data.frame(sample = colnames(spiked_mat),
                          values = spiked_mat[which(rownames(spiked_mat) == feature_up),],
                          disease = ifelse(mat_metadata$disease == 0, "control", "case"))

p <- ggplot(spiked_up, aes(x = sample, y = values, color = disease))
p <- p + geom_point() + theme_classic() + coord_flip()
p

```
![](https://f000.backblazeb2.com/file/bioinf/hutlab/img_1.png)
And the `feature_down` feature is reduced in abundance and prevalence in the case group
```R
spiked_mat <- sim$simulated_data
spiked_down <- data.frame(sample = colnames(spiked_mat),
                          values = spiked_mat[which(rownames(spiked_mat) == feature_down),],
                          disease = ifelse(mat_metadata$disease == 0, "control", "case"))

p <- ggplot(spiked_down, aes(x = sample, y = values, color = disease))
p <- p + geom_point() + theme_classic() + coord_flip()
p 
```
![](https://f000.backblazeb2.com/file/bioinf/hutlab/img_2.png)
# 5 Advanced Topics
## 5.1 Parallelization controls with future
SparseDOSSA2 internally uses r BiocStyle::CRANpkg("future") to allow for parallel computation. The user can thus specify parallelization through future's interface. See the reference manual for future for more details. This is particularly suited if fitting SparseDOSSA2 in a high-performance computing environment
```R
# regular fitting 
 system.time(fitted_regular <- 
               fit_SparseDOSSA2(data = Stool_subset,
                                control = list(verbose = FALSE)))
# parallel fitting with future:
 future::plan(future::multisession())
 system.time(fitted_parallel <- 
               fit_SparseDOSSA2(data = Stool_subset,
                                control = list(verbose = FALSE)))

# For CV fitting, there are three components that can be paralleled, in order:
# different cross validation folds, different tuning parameter lambdas, 
# and different samples. It is usually most efficient to parallelize at the
# sample level:
 system.time(fitted_regular_CV <-
               fitCV_SparseDOSSA2(data = Stool_subset,
                                  lambdas = c(0.1, 1),
                                  K = 2,
                                  control = list(verbose = TRUE)))
 future::plan(future::sequential(), future::sequential(), future::multisession())
 system.time(fitted_parallel_CV <-
               fitCV_SparseDOSSA2(data = Stool_subset,
                                  lambdas = c(0.1, 1),
                                  K = 2,
                                  control = list(verbose = TRUE)))
```