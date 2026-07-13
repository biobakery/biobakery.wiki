Make sure you have loaded the libraries from [the main anpan_tutorial page](https://github.com/biobakery/biobakery/wiki/anpan_tutorial)!

# ANPAN's Phylogenetic Model with StrainPhlAn trees 

# PGLMMs

Phylogenetic generalized linear mixed models (PGLMMs) are probabilistic models that account for phylogenetic structure. 

---

<h2>Table of Contents</h2>

<!-- TOC -->

- [PGLMMs](#PGLMMs)
    - [Input data](#input-data)
        - [Phylogenetic tree](#phylogenetic-tree)
        - [Metadata](#metadata)
    - [Fit the PGLMM](#fit-the-pglmm)

<!-- /TOC -->

-----


For a PGLMM with a linear regression as the base model, the model structure is as follows:

$$ y = X \beta + (1|\text{leaf}) + \epsilon $$
            
$$(1|\text{leaf}) \sim \text{MVNormal}(0, σ_p^2\Omega)$$

$$\epsilon \sim \text{Normal}(0, σ_R^2)$$

The outcome $y$ is modeled as a function of some familiar terms: covariates $X$, coefficients $\beta$, and residual noise $\epsilon$. The key addition is the phylogenetic term $(1|\text{leaf})$, which contains a "random effect" for each observation in $y$. Unlike typical random effects (which are usually independent between different levels of the random effect variable), the values in the phylogenetic term follow a pre-specified correlation structure $\Omega$, which is derived from a tree. The variability of the phylogenetic term is scaled by the "phylogenetic noise" parameter $\sigma_{phylo}$.

To understand how a tree implies a correlation structure, consider the plot below showing a phylogenetic tree and the lower triangle of the correlation matrix it implies. You can see that the clade on the left (with low inter-leaf distances between its members) forms a bright sub-block of high correlation in the matrix. The tiny clade on the far right has high inter-leaf distance between its members and the rest of the tree, so its members generally have low correlation with the rest of the leaves, exhibited by the dark band on the right of the triangle. Note that the matrix is derived solely from the structure of the tree (the black lines) -- it is not influenced by the colored outcome dots. The correlation matrix numerically quantifies the "higher inter-leaf distance → lower correlation" principle.

<img src="https://github.com/biobakery/anpan/blob/main/vignettes/vignette_figs/tree_hcm.png?raw=true" width="60%"/>

We can see in the synthetic example above that the tree clearly does impact the outcome: the two well-separated clades clearly show very different outcome values. A PGLMM evaluated on this data would easily detect such a blazing signal, so in the remainder of this section, we'll simulate a tree with an outcome that's realistically noisier and less visually obvious. After that, we'll fit the PGLMM with `anpan_pglmm()` and then examine the results.

## Input data

You can access the `metadata` and `RAxML Best Tree` file for `Anpan` input at the following link:
- Metadata File [metadata.txt](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/fastq/metadata.txt)
- RAxML Best Tree File
[RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/output/RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre). 

_*Note: If you are running this tutorial as part of a Huttenhower lab run course on the VM, the files do not need to be downloaded.*_ 

Only use the next few lines of code if you are running this tutorial in the guacamole VMs. 
```{bash}
#Move to the directory for this tutorial
mkdir ~/Tutorials/anpan
cd ~/Tutorials/anpan

# Create input and output directories and move files from the StrainPhlAn tutorial into the input
mkdir input
mkdir output
cp ../strainphlan4/pre-baked/output/RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre ./input
cp ../strainphlan4/metadata.txt ./input

#Launch R
R
```

### Phylogenetic tree

For this tutorial, we will be using the output from our [StrainPhlAn 4 Tutorial](https://github.com/biobakery/biobakery/wiki/strainphlan4). StrainPhlAn is a tool for reconstructing the dominant clade of a species within a sample. Briefly, StrainPhlAn takes all the sequences that mapped to the markers for a species in [MetaPhlAn](https://github.com/biobakery/biobakery/wiki/metaphlan4) and assesses the reads for well-covered, consistent single nucleotide level substitutions in the samples sequence compared to the reference marker. It then builds a phylogenetic tree comparing the dominant species-level clade from one sample to the entire dataset's sample-specific species, building a within-species phylogenetic tree. 

For the StrainPhlAn tutorial, a tree was constructed from `SGB4933_group` which falls into the definition for the species _Eubacterium rectale_. The trees we created and visualized indicated clear clustering by geographic region of metagenome collection. Through the phylogenetic model within ANPAN we are going to test if that clustering is significant. You can download the tree file [here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/output/).

![](https://github.com/biobakery/biobakery/blob/master/images/strainphlan4_tree_1.png)

Read the tree into the ecosystem using the `ape` library. 

```{R}
#Load the needed libraries
library(data.table)
library(ggplot2)
library(tibble)
library(dplyr)
library(ape)
library(anpan)

#read in the tree generated by StrainPhlAn - we usually work with the `*_bestTree_* file. 
tree = read.tree("./input/RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre")
```

### Metadata 

The samples that were used in StrainPhlAn were sourced from several studies from different places across the globe. Below is the metadata table from the tutorial. It can also be downloaded from [here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/fastq/). 


| Sample | Study | Country |
| ------------- | ------------- | ------------- |
| CMD64776337ST-21-0 | ZellerG\_2014 | DEU|
| G78505 | VatanenT\_2016 | RUS |
| G88884 | SchirmerM\_2016 | NLD |
| G88970 | SchirmerM\_2016 | NLD |
| G89027 | SchirmerM\_2016 | NLD |
| H2M514903 | LiJ\_2017 | CHN |
| H3M518116 | LiJ\_2017 | CHN |
| HD-1 | QinN\_2014 | CHN |
| HD-5 | QinN\_2014 | CHN |
| HV-6 | QinN\_2014 | CHN |
| LD-48 | QinN\_2014 | CHN |
| M1.42.ST | BritoIL\_2016 | FJI |
| M2.48.ST | BritoIL\_2016 | FJI |
| M2.58.ST | BritoIL\_2016 | FJI |
| N021 | WenC\_2017 | CHN |
| RA023 | WenC\_2017 | CHN |
| S353 | KarlssonFH\_2013 | SWE |
| SID530054 | FengQ\_2015 | AUT |
| SRS011302 | HMP\_2012 | USA |
| SZAXPI003417-4 | YuJ\_2015 | CHN |
| T2D-025 | QinJ\_2012 | CHN |
| T2D-063 | QinJ\_2012 | CHN |
| T2D-105 | QinJ\_2012 | CHN |
| W1.27.ST | BritoIL\_2016 | FJI |
| YSZC12003_36795 | XieH\_2016 | GBR |

For ANPAN to run correctly we will need to have a binary outcome variable, which does not exist in this metadata yet, here we are going to break the metadata into the metagenomes sourced from the Asian continent (`A`) vs. all others (`other`). We are doing this to test if there is a geographic signal within this clade, which has already been well researched as shown in this [manuscript](https://pubmed.ncbi.nlm.nih.gov/32513234/), previously. Typically the outcome from this model will be something like case/control. 

Next, we will read in and format the metadata to work with ANPAN.

```{R}
#read in the metadata 
meta = read.csv("./input/metadata.txt", header = T, sep = "\t")

#Add a column for our binary outcome
meta$continent = ifelse(meta$Country == "CHN" | meta$Country == "FJI", "A", "other")
meta$continent = factor(meta$continent, levels = c("A", "other"))
#We do not want to include the referenced in the analysis since our metadata does not include where those isolates where collected from. 
meta = subset(meta, Country != "Ref")



#check that your tip.labels are in the metadata
intersect(meta$SampleID, tree$tip.label)
names(meta) = c("sample_id", "country", "continent")
#Our sample labels do match our metadata! 

```

## Visualize your tree

You can "see" your data the same way that Anpan will using the `plot_outcome_tree` function:

```
plot_outcome_tree(tree, meta, covariates=NULL, outcome="continent")
```

![8bc507d3-37ca-44f9-a751-1f1f9a76544e](https://github.com/user-attachments/assets/78199404-8a0b-4ae4-bab4-1e8b714a3d38)

Note that it retains the same structure as our input, but with a few tips removed (those that were originally derived from reference genomes) and with binary labels indicating the Asian or another continent.

**Question:** Does it look like continent is associated with phylogenetic structure? How much this impact subsequent analysis?

## Fit the PGLMM

The code chunk below shows how to use `anpan_pglmm()` to fit a PGLMM that examines these data for phylogenetic patterns while adjusting for (possible) covariates, here we do not have any covariates to provide but you could use the `covariates` parameter. It will take a couple of minutes to run. By default `anpan_pglmm` regularizes the noise ratio `sigma_phylo / sigma_resid` with a Gamma(1,2) prior and runs a leave-one-out model comparison against a "base" model that doesn't have the phylogenetic component. The default `family = "gaussian"` argument means the residual error is normally distributed. For this example, we switch to `family = "binomial"` since we have a binary outcome and thus run a phylogenetic logistic regression. 

```{R}
#Running ANPAN 
##Required: 
###column called "sample_id" with matching labels to the tips. We set this up in the metadata section. If you have strings you want to remove the tip labels (e.g. the _bowtie2 that is added by the bioBakery workflows) you can add that string to the parameter `trim_pattern =` (`trim_patter = "_bowtie2`).
###the `reg_noise` parameter has to be set to FALSE (F) if you are working with a binomial model. 
###For a binary outcome the outcome variable has to be a factor with two levels in your metadata. (e.g. use the `factor` function in R to set that column and the `levels` for the variables)

meta$continent = factor(meta$continent)

results_anpan = anpan_pglmm(meta, tree, out_dir = "./test_anpan", outcome = "continent",
            family = 'binomial',
            bug_name        = "E.rectale",
            reg_noise       = F,
            loo_comparison  = TRUE,
            run_diagnostics = FALSE,
            refresh         = 500,
            show_plot_tree  = T,
            show_post       = T)

```

This model finds that there is a significant improvement in predicting the outcome after the addition of a phylogenetic signal, given the sample size the improvement is modest (less than 4). Thus, within this species, there are distinct sub-clades or strains of E. rectale by geographic collection site, but the model can't fully differentiate between the strains by location.

See the [tutorial with synthetic data](https://github.com/biobakery/biobakery/wiki/anpan_pglmm) for a more thorough explanation of how the model is working/diagnostics.

By default, the main Anpan pglmm function will produce the covariance matrix:  

<img src="https://github.com/biobakery/biobakery/blob/master/images/anpan_tutorial_SGB4933_cormat.png?raw=true" width="40%"/> 

You can also automatically produce trees to visualize within `anpan_pglmm` by setting `show_plot_tree  = T` and `show_post = T` to True as shown above. The results should look like this: where you can visually observe the posterior effect dipping toward one of the binary inputs max.

<img src="https://github.com/biobakery/biobakery/blob/master/images/anpan_tutorial_SGB4933.png?raw=true" width="60%"/> 

Or you can use the plotting function where you can again "see" the data in the same way that Anpan does by visualizing the tree as above, but also including the estimated posterior phylogenetic effects on each tip:

```
plot_tree_with_post(tree_file  = tree,
                    meta_file  = results_anpan$model_input,
                    fit        = results_anpan$pglmm_fit,
                    covariates =  NULL,
                    outcome    = "continent",
                    color_bars = F,
                    ladderize = T,
                    omit_na = T, 
                    labels     = levels(results_anpan$model_input$sample_id))
```
Note: for the `levels` and `meta_file` it is more correct to use the Anpan object that stores the results than reverting to the original metadata file to ensure correct mapping of the data to the tips. The example above uses the Anpan object as an example.   