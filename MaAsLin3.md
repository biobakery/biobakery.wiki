# MaAsLin 3.0 tutorial

[**MaAsLin3**](http://huttenhower.sph.harvard.edu/MaAsLin3) is the next generation of **M**a**A**s**L**in (**M**icrobiome **M**ultivariable **A**ssociations with **L**inear Models). This comprehensive R package efficiently determines multivariable associations between phenotypic metadata and microbial meta-omics features. Relative to MaAsLin 2, MaAsLin 3 introduces the ability to quantify and test for **both abundance and prevalence associations** while **better accounting for compositionality**. By incorporating generalized linear models, MaAsLin 3 accommodates most modern epidemiological study designs including cross-sectional and longitudinal studies.

If you use the MaAsLin 3 software, please cite our manuscript: 

> William A. Nickols, Jacob T. Nearing, Kelsey N. Thompson, Jiaxian Shen, Curtis Huttenhower. 
MaAsLin 3: Refining and extending generalized multivariate linear models for meta-omic association discovery. (In progress).

### Support ###
The user manual can be found [here](https://github.com/biobakery/Maaslin3). If you have questions, please direct them to the [MaAsLin Forum](https://forum.biobakery.org/c/Downstream-analysis-and-statistics/maaslin). 

## Contents
* [1. Installing R](#1-installing-r)
* [2. Installing MaAsLin 3](#2-installing-maaslin-3)
* [3. Microbiome association detection with MaAsLin 3](#3-microbiome-association-detection-with-maaslin-3)
  * [3.1 MaAsLin 3 input](#31-maaslin-3-input)
  * [3.2 Running MaAsLin 3](#32-running-maaslin-3)
  * [3.3 MaAsLin 3 output](#33-maaslin-3-output)
* [4. Advanced Topics](#4-advanced-topics)
  * [4.1 Absolute abundance](#41-absolute-abundance)
  * [4.2 Random Effects](#42-random-effects)
  * [4.3 Interactions](#43-interactions)
  * [4.4 Level contrasts](#44-level-contrasts)
  * [4.5 Group-wise differences](#45-group-wise-differences)
  * [4.6 Contrast tests](#46-contrast-tests)
* [5. Command line](#5-command-line)

## 1. Installing R

[R](https://www.r-project.org/) is a programming language specializing in statistical computing and graphics. You can use R just the same as any other programming languages, but it is most useful for statistical analyses, with well-established packages for common tasks such as [linear modeling](https://cran.r-project.org/web/packages/lme4/index.html), ['omic data analysis](https://bioconductor.org/), [machine learning](http://topepo.github.io/caret/index.html), and [visualization](https://ggplot2.tidyverse.org/). We have created a short introduction tutorial [here](https://github.com/biobakery/biobakery/wiki/Introduction-to-R#1-lab-setup-and-basics-in-r), but we note there are many other more comprehensive tutorials out there to learn R. 

#### Installing R for the first time

You can download and install the free R software environment [here](https://cloud.r-project.org/). Note that you should download the latest release - this will ensure the R version you have is compatible with MaAsLin 3.

#### (Optional) the RStudio IDE

[RStudio](https://rstudio.com/products/rstudio/) is a freely available IDE (integrated development environment) for R. It is a "wrapper" around R with some additional functionalities that make programming in R a bit easier. Feel free to download RStudio and explore its interface - but it is not required for this tutorial.

#### Important: the correct R version

If you already have R installed, then it is possible that the R version you have does not support MaAsLin 3. The easiest way to check this is to launch R/RStudio, and in the console ("Console" pane in RStudio), type in the following command:

```R
sessionInfo()
```

The first line of output message should indicate your current R version. For example:

```
> sessionInfo()
R version 4.4.1 (2024-06-14)
```

For MaAsLin 3 to install, you will need R >= 4.3. If your version is older than that, please refer to section [Installing R for the first time](#installing-r-for-the-first-time) to download the latest R. Note that RStudio users will need to have RStudio "switch" to this later version once it is installed. This should happen automatically for Windows and Mac OS users when you relaunch RStudio. For Linux users you might need to bind the correct R executable. For more information, look [here](https://support.rstudio.com/hc/en-us/articles/200486138-Changing-R-versions-for-RStudio-desktop). Either way, once you have the correct version installed, launch the software and use `sessionInfo()` to make sure that you indeed have R >= 4.3.

## 2. Installing MaAsLin 3

The latest development version of MaAsLin 3 can be installed from GitHub using the `devtools` package.

```R
if (!require('kableExtra', character.only = TRUE)) {
  install.packages('kableExtra')
}

# Install devtools if not present
if (!require('devtools', character.only = TRUE)) {
  install.packages('devtools')
}

# Install MaAsLin 3
library("devtools")
install_github("biobakery/maaslin3")
```

```R
for (lib in c('maaslin3', 'dplyr', 'ggplot2', 'knitr', 'kableExtra')) {
    suppressPackageStartupMessages(require(lib, character.only = TRUE))
}
```

## 3. Microbiome association detection with MaAsLin 3

To run MaAsLin 3, the user must supply a table of per-sample feature abundances (with zeros still included), a table of per-sample metadata, and either a formula or fixed effects (random effects may also be added) that specify how the metadata should relate to the feature prevalence (how likely the feature is to be present or absent) and abundance (how much of the feature is there if it's there). MaAsLin 3 will return a table of associations including an effect size and p-value for each feature-metadatum association and a folder of visuals including a summary plot and diagnostic plots for significant associations.

### 3.1 MaAsLin 3 input

MaAsLin3 requires two input files.

1. Feature abundance data frame
    * Formatted with features as columns and samples as rows.
    * The transpose of this format is also okay.
    * Possible features include taxonomy or genes. These can be relative abundances or counts.
    * This can be a filepath to a tab-delimited file.
2. Metadata data frame
    * Formatted with variables as columns and samples as rows.
    * The transpose of this format is also okay.
    * Possible metadata include gender or age.
    * This can be a filepath to a tab-delimited file.

The data file can contain samples not included in the metadata file (along with the reverse case). For both cases, those samples not included in both files will be removed from the analysis. Also, the samples do not need to be in the same order in the two files as the row and columns will be scanned and rearranged as needed.

Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files). The files provided were generated from the Human Microbiome Project 2 (HMP2) data which can be downloaded from https://ibdmdb.org/.

* [``HMP2_taxonomy.tsv``](https://github.com/biobakery/maaslin3_tutorial_files/blob/main/maaslin3_tutorial/input/HMP2_taxonomy.tsv): a tab-delimited file with samples as rows and species as columns. It is a subset of the full HMP2 taxonomy that includes just some of the the species abundances.
* [``HMP2_metadata.tsv``](https://github.com/biobakery/maaslin3_tutorial_files/blob/main/maaslin3_tutorial/input/HMP2_metadata.tsv): a tab-delimited file with samples as rows and metadata as columns. It is a subset of the full HMP2 metadata that includes just some of the fields.

```R
# Read abundance table
taxa_table_name <- system.file("extdata", "HMP2_taxonomy.tsv", package = "maaslin3")
taxa_table <- read.csv(taxa_table_name, sep = '\t')

# Read metadata table
metadata_name <- system.file("extdata", "HMP2_metadata.tsv", package = "maaslin3")
metadata <- read.csv(metadata_name, sep = '\t')

# Factor the categorical variables to test IBD against healthy controls
metadata$diagnosis <- 
  factor(metadata$diagnosis, levels = c('nonIBD', 'UC', 'CD'))
metadata$dysbiosis_state <- 
  factor(metadata$dysbiosis_state, levels = c('none', 'dysbiosis_UC', 'dysbiosis_CD'))
metadata$antibiotics <- 
  factor(metadata$antibiotics, levels = c('No', 'Yes'))

# Check how the dataframes look like
taxa_table[1:5, 1:5]
metadata[1:5, 1:5]
```

```
           Phocaeicola_vulgatus Faecalibacterium_prausnitzii Bacteroides_uniformis Prevotella_copri_clade_A Bacteroides_stercoris
CSM5FZ3N_P            0.4265226                  0.060255109          0.2692411314            0.00000000000           0.000000000
CSM5FZ3R_P            0.5369584                  0.007396904          0.2526048469            0.00000000000           0.008390958
CSM5FZ3T_P            0.5911821                  0.000000000          0.0000000000            0.00000000000           0.000000000
CSM5FZ3V_P            0.2661378                  0.029680329          0.4004265260            0.00000000000           0.000000000
CSM5FZ3X_P            0.6601039                  0.003596740          0.0008804283            0.00001308102           0.001335669

           participant_id    site_name week_num    reads diagnosis
CSM5FZ3N_P          C3001 Cedars-Sinai        0  9961743        CD
CSM5FZ3R_P          C3001 Cedars-Sinai        2 16456391        CD
CSM5FZ3T_P          C3002 Cedars-Sinai        0 10511448        CD
CSM5FZ3V_P          C3001 Cedars-Sinai        6 17808965        CD
CSM5FZ3X_P          C3002 Cedars-Sinai        2 13160893        CD
```

### 3.2 Running MaAsLin 3

MaAsLin 3 is run by specifying the
abundance table (`input_data`), the metadata table (`input_metadata`),
the output directory (`output`), and a model. The model can come from a
formula or vectors of terms. In either case, variable names should not
have spaces or unusual characters.

* *Formula*: The `formula` parameter should be set to any formula that
satisfies the `lme4` specifications: fixed effects, random effects
([section 4.2](#random-effects)), interaction terms ([section
4.3](#interactions)), polynomial terms, and more can all be included. If
categorical variables are included as fixed effects, each level will be
tested against the first factor level. In addition, ordered predictors
([section 4.4](#level-contrasts)) and group predictors ([section
4.5](#group-wise-differences)) can be included by including
`group(variable_name)` and `ordered(variable_name)` in the formula. When
the data involve paired or matched case-control samples, conditional
logistic regression can be run by specifying the grouping variable with
`strata(variable_name)`.
* *Vectors*: Alternatively, a vector of variable names can be supplied
to the parameters `fixed_effects`, `random_effects`, `group_effects`,
`ordered_effects`, and `strata_effects`. Categorical variables 
should either be ordered as
factors beforehand, or `reference` should be provided as a string of
'variable,reference' semi-colon delimited for multiple variables (e.g.,
`variable_1,reference_1;variable_2,reference_2`). NOTE: adding a space
between the variable and level might result in the wrong reference level
being used.

**Because MaAsLin 3 identifies prevalence (presence/absence)
associations, sample read depth (number of reads) should be included as
a covariate if available. Deeper sequencing will likely increase feature
detection in a way that could spuriously correlate with metadata of
interest when read depth is not included in the model.**

#### Running MaAsLin 3 on HMP2 data

The following command runs MaAsLin 3 on the HMP2 data, running a multivariable
regression model to test for the association between microbial species abundance and prevalence
versus IBD diagnosis and [dysbiosis scores](https://www.nature.com/articles/s41586-019-1237-9) while controlling for antibiotic usage, age, and the sampling depth (reads). The abundance associations come from fitting multivariate linear models to the log base 2 relative abundances of features in samples in which the feature is present. The prevalence associations come from fitting multivariate logistic models to the presence/absence data for a feature across all samples. Outputs are directed to a folder called `hmp2_output` under the current working directory (`output = "hmp2_output"`).

To show one of each type of plot (see below), the maximum number of significant associations to plot has been increased with `max_pngs=100` (default `30`). All other parameters beyond the first four are the default parameters but are still included for clarity:

* Total sum scaling (`normalization = 'TSS'`) with a log transformation (`'transform = 'LOG'`) afterwards will be used. These are almost always the recommended choices (and all MaAsLin 3 evaluations were performed with these options), but other normalizations and transformations are allowed (see `normalization` and `transform` in `?maaslin3`). 
* A data augmentation procedure is used to avoid linear separability in the logistic regressions (`augment = TRUE`). This is almost always recommended, though it can be turned off (see `augment` in the manual). 
* Continuous metadatum variables are z-score standardized (subtract the mean, divide by the standard deviation) with `standardize = TRUE` so that the coefficients will be on the same scale (improving visualization).
* A nominal FDR level of 0.1 (`max_significance = 0.1`) determines which associations are significant, but this can also be changed (see `max_significance` in the manual). 
* For the abundance coefficients, to account for compositionality in relative abundance data, significance is determined by comparing against the median coefficient for a metadatum across the features (`median_comparison_abundance`). Since prevalence coefficients do not have the same compositional properties, they are instead compared against 0 (`median_comparison_prevalence`). See below for a [discussion](#median-comparisons) of these parameters.
* One CPU is used for fitting (`cores = 1`).

The abundance, prevalence, and variance filtering parameters are not
included, and they are 0 by default. **Different from other differential
abundance tools, low prevalence features need not be filtered out**
since the prevalence modeling in MaAsLin 3 already accounts for high
proportions of zeros. However, filtering low prevalence features might improve
power.
```R
set.seed(1)
fit_out <- maaslin3(input_data = taxa_table,
                    input_metadata = metadata,
                    output = 'hmp2_output',
                    formula = '~ diagnosis + dysbiosis_state +
                        antibiotics + age + reads',
                    normalization = 'TSS',
                    transform = 'LOG',
                    augment = TRUE,
                    standardize = TRUE,
                    max_significance = 0.1,
                    median_comparison_abundance = TRUE,
                    median_comparison_prevalence = FALSE,
                    max_pngs = 100,
                    cores = 1)
```

#### Median comparisons

When `median_comparison_abundance` or `median_comparison_prevalence` are on, the coefficients for a metadatum will be tested against the median coefficient for that metadatum (median across the features). Otherwise, the coefficients will be tested against 0. For abundance associations, this is designed to account for compositionality, the idea that **testing against zero on the relative scale is not equivalent to testing against zero on the absolute scale**. The [user manual](https://github.com/biobakery/Maaslin3) contains a more extensive discussion of when to use `median_comparison_abundance` and `median_comparison_prevalence`, but in summary:

* `median_comparison_abundance` is `TRUE` by default and should be used to make inference on the absolute scale when using relative abundance data. When `median_comparison_abundance` is `TRUE`, only the p-values and q-values change. The coefficients returned are still the relative abundance coefficients unless `subtract_median` is `TRUE`, in which case the median will be subtracted.
* `median_comparison_abundance` should be `FALSE` when (1) testing for significant relative associations, (2) testing for absolute abundance associations under the assumption that the total absolute abundance is not changing, or (3) testing for significant absolute associations when supplying spike-in or total abundances with `unscaled_abundance`.
* `median_comparison_prevalence` is `FALSE` by default.

### 3.3 MaAsLin 3 output

The HMP2 outputs can be found in [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/hmp2_output).

#### Significant associations

The main output from MaAsLin 3 is the list of significant associations in `significant_results.tsv`. This lists all associations that pass MaAsLin 3's significance threshold, ordered by increasing joint q-value. The format is:

  * `feature` and `metadata` are the feature and metadata names.
  * `value` and `name` are the value of the metadata and variable name from the model.
  * `coef` and `stderr` are the fit coefficient and standard error from the model. In abundance models, a one-unit change in the metadatum variable corresponds to a $2^{\textrm{coef}}$ fold change in the relative abundance of the feature. In prevalence models, a one-unit change in the metadatum variable corresponds to a $\textrm{coef}$ change in the log-odds of a feature being present.
  * `pval_individual` and `qval_individual` are the p-value and false discovery rate (FDR) corrected q-value of the individual association. FDR correction is performed over all non-NA p-values in the abundance and prevalence modeling separately.
  * `model` specifies whether the association is abundance or prevalence.
  * `N` and `N.not.zero` are the total number of data points and the total number of non-zero data points for the feature.
  * `pval_joint` and `qval_joint` are the p-value and q-value of the joint prevalence and abundance association. The p-value comes from plugging in the minimum of the association's abundance and prevalence p-values into the Beta(1,2) CDF. It is interpreted as the probability that either the abundance or prevalence association would be as extreme as observed if there was neither an abundance nor prevalence association between the feature and metadatum.
  
|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |qval_individual     |model     |N   |N.not.zero|pval_joint          |qval_joint          |
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|----------|----|----------|--------------------|--------------------|
|Phocaeicola_sartorii                    |reads          |reads       |reads                      |-0.24               |0.148             |0.499               |0.674               |abundance |1530|424       |1.08e-43            |1.14e-40            |
|Phocaeicola_sartorii                    |reads          |reads       |reads                      |1.1                 |0.0787            |5.42e-44            |5.73e-41            |prevalence|1530|424       |1.08e-43            |1.14e-40            |
|Faecalibacterium_prausnitzii            |dysbiosis_state|dysbiosis_CD|dysbiosis_statedysbiosis_CD|-2.18               |0.309             |1.06e-06            |5.62e-05            |abundance |1530|1370      |7.09e-35            |3.74e-32            |
|Faecalibacterium_prausnitzii            |dysbiosis_state|dysbiosis_CD|dysbiosis_statedysbiosis_CD|-3.49               |0.282             |3.54e-35            |1.87e-32            |prevalence|1530|1370      |7.09e-35            |3.74e-32            |
|Bifidobacterium_longum                  |age            |age         |age                        |-0.129              |0.106             |0.422               |0.61                |abundance |1530|843       |2.02e-29            |7.12e-27            |
|Bifidobacterium_longum                  |age            |age         |age                        |-0.672              |0.0594            |1.01e-29            |2.67e-27            |prevalence|1530|843       |2.02e-29            |7.12e-27            |
|Clostridium_sp_AM49_4BH                 |diagnosis      |CD          |diagnosisCD                |-0.68               |0.344             |0.11                |0.252               |abundance |1530|344       |2.22e-28            |5.87e-26            |
|Clostridium_sp_AM49_4BH                 |diagnosis      |CD          |diagnosisCD                |-1.81               |0.163             |1.11e-28            |2.35e-26            |prevalence|1530|344       |2.22e-28            |5.87e-26            |
|Phocaeicola_dorei                       |reads          |reads       |reads                      |-0.519              |0.197             |0.372               |0.569               |abundance |1530|769       |5.13e-25            |1.08e-22            |

  
#### Full output file structure

MaAsLin 3 generates two types of output files explained below: data and visualizations. In addition, the object returned from `maaslin3` (`fit_out` above) contains all the data and results (see `?maaslin_fit`).

1. Data output files
    * ``significant_results.tsv``
        * Described above.
    * ``all_results.tsv``
        * Same format as above but for all associations and with an extra column listing any errors from the model fitting.
    * ``features``
        * This folder includes the filtered, normalized, and transformed versions of the input feature table.
        * These steps are performed sequentially in the above order.
        * If an option is set such that a step does not change the data, the resulting table will still be output.
    * ``models_LM.rds`` and ``models_logistic.rds``
        * These files contain a list with every model fit object (`LM` for linear models, `logistic` for logistic models).
        * It will only be generated if `save_models` is set to TRUE.
    * ``residuals_LM.rds`` and ``residuals_logstic.rds``
        * These files contain a data frame with residuals for each feature. For the logistic fits, the residuals are the deviance residuals.
    * ``fitted_LM.rds`` and ``fitted_logistic.rds``
        * These files contain a data frame with fitted values for each feature.
    * ``ranef_LM.rds`` and ``ranef_logistic.rds``
        * These files contain a data frame with extracted random effects for each feature (when random effects are specified).
    * ``maaslin3.log``
        * This file contains all log information for the run.
        * It includes all settings, warnings, errors, and steps run.
2. Visualization output files
    * ``summary_plot.pdf``
        * This file contain a combined coefficient plot and heatmap of the most significant associations. In the heatmap, one star indicates the individual q-value is below the parameter `max_significance`, and two stars indicate the individual q-value is below `max_significance` divided by 10.

<img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/summary_plot_first.png" style="width:100%;">

   * `association_plots/[metadatum]/[association]/[metadatum]_[feature]_[association].png`
       * A plot is generated for each significant association up to `max_pngs`.
       * Scatter plots are used for continuous metadata abundance associations.
       * Box plots are used for categorical data abundance associations.
       * Box plots are used for continuous data prevalence associations.
       * Grids are used for categorical data prevalence associations.
       * Data points plotted are after filtering, normalization, and transformation so that the scale in the plot is the scale that was used in fitting.

<table style="border: none;">
  <tr style="border: none;">
    <td style="border: none; padding: 0;"><img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/age_Enterocloster_clostridioformis_linear.png" width="100%"></td>
    <td style="border: none; padding: 0;"><img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/dysbiosis_state_Escherichia_coli_linear.png" width="100%"></td>
  </tr>
  <tr>
    <td style="border: none; padding: 0;"><img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/age_Bifidobacterium_longum_logistic.png" width="100%"></td>
    <td style="border: none; padding: 0;"><img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/dysbiosis_state_Faecalibacterium_prausnitzii_logistic.png" width="100%"></td>
  </tr>
</table>

At the top right of each association plot is the name of the significant association in the results file, the FDR corrected q-value for the individual association, the number of samples in the dataset, and the number of samples with non-zero abundances for the feature. In the plots with categorical metadata variables, the reference category is on the left, and the significant q-values and coefficients in the top right are in the order of the values specified above. Because the displayed coefficients correspond to the full fit model with (possibly) scaled metadata variables, the marginal association plotted might not match the coefficient displayed. However, the plots are intended to provide an interpretable visual while usually agreeing with the full model.

#### Diagnostics

There are a few common issues to check for in the results:

1. When warnings or errors are thrown during the fitting process, they are recorded in the `error` column of `all_results.tsv`. Often, these indicate model fitting failures or poor fits that should not be trusted, but sometimes the warnings can be benign, and the model fit might still be reasonable. Users should check associations of interest if they produce errors.
    * With `warn_prevalence=TRUE`, a note will be produced in the error column
    indicating when prevalence associations are likely induced by abundance 
    associations. These should be checked visually with the diagnosic visuals.
2. Despite the error checking, significant results could still result from poor model fits. These can usually be diagnosed with the visuals in the `association_plots` directory. 
    * Any significant abundance associations with a categorical variable should usually have **at least 10 observations in each category**.
    * Significant prevalence associations with categorical variables should also have **at least 10 samples in which the feature was present and at least 10 samples in which it was absent for each significant category**. 
    * Significant abundance associations with continuous metadata should be checked visually for influential outliers.
3. The q-values are FDR corrected over all abundance or prevalence relationships (separately), so it may be preferable to FDR correct just the p-values from the variables of interest. This can reduce false positives when there are many significant but uninteresting associations (e.g., many read depth associations).
4. There are also a few rules of thumb to keep in mind.
    * Models should ideally have about 10 times as many samples (all samples for logistic fits, non-zero samples for linear fits) as covariate terms (all continuous variables plus all categorical variable levels).
    * Coefficients (effect sizes) larger than about 15 in absolute value are usually suspect unless very small unstandardized predictors are being included. (A coefficient of 15 corresponds to a fold change >30000!). If you encounter such coefficients, check that (1) no error was thrown, (2) the diagnostics look reasonable, (3) a sufficient number of samples were used in fitting, (4) the q-value is significant, (5) the metadata are not highly collinear, and (6) the random effects are plausible.
    
#### Replotting

Once `maaslin3` has been run once, `maaslin_plot_results_from_output`
can be run to
(re-)create the plots. This allows the user to plot the associations
even without having the R object returned by `maaslin_fit` or `maaslin3`
(e.g., if fitting models through the command line). It is recommended to
fit models with simple variables names that are robust to formula
plotting and then convert these into proper names for plotting.
Likewise, `heatmap_vars` and `coef_plot_vars` can be specified at any point, 
but it is usually easier to see how the names
come out first and then choose which metadata variables will go in the
coefficient plot and which will go in the heatmap afterwards with
`maaslin_plot_results_from_output`. An example of the code for this re-plotting 
is available in the `maaslin3_tutorial.Rmd` vignette.

## 4. Advanced Topics

### 4.1 Absolute abundance

Most microbiome methodologies have historically focused on relative abundances (proportions out of 1). However, some experimental protocols can enable estimation of absolute abundances (cell count/concentration). MaAsLin 3 can be used with two types of absolute abundance estimation: spike-ins and total abundance scaling. In a spike-in procedure, a small, known quantity of a microbe that otherwise would not be present in the sample is added, and the sequencing procedure is carried out as usual. Then, the absolute abundance of a microbe already in the community is estimated as:

$$\textrm{Absolute abundance other microbe}=\frac{\textrm{Relative abundance other microbe}}{\textrm{Relative abundance spike-in microbe}}\cdot (\textrm{Absolute abundance spike-in microbe})$$

Alternatively, the total microbial abundance of a sample can be determined (e.g., with qPCR of a marker gene or by cell counting). Then, the absolute abundance of a microbe in the community is estimated as:

$$\textrm{Absolute abundance microbe}=(\textrm{Total absolute abundance})\cdot(\textrm{Relative abundance microbe})$$

#### Spike-in

The following section shows a synthetic spike-in procedure with simulated data from SparseDOSSA2. The abundance table is like any other abundance table input to MaAsLin 3 except that 'Feature101' is the spike-in (which must be present in every sample). The scaling factor data frame has 'Feature101' as its only column name with the absolute abundance of the spike-in for each sample (rownames). If the same quantity of the spike-in was added to all samples, this column could be entirely 1 (or any other arbitrary value). When using a spike-in procedure, the scaling factor data frame should have a single column named the same as one of the features in the abundance table, which will be used as the spike-in. Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input).

```R
# Abundance table
taxa_table_name <- system.file("extdata", "abundance_spike_in_ex.tsv", package = "maaslin3")
spike_in_taxa_table <- read.csv(taxa_table_name, sep = '\t')

# Metadata table
metadata_name <- system.file("extdata", "metadata_spike_in_ex.tsv", package = "maaslin3")
spike_in_metadata <- read.csv(metadata_name, sep = '\t')
for (col in c('Metadata_1', 'Metadata_2', 'Metadata_5')) {
  spike_in_metadata[,col] <- factor(spike_in_metadata[,col])
}

# Spike-in table
unscaled_name <- system.file("extdata", "scaling_factors_spike_in_ex.tsv", package = "maaslin3")
spike_in_unscaled <- read.csv(unscaled_name, sep = '\t')

spike_in_taxa_table[c(1:5, 101),1:5]
spike_in_metadata[1:5,]
spike_in_unscaled[1:5, , drop=F]
```

```
           Sample1 Sample2 Sample3 Sample4 Sample5
Feature1         0       0       0       0       0
Feature2         0       0       0       0       0
Feature3       554       0    1737       0       0
Feature4         0       0       0       0       0
Feature5         0       0       0       0       0
Feature101   15464    4788    5155    2052   11540

        Metadata_1 Metadata_2  Metadata_3 Metadata_4 Metadata_5       ID
Sample1          1          1 -0.41011453  0.6352468          0 Subject1
Sample2          0          1 -1.35105918  0.2362369          0 Subject2
Sample3          1          1 -0.48798215 -0.5458514          0 Subject3
Sample4          0          0 -0.07268457 -0.9903428          1 Subject4
Sample5          1          0  0.27201198  1.1333223          1 Subject5

        Feature101
Sample1        418
Sample2        183
Sample3         38
Sample4       3230
Sample5        243
```

The following code fits the absolute abundance model. Note that the normalization must be set to `TSS` since the procedure involves scaling the relative abundance ratios. Also, `median_comparison_abundance` is now set to `FALSE` since we want to test the absolute coefficients against zero. The data frame of absolute abundances is included as the `unscaled_abundance` parameter, and the spike-in strategy will automatically be detected based on the column name. Output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/spike_in_demo).

```R
fit_out <- maaslin3(
    input_data = spike_in_taxa_table,
    input_metadata = spike_in_metadata,
    output = 'spike_in_demo',
    formula = '~ Metadata_1 + Metadata_2 + Metadata_3 +
        Metadata_4 + Metadata_5',
    normalization = 'TSS',
    transform = 'LOG',
    median_comparison_abundance = FALSE,
    unscaled_abundance = spike_in_unscaled)
```

The absolute abundance coefficients can be inspected:

|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |error               |qval_individual|model|N   |N.not.zero          |pval_joint          |qval_joint|
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|---------------|-----|----|--------------------|--------------------|----------|
|Feature58                               |Metadata_2     |1           |Metadata_21                |-4.9                |0.519             |7.63e-13            |NA                  |2.28e-10       |linear|100 |58                  |7.63e-13            |3.2e-10   |
|Feature88                               |Metadata_5     |1           |Metadata_51                |7.86                |0.819             |2.99e-12            |NA                  |4.48e-10       |linear|100 |49                  |2.99e-12            |6.29e-10  |
|Feature3                                |Metadata_1     |1           |Metadata_11                |-1.48               |0.917             |0.116               |NA                  |0.764          |linear|100 |40                  |1.17e-07            |1.64e-05  |
|Feature10                               |Metadata_1     |1           |Metadata_11                |-4.19               |0.669             |3.96e-07            |NA                  |3.95e-05       |linear|100 |40                  |3.96e-07            |4.16e-05  |
|Feature82                               |Metadata_1     |1           |Metadata_11                |3.9                 |3.25              |0.241               |NA                  |0.855          |linear|100 |33                  |8.5e-07             |7.14e-05  |
|Feature45                               |Metadata_4     |Metadata_4  |Metadata_4                 |-0.267              |0.442             |0.549               |NA                  |0.944          |linear|100 |47                  |1.2e-06             |7.22e-05  |
|Feature88                               |Metadata_4     |Metadata_4  |Metadata_4                 |-0.313              |0.728             |0.669               |NA                  |0.973          |linear|100 |49                  |1.07e-06            |7.22e-05  |

#### Total abundance scaling

The following section shows a synthetic total abundance scaling procedure with simulated data from SparseDOSSA2. The abundance table is like any other abundance table input to MaAsLin 3 without any extra features. The scaling factor data frame has 'total' as its only column name with the total absolute abundance for each sample (rownames). Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input).

```R
# Abundance table
taxa_table_name <- system.file("extdata", "abundance_total_ex.tsv", package = "maaslin3")
total_scaling_taxa_table <- read.csv(taxa_table_name, sep = '\t')

# Metadata table
metadata_name <- system.file("extdata", "metadata_total_ex.tsv", package = "maaslin3")
total_scaling_metadata <- read.csv(metadata_name, sep = '\t')
for (col in c('Metadata_1', 'Metadata_3', 'Metadata_5')) {
  spike_in_metadata[,col] <- factor(spike_in_metadata[,col])
}

# Total abundance table
unscaled_name <- system.file("extdata", "scaling_factors_total_ex.tsv", package = "maaslin3")
total_scaling_unscaled <- read.csv(unscaled_name, sep = '\t')

total_scaling_taxa_table[1:5, 1:5]
total_scaling_metadata[1:5,]
total_scaling_unscaled[1:5, , drop=F]
```

```
         Sample1 Sample2 Sample3 Sample4 Sample5
Feature1   11837       0       0       8      68
Feature2       0       0       0       0       1
Feature3       0       0       0       0       0
Feature4       0       0       1       0       0
Feature5       0       0       0       0       0

        Metadata_1 Metadata_2 Metadata_3 Metadata_4 Metadata_5       ID
Sample1          0  1.2410844          0  0.4341439          1 Subject1
Sample2          1  0.0176896          1  1.4894610          1 Subject2
Sample3          1 -1.7370341          1 -0.7973592          1 Subject3
Sample4          1  0.1500793          0  3.2816068          0 Subject4
Sample5          0 -0.2819085          0 -0.6731906          0 Subject5

            total
Sample1  1352.276
Sample2  1720.637
Sample3 64194.918
Sample4 50256.129
Sample5  1132.367
```

The following code fits the absolute abundance model. As before, `TSS` must be set to `TRUE`, `median_comparison_abundance` is set to `FALSE`, and the data frame of absolute abundances is included as the `unscaled_abundance` parameter. The total abundance scaling procedure will be detected based on the column name. Output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/total_scaling_demo).

```R
fit_out <- maaslin3(
    input_data = total_scaling_taxa_table,
    input_metadata = total_scaling_metadata,
    output = 'total_scaling_demo',
    formula = '~ Metadata_1 + Metadata_2 + Metadata_3 +
        Metadata_4 + Metadata_5',
    normalization = 'TSS',
    transform = 'LOG',
    median_comparison_abundance = FALSE,
    unscaled_abundance = total_scaling_unscaled)
```

The absolute abundance coefficients can be inspected:

|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |error               |qval_individual|model|N   |N.not.zero          |pval_joint          |qval_joint|
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|---------------|-----|----|--------------------|--------------------|----------|
|Feature94                               |Metadata_1     |Metadata_1  |Metadata_1                 |2.83                |0.374             |3.32e-11            |NA                  |9.57e-09       |linear|100 |94                  |3.32e-11            |1.38e-08  |
|Feature80                               |Metadata_3     |Metadata_3  |Metadata_3                 |2.86                |0.316             |3.32e-10            |NA                  |4.78e-08       |linear|100 |37                  |3.32e-10            |6.89e-08  |
|Feature80                               |Metadata_5     |Metadata_5  |Metadata_5                 |2.22                |0.296             |1.92e-08            |NA                  |1.85e-06       |linear|100 |37                  |1.92e-08            |2.66e-06  |
|Feature33                               |Metadata_3     |Metadata_3  |Metadata_3                 |-0.207              |0.488             |0.674               |NA                  |0.981          |linear|100 |53                  |1.85e-07            |1.14e-05  |
|Feature59                               |Metadata_1     |Metadata_1  |Metadata_1                 |1.46                |1.02              |0.163               |NA                  |0.921          |linear|100 |37                  |1.12e-07            |1.14e-05  |
|Feature66                               |Metadata_2     |Metadata_2  |Metadata_2                 |3.83                |0.56              |1.92e-07            |NA                  |1.11e-05       |linear|100 |34                  |1.92e-07            |1.14e-05  |
|Feature80                               |Metadata_1     |Metadata_1  |Metadata_1                 |-2.09               |0.311             |1.69e-07            |NA                  |1.11e-05       |linear|100 |37                  |1.69e-07            |1.14e-05  |


### 4.2 Random effects

Certain studies have a natural "grouping" of sample observations, such as by subject in longitudinal designs or by family in family designs. It is  important for statistic analysis to address the non-independence between samples belonging to the same group. MaAsLin 3 provides a simple interface for this with random effects, where the user can specify the grouping variable to run a [mixed effect model](https://cran.r-project.org/web/packages/lme4/index.html). This grouping variable can be provided with the `random_effects` parameter or specified in the model with `(1|grouping_variable)`. This will add in a "random intercept," a per-group adjustment to the model intercept. More complicated random effects can be specified in the formula in accordance with `lme4` formula parsing. For example, HMP2 has a longitudinal design where the same subject (column `participant_id`) can have multiple samples. We thus use `participant_id` as a random effect grouping variable in the model. Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input), and output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/random_effects_output).

```R
# Subset to only CD cases for time; taxa are subset automatically
fit_out <- maaslin3(
    input_data = taxa_table,
    input_metadata = metadata[metadata$diagnosis == 'CD',],
    output = 'random_effects_output',
    formula = '~ dysbiosis_state + antibiotics +
        age + reads + (1|participant_id)',
    plot_summary_plot = FALSE,
    plot_associations = FALSE)
```

Note that no `participant_id` terms are included in the outputs; the random intercepts are just used to control for grouping. If you are interested in testing the effect of time in a longitudinal study, the time point variable should be included as a fixed effect in your MaAsLin 3 formula.

Mixed effects models take longer to fit because of their complexity, and the fitting may fail more often because of the extra terms. However, it is important to account for this non-independence, and MaAsLin 3 is still able to fit complex models with thousands of samples and thousands of features in a few hours (and increasing the CPUs used with `cores` can help). However, random effects are not the solution to every correlated data problem. In particular, **random intercept models may produce poor model fits when there are fewer than 5 observations per group.** In these scenarios, per-group fixed effects or, for advanced users, conditional logistic regression (see `strata_effects` in the manual) should be used. For example, in a before-and-after treatment study with one sample before and one sample after, the participant IDs and a pre/post indicator should be included as fixed effects, but only the pre/post indicator should be retained for analysis afterwards.

### 4.3 Interactions

One of the benefits of MaAsLin 3's formula mode is the ability to include interaction terms. Mathematically, an interaction term corresponds to the product of two columns in the design matrix. When a continuous variable is interacted with a categorical term, the interaction term corresponds to the change in the continuous variable's slope between the categories. For two categorical variables interacted, see below; it is better explained through an example. In the formula, interactions can be specified with the `:` symbol to include only the interaction term(s) or the `*` symbol to include both the interaction term and the non-interacted terms (i.e., `a*b` adds the terms `a`, `b`, and `a:b`). Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input), and output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/interaction_output).

```R
metadata <- metadata %>%
    mutate(dysbiosis_general = ifelse(dysbiosis_state != 'none',
                                    'dysbiosis', 'none')) %>%
    mutate(dysbiosis_general = factor(dysbiosis_general, levels =
                                        c('none', 'dysbiosis')))

fit_out <- maaslin3(
    input_data = taxa_table,
    input_metadata = metadata,
    output = 'interaction_output',
    formula = '~ diagnosis + diagnosis:dysbiosis_general +
        antibiotics + age + reads')
```

|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |error               |qval_individual|model|N   |N.not.zero          |pval_joint          |qval_joint|
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|---------------|-----|----|--------------------|--------------------|----------|
|Faecalibacterium_prausnitzii            |diagnosis      |CD:dysbiosis_generaldysbiosis|diagnosisCD:dysbiosis_generaldysbiosis|-2.18               |0.309             |1.08e-06            |NA                  |5.73e-05       |linear|1530|1370                |7.2e-35             |3.8e-32   |
|Faecalibacterium_prausnitzii            |diagnosis      |CD:dysbiosis_generaldysbiosis|diagnosisCD:dysbiosis_generaldysbiosis|-3.48               |0.282             |3.6e-35             |NA                  |1.9e-32        |logistic|1530|1370                |7.2e-35             |3.8e-32   |
|Clostridium_sp_AM49_4BH                 |diagnosis      |CD          |diagnosisCD                |-0.68               |0.344             |0.109               |NA                  |0.25           |linear|1530|344                 |2.31e-28            |6.1e-26   |
|Clostridium_sp_AM49_4BH                 |diagnosis      |CD          |diagnosisCD                |-1.81               |0.163             |1.15e-28            |NA                  |2.44e-26       |logistic|1530|344                 |2.31e-28            |6.1e-26   |
|Firmicutes_bacterium_AF16_15            |diagnosis      |UC          |diagnosisUC                |-0.47               |0.246             |0.0925              |NA                  |0.223          |linear|1530|827                 |1.4e-23             |2.12e-21  |
|Firmicutes_bacterium_AF16_15            |diagnosis      |UC          |diagnosisUC                |-1.67               |0.166             |7.01e-24            |NA                  |9.26e-22       |logistic|1530|827                 |1.4e-23             |2.12e-21  |
|Eubacterium_rectale                     |diagnosis      |CD:dysbiosis_generaldysbiosis|diagnosisCD:dysbiosis_generaldysbiosis|-0.602              |0.386             |0.397               |NA                  |0.588          |linear|1530|1210                |5.15e-23            |6.79e-21  |
|Eubacterium_rectale                     |diagnosis      |CD:dysbiosis_generaldysbiosis|diagnosisCD:dysbiosis_generaldysbiosis|-2.36               |0.237             |2.57e-23            |NA                  |3.02e-21       |logistic|1530|1210                |5.15e-23            |6.79e-21  |

In the model above, we have converted `dysbiosis_CD` and `dysbiosis_UC` into `dysbiosis` in the variable `dysbiosis_general` and then specified an interaction between `diagnosis` and `dysbiosis_general` with `diagnosis:dysbiosis_general`. Since `diagnosis` has 3 levels itself (`nonIBD`, `UC`, `CD`), this will produce five terms (`name` column) for each feature: 

* `diagnosisCD` is the difference between non-dysbiotic CD and non-IBD
* `diagnosisUC` is the difference between non-dysbiotic UC and non-IBD
* `diagnosisCD:dysbiosis_generaldysbiosis` (the interaction of `diagnosisCD` and `dysbiosis_generaldysbiosis`) is the difference between non-dysbiotic CD and dysbiotic CD
* `diagnosisnonIBD:dysbiosis_generaldysbiosis` (the interaction of `diagnosisnonIBD` and `dysbiosis_generaldysbiosis`) is the difference between dysbiotic and non-dysbiotic non-IBD. Note that these coefficients are all NA since no subjects labeled non-IBD were marked as being dysbiotic.
* `diagnosisUC:dysbiosis_generaldysbiosis` (the interaction of `diagnosisUC` and `dysbiosis_generaldysbiosis`) is the difference between non-dysbiotic UC and dysbiotic UC

Since we have effectively fit the original model in a different way, this output table is equivalent to the original output table but with new names in the columns `metadata`, `value`, and `name` based on the interaction terms.

### 4.4 Level contrasts

Another feature of MaAsLin 3 is the ability to test for level-versus-level differences in ordered predictors with contrast tests. Ordered predictors are categorical variables with a natural ordering such as cancer stage, consumption frequency of a dietary factor, or dosage group. Here, we assess how microbial abundances and prevalences are associated with eating red meat by including `ordered(red_meat)` in the formula. This will perform a contrast test for whether there is a difference between each pair of subsequent levels (e.g., "Yesterday, 3 or more times" versus "Yesterday, 1 to 2 times") rather than whether there are differences between the levels and the baseline (e.g., "Yesterday, 3 or more times" versus "Not in the last 7 days"). The coefficient, standard error, and p-value all correspond to the difference between the level in `value` and the previous level. Ordered predictors should only be included as fixed effects (i.e., no ordered predictors as random effects etc.). Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input), and output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/ordered_outputs).

```R
# Put the red meat consumption responses in order
metadata <- metadata %>%
    mutate(red_meat = ifelse(
        red_meat == 'No, I did not consume these products in the last 7 days',
                            'Not in the last 7 days',
                            red_meat) %>%
            factor(levels = c('Not in the last 7 days',
                                'Within the past 4 to 7 days',
                                'Within the past 2 to 3 days',
                                'Yesterday, 1 to 2 times',
                                'Yesterday, 3 or more times'))
    )

# Create the model with only non-IBD subjects
fit_out <- maaslin3(
    input_data = taxa_table,
    input_metadata = metadata[metadata$diagnosis == 'nonIBD',],
    output = 'ordered_outputs',
    formula = '~ ordered(red_meat) + antibiotics + age + reads',
    plot_summary_plot = TRUE,
    plot_associations = TRUE,
    heatmap_vars = c('red_meat Within the past 4 to 7 days',
                    'red_meat Within the past 2 to 3 days',
                    'red_meat Yesterday, 1 to 2 times',
                    'red_meat Yesterday, 3 or more times'),
    max_pngs = 30)
```

<p align="center">
    <img src="https://github.com/biobakery/omnibus-and-maaslin2-rscripts-and-hmp2-data/blob/master/assets/summary_plot_second.png" width = 600>
</p>

If we look at the resulting heatmap, we can identify the *Alistipes shahii* prevalence association as potentially interesting since it increases in prevalence with more meat consumption in all but one level-versus-level comparison.

|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |error               |qval_individual|model|N   |N.not.zero          |pval_joint          |qval_joint|
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|---------------|-----|----|--------------------|--------------------|----------|
|Alistipes_shahii                        |red_meat       |Within the past 4 to 7 days|red_meatWithin the past 4 to 7 days|1.47                |0.353             |3.16e-05            |NA                  |0.000672       |logistic|405 |266                 |6.31e-05            |0.00155   |
|Alistipes_shahii                        |red_meat       |Within the past 2 to 3 days|red_meatWithin the past 2 to 3 days|-0.67               |0.316             |0.0341              |NA                  |0.157          |logistic|405 |266                 |0.067               |0.239     |
|Alistipes_shahii                        |red_meat       |Yesterday, 1 to 2 times|red_meatYesterday, 1 to 2 times|1.07                |0.291             |0.000241            |NA                  |0.00394        |logistic|405 |266                 |0.000483            |0.00845   |
|Alistipes_shahii                        |red_meat       |Yesterday, 3 or more times|red_meatYesterday, 3 or more times|3.29                |3.83              |0.391               |NA                  |0.626          |logistic|405 |266                 |0.0112              |0.0707    |

### 4.5 Group-wise differences

The last feature of MaAsLin 3 highlighted here is the ability to test for group-wise differences in categorical predictors using an ANOVA or ANOVA-like procedure. Group-wise predictors are categorical variables with or without an ordering such as race, country, or consumption frequency of a dietary factor. When performing a group-wise difference test, we are not comparing any two particular levels; rather, we are investigating whether abundances and prevalences are the same for all levels. Therefore, no coefficient is returned, only a p-value. Here, we test whether there are differences in microbial abundances and prevalences across people with different levels of red meat consumption by including `group(red_meat)`. Group-wise predictors should only be included as fixed effects (i.e., no group-wise predictors as random effects etc.). Example input files can be found in the ``inst/extdata`` folder of the MaAsLin 3 source or [the MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/input), and output files can be found in the [MaAsLin 3 tutorial files repository](https://github.com/biobakery/maaslin3_tutorial_files/tree/main/maaslin3_tutorial/output/group_outputs).

```R
fit_out <- maaslin3(
    input_data = taxa_table,
    input_metadata = metadata[metadata$diagnosis == 'nonIBD',],
    output = 'group_outputs',
    formula = '~ group(red_meat) + antibiotics + age + reads',
    plot_summary_plot = TRUE,
    plot_associations = TRUE,
    heatmap_vars = c('red_meat Within the past 4 to 7 days',
                    'red_meat Within the past 2 to 3 days',
                    'red_meat Yesterday, 1 to 2 times',
                    'red_meat Yesterday, 3 or more times'),
    max_pngs = 200)
```

If we look at the same *Alistipes shahii* association from before, we see that no coefficient or standard error is returned for a group predictor, but the q-value is very low. This corroborates the observation earlier that there are differences in *Alistipes shahii* prevalence with red meat consumption.

|feature                                 |metadata       |value       |name                       |coef                |stderr            |pval_individual     |error               |qval_individual|model|N   |N.not.zero          |pval_joint          |qval_joint|
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|---------------|-----|----|--------------------|--------------------|----------|
|Alistipes_shahii                        |red_meat       |NA          |red_meat                   |NA                  |NA                |5.86e-09            |NA                  |3.28e-07       |logistic|405 |266                 |1.17e-08            |8.2e-07   |

### 4.6 Contrast tests

We can also perform contrast testing in MaAsLin 3 to check whether a linear
combination of the coefficients is significantly different from some constant 
on the right hand size (RHS). For example, we can test whether two coefficients are significantly different by testing the contrast $\beta_1-\beta_2=0$. The contrast matrix should have column names matching the coefficient names and rows with the contrasts
of interest. For each row $C^T$, the hypothesis $H_0:C^T\vec{\beta}=RHS$ 
will be tested. Note that
`save_models` must be `TRUE` in the original fit to perform contrast tests.

Below, we test whether the UC and CD diagnosis coefficients are the same
and whether the UC and CD dysbiosis coefficients are the same.

```R
# Fit with save_models = TRUE
fit_out <- maaslin3(input_data = taxa_table,
                    input_metadata = metadata,
                    output = 'contrast_test_output',
                    formula = '~ diagnosis + dysbiosis_state +
                        antibiotics + age + reads',
                    plot_summary_plot = FALSE,
                    plot_associations = FALSE,
                    cores = 1,
                    save_models = TRUE)
```

```R
contrast_mat <- matrix(c(1, -1, 0, 0, 0, 0, 1, -1), 
    ncol = 4, nrow = 2, byrow = TRUE)
    
colnames(contrast_mat) <- c("diagnosisUC",
                            "diagnosisCD",
                            "dysbiosis_statedysbiosis_UC",
                            "dysbiosis_statedysbiosis_CD")
                            
rownames(contrast_mat) <- c("diagnosis_test", "dysbiosis_test")

contrast_mat
```

```
               diagnosisUC diagnosisCD dysbiosis_statedysbiosis_UC dysbiosis_statedysbiosis_CD
diagnosis_test           1          -1                           0                           0
dysbiosis_test           0           0                           1                          -1
```

```R
contrast_out <- maaslin_contrast_test(fits = fit_out$fit_data_abundance$fits,
                        contrast_mat = contrast_mat,
                        rhs = c(0, 0))

contrast_out %>%
    knitr::kable() %>%
    kableExtra::kable_styling("striped", position = 'center') %>%
    kableExtra::scroll_box(width = "800px", height = "400px")
```


|feature                                 |test           |coef        |rhs                        |stderr              |pval_individual   |error               |model               |
|----------------------------------------|---------------|------------|---------------------------|--------------------|------------------|--------------------|--------------------|
|Phocaeicola_vulgatus                    |diagnosis_test |0.1089748   |0                          |0.2443056           |1.0000000         |NA                  |abundance           |
|Phocaeicola_vulgatus                    |dysbiosis_test |0.3658063   |0                          |0.9026559           |0.9731016         |NA                  |abundance           |
|Faecalibacterium_prausnitzii            |diagnosis_test |0.3506263   |0                          |0.1259597           |0.1542700         |NA                  |abundance           |
|Faecalibacterium_prausnitzii            |dysbiosis_test |2.2499071   |0                          |0.4748916           |0.0010282         |NA                  |abundance           |
|Bacteroides_uniformis                   |diagnosis_test |-0.1714861  |0                          |0.1709981           |0.1686046         |NA                  |abundance           |
|Bacteroides_uniformis                   |dysbiosis_test |2.4290291   |0                          |0.6875146           |0.0068074         |NA                  |abundance           |
|Prevotella_copri_clade_A                |diagnosis_test |1.9979479   |0                          |0.7520264           |0.0134635         |NA                  |abundance           |
|Prevotella_copri_clade_A                |dysbiosis_test |0.8652342   |0                          |2.6151949           |0.8579976         |NA                  |abundance           |
|Bacteroides_stercoris                   |diagnosis_test |0.1819607   |0                          |0.2750066           |0.8017091         |NA                  |abundance           |
|Bacteroides_stercoris                   |dysbiosis_test |2.9598746   |0                          |1.4948726           |0.0921532         |NA                  |abundance           |
|Phocaeicola_dorei                       |diagnosis_test |0.6128319   |0                          |0.4890767           |0.3107342         |NA                  |abundance           |
|Phocaeicola_dorei                       |dysbiosis_test |0.3971967   |0                          |1.6972670           |1.0000000         |NA                  |abundance           |


<br class="Apple-interchange-newline">

## 5. Command line

MaAsLin 3 can also be run with a command line interface. For example, the first HMP2 analysis can be performed with:

```R
./R/maaslin3.R inst/extdata/HMP2_taxonomy.tsv inst/extdata/HMP2_metadata.tsv command_line_output --formula='~ diagnosis + dysbiosis_state + antibiotics + age + reads' --reference='diagnosis,nonIBD;dysbiosis_state,none;antibiotics,No'
```

* Make sure to provide the full path to the MaAsLin3 executable (i.e. `./R/maaslin3.R`).
* In the demo command:
    * ``inst/extdata/HMP2_taxonomy.tsv`` is the path to your data (or features) file
    * ``inst/extdata/HMP2_metadata.tsv`` is the path to your metadata file
    * ``command_line_output`` is the path to the folder to write the output
