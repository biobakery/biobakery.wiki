<h1>MACARRoN Tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks to p**R**ioritize **N**ovel bioactives) is a computational workflow for the systematic analysis and prioritization of potentially bioactive small molecules from microbial community metabolomes. MACARRoN uses covariance between metabolic features to associate several thousand unknown metabolic features in untargeted metabolomics datasets with annotated metabolites (standards) and transfer biological or functional annotations to the unknowns. Further, for each feature, quantitative indicators of bioactivity such as abundance relative to a covarying annotated metabolite (AVA) and effect-size and q-value of association with a phenotype (or exposure or environmental condition) are evaluated. A combined rank from these indicators of bioactivity is used to prioritize metabolic features. MACARRoN is available as a Bioconductor package called [Macarron](https://bioconductor.org/packages/release/bioc/html/Macarron.html) and can be run via both R and command line.
* For more information about the method and its associated publication, visit the [summary page](https://huttenhower.sph.harvard.edu/macarron/) and read the [MACARRoN User Manual](https://github.com/biobakery/MACARRoN).

* If you use this tool please cite: Amrisha Bhosle, Sena Bae, Yancong Zhang, Eunyoung Chun, Julian Avila-Pacheco, Ludwig Geistlinger, Jonathan Glickman, Monica Michaud, Levi Waldron, Clary Clish, Ramnik J. Xavier, Hera Vlamakis, Eric A. Franzosa, Wendy S. Garrett*, Curtis Huttenhower*. **Identifying Novel Bioactive Metabolites in Inflammatory Bowel Disease**. _In preparation (2022)_

* Please direct your questions about the tool to the [MACARRoN forum](https://forum.biobakery.org/c/microbial-community-profiling/macarron/37).

---

<h2>Contents</h2>

<!-- TOC -->
- [1. Overview](#1-overview)
- [2. Setup](#2-setup)  
  - [2.1 Requirements](#21-requirements)  
  - [2.2 Installation with Bioconductor](#22-installation-with-bioconductor)  
- [3. Prioritizing bioactive metabolites](#3-prioritizing-bioactive-metabolites)
  - [3.1 Macarron input files](#31-macarron-input-files)  
  - [3.2 Running Macarron](#32-running-macarron)
  - [3.3 Macarron output files](#33-macarron-output-files)
      - [3.3.1 Prioritized bioactives](#331-prioritized-bioactives)
      - [3.3.2 Intermediate and accessory files](#332-intermediate-and-accessory-files)
- [4. Visualizing bioactives](#4-visualizing-bioactives)
- [5. Advanced topics](#5-advanced-topics)
  - [5.1 Generating the taxonomy input file](#51-generating-the-taxonomy-input-file)
  - [5.2 Choosing the prevalence threshold](#52-choosing-the-prevalence-threshold)
  - [5.3 Differential abundance analysis](#53-differential-abundance-analysis)



-----

<h2>1. Overview</h2>

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_overview.png" height="871" width="750">

-----

## 2. Setup

### 2.1 Requirements 
* [R (>= 4.2.0)](https://cran.r-project.org/doc/manuals/r-release/R-admin.html)
* Required CRAN libraries: `WGCNA`, `dynamicTreeCut`, `ff`, `plyr`, `stats`, `psych`, `data.table`, `xml2`, `RCurl`, `RJSONIO`, `logging`, `optparse`
* Required BioConductor libraries: `SummarizedExperiment`, `BiocParallel`, `DelayedArray`, `Maaslin2` 

### 2.2 Installation with Bioconductor
Once you have the correct R and Bioconductor version, you can install Macarron with Bioconductor:

```{r, eval=FALSE}
if(!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("Macarron")
```

## 3. Prioritizing bioactive metabolites

### 3.1 Macarron input files
Macarron needs 4 comma-delimited i.e. CSV inputs: (1) metabolic features abundances, (2) metabolic features annotations, (3) sample metadata, and (4) chemical taxonomy. The formatting requirements described below are necessary for successful execution of Macarron.

1. **Metabolic features abundances table**
    * Metabolic features must be in rows and samples in columns. 
    * First column identifies features; can be indices. Macarron will assign feature names "F1" to "Fn" where n is the total number of features in the abundance and annotation files.
    * Missing data (NA cells) are allowed.
2. **Metabolic features annotation table**
    * Must contain features in rows and annotations in columns.
    * First column must identify features.
    * Second column must contain either HMDB ID or PubChem Compound Identifier (CID) e.g. HMDB0304632 or 24749 for glucose. These will be available only for a small fraction of features in untargeted metabolomes resulting in several empty cells.
    * Third column must contain the name of the metabolite.
    * Fourth column must contain a continuous chemical property such as m/z or RT or shift/ppm.
    * Other compound metadata can be listed column 5 onwards.
3. **Sample metadata table**
    * Must contain samples in rows and metadata in columns.
    * First column must identify samples.
    * Second column must contain categorical metadata relevant to prioritization such as phenotypes, exposures or environments.
4. **Chemical taxonomy table**
    * First column must contain the HMDB ID or PubChem CID. IDs must be consistent between annotation and taxonomy tables.
    * Second and third columns must contain chemical subclass and class of the respective metabolite.
    * If you do not have this file, please see instructions under Advanced Topics on how to generate this file using the annotation table and MACARRoN utility `decorate_ID`.

***

In this tutorial, we will be using a subset of the [PRISM](https://pubmed.ncbi.nlm.nih.gov/30531976/) stool metabolomes of Crohn's disease (inflammatory bowel disorder; IBD) patients and healthy controls to identify metabolic features with potential bioactivity in IBD. The demo input files  can be found in the `inst/extdata` folder of the Macarron source. The files can also be downloaded from the links given below:

- Metabolic feature abundance file: [demo_abundances.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_abundances.csv)
- Metabolic feature annotation file: [demo_annotations.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_annotations.csv)
- Sample metadata file: [demo_metadata.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_metadata.csv)
- Chemical taxonomy file: [demo_taxonomy.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_taxonomy.csv)

If you are running this tutorial as part of a workshop, the input files are already loaded into VM at `~/Tutorials/macarron/input/`. You can view the input CSV files with Excel or Libre Office Calc (in VM). Let's take a closer look at each of these files. First, to enter the correct folder and then to view all input files, enter:
```
cd ~/Tutorials/macarron/
ls input
```

1. The metabolic features abundances table contains the median-normalized, mass-spectrometric intensities for 900 metabolic features in 102 IBD (case) and healthy (control) gut metabolomes (i.e. samples). Sample names are used as column headers and the first column identifies the 900 features. To view this file from the terminal, enter
```
column -t -s "," input/demo_abundances.csv | less -S
```
Output:
```
"Feature"  "P7122"   "P7147"   "P7150"   "P7153"   "P7184"    "P7238"   "P7406"   "P7408"   "P7421" 
"1"        1680      56        NA        13500     NA         83515     224115    14418     12559   
"2"        17416048  81563     2544079   2384208   22636      14071918  52818     5017602   7415892 
"3"        3076251   13064     570299    389248    3642       3043520   46207     1112648   1750064 
"4"        7612298   19975373  9692260   1503552   1290966    271435    32024     3663665   311265  
"5"        4079264   7050575   4364569   1238865   1113435    307882    24412     2434061   291352  
"6"        11063     12564     8421      6771      724        NA        NA        17537     12855   
"7"        1455      14866     11400     8878      9206       NA        6178      471       263     
"8"        473       1535      1145      2129      1538       NA        875       1111      1259    
```
Note: Use arrow keys to navigate and `q` to quit

2. The metabolic feature annotations table has the same number of rows and column 1 as the abundances table. For a small subset of the features which have been identified through m/z comparisons with a library of chemical standards, the HMDB ID and metabolite name are available. The LC-MS chromatographic column (Method) used to separate the sample, retention time (RT) and mass-to-charge ratio (mz) are available for all features.
```
column -t -s "," input/demo_annotations.csv | less -S
```
Output:
```
"Feature"  "HMDB_ID"      "Metabolite"                 "mz"       "RT"   "Method"
1          "HMDB0000874"  "tauroursodeoxycholic acid"  498.2898   7.26   "C18-neg"
2          "HMDB0000251"  "taurine"                    124.0072   3.72   "HILIC-neg"
3          "HMDB0000251"  "taurine"                    126.0218   6.1    "HILIC-pos"
4          "HMDB0000921"  "cholestenone"               385.3465   7      "C8-pos"
5          "HMDB0000921"  "cholestenone"               407.3285   7      "C8-pos"
6          ""             ""                           261.0614   7      "HILIC-neg"
7          ""             ""                           651.5886   9.98   "C8-pos"
8          ""             ""                           225.1479   1.77   "HILIC-pos"
```
Let us see how many metabolic features have been found via the different LC-MS chromatographic columns.
```
cut -d"," -f6 input/demo_annotations.csv | grep -v "Method" | sort | uniq -c
```
which yields:
```
 215 "C18-neg"
 253 "C8-pos"
 184 "HILIC-neg"
 248 "HILIC-pos"
```

3. The sample metadata file contains categorical metadata describing the diagnosis (i.e. phenotype) of the stool metabolome donor i.e. either "Control" (for healthy) or "IBD" (for Crohn's disease) in the second column per formatting requirements. Other relevant metadata such as age and antibiotics use are also provided.
```
column -t -s "," input/demo_metadata.csv | less -S
```
Output:
```
"sample"  "diagnosis"  "age"  "antibiotics"
"P7122"   "IBD"        38     "No"
"P7147"   "IBD"        50     "No"
"P7150"   "IBD"        41     "No"
"P7153"   "IBD"        51     "No"
"P7184"   "IBD"        68     "No"
"P7238"   "IBD"        67     "Yes"
"P7406"   "IBD"        59     "No"
```
Let us see how many IBD patients and heathy controls we have in this study. 
```
cut -d"," -f2 input/demo_metadata.csv | grep -v "diagnosis" | sort | uniq -c 
```
which yields:
```
  34 "Control"
  68 "IBD"
```

4. The chemical taxonomy file contains the sub class and the class for each of the unique HMDB IDs in the annotation file. 
```
column -t -s "," input/demo_taxonomy.csv | less -S
```
Output:
```
"HMDB_ID"      "Sub_Class"                             "Class"
"HMDB0000874"  "Bile acid alcohols and derivatives"    "Steroids and steroid derivatives"
"HMDB0000251"  "Organosulfonic acids and derivatives"  "Organic sulfonic acids and derivatives"
"HMDB0000921"  "Cholestane steroids"                   "Steroids and steroid derivatives"
"HMDB0002121"  "Terpene lactones"                      "Prenol lipids"
"HMDB0013325"  "Fatty acid esters"                     "Fatty Acyls"
"HMDB0008036"  "Glycerophosphocholines"                "Glycerophospholipids"
"HMDB0000908"  "Cholestane steroids"                   "Steroids and steroid derivatives"
```

***
* Which is the largest metabolic feature? Which is the smallest?
* How many of the metabolic features have been annotated?
* What is the most common class of metabolites? 
* How many sample donors were taking antibiotics? What's unique about them?
*** 

### 3.2 Running Macarron ###
We will now apply Macarron to the aforementioned PRISM metabolomes to prioritize IBD-associated bioactive metabolites using the demo input files. The order in which the inputs have to be provided and additional options can be seen with: 
```
Rscript MacarronCMD.R --help
```
If not on the VM, please provide the full path to the Macarron executable.

Output:
```
Usage: MacarronCMD.R [Inputs]
 <feature_abundances.csv>
 <feature_annotations.csv>
 <sample_metadata.csv>
 <chemical_taxonomy.csv> 
```
In the command prompt, enter:
```
Rscript MacarronCMD.R input/demo_abundances.csv \
input/demo_annotations.csv \
input/demo_metadata.csv \
input/demo_taxonomy.csv
```
If not on the VM, please provide the full path to the Macarron executable and the demo input files.

- When Macarron is running successfully, you will see:
```
INFO::Creating output folder
INFO::Writing function arguments to log file
INFO::Samples with both metabolic features and metadata: 102
INFO::Total number of metabolic features: 900
INFO::Summarized Experiment created
INFO::Metabolic features that passed prevalence threshold: 869
```
- When running via the command line, Macarron is a systematic single function workflow which performs the following steps serially:
   - Prevalence filtering: Selects features that are prevalent in at least one of the phenotypes or conditions of interest.
   - Guilt-by-association: Assigns features to modules based on pairwise correlation in abundances across samples.
   - Evaluation of bioactivity: Evaluates quantitative indicators of bioactivity which include abundance relative to co-clustered standard metabolite (AVA), and effect-size and q-value of differential abundance.
   - Prioritization: Integrates ranks from the aforementioned indicators of bioactivity into a meta-rank and prioritizes features as potential bioactive metabolites based on the meta-rank. 

**Notes:**
* By default, Macarron will create a folder called `Macarron_output` in which all files generated by Macarron will be stored. The name of the output folder can be changed with the `--output` option.
* The `Macarron.log` file in the output folder will record the parameter settings and the steps carried out during the analysis.
* The workflow runs with default settings which are expected to work for most datasets. If you need to modify the default settings e.g. the prevalence threshold or the reference categorical variable for differential abundance analysis, please see **Advanced Topics** for instructions on the same.

### 3.3 Macarron output files
If you are running this tutorial on the VM, pre-run output is stored in `~/Tutorials/macarron/demo_output/`. 
#### 3.3.1 Prioritized bioactives
Two main output files are provided to the user.
1. **`prioritized_metabolites_all.csv`**: This file contains the complete list of potential bioactive metabolites associated with case phenotypes (IBD in this example) ordered by priority score where 1 represents highest priority. 
```
column -t -s "," Macarron_output/prioritized_metabolites_all.csv | less -S
```
Output:
```
"Feature_index"  "HMDB_ID"      "Metabolite"                 "mz"       "Priority_score"  "Status"           "Module"  "Anchor"                     "Related_classes"                         "Covaries_with_standard"  "AVA"    "qvalue"              "effect_size"  "RT"   "Method"
"829"            ""             ""                           795.699    1                 "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       40.4382  3.47689090224283e-07  12.4852        7.49   "C8-pos"
"380"            ""             ""                           401.378    0.9988            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       2.9028   3.47689090224283e-07  10.3464        7.5    "C8-pos"
"257"            ""             ""                           773.7169   0.9977            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       15.7132  8.79853106959839e-07  11.5196        7.5    "C8-pos"
"197"            ""             ""                           441.3705   0.9965            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       1.2267   3.47689090224283e-07  9.351          7.5    "C8-pos"
"93"             ""             ""                           401.3779   0.9954            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       1.1977   4.32789652942172e-07  9.5287         8.58   "C8-pos"
"623"            ""             ""                           427.3549   0.9942            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       2.4931   8.7755193308939e-07   9.0981         7.5    "C8-pos"
"15"             ""             ""                           371.3583   0.9931            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       0.9775   5.0047257375422e-07   9.3572         7.5    "C8-pos"
"875"            "HMDB0000908"  "5alpha-Cholestanol"         371.3656   0.9919            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       1        3.09981456651594e-06  8.3768         1.69   "HILIC-pos"
"420"            ""             ""                           389.3688   0.9908            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       1.569    7.19582524474529e-06  7.3144         7.5    "C8-pos"
"710"            ""             ""                           851.7614   0.9896            "depleted in IBD"  9         ""                           ""                                        "0"                       0.5514   8.7755193308939e-07   11.2965        8.02   "C8-pos"
"394"            ""             ""                           404.3889   0.9885            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       11.1613  0.000122289579678283  7.7957         7.5    "C8-pos"
"806"            ""             ""                           243.2107   0.9873            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       0.5184   5.65927947106562e-07  9.0136         7.5    "C8-pos"
"330"            ""             ""                           425.3181   0.9862            "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       0.5718   8.79853106959839e-07  8.2735         7.49   "C8-pos"
"381"            ""             ""                           369.3517   0.985             "depleted in IBD"  16        "5alpha-Cholestanol"         "Steroids and steroid derivatives"        "1"                       24.9208  1.35413294278085e-05  5.6839         7.5    "C8-pos"
```                
Let us see what information this file has about the prioritized bioactive metabolites:
```
head -1 Macarron_output/prioritized_metabolites_all.csv | tr ',' '\n'
```
which yields:
```
"Feature_index"
"HMDB_ID"
"Metabolite"
"mz"
"Priority_score"
"Status"
"Module"
"Anchor"
"Related_classes"
"Covaries_with_standard"
"AVA"
"qvalue"
"effect_size"
"RT"
"Method"
```

The columns are:
* Feature_index: lists the identifier of the metabolic feature found in column 1 of abundance and annotation tables. In this example, it was serial numbers.
* HMDB_ID and Metabolite: Public database identifier and metabolite name from columns 2 and 3 of the annotation table.
* mz: The continuous numerical chemical property from column 4 of the annotation table.
* Priority_score: Priority score where 1 indicates most prioritized. Rank percentile is derived from the meta-rank of AVA, q-value and effect size.
* Status: Direction of perturbation (differential abundance) in IBD (phenotype of interest) compared to Control (reference phenotype).
* Module: ID of the covariance module a metabolic feature is a member of. Module = 0 indicates a singleton i.e., a metabolic feature that is not assigned to any module.
* Anchor: Metabolic feature that has the highest abundance in any phenotype (IBD or Control) e.g. 5alpha-Cholestanol had the highest abundance among all metabolic features in module 16. In modules containing both annotated (standard) and unannotated features, anchor is the most abundant annotated feature. If a metabolic feature is the only annotated one in its module, it automatically becomes the anchor. In modules containing all unannotated features, the one with the highest abundance is chosen as the anchor. This column helps in functional characterization or hypothesis generation.
* Related_classes: Chemical taxonomy of the annotated features that covary with a metabolic feature e.g. feature 829 covaries with metabolites that are steroids or their derivatives. This column also helps in functional characterization or hypothesis generation.
* Covaries_with_standard: 1 (yes) and 0 (no). Column specifies if the metabolic feature covaries with at least one annotated (standard) metabolite.
* AVA: Abundance versus anchor which is a ratio of the highest abundance (in any phenotype) of a metabolic feature and highest abundance of the covarying anchor. Naturally, the AVA of an anchor is 1.
* qvalue and effect size: Estimated from the multivariate linear model (in this example: feature ~ diagnosis + age + antibiotics) using [MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin).
* Remaining columns from the annotation table are appended.

2. **`highly_prioritized_per_module_in_IBD.csv`**:
---------------------------------------------------------------------------

**Interpretation of results**

Typically, based on the size of the dataset i.e. total number of features, it is recommended to consider a small percentage (5-10%) of top-ranked metabolites as candidates for further characterization. The functional or biological significance of a prioritized metabolite can be predicted using the columns in the file e.g. F829 is significantly depleted in IBD patients as compared to healthy individuals and co-clusters with 5-alpha-Cholestanol which means their abundances are correlated. 

* The annotated compounds in module 6 are cholestane steroids. What does that say about F829? 
* How will you find out if F829 is biochemically related to 5-alpha-Cholestanol?
* Which columns in this file can be used to say that the metabolic features in a module could be chemically similar?
---------------------------------------------------------------------------


#### 3.3.2 Intermediate and accessory files
MACARRoN provides the use intermediate files to help understand the results better. Enter `ls MACARRoN_output` to view all files in the output folder. These include:
1. **`measures_of_success_by_MMS`**: Covariation (of metabolites) likely indicates a similar source and trajectory in the ecosystem. To transfer biologically and functionally meaningful annotations to unannotated features, MACARRoN clusters features based on covarying abundances (correlated using `WGCNA::bicor`) into modules. This is based on a [previous study](https://pubmed.ncbi.nlm.nih.gov/30531976/) which found that covarying metabolites are 15x more likely to belong to the same chemical class. MACARRoN uses the `Minimal Module Size (MMS)` as a tunable parameter to optimize modules based on 9 `measures of success`. To view this file, enter:
```
column -t -s "," MACARRoN_output/measures_of_success_by_MMS.csv | less -S
```
Output:
```
"MMS"  "total modules"  "singletons"  "% annotated modules"  "% characterizable features"  "% successful classifications"  "Max classes/module"  "90p classes/module"  "Max subclasses/module"  "90p subclasses/module"
5      71               8             7.04                   8.86                          100                             1                     0                     1                        0
10     30               8             16.67                  12.08                         100                             1                     1                     1                        1
15     21               8             23.81                  16.23                         100                             1                     1                     1                        1
20     14               33            35.71                  19.33                         100                             1                     1                     1                        1
25     13               33            38.46                  19.33                         100                             1                     1                     1                        1
30     11               35            36.36                  30.03                         100                             2                     1                     2                        1
```
Here, we can see how measures of success vary at different MMS:
- Columns 2 and 3 show the `total number of modules` and unassigned features (`singletons`) respectively, at each MMS. 
- Column 4 (`% annotated modules`) shows how many modules had at least one annotated metabolite and column 5 (% characterizable features), how many features these annotated modules contain. 
- Column 6 (`% successful classifications`) is a "sanity-check" measure of success which shows in how many instances were replicate features of an annotated metabolite assigned to the same module. 
- Columns 7-10 show the `maximum and 90th percentile chemical classes and subclasses per module`, which collectively control for functional heterogeneity of the modules. 

In the absence of a user-provided MMS, MACARRoN picks the first MMS at which
- \>= 25 % modules are annotated (i.e. contain at least one annotated metabolite) and contain >= 15% characterizable metabolic features (i.e. features in modules containing annotated metabolites)
- \>= 80% successfully classified annotated metabolites. 

However, the user can inspect this file to provide an MMS of their choice using the `--min_module_size` option in MACARRoN. Note: You will be able to follow the module assignments of the metabolic features which passed the prevalence threshold in the terminal output as well as in the log file.

***
* Why must we care about functional heterogeneity of the modules?
* Why is "number of singletons" a measure of success for module evaluation?
***

2. **`Maaslin2_results`**: A folder containing the MaAsLin2 differential abundance analysis results which include
* `all_results.tsv`: coef, std.err, p-value and q-value of all metabolic features estimated from the linear model
* `significant_results.tsv`: subset of `all_results.tsv` containing only the significant features
* `residual.rds`: residuals from the linear model
* `maaslin2.log`: log file


3. **`metabolites_IBD_properties.csv`**: file containing the abundance relative to most abundant metabolite in the same module (relative abundance), differential abundance q-value and effect size for each metabolic feature which are used to calculate its final rank. Features are according to rank.
```
column -t -s "," MACARRoN_output/metabolites_IBD_properties.csv | less -S
```
Output:
```
"metabolic_feature"  "module"  "HMDB_ID"      "relative_abundance"  "effect_size"  "q-value"   "perturbation"     "rank"
"F829"               "7"       ""             "40.44"               "12.49"        "3.48e-07"  "depleted in IBD"  "1"
"F710"               "7"       ""             "19.46"               "11.3"         "8.78e-07"  "depleted in IBD"  "2"
"F257"               "7"       ""             "15.71"               "11.52"        "8.8e-07"   "depleted in IBD"  "3"
"F380"               "7"       ""             "2.9"                 "10.35"        "3.48e-07"  "depleted in IBD"  "4"
"F584"               "7"       ""             "1.06"                "9.84"         "2.83e-07"  "depleted in IBD"  "5"
"F197"               "7"       ""             "1.23"                "9.35"         "3.48e-07"  "depleted in IBD"  "6"
"F93"                "7"       ""             "1.2"                 "9.53"         "4.33e-07"  "depleted in IBD"  "7"
"F623"               "7"       ""             "2.49"                "9.1"          "8.78e-07"  "depleted in IBD"  "8"
"F80"                "7"       ""             "3.52"                "9.17"         "1.61e-06"  "depleted in IBD"  "9"
"F696"               "7"       ""             "1.59"                "8.93"         "8.8e-07"   "depleted in IBD"  "10"
```

4. **`summarized_input.csv`**: accessory input; for **`macaHeatMap.R`**- the MACARRoN utility for visualizing top-ranked bioactives described below.



## 4. Visualizing bioactives
The MACARRoN utility `macaHeatMap.R` can be used to generate a heatmap of abundances of prioritized features. Annotations such as perturbation status, module ID and rank are added. To see options, enter:
```
macaHeatMap.R --help
```
Output:
```
Usage: macaHeatMap.R [Inputs]  <summarized_input.csv>  <prioritized_features.csv>
Options:
	-h, --help
		Show this help message and exit

	-p TOP_PERCENT, --top_percent=TOP_PERCENT
		Top-ranked p percent features to be shown [Default: 10]

	-a FEATURE_ANNOTATION, --feature_annotation=FEATURE_ANNOTATION
		Annotation to be added to features [Default: NULL]
```
Let us run this for the set of "characterizable bioactives" prioritized for IBD. We will add an extra annotation which is the name of the metabolite present in a column titled "Metabolite" in the `characterizable_bioactives_IBD.csv`. The output will be stored in `prioritized_features_heatmap.pdf` in the current directory. **Before** you run this command check which directory you are currently in by running `pwd`. If you doing this tutorial as part of a workshop, you should be in the directory `~/Tutorials/macarron/`. If you are doing this on your local computer you should run this command from the directory you ran the `MACARRoN.R` command from. 
```
macaHeatMap.R MACARRoN_output/summarized_input.csv MACARRoN_output/characterizable_bioactives_IBD.csv -a "Metabolite"
```
Output:

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_prioritized_features_heatmap.png" height="800" width="800">

***
* How will you display the mass of each metabolite feature in this heatmap?
* Most top-ranked bioactive metabolites are depleted in IBD. What does that say about the IBD microbiome?
***

## 5. Advanced topics
### 5.1 Generating the taxonomy input file
MACARRoN uses chemical taxonomy of annotated metabolites to estimate the functional heterogeneity of modules. As described above, the chemical taxonomy input file must contain the sub-class (wherever available) and the class of a metabolite for which a public database identifier such as PubChem CID or HMDB ID is present in the second column of the annotation input file. If you have either the HMDB ID or the PubChem CID in the annotation input file, you can use `decorateID.R`, a utility script to generate the taxonomy input file. `decorateID.R` requires only the annotation input file as a positional argument. To generate the taxonomy input file, enter
```
decorateID.R input/demo_annotations.csv
```

Use `ls -ltr` to see the newly created taxonomy file- `HMDB_ID_taxonomy.csv` in your current directory. The header of the second column of the annotation input file i.e. `demo_annotations.csv` which in this case is `HMDB_ID` will be used to name the output taxonomy file. 

**Note**: MACARRoN currently supports only HMDB ID and PubChem CID as inputs for creating the taxonomy file. Users that do not have an HMDB ID or a PubChem CID available for the annotated metabolites in their dataset may use [ClassyFire](http://classyfire.wishartlab.com/) to obtain taxonomy information. Select `Query type` as "Chemical" or "IUPAC Name" and proceed with SMILES, InChI or IUPAC name as inputs. 

### 5.2 Choosing the prevalence threshold
MACARRoN filters out metabolic features that are not prevalent in the dataset. The default prevalence threshold is 0.7 which means features that are observed in 70% samples of at least one phenotype or condition in the metadata variable (default: second column of the metadata input file) will be considered for further analyses. For example, in this demo, metabolic features that were "seen" in 70% IBD or 70% Control samples were retained. If you wish to use another column from the metadata input file that has _categorical variables_ identifying phenotypes or conditions or groups of samples, use the `--metadata_variable` option followed by the name of that column to set it e.g `--metadata_variable "antibiotics"`.

The `--min_prevalence` option allows users to choose a prevalence threshold suitable for their dataset. For _richer_ metabolomes such as the stool metabolome, a higher prevalence threshold such as 0.7 may be used. For metabolomes with lower chemical diversity and abundance i.e. soil or water, a lower threshold is recommended to ensure the retention of sufficient number of metabolic features for prioritization. It is also a good idea to examine the prevalence of the annotated metabolites in their dataset before selecting the prevalence threshold.

### 5.3 Differential abundance analysis
MACARRoN uses differential abundance in a phenotype or condition to quantify the ecological relevance of a metabolic feature. q-value of differential abundance is calculated using [MaAsLin2](https://github.com/biobakery/biobakery/wiki/maaslin2) whereas effect-size is calculated as the difference in the means of log2 transformed abundances in case and control conditions. The default options that can be changed per user requirements are described below.
* **Metadata variable**: By default, MACARRoN will use the second column of the metadata input file to identify the conditions in the dataset e.g. in this demo (where the goal was to find IBD-associated bioactives), the second column i.e. "diagnosis" with the conditions were "IBD" and "Control" is used. As described above, if you wish to use another column that has _categorical variables_ identifying phenotypes or conditions or groups of samples, use the `--metadata_variable` option followed by the name of that column to set it. 
* **Reference condition**: It is important to let MACARRoN know the reference or control condition in the metadata variable. In this demo, the control condition was "Control" and case was "IBD". By default, MACARRoN will set the first category alphabetically as the reference, which happens to be "Control" in this case. To specify the reference category which is not alphabetically first in your dataset, use the `--control_condition` option e.g. `--control_condition "Control"`. If you need to specify additional references across metadata, use the MaAsLin2 parameter, `--reference`. See the [MaAsLin2](https://github.com/biobakery/biobakery/wiki/maaslin2) tutorial for details. Or, add an "A_" before your reference category so that it will picked automatically!
* **Fixed effects** (MaAsLin2 parameter): MACARRoN runs a multi-variable regression model to test whether a metabolic feature is significantly perturbed in the case condition. By default, MACARRoN will use all columns in the metadata input file as regressors. You can see in the `maaslin2.log` file in the output folder (under Maaslin2 results) that the equation for the model for this demo was `expr ~ diagnosis + age + antibiotics`. This can be changed with the `--fixed_effects` option e.g. `--fixed_effects "diagnosis,age"`.
* Additional MaAsLin2 options and notes:
    * Random effects can be set with `--random_effects`.
    * Number of cores used by MaAsLin2 can be set with `--cores`.
    * By default, abundance data will be log2 transformed before q-value and effect size calculations.
    * By default, the analysis method is LM. 
    * For more information on other parameters used by MaAsLin2, see the `maaslin2.log` file.
