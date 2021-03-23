<h1>Welcome to the MACARRoN tutorial</h1>

**MACARRoN** (**M**etabolome **A**nalysis and **C**ombined **A**nnotation **R**anks for p**R**ediction of **N**ovel bioactives) is a tool for systematic analysis of microbiome-associated metabolomes for identification of novel, potentially bioactive small molecules. It leverages guilt-by-association i.e. covariance with a known metabolite to ecologically and biochemically annotate several thousand unknown features in metabolomes. To prioritize metabolites, it integrates ranks from multiple environmental or phenotypic indicators of bioactivity i.e. abundance and significant association with a condition (effect size and q-value). MACARRoN is currently being developed as an open source R package.

**For more information about the method and its associated publication, visit [our summary page](https://huttenhower.sph.harvard.edu/macarron/) and read the [MACARRoN User Manual](https://github.com/biobakery/MACARRoN).** 

---

<h2>Contents</h2>

<!-- TOC -->
- [1. Setup](#1-setup)  
  * [1.1 Requirements](#1.1-requirements)  
  * [1.2 Installation](#1.2-installation)  
- [2. Motivation](#2-motivation)  
- [3. Running MACARRoN](#3-running)  
  * [3.1 Input data](#3.1-input)  
  * [3.2 Clustering and pirporitizing metabolites](#3.2-clustering)  
    * [3.2.1 Clustering](#3.2.1-clustering)  
    * [3.2.2 Prioritizing](3.2.2-priritizing)  
- [4. Next Steps](#4-next)

-----

<h2>Overview</h2>

![workflow.png](https://github.com/biobakery/biobakery/blob/master/images/MACARRoN_workflow.png)

-----

## 1. Setup

### 1.1 Requirments 

**MACARRoN** is an R package that can be run as a set of R functions or via a command line wrapper.
Required R libraries include: `optparse` ,`logging` , `data.table` , `ff` , `ffbase` , `dynamicTreeCut` , `plyr` , `psych` , `ggplot2` . Install instructions are listed below. 

### 1.2 Installation

If only running from the command line, you do not need to install the **MACARRoN** package but you will need to install the **MACARRoN** dependencies.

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

Untargeted approaches (e.g.LS-MS) applied to quantify microbial community metabolomes provide spectral data for several tens of thousands of features (e.g. small molecule metabolites). Typically, spectral features can be clustered based on chromatographic retention time and mass (m/z), and then putative chemical annotations can be assigned to a small subset of clusters via mass-matching with internal references (standards) or public databases such as the [Human Metabolome Database (HMDB)](https://hmdb.ca/) and [Metlin](https://metlin.scripps.edu/landing_page.php?pgcontent=mainPage). However, More than 50% of the features that have been detected in a typical gut metabolome are unknown compounds, which comprise the _dark matter_ of metabolomes.

**Discussion questions:**
```
1. What mechanisms would you use to assign annotations to the 'dark matter' of a metabolome? Why?
```

```
2. Why is does much of a metabolome fall into the 'dark matter'? 
```

## 3. Running **MACARRoN**

### 3.1 Input data

### 3.2 Clustering and prioritizing metabolites

#### 3.2.1 Clustering

#### 3.2.2 Prioritizing 

### 3.3 Data products

## 4. Next Steps
This tutorial is **still in development** but we will periodically update the tutorial to include other use of MelonnPan. Some specific next steps include:

* Visualization of prediction results

**Check back soon for more updates!**