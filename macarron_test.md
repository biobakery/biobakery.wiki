<h1>MACARRoN Tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks for p**R**ediction of **N**ovel bioactives) is a tool for systematic analysis of microbiome-associated metabolomes for identification of novel, potentially bioactive small molecules. It leverages guilt-by-association i.e. covariance with an annotated metabolite to transfer biological or functional annotations to several thousand unknown metabolic features in untargeted metabolomics datasets. Additionally, quantitative annotations such as relative abundance (with respect to a covarying standard) and differential abundance (effect size and q-value estimated using a linear model) in a phenotype or environment are also evaluated and assigned. Here, abundance and strength of association with a phenotype or an environment are considered as indicators of bioactivity. To prioritize metabolites, MACARRoN integrates ranks from multiple indicators of bioactivity and prioritizes metabolic features as potential bioactives. 

* **For more information about the method and its associated publication, visit [our summary page](https://huttenhower.sph.harvard.edu/macarron/) and read the [MACARRoN User Manual](https://github.com/biobakery/MACARRoN).** 

* **If you use this tool please cite**: Bhosle A, Bae S, Zhang Y, Chun E, Avila-Pacheco J, Geistlinger L, Waldron L, Clish C, Xavier R, Vlamakis H, Franzosa EA, Garrett WS*, Huttenhower C*. **Identifying Novel Bioactive Metabolites in Inflammatory Bowel Disease**. _In preparation_ (2021)

* **If you have questions about this tool please use our forum**: [**MACARRoN** forum](https://forum.biobakery.org/c/microbial-community-profiling/macarron/37).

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
    - [4.3.2 Prioritized bioactives](#432-prioritized-bioactives)  
- [5. Visualizing bioactives](#5-visualizing-bioactives)
- [6. Advanced topics](#6-advanced-topics)

-----

<h2>1. Overview</h2>
The basic steps in MACARRoN are:

![workflow.png]

-----

## 2. Setup

### 2.1 Requirements 
**MACARRoN** is an R package that can be run as a set of R functions or via the command line. It depends on multiple libraries:
* Required CRAN libraries include: `optparse` ,`logging` , `data.table` , `WGCNA`, `ff` , `ffbase` , `dynamicTreeCut` , `plyr` , `psych` , `ggplot2`, `circlize` and `grDevices`. 
* Required BioConductor libraries include: `SummarizedExperiment`, `BiocParallel`, `DelayedArray`, `Maaslin2` and `ComplexHeatmap`.

### 2.2 Installation
If only running from the command line, you do not need to install the **MACARRoN** package but you will need to install the **MACARRoN** dependencies. **Note:** If you are running this tutorial as part of a short course, **MACARRoN** is pre-installed on the VM.

#### From the command line ####

1. Download the source: [MACARRoN.master.zip] (https://github.com/biobakery/MACARRoN/archive/master.zip)
2. Decompress the download:
    * ``$ tar xzvf MACARRoN-master.zip``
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
High throughput untargeted approaches applied to quantify microbial community metabolomes such as LC-MS and NMR spectroscopy provide spectral data for several tens of thousands of features (e.g. metabolites). However, putative chemical annotations can be assigned to a very small subset of clusters via mass-matching with internal references (standards) or public databases such as [PubChem](https://pubchem.ncbi.nlm.nih.gov/), and for human-related investigations, [Human Metabolome Database](https://hmdb.ca/) and [Metlin](https://metlin.scripps.edu/landing_page.php?pgcontent=mainPage). Typically, spectral features can be clustered based on chromatographic retention time, mass to charge ratio (m/z) to _de-orphanize_ unknown metabolites. Despite such efforts, 50% of the features that have been detected in typical gut metabolomes are unknown compounds, which collectively comprise the chemical _dark matter_ of metabolomes.

------------------------------------------------------------------------
* **What kind of annotations can one assign to the _dark matter_ of a metabolome?**
------------------------------------------------------------------------


## 4. Bioactive prioritization with MACARRoN

When running via the command line, **MACARRoN** is a systematic single function workflow which performs the following steps serially:
- **Filtering:** Selects features that are prevalent in at least one of the phenotypes or environmental conditions of interest.
- **Clustering:** Assigns features to modules (clusters) based on pairwise correlation estimate from covariation in abundances across samples. This is the guilt-by-association step which aims to maximize association between standard or known metabolites and unannotated features in untargeted metabolomes.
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

**Note:** If you are running this as part of a short course these are already loaded into VM at `~/Tutorials/macarron/input/` and pre-run output is stored in `~/Tutorials/macarron/demo_output/`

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
The following command runs **MACARRoN** on a small chunk of the PRISM metabolomics data of Crohn's Disease patients (CD) and non-IBD controls (Control) to **prioritize bioactives linked to CD**. In addition to the inputs, we will specify the `--metadata_variable/-c` (i.e. **diagnosis**) which contains the phenotype of interest (i.e. **CD**), the `--control_condition/-a` which is the reference condition for differential abundance analysis (i.e. **Control**), the `--standard_identifier/-k` (i.e. **HMDB.ID**) which is a column header in the feature annotation table and contains HMDB IDs for the small set of annotated metabolites and finally the `--fixed_effects/-f` for the linear model for differential abundance analysis (i.e. **diagnosis, age, antibiotics**). Output files will be stored in folder called `MACARRoN_output` (default) under the current working directory.

In the command prompt, enter:
```
$ MACARRoN.R input/prism_abundances.csv input/prism_annotations.csv input/prism_metadata.csv input/chemical_information.csv -c "diagnosis" -a "Control" -k "HMDB.ID" -f "diagnosis,age,antibiotics"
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
The `MACARRoN.log` file present in the output folder will list all the parameters used for the analysis: 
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
**MACARRoN** has 7 outputs described below:
| File | Description | 
|------|-------------|
|MACARRoN.log| File recording parameters and progress of MACARRoN.|
|measures_of_success_by_MMS.csv | Contains values of measures of success at each minimum module size (MMS) for user to peruse and choose the optimal MMS for their analysis. By default, MACARRoN will pick an optimal MMS as described below.|
|MACARRoN_module_assignments.csv | Module assignments for features at the chosen MMS.|
|Maaslin2_results|Folder containing results of differential abundance analysis with [Maaslin2](https://github.com/biobakery/biobakery/wiki/maaslin2)|.
|prioritized_bioactives_[condition].csv|Full list of metabolic features prioritized for [condition] listed by priority score. Contains values for relative abundance, effect size and q-value for each feature and respective ranks + meta-rank. Annotations of these features are appended in the last few columns.|
|characterizable_bioactives_[condition].csv|The subset of metabolic features that co-clustered with a known metabolite listed by priority score.|
|summarized_input.csv|File containing relevant abundances and metadata to be used as the input for heatmap generation with `macaHeatMap.R`.

Let us now look at some of these files closely.

#### 4.3.1 Modules ###
To transfer biologically and functionally meaningful annotations to unannotated features, **MACARRoN** clusters features based on covarying abundances (correlated using `WGCNA::bicor`) into modules. This is based on a [previous study](https://pubmed.ncbi.nlm.nih.gov/30531976/) which found that covarying metabolites are 15x more likely to belong to the same chemical class. Thus, covariation likely indicates a similar source and trajectory through the ecosystem. We use the "minimal module size" as a tunable parameter to optimize modules based on 9 measures of success. Let's take a look at the `measures_of_success_by_MMS.csv` file. 


|MMS|total modules|singletons|% annotated modules|% characterizable features|% successful classifications|Max classes/module|90p classes/module|Max subclasses/module|90p subclasses/module|
|--|--|--|--|--|--|--|--|--|--|
|5|74|2|8.11|8.29|50|1|0|1|0|
|10|33|7|18.18|11.16|50|1|1|1|1|
|15|19|7|26.32|19.45|100|1|1|1|1|
|20|15|9|33.33|19.45|100|1|1|1|1|
|25|13|29|38.46|21.86|100|1|1|1|1|
|30|13|29|38.46|21.86|100|1|1|1|1|

Here, we can see how measures of success vary at different MMS. Columns 2 and 3 show the **total number of modules** and unassigned features (**singletons**) respectively, at each MMS. Column 4 (**% annotated modules**) shows how many modules had at least one annotated metabolite and column 5 (**% characterizable feature**), how many features these annotated modules contain. Column 6 (**% successful classifications**) is a _sanity-check_ measure of success which shows in how many instances were replicate features of an annotated metabolite assigned to the same module. Finally, the last 4 columns control for functional heterogeneity of the modules. In the absence of a user-provided MMS, **MACARRoN** picks the first MMS at which >= 25 % modules are annotated with >= 15% characterizable features and >= 80% successfully classified annotation features. Our analyses have shown that at these parameters we can also ensure optimal functional composition of the module. The final module assignments are written to `MACARRoN_module_assignments.csv`.



------------------------------------------------------------------------
*  **What other measures of success can you think of for module evaluation?**
*  **How big are these modules? How can we rationalize the observed size distribution?**
------------------------------------------------------------------------

#### 3.2.2 Prioritizing 

Next, metabolites are piroritize for potential bioactivity based on the additive score of three biological concepts. (i) The metabolites ecological importance.  This boils down to a metabolite is more likely to be important to the question at hand if it is both prevalent (i.e. present) and abundant in a given dataset. This is especially true if a metabolite is also (ii) exhbiting epidemiological importance. Here we are incorporating [MaAsLin 2](https://github.com/biobakery/Maaslin2) to calculate the q-value and effect size of each metabolite to the given question. Finally, (iii) we consider each metabolites biochemical importance, which is simiply asking if within a given module are there signs of known biochemical modification to the chemical backbone (e.g. delta m/z that indicate the loss or gain of a known chemical group)? If yes, then that could indicate microbial metabolism acting on a given chemical class. 

Here are some examples of these types of prioritizing:

```
<command>
```

```
<output>
```

All of these types of piroritziation scores added together to make each metabolites **meta-rank**:

```
<command>
```

```
<output>
```

*** Note here if anything in the demo data looks biologically interesting and link in manuscripts that show the interesting assocaitions. DO NOT steal from novel manuscript findings. 

Discussion questions:

```
1.
```

```
2.
```

### 3.3 Data products

** Here we can throw any current visualizations that users can do.

General discussion questions:

```
1. What are some good questions that could be answered by using **MACARRoN**?
```

```
2. Would you expect more or less unannotated features in a metabolome from a non-mammlian host? What about from a soil sample? Why?
```

```
3. Technical question...
```

```
4. SOMETHING ELSE
```

## 4. Next Steps
This tutorial is **still in development** but we will periodically update the tutorial to include other use of **MACARRoN**. Some specific next steps include:

* Visualization of prediction results

**Check back soon for more updates!**