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

1. Download the source: [MACARRoN.master.zip](https://github.com/biobakery/MACARRoN/archive/master.zip)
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

**Before** you run this command check which directory you are currently in by running `pwd`. If you doing this tutorial as part of a short course you should be in the directory `~/Tutorials/macarron/`. If you are doing this on your local computer you should be able to view the downloaded `input` directory using `ls` from your current location before running. 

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
**MACARRoN** has 7 outputs described below:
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
To transfer biologically and functionally meaningful annotations to unannotated features, **MACARRoN** clusters features based on covarying abundances (correlated using `WGCNA::bicor`) into modules. This is based on a [previous study](https://pubmed.ncbi.nlm.nih.gov/30531976/) which found that covarying metabolites are 15x more likely to belong to the same chemical class. Thus, covariation likely indicates a similar source and trajectory through the ecosystem. We use the "minimal module size" as a tunable parameter to optimize modules based on 9 measures of success. Let's take a look at the `measures_of_success_by_MMS.csv` file. 

To view this file use:
```
less -S MACARRoN_output/measures_of_success_by_MMS.csv
```

Or find the file in a Finder window and open it in a viewer like excel. Below is the data included in this file. 

|MMS|total modules|singletons|% annotated modules|% characterizable features|% successful classifications|Max classes/module|90p classes/module|Max subclasses/module|90p subclasses/module|
|--|--|--|--|--|--|--|--|--|--|
|5|74|2|8.11|8.29|50|1|0|1|0|
|10|33|7|18.18|11.16|50|1|1|1|1|
|15|19|7|26.32|19.45|100|1|1|1|1|
|20|15|9|33.33|19.45|100|1|1|1|1|
|25|13|29|38.46|21.86|100|1|1|1|1|
|30|13|29|38.46|21.86|100|1|1|1|1|

Here, we can see how measures of success vary at different MMS. Columns 2 and 3 show the **total number of modules** and unassigned features (**singletons**) respectively, at each MMS. Column 4 (**% annotated modules**) shows how many modules had at least one annotated metabolite and column 5 (**% characterizable feature**), how many features these annotated modules contain. Column 6 (**% successful classifications**) is a _sanity-check_ measure of success which shows in how many instances were replicate features of an annotated metabolite assigned to the same module. Finally, the last 4 columns control for functional heterogeneity of the modules. In the absence of a user-provided MMS, **MACARRoN** picks the first MMS at which >= 25 % modules are annotated with >= 15% characterizable features and >= 80% successfully classified annotation features. Our analyses have shown that at these parameters we can also ensure optimal functional composition of the module. The final module assignments are written to `MACARRoN_module_assignments.csv`. Within each module, the feature (annotated metabolite wherever present) with the maximum mean abundance in any of the conditions in the metadata of interest is chosen as the 'anchor metabolite'.

_If you used the `less` command type `q` to quit_

------------------------------------------------------------------------
*  **What other measures of success can you think of for module evaluation?**
*  **How big are these modules? How can we rationalize the observed size distribution?**
------------------------------------------------------------------------

#### 4.3.2 Prioritized bioactives
Next, metabolic features are prioritized for potential bioactivity based on the combined score of the following two biological concepts: (i) _ecological relevance_ which suggests that metabolite is more likely to be important to the question at hand if it is both prevalent (i.e. present) and abundant in a given dataset. This is especially true if a metabolite also exhibits (ii) _epidemiological or environmental importance_ i.e. differentially abundant in a particular phenotype or condition. For ecological relevance, we consider the **relative abundance** w.r.t the anchor metabolite as aforementioned and for condition-specific relevance,  we use MaAsLin2 to calculate the **q-value** of differential abundance. We also calculate the unadjusted **effect-size** as difference in the means of log-transformed abundances in the test condition and the control condition. Finally, we calculate ranks for each of these properties and integrate them into a meta-rank that is used to prioritize metabolic features as potential bioactives. To the user, MACARRoN provides the full list of prioritized bioactives in the `prioritized_bioactives_[condition].csv` and another file `characterizable_bioactives_[condition].csv` which contains the subset of features which are co-clustered with an annotated metabolite. Let us see the top 20 potentially bioactive metabolites.

```
$head -20 MACARRoN_output/prioritized_bioactives_CD.csv
```
Output: 
```
"","relative_abundance","effect_size","q_value","perturbation","module","standard_identifier","associated_with_standard","relative_abundance_rank","effect_size_rank","q_value_rank","meta_rank","priority_percentage","Method","RT","m.z","HMDB.ID","Metabolite","Cor.QI.Genedata","Compound","gd_RT","gd_m.z"
"F72",40.4381555864674,12.4851989143377,3.47689090224283e-07,"depleted in CD",6,"",1,867,869,863,866.326143158327,0.115074798619102,"C8-pos",7.49,795.699,"","",0.979,"C8-pos_Cluster_1909",7.499071826,795.6986541
"F74",19.4628526074018,11.2964562043978,8.7755193308939e-07,"depleted in CD",6,"",1,863,867,853.5,861.129331896784,0.230149597238205,"C8-pos",8.02,851.7614,"","",0.986,"C8-pos_Cluster_2071",8.022329298,851.7610384
"F71",15.7131790990415,11.5195862040363,8.79853106959839e-07,"depleted in CD",6,"",1,862,868,848,859.251257642458,0.345224395857307,"C8-pos",7.5,773.7169,"","",0.988,"C8-pos_Cluster_1857",7.500425459,773.7120474
"F29",2.90283162773291,10.3463949949427,3.47689090224283e-07,"depleted in CD",6,"",1,845,866,863,857.899054639115,0.46029919447641,"C8-pos",7.5,401.378,"","",0.942,"C8-pos_Cluster_0537",7.49429244,401.3812563
"F44",1.06104157434174,9.84342875527872,2.83262692137445e-07,"depleted in CD",6,"",1,828,865,865,852.30464101547,0.575373993095512,"C8-pos",8.02,455.3862,"","",0.977,"C8-pos_Cluster_0772",8.020194738,455.3858544
"F43",1.22673939245251,9.35099689326765,3.47689090224283e-07,"depleted in CD",6,"",1,832,858,863,850.780768632332,0.690448791714614,"C8-pos",7.5,441.3705,"","",0.949,"C8-pos_Cluster_0701",7.495781509,441.3698146
"F27",1.1977019719361,9.52865948845431,4.32789652942172e-07,"depleted in CD",6,"",1,831,861,860,850.436480788128,0.805523590333717,"C8-pos",8.58,401.3779,"","",0.99,"C8-pos_Cluster_0539",8.590563541,401.3775941
"F38",2.49314891476987,9.0980509061122,8.7755193308939e-07,"depleted in CD",6,"",1,843,851,853.5,849.142980470798,0.920598388952819,"C8-pos",7.5,427.3549,"","",0.979,"C8-pos_Cluster_0643",7.501693113,427.3542368
"F39",3.51917966216416,9.16996073668915,1.61039404246193e-06,"depleted in CD",6,"",1,847,854,840,846.961431628796,1.03567318757192,"C8-pos",8.01,432.4203,"","",0.988,"C8-pos_Cluster_0664",8.017561329,432.41862
"F73",7.5750524422065,9.24358572085188,1.35295570831301e-05,"depleted in CD",6,"",1,856,856,821.5,844.182472989196,1.15074798619102,"C8-pos",7.51,821.7145,"","",0.992,"C8-pos_Cluster_1981",7.521373607,821.7139879
"F21",1.59063282676457,8.92822973998392,8.79853106959839e-07,"depleted in CD",6,"",1,836,848,848,843.961904761905,1.26582278481013,"C8-pos",7.74,383.3674,"","",0.986,"C8-pos_Cluster_0472",7.757448197,383.3666941
"F137",1.12133875450428,9.14812529883077,8.79853106959839e-07,"depleted in CD",6,"",1,829,853,848,843.205668878866,1.38089758342923,"C8-pos",8.02,429.4093,"","",NA,"",NA,NA
"F592",1.68470081994535,9.34489076122973,6.47966453206923e-06,"enriched in CD",13,"",1,837,857,830,841.17883286104,1.49597238204833,"HILIC-neg",6.87,287.6116,"","",NA,"",NA,NA
"F115",0.977538163178854,9.35717617457275,5.0047257375422e-07,"depleted in CD",6,"",1,800,859,859,838.389589263928,1.61104718066743,"C8-pos",7.5,371.3583,"","",NA,"",NA,NA
"F25",6.07742319319111,8.63934636708361,1.85532040260925e-05,"depleted in CD",6,"",1,853,845,812.5,836.462137154175,1.72612197928654,"C8-pos",8.02,397.383,"","",0.988,"C8-pos_Cluster_0516",8.019979484,397.3823498
"F216",0.790730208276122,9.17219460658444,8.7755193308939e-07,"depleted in CD",6,"",1,789,855,853.5,831.332609232395,1.84119677790564,"C8-pos",7.76,636.4423,"","",NA,"",NA,NA
"F148",0.585001801440993,9.56059780637721,1.68895536659327e-07,"depleted in CD",6,"",1,769,863,866.5,830.287387469769,1.95627157652474,"C8-pos",8.02,469.4021,"","",NA,"",NA,NA
"F35",0.823926879673582,8.97767037864623,8.7755193308939e-07,"depleted in CD",6,"",1,791,849,853.5,830.168324080686,2.07134637514384,"C8-pos",7.75,418.4046,"","",0.985,"C8-pos_Cluster_0603",7.75545006,418.4038655
"F721",1,8.37678060772201,3.09981456651594e-06,"depleted in CD",6,"HMDB00908",1,810,844,836,829.743706881199,2.18642117376295,"HILIC-pos",1.69,371.3656,"HMDB00908","5alpha-Cholestanol",0.961,"HILIC-pos_Cluster_1370",1.7,371.3657927
```

Let us see which annotated metabolites and modules are found in the top 100 prioritized bioactives. For annotated metabolites, enter:
```
$head -100 MACARRoN_output/prioritized_bioactives_CD.csv | grep "HMDB" | awk -F',' '{print $1, $13, $17, $18}'
```
Output:
```
"" "priority_percentage" "HMDB.ID" "Metabolite"
"F721" 2.18642117376295 "HMDB00908" "5alpha-Cholestanol"
"F812" 3.68239355581128 "HMDB13325" "C10:2 carnitine"
"F7" 4.14269275028769 "HMDB00921" "cholestenone"
"F298" 4.7180667433832 "HMDB00874" "taurohyodeoxycholic acid/tauroursodeoxycholic acid"
"F6" 4.8331415420023 "HMDB00921" "cholestenone"
"F318" 6.32911392405063 "HMDB02121" "carnosol"
"F553" 7.94016110471807 "HMDB00251" "taurine"
"F767" 9.89643268124281 "HMDB00251" "taurine"
"F2" 11.0471806674338 "HMDB00921" "cholestenone"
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
* **What are some good questions that could be answered with **MACARRoN**?**
* **Would you expect more or less unannotated features in a metabolome from a non-mammlian host? What about from a soil sample? Why?**
* **What prevalence will you use for less rich metabolomes such as the soil metabolome?**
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

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_prioritized_features_heatmap.png" height="900" width="900">