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

Here we generate the true effects of the pathway intercepts/effects. We apply a true pathway effect of +/-0.67 to the first two pathways (these will be the effects we try to detect) and 0 to everything else.

```R
pwy_true_params = data.table(pwy              = paste0("pwy", 1:n_pwy),
                             pwy_intercept    = rnorm(n_pwy),
                             pwy_group_effect = c(c(0.67, -0.67),
                                                  rep(0, n_pwy - 2)))
pwy_true_params

#>       pwy pwy_intercept pwy_group_effect
#>    <char>         <num>            <num>
#> 1:   pwy1    -0.7152422             0.67
#> 2:   pwy2    -0.7526890            -0.67
#> 3:   pwy3    -0.9385387             0.00
#> 4:   pwy4    -1.0525133             0.00
#> 5:   pwy5    -0.4371595             0.00
#> 6:   pwy6     0.3311792             0.00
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

Both effects are fairly visually obvious. We'll see how well the model can detect these effects in the next section. 

## Fit the pathway model

We first create a 0/1 indicator variable, then fit the model with `anpan_pwy_ranef()`:

```R
bug_pwy_dat[, group01 := as.numeric(group == "case")]
pwy_result = anpan_pwy_ranef(bug_pwy_dat = bug_pwy_dat,
                             group_ind = "group01")
```

Our result is a tibble with columns containing the fit and the summary. Let's look at the summary:

```R
pwy_result$summary_df[[1]]

#> # A tibble: 17 × 14
#>    pwy   hit   variable             mean  median     sd    mad     q5     q95     q1    q99  rhat ess_bulk ess_tail
#>    <chr> <lgl> <chr>               <dbl>   <dbl>  <dbl>  <dbl>  <dbl>   <dbl>  <dbl>  <dbl> <dbl>    <dbl>    <dbl>
#>  1 NA    NA    species_beta[1]    0.855   0.855  0.0313 0.0315  0.804  0.905   0.779  0.926  1.00    4563.    2481.
#>  2 NA    NA    sigma              1.01    1.01   0.0205 0.0201  0.975  1.04    0.962  1.06   1.00    4515.    2646.
#>  3 NA    NA    sd_pwy_int         0.698   0.626  0.293  0.224   0.365  1.25    0.306  1.78   1.00    1124.    1625.
#>  4 NA    NA    sd_pwy_effects     0.420   0.396  0.138  0.119   0.245  0.678   0.204  0.851  1.00    1495.    2143.
#>  5 pwy1  NA    pwy_intercepts[1] -0.111  -0.117  0.312  0.283  -0.599  0.399  -0.847  0.723  1.00    1122.    1515.
#>  6 pwy2  NA    pwy_intercepts[2] -0.354  -0.362  0.314  0.289  -0.858  0.164  -1.08   0.508  1.00    1088.    1457.
#>  7 pwy3  NA    pwy_intercepts[3] -0.277  -0.280  0.312  0.279  -0.774  0.222  -1.02   0.568  1.00    1097.    1463.
#>  8 pwy4  NA    pwy_intercepts[4] -0.406  -0.409  0.310  0.281  -0.894  0.0922 -1.14   0.427  1.00    1109.    1415.
#>  9 pwy5  NA    pwy_intercepts[5]  0.174   0.167  0.313  0.287  -0.310  0.690  -0.543  1.01   1.00    1012.    1477.
#> 10 pwy6  NA    pwy_intercepts[6]  0.958   0.949  0.311  0.284   0.484  1.48    0.207  1.80   1.00    1038.    1586.
#> 11 pwy1  TRUE  pwy_effects[1]     0.680   0.682  0.145  0.145   0.435  0.910   0.338  1.00   1.00    5474.    2922.
#> 12 pwy2  TRUE  pwy_effects[2]    -0.542  -0.539  0.144  0.143  -0.780 -0.306  -0.887 -0.209  1.00    5507.    3055.
#> 13 pwy3  FALSE pwy_effects[3]     0.0540  0.0540 0.135  0.139  -0.167  0.278  -0.264  0.361  1.00    5260.    3233.
#> 14 pwy4  FALSE pwy_effects[4]    -0.0762 -0.0732 0.130  0.130  -0.292  0.136  -0.380  0.225  1.00    4646.    3242.
#> 15 pwy5  FALSE pwy_effects[5]    -0.138  -0.138  0.136  0.138  -0.361  0.0789 -0.452  0.169  1.00    4376.    2467.
#> 16 pwy6  FALSE pwy_effects[6]    -0.107  -0.107  0.130  0.126  -0.326  0.102  -0.425  0.197  1.00    5770.    3093.
#> 17 NA    NA    global_intercept  -3.56   -3.55   0.301  0.270  -4.05  -3.09   -4.39  -2.86   1.00    1038.    1461.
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
