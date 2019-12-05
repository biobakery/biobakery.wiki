**MaAsLin2 Tutorial**
=====================

Please note, as of April 1, 2019, MaAsLin, i.e. MaAsLin version 1, will
no longer be officially supported with development and support efforts
focused on its successor, MaAsLin2.

MaAsLin2 is comprehensive R package for efficiently determining
multivariable association between population or environmental metadata
and microbial meta'omic features. MaAsLin2 relies on generalized linear
models to accommodate most modern study designs, including
cross-sectional and longitudinal sampling, and offers a variety of data
exploration, normalization, and transformation methods. More detailed
information may be found in the [MaAsLin2 User
Manual](https://bitbucket.org/biobakery/maaslin2/).

If you find MaAsLin2 helpful to your research efforts, please cite our
manuscript: Mallick H, Tickle TL, McIver LJ, Rahnavard G, Nguyen LH,
Weingart G, Ma S, Ren B, Schwager E, Subramanian A, Paulson JN, Franzosa
EA, Corrada Bravo H, Huttenhower C. “Multivariable Association in
Population-scale Meta'omic Surveys”. In Submission.

While we hope you find this tutorial to be both helpful and adaptable to
your own needs, please feel free to reach out with any questions.

Please join our [Google
group](https://groups.google.com/forum/#!forum/maaslin-users) or write
to
[<maaslin-users@googlegroups.com>](mailto:maaslin-users@googlegroups.com)
with any questions or troubleshooting requests.

------------------------------------------------------------------------

Table of contents

- [**Overview**](#overview)
- [**1. Install**](#1-install)
  * [**1.1 From R**](#11-from-r)
  * [**1.2 From the command line**](#12-from-the-command-line)
- [**2. Running MaAsLin2**](#2-running-maaslin2)
  * [**2.1 Input files**](#21-input-files)
  * [**2.2 Input data frames**](#22-input-data-frames)
  * [**2.3 Running MaAsLin2**](#23-running-maaslin2)
    + [**2.3.1 Prevalence and abundance filtering in MaAsLin2**](#231-prevalence-and-abundance-filtering-in-maaslin2)
  * [**2.4 MaAsLin2 output**](#24-maaslin2-output)
    + [**2.4.1 Significant results**](#241-significant-results)
    + [**2.4.2 Heatmap overview**](#242-heatmap-overview)
    + [**2.4.3 Diagnostic plots**](#243-diagnostic-plots)
    + [**2.4.4 Log files**](#244-log-files)
- [**3. Next steps**](#3-next-steps)

------------------------------------------------------------------------

## **Overview**
------------

The following figure shows the workflow for MaAsLin2.

![maaslin2\_flow\_figure.png](https://github.com/biobakery/biobakery/blob/master/images/2617889585-maaslin2_flow_figure.png)

------------------------------------------------------------------------

## **1. Install**
--------------

MaAsLin2 can be run from the command line or as an R function. If only
running from the command line, you do not need to install the MaAsLin2
package but you will need to install the MaAsLin2 dependencies.

> NOTE: **MaAsLin2 is not yet integrated into the bioBakery virtual
> machine**, which instead contains MaAsLin1. To use MaAsLin2, please
> install it locally using your own computer and R. We apologize for the
> inconvenience and are working to update the VM as soon as possible.

### **1.1 From R**

1.  Install devtools and Bioconductor dependencies:

        $ R
        > install.packages('devtools'); library('devtools');
        > install.packages('BiocManager'); library('BiocManager');
        > BiocManager::install('edgeR')
        > BiocManager::install('metagenomeSeq')
        > BiocManager::install('lpsymphony')

2.  Install MaAsLin2 (which will also automatically retrieve all
    dependencies from CRAN). To check the latest tagged release version,
    please [visit the bioBakery page for
    MaAsLin2](https://bitbucket.org/biobakery/maaslin2/) . Using
    `ref="tip"` will download the latest development build:

        > devtools::install_bitbucket("biobakery/maaslin2@default", ref="0.99.12")

### **1.2 From the command line**

Note that this is not recommended unless you're really sure that it's
what you want to be doing!

1.  Download the [MaAsLin2
    source](https://bitbucket.org/biobakery/maaslin2/get/tip.zip)
2.  Decompress the download:

        $ unzip biobakery-maaslin2.zip

3.  Install the Bioconductor dependencies
    [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html)
    and
    [metagenomeSeq](https://bioconductor.org/packages/release/bioc/html/metagenomeSeq.html)
    .
4.  Install the CRAN dependencies:

        $ R -q -e "install.packages(c('lmerTest','pscl','pbapply','car','dplyr','vegan','chemometrics','ggplot2','pheatmap','cplm','hash','logging','data.table','MASS','MuMIn'), repos='http://cran.r-project.org')"

5.  Install the MaAsLin2 package:

        $ R CMD INSTALL maaslin2

------------------------------------------------------------------------

## **2. Running MaAsLin2**
-----------------------

**TUTORIAL IN DEVELOPMENT!!** This is not the recommended way to run
MaAsLin2, but it will get you going with the basics.

MaAsLin2 is an R package, and until we finish making the command line
version of the tutorial available, you can start it by launching R and
loading the library:

    $ R

    R version 3.6.0 (2019-04-26) -- "Planting of a Tree"
    Copyright (C) 2019 The R Foundation for Statistical Computing
    Platform: x86_64-apple-darwin15.6.0 (64-bit)

    R is free software and comes with ABSOLUTELY NO WARRANTY.
    You are welcome to redistribute it under certain conditions.
    Type 'license()' or 'licence()' for distribution details.

    Natural language support but running in an English locale

    R is a collaborative project with many contributors.
    Type 'contributors()' for more information and
    'citation()' on how to cite R or R packages in publications.

    Type 'demo()' for some demos, 'help()' for on-line help, or
    'help.start()' for an HTML browser interface to help.
    Type 'q()' to quit R.

    > library("Maaslin2")

### **2.1 Input files**

MaAsLin2 accepts R data frames as input that include *metadata*
annotating microbial community samples and *data* containing the
taxonomic or functional profiles from those samples. You can create
these in R however you'd like, but it's perhaps easiest to load them
from simple tab-delimited text.

For this tutorial, we'll use a taxonomic profile that's been lightly
edited from a simplified subset of the [HMP2 Inflammatory Bowel Disease
Multi'omics Database (IBDMDB)](http://ibdmdb.org/results) metagenomes:

-   [ibdmdb\_taxa\_week0\_cleaned\_edits.tsv](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/maaslin2/input/ibdmdb_taxa_week0_cleaned_edits.tsv)

If you open up this file in a spreadsheet editor like Excel, you should
see:

![ibdmdb\_taxa\_week0\_cleaned\_edits.png](https://github.com/biobakery/biobakery/blob/master/images/1582102335-ibdmdb_taxa_week0_cleaned_edits.png)

In order to load this into an R data frame, place the file in a folder
called `input` in your working directory (or use the MaAsLin2 demo
folder), and run:

    > frmeData = read.csv( file = "./input/ibdmdb_taxa_week0_cleaned_edits.tsv",
        sep = "\t", header = T, row.names = 1 )

### **2.2 Input data frames**

`frmeData` now contains the samples-by-features dataset that we just
looked at in Excel. The first five rows contain metadata:

    > summary( frmeData[1:5] )
            site_name      sex                            race     consent_age
    Cedars-Sinai  :23   Female:52   Black or African American: 5   Min.   : 6.00
    Cincinnati    :27   Male  :44   More than one race       : 5   1st Qu.:15.00
    Emory         : 4               Other                    : 2   Median :20.00
    MGH           :28               White                    :84   Mean   :25.97
    MGH Pediatrics:14                                              3rd Qu.:36.25
                                                                    Max.   :76.00
    diagnosis
    CD    :47
    nonIBD:24
    UC    :25

And the remaining rows contain microbial taxonomic relative abundances:

    > summary( frmeData[6:ncol( frmeData )] )
    Acidaminococcus_fermentans Acidaminococcus_intestini
    Min.   :0.000e+00          Min.   :0.000000
    1st Qu.:0.000e+00          1st Qu.:0.000000
    Median :0.000e+00          Median :0.000000
    Mean   :4.201e-06          Mean   :0.000154
    3rd Qu.:0.000e+00          3rd Qu.:0.000000
    Max.   :3.795e-04          Max.   :0.007820

    Acidaminococcus_sp_HPA0509 Acidaminococcus_unclassified
    Min.   :0.0000000          Min.   :0.000000
    1st Qu.:0.0000000          1st Qu.:0.000000
    Median :0.0000000          Median :0.000000
    Mean   :0.0005606          Mean   :0.003354
    3rd Qu.:0.0000000          3rd Qu.:0.000000
    Max.   :0.0271872          Max.   :0.087144
    ...

MaAsLin accepts these two elements of microbial community profiles
separately, so let's save them in two distinct data frames:

    > frmeMetadata = data.frame(frmeData[1:5])
    > frmeTaxa = data.frame(t( frmeData[6:ncol( frmeData )] ))

Note that we've *transposed* the taxonomic portion of the profile, since
MaAsLin2 accepts metadata "samples first" (in typical R fashion), and
profiles in "features first" order. This is due to the MaAsLin2 model
capturing feature abundance as a *dependent* variable of other metadata:

    > colnames( frmeMetadata )
    [1] "site_name"   "sex"         "race"        "consent_age" "diagnosis"
    > rownames( frmeTaxa )
    [1] "Acidaminococcus_fermentans"
    [2] "Acidaminococcus_intestini"
    [3] "Acidaminococcus_sp_HPA0509"
    [4] "Acidaminococcus_unclassified"
    [5] "Actinobacillus_unclassified"
    ...
    > rownames( frmeMetadata )
    [1] "HSM6XRQE_P"  "HSM5MD87_P"  "ESM5GEYY_P"  "MSM6J2N6_P"  "MSM6J2RG_P"
    [6] "ESM5MEDZ_P"  "ESM7F5AE_P"  "HSM5MD8H_P"  "ESM5MEB9_P"  "MSM79HF1_P"
    ...
    > colnames( frmeTaxa )
    [1] "HSM6XRQE_P"  "HSM5MD87_P"  "ESM5GEYY_P"  "MSM6J2N6_P"  "MSM6J2RG_P"
    [6] "ESM5MEDZ_P"  "ESM7F5AE_P"  "HSM5MD8H_P"  "ESM5MEB9_P"  "MSM79HF1_P"
    ...

### **2.3 Running MaAsLin2**

The main function that builds MaAsLin2's set of linear models and
significant associations is `Maaslin2`. It accepts three main arguments:

-   A "samples first" data frame of metadata (continuous or
    categorical).
-   A "features first" data frame of data (taxonomic, functional, or
    other feature profiles).
-   A directory name string into which output will be placed (in
    addition to R return values).

We can thus carry out a basic MaAsLin2 run on the data above by
executing (in R):

    > Maaslin2( frmeTaxa, frmeMetadata, "basic" )
    [1] "Creating output folder"
    2019-07-31 09:30:51 INFO::Writing function arguments to log file
    2019-07-31 09:30:51 INFO::Verifying options selected are valid
    2019-07-31 09:30:51 INFO::Determining format of input files
    2019-07-31 09:30:51 INFO::Input format is data samples as columns and metadata samples as rows
    2019-07-31 09:30:51 INFO::Formula for fixed effects: expr ~  site_name + sex + race + consent_age + diagnosis
    2019-07-31 09:30:51 INFO::Running selected normalization method: TSS
    2019-07-31 09:30:51 INFO::Filter data based on min abundance and min prevalence
    2019-07-31 09:30:51 INFO::Total samples in data: 96
    2019-07-31 09:30:51 INFO::Min samples required with min abundance for a feature not to be filtered: 9.600000
    2019-07-31 09:30:51 INFO::Total filtered features: 0
    2019-07-31 09:30:51 INFO::Filtered feature names:
    2019-07-31 09:30:51 INFO::Applying z-score to standardize continuous metadata
    2019-07-31 09:30:51 INFO::Running selected transform method: LOG
    2019-07-31 09:30:51 INFO::Running selected analysis method: LM

#### **2.3.1 Prevalence and abundance filtering in MaAsLin2**

Note that this takes a second or two to run, and tests a *lot* of
taxonomic features. Typically, it only makes sense to test for
feature-metadata associations if a feature is nonzero "enough" of the
time. "Enough" can vary between studies, but a 10-50% minimum prevalence
threshold is not unutual (and up to 70-90% can be reasonable). Since
we're already using a small, selected subset of demo data, we'll use
`min_prevalence = 0.1` to test only features with at least 10% nonzero
values.

Similarly, it's often desirable to test only features that reach a
minimum abundance threshold in at least this many samples. By default,
MaAsLin2 will consider any nonzero value to be reliable, and if you've
already done sufficient QC in your dataset, this is appropriate.
However, if you'd like to filter more or be conservative, you can set a
minimum abundance threshold like `min_abundance = 0.0001` to test only
features reaching at least this (relative) abundance.

Putting these arguments together, we can run MaAsLin2 (and it'll go even
faster!) using both:

    > Maaslin2( frmeTaxa, frmeMetadata, "output",
        min_abundance = 0.0001, min_prevalence = 0.1 )

### **2.4 MaAsLin2 output**

MaAsLin2's most informative output will be saved in the output directory
you specified, `output` in the example above. If you take a look in that
folder, there are four main types of results:

-   Tab-delimited text tables of model coefficients and p-values (with
    FDR).
-   An overview `heatmap.pdf` summarizing all significant
    feature-metadata associations.
-   Individual PDF files containing diagnostic plots of the raw data
    underlying each feature-metadatum association.
-   A detailed `maaslin2.log` file tracing each analysis step and its
    results.

We'll walk through each of these four in detail.

#### **2.4.1 Significant results**

MaAsLin2 saves the coefficient values (effect sizes), p-values, and
FDR-corrected q-values, along with a small amount of diagnostic
information, in the
[significant\_results.tsv](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/maaslin2/output/significant_results.tsv)
file:

![significant\_results.png](https://github.com/biobakery/biobakery/blob/master/images/3334543700-significant_results.png)

The columns here are:

-   `metadata`: the coefficient name being associated with a microbial
    community feature.
-   `feature`: the microbial community feature itself (taxon, gene,
    pathway, etc.)
-   `value`: for categorical features, the specific feature level for
    which the coefficient and significance of association is being
    reported.
-   `coef`: the model coefficient value (effect size).
-   `stderr`: the model coefficient standard error.
-   `N`: the number of samples used in the model for this association
    (since e.g. missing values can be excluded).
-   `N.not.0`: the number of these samples in which the feature is
    nonzero.
-   `pval`: the nominal significance of this association.
-   `qval`: the FDR-corrected significance of this association.

This table reports only associations reaching the significance level
specified in the `max_significance` parameter (default q&lt;0.25). *All*
model results are reported in this format in the
[all\_results.tsv](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/maaslin2/output/all_results.tsv)
file.

#### **2.4.2 Heatmap overview**

MaAsLin2 summarizes all significant associations in an overview
[heatmap.pdf](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/maaslin2/output/heatmap.pdf)
that visualizes the effect sizes of coefficients by color and indicates
those that reach the specified significance (FDR) threshold:

![heatmap.png](https://github.com/biobakery/biobakery/blob/master/images/29058215-heatmap.png)

This heatmap is a good way to summarize an entire analysis for
publication, but it's critical to inspect the data underlying each
significant association to ensure that it's believable.

#### **2.4.3 Diagnostic plots**

To do this, MaAsLin2 provides diagnostic plots that show the raw data
underlying each significant feature-metadatum association. One PDF
booklet is produced per metadatum (e.g. [consent\_age.pdf](***) or
[site\_name.pdf](***)), with one page per feature associated with that
metadatum. Continuously valued metadata (such as the age at which an
IBDMDB participant was consented for enrollment) are shown in scatter
plots:

![consent\_age.png](https://github.com/biobakery/biobakery/blob/master/images/3659873216-consent_age.png)

Categorical (discretely valued) metadata (such as the recruitment site
of IBDMDB participants) are shown as stripcharted box plots (annotated
with the sample counts within each level):

![name](https://github.com/biobakery/biobakery/blob/master/images/4182669395-site_name.png)

All plots are annotated with the significant coefficient (effect size)
and FDR q-value.

#### **2.4.4 Log files**

Finally, MaAsLin2 also saves a detailed
[maaslin2.log](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/maaslin2/output/maaslin2.log)
file recording provenance, parameter values, commands executed, outputs,
and results::

    2019-07-31 10:17:53 INFO::Writing function arguments to log file
    2019-07-31 10:17:53 DEBUG::Function arguments
    2019-07-31 10:17:53 DEBUG::Output folder: output
    2019-07-31 10:17:53 DEBUG::Min Abundance: 0.000100
    2019-07-31 10:17:53 DEBUG::Min Prevalence: 0.100000
    2019-07-31 10:17:53 DEBUG::Normalization: TSS
    2019-07-31 10:17:53 DEBUG::Transform: LOG
    2019-07-31 10:17:53 DEBUG::Analysis method: LM
    2019-07-31 10:17:53 DEBUG::Max significance: 0.250000
    2019-07-31 10:17:53 DEBUG::Random effects:
    2019-07-31 10:17:53 DEBUG::Fixed effects:
    2019-07-31 10:17:53 DEBUG::Correction method: BH
    2019-07-31 10:17:53 DEBUG::Standardize: TRUE
    2019-07-31 10:17:53 DEBUG::Cores: 1
    2019-07-31 10:17:53 INFO::Verifying options selected are valid
    ...

## **3. Next steps**
-----------------

As above, note that this tutorial is **still in development**. However,
some good next steps to think about when using MaAsLin2 and interpreting
its results:

-   MaAsLin2 includes many additional configurable parameters that can
    be appropriate for other datasets or types of data:

> -   `normalization` to transform non-normalized (e.g. count) data if
>     needed.
> -   `analysis_method` to use other models (e.g. zero inflated or
>     negative binomial models).
> -   `cores` to run multiple tasks in parallel.
> -   And many more.

-   For longitudinal (repeated measures) study designs, the
    `random_effects` parameter can be used to accommodate blocked
    variables (such as subject or location).
-   MaAsLin2 will generally accommodate missing values (which typically
    occur only in metadata, not in microbial community features), but
    you may get better results if you impute them, even using something
    very simple like a median value:

        frmeMetadata$variable[is.na( frmeMetadata$variable )] =
            median( frmeMetadata$variable, na.rm = T )

-   Likewise MaAsLin2 does not do any outlier removal on either features
    or on metadata. Our evaluations have shown it to help sometimes for
    microbiome features, but to hurt more often. However, it can very
    often help for metadata values, using a method appropriate for your
    particular covariates (inner/outer fences, Grubbs testing, simple
    thresholding, etc. etc.)

