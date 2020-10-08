**HAllA tutorial**
==================

HAllA (Hierarchical All-against-All association) is a tool to find
multi-resolution associations in high-dimensional, heterogeneous
datasets. For a pair of datasets containing measurements that describe
the same set of samples, Hierarchical All-against-All Association
(HAllA) testing proceeds by 1) discretizing features to a uniform
representation, 2) hierarchically clustering each dataset separately to
generate two data hierarchies, 3) coupling clusters of equivalent
resolution between the two data hierarchies, and 4) iteratively testing
coupled clusters of increasing resolution for statistically significant
association.

**Citation:**

Gholamali Rahnavard, Eric A. Franzosa, Lauren J. McIver, Emma Schwager,
Jason Lloyd-Price, George Weingart, Yo Sup Moon, Xochitl C. Morgan, Levi
Waldron, Curtis Huttenhower, *High-sensitivity pattern discovery in
large multi'omic datasets.*
[huttenhower.sph.harvard.edu/halla](http://huttenhower.sph.harvard.edu/halla).

**HAllA inputs.** Data in scientific studies often come paired in the
form of two high-dimensional datasets, where the dataset **X** (with *p*
features/rows and *n* samples/columns) are assumed to be *p* predictor
variables (or features) measured on *n* samples that give rise to *d*
response variables contained in the dataset **Y** (with *d* features/rows
and *n* samples/columns). Note that column *i* of **X** is sampled
jointly with column *i* of **Y**, so that **X** and **Y** are aligned.

**HAllA output.** HAllA reports significant associations between
clusters of related features. Each association is characterized by a
cluster from the first dataset, a cluster from the second dataset, and
measures of statistical significance and the effect size of the
association between the clusters (by *p*-value, *q*-value, and
similarity score.

-   Please direct questions to the [HAllA support
    forum](https://forum.biobakery.org/c/Downstream-analysis-and-statistics/HAllA/30).
-   For additional information, see the [HAllA User
    Manual](http://github.com/biobakery/halla).

------------------------------------------------------------------------

Table of contents


- [**Overview**](#overview)
- [**Requirements**](#requirements)
- [**Installation**](#installation)
  * [**Conda**](#conda)
  * [**pip install**](#pip-install)
  * [**From Source**](#from-source)
- [**How to run**](#how-to-run)
  * [**Synthetic data**](#synthetic-data)
- [**Visualizing HAllA results**](#visualizing-halla-results)
- [**HAllA extensions**](#halla-extensions)
  * [**Pairwise association testing**](#pairwise-association-testing)
  * [**Similarity metrics**](#similarity-metrics)
  * [**Multiple tests correction FDR methods**](#multiple-tests-correction-fdr-methods)
  * [**Power evaluation for different data types and similarity metrics**](#power-evaluation-for-different-data-types-and-similarity-metrics)

------------------------------------------------------------------------

**Overview**
------------

![HAllA.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/2176366947-HAllA.png)

## **Requirements**

-   [Python](http://www.python.org) (version &gt;= 2.7)
-   [Numpy](http://www.numpy.org/) (&gt;= 1.9.2)
-   [SciPy](https://www.scipy.org/) (&gt;= 0.17.1)
-   [Scikit-learn](http://scikit-learn.org/) (&gt;=0.14.1)
-   [MinePy](http://minepy.readthedocs.io/en/latest/) (&gt;=1.1.0)
-   [Pandas](http://pandas.pydata.org/) (&gt;=0.18.1)
-   [Matplotlib](http://matplotlib.org/) (&gt;= 1.5.1)

------------------------------------------------------------------------

## **Installation**

### **Conda**

You can install HAllA and other bioBakery tools automatically with
[Conda](https://docs.conda.io/en/latest/):

    $ conda install -c biobakery halla

This will also install all [HAllA
dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

### **pip install**

You can install HAllA automatically with pip:

    $ pip install halla

This will install the latest version of HAllA and [all its
dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

### **From Source**

Alternatively, you can manually install HAllA from source and then
manually install the dependencies.

**Step 1:** [Download
HAllA](https://github.com/biobakery/halla/archive/0.8.17.tar.gz) and
unpack the software:

    $ tar xzvf <versionid>.tar.gz
    $ cd <versionid>/

**Step 2:** Install HAllA: :

    $ python setup.py install

Add the `--user` option if you do not have root install permissions.

**Step 3:** Install the [HAllA
dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

------------------------------------------------------------------------

## **How to run**
--------------

### **Synthetic data**

HAllA requires as input two tab-delimited text files representing two
paired datasets describing the same set of samples. Download the set of
two files to get started on the tutorial (click on the link then
right-click on the "Save as..." option on the preview page to download
the files), and in this tutorial, let's assume you save the file in
Download directory (the default place usually).

-   [X\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/X_16_100.txt)
-   [Y\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/Y_16_100.txt)

These two files contain 16 normally-distributed features for 100 samples
(all synthetic data). Cluster structure was spiked into each dataset,
and some clusters were forced to be associated (for demonstration
purposes).

Next, run HAllA on the two demo input files, placing the output files in
your current working directory under `synthetic_output`: :

    $ cd ~/Downloads
    $ halla -x X_16_100.txt -y Y_16_100.txt -o synthetic_output 

HAllA uses [Spearman's rank
correlation](https://en.wikipedia.org/wiki/Rank_correlation) as the
default similarity metric for continuous data. If there is at least
one categorical variable, it will use [Normalized Mutual Information
(NMI)](https://en.wikipedia.org/wiki/Mutual_information#Normalized_variants)
as the similarity metric to compare features. The `--fdr_method` option can be used
to define the false discovery rate (FDR) procedure. "bh" refers to
[Benjamini-Hochberg FDR
correction](https://en.wikipedia.org/wiki/False_discovery_rate#Benjamini.E2.80.93Hochberg_procedure) and is the default FDR correction method.

The command above creates two primary output files:

-   all_associations.txt
-   sig_clusters.txt

Let's examine these files individually, starting with
`sig_clusters.txt`: :

    $ column -t -s $'\t' synthetic_output/sig_clusters.txt | less -S

This yields: :

    cluster_rank  cluster_X   cluster_Y   best_adjusted_pvalue
    1             X12;X13     Y12;Y13     5.402080727935588e-16
    2             X14;X15     Y14;Y15     9.089808439194782e-13
    3             X9;X10;X11  Y9;Y10;Y11  1.4170236515254013e-09
    4             X0;X1;X2    Y0          5.5825881809150026e-08
    5             X6          Y6          1.3186106686030459e-06
    6             X6;X7;X8    Y7;Y8       1.3186106686030459e-06
    7             X0;X1;X2    Y1          3.0571788342480373e-06
    8             X3;X4;X5    Y3;Y4;Y5    4.000381369056367e-06
    9             X2          Y2          3.8857741014215975e-05
    10            X14;X15     Y6          0.004850635198628246
    11            X14;X15     Y3          0.023457878895520524
    12            X7          Y6          0.03363220932013328
    13            X6          Y3          0.043181379388211434

This file reports associations between clusters, as described above.

------------------------------------------------------------------------

Now let's examine `all_associations.txt`: :

    $ column -t -s $'\t' synthetic_output/all_associations.txt | less -S

This yields: :

    X_features  Y_features  association             p-values                q-values
    X0          Y0          0.7321196837320001      1.526488955718946e-09   5.5825881809150026e-08
    X0          Y1          0.467846428964496       0.0006127084559208348   0.004901667647366679
    X0          Y2          0.22467243428382586     0.1167363645579206      0.4331088308235895
    X0          Y3          0.057814476425453454    0.6900376457379578      0.9409348300137255
    X0          Y4          0.17546694730859508     0.2229049928842644      0.6135879374018461
    X0          Y5          0.18660416699702734     0.19444252867592932     0.5643570199963411
    X0          Y6          -0.016380696650242825   0.9101043857416368      0.9978357757387277
    X0          Y7          -0.21005000548637173    0.143166416834828       0.4734449194480277
    X0          Y8          -0.022772592040798286   0.8752653421642473      0.9978357757387277
    X0          Y9          -0.10433994266701539    0.4708444836947276      0.8509295565897337
    X0          Y10         -0.10649057001164634    0.46169826156241406     0.8479229568101277
    X0          Y11         0.04045838492558473     0.7802737499543484      0.9978357757387277
    X0          Y12         -0.3214784910512369     0.02281601374952685     0.11452744156625243
    X0          Y13         -0.16199013165824003    0.2610494214834881      0.6538615122274753
    X0          Y14         -0.1833151672452728     0.20256464731761537     0.5698521946517531
    X0          Y15         -0.1622484569158471     0.26027954241862583     0.6538615122274753
    X1          Y0          0.46300224530112855     0.0007097968411427305   0.005506302767652697
    X1          Y1          0.6643954424874259      1.4330525785537676e-07  3.0571788342480373e-06
    X1          Y2          0.3141875174011135      0.026279818772760664    0.12937756934282174
    X1          Y3          0.2675189547897434      0.060354938423792075    0.2532928563359143
    X1          Y4          0.2102998254401324      0.1426804074380909      0.4734449194480277
    :

This file contains pairwise similarity scores for all pairs of features
from the first dataset and the second dataset.


------------------------------------------------------------------------


-   **What is the pairwise similarity score between feature X9 and
    feature Y11 in association number 3? How does this score compare the
    similarity score given for association number 3?**
-   **What is the pairwise similarity score between X15 and Y6? How does
    this compare to the strength of association considered above? How is
    this difference reflected in the *p*-value and *q*-value of the test
    for these two features?**


------------------------------------------------------------------------
<p>&nbsp;</p>

**Human gut microbiome versus host transcriptome in ulcerative colitis**

Here we will consider subsets of a published dataset [(Morgan et al.,
Genome Biology 2015)](https://www.ncbi.nlm.nih.gov/pubmed/25887922) that
combined 1) 16S rRNA amplicon sequencing of the human gut microbiome (64
taxa) and 2) Affymetrix microarray screens of colonic RNA expression
across 204 patients with ulcerative colitis (100 genes). We will refer
to this as the "pouchitis dataset". The purpose of this study was to
associate human genes and microbial taxa with the recurrence of
inflammation following ileal resection surgery (a surgical procedure in
ulcerative colitis that involves removing of the large intestine and
rectum and attaching the lowest part of the small intestine to a hole
made in the abdominal wall to allow waste to leave the body).

Download the paired, subsampled OTU-gene datasets:

-   [otu\_299.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/otu_299.txt)
-   [gene\_200.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/gene_200.txt)

Run HAllA on these datasets: :

    $ halla -x otu_299.txt -y gene_200.txt -o pouchitis_output -m spearman --fdr_alpha 0.05

Note the addition of the `--fdr_alpha` flag: this defines the target FDR,
here 0.05, i.e. the expected fraction of false positive reports among
returned significant associations. 

------------------------------------------------------------------------

## **Visualizing HAllA results**

`hallagram` is a tool included with HAllA for visualizing the
output files we looked at in text-form above. Run `hallagram` as follows
(use `hallagram -h` for help with plot options):

    $ hallagram -i synthetic_output/ --cbar_label 'Pairwise Spearman' --x_dataset_label X --y_dataset_label Y --block_border_width 2

Please open the file `hallagram.png` in the `synthetic_output` directory, which should look like
this:

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_synthdata.png)

------------------------------------------------------------------------

-   **How many features are involved in the largest association in the
    figure? How many pairwise associations does this cluster association
    represent? Does it appear as though the pairwise associations are
    reasonably homogeneous in terms of their strength?**
-   **Are there any pairs of clusters with a significant negative
    association?**
-   **Do you think that HAllA's approach improved statistical power in
    this scenario? How would power be different if all X and Y features
    were compared individually?**

------------------------------------------------------------------------

Let's try some of the other `hallagram` options using the pouchitis
dataset (gut OTUs and host gene expression):

    $ hallagram -i pouchitis_output/ --cbar_label 'Pairwise Spearman' --x_dataset_label 'Microbial OTUs' --y_dataset_label 'Gene expression' -n 30 --block_border_width 2

-   `--x_dataset_label` option to label axis for X dataset.
-   `--y_dataset_label` option to label axis for Y dataset.
-   `--n` or `--block_num` option to force the number of strongest associations used, ordered by
    similarity score

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_pouchitis.png)

------------------------------------------------------------------------

-   **How would you interpret association number 10?**
-   **How would your answers regarding the previous hallagram change
    here?**

------------------------------------------------------------------------

Additionally, we can investigate specific associations within clusters. The default `hallagnostic` function generates a lattice plot showing the pairwise associations between microbiome features and metadata for each significant cluster. We can specify the number of top clusters used for generating plots with the `--n` flag.

Let's explore diagnostic plots for the pouchitis data:

    $  hallagnostic -i pouchitis_output/

A directory called `diagnostic` will be generated in the `pouchitis_output/` containing the diagnostic plots. The plot for the first cluster is called `association_1.png` and should look like this:

![association_1.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/association_1.png)

------------------------------------------------------------------------

## **HAllA extensions**

### **Pairwise association testing**

HAllA uses a hierarchical approach for blockwise association testing
between clusters in different levels of the hierarchies. Naive
all-aginst-all (AllA) pairwise association testing can be achieved using
`--alla`. The default is HAllA. Let's try the AllA approach on the
synthetic data:

    $ halla -x X_16_100.txt -y Y_16_100.txt --o synthetic_output_alla -m spearman --alla

------------------------------------------------------------------------

-   **What has changed in the output files?**

------------------------------------------------------------------------

### **Similarity metrics**

A similarity metric is used to build hierarchical clusters and also to be used in permutation test in HAllA. HAllA is extensible to similarity metrics. By default, HAllA uses normalized mutual information (NMI) and discretizes datasets to use NMI.
Pearson, Spearman, and distance correlation (dcor) are the other similarity metrics that
currently are implemented in HAllA. We recommend using Spearman coefficient if all data are continuous, with a small number of samples, and looking for monotonic associations.  Use the flag `-m` to designate a similarity metric other than the default.

Let's try `dcor` as similarity metric:

    $ halla -x X_16_100.txt -y Y_16_100.txt --o synthetic_output_dcor -m dcor

------------------------------------------------------------------------

-   **What has changed in the output files?**

------------------------------------------------------------------------

### **Multiple tests correction FDR methods**

Benjamini–Hochberg (BH) is the default multiple tests correction method. Other methods found under [statsmodels.stats.multitest.multipletests](https://www.statsmodels.org/dev/generated/statsmodels.stats.multitest.multipletests.html) are implemented in HAllA.
The correction method can be changed by the  `--fdr_method` option.
Let's try `bonferroni`: :

    $ halla -x X_16_100.txt -y Y_16_100.txt --o synthetic_output_bonferroni -m spearman --fdr_method bonferroni

------------------------------------------------------------------------

-   **What has changed in the output files?**
-   **How do the results change in the AllA case using the Bonferroni correction method?**

------------------------------------------------------------------------


### **Controlling the false negative threshold**

HAllA allows the user to control the false negative rate (FNR). To do this, use the flag `--fnr_thresh`. The default FNR is 0.2. 

Lets increase the FNR to 0.3:

    $ halla -x X_16_100.txt -y Y_16_100.txt --o synthetic_output_fnr_thresh_30_percent -m spearman --fnr_thresh .3

    $ hallagram -i synthetic_output_fnr_thresh_30_percent --cbar_label 'Pairwise Spearman' --x_dataset_label X --y_dataset_label Y --block_border_width 2

![hallagram_synthdataFNR30.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_synthdataFNR30.png)
_________________________________________________________
- **Compare this hallagram to the one generated using the default FNR threshold of 0.2 (`synthetic_output/hallagram.png`). What has changed?**
_________________________________________________________


### **Power evaluation for different data types and similarity metrics**

Let's start with mixed data and try different similarity metrics: The
following command generates a pair of datasets with mixed (categorical
and continuous) data of 32 features and 100 samples, with uniform
distribution and balanced clusters:

    $ halladata -n 100 -xf 32 -yf 32 -a mixed --o halla_data_f32_n100_mixed


First, try to run it by specifying the similarity metric:

    $ halla -x halla_data_f32_n100_mixed/X_mixed_32_100.txt -y halla_data_f32_n100_mixed/Y_mixed_32_100.txt -o halla_output_f32_n100_mixed -m spearman
------------------------------------------------------------------------

- **What happens and why?**

------------------------------------------------------------------------

Now run HAllA with the NMI similarity metric:

    $ halla -x halla_data_f32_n100_mixed/X_mixed_32_100.txt -y halla_data_f32_n100_mixed/Y_mixed_32_100.txt --o halla_output_f32_n100_mixed -m nmi

**Discretizing method**

Now, let's generate synthetic continuous data with a linear relationship
between and within datasets to see how the Spearman coefficient versus
normalized mutual information report the significant associations.

    $ halladata -n 50 -xf 32 -yf 32 -a line --o halla_data_f32_n50_line

Run HAllA with the default similarity metric (using Spearman as all data
are continuous):

    $ halla -x halla_data_f32_n50_line/X_line_32_50.txt -y halla_data_f32_n50_line/Y_line_32_50.txt -o halla_output_f32_n50_line_spearman

    $ hallagram -i halla_output_f32_n50_line_spearman --cbar_label 'Pairwise Spearman' --x_dataset_label X --y_dataset_label Y --block_border_width 2

Run HAllA with NMI similarity metric (will discretize data):

    $ halla -x halla_data_f32_n50_line/X_line_32_50.txt -y halla_data_f32_n50_line/Y_line_32_50.txt -o halla_output_f32_n50_line_nmi -m nmi

    $ hallagram -i halla_output_f32_n50_line_nmi --cbar_label 'Pairwise Spearman' --x_dataset_label X --y_dataset_label Y --block_border_width 2

**Open the hallagram from the two last runs and see how they are
different? What do you think causes this?**

------------------------------------------------------------------------