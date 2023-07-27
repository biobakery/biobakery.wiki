**StrainPhlAn 4.0 tutorial** 
========================

StrainPhlAn is a tool for strain-level resolution of species across large sample sets, based on single nucleotide polymorphisms (SNPs) within conserved and unique species marker genes, as established in MetaPhlAn. StrainPhlAn v4 improves over v3 by relying on the SGB definition of species as defined in this [manuscript by Pasolli et. al.](https://pubmed.ncbi.nlm.nih.gov/30661755/), allowing additional species and thus strain-level resolution. 

The first step in the StrainPhlAn workflow is to run
[MetaPhlAn 4.0](https://huttenhower.sph.harvard.edu/metaphlan4).

-   For information on the first generation of StrainPhlAn, see the [StrainPhlAn v1 tutorial](https://github.com/biobakery/biobakery/wiki/strainphlan1).
-   For information about the last version of StrainPhlA, see the [StrainPhlAn v3 tutorial](https://github.com/biobakery/biobakery/wiki/StrainPhlAn3)
-   For information on MetaPhlAn 4.0, see the [MetaPhlAn User Manuals](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-4).
-   Please direct questions to the [bioBakery forum](https://forum.biobakery.org/).
-   For additional information, see the [StrainPhlAn User Manual](https://github.com/biobakery/MetaPhlAn/wiki/StrainPhlAn-4).

------------------------------------------------------------------------

Table of contents

- [**Overview**](#overview)
- [**Installation**](#installation)
  * [**With MetaPhlAn 4**](#with-metaphlan4)
- [**How to run**](#how-to-run)
- [**Visualize results**](#visualize-results)
  * [**Visualization with ETE**](#visualization-with-ete)
  * [**Visualization with GraPhlAn**](#visualization-with-graphlan)
  * [**Visualization with ggtree**](#visualization-with-ggtree)

------------------------------------------------------------------------

# **Overview**
-------------

The following figure shows the workflow of StrainPhlAn.

[![StrainPhlAn.png](https://github.com/biobakery/biobakery/blob/master/images/2560115261-StrainPhlAn.png)](https://github.com/biobakery/biobakery/blob/master/images/2560115261-StrainPhlAn.png)

------------------------------------------------------------------------

# **Installation** 
--------------------

**NOTE** if you are running StrainPhlAn in bioBakery (either locally in
the VM or in Google Cloud) than you do not need to install StrainPhlAn
because StrainPhlAn and its dependencies are already preinstalled. You
can then proceed to the **How to run** section.

### **With MetaPhlAn 4**

StrainPhlan 4 must be installed together with MetaPhlan 4. You can found the
installation instructions
[here](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-4).

------------------------------------------------------------------------

## **How to run**

Follow these steps to learn how to process a set of 25 samples with
StrainPhlAn. For the purpose of this tutorial, we will use the following
set of 25 input files that have been subsampled for rapid analysis.
These 25 files are stool microbiome shotgun sequence files from 14
different projects, and 9 different countries. StrainPhlAn can take as
input `.fasta`, `.fastq`, `.fasta.gz`, and `.fastq.gz` files. Download
[here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/fastq/)
the set of 25 demo files to get started on the tutorial.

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


------------------------------------------------------------------------

-   **Why is it more informative to perform strain tracking on a
    collection of related metagenomes, rather than a single metagenome,
    or metagenomes from extremely different environments?**

------------------------------------------------------------------------

There are four steps to run the subsequent StrainPhlAn analysis.

## **Step 1:** Run MetaPhlAn

***Note: Skip this step in live tutorials on the VM build***

The first step is to run MetaPhlAn 4 to obtain the sam output files. The
sam files contain the alignment information from mapping the reads of
each sample against the MetaPhlAn 4 marker database. For that, run the
following Script:

    mkdir -p sams
    mkdir -p bowtie2
    mkdir -p profiles
    for f in input/*
    do
        echo "Running metaphlan 4.0 on ${f}"
        bn=$(basename ${f%fastq.bz2})
        metaphlan $f --input_type fastq -s sams/${bn}.sam.bz2 --bowtie2out bowtie2/${bn}.bowtie2.bz2 -o profiles/${bn}_profile.tsv 
    done

If you would like to run with multiple cores, add the option `--nproc`.

The sam output files generated from the commands above, can be downloaded [here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/sams/).

------------------------------------------------------------------------

-   **Why can't this step use the "simple" bowtie2 intermediate files
    that MetaPhlAn saves by default?**

------------------------------------------------------------------------

## **Step 2:** Run sample\_to\_markers

Providing the sam output files, from the prior step, to the
`sample_to_markers` script will generate a marker file for each sample.
The marker files contain the consensus of unique marker genes for each
species found in the sample, which will be used for SNP profiling. Run
the command below to generate the marker files in your current working
directory:

     mkdir consensus_markers
     sample2markers.py -i sams/*.sam.bz2 -o consensus_markers --nproc 4

If you would like to run with multiple cores, add the option `--nproc`.

The marker output files generated from the commands above, can be **downloaded if you're in a hurry** [here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/consensus_markers/).

------------------------------------------------------------------------

-   **Try looking at the .pkl files using less. What happens, and why?
    What information is contained in these files, and why not store it
    as plain text?**

------------------------------------------------------------------------

## **Step 3:** Generate trees from alignments

Run StrainPhlAn to generate alignments and then trees, providing the
sample marker files and the clade reference marker file. Also provide 
some genome sequence for *E. rectale* (SGB4933_group), for comparative purposes, 
which can be downloaded
[here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/reference_genomes/):

     mkdir clade_markers
     mkdir output
     extract_markers.py -c t__SGB4933_group -o clade_markers
     strainphlan -s consensus_markers/*.pkl -m clade_markers/t__SGB4933_group.fna -r reference_genomes/*.fna.bz2 -o output -c t__SGB4933_group --phylophlan_mode fast --nproc 4

If you're in a hurry, the marker reference file can be also downloaded from [here](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/db_markers/). 

    
The output generated from the command above, can be downloaded from the
following [link](http://cmprod1.cibio.unitn.it/biobakery4/biobakery_strainphlan4/output/).

------------------------------------------------------------------------

-   **Explain the contents of the
    t\_\_SGB4933_group\_concatenated.aln file.**
-   **Explain the format and contents of the phylogenetic tree output
    file.**
-   **Explain the format and contents of the multiple alignment output
    file.**

------------------------------------------------------------------------

# **Visualize results**

The sections that follow cover some of the common methods to visualize
the results of a StrainPhlAn anlaysis. We will use the ETE Toolkit for
quick visualization online. We will also visualize StrainPhlAn trees
with the [GraPhlAn](https://github.com/biobakery/graphlan)
and the
[ggtree](http://bioconductor.org/packages/release/bioc/html/ggtree.html)
R package. **NOTE** that GraPhlAn and ggtree packages are already
preinstalled in bioBakery so you don't need to install them. We will be working from the `output` directory.

A list of tree editors for exploring phylogenetic trees can be found
[here](https://www.biostars.org/p/2438/).

Multiple sequence alignment files can be explored with the R package
[msa](https://bioconductor.org/packages/release/bioc/html/msa.html) and
interactively with [Jalview](http://www.jalview.org/).

### **Visualization with ETE**

The tree and multiple marker sequence alignment file from the previous
tutorial steps can be input together for an online visualization using
the [ETE Toolkit](http://etetoolkit.org/).

In your browser, go to the [ETE Toolkit Phylogenetic tree
viewer](http://etetoolkit.org/treeview/). Upload the tree and merged
marker alignment file from the previous tutorial steps. Select
`Condensed format` from the Alignment image type drop down menu. Click
on `View Tree!`.

The tree generated will appear as follows:

To view the example follow this [link](http://etetoolkit.org/treeview/?treeid=44bdad856808b42ba7d080d8cb9db234&algid=d8452ea38b650a0b66661143c1952333). Press `View Tree` if it doesn't immediately graph. 

### **Visualization with GraPhlAn** 

## **Step 1:** Install GraPhlAn with Homebrew: :

***Note: Skip this step in live tutorials on the VM builds***

     brew tap biobakery/biobakery
     brew install graphlan

This will install GraPhlAn and all of its dependencies.

Alternatively, you can manually install GraPhlAn from source by
[downloading
GraPhlAn](https://github.com/biobakery/graphlan/archive/1.1.3.zip)
and then installing the GraPhlAn dependencies (numpy, pandas, biopython,
scipy, and matplotlib). **NOTE** that if you are running this tutorial
in the bioBakery VM then you do not need to install GraPhlAn because
GraPhlAn and its dependencies are already preinstalled.

## **Step 2:** Visualize the results with GraPhlAn

First add the metadata to your tree. Download the
[metadata.txt](https://github.com/biobakery/biobakery/tree/master/test_suite/biobakery_tests/data/strainphlan2/metadata.txt) ***Needs changed***
file for the steps that follow, which should be run from within the output folder. :

     add_metadata_tree.py --ifn_trees RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre --ifn_metadata ../metadata.txt

Next provide the tree with metadata to create a dendrogram. :

     plot_tree_graphlan.py --ifn_tree RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre.metadata  --colorized_metadata Country --leaf_marker_size 60 --legend_marker_size 60

The resulting image is shown below:

![](https://github.com/biobakery/biobakery/blob/master/images/995903522-RAxML_bestTree.s__Eubacterium_rectale.StrainPhlAn2.tre.metadata.png)

### **Visualization with ggtree**

Follow these steps to create dendrograms and an ordination plot using
StrainPhlAn output files, ggtree and distmat.

**Step 1:** Install R and the following dependencies:

-   optparse
-   ggplot2
-   ggtree
-   RColorBrewer
-   vegan

**Step 2:** Generate dendrogram

Run the following script from within the output folder, to generate two dendrograms, providing the
output tree from StrainPhlAn along with a metadata file. Download the
[metadata.txt](https://github.com/biobakery/biobakery/tree/master/test_suite/biobakery_tests/data/strainphlan2/metadata.txt)
file for the steps that follow. :

     strainphlan_ggtree_vis.R RAxML_bestTree.t__SGB4933_group.StrainPhlAn4.tre ../metadata.txt t__SGB4933_group.StrainPhlAn4_concatenated.aln strainphlan_tree_1.png strainphlan_tree_2.png

The dendrogram created will look like the following images:

![](https://github.com/biobakery/biobakery/blob/master/images/strainphlan4_tree_1.png)

Here we are decorating the dendrogram with Country metadata.

![](https://github.com/biobakery/biobakery/blob/master/images/strainphlan4_tree_2.png)

The second dendrogram is also decorated with a slice of the multiple
sequence alignment of unique gene marker sequences, where colors in the
alignment reveal SNPs.

**Step 3:** Generate an ordination plot.

Next, we can use the multiple sequence alignment file to generate a
phylogenetic distance matrix that contains the pairwise nucleotide
substitution rate between strains. We will use the `distmat` function
from the EMBOSS package. **NOTE** that if you are running the analysis
in bioBakery then you do not need to install `distmat` because EMBOSS is
already installed. Otherwise you can generate a distance matrix using
the online implementation of
[distmat](http://www.bioinformatics.nl/cgi-bin/emboss/distmat). Once we
have the distance matrix, we will use it to perform PCoA (Principal
Coordinate Analysis).

Enter this command from your terminal: :

     distmat

Following this command provide the MSA input file.

-   `Create a distance matrix from a multiple sequence alignment`
-   `Input aligned sequence set: t__SGB4933_group.StrainPhlAn4_concatenated.aln`

When prompted for the correction method, enter `2` (Kimura 2-parameter).

When prompted for output file, press the `Enter` key to accept the
default name `[strainphlan4_concatenated.distmat]`.

The values in the distance matrix represent the nucleotide substitution
rate, i.e. the number of substitutions per 100 nucleotides of sequence
between a given pair of samples.

------------------------------------------------------------------------

-   **How does the Kimura 2-parameter distance differ from counting the
    number (or percentage) of non-identical sites in an alignment of two
    nucleotide sequences?**
-   **Given that 97% nucleotide identity is a common threshold for
    defining that two genomes derive from the same species, are the
    distances that you're measuring here reasonable for strains of the
    *same* species?**

------------------------------------------------------------------------

Now run the following command to generate an ordination plot from the
distance matrix: :

     strainphlan_ordination_vis.R strainphlan4_concatenated.distmat ../metadata.txt strainphlan_ordination.png

The plot created will look like that below:

![](https://github.com/biobakery/biobakery/blob/master/images/ordination_strainphlan4_tutorial.png)

----

-   **What do you observe about the relative similarity of strains in
    this visualizations?**
-   **In particular, how do strains from the same country compare to
    those from other countries?**
-   **How does the reference strain compare to the metagenomic
    strains?**
-   **How might you assign a measure of statistical confidence to your
    answers above?**
-   **Which visualization method do you prefer? What are the strengths
    and limitations of the different visualization methods?**

------------------------------------------------------------------------

If you are interested in running some statistics on the trees built by StrainPhlAn to check for phylogenetic differences in sample outcomes, please check out our [ANPAN phylogenetic tutorial](https://github.com/biobakery/biobakery/wiki/ANPAN_StrainPhlAn).