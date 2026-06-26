**HAllA tutorial**
==================

HAllA (Hierarchical All-against-All association) is a method for identifying blocks of associated features in high-dimensional measurements taken from a common set of samples. These can be genetic, transcriptomic, metabolomic, phenotypic (covariates / exposures / outcomes), or any other variable types. HAllA operates by 1) optionally discretizing mixed continuous and categorical features to a uniform representation; 2) hierarchically clustering each dataset separately to generate a paired data hierarchies; 3) performing all-against-all association testing between features across two datasets using robust measures of correlation; 4) determining the statistical significance of individual associations by permutation testing; and 5) iteratively subdividing the space of significant all-against-all correlations into blocks of densely associated occurring as clusters in the original datasets.

**Citation:**

Andrew Ghazi, Kathleen Sucipto, Gholamali Rahnavard, Eric Franzosa, Lauren J. McIver, Jason Lloyd-Price, Emma Schwager, George Weingart, Yo Sup Moon, Xochitl C. Morgan, Levi Waldron, Curtis Huttenhower. [_High-sensitivity pattern discovery in large multi-omic datasets_. _Bioinformatics_. 2022.](https://pubmed.ncbi.nlm.nih.gov/35758795/) ([https://huttenhower.sph.harvard.edu/halla](https://huttenhower.sph.harvard.edu/halla.))

**HAllA inputs:**

Data in scientific studies often come paired in the form of two or more high-dimensional datasets. A first dataset **X** (with *p* features/rows and *n* samples/columns) consists of *p* features (genes, transcripts, compounds, microbes, phenotypes...) measured on *n* samples. A second dataset **Y** then in turn has *d* features (another measurement type) spanning the same *n* samples. Note that column *i* of **X** is sampled jointly with column *i* of **Y**, so that **X** and **Y** are aligned.

**HAllA output:** 

HAllA reports significant associations between clusters of related features ("block associations"). Each block association is characterized by a cluster from the first dataset, a cluster from the second dataset, and measures of statistical significance and effect size (*p*-value, *q*-value, and similarity score) for the cluster's component pairwise associations. HAllA thus balances the precision of direct feature-wise association testing against the power of dimensionality reduction.

**Support:**

- Please direct questions to the [HAllA support forum](https://forum.biobakery.org/c/Downstream-analysis-and-statistics/HAllA/).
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

**If you're using this tutorial from the** [bioBakery VM](https://bitbucket.org/biobakery/biobakery) **(locally or on the cloud), HAllA is already installed!**

#### Option 1. (Recommended):
```
pip install halla 
```

**Note**: Please install the following `R packages` manually:
- [eva](https://cran.r-project.org/web/packages/eva/index.html) (>= 0.2.6)
  ```
  install.packages("eva")
  ```
- [XICOR](https://cran.r-project.org/web/packages/XICOR/index.html) (>= 0.3.3)
  ```
  install.packages("XICOR")
  ```

#### Option 2. Install with `setup.py`
```
git clone https://github.com/biobakery/halla.git
cd halla
python setup.py develop
```

Other than [Python](https://www.python.org/) (version >= 3.7) and [R](https://www.r-project.org/) (version >= 3.6.1), install all required libraries listed in `requirements.txt`, specifically:

Requirements Python packages:
- [jenkspy](https://github.com/mthh/jenkspy) (version >= 0.1.5)
- [Matplotlib](https://matplotlib.org/) (version >= 3.5.3)
- [NumPy](https://numpy.org/) (version >= 1.19.0)
- [pandas](https://pandas.pydata.org/) (version >= 1.0.5)
- [PyYAML](https://pypi.org/project/PyYAML/) (version >= 5.4)
- [rpy2](https://pypi.org/project/rpy2/) (version >= 3.3.5) - [Notes on installing `rpy2` in macOS](https://stackoverflow.com/questions/52361732/installing-rpy2-on-macos)
- [scikit-learn](https://scikit-learn.org/stable/) (version >= 0.23.1)
- [SciPy](https://www.scipy.org/) (version >= 1.5.1)
- [seaborn](https://seaborn.pydata.org/) (version >= 0.10.1)
- [statsmodels](https://www.statsmodels.org/stable/index.html) (version >= 0.11.1)
- [tqdm](https://github.com/tqdm/tqdm) (>=4.50.2)

R packages:
- [eva](https://cran.r-project.org/web/packages/eva/index.html) (>= 0.2.6)
- [XICOR](https://cran.r-project.org/web/packages/XICOR/index.html) (>= 0.3.3)

```
# for MacOS - read the notes on installing rpy2:
#   specifically run 'env CC=/usr/local/Cellar/gcc/X.x.x/bin/gcc-X pip install rpy2'
#   where X.x.x is the gcc version on the machine **BEFORE** running the following command
``` 

----
## **How to run**
----

### **Synthetic data**

HAllA requires as input two tab-delimited text files representing two paired datasets (feature matrices) drawn from the same set of samples. If you're running the tutorial locally, download the two demo datasets below and move them to your current working directory to get started with the tutorial:

- [X\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/test_suite/biobakery_tests/data/halla/input/X_16_100.txt)
- [Y\_16\_100.txt](https://github.com/biobakery/biobakery/raw/master/test_suite/biobakery_tests/data/halla/input/Y_16_100.txt)

If you're using the bioBakery VM, these can be found in:

```
~/Tutorials/halla/input/X_16_100.txt
~/Tutorials/halla/input/Y_16_100.txt
```

These two files each contain 16 normally-distributed features measured from 100 samples (all synthetic data). Cluster structure was spiked into each dataset, and some clusters were forced to be associated to induce block association structure.

Next, run HAllA on the two demo input files, placing the output files in your current working directory under `synthetic_output`. If you're on the VM, first run:

```
cd ~/Tutorials/halla/input/
```

Or if you're running locally, make sure the input files are in your current directory, and then:

```
halla -x X_16_100.txt -y Y_16_100.txt -m spearman -o synthetic_output 
```

HAllA uses [Spearman's rank correlation](https://en.wikipedia.org/wiki/Rank_correlation) as a default similarity measure for continuous data. If there is at least one categorical variable in either dataset, HAllA will shift to [Normalized Mutual Information (NMI)](https://en.wikipedia.org/wiki/Mutual_information#Normalized_variants) as an alternative similarity measure. In either case, HAllA will then apply [Benjamini-Hochberg FDR correction](https://en.wikipedia.org/wiki/False_discovery_rate#Benjamini.E2.80.93Hochberg_procedure) to the similarity measures' nominal _p_-values. Learn more about changing HAllA's default options [in the exercises below](#changing-hallas-default-behaviors).

The command above creates two primary output files:

- `sig_clusters.txt`
- `all_associations.txt`

Let's examine these files individually, starting with `sig_clusters.txt`, which reports block associations between the two datasets' features:

```
column -t -s $'\t' synthetic_output/sig_clusters.txt | less -S
```

This yields: :

```
cluster_rank  cluster_X   cluster_Y   best_adjusted_pvalue
1             X12;X13     Y12;Y13     1.2567120809513244e-12
2             X14;X15     Y14;Y15     1.3331224180115239e-11
3             X9;X10;X11  Y9;Y10;Y11  4.025783938784645e-10
4             X0;X1;X2    Y0          7.360629458577536e-09
5             X6          Y6          5.580991792016541e-06
6             X3          Y3          1.5637124978622357e-05
7             X3;X4;X5    Y4;Y5       1.601935000755317e-05
8             X6;X7;X8    Y7          1.879154176502828e-05
9             X0;X1;X2    Y1          3.229563260817097e-05
10            X8          Y8          0.00044616349146898895
11            X2          Y2          0.0006213586345147157
12            X14;X15     Y6          0.002468944332992917
13            X4          Y3          0.003754984672983486
14            X6          Y3          0.035578246404989286
15            X7          Y6          0.03922861489400263
```

Cluster IDs are assigned sequentially from the most significant, and each cluster consists of one or more features from the first dataset (X) associated with one or more features from the second (Y), with features delimited by semicolons.

----

Now let's examine `all_associations.txt`, which reports the pairwise similarity scores for all features across the two datasets:

```
column -t -s $'\t' synthetic_output/all_associations.txt | less -S
```

This yields:

```
X_features  Y_features  association            p-values                q-values
X0          Y0          0.75875150060024       1.72514752935411e-10    7.360629458577536e-09
X0          Y1          0.47515006002400956    0.0004888172137947008   0.0039105377103576065
X0          Y2          0.16398559423769507    0.25514193499628157     0.6597609632227079
X0          Y3          0.12921968787515006    0.37112486503493036     0.7897491914951426
X0          Y4          0.18136854741896757    0.2074830356872076      0.5711360982357543
X0          Y5          0.18021608643457382    0.21043410218481773     0.5724099195863718
X0          Y6          -0.03279711884753902   0.8211191874364518      0.9721674283495674
X0          Y7          -0.25330132052821125   0.07591776313339742     0.2858080494433785
X0          Y8          0.0052340936374549825  0.9712227578351469      0.9750314745325396
X0          Y9          -0.06948379351740695   0.6315987410557464      0.9362240451170357
X0          Y10         -0.12864345738295319   0.37327989129262595     0.7897491914951426
X0          Y11         0.018103241296518604   0.9006963927911024      0.9721674283495674
X0          Y12         -0.3153421368547419    0.025703636157753368    0.13428838482418087
X0          Y13         -0.12432172869147658   0.3896805398051253      0.8110424243098543
X0          Y14         -0.2053781512605042    0.15248320921458566     0.4703096573365534
X0          Y15         -0.19241296518607443   0.18066815479989504     0.5255800866906037
X1          Y0          0.48600240096038416    0.00034616222922012244  0.002953917689345045
X1          Y1          0.617671068427371      1.76616740825935e-06    3.229563260817097e-05
X1          Y2          0.25032412965186074    0.07954656945356582     0.2951293011610558
X1          Y3          0.2844177671068427     0.0453037212343839      0.19329587726670464
X1          Y4          0.23755102040816325    0.09668797802947016     0.3486214419090755
X1          Y5          0.28297719087635054    0.04645373054759285     0.19495336098661917
X1          Y6          -0.0811044417767107    0.5755384891432878      0.9094929211153189
X1          Y7          -0.09656662665066026   0.5046953555630573      0.89287834235078
X1          Y8          -0.049219687875150055  0.7342792173788053      0.9652446357780742
X1          Y9          0.15034813925570228    0.29733245851279005     0.7180859375403231
X1          Y10         0.058439375750300115   0.6868585612891065      0.9402983512834827
: 
```

This output lists the individual feature-wise association values, raw, and adjusted p-values.

----
- **What is the pairwise similarity score between feature X9 and feature Y11 in association block 3? How does this score compare with the similarity score given overall for block 3?**
- **What is the pairwise similarity score between X15 and Y6? How does this compare to the strength of association considered above? How is this difference reflected in the *p*-value and *q*-value of the test for these two features?**
----

### **The human gut microbiome and host transcriptome in ulcerative colitis**

Here we will consider subsets of a real published dataset ([Morgan et al., Genome Biol, 2015](https://www.ncbi.nlm.nih.gov/pubmed/25887922)) that combined 1) 16S rRNA amplicon sequencing of the human gut microbiome (64 taxa) and 2) Affymetrix microarray screens of colonic RNA expression (100 genes) across 204 patients with ulcerative colitis. We will refer to this as the "pouchitis dataset."

The purpose of this study was to associate human genes and microbial taxa with the recurrence of inflammation following ileal resection surgery (a procedure in ulcerative colitis that removes the large intestine and rectum and attaches the lowest part of the small intestine to a stoma in the abdominal wall to allow waste to leave the body).

Download the paired, subsampled OTU and gene expression datasets:

- [otu\_299.txt](https://github.com/biobakery/biobakery/raw/master/test_suite/biobakery_tests/data/halla/input/otu_299.txt)
- [gene\_200.txt](https://github.com/biobakery/biobakery/raw/master/test_suite/biobakery_tests/data/halla/input/gene_200.txt)

Again, if using the VM, these are available in:

```
~/Tutorials/halla/input/otu_299.txt
~/Tutorials/halla/input/gene_200.txt
```

Run HAllA on these datasets (staying in the same directory if you're on the VM):

```
halla -x otu_299.txt -y gene_200.txt -o pouchitis_output -m spearman --fdr_alpha 0.05
```

Note the addition of the `--fdr_alpha` flag: this defines the target FDR, here 0.05, i.e. the largest expected fraction of false positive reports among returned significant associations. This command should take a few minutes to run, since the subset of data we're using now is realistically large.

----

## **Visualizing HAllA results**

`hallagram` is a utility included with HAllA for visualizing the method's discovered block associations as inspected in text form above. Run `hallagram` as follows (use `hallagram -h` for help with plot options):

```
hallagram \
  -i synthetic_output/ \
  --cbar_label 'Pairwise Spearman' \
  --x_dataset_label X \
  --y_dataset_label Y \
  --block_border_width 2
```

Open the file `hallagram.png` in the `synthetic_output` directory, which should look like this:

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/1.png)

From the VM, you can either browse here through the file explorer, or use a command like `xdg-open`.

----
- **How many features are involved in the largest association in the figure? How many individual feature-wise associations does this block association represent? Does it appear as though the pairwise associations are reasonably homogeneous in terms of their strength?**
- **Are there any pairs of clusters with a significant negative association?**
- **Do you think that HAllA's approach improved statistical power in this scenario? How would power be different if all X and Y features were compared individually?**

----

Let's try some of the other `hallagram` options using the pouchitis dataset (gut OTUs and host gene expression):

```
hallagram \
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

![hallagram.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/2.png)

again also viewable in the VM via `xdg-open`.

----
- **How would you interpret association number 10?**
- **How would your answers regarding the previous hallagram change for this one?**
----

Additionally, we can investigate specific associations within clusters. The `hallagnostic` utility generates a lattice plot showing the pairwise associations between the two datasets' features for each significant cluster. We can use `-n 8` to specify that we only want diagnostic plots for the first 8 blocks.

Let's explore diagnostic plots for the pouchitis data:

```
hallagnostic -i pouchitis_output/ -n 8
```

A directory called `diagnostic` will be generated in the `pouchitis_output/` directory containing the diagnostic plots. The plot for the first cluster is called `association_1.png` (shown below). The diagonal entries show empirical cumulative density plots for each feature in the cluster. The off-diagonal plots show pairwise feature plots for each pair of features in the cluster. This can be helpful for distinguishing between real associations driven by consistent trends and spurious associations driven by outliers.

![association_1.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/association_1.png)

----

## **Changing HAllA's default behavior**

### **Changing the false negative rate (FNR) threshold**

One of the most important settings in HAllA is the expected false negative rate (FNR) for block associations (`--fnr_thresh`). The default setting of this parameter is 0.2, meaning that a block of associations will be accepted if at least 80% of its component pairwise associations are statistically significant (thus treating the remaining 0-20% of non-significant associations in the block as probable false negatives).

The fact that these negative associations are clustered among otherwise significantly associated features from their respective datasets boosts our confidence that they too are associated (a form of prediction based on "guilt-by-association" logic). A modest expected false negative rates thus serves to improve HAllA's sensitivity without compromising specificity (excess false positives).

Let's try a HAllA run on the synthetic data after increasing the FNR threshold to 0.3:

```
halla -x X_16_100.txt -y Y_16_100.txt \
  -o synthetic_output_fnr_thresh_30_percent \
  -m spearman --fnr_thresh 0.3
```

Then rebuild the HAllAgram for the modified run:

```
hallagram \
  -i synthetic_output_fnr_thresh_30_percent \
  --cbar_label 'Pairwise Spearman' \
  --x_dataset_label X \
  --y_dataset_label Y \
  --block_border_width 2
```

Which looks like:

![hallagram_synthdataFNR30.png](https://raw.githubusercontent.com/biobakery/biobakery/master/images/4labels.png)

----
- **Compare this hallagram to the one generated using the default FNR threshold of 0.2 (`synthetic_output/hallagram.png`). What has changed?**
----

### **Using non-default similarity measures**

HAllA uses robust similarity measures to build hierarchical clusters within datasets and to find associations between datasets. By default, HAllA uses Spearman correlation for purely continuous datasets and Normalized Mutual Information (NMI) for datasets containing categorical variables. You can use the `-m` flag to manually specify a similarity measure for a given HAllA run.

Let's try a HAllA run on the synthetic data using [mutual information](https://en.wikipedia.org/wiki/Mutual_information) as an alternative to Spearman correlation for quantifying association strength.

```
halla -x X_16_100.txt -y Y_16_100.txt \
  -o synthetic_output_mi \
  -m mi
```

----
- **What has changed in the `all_associations` or `sig_clusters.txt` output files?**
----

### **Multiple hypothesis testing control**

HAllA performs many statistical tests when initially constructing the all-against-all similarity matrix. These must be subjected to some form of multiple hypothesis testing correction to avoid reporting large numbers of false positive associations. By default, HAllA follows a false discovery rate (FDR) control approach using the Benjamini-Hochberg (BH) method. Other approaches and methods available in Python's [statsmodels](https://www.statsmodels.org/dev/generated/statsmodels.stats.multitest.multipletests.html) module can also be used in HAllA. 

Let's try a HAllA run on the synthetic data using the Bonferroni method for family-wise error rate control:

```
halla -x X_16_100.txt -y Y_16_100.txt \
  -o synthetic_output_bonferroni \
  -m spearman \
  --fdr_method bonferroni
```

----
- **What has changed in the `all_associations` or `sig_clusters.txt` output files this time?**
----

### **Using HAllA for pairwise association testing**

HAllA uses a hierarchical approach for block association discovery on top of its baseline all-against-all (AllA) association matrix. To skip the block association step, you can run HAllA with the `--alla` flag. This is just a shorthand way for running all individual association (Spearman/NMI/etc.) tests. Let's try this approach on the synthetic data:

```
halla -x X_16_100.txt -y Y_16_100.txt \
  -o synthetic_output_alla \
  -m spearman \
  --alla
```

----
- **One more time, wat changed in the `all_associations` or `sig_clusters.txt` files?**
----

## **Synthetic data experiments**

In this section, we'll use another HAllA utility, `halladata`, to generate synthetic datasets with pre-defined feature- and block-association structure. We will then attempt to recover those associations using HAllA with different settings.

### **Forcing continuous association**

The following command generates a pair of datasets with 32 mixed (categorical and continuous) features "measured" over 100 samples. Continuous features are sampled uniformly and categorical features are balanced.

```
halladata -n 100 -xf 32 -yf 32 -a mixed -o halla_data_f32_n100_mixed
```

Try analyzing these data by forcing HAllA to use Spearman correlation:

```
halla \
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
halla \
  -x halla_data_f32_n100_mixed/X_mixed_32_100.txt \
  -y halla_data_f32_n100_mixed/Y_mixed_32_100.txt \
  -o halla_output_f32_n100_nmi \
  -m nmi
```

### **Forcing categorical association**

Let's now generate synthetic continuous data with linear relationships both between and within datasets to see how Spearman correlation versus NMI compare in their ability to recover the associations.

```
halladata -n 50 -xf 32 -yf 32 -a line --o halla_data_f32_n50_line
```

Run HAllA with the default similarity metric (Spearman, as all data are continuous):

```
halla \
  -x halla_data_f32_n50_line/X_line_32_50.txt \
  -y halla_data_f32_n50_line/Y_line_32_50.txt \
  -o halla_output_f32_n50_line_spearman \
  -m spearman
```

Then build a HAllAgram:

```
hallagram \
  -i halla_output_f32_n50_line_spearman \
  --cbar_label 'Pairwise Spearman' \
  --x_dataset_label X --y_dataset_label Y \
  --block_border_width 2
```

Now repeat these two steps using NMI as a similarity measure (which will implicitly discretize our simulated continuous features):

```
halla \
  -x halla_data_f32_n50_line/X_line_32_50.txt \
  -y halla_data_f32_n50_line/Y_line_32_50.txt \
  -o halla_output_f32_n50_line_nmi \
  -m nmi
    
hallagram \
  -i halla_output_f32_n50_line_nmi \
  --cbar_label 'Pairwise NMI' \
  --x_dataset_label X \
  --y_dataset_label Y \
  --block_border_width 2
```

----
- **How do the two runs' HAllAgrams differ? What causes these differences?**
----
