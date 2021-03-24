<h1>Welcome to the MACARRoN tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks for p**R**ediction of **N**ovel bioactives) is a tool for systematic analysis of microbiome-associated metabolomes for identification of novel, potentially bioactive small molecules. It leverages guilt-by-association i.e. covariance with a known metabolite to ecologically and biochemically annotate several thousand unknown features in metabolomes. To prioritize metabolites, it integrates ranks from multiple environmental or phenotypic indicators of bioactivity i.e. abundance and significant association with a condition (effect size and q-value). MACARRoN is currently being developed as an open source R package.

**For more information about the method and its associated publication, visit [our summary page](https://huttenhower.sph.harvard.edu/macarron/) and read the [MACARRoN User Manual](https://github.com/biobakery/MACARRoN).** 

**If you use** this tool please cite our manuscript: Bhosle A, Bae S, Zhang Y, Chun E, Avila-Pacheco J, Geistlinger L, Waldron L, Clish C, Xavier R, Vlamakis H, Franzosa EA, Garrett WS*, Huttenhower C*. **Identifying Novel Bioactive Metabolites in Inflammatory Bowel Disease**. _Under construction_. (2021)

**If you have questions** about this tool please use our forum: [**MACARRoN** forum](https://forum.biobakery.org/c/microbial-community-profiling/macarron/37)

---

<h2>Contents</h2>

<!-- TOC -->
- [1. Setup](#1-setup)  
  - [1.1 Requirements](#11-requirements)  
  - [1.2 Installation](#12-installation)  
- [2. Motivation](#2-motivation)  
- [3. Running MACARRoN](#3-running-macarron)  
  - [3.1 Input data](#31-input-data)  
  - [3.2 Clustering and prioritizing metabolites](#32-clustering-and-prioritizing-metabolites)  
    - [3.2.1 Clustering](#321-clustering)  
    - [3.2.2 Prioritizing](#322-prioritizing)  
  - [3.3  Data products](#33-data-products)
- [4. Next Steps](#4-next-steps)

-----

<h2>Overview</h2>

![workflow.png](https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_workflow.png)

-----

## 1. Setup

### 1.1 Requirements 

**MACARRoN** is an R package that can be run as a set of R functions or via a command line wrapper.
Required R libraries include: `optparse` ,`logging` , `data.table` , `ff` , `ffbase` , `dynamicTreeCut` , `plyr` , `psych` , `ggplot2` . Install instructions are listed below. 

### 1.2 Installation

If only running from the command line, you do not need to install the **MACARRoN** package but you will need to install the **MACARRoN** dependencies.   


**Note:** If you are running this tutorial as part of a short course **MACARRoN** is already preinstalled on the VM.

### From the command line ###

1. Download the source: [MACARRoN.master.zip] (https://github.com/biobakery/MACARRoN/archive/master.zip)
2. Decompress the download:
    * ``$ tar xzvf MACARRoN-master.zip``
3. Install the Bioconductor dependencies: SummarizedExperiment, BiocParallel, DelayedArray, WGCNA, Maaslin2 and ComplexHeatmap.
4. Install the CRAN dependencies:
    * ``$ R -q -e "install.packages(c('optparse','logging','data.table','ff','ffbase','dynamicTreeCut','plyr','psych', 'ggplot2'), repos='http://cran.r-project.org')"``
5. Install the MACARRoN package (only required if running as an R function).

### From R ###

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

## 2. Motivation 

Untargeted approaches (e.g.LS-MS) applied to quantify microbial community metabolomes provide spectral data for several tens of thousands of features (e.g. small molecule metabolites). Typically, spectral features can be clustered based on chromatographic retention time and mass of the given compound (m/z), and then putative chemical annotations can be assigned to a small subset of clusters via mass-matching with internal references (standards) or public databases such as the [Human Metabolome Database (HMDB)](https://hmdb.ca/) and [Metlin](https://metlin.scripps.edu/landing_page.php?pgcontent=mainPage). However, More than 50% of the features that have been detected in a typical gut metabolome are unknown compounds, which comprises the chemical _dark matter_ of metabolomes.

**Discussion questions:**
```
1. What mechanisms would you use to assign annotations to the `dark matter` of a metabolome? Why?
```

```
2. Why is does much of a metabolome fall into the `dark matter`? 
```

```
3. How many metabolites in our demo data are annotated?
```

_Hint_ use `grep` to find the annotated metabolites in the XXX file

## 3. Running **MACARRoN**

**MACARRoN** is a systematic single function workflow which:
**1.** Selects features that are prevalent in at least one of the specified phenotypes/environmental conditions (Filtering)
**2.** Transfers putative biological annotation to unknown features based on guilt-by-association (Clustering)
**3.** Quantitatively evaluates indicators of bioactivity. This includes each metabolites abundance and prevalence (ecological), associations with the question of interest (e.g. disease activity)(epidemiological) and the delta m/z (biochemical) (Step 1: Prioritization)
**4.** Prioritizes features as potential bioactive metabolites by integrating ranks from all properties and creating a feature meta-rank (Step 2: Prioritization)  

### 3.1 Input data

For input to **MACARRoN** you will need the following files:

- [Chemical classifications](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/chemical_classification.csv)    
  * This file includes XYZ <-- Amrisha  
- [Metabolite abundances](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/hmp2_feature_abundances.csv)  
  * This is a feature by sample table with the count data for each metabolite. (@Amrisha does this need to be in a certain orientation?)  
- [Metabolite annotations](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/hmp2_feature_annotations.csv)  
  * The metabolite annotations file contains XYZ information    
- [Metadata](https://github.com/biobakery/MACARRoN/blob/master/inst/extdata/hmp2_metadata.csv)
  * Sample by metadatum of interest feature table to establish the epidemiology priority of each metabolite and allow for filterting.   

**Note:** If you are running this as part of a short course these are already loaded into VM at `~/Tutorials/macarron/input/` and pre-run output is stored in `~/Tutorials/macarron/demo_output/`

### 3.2 Clustering and prioritizing metabolites

Running **MACARRoN** requires only one command either in `R` or on the `command line`.   

The optional flags are default settings for **MACARRoN** include:
```
List of any optional flags
```

Command Line:
```
<Enter command>
```

When **MACARRoN** is running sucessfully you will see:
```
<Enter verbose output of MAC>
```

R:
```
<Enter command>
```

When **MACARRoN** is running sucessfully you will see:
```
<Enter verbose output of MAC>
```


#### 3.2.1 Clustering

To transfer annotations amoung a module of features, features were clustered into co-varying (i.e., correlated using `dicor`) abundance-based modules, such that unknown features could be associated with at least one annotated metabolite. We choose this method because in a [previous study](https://pubmed.ncbi.nlm.nih.gov/30531976/) co-varying metabolites were found to be 15x more likely to belong to the same chemical class. Thus, co-variation likely indicates a similar source and trajectory through the ecosystem. Further, for each module, the feature with the highest abundance (annotated metabolite wherever available) were chosen as the anchor.

Now let's run you through the output of clustering from **MACARRoN**:
```
<Command to check out the output>
```

```
<Insert demo output>
```

Here you see XYZ. The demo data clustered into XXX modules of which XXX included a annotated metabolite.

Discussion questions:
```
1.
```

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