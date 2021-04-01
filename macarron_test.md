<h1>MACARRoN Tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks for p**R**ediction of **N**ovel bioactives) is a tool for the systematic analysis and prioritization of potentially bioactive small molecules from microbiome-associated metabolomes. It leverages guilt-by-association i.e. covariance with an annotated metabolite to transfer biological or functional annotations to several thousand unknown metabolic features in untargeted metabolomics datasets. Additionally, for each feature, indicators of bioactivity such as ecological relevance (abundance relative to a covarying annotated metabolite) and association with a phenotype or environmental condition (effect size and q-value of differential abundance) are also quantitatively evaluated. To prioritize metabolites, MACARRoN integrates scores from the aforementioned indicators of bioactivity into a meta-rank and based on it, prioritizes metabolic features as potential bioactives. 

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
- [3. Motivation](#3-motivation)  
- [4. Bioactive prioritization with MACARRoN](#4-bioactive-prioritization-with-macarron)
  - [4.1 Inputs](#41-inputs)  
  - [4.2 Running MACARRoN](#42-running-macarron)
  - [4.3 Outputs](#43-outputs)
    - [4.3.1 Modules](#431-modules)  
    - [4.3.2 Quantitative annotations](#432-quantitative-annotations)
    - [4.3.3 Prioritized bioactives](#433-prioritized-bioactives)  
- [5. Visualizing bioactives](#5-visualizing-bioactives)
- [6. Advanced topics](#6-advanced-topics)

-----

<h2>1. Overview</h2>
The basic steps in MACARRoN are:

![workflow.png](https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_workflow.png)

-----

## 2. Setup

### 2.1 Requirements 
**MACARRoN** is an R package that can be run as a set of R functions or via the command line. It depends on multiple libraries:
* Required CRAN libraries include: `optparse` ,`logging` , `data.table` , `WGCNA`, `ff` , `ffbase` , `dynamicTreeCut` , `plyr` , `psych` , `ggplot2`, `circlize` and `grDevices`. 
* Required BioConductor libraries include: `SummarizedExperiment`, `BiocParallel`, `DelayedArray`, `Maaslin2` and `ComplexHeatmap`.

### 2.2 Installation
If only running from the command line, you do not need to install the **MACARRoN** package but you will need to install the **MACARRoN** dependencies. **Note:** If you are running this tutorial as part of a short course, **MACARRoN** is pre-installed on the VM.

#### From the command line ####

1. Download the source: [MACARRoN.master.zip](https://github.com/biobakery/MACARRoN/archive/master.zip)
2. Decompress the download:
    * ``$ unzip MACARRoN-master.zip``
3. Install the Bioconductor dependencies: [SummarizedExperiment](https://bioconductor.org/packages/release/bioc/html/SummarizedExperiment.html), [BiocParallel](http://bioconductor.org/packages/release/bioc/html/BiocParallel.html), [DelayedArray](https://bioconductor.org/packages/release/bioc/html/DelayedArray.html), [Maaslin2](https://www.bioconductor.org/packages/release/bioc/html/Maaslin2.html) and [ComplexHeatmap](https://www.bioconductor.org/packages/release/bioc/html/ComplexHeatmap.html).
4. Install the CRAN dependencies:
    * ``$ R -q -e "install.packages(c('optparse','logging','data.table','WGCNA','ff','ffbase','dynamicTreeCut','plyr','psych','ggplot2'), repos='http://cran.r-project.org')"``

#### From R ####

To install the latest version of **MACARRoN**:

```{r, eval=FALSE}
if(!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("MACARRoN")
```
To install the latest development version of MACARRoN:

```{r, eval=FALSE}
install.packages("devtools")
library("devtools")
install_github("biobakery/MACARRoN")
```

## 3. Motivation 
High throughput untargeted approaches applied to quantify microbial community metabolomes such as LC-MS and NMR spectroscopy provide spectral data for several tens of thousands of features (e.g. metabolites). However, putative chemical annotations can be assigned to a very small subset of clusters via mass-matching with internal references (standards) or public databases such as [PubChem](https://pubchem.ncbi.nlm.nih.gov/), and for human-related investigations, [Human Metabolome Database](https://hmdb.ca/) and [Metlin](https://metlin.scripps.edu/landing_page.php?pgcontent=mainPage). Typically, spectral features can be clustered based on chromatographic retention time, mass to charge ratio (m/z) to _de-orphanize_ unknown metabolites. Despite characterization efforts such as these, 50% of the features that have been detected in typical gut metabolomes are unknown compounds.

------------------------------------------------------------------------
* **What is an example of an annotation that can be assigned to the unknown features in a metabolome?**
------------------------------------------------------------------------


## 4. Bioactive prioritization with MACARRoN

When running via the command line, **MACARRoN** is a systematic single function workflow which performs the following steps serially:
- **Filtering:** Selects features that are prevalent in at least one of the phenotypes or environmental conditions of interest.
- **Clustering:** Assigns features to modules (clusters) based on pairwise correlation in abundances (i.e. covariation) across samples. This is the guilt-by-association step which aims to maximize association between standard or known metabolites and unannotated features in untargeted metabolomes.
- **Annotation:** Evaluates quantitative indicators of bioactivity which include relative abundance (ecological relevance) and effect-size and q-value of differential abundance (association with an epidemiological or environmental metadata of interest e.g. association with inflammation in the gut).
- **Prioritization:** Ranks features based on strength of quantitative annotations, integrates the three ranks into a meta-rank and prioritizes features as potential bioactive metabolites based on the meta-rank. 

### 4.1 Inputs

**MACARRoN** needs the following inputs:

| Input | Description | Demo file|
|-------|--------------|---------|
|Feature abundance table| A comma-delimited **features x samples** file containing median-normalized abundance values | [feature_abundances.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/prism_abundances.csv) |
|Feature annotation table| A comma-delimited **features x annotations** file containing annotations such as m/z, RT, metabolite name, public database ID | [feature_annotations.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/prism_annotations.csv) |
|Sample metadata table| A comma-delimited **samples x metadata** file (sample names should match with column headers in feature abundance table) | [sample_metadata.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/prism_metadata.csv) |
|Chemical information| A 3 column comma-delimited file with columns **ID; Sub_Class; Class** respectively. ID must match with an annotation column in the feature annotation table | [chemical_information.csv](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/chemical_information.csv) |

**Note:** If you are running this as part of a short course these are already loaded into VM at `~/Tutorials/macarron/input/` and pre-run output is stored in `~/Tutorials/macarron/demo_output/`. You can view the input CSV files with Excel or Libre Office Calc (in VM).

To view all options, type `MACARRoN.R --help`. 
```
$ MACARRoN.R --help
Usage: MACARRoN.R [Inputs]
 <feature_abundances.csv>
 <feature_annotations.csv>
 <sample_metadata.csv>
 <chemical_classification.csv> 

Options:
	-h, --help
		Show this help message and exit

	-o OUTPUT, --output=OUTPUT
		Output folder name [Default: MACARRoN_output]

	-c METADATA_VARIABLE, --metadata_variable=METADATA_VARIABLE
		Metadata column with bioactivity-relevant epidemiological or 
                environmental conditions (factors) [Default: First metadata column]

	-a CONTROL_CONDITION, --control_condition=CONTROL_CONDITION
		Condition within <metadata variable> to be used as the reference (control) 
                for differential abundance analysis and prioritization 
                [Default: Alphabetically first category in <metadata variable>]

	-p MIN_PREVALENCE, --min_prevalence=MIN_PREVALENCE
		Minimum percent of samples of each condition in <metadata variable> 
                in which metabolic feature is recorded [Default: 0.7]

	-e EXECUTION_MODE, --execution_mode=EXECUTION_MODE
		BiocParallel Class for execution [Default: serial] [Choices:serial, multi]

	-k STANDARD_IDENTIFIER, --standard_identifier=STANDARD_IDENTIFIER
		Annotation such as HMDB/METLIN/MoNA accession or metabolite name 
                for an annotated metabolite feature [Default: First column in annotation table]

	-m MIN_MODULE_SIZE, --min_module_size=MIN_MODULE_SIZE
		Minimum module size for module generation 
                [Default: NULL (will be calculated by analyzing measures of success)]

	-f FIXED_EFFECTS, --fixed_effects=FIXED_EFFECTS
		Maaslin2 parameter; Fixed effects for differential abundance linear model, 
                comma-delimited for multiple effects [Default: all]

	-r RANDOM_EFFECTS, --random_effects=RANDOM_EFFECTS
		Maaslin2 parameter; Random effects for differential abundance linear model, 
                comma-delimited for multiple effects [Default: none]

	-d REFERENCE, --reference=REFERENCE
		Maaslin2 parameter; The factor to use as a reference for a variable with more 
                than two levels provided as a string of 'variable,reference' 
                semi-colon delimited for multiple variables [Default: NA]

	-n CORES, --cores=CORES
		Maaslin2 parameter; The number of R processes to run in parallel [Default: 1]
```

### 4.2 Running MACARRoN ###
The following command runs **MACARRoN** on a small chunk of the PRISM metabolomics data of Crohn's Disease (CD) patients and non-IBD controls (Control) to _prioritize bioactives linked to CD_. In addition to the inputs, we will specify the following options:

- `--metadata_variable/-c` (i.e. **diagnosis**) which contains the phenotypes of interest (i.e. **CD and Control**);
- `--control_condition/-a` which is the reference condition among the phenotypes for differential abundance analysis (i.e. **Control**);
- `--standard_identifier/-k` (i.e. **HMDB.ID**) which is a column header in the feature annotation table and contains HMDB IDs for the small set of annotated metabolites;
- `--fixed_effects/-f` for the linear model for differential abundance analysis (i.e. **diagnosis, age, antibiotics**). 

Output files will be stored in folder called `MACARRoN_output` (default) under the current working directory.

**Note:** Before you run this command check which directory you are currently in by running `pwd`. If you are doing this tutorial as part of a short course you should be in the directory `~/Tutorials/macarron/`. You will also find the `input` folder here with all the necessary files:
* `prism_abundances.csv` (feature abundances)
* `prism_annotations.csv` (feature annotations)
* `prism_metadata.csv` (sample metadata)
* `chemical_information.csv` (chemical classification)

In the command prompt, enter:
```
$ MACARRoN.R input/prism_abundances.csv input/prism_annotations.csv input/prism_metadata.csv input/chemical_information.csv \
-c "diagnosis" -a "Control" -k "HMDB.ID" -f "diagnosis,age,antibiotics"
```

When **MACARRoN** is running sucessfully, you will see:
```
2021-03-26 19:53:57 INFO::Creating output folder.
2021-03-26 19:53:57 INFO::Writing function arguments to log file
2021-03-26 19:53:57 INFO::Samples with both metabolic features and metadata: 102
2021-03-26 19:53:57 INFO::Total number of metabolic features: 900
2021-03-26 19:53:57 INFO::Summarized Experiment created.
2021-03-26 19:53:58 INFO::Metabolic features that passed prevalence threshold: 869
[1] "Initiating module assignments"
```
The `MACARRoN.log` file present in the output folder will list all the parameters used for the analysis. To view the log file type `less MACARRoN_output/MACARRoN.log`. Shown below are the first few lines of the log file.
```
2021-03-26 19:53:57 DEBUG::Output folder: MACARRoN_output
2021-03-26 19:53:57 DEBUG::Epidemiological/Environmental metadata: diagnosis
2021-03-26 19:53:57 DEBUG::Control category in chosen metadata: Control
2021-03-26 19:53:57 DEBUG::Minimum prevalence: 0.700000
2021-03-26 19:53:57 DEBUG::Execution mode: serial
2021-03-26 19:53:57 DEBUG::Public database ID or metabolite name: HMDB.ID
2021-03-26 19:53:57 DEBUG::Minimum module size:
2021-03-26 19:53:57 DEBUG::Fixed effects: diagnosis,age,antibiotics
2021-03-26 19:53:57 DEBUG::Random effects:
2021-03-26 19:53:57 DEBUG::Reference condition/level:
2021-03-26 19:53:57 DEBUG::Cores: 1
```

### 4.3 Outputs ###
**MACARRoN** has 7 outputs as described below:
| File | Description | 
|------|-------------|
|MACARRoN.log| File recording parameters and progress of MACARRoN.|
|measures_of_success_by_MMS.csv | Contains values of measures of success at each minimum module size (MMS) for user to peruse and choose the optimal MMS for their analysis. By default, MACARRoN will pick an optimal MMS as described below.|
|MACARRoN_module_assignments.csv | Module assignments for features at the chosen MMS.|
|Maaslin2_results|Folder containing results of differential abundance analysis with [MaAsLin2](https://github.com/biobakery/biobakery/wiki/maaslin2)|.
|prioritized_bioactives_[condition].csv|Full list of metabolic features prioritized for [condition] listed by priority score. Contains values for relative abundance, effect size and q-value for each feature and respective ranks + meta-rank. Annotations of these features are appended in the last few columns.|
|characterizable_bioactives_[condition].csv|The subset of metabolic features that co-clustered with a known metabolite listed by priority score.|
|summarized_input.csv|File containing relevant abundances and metadata to be used as the input for heatmap generation with `macaHeatMap.R`.

Let us now look at some of these files closely.

#### 4.3.1 Modules ###
To transfer biologically and functionally meaningful annotations to unannotated features, **MACARRoN** clusters features based on covarying abundances (correlated using `WGCNA::bicor`) into modules. This is based on a [previous study](https://pubmed.ncbi.nlm.nih.gov/30531976/) which found that covarying metabolites are 15x more likely to belong to the same chemical class. Thus, covariation likely indicates a similar source and trajectory in the ecosystem. **MACARRoN uses the **"Minimal Module Size" (MMS)** as a tunable parameter to optimize modules based on 9 measures of success**. Typically, MMS >= 20 are ideal for larger datasets whereas MMS < 20 are ideal for smaller datasets. You will be able to follow the module assignments of the 869 metabolic features which passed the prevalence threshold in the terminal output as well as in the log file.
```
[1] "Initiating module assignments"
2021-03-30 14:11:39 INFO::Distance matrix with 869 metabolic features created.
2021-03-30 14:11:39 INFO::Tree constructed.
2021-03-30 14:11:39 INFO::Calculating measures of success for Minimum Module Size (MMS): 5
2021-03-30 14:11:39 INFO::Calculating measures of success for Minimum Module Size (MMS): 10
2021-03-30 14:11:39 INFO::Calculating measures of success for Minimum Module Size (MMS): 15
2021-03-30 14:11:39 INFO::Calculating measures of success for Minimum Module Size (MMS): 20
2021-03-30 14:11:39 INFO::Calculating measures of success for Minimum Module Size (MMS): 25
2021-03-30 14:11:40 INFO::Calculating measures of success for Minimum Module Size (MMS): 30
2021-03-30 14:11:40 INFO::Writing measures of success at candidate MMS to file.
2021-03-30 14:11:40 INFO::Optimum Minimum Module Size for this dataset: 15
2021-03-30 14:11:40 INFO::Minimum Module Size used for this dataset (user provided):
2021-03-30 14:11:40 INFO::Total modules found: 19
2021-03-30 14:11:40 INFO::Writing module assignments to file.
```

Let's take a look at the `measures_of_success_by_MMS.csv` file. 
To view this file use:
```
less -S MACARRoN_output/measures_of_success_by_MMS.csv
```

Or find the file in a Finder window and open it in a viewer like Excel. Below is the data included in this file. 

|MMS|total modules|singletons|% annotated modules|% characterizable features|% successful classifications|Max classes/module|90p classes/module|Max subclasses/module|90p subclasses/module|
|--|--|--|--|--|--|--|--|--|--|
|5|74|2|8.11|8.29|50|1|0|1|0|
|10|33|7|18.18|11.16|50|1|1|1|1|
|15|19|7|26.32|19.45|100|1|1|1|1|
|20|15|9|33.33|19.45|100|1|1|1|1|
|25|13|29|38.46|21.86|100|1|1|1|1|
|30|13|29|38.46|21.86|100|1|1|1|1|


Here, we can see how measures of success vary at different MMS:
- Columns 2 and 3 show the **total number of modules** and unassigned features (**singletons**) respectively, at each MMS. 
- Column 4 (**% annotated modules**) shows how many modules had at least one annotated metabolite and column 5 (**% characterizable features**), how many features these annotated modules contain. 
- Column 6 (**% successful classifications**) is a _sanity-check_ measure of success which shows in how many instances were replicate features of an annotated metabolite assigned to the same module. 
- Columns 7-10 show the **maximum and 90th percentile chemical classes and subclasses per module**, which collectively control for functional heterogeneity of the modules. 

In the absence of a user-provided MMS, **MACARRoN** picks the first MMS at which
- \>= 25 % modules are annotated with >= 15% characterizable features and
- \>= 80% successfully classified annotation features. 

Our analyses on the [PRISM](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6342642/) and [HMP2](https://www.nature.com/articles/s41586-019-1237-9) gut metabolomes have found that these criteria ensure optimal number of modules, singletons and functional composition of the modules. The final module assignments are written to `MACARRoN_module_assignments.csv`. 

_Note: If you used the `less` command, type `q` to quit._

------------------------------------------------------------------------
*  **Why is "number of singletons" a measure of success for module evaluation?**
*  **How big are these modules? How can we rationalize the observed size distribution?**
------------------------------------------------------------------------

#### 4.3.2 Quantitative annotations

- **Relative abundance** (_for ecological relevance of a feature_)
  - First, for each module, the feature (annotated metabolite wherever present) with the maximum mean abundance in any of the conditions in the metadata of interest is chosen as the 'anchor metabolite'. The anchor is therefore the most ecologically relevant member of a module.
  - Second, the maximum mean abundances of all features in a module are divided by the maximum mean abundance of the anchor to calculate the respective relative abundances.
  - Relative abundance of singletons is set to 1.

Given below is an example of the progress recorded in `MACARRoN.log`.
```
2021-03-30 14:11:40 INFO::Finding anchor metabolic features for modules
2021-03-30 14:11:40 DEBUG::Finding anchor metabolic feature for module: 1
2021-03-30 14:11:40 DEBUG::Finding anchor metabolic feature for module: 2
2021-03-30 14:11:40 DEBUG::Finding anchor metabolic feature for module: 3
.
.
.
2021-03-30 14:11:40 INFO::Calculating relative abundance of metabolic features assigned to modules.
2021-03-30 14:11:40 DEBUG::Calculating relative abundance for feature F797
2021-03-30 14:11:40 DEBUG::Calculating relative abundance for feature F811
2021-03-30 14:11:40 DEBUG::Calculating relative abundance for feature F809
2021-03-30 14:11:40 DEBUG::Calculating relative abundance for feature F727
```

***


- **q-value of differential abundance** (_for strength of association with a phenotype (epidemiology) or environmental condition_)
  - Abundance values of metabolic features are log2 transformed.  
  - Transformed abundances and metadata variables of interest (fixed and random effects) are used as inputs for [MaAsLin2](https://github.com/biobakery/biobakery/wiki/maaslin2) which implements a linear model for q-value determination. 
  - q-value is determined for all prevalent features in all conditions except the reference which is specified using the option `--control_condition`.

Given below is an example of the progress:
```
[1] "Initiating q-value calculations with MaAsLin2"
[1] "Creating output folder"
2021-03-30 14:11:43 INFO::Writing function arguments to log file
2021-03-30 14:11:43 INFO::Verifying options selected are valid
2021-03-30 14:11:43 INFO::Determining format of input files
2021-03-30 14:11:43 INFO::Input format is data samples as columns and metadata samples as rows
2021-03-30 14:11:44 INFO::Formula for fixed effects: expr ~  diagnosis + age + antibiotics
2021-03-30 14:11:44 INFO::Filter data based on min abundance and min prevalence
2021-03-30 14:11:44 INFO::Total samples in data: 102
2021-03-30 14:11:44 INFO::Min samples required with min abundance for a feature not to be filtered: 0.000000
2021-03-30 14:11:44 INFO::Total filtered features: 0
2021-03-30 14:11:44 INFO::Filtered feature names from abundance and prevalence filtering:
2021-03-30 14:11:44 INFO::Running selected normalization method: NONE
2021-03-30 14:11:44 INFO::Total filtered features with variance filtering: 0
2021-03-30 14:11:44 INFO::Filtered feature names from variance filtering:
2021-03-30 14:11:44 INFO::Applying z-score to standardize continuous metadata
2021-03-30 14:11:44 INFO::Running selected transform method: NONE
2021-03-30 14:11:44 INFO::Running selected analysis method: LM
2021-03-30 14:11:44 INFO::Fitting model to feature number 1, F2
2021-03-30 14:11:44 INFO::Fitting model to feature number 2, F3
2021-03-30 14:11:44 INFO::Fitting model to feature number 3, F4
.
.
.
2021-03-30 14:11:49 INFO::Counting total values for each feature
2021-03-30 14:11:49 INFO::Writing residuals to file MACARRoN_output/Maaslin2_results/residuals.rds
2021-03-30 14:11:49 INFO::Writing all results to file (ordered by increasing q-values): MACARRoN_output/Maaslin2_results/all_results.tsv
2021-03-30 14:11:49 INFO::Writing the significant results (those which are less than or equal to the threshold of 0.250000 ) to file (ordered by increasing q-values): MACARRoN_output/Maaslin2_results/significant_results.tsv
```

***


- **effect-size of differential abundance** (_for strength of association with a phenotype (epidemiology) or environmental condition_)
  - Abundance values of metabolic features are log2 transformed.  
  - Effect size for all prevalent features is determined as the difference in mean abundances in test and reference condition which is specified using the option `--control_condition`. 

Given below is an example of the progress:
```
[1] "Initiating effect size calculations"
2021-03-30 14:11:49 INFO::Calculating mean abundances of metabolic features in condition: CD
2021-03-30 14:11:49 INFO::Calculating mean abundances of metabolic features in condition: Control
2021-03-30 14:11:49 INFO::Calculating effect sizes of metabolic features in condition: CD
```

#### 4.3.3 Prioritized bioactives
Next, metabolic features are prioritized for potential bioactivity based on the combined score of (i) _ecological relevance_ and (ii) _epidemiological or environmental importance_. Towards this, ranks are calculated for each of the aforementioned properties i.e. relative abundance, q-value and effect size and integrated into a **meta-rank** that is used to prioritize metabolic features as potential bioactives. To the user, MACARRoN provides the full list of prioritized bioactives in the `prioritized_bioactives_[condition].csv` and another file `characterizable_bioactives_[condition].csv` which contains the subset of features which are co-clustered with an annotated metabolite. Let us see the top 20 potentially bioactive metabolites. Open this file with Excel/Libre Office Calc (in VM) for ease of viewing.

```
$head -20 MACARRoN_output/prioritized_bioactives_CD.csv
```
Output: 
```
"","relative_abundance","effect_size","q_value","perturbation","module","standard_identifier","associated_with_standard","relative_abundance_rank","effect_size_rank","q_value_rank","meta_rank","priority_percentage","Method","RT","m.z","HMDB.ID","Metabolite","Cor.QI.Genedata","Compound","gd_RT","gd_m.z"
"F72",40.44,12.49,3.48e-07,"depleted in CD",6,"",1,867,869,863,866.33,0.12,"C8-pos",7.49,795.699,"","",0.979,"C8-pos_Cluster_1909",7.499071826,795.6986541
"F74",19.46,11.3,8.78e-07,"depleted in CD",6,"",1,863,867,853.5,861.13,0.23,"C8-pos",8.02,851.7614,"","",0.986,"C8-pos_Cluster_2071",8.022329298,851.7610384
"F71",15.71,11.52,8.8e-07,"depleted in CD",6,"",1,862,868,848,859.25,0.35,"C8-pos",7.5,773.7169,"","",0.988,"C8-pos_Cluster_1857",7.500425459,773.7120474
"F29",2.9,10.35,3.48e-07,"depleted in CD",6,"",1,845,866,863,857.9,0.46,"C8-pos",7.5,401.378,"","",0.942,"C8-pos_Cluster_0537",7.49429244,401.3812563
"F44",1.06,9.84,2.83e-07,"depleted in CD",6,"",1,828,865,865,852.3,0.58,"C8-pos",8.02,455.3862,"","",0.977,"C8-pos_Cluster_0772",8.020194738,455.3858544
"F43",1.23,9.35,3.48e-07,"depleted in CD",6,"",1,832.5,858,863,850.95,0.69,"C8-pos",7.5,441.3705,"","",0.949,"C8-pos_Cluster_0701",7.495781509,441.3698146
"F27",1.2,9.53,4.33e-07,"depleted in CD",6,"",1,831,861,860,850.44,0.81,"C8-pos",8.58,401.3779,"","",0.99,"C8-pos_Cluster_0539",8.590563541,401.3775941
"F38",2.49,9.1,8.78e-07,"depleted in CD",6,"",1,843,851,853.5,849.14,0.92,"C8-pos",7.5,427.3549,"","",0.979,"C8-pos_Cluster_0643",7.501693113,427.3542368
"F39",3.52,9.17,1.61e-06,"depleted in CD",6,"",1,847,854.5,840,847.13,1.04,"C8-pos",8.01,432.4203,"","",0.988,"C8-pos_Cluster_0664",8.017561329,432.41862
"F73",7.58,9.24,1.35e-05,"depleted in CD",6,"",1,856,856,821,844.01,1.15,"C8-pos",7.51,821.7145,"","",0.992,"C8-pos_Cluster_1981",7.521373607,821.7139879
"F21",1.59,8.93,8.8e-07,"depleted in CD",6,"",1,836,848,848,843.96,1.27,"C8-pos",7.74,383.3674,"","",0.986,"C8-pos_Cluster_0472",7.757448197,383.3666941
"F137",1.12,9.15,8.8e-07,"depleted in CD",6,"",1,829,853,848,843.21,1.38,"C8-pos",8.02,429.4093,"","",NA,"",NA,NA
"F592",1.68,9.34,6.48e-06,"enriched in CD",13,"",1,837,857,830,841.18,1.5,"HILIC-neg",6.87,287.6116,"","",NA,"",NA,NA
"F115",0.98,9.36,5e-07,"depleted in CD",6,"",1,800,859,859,838.39,1.61,"C8-pos",7.5,371.3583,"","",NA,"",NA,NA
"F25",6.08,8.64,1.86e-05,"depleted in CD",6,"",1,853,845,812.5,836.46,1.73,"C8-pos",8.02,397.383,"","",0.988,"C8-pos_Cluster_0516",8.019979484,397.3823498
"F216",0.79,9.17,8.78e-07,"depleted in CD",6,"",1,789,854.5,853.5,831.17,1.84,"C8-pos",7.76,636.4423,"","",NA,"",NA,NA
"F721",1,8.38,3.1e-06,"depleted in CD",6,"HMDB00908",1,813.5,844,836,830.96,1.96,"HILIC-pos",1.69,371.3656,"HMDB00908","5alpha-Cholestanol",0.961,"HILIC-pos_Cluster_1370",1.7,371.3657927
"F148",0.59,9.56,1.69e-07,"depleted in CD",6,"",1,770,863,866.5,830.68,2.07,"C8-pos",8.02,469.4021,"","",NA,"",NA,NA
"F35",0.82,8.98,8.78e-07,"depleted in CD",6,"",1,791,849,853.5,830.17,2.19,"C8-pos",7.75,418.4046,"","",0.985,"C8-pos_Cluster_0603",7.75545006,418.4038655
```

Let us see which annotated metabolites and modules are found in the top 100 prioritized bioactives. For annotated metabolites, enter:
```
$head -100 MACARRoN_output/prioritized_bioactives_CD.csv | grep "HMDB" | awk -F',' '{print $1, $13, $17, $18}'
```
Here, we are accessing the first 100 lines with `head -100` and then printing only those lines which contain the pattern "HMDB.ID" with `grep`. Further, we use `awk` to print out specific columns of interest i.e. 1 (feature name), 13 (priority percentage), 17 (HMDB.ID) and 18 (Metabolite). `-F','` tells `awk` that the file is comma-separated.

Output:
```
"" "priority_percentage" "HMDB.ID" "Metabolite"
"F721" 1.96 "HMDB00908" "5alpha-Cholestanol"
"F812" 3.45 "HMDB13325" "C10:2 carnitine"
"F7" 4.14 "HMDB00921" "cholestenone"
"F298" 4.6 "HMDB00874" "taurohyodeoxycholic acid/tauroursodeoxycholic acid"
"F6" 4.83 "HMDB00921" "cholestenone"
"F318" 5.98 "HMDB02121" "carnosol"
"F553" 7.94 "HMDB00251" "taurine"
"F767" 9.9 "HMDB00251" "taurine"
"F2" 11.16 "HMDB00921" "cholestenone"
```
For modules, enter:
```
head -100 MACARRoN_output/prioritized_bioactives_CD.csv | awk -F',' '{print $6}' | sort -u
```
Output:
```
"module"
0
1
11
12
13
16
5
6
8
9
```

------------------------------------------------------------------------
* **Would you expect more or less unannotated features in a metabolome from a non-mammlian host? What about from a soil sample? Why?**
* **What prevalence will you use for less rich metabolomes such as a soil metabolome?**
------------------------------------------------------------------------

## 5. Visualizing bioactives
The **MACARRoN** utility `macaHeatMap.R` can be used to generate a heatmap of abundances of prioritized features. Annotations such as perturbation status, module ID and priority percentage are added. 
```
$macaHeatMap.R --help
Usage: macaHeatMap.R [Inputs]  <summarized_input.csv>  <prioritized_features.csv>


Options:
	-h, --help
		Show this help message and exit

	-p TOP_PERCENT, --top_percent=TOP_PERCENT
		Top-ranked p percent features to be shown [Default: 10]

	-a FEATURE_ANNOTATION, --feature_annotation=FEATURE_ANNOTATION
		Annotation to be added to features [Default: NULL]
```

Let us run this for the set of _characterizable bioactives_ prioritized for Crohn's Disease. We will add an extra annotation which is the name of the metabolite present in a column titled "Metabolite" in the `characterizable_bioactives_CD.csv`. The output will be stored in `prioritized_features_heatmap.pdf` in the current directory.

**Before** you run this command check which directory you are currently in by running `pwd`. If you doing this tutorial as part of a short course you should be in the directory `~/Tutorials/macarron/`. If you are doing this on your local computer you should run this command from the directory you ran the main **MACARRoN** command from. 

```
macaHeatMap.R MACARRoN_output/summarized_input.csv MACARRoN_output/characterizable_bioactives_CD.csv -a "Metabolite"
```

Output:

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_prioritized_features_heatmap.png" height="850" width="850">

## 6. Advanced Topics
Please check back for more updates.