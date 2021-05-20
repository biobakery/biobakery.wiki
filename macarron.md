<h1>MACARRoN Tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks for p**R**ediction of **N**ovel bioactives) is a method for the systematic analysis and prioritization of potentially bioactive small molecules from microbiome-associated metabolomes. It leverages guilt-by-association (covariance with an annotated metabolite) to transfer biological or functional annotations to several thousand unknown metabolic features in untargeted metabolomics datasets. Additionally, for each feature, indicators of bioactivity such as ecological relevance (abundance relative to a covarying annotated metabolite) and association with a phenotype or environmental condition (effect size and q-value of differential abundance) are also quantitatively evaluated. MACARRoN integrates scores from the aforementioned indicators of bioactivity into a meta-rank and based on the meta-rank, prioritizes metabolic features as potential bioactives. 

* **For more information about the method and its associated publication, visit the [summary page](https://huttenhower.sph.harvard.edu/macarron/) and read the [MACARRoN User Manual](https://github.com/biobakery/MACARRoN).** 

* **If you use this tool please cite**: Bhosle A, Bae S, Zhang Y, Chun E, Avila-Pacheco J, Geistlinger L, Waldron L, Clish C, Xavier R, Vlamakis H, Franzosa EA, Garrett WS*, Huttenhower C*. **Identifying Novel Bioactive Metabolites in Inflammatory Bowel Disease**. _In preparation_ (2021)

* **Please direct your questions about the tool to the** [**MACARRoN** forum](https://forum.biobakery.org/c/microbial-community-profiling/macarron/37).

---

<h2>Contents</h2>

<!-- TOC -->
- [1. Overview](#1-overview)
- [2. Setup](#2-setup)  
  - [2.1 Requirements](#21-requirements)  
  - [2.2 Installation](#22-installation)  
- [3. Prioritizing bioactive metabolites](#3-prioritizing-bioactive-metabolites)
  - [3.1 MACARRoN input files](#31-macarron-input-files)  
  - [3.2 Running MACARRoN](#32-running-macarron)
  - [3.3 MACARRoN output files](#33-macarron-output-files)
      - [3.3.1 Prioritized bioactives](#331-prioritized-bioactives)
      - [3.3.2 Intermediate and accessory files](#332-intermediate-and-accessory-files)
- [4. Visualizing bioactives](#4-visualizing-bioactives)
- [5. Advanced topics](#5-advanced-topics)
  - [5.1 Generating the taxonomy input file](#51-generating-the-taxonomy-input-file)
  - [5.2 Choosing the prevalence threshold](#52-choosing-the-prevalence-threshold)
  - [5.3 Differential abundance analysis](#53-differential-abundance-analysis)



-----

<h2>1. Overview</h2>

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_worklfow.png" height="871" width="750">

-----

## 2. Setup

### 2.1 Requirements 
**MACARRoN** is an R package that can be run as a set of R functions or via the command line. It depends on multiple libraries:
* Required CRAN libraries include: `optparse` ,`logging` , `data.table` , `WGCNA`, `ff` , `ffbase` , `dynamicTreeCut` , `plyr` , `psych` , `ggplot2`, `circlize`, `grDevices`, `xml2`, `RCurl`, and `RJSONIO`.
* Required BioConductor libraries include: `SummarizedExperiment`, `BiocParallel`, `DelayedArray`, `Maaslin2` and `ComplexHeatmap`.

### 2.2 Installation
#### With Bioconductor ####

Once you have the correct R and Bioconductor version, you can install MACARRoN with Bioconductor:

```{r, eval=FALSE}
if(!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("MACARRoN")
```

#### With Docker #####
_coming soon_



## 3. Prioritizing bioactive metabolites

### 3.1 MACARRoN input files
MACARRoN needs four input comma-delimited i.e. CSV files: (1) metabolic features abundances, (2) metabolic features annotations, (3) chemical taxonomy file, and (4) sample metadata . The formatting requirements described below are necessary for successful execution of MACARRoN.

1. **Metabolic features abundances file**
    * Metabolic features must be in rows and samples in columns. 
    * First column identifies features; can be indices. MACARRoN will assign feature names "F1" to "Fn" where n is the total number of features in the abundance and annotation files.
    * Missing data, (NA cells), are allowed.
2. **Metabolic features annotations** and 3. **Chemical taxonomy files**
    * Metabolic features must be in rows and annotations in columns.
    * First column identifies features; can be indices.
    * If you do not have the chemical taxonomy file, the second column of the annotation file must contain either a PubChem Compound ID (e.g. for glucose the PubChem CID is 5793) or a Human Metabolome Database Accession ID (e.g. HMDB ID for glucose is HMDB0003345) for the identified metabolites in your study. These are necessary to generate a chemical taxonomy file specifically for your study using a MACARRoN utility script described later under Advanced Topics.
    * If you have the chemical taxonomy file, the second column of the annotation file can be any unique identifier for the metabolite such as the name of the metabolite or a public database ID. However, these identifiers must be present in the first column of the chemical taxonomy file.
    * It is preferable to have another meaningful annotation in the third column of the annotation table e.g. if the second column has the HMDB ID, the third column can have the name of the metabolites.
    * The second and third columns of the chemical taxonomy file should be labelled "Sub_Class" and "Class" and contain the chemical sub-class and class respectively of the metabolite.
4. **Sample metadata file**
    * First column must be labelled "sample".
    * Sample names must match or overlap between sample metadata file and the feature abundance table. Samples that are not included in both files will be removed from the analysis. 
    * The second column must contain a categorical metadata variable which identifies the conditions or phenotypes of the samples. 

***

In this tutorial, we will be using a subset of the [PRISM](https://pubmed.ncbi.nlm.nih.gov/30531976/) stool metabolomes of Crohn's disease (inflammatory bowel disorder; IBD) patients and healthy controls to identify bioactive metabolites associated with IBD. The demo input files  can be found in the `inst/extdata` folder of the MACARRoN source. The files can also be downloaded from the links given below:

- Metabolic feature abundance file: [demo_abundances.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_abundances.csv)
- Metabolic feature annotation file: [demo_annotations.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_annotations.csv)
- Sample metadata file: [demo_metadata.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_metadata.csv)
- Chemical taxonomy file: [demo_taxonomy.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/demo_taxonomy.csv)

If you are running this tutorial as part of a workshop, the input files are already loaded into VM at `~/Tutorials/macarron/input/`. You can view the input CSV files with Excel or Libre Office Calc (in VM). Let's take a closer look at each of these files. First, to enter the correct folder and then to view all input files, enter:
```
cd ~/Tutorials/macarron/
ls input
```

1. The metabolic features abundance file contains the median-normalized mass-spectrometric abundance values for 900 metabolic features in 102 IBD (case) and healthy (control) gut metabolomes (i.e. samples). Sample names are used as column headers and the first column identifies each of the 900 features. To view this file from the terminal, enter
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

2. The metabolic feature annotation file has the same number of rows  and column 1 as the abundance file. For a small subset of the features which have been identified through m/z comparisons with a library of chemical standards, the HMDB ID and metabolite name are available. The LC-MS chromatographic column (Method) used to separate the sample, retention time (RT) and mass-to-charge ratio (mz) are available for all features.
```
column -t -s "," input/demo_annotations.csv | less -S
```
Output:
```
"Feature"  "HMDB_ID"      "Metabolite"                 "Method"     "RT"   "mz"
"1"        "HMDB0000874"  "tauroursodeoxycholic acid"  "C18-neg"    7.26   498.2898
"2"        "HMDB0000251"  "taurine"                    "HILIC-neg"  3.72   124.0072
"3"        "HMDB0000251"  "taurine"                    "HILIC-pos"  6.1    126.0218
"4"        "HMDB0000921"  "cholestenone"               "C8-pos"     7      385.3465
"5"        "HMDB0000921"  "cholestenone"               "C8-pos"     7      407.3285
"6"        ""             ""                           "HILIC-neg"  7      261.0614
"7"        ""             ""                           "C8-pos"     9.98   651.5886
"8"        ""             ""                           "HILIC-pos"  1.77   225.1479
```
Let us see how many metabolic features have been found via the different LC-MS chromatographic columns
```
cut -d"," -f4 input/demo_annotations.csv | grep -v "Method" | sort | uniq -c
```
which yields:
```
 215 "C18-neg"
 253 "C8-pos"
 184 "HILIC-neg"
 248 "HILIC-pos"
```
3. The chemical taxonomy file contains the sub class and the class for each of the unique HMDB IDs in the annotation file. 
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
4. The sample metadata file contains categorical metadata describing the diagnosis (i.e. phenotype) of the stool metabolome donor i.e. either "Control" (for healthy) or "IBD" (for Crohn's disease) in the second column per formatting requirements. Other relevant metadata such as age and whether they were on antibiotics or not are also provided.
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

***
* Which is the largest metabolic feature? Which is the smallest?
* How many of the metabolic features have been annotated?
* What is the most common class of metabolites? 
* How many sample donors were taking antibiotics? What's unique about them?
*** 

### 3.2 Running MACARRoN ###
We will now apply MACARRoN to the aforementioned PRISM metabolomes to prioritize IBD-associated bioactive metabolites using the demo input files. The order in which the inputs have to be provided and additional options can be seen with: 
```
MACARRoN.R --help
```
Output:
```
Usage: MACARRoN.R [Inputs]
 <feature_abundances.csv>
 <feature_annotations.csv>
 <sample_metadata.csv>
 <chemical_taxonomy.csv> 
```
In the command prompt, enter:
```
MACARRoN.R input/demo_abundances.csv \
input/demo_annotations.csv \
input/demo_metadata.csv \
input/demo_taxonomy.csv
```
- When MACARRoN is running successfully, you will see
```
INFO::Creating output folder
INFO::Writing function arguments to log file
INFO::Samples with both metabolic features and metadata: 102
INFO::Total number of metabolic features: 900
INFO::Summarized Experiment created
INFO::Metabolic features that passed prevalence threshold: 869
```
- When running via the command line, MACARRoN is a systematic single function workflow which performs the following steps serially:
   - Filtering: Selects features that are prevalent in at least one of the phenotypes or conditions of interest.
   - Guilt-by-association: Assigns features to modules (clusters) based on pairwise correlation in abundances across samples.
   - Evaluation of bioactivity: Evaluates quantitative indicators of bioactivity which include abundance relative to co-clustered standard metabolite, and effect-size and q-value of differential abundance.
   - Prioritization: Integrates ranks from the aforementioned indicators of bioactivity into a meta-rank and prioritizes features as potential bioactive metabolites based on the meta-rank. 

**Notes:**
* Use `ls` to check if the input files are in the same folder as the `MACARRoN.R` executable. If not, make sure that the exact path to the input files is correctly specified.
* By default, MACARRoN will create a folder called `MACARRoN_output` in which all files generated by MACARRoN will be stored. The name of the output folder can be changed with the `--output` option.
* The `MACARRoN.log` file in the output folder will record the parameter settings and the steps carried out during the analysis.
* The workflow runs with default settings which are expected to work for most datasets. If you need to modify the default settings e.g. the prevalence threshold or the reference categorical variable for differential abundance analysis, please see **Advanced Topics** for instructions on the same.

### 3.3 MACARRoN output files
If you are running this tutorial on the VM, pre-run output is stored in `~/Tutorials/macarron/demo_output/`. 
#### 3.3.1 Prioritized bioactives
Two main output files are provided to the user.
1. **`prioritized_bioactives_IBD.csv`**: This file contains the complete list of potential bioactive metabolites associated with IBD ordered  by rank i.e. priority. This file will be created for each "case" condition in the metadata and will be named as `prioritized_bioactives_xxx.csv` where xxx specifies the name of the case condition. 
```
column -t -s "," MACARRoN_output/prioritized_bioactives_IBD.csv | less -S
```
Output:
```
"metabolic_feature"  "HMDB_ID"      "Metabolite"                 "rank"  "perturbation"     "module"  "module_anchor_metabolite"   "module_composition"                    "Method"     "RT"   "mz"
"F829"               ""             ""                           1       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.49   795.699
"F710"               ""             ""                           2       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.02   851.7614
"F257"               ""             ""                           3       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    773.7169
"F380"               ""             ""                           4       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    401.378
"F584"               ""             ""                           5       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.02   455.3862
"F197"               ""             ""                           6       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    441.3705
"F93"                ""             ""                           7       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.58   401.3779
"F623"               ""             ""                           8       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    427.3549
"F80"                ""             ""                           9       "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.01   432.4203
"F696"               ""             ""                           10      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.74   383.3674
"F344"               ""             ""                           11      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.02   429.4093
"F178"               ""             ""                           12      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     8.02   397.383
"F15"                ""             ""                           13      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    371.3583
"F420"               ""             ""                           14      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    389.3688
"F875"               "HMDB0000908"  "5alpha-Cholestanol"         15      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "HILIC-pos"  1.69   371.3656
"F394"               ""             ""                           16      "depleted in IBD"  7         "5alpha-Cholestanol"         "Cholestane steroids"                   "C8-pos"     7.5    404.3889
```                
Let us see what information this file has about the prioritized bioactive metabolites:
```
head -1 MACARRoN_output/prioritized_bioactives_IBD.csv | tr ',' '\n'
```
which yields:
```
"metabolic_feature"
"HMDB_ID"
"Metabolite"
"rank"
"perturbation"
"module"
"module_anchor_metabolite"
"module_composition"
"Method"
"RT"
"mz"
```

   * `metabolic_feature`: identifier (F#) assigned by MACARRoN and feature annotations (column 2 and column 3 of metabolic feature annotation input file).
   * `rank`: indicates priority (potential bioactivity) of the metabolite.
   * `perturbation`: epidemiological significance of the metabolite - depleted or enriched in the "case" phenotype or condition.
   * `module`: ID of the module i.e. cluster to which the feature was assigned. A module ID: '0' indicates that the feature is a singleton i.e. not assigned to any module.
   * `module_anchor_metabolite`: the metabolite (an annotated compound wherever available) with the highest abundance among all metabolic features in the `module`, or in other words, the most ecologically relevant metabolite in the module e.g. the anchor metabolite in module 7 is 5-alpha-Cholestanol.
   * `module_composition`: chemical sub-classes of the annotated compounds in the module e.g. module 13 is likely to contain metabolites that are bile acids or their derivatives.
   * Remaining columns in the annotation file are appended at the end.

2. **`characterizable_bioactives_IBD.csv`**: This file is a subset of **`prioritized_bioactives_IBD.csv`** and contains only those metabolic features which co-cluster with an annotated metabolite (compare the `module_anchor_metabolite` column in the two files) thereby making them easier to functionally characterize further. 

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
