
<!-- TOC -->

- [Introduction](#introduction)
- [Libraries](#libraries)
- [PGLMMs](#pglmms)
    - [Simulate data](#simulate-data)
    - [Fit the PGLMM](#fit-the-pglmm)
    - [Detailed interpretation](#detailed-interpretation)
- [Element testing](#element-testing)
- [References](#references)
- [Session Info](#session-info)

<!-- /TOC -->

This online version of the tutorial is provided for convenience only. It is recommended instead to install the package with `build_vignettes = TRUE` then run `vignette("anpan_tutorial", package = "anpan")` in R to view a guaranteed up-to-date version of the tutorial with better formatting.

# Introduction

It's difficult to find associations between microbial strains and host health outcomes due to their fine resolution and non-recurrence across individuals. This package, anpan, aims to make inferring those relationships a bit easier by providing an interface to our strain analysis functionality. This functionality covers three main points:

* Modeling the association between outcome variables and microbial gene presence while accounting for covariates
  * Including adaptive sample filtering of per-bug microbial gene profiles to identify and discard samples in which the bug is not present
* Modeling the association between outcome variables and the phylogeny of strains within a given microbial species
* Modeling the difference in microbial pathways between experimental groups while controlling for species abundance.

We'll cover each of these points in a top-level section. There is also an [Advanced topics] section with some additional information on a handful of more complicated diagnostics/methods/techniques.

# Libraries

If you need installation instructions, please see [the readme on Github](https://github.com/biobakery/anpan#dependencies).

We’ll start by loading the library in this code chunk:

``` r
library(anpan)
#> This is anpan version 0.2.0
#> - Get help: Visit the biobakery help forum at https://forum.biobakery.org/
#> - Parallelize: Before calling anpan, run future::plan() in a way that's appropriate for your system.
#> - Show progress: Before calling anpan, run library(progressr); handlers(global=TRUE)
```

The startup message points out that you can easily parallelize / show
progress bars for most long-running computations in `anpan` by setting
`plan()` and `handlers()` after loading the `furrr` and `progressr`
packages. For most users `plan(multisession, workers = 4)` and `handlers(global = TRUE)` are probably close to what you want, though both the [parallelization strategy](https://future.futureverse.org/reference/plan.html) and [progress reporting](https://progressr.futureverse.org/articles/progressr-intro.html#customizing-how-progress-is-reported) are highly customizable.

A couple points to know about anpan function names:

* All of the modeling functions in anpan are prefixed with `anpan_`, so if you type that into the RStudio console the auto-complete prompt should show a list of all the modeling functions. This can help you find the function you need quickly without having to dig through the documentation. 
  * Several functions have a `_batch()` version, which applies a given model to each bug present in a user-specified input directory.
* Same goes for the plotting functions and the `plot_` prefix. 

This code chunk loads some other packages we’ll use:

``` r
library(data.table)
library(ggplot2)
library(tibble)
library(dplyr)
library(ape)
```

# PGLMMs

Phylogenetic generalized linear mixed models (PGLMMs) are probabilistic
models that account for phylogenetic structure. For a PGLMM with a linear regression as the base model, the model structure is as
follows:

y = Xβ + (1\|leaf) + ϵ

(1\|leaf) ∼ MVNormal(0,σ<sub>phylo</sub><sup>2</sup>Ω)

ϵ ∼ Normal(0,σ<sub>resid</sub><sup>2</sup>)

The outcome *y* is modeled as a function of some familiar terms:
covariates *X*, coefficients *β*, and residual noise *ϵ*. The key
addition is the phylogenetic term (1\|leaf), which contains a “random
effect” for each observation in *y*. Unlike typical random effects
(which are usually independent between different levels of the random
effect variable), the values in the phylogenetic term follow a
pre-specified correlation structure *Ω*, which is derived from a tree.
The variability of the phylogenetic term is scaled by the “phylogenetic
noise” parameter *σ*<sub>*p**h**y**l**o*</sub>.

To understand how a tree implies a correlation structure, consider the plot below showing a phylogenetic tree and the lower triangle of the correlation matrix it implies. You can see that the clade on the left (with low inter-leaf distances between its members) forms a bright sub-block of high correlation in the matrix. The tiny clade on the far right has high inter-leaf distance between its members and the rest of the tree, so its members generally have low correlation with the rest of the leaves, exhibited by the dark band on the right of the triangle. Note that the matrix is derived solely from the structure of the tree (the black lines) -- it is not influenced by the colored outcome dots. The correlation matrix numerically quantifies the "higher inter-leaf distance → lower correlation" principle.

![](https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/wiki_figs/tree_hcm.png) 

We can see in the synthetic example above that the tree clearly does impact the outcome: the two well-separated clades clearly show very different outcome values. A PGLMM evaluated on this data would easily detect such a blazing signal, so in the remainder of this section we'll simulate a tree with an outcome that's realistically noisier and less visually obvious. After that we'll fit the PGLMM with `anpan_pglmm()` (or `anpan_pglmm_batch()`) then examine the results.

## Simulate data

To demonstrate the PGLMM functionality, we’ll simulate a tree, a single
covariate `x`, and an outcome variable `y`. We’ll use `n = 100`,
`sigma_phylo = 1` and `sigma_resid = 1`.

The code chunk below sets a randomization seed and the parameters we’ll
use, then generates a random tree:

``` r
set.seed(123)

n = 120
sigma_phylo = 1
sigma_resid = 1

tr = ape::rtree(n)
```

You can try `plot(tr)` if you want to take a quick look at your tree,
but we’ll examine it with some additional detail later.

The chunk below derives the correlation matrix implied by the tree:

``` r
cor_mat = ape::vcv.phylo(tr, corr = TRUE)

cor_mat[1:5,1:5]
#>            t86       t39       t31      t112       t81
#> t86  1.0000000 0.7746815 0.5638009 0.2853870 0.3048110
#> t39  0.7746815 1.0000000 0.5810539 0.2941202 0.3141386
#> t31  0.5638009 0.5810539 1.0000000 0.3276707 0.3499726
#> t112 0.2853870 0.2941202 0.3276707 1.0000000 0.9282125
#> t81  0.3048110 0.3141386 0.3499726 0.9282125 1.0000000
```

The “t#” labels are the default sample IDs that `ape::rtree()` puts as
tip labels.

The chunk below generates a normally distributed covariate `covariate`,
the linear term contribution, the true phylogenetic effects we’ll use,
and the outcome variable `outcome`, all stored in a tibble called
`metadata`. Note that the effect size of the linear covariate is
explicitly set to 1:

``` r
covariate = rnorm(n)

linear_term = rnorm(n, mean = 1 * covariate, sd = sigma_resid)

true_phylo_effects = sigma_phylo * MASS::mvrnorm(1, mu = rep(0, n), Sigma = cor_mat)

metadata = tibble(sample_id = colnames(cor_mat),
                  covariate = covariate,
                  outcome   = linear_term + true_phylo_effects)

metadata
#> # A tibble: 120 × 3
#>    sample_id covariate outcome
#>    <chr>         <dbl>   <dbl>
#>  1 t86         2.45      1.93 
#>  2 t39        -1.65      0.983
#>  3 t31         0.796    -2.44 
#>  4 t112       -0.341    -2.14 
#>  5 t81        -1.41     -1.92 
#>  6 t50        -0.923    -1.28 
#>  7 t113        0.00990  -1.45 
#>  8 t34        -0.409     1.60 
#>  9 t4         -1.39     -0.886
#> 10 t13        -0.265    -0.746
#> # … with 110 more rows
```

Now we have our tree and the metadata that goes along with it. A quick
plot shows that the outcome correlates with the simulated covariate as
desired:

``` r
ggplot(metadata, aes(covariate, outcome)) + 
  geom_point() + 
  labs(title = "The simulated covariate correlates with the outcome") + 
  theme_light()
```
<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/scatter.png" width="65%" height="65%">

We can use the function `anpan::plot_outcome_tree()` to visually inspect
the tree and confirm that it also appears related to the outcome. The
dot on each leaf is shaded according to the outcome:

``` r
plot_outcome_tree(tr,
                  metadata, 
                  covariates = NULL,
                  outcome    = "outcome")
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/tree1.png" width="100%" />

You can sort of see by eye that the phylogeny correlates with the
outcome. The middle clade is generally brighter, and close neighbors
usually have about the same shade of color.

How do we *quantitatively* assess the impact of the phylogeny on the
outcome while also building in the relationship with the covariate? Use
a PGLMM.

## Fit the PGLMM

The code chunk below shows how to use `anpan` to fit a PGLMM that
examines this data for phylogenetic patterns while adjusting for our
covariate. It will take a couple minutes to run. By default
`anpan_pglmm` regularizes the noise ratio `sigma_phylo / sigma_resid`
with a Gamma(1,2) prior and runs a leave-one-out model comparison
against a “base” model that doesn’t have the phylogenetic component. The
default `family = "gaussian"` argument means the residual error is
normally distributed. This can be changed to `family = "binomial"` with
a binary outcome to run a phylogenetic logistic regression.

``` r
result = anpan_pglmm(meta_file      = metadata,
                     tree_file      = tr,
                     outcome        = "outcome",
                     covariates     = "covariate",
                     family         = "gaussian",
                     bug_name       = "sim_bug",
                     reg_noise      = TRUE,
                     loo_comparison = TRUE,
                     refresh        = 500,
                     show_plot_tree = FALSE)
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/cmat.png" width="65%" />

Aside from fitting the model, this command prints a plot (and a lot of
console output with messages about the progression of the MCMC sampler).
This plots shows the correlation matrix implied by the tree. This is how
the PGLMM sees the correlation structure of the leaves. (Side note: the
randomized tree name shows up because we didn’t provide one explicitly
and the function wasn’t able to pull one from the tree input either).

If you want to tl;dr the rest of the PGLMMs section, look at the model
comparison result to decide if the phylogeny is informative beyond the
base model:

``` r
result$loo$comparison
#>           elpd_diff se_diff
#> pglmm_fit   0.0       0.0  
#> base_fit  -22.4       5.9
```

The PGLMM is the best fitting model, and the difference in ELPD
(i.e. predictive performance score) for the base model is more than two
standard errors below zero. So in this case you can say the phylogeny
clearly contributes to the outcome. Given that we simulated the tree
with *σ*<sub>*p**h**y**l**o*</sub> ≠ 0, that is the correct conclusion.

If you want to see how the fit sees the effect of the tree, you can
examine the posterior distribution on the phylogenetic with a simple
interval plot laid out below the tree using `plot_tree_with_post()`:

``` r
plot_tree_with_post(tr,
                    metadata,
                    fit        = result$pglmm_fit,
                    covariates = "covariate",
                    outcome    = "outcome",
                    labels     = metadata$sample_id)
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/tree2.png" width="75%" />

You can see that the model fit confirms what we observed visually
earlier: the phylogenetic effect generally shifts the outcome up in the
middle clade and tightly correlated neighbors generally have very
similar phylogenetic effects.

But how do we estimate *clade* effects? It’s important to contextualize
the results in terms of the model formulation. A PGLMM doesn’t see the
tree, it sees the correlation matrix *Ω*. Human eyes can easily pick out
blocks in the matrix as discrete clades, but the model sees only a
single, constrained multivariate distribution. So a presentation like
this where the phylogenetic effects are set against the tree is a simple
presentation of the raw model fit, but can’t draw the sharp dividing
lines we might want.

In principle one could manually define a clade (ideally with some
orthogonal justification for the choice of membership) and sum the
phylogenetic effects of that clade to get a “clade effect”, then
contrast that quantity against a similar quantity summed over all
nonmembers. One could then compute the posterior on the difference
between the two clades. But automating the selection of clades is highly
non-trivial and beyond the scope of this package.

## Detailed interpretation

`result` is a list with five elements:

-   `model_input` - the input metadata that made it into the analysis
    after taking the samples that overlapped with the leaves of the
    tree, re-ordered to the order of samples given in the correlation
    matrix.
-   `cor_mat` - the correlation matrix derived from the tree
-   `pglmm_fit` - a
    [CmdStanMCMC](https://mc-stan.org/cmdstanr/reference/CmdStanMCMC.html)
    object containing the PGLMM fit
-   `base_fit` - another
    [CmdStanMCMC](https://mc-stan.org/cmdstanr/reference/CmdStanMCMC.html)
    object containing the “base” GLM fit (without the phylogenetic
    component)
-   `loo` - a list containing four elements:
    -   `pglmm_loo` - a [loo()](https://mc-stan.org/loo/) result for the
        PGLMM model using integrated importance weights
    -   `pglmm_ll_mat` - a matrix giving the integrated log-likelihood
        importance weights with for posterior iterations (rows) of each
        leaf (columns)
    -   `base_loo` - a [loo()](https://mc-stan.org/loo/) result for the
        base model
    -   `comparison` - a
        [loo_compare()](https://mc-stan.org/loo/reference/loo_compare.html)
        result comparing the two models by leave-one-out predictive
        performance.

The `pglmm_fit` part of the result is the model fit produced by
`cmdstanr` for the PGLMM. Any method applicable to [CmdStanMCMC
objects](https://mc-stan.org/cmdstanr/reference/CmdStanMCMC.html) works
on this, but of particular interest is the `summary()` method which
we’ll use to inspect model fit.

### Inspect model fit

We’ll use the `summary()` method here to pull out the posterior means
for several parameters (black) and compare them to their true values
(red). These parameters include for the covariate effects `beta`, the
`intercept`, residual noise term `sigma_resid`, the spread of
phylogenetic effects `sigma_phylo` and the per-leaf phylogenetic effects
(which are indexed in the same order as `model_input`):

``` r
post_summary = result$pglmm_fit$summary() |> 
  filter(grepl("beta|^intercept|sigma|^phylo_effect", variable)) |> 
  mutate(true_value = c(1,1,1, true_phylo_effects, 0))

post_summary[-c(4:113),] |> 
  ggplot(aes(mean, variable)) + 
  geom_point() + 
  geom_segment(aes(x = q5, xend = q95,
                   y = variable, yend = variable)) + 
  geom_point(aes(x = true_value), 
             color = 'firebrick1',
             size = 3) + 
  labs(x = 'value',
       y = 'parameter',
       title = 'Posterior mean & 90% interval in black, true values in red') + 
  theme_light()
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/post.png" width="65%" />

Most of the phylogenetic effects are cut from the plot for the sake of
visibility. We can see that the posterior mean for beta\[1\] (the effect
of the covariate) is fairly close to the true value (1), as are the
intercept (0) and noise terms (1 and 1). Importantly, the 90% posterior
intervals capture the true values.

So we mostly recaptured our simulation parameters, but how well does the
model really fit the data overall? We can use
`anpan::plot_tree_with_post_pred()` to overlay the posterior predictive
distribution for each leaf and show that, if held out, our model’s
predictions for that point would usually capture the true observation:

``` r
anpan::plot_tree_with_post_pred(tree_file  = tr,
                                meta_file  = metadata,
                                covariates = "covariate",
                                outcome    = "outcome",
                                fit        = result$pglmm_fit,
                                labels     = metadata$sample_id,
                                verbose    = FALSE)
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/post_pred.png" width="75%" />

So when observations (the colored dots) are held out, the posterior
predictive distribution for each leaf (the boxplots) generally capture
the true value, showing that our model generally fits the data well.

What about the posterior on the linear model component? We can visualize
that by taking some of the posterior draws (with `cmdstanr::draws()`) of
the line (the parameters `beta[1]` and `intercept`) and overlay those
onto the `outcome ~ covariate` scatterplot:

``` r
line_draws = result$pglmm_fit$draws(format = 'data.frame') |> 
  as_tibble() |> 
  select(beta = `beta[1]`, intercept) |> 
  slice_sample(n = 40)

result$model_input |> 
  ggplot(aes(covariate, outcome)) + 
  geom_point() + 
  geom_abline(data = line_draws,
              aes(slope = beta,
                  intercept = intercept),
              alpha = .2) + 
  theme_light()
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/vignette_figs/lines.png" width="65%" />

You can see that there’s a bit more uncertainty in the slope and
intercept than you might expect. This is because the model has to assess
this relationship in the context of the very flexible phylogenetic
component. If *σ*<sub>*p**h**y**l**o*</sub> is high and the phylogenetic
component if explaining most of the residual variation here, the linear
component is free to relax toward the prior distribution. Vice versa if
the phylogenetic component explains the variation poorly.

### `loo` interpretation

Let’s look at the `pglmm_loo` result:

``` r
result$loo$pglmm_loo
#> 
#> Computed from 4000 by 120 log-likelihood matrix
#> 
#>          Estimate   SE
#> elpd_loo   -194.4  7.2
#> p_loo        15.1  1.9
#> looic       388.9 14.5
#> ------
#> Monte Carlo SE of elpd_loo is 0.1.
#> 
#> Pareto k diagnostic values:
#>                          Count Pct.    Min. n_eff
#> (-Inf, 0.5]   (good)     117   97.5%   1087      
#>  (0.5, 0.7]   (ok)         3    2.5%   715       
#>    (0.7, 1]   (bad)        0    0.0%   <NA>      
#>    (1, Inf)   (very bad)   0    0.0%   <NA>      
#> 
#> All Pareto k estimates are ok (k < 0.7).
#> See help('pareto-k-diagnostic') for details.
```

PGLMM models are very flexible because they have a parameter for every
leaf. In some cases, this can cause the naive leave-one-out importance
weights to be unstable. `anpan` generates importance weights for each
observation by integrating the conditional likelihood for each
observation at each posterior iteration as described in section 3.6.1 of
Vehtari et al. (2016). This produces stable importance weights that we
can use for model comparison. Note that unstable importance weights can
still occur if the posterior on phylogenetic effects are poorly
constrained by the tree (i.e. the correlation matrix is close to the
identity matrix) and/or data (i.e. n is low, typically \<100 for
continuous outcomes or \<200 for binary outcomes, though these cutoffs
depend heavily on the tree as well).

The `loo()` result provides some diagnostics that can help confirm that
the importance weights are stable and we can trust the downstream model
comparison. In this case, we get one Pareto k diagnostic value that is
only “okay”. If there are bad or “very bad” k values, that indicates
that individual observations are having a strong effects on the model
fit, and hence that the loo-based model comparison shouldn’t be trusted.
That scenario can happen more frequently without regularization when
`reg_noise = FALSE`.

We only got a small number of non-good Pareto k value here (and none
that were bad), so in this case the model comparison should be fine.

Let’s look at the model comparison:

``` r
result$loo$comparison
#>           elpd_diff se_diff
#> pglmm_fit   0.0       0.0  
#> base_fit  -22.4       5.9
```

The `loo` package prints model comparison objects by placing the model
with the best leave-one-out predictive performance on the first row, in
this case the PGLMM fit. The difference in expected log pointwise
predictive density (ELPD) compared to the other model is shown in the
first column along with a standard error of the difference in the second
column. Here the ELPD difference is about -22.4 with a SE around +/-
5.9. So here we would conclude that the phylogenetic component of the
PGLMM clearly fits better than the base linear model. Given that we
simulated the tree with *σ*<sub>*p**h**y**l**o*</sub> ≠ 0, that is the
correct conclusion.

There’s a lot more to be said about loo model comparison that is beyond
the scope of this vignette. You can read more interpretation of loo
results on the [Cross-validation
FAQ](https://avehtari.github.io/modelselection/CV-FAQ.html#11_What_is_the_interpretation_of_ELPD__elpd_loo__elpd_diff)
written by the loo authors.

# Element testing

This section coming soon!

``` r
anpan_batch()
```

# References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-vehtari_glvm" class="csl-entry">

Vehtari, Aki, Tommi Mononen, Ville Tolvanen, Tuomas Sivula, and Ole
Winther. 2016. “Bayesian Leave-One-Out Cross-Validation Approximations
for Gaussian Latent Variable Models.” *Journal of Machine Learning
Research* 17 (103): 1–38. <http://jmlr.org/papers/v17/14-540.html>.

</div>

</div>

# Session Info

``` r
sessionInfo()
#> R version 4.2.0 (2022-04-22 ucrt)
#> Platform: x86_64-w64-mingw32/x64 (64-bit)
#> Running under: Windows 10 x64 (build 19043)
#> 
#> Matrix products: default
#> 
#> locale:
#> [1] LC_COLLATE=English_United States.utf8 
#> [2] LC_CTYPE=English_United States.utf8   
#> [3] LC_MONETARY=English_United States.utf8
#> [4] LC_NUMERIC=C                          
#> [5] LC_TIME=English_United States.utf8    
#> 
#> attached base packages:
#> [1] stats     graphics  grDevices utils     datasets  methods   base     
#> 
#> other attached packages:
#> [1] purrr_0.3.4   ape_5.6-2     dplyr_1.0.9   tibble_3.1.7  ggplot2_3.3.6
#> [6] anpan_0.2.0  
#> 
#> loaded via a namespace (and not attached):
#>  [1] Rcpp_1.0.8.3         lattice_0.20-45      listenv_0.8.0       
#>  [4] tidyr_1.2.0          ps_1.7.0             assertthat_0.2.1    
#>  [7] digest_0.6.29        utf8_1.2.2           parallelly_1.31.1   
#> [10] R6_2.5.1             backports_1.4.1      evaluate_0.15       
#> [13] highr_0.9            pillar_1.7.0         rlang_1.0.2         
#> [16] rstudioapi_0.13      data.table_1.14.2    furrr_0.3.0         
#> [19] checkmate_2.1.0      rmarkdown_2.14       labeling_0.4.2      
#> [22] stringr_1.4.0        loo_2.5.1            munsell_0.5.0       
#> [25] compiler_4.2.0       xfun_0.31            pkgconfig_2.0.3     
#> [28] globals_0.15.0       htmltools_0.5.2      tidyselect_1.1.2    
#> [31] tensorA_0.36.2       progressr_0.10.0     codetools_0.2-18    
#> [34] matrixStats_0.62.0   future_1.25.0        fansi_1.0.3         
#> [37] viridisLite_0.4.0    crayon_1.5.1         withr_2.5.0         
#> [40] MASS_7.3-56          grid_4.2.0           distributional_0.3.0
#> [43] nlme_3.1-157         jsonlite_1.8.0       gtable_0.3.0        
#> [46] lifecycle_1.0.1      DBI_1.1.2            magrittr_2.0.3      
#> [49] posterior_1.2.1      scales_1.2.0         cli_3.3.0           
#> [52] stringi_1.7.6        farver_2.1.0         ellipsis_0.3.2      
#> [55] ggdendro_0.1.23      generics_0.1.2       vctrs_0.4.1         
#> [58] tools_4.2.0          glue_1.6.2           processx_3.5.3      
#> [61] abind_1.4-5          parallel_4.2.0       fastmap_1.1.0       
#> [64] yaml_2.3.5           colorspace_2.0-3     phylogram_2.1.0     
#> [67] cmdstanr_0.5.2       knitr_1.39           patchwork_1.1.1
```
