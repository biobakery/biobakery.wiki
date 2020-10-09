**HAllA tutorial**
==================

HAllA (Hierarchical All-against-All association) is a method for finding blocks of associated features in  high-dimensional datasets measured from a common set of samples. HAllA operates by 1) optionally discretizing mixed continuous and categorical features to a uniform representation, 2) hierarchically clustering each dataset separately to generate a pair of data hierarchies, 3) performing all-against-all association testing between features across two datasets using robust measures of correlation, 4) determining the statistical significance of individual associations by permutation testing, and 5) iteratively subdividing the space of significant all-against-all correlations into blocks of densely associated occurring as  clusters in the original datasets.

**Citation:**

Gholamali Rahnavard, Kathleen Sucipto, Lauren J. McIver, Emma Schwager,Jason Lloyd-Price, George Weingart, Yo Sup Moon, Xochitl C. Morgan, Levi Waldron, Eric A. Franzosa, Curtis Huttenhower. _High-sensitivity pattern discovery in large multi'omic datasets_. ([huttenhower.sph.harvard.edu/halla](http://huttenhower.sph.harvard.edu/halla.))

**HAllA inputs:**

Data in scientific studies often come paired in the form of two high-dimensional datasets, where the dataset **X** (with *p* features/rows and *n* samples/columns) are assumed to be *p* predictor variables (or features) measured on *n* samples that give rise to *d* response variables contained in the dataset **Y** (with *d* features/rows and *n* samples/columns). Note that column *i* of **X** is sampled jointly with column *i* of **Y**, so that **X** and **Y** are aligned.

**HAllA output:** 

HAllA reports significant associations between clusters of related features ("block associations"). Each block association is characterized by a cluster from the first dataset, a cluster from the second dataset, and measures of statistical significance and effect size (*p*-value, *q*-value, and similarity score) for the cluster's component pairwise associations.

**Support:**

