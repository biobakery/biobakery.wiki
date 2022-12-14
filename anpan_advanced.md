
# Advanced topics

The devil is in the details. This page provides some additional guidance on some of the details from [the main anpan_tutorial](https://github.com/biobakery/biobakery/wiki/anpan_tutorial).

---

<h2>Table of Contents</h2>

<!-- TOC -->

- [Advanced topics](#advanced-topics)
    - [Genome comparisons](#genome-comparisons)
    - [Horseshoe gene model](#horseshoe-gene-model)
    - [Repeated measures models](#repeated-measures-models)  
    - [Estimating phylogenies from gene matrices](#estimating-phylogenies-from-gene-matrices)  
    - [Tweaking patchwork plots](#tweaking-patchwork-plots)  
    - [Configuring parallelization and progress reporting](#configuring-parallelization-and-progress-reporting)  
        - [furrr](#furrr)  
        - [progressr](#progressr)  
    - [Other anpan functions](#other-anpan-functions)  
- [References](#references)  
- [Session Info](#session-info)  



<!-- /TOC -->

-----

## Genome comparisons

Sometimes then gene model gives too many hits from a single bug. This can happen if two conditions are met:

* the upstream definition of the genes present in the species is overly broad, improperly clumping multiple distinct sub-species into the same species
* one or more of these sub-species is confounded with the outcome

This will cause all of the genes characteristic of the sub-species to show up as significantly associated with the outcome. That is true in the statistical sense, but it's not a helpful result when looking for potentially causal genes.

The function `plot_genome_intersections()` can be used to plot overlaps of genes across isolate genomes in a unistrain files (which are used to define which genes belong to which species in the upstream gene profiling step). Multiple distinct blocks (as shown in the sample below) can cause the problematic "too many hits" phenomenon described above.

```R
unistrain_path = "/path/to/g__Faecalibacterium.s__Faecalibacterium_prausnitzii.unistrains.tsv.gz"
plot_genome_intersections(unistrain_path)
```

<img src="https://github.com/biobakery/biobakery/blob/f78e12d365d2b7c7dc34f33c5144340f8b4373c6/images/advanced_fprau_comut.png" width="550" height="500"/>

Another method for detecting this phenomenon is to compute a phylogeny based on the gene profiles (see the [Estimating phylogenies from gene matrices] section), then look for a large-scale, species-wide pattern in the distribution of phylogenetic effects.

We leave the approach to handling this to the user. If the blocking is driven by a single outlier genome, it may make sense to remove the genes unique to that outlier. More complicated cases like the example shown above may require more ad hoc measures, such as separating out the separate genomes and running them through the gene model separately.

## Horseshoe gene model

The default model type for the gene model runs a simple glm for every gene in every bug, then FDR corrects the p-values after the fact. While conceptually and computationally simple, this approach has a few disadvantages:

* the dependence between genes is ignored
* the gene coefficients are unregularized
* the coefficients for additional covariates (e.g. age, gender) get estimated repeatedly separately estimated for each gene, increasing the chances of identifying non-impactful genes as hits because they're confounded with one of the covariates

By setting `model_type = "horseshoe"` in a call to `anpan()`, it is possible to use a "regularized horseshoe" model instead. This type of model is described in detail in Piironen and Vehtari (2017). Basically, instead of running many small models then FDR correcting, it fits a single model per bug. This has a number of advantages:

* the coefficients for additional covariates (e.g. age, gender) are only estimated once, reducing the chance of finding genes that are confounded with covariates
* the horseshoe incorporates the strong prior knowledge that only a very small proportion of bacterial genes will affect the outcome
* the strong regularization from the horseshoe will tend to pick out the most explanatory genes from sets of collinear genes (if the effects are sufficiently identifiable)

The horseshoe model does this by fitting a single regression model that includes all genes as predictors (as well as any additional covariates like age and gender), with a regularized horseshoe prior on the gene coefficients.

A full explanation of the regularized horseshoe is available in Piironen and Vehtari (2017). The coefficients for the genes $\beta_j$ use the following model:

$$\beta_j \vert \lambda_j, \tau , c  \sim N\left(0 , \tau^2 \tilde{\lambda}^2_j \right)$$

$$\tilde{\lambda}^2_j = \frac{c^2 \lambda^2_j}{c^2 + \tau^2\lambda^2_j}$$

$$\lambda_j \sim Cauchy^+(0,1)$$

* $\lambda_j$ are gene-wise (local) shrinkage parameters
* $\tau$ is a global shrinkage parameter
* $c$ controls the degree of regularization on non-zero coefficients

The Stan code used under the hood is adapted from code originally produced by the `brms` package (Bürkner (2018)).

```{r eval = FALSE}
anpan(model_type = "horseshoe")
```

The outputs of this model will look largely the same as `model_type = "fastglm"` except:

* there are no p-/q-values
  * and hence no significance stars on the plot
* there are typically far fewer hits
* the error bars on non-zero coefficients are usually very wide
* the output includes MCMC convergence statistics

The main disadvantage of the horseshoe model is that it is much more computationally expensive.

## Repeated measures models

If you have data with multiple samples per subject, you can run a subject-wise gene model using `anpan_repeated_measures()`, and a subject-wise PGLMM using `anpan_subjectwise_pglmm()`. These functions require providing a `subject_sample_map` data frame listing the `subject_id` that goes with each `sample_id`.

`anpan_repeated_measures()` performs the standard anpan filtering on all samples, then uses the subject-sample map to compute the proportion of samples with the bug. This gives a gene _proportion_ matrix (instead of a presence/absence matrix) which is then passed to `anpan_batch(..., filtering_method = "none", discretize_inputs = FALSE)`.

If you have a dataset where multiple samples come from the same individual, running a PGLMM on all the samples without accounting for this will return a strong, spurious signal because samples from the same individual will (usually) be right next to each other on the tree and all show the same outcome value. `anpan_subjectwise_pglmm()` aggregates samples by subject to derive a subject-wise correlation matrix, then runs a PGLMM on that.

Both of these functions aggregate covariate/outcome metadata by subject when applicable. Numerical covariates are averaged, while character, logical, and factor covariates are tabulated, with the most common value selected as the representative. Ties can be re-ordered with factor levels.

## Estimating phylogenies from gene matrices

If you don't have a phylogeny for your data, you can get a very rough estimate in the following manner:

```{r eval = FALSE}
gene_tree = gene_pres_abs_matrix |>
  vegan::vegdist(method = "jaccard") |>
  ape::nj() # or ape::fastme.bal() or ape::bionj()
```

This process is sub-optimal in a number of ways (the gene matrix is low signal, Jaccard dissimilarity isn't the most thoughtful thing to use here, the correlation matrices end up close to the identity, tree distance is based on functional profile similarity instead of real evolutionary relatedness, etc), but it will give you _something_ that you can pass to `anpan_pglmm()`. Identifying which genes explain which branching points is left as an exercise for the reader.

The method in the code block above can sometimes yield trees that in turn yield correlation matrices that are not positive definite. If that happens, another method to try is to subset the raw abundance data to samples where the bug is present, then build the tree from those raw values:

```{r eval = FALSE}
sample_labels = fread("filter_stats/labels/sample_labels_bug.tsv.gz")

select_cols = sample_labels[bug_present == TRUE]$sample_id

abd_mat = fread("path/to/bug.genefamilies.tsv.gz")[ , ..select_cols] |>
  as.matrix() |>
  t()

half_min = min(abd_mat[abd_mat != 0]) / 2

abd_mat[abd_mat == 0] = half_min

labd_mat = log(abd_mat)

labd_phylo = labd_mat |>
  dist(method = "euclidean") |>
  ape::nj() |>
  ape::ladderize()
```

If you have bug abundance values (from e.g. MetaPhlAn), it can also be helpful to divide that out from the gene abundances to estimate a rough "copy number", which can also improve the phylogeny estimation. If your gene measurements are noisy, it can also be helpful to run some sort of dimension reduction (e.g. PCA) on the input to the `dist()` function in case the noise in your input matrix is overwhelming phylogenetic differences.

However, it's usually best to estimate phylogenies from the raw data themselves using any of the many tools available in the literature (e.g. [StrainPhlAn](https://huttenhower.sph.harvard.edu/strainphlan)). There is a rich literature on the topic of phylogeny estimation, but the topic falls outside the scope of anpan. The two preceding code blocks are mainly intended for quick-and-dirty, "good enough" method to get a quick look at how gene patterns affect the outcome overall.

## Picking out clade members

This section not done

## Tweaking patchwork plots

Most of the theme parameters used in anpan's plotting functions are set to reasonable defaults, but sometimes real data makes the plots look a bit wonky. Take the PGLMM posterior plot we generated in the [PGLMMs] section:

<img src="https://github.com/biobakery/biobakery/blob/f78e12d365d2b7c7dc34f33c5144340f8b4373c6/images/pglmm_tree_result.png" width="750" height="500"/>

The labels are a bit too small. Another common problem with these plots is that for large datasets the tree gets too crowded to see the individual tips.

These can mostly be addressed after the fact with the usal means of altering ggplot. However, many of the plots produced by anpan are composite figures produced by the [patchwork](https://patchwork.data-imaginist.com/index.html) package. This adds an additional step to tweaking the plots and making them publication ready. `patchwork` plots can essentially be accessed as a list with the sub-plots as elements. So the code block below shows three common modifications:

* make the lines thinner on the tree (first sub-plot)
* make the labels bigger and left-justified on the posterior box plots (second sub-plot)
* make the points bigger on the tree

```R
# Thinner lines on the tree
p[[1]]$layers[[1]]$aes_params$size = .2

# Make the sample labels bigger
p[[2]]$theme$axis.text.x = element_text(size = 4.5, angle = 90, hjust = 0)

# Make the points bigger
p[[1]]$layers[[2]]$aes_params$size = 3
p
```
<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/wiki_figs/advanced_pglmm_tree_result.png" width="750" height="500"/>

The details of finding which theme/aes parameters that are needed for additional tweaks are left as an exercise for the reader, but generally typing a dollar sign `p[[2]]$` then looking at the names suggested by RStudio auto-complete can get you pretty far.

## Configuring parallelization and progress reporting

anpan uses the packages [`furrr`](https://furrr.futureverse.org/) and [`progressr`](https://progressr.futureverse.org/) to parallelize and show progress on long calculations, respectively. That means that internally some anpan calculations are written conceptually as "this code might run in parallel" and "this code might display progress". The user can configure the parallelization plan and progress reporting to their preference.

### `furrr`

See the details on `?future::plan()`, but the most common way to parallelize is via multisession:

```{r eval = FALSE}
plan(multisession, workers = 4)
```

This will start up 4 separate R sessions evaluating the appropriate parallelized code.

The exception to this is `anpan_pglmm_batch()`. This function parallelizes both over bugs and loo calculations for each bug, so typically the fastest way to run is to use Stan's `parallel_chains` argument to parallelize the MCMC and a so-called "nested future topology" to parallelize the loo:

```{r eval = FALSE}
plan(list(sequential, tweak(multisession, workers = 6)))
anpan_pglmm_batch(...,
                  parallel_chains = 4)
```

This is sequential over bugs but parallelizes the 4 MCMC chains for each model and parallelizes the loo calculations over iterations. However depending on the ratio of MCMC time to loo time (and the amount of memory you have available), it might be faster to use a non-nested future topology and simply parallelize over bugs.

There are many future configuration methods that I haven't tried (e.g. `future.batchtools::batchtools_slurm()`), so let me know how it goes if you try out something exotic.

### `progressr`

Turning on all global progress reporting is done with this command:

```{r eval = FALSE}
handlers(global = TRUE)
```

From there, you can set up additional handlers to customize the progress reporting. My favorite is:

```{r eval=FALSE}
handlers(handler_progress(format = "[:bar] :current/:total (:percent) in :elapsed ETA: :eta"),
         handler_beepr(initiate = NA,
                       update   = NA,
                       finish   = 1))
```

There are also some that are more exciting:

```{r eval = FALSE}
# let's do the fork in the garbage disposal!
handlers(handler_beepr(initiate      = NA,
                       update        = 1,
                       finish        = NA,
                       intrusiveness = 1))
```

Once you've set your preferred handler(s), you can test the reporting with this command:

```{r eval=FALSE}
progressr::slow_sum(1:5)
```



## Other anpan functions

This vignette doesn't overview the usage of every single anpan function (it's already too long). Here are the other user-accessible anpan functions. They _should_ each have a help page, and you can of course ask additional questions on [the bioBakery help forum](https://forum.biobakery.org/).

```{r, echo = FALSE}
getNamespaceExports("anpan") |> sort()
#>  [1] "anpan"                               "anpan_batch"                        
#>  [3] "anpan_pglmm"                         "anpan_pglmm_batch"                  
#>  [5] "anpan_pwy_ranef"                     "anpan_pwy_ranef_batch"              
#>  [7] "anpan_repeated_measures"             "anpan_subjectwise_pglmm"            
#>  [9] "compute_clade_effects"               "filter_batch"                       
#> [11] "filter_gf"                           "get_cor_mat"                        
#> [13] "get_genome_intersect_counts"         "olap_tree_and_meta"                 
#> [15] "plot_cor_mat"                        "plot_elpd_diff"                     
#> [17] "plot_genome_intersection_histograms" "plot_genome_intersections"          
#> [19] "plot_half_cor_mat"                   "plot_lines"                         
#> [21] "plot_outcome_tree"                   "plot_p_value_histogram"             
#> [23] "plot_pwy_ranef"                      "plot_pwy_ranef_intervals"           
#> [25] "plot_results"                        "plot_tree_with_post"                
#> [27] "plot_tree_with_post_pred"            "read_and_filter"                    
#> [29] "read_bug"
```


# References

* Bürkner, Paul-Christian. 2018. “Advanced Bayesian Multilevel Modeling with the R Package brms.” The R Journal 10 (1): 395–411. https://doi.org/10.32614/RJ-2018-017. 
* Piironen, Juho, and Aki Vehtari. 2017. “Sparsity Information and Regularization in the Horseshoe and Other Shrinkage Priors.” Electronic Journal of Statistics 11 (2): 5018–51. https://doi.org/10.1214/17-EJS1337SI.

# Session Info

```{r}
sessionInfo()

#> R version 4.1.2 (2021-11-01)
#> Platform: x86_64-apple-darwin17.0 (64-bit)
#> Running under: macOS Mojave 10.14.6
#> 
#> Matrix products: default
#> BLAS:   /Library/Frameworks/R.framework/Versions/4.1/Resources/lib/libRblas.0.dylib
#> LAPACK: /Library/Frameworks/R.framework/Versions/4.1/Resources/lib/libRlapack.dylib
#> 
#> Random number generation:
#>  RNG:     L'Ecuyer-CMRG 
#>  Normal:  Inversion 
#>  Sample:  Rejection 
#>  
#> locale:
#> [1] C/en_US.UTF-8/en_US.UTF-8/C/en_US.UTF-8/en_US.UTF-8
#> 
#> attached base packages:
#> [1] stats     graphics  grDevices utils     datasets  methods   base     
#> 
#> other attached packages:
#> [1] purrr_0.3.4       ape_5.6-2         dplyr_1.0.9       tibble_3.1.8     
#> [5] ggplot2_3.3.6     data.table_1.14.2 anpan_0.3.0      
#> 
#> loaded via a namespace (and not attached):
#>  [1] ggdendro_0.1.23      sass_0.4.1           jsonlite_1.8.0      
#>  [4] viridisLite_0.4.0    R.utils_2.12.0       bslib_0.3.1         
#>  [7] assertthat_0.2.1     posterior_1.2.2      distributional_0.3.0
#> [10] highr_0.9            tensorA_0.36.2       yaml_2.3.5          
#> [13] globals_0.15.1       pillar_1.8.0         backports_1.4.1     
#> [16] lattice_0.20-45      glue_1.6.2           uuid_1.1-0          
#> [19] digest_0.6.29        RColorBrewer_1.1-3   checkmate_2.1.0     
#> [22] colorspace_2.0-3     htmltools_0.5.2      R.oo_1.25.0         
#> [25] pkgconfig_2.0.3      fastglm_0.0.3        listenv_0.8.0       
#> [28] patchwork_1.1.1      scales_1.2.0         processx_3.7.0      
#> [31] cmdstanr_0.5.3       generics_0.1.3       farver_2.1.1        
#> [34] ellipsis_0.3.2       withr_2.5.0          furrr_0.3.0         
#> [37] cli_3.3.0            magrittr_2.0.3       crayon_1.5.1        
#> [40] evaluate_0.15        ps_1.7.1             R.methodsS3_1.8.2   
#> [43] future_1.27.0        fansi_1.0.3          parallelly_1.32.1   
#> [46] nlme_3.1-158         MASS_7.3-57          progressr_0.10.1    
#> [49] loo_2.5.1            tools_4.1.2          phylogram_2.1.0     
#> [52] lifecycle_1.0.1      matrixStats_0.62.0   stringr_1.4.0       
#> [55] munsell_0.5.0        compiler_4.1.2       jquerylib_0.1.4     
#> [58] rlang_1.0.4          grid_4.1.2           rstudioapi_0.13     
#> [61] bigmemory.sri_0.1.3  labeling_0.4.2       rmarkdown_2.14      
#> [64] gtable_0.3.0         codetools_0.2-18     abind_1.4-5         
#> [67] DBI_1.1.3            bigmemory_4.6.1      R6_2.5.1            
#> [70] knitr_1.39           fastmap_1.1.0        utf8_1.2.2          
#> [73] stringi_1.7.8        parallel_4.1.2       Rcpp_1.0.9          
#> [76] vctrs_0.4.1          png_0.1-7            tidyselect_1.1.2    
#> [79] xfun_0.31
```
