Make sure you have loaded the libraries from [the main anpan_tutorial page](https://github.com/biobakery/biobakery/wiki/anpan_tutorial)!

# Pathway random effects model

The pathway model uses a random effects model applied to the pathways in a single bug. It looks for pathways that differ substantially in abundance between two groups while accounting for the correlation with species abundance. Using the standard `lme4` formula syntax, the model is:

**log10(pwy_abd) ~ log10(species_abd) + (1|pwy) + (0 + group|pwy) + intercept**  

The relevant functions to fit the model are `anpan_pwy_ranef()` and `anpan_pwy_ranef_batch()`.

---

<h2>Table of Contents</h2>

<!-- TOC -->

- [Pathway random effects model](#1-pathway-random-effects-model)
    - [Simulate data](#simulate-data)
    - [Fit the pathway model](#fit-the-pathway-model)
    - [Examine the results](#examine-the-results)
<!-- /TOC -->

-----


A few notes on this model:

* Because we're working with log abundances, zeros are discarded. (side note: we once tried a censored model that didn't discard zeros but instead modeled them as unknown low values. It added a lot of complexity and made no practical difference in the results.)
* The relationship between species abundance and pathway abundance is measured globally using data from all pathways in the bug.
* each pathway has its own intercept (that's the `(1|pwy)` term), but these intercepts are partially pooled across pathways
  * These terms come from a $Normal(0, \sigma_{int})$ distribution. The prior on $\sigma_{int}$ is a $t_{5, 0, 2.5}$ distribution
* each pathway has its own group effect (that's the `(0+group|pwy)` term). These are also pooled across pathways, but they are independent of the pathway intercepts
  * These terms come from a $Normal(0, \sigma_{effects})$ distribution. The prior on $\sigma_{effects}$ is a relatively aggressive $exponential(3)$ distribution.
* There are some additional weak priors on several parameters. The best place to inspect these in the model code itself in the installation folder `anpan/stan/pwy_ranef.stan`
    * If you don't know where this file is located on your system, you can use `system.file('stan', 'pwy_ranef.stan', package = 'anpan')` to find it.

## Simulate data

In this section we'll simulate pathway level data. For the sake of simplicity we'll simulate only 6 pathways, though many bugs usually have sufficient data for a dozen or more. Throughout this section we'll include "log10_" in the name of some variables because that's how they'll be calculated in practice (by taking logarithms of real abundance measurments), even though we're not calculating any logarithms here.

First we generate the log10 species abundance with a simple call to `rnorm(n)`:

```R
n = 200
n_pwy = 6
set.seed(123)
species_abd_df = data.table(log10_species_abd = rnorm(n),
                            group             = sample(c("case", "control"),
                                                       size = n,
                                                       replace = TRUE),
                            sample_id         = paste0("sample", 1:n))
```

Here we generate the true effects of the pathway intercepts/effects. We apply a true pathway effect of +/-0.5 to the first two pathways (these will be the effects we try to detect) and 0 to everything else.

```R
pwy_true_params = data.table(pwy              = paste0("pwy", 1:n_pwy),
                             pwy_intercept    = rnorm(n_pwy),
                             pwy_group_effect = c(c(0.5, -0.5),
                                                  rep(0, n_pwy - 2)))
pwy_true_params

#>     pwy pwy_intercept pwy_group_effect
#> 1: pwy1     1.2203937              0.5
#> 2: pwy2     0.2036604             -0.5
#> 3: pwy3    -0.7341300              0.0
#> 4: pwy4     1.2589782              0.0
#> 5: pwy5     1.3953866              0.0
#> 6: pwy6    -1.4200627              0.0
```


Then we generate the log pathway abundances. Some things to note:

* We subtract 3 from the lo10_pwy_abd mean as a global intercept just because real pathway abundance measurements are usually pretty low
* We put a 0.85 global slope on the linear relationship between pathway abundance and species abundance. This implies that the pathways in the species aren't detected as efficiently as the species itself.
* The true pathway effects get applied to the cases in the last line. After `mean = `, the four terms in the sum are the four components of the linear predictor in the model, i.e.
  * the global intercept (-3)
  * the global `log10_pwy ~ log10_species` relationship (0.85)
  * the pathway level intercepts
  * the pathway effects applied to cases

```R
pwy_grid = expand.grid(sample_id = paste0("sample", 1:n),
                       pwy       = paste0("pwy", 1:n_pwy)) |>
  as.data.table()
bug_pwy_dat = pwy_grid[species_abd_df, on = "sample_id"][pwy_true_params, on = "pwy"]
bug_pwy_dat[, log10_pwy_abd := rnorm(n * n_pwy,
                                     mean = -3 +
                                            0.85 * log10_species_abd +
                                            pwy_intercept +
                                            (group == "case") * pwy_group_effect)]
```

Let's look at a plot of the simulated data:

```R
bug_pwy_dat |>
  ggplot(aes(log10_species_abd,
             log10_pwy_abd)) +
  geom_point(aes(color = group), size = 1) +
  facet_wrap("pwy") +
  scale_color_manual(values = c("case" = "red",
                                "control" = "lightblue")) +
  theme_bw()
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/wiki_figs/ranef_data.png" width="700" height="500"/>

By chance the positive effect in the first pathway is fairly visually obvious. The negative effect in pwy2 is a bit harder to see. We'll see how well the model can detect these effects in the next section.

## Fit the pathway model

We first create a 0/1 indicator variable, then fit the model with `anpan_pwy_ranef()`:

```R
bug_pwy_dat[, group01 := as.numeric(group == "case")]
pwy_result = anpan_pwy_ranef(bug_pwy_dat = bug_pwy_dat,
                             group_ind = "group01")
```

Our result is a data frame with columns containing the fit and the summary. Let's look at the summary:

```R
pwy_result$summary_df[[1]]
#> # A tibble: 17 × 14
#>    pwy   hit   variable       mean   median     sd    mad      q5    q95      q1
#>    <chr> <lgl> <chr>         <dbl>    <dbl>  <dbl>  <dbl>   <dbl>  <dbl>   <dbl>
#>  1 <NA>  NA    species_b…  0.829    0.829   0.0301 0.0303  0.781   0.879  0.759 
#>  2 <NA>  NA    sigma       1.02     1.02    0.0208 0.0204  0.991   1.06   0.977 
#>  3 <NA>  NA    sd_pwy_int  1.52     1.40    0.573  0.461   0.851   2.64   0.708 
#>  4 <NA>  NA    sd_pwy_ef…  0.404    0.381   0.137  0.122   0.230   0.657  0.184 
#>  5 pwy1  NA    pwy_inter…  1.08     1.07    0.643  0.571   0.0747  2.16  -0.475 
#>  6 pwy2  NA    pwy_inter… -0.0416  -0.0563  0.643  0.579  -1.03    1.01  -1.64  
#>  7 pwy3  NA    pwy_inter… -1.18    -1.19    0.640  0.567  -2.19   -0.125 -2.84  
#>  8 pwy4  NA    pwy_inter…  0.916    0.899   0.642  0.565  -0.0778  1.98  -0.739 
#>  9 pwy5  NA    pwy_inter…  0.926    0.904   0.641  0.570  -0.0662  2.00  -0.704 
#> 10 pwy6  NA    pwy_inter… -1.78    -1.78    0.642  0.569  -2.79   -0.731 -3.43  
#> 11 pwy1  TRUE  pwy_effec…  0.396    0.394   0.139  0.140   0.170   0.624  0.0824
#> 12 pwy2  TRUE  pwy_effec… -0.733   -0.733   0.150  0.153  -0.979  -0.486 -1.08  
#> 13 pwy3  FALSE pwy_effec…  0.00258  0.00278 0.136  0.134  -0.220   0.233 -0.312 
#> 14 pwy4  FALSE pwy_effec… -0.0778  -0.0783  0.134  0.132  -0.301   0.148 -0.392 
#> 15 pwy5  FALSE pwy_effec… -0.115   -0.113   0.135  0.133  -0.338   0.104 -0.439 
#> 16 pwy6  FALSE pwy_effec… -0.00898 -0.00852 0.137  0.134  -0.237   0.220 -0.334 
#> 17 <NA>  NA    global_in… -2.57    -2.55    0.636  0.557  -3.62   -1.58  -4.16  
#> # … with 4 more variables: q99 <dbl>, rhat <dbl>, ess_bulk <dbl>,
#> #   ess_tail <dbl>
#> # ℹ Use `colnames()` to see all variable names
```

We can see in the `hit` column that pwy1 and pwy2 were both correctly called as hits.

## Examine the results

There are two functions for plotting the results of the pathway model. `plot_pwy_ranef_intervals()` compactly plots 98% intervals for pathways (faceted by bug as appropriate). It will automatically highlight "hits" (as defined by the conditions in the help documentation of `anpan_pwy_ranef()`) in red.

```R
plot_pwy_ranef_intervals(pwy_result)
```

<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/wiki_figs/ranef_ints.png" width="700" height="500"/>

The next plotting function is `plot_pwy_ranef()`. This creates a plot of the data overlaid with posterior draws of the estimated species:pwy relationship by pathway.

```R
plot_pwy_ranef(bug_pwy_dat   = bug_pwy_dat,
               pwy_ranef_res = pwy_result,
               group_ind     = "group01",
               group_labels  = c("control", "case"))
#> Warning in plot_pwy_ranef(bug_pwy_dat = bug_pwy_dat, pwy_ranef_res =
#> pwy_result, : Couldn't determine the bug name from inputs, setting a
#> placeholder.
```
<img src="https://raw.githubusercontent.com/biobakery/anpan/main/vignettes/wiki_figs/ranef_plots.png" width="700" height="500"/>

You can see the clear visual separation between the two groups in the first two bugs, while the draws from the other four pathways tend to overlap.