- Please direct questions to the [HAllA support forum](https://forum.biobakery.org/c/Downstream-analysis-and-statistics/HAllA/30).
- For additional information, see the [HAllA User Manual](http://github.com/biobakery/halla).

----

## **Table of Contents**

<!-- TOC -->

- [**Table of Contents**](#table-of-contents)
- [**Installation**](#installation)
    - [**Requirements**](#requirements)
    - [**Conda install**](#conda-install)
    - [**pip install**](#pip-install)
    - [**From Source**](#from-source)
- [**How to run**](#how-to-run)
    - [**Synthetic data**](#synthetic-data)
    - [**The human gut microbiome and host transcriptome in ulcerative colitis**](#the-human-gut-microbiome-and-host-transcriptome-in-ulcerative-colitis)
- [**Visualizing HAllA results**](#visualizing-halla-results)
- [**Changing HAllA's default behavior**](#changing-hallas-default-behavior)
    - [**Changing the false negative rate (FNR) threshold**](#changing-the-false-negative-rate-fnr-threshold)
    - [**Using non-default similarity measures**](#using-non-default-similarity-measures)
    - [**Multiple hypothesis testing control**](#multiple-hypothesis-testing-control)
    - [**Using HAllA for pairwise association testing**](#using-halla-for-pairwise-association-testing)
- [**Synthetic data experiments**](#synthetic-data-experiments)
    - [**Forcing continuous association**](#forcing-continuous-association)
    - [**Forcing categorical association**](#forcing-categorical-association)

<!-- /TOC -->

----

**Overview**
------------

![HAllA.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/2176366947-HAllA.png)

----

## **Installation**

### **Requirements**

- [Python](http://www.python.org) (version &gt;= 2.7)
- [Numpy](http://www.numpy.org/) (&gt;= 1.9.2)
- [SciPy](https://www.scipy.org/) (&gt;= 0.17.1)
- [Scikit-learn](http://scikit-learn.org/) (&gt;=0.14.1)
- [MinePy](http://minepy.readthedocs.io/en/latest/) (&gt;=1.1.0)
- [Pandas](http://pandas.pydata.org/) (&gt;=0.18.1)
- [Matplotlib](http://matplotlib.org/) (&gt;= 1.5.1)

### **Conda install**

You can install HAllA and other bioBakery tools automatically with[Conda](https://docs.conda.io/en/latest/):

```
$ conda install -c biobakery halla
```

This will also install all [HAllA dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

### **pip install**

You can install HAllA automatically with pip:

```
$ pip install halla
```

This will install the latest version of HAllA and [all its dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

### **From Source**

Alternatively, you can manually install HAllA from source and then manually install the dependencies.

**Step 1:** [Download HAllA](https://github.com/biobakery/halla/archive/0.8.17.tar.gz) and unpack the software:

```
$ tar xzvf <versionid>.tar.gz
$ cd <versionid>/
```

**Step 2:** Install HAllA:

```
$ python setup.py install
```

Add the `--user` option if you do not have root install permissions.

**Step 3:** Install the [HAllA dependencies](https://github.com/biobakery/biobakery/wiki/halla#rst-header-requirements).

----
## **How to run**
----

### **Synthetic data**

HAllA requires as input two tab-delimited text files representing two paired datasets (sets of features) describing the same set of samples. Download the two demo datasets below and move them to your current working directory to get started with the tutorial:

- [X\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/X_16_100.txt)
- [Y\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/Y_16_100.txt)

These two files each contain 16 normally-distributed features measured from 100 samples (all synthetic data). Cluster structure was spiked into each dataset, and some clusters were forced to be associated to induce block association structure.

Next, run HAllA on the two demo input files, placing the output files in your current working directory under `synthetic_output`:

```
$ halla -x X_16_100.txt -y Y_16_100.txt -m spearman -o synthetic_output 
```

HAllA uses [Spearman's rank correlation](https://en.wikipedia.org/wiki/Rank_correlation) as a default similarity measure for continuous data. If there is at least one categorical variable in either dataset, HAllA will shift to [Normalized Mutual Information (NMI)](https://en.wikipedia.org/wiki/Mutual_information#Normalized_variants) as an alternative similarity measure. In either case, HAllA will then apply [Benjamini-Hochberg FDR correction](https://en.wikipedia.org/wiki/False_discovery_rate#Benjamini.E2.80.93Hochberg_procedure) to the similarity measures' nominal _p_-values. Learn more about changing HAllA's default options [in the exercises below](#changing-hallas-default-behaviors).

The command above creates two primary output files:

- `sig_clusters.txt`
- `all_associations.txt`

Let's examine these files individually, starting with `sig_clusters.txt`, which reports block associations between the two datasets' features:

```
$ column -t -s $'\t' synthetic_output/sig_clusters.txt | less -S
```

This yields: :

```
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
```

----

Now let's examine `all_associations.txt`, which reports the pairwise similarity scores for all features across the two datasets:

```
$ column -t -s $'\t' synthetic_output/all_associations.txt | less -S
```

This yields:

```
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
```

----
- **What is the pairwise similarity score between feature X9 and feature Y11 in association number 3? How does this score compare with the similarity score given for association number 3?**
- **What is the pairwise similarity score between X15 and Y6? How does this compare to the strength of association considered above? How is this difference reflected in the *p*-value and *q*-value of the test for these two features?**
----

### **The human gut microbiome and host transcriptome in ulcerative colitis**

Here we will consider subsets of a published dataset ([Morgan et al., Genome Biol, 2015](https://www.ncbi.nlm.nih.gov/pubmed/25887922)) that combined 1) 16S rRNA amplicon sequencing of the human gut microbiome (64 taxa) and 2) Affymetrix microarray screens of colonic RNA expression (100 genes) across 204 patients with ulcerative colitis. We will refer to this as the "pouchitis dataset."

The purpose of this study was to associate human genes and microbial taxa with the recurrence of inflammation following ileal resection surgery (a surgical procedure in ulcerative colitis that involves removing of the large intestine and rectum and attaching the lowest part of the small intestine to a hole made in the abdominal wall to allow waste to leave the body).

Download the paired, subsampled OTU and gene expression datasets:

- [otu\_299.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/otu_299.txt)
- [gene\_200.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/halla/input/gene_200.txt)

Run HAllA on these datasets: :

```
$ halla -x otu_299.txt -y gene_200.txt -o pouchitis_output -m spearman --fdr_alpha 0.05
```

Note the addition of the `--fdr_alpha` flag: this defines the target FDR, here 0.05, i.e. the expected fraction of false positive reports among returned significant associations. 

----

## **Visualizing HAllA results**

`hallagram` is a utility included with HAllA for visualizing the method's discovered block associations as inspected in text form above. Run `hallagram` as follows (use `hallagram -h` for help with plot options):

```
$ hallagram \
    -i synthetic_output/ \
    --cbar_label 'Pairwise Spearman' \
    --x_dataset_label X \
    --y_dataset_label Y \
    --block_border_width 2
```

Open the file `hallagram.png` in the `synthetic_output` directory, which should look like this:

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_synthdata.png)

----
- **How many features are involved in the largest association in the figure? How many pairwise associations does this cluster association represent? Does it appear as though the pairwise associations are reasonably homogeneous in terms of their strength?**
- **Are there any pairs of clusters with a significant negative association?**
- **Do you think that HAllA's approach improved statistical power in this scenario? How would power be different if all X and Y features were compared individually?**

----

Let's try some of the other `hallagram` options using the pouchitis dataset (gut OTUs and host gene expression):

```
$ hallagram \
    -i pouchitis_output/ \
    --cbar_label 'Pairwise Spearman' \
    --x_dataset_label 'Microbial OTUs' \
    --y_dataset_label 'Gene expression' \
    -n 30 \
    --block_border_width 2
```

What are these new options doing?

- `--x_dataset_label` assigns a label to the X dataset features (rows)
- `--y_dataset_label` assigns a label to the Y dataset features (cols)
- `-n` or `--block_num` sets the number of best-ranked blocks (sorted by similarity score) to be included in the figure.

And here is the resulting figure:

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_pouchitis.png)

----
- **How would you interpret association number 10?**
- **How would your answers regarding the previous hallagram change here?**
----

Additionally, we can investigate specific associations within clusters. The `hallagnostic` utility generates a lattice plot showing the pairwise associations between microbiome features and metadata for each significant cluster. We can specify the number of top clusters used for generating plots with the `-n` flag.

Let's explore diagnostic plots for the pouchitis data:

```
$  hallagnostic -i pouchitis_output/
```

A directory called `diagnostic` will be generated in the `pouchitis_output/` containing the diagnostic plots. The plot for the first cluster is called `association_1.png` and should look like this:

![association_1.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/association_1.png)

----

## **Changing HAllA's default behavior**

### **Changing the false negative rate (FNR) threshold**

One of the most important settings in HAllA is the expected false negative rate (FNR) for block associations (`--fnr_thresh`). The default setting of this parameter is 0.2, meaning that a block of associations will be accepted if at least 80% of its component pairwise associations are statistically significant (thus treating the remaining 0-20% of non-significant associations in the block as probable false negatives).

The fact that these negative associations are clustered among otherwise significantly associated features from their respective datasets boosts our confidence that they too are associated (a form of prediction based on "guilt-by-association" logic). A modest expected false negative rates thus serves to improve HAllA's sensitivity without compromising specificity (excess false positives).

Let's try a HAllA run on the synthetic data after increasing the FNR threshold to 0.3:

```
$ halla -x X_16_100.txt -y Y_16_100.txt \
    -o synthetic_output_fnr_thresh_30_percent \
    -m spearman --fnr_thresh 0.3
```

Then rebuild the HAllAgram for the modified run:

```
$ hallagram \
    -i synthetic_output_fnr_thresh_30_percent \
    --cbar_label 'Pairwise Spearman' \
    --x_dataset_label X \
    --y_dataset_label Y \
    --block_border_width 2
```

Which looks like:

![hallagram_synthdataFNR30.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/hallagram_synthdataFNR30.png)

----
- **Compare this hallagram to the one generated using the default FNR threshold of 0.2 (`synthetic_output/hallagram.png`). What has changed?**
----

### **Using non-default similarity measures**

HAllA uses robust similarity measures to build hierarchical clusters within datasets and to find associations between datasets. By default, HAllA uses Spearman Correlation for purely continuous datasets and Normalized Mutual Information (NMI) for datasets containing categorical variables. You can use the `-m` flag to manually specify a similarity measure for a given HAllA run.

Let's try a HAllA run on the synthetic data using [Distance Correlation](https://en.wikipedia.org/wiki/Distance_correlation) as an alternative to Spearman Correlation for quantifying association strength among continuous variables.

```
$ halla -x X_16_100.txt -y Y_16_100.txt \
    -o synthetic_output_dcor \
    -m dcor
```

----
- **What has changed in the output files?**
----

### **Multiple hypothesis testing control**

HAllA performs many statistical tests when initially constructing the all-against-all similarity matrix. These must be subjected to some form of multiple hypothesis testing correction to avoid reporting large numbers of false positive associations. By default, HAllA follows a false discovery rate (FDR) control approach using the Benjamini-Hochberg (BH) method. Other approaches and methods available in Python's [statsmodels](https://www.statsmodels.org/dev/generated/statsmodels.stats.multitest.multipletests.html) module can also be used in HAllA. 

Let's try a HAllA run on the synthetic data using the Bonferroni method for family-wise error rate control:

```
$ halla -x X_16_100.txt -y Y_16_100.txt \
    -o synthetic_output_bonferroni \
    -m spearman \
    --fdr_method bonferroni
```

----
- **What has changed in the output files?**
----

### **Using HAllA for pairwise association testing**

HAllA uses a hierarchical approach for block association discovery on top of an existing all-against-all (AllA) association matrix. To skip the block association step, you can run HAllA with the `--alla` flag. Let's try this approach on the synthetic data:

```
$ halla -x X_16_100.txt -y Y_16_100.txt \
    -o synthetic_output_alla \
    -m spearman \
    --alla
```

----
- **What has changed in the output files?**
----

## **Synthetic data experiments**

In this section, we'll use another HAllA utility, `halladata`, to generate synthetic datasets with pre-defined feature and block association structure. We will then attempt to recover those associations using HAllA with different settings.

### **Forcing continuous association**

The following command generates a pair of datasets with 32 mixed (categorical and continuous) features "measured" over 100 samples. Continuous features are sampled uniformly and categorical features are balanced.

```
$ halladata -n 100 -xf 32 -yf 32 -a mixed -o halla_data_f32_n100_mixed
```

Try analyzing these data by forcing HAllA to use Spearman correlation:

```
$ halla \
    -x halla_data_f32_n100_mixed/X_mixed_32_100.txt \
    -y halla_data_f32_n100_mixed/Y_mixed_32_100.txt \
    -o halla_output_f32_n100_mixed \
    -m spearman
```

----
- **What happens and why?**
----

Now run HAllA with the NMI similarity measure:

```
$ halla \
    -x halla_data_f32_n100_mixed/X_mixed_32_100.txt \
    -y halla_data_f32_n100_mixed/Y_mixed_32_100.txt \
    -o halla_output_f32_n100_mixed \
    -m nmi
```

### **Forcing categorical association**

Let's now generate synthetic continuous data with a linear relationship between and within datasets to see how Spearman Correlation versus NMI compare in their ability to recover the associations.

```
$ halladata -n 50 -xf 32 -yf 32 -a line --o halla_data_f32_n50_line
```

Run HAllA with the default similarity metric (Spearman as all data are continuous):

```
$ halla \
    -x halla_data_f32_n50_line/X_line_32_50.txt \
    -y halla_data_f32_n50_line/Y_line_32_50.txt \
    -o halla_output_f32_n50_line_spearman \
    -m spearman
```

Then build a HAllAgram:

```
$ hallagram \
    -i halla_output_f32_n50_line_spearman \
    --cbar_label 'Pairwise Spearman' \
    --x_dataset_label X \ 
    --y_dataset_label Y \
    --block_border_width 2
```

Now repeat these two steps using NMI as a similarity measure (which will implicity discretize our simulated continuous features):

```
$ halla \
    -x halla_data_f32_n50_line/X_line_32_50.txt \
    -y halla_data_f32_n50_line/Y_line_32_50.txt \
    -o halla_output_f32_n50_line_nmi \
    -m nmi
    
$ hallagram \
    -i halla_output_f32_n50_line_nmi \
    --cbar_label 'Pairwise Spearman' \
    --x_dataset_label X \
    --y_dataset_label Y \
    --block_border_width 2
```

----
- **How do the two runs' HAllAgrams differ? What causes these differences?**
----