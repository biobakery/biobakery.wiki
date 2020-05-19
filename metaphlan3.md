**MetaPhlAn 3.0 Tutorial**
===========================

MetaPhlAn 3.0 or [MetaPhlAn](https://github.com/biobakery/MetaPhlAn/tree/3.0) is a tool
for profiling the composition of microbial communities from metagenomic
shotgun sequencing data. This is the latest version of MetaPhlAn (Segata,2012).

- For information on the first version, see the
[MetaPhlAn1 tutorial](https://github.com/biobakery/biobakery/wiki/metaphlan1).
- For information on the second version, see the 
[MetaPhlAn2 tutorial](https://github.com/biobakery/biobakery/wiki/metaphlan2).
-   Please direct questions to the [MetaPhlAn2 biobakery support forum](https://forum.biobakery.org/c/Microbial-community-profiling/MetaPhlAn).
- For information on installation and pre-requisites, see [here](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-3.0).

If you're using this tutorial as part of a workshop, or if you'd like to
think about the algorithm and implementation details a bit, you'll
occasionally see "discussion questions" at the end of tutorial sections,
formatted like this:

-   **What is your quest?**
-   **What is your favorite color?**

------------------------------------------------------------------------------------

Table of contents

- [**Overview**](#overview)
- [**Create taxonomic profiles**](#create-taxonomic-profiles)
  * [**Input files**](#input-files)
  * [**Run a single sample**](#run-a-single-sample)
  * [**Output files**](#output-files)
  * [**Run on multiple cores**](#run-on-multiple-cores)
  * [**Run multiple samples**](#run-multiple-samples)
- [**Visualize results**](#visualize-results)
  * [**Create a heatmap with hclust2**](#create-a-heatmap-with-hclust2)
  * [**Create a cladogram with GraPhlAn**](#create-a-cladogram-with-graphlan)
- [**Create a strain-level marker-based heatmap (PanPhlAn)**](#create-a-strain-level-marker-based-heatmap--panphlan-)
- [**Additional tools**](#additional-tools)

------------------------------------------------------------------------
## **Overview**
----------------

The basic steps of MetaPhlAn are:

[![MetaPhlAn2.png](https://github.com/biobakery/biobakery/blob/master/images/2526749054-MetaPhlAn2.png)](https://github.com/biobakery/biobakery/blob/master/images/2526749054-MetaPhlAn2.png)

------------------------------------------------------------------------
**Create taxonomic profiles**
-----------------------------

MetaPhlAn accepts as input short reads from a single shotgun
metagenomic sequencing experiment and outputs the list of detected
microbes and their relative abundances.
### **Input files**

MetaPhlAn accepts metagenomic sequence in several formats, including
`.fasta`, `.fastq`, `bowtie2out` and `sam`.

To see all the input formats (and other arguments), type `metaphlan -h | less`. Use the
arrow key to move up and down. Type `q` to quit back to the prompt.


![](https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_help.png)
------------------------------------------------------------------------

-   **Which command line arguments are required?**
-   **Which optional command line arguments seem most important or most
    commonly used?**

------------------------------------------------------------------------

For the purpose of this tutorial, we will use the following set of six
input files that have been subsampled for rapid analysis:

-   [SRS014476-Supragingival\_plaque.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014476-Supragingival_plaque.fasta.gz)
-   [SRS014494-Posterior\_fornix.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014494-Posterior_fornix.fasta.gz)
-   [SRS014459-Stool.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014459-Stool.fasta.gz)
-   [SRS014464-Anterior\_nares.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014464-Anterior_nares.fasta.gz)
-   [SRS014470-Tongue\_dorsum.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014470-Tongue_dorsum.fasta.gz)
-   [SRS014472-Buccal\_mucosa.fasta.gz](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014472-Buccal_mucosa.fasta.gz)

The original files, and many others, can be downloaded from the [HMP
DACC](http://hmpdacc.org/HMASM/).

If you're running this tutorial locally (your PC/laptop), click on the links to download
each file. **NOTE** that if you are using the Google Chrome browser, it
may automatically decompress (gunzip) the gzip-ed files. The files
should download to your default `Downloads` folder location.


-   Make a new folder in your current working directory :

        $ mkdir metaphlan3_analysis
-   Use this folder for all analyses:

        $ cd metaphlan3_analysis

-   Copy files to this location from your Downloads folder:

        $ cp ~/Downloads/SRS*.fasta.gz .

If you're running this tutorial on a server or cloud instance, you can
use the `curl` or `wget` programs to download each file directly into the folder you created. Right click on each link, choose "Copy Link Address" (or equivalent), and in a terminal
type:

        $ mkdir metaphlan3_analysis
        $ cd metaphlan3_analysis
        $ curl -LO https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014476-Supragingival_plaque.fasta.gz

        or

        $ wget https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/input/SRS014476-Supragingival_plaque.fasta.gz
        
Use the `ls` command to check if the files have been correctly copied/downloaded. 
We are now ready to run MetaPhlAn.


------------------------------------------------------------------------

-   **If you're familiar with the command line and file structure, does
    it matter where you place MetaPhlAn2's input files, or where you run
    it from?**
-   **What about these input files might make them particularly
    appropriate for a short demonstration?**

------------------------------------------------------------------------

### **Run a single sample**

Here is the basic example to profile a single metagenome from raw reads.
:

    $ metaphlan SRS014476-Supragingival_plaque.fasta.gz --input_type fasta > SRS014476-Supragingival_plaque_profile.txt

### **Output files**

Running MetaPhlAn, following the example in the prior section, will
create two output files. Check what files have been created with `ls -ltr`.

**File 1:**
[SRS014476-Supragingival\_plaque.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/output/SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt)

This file contains the intermediate mapping results to unique sequence
markers.

Alignments are listed one per line in tab-separated columns of read and
reference marker: :

    $ less -S SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt

![](https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_bowtie2out.png)
**File 2:**
[SRS014476-Supragingival\_plaque\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/output/SRS014476-Supragingival_plaque_profile.txt)

This file contains the final computed organism abundances.

Organism abundances are listed one clade per line, tab-separated from
the clade's percent abundance: :

    $ less -S SRS014476-Supragingival_plaque_profile.txt

![](https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_profile.png)

* The first column lists clades, ranging from taxonomic kingdoms
(Bacteria, Archaea, etc.) through species. The taxonomic level of each
clade is prefixed to indicate its level:
`Kingdom: k__, Phylum: p__, Class: c__, Order: o__, Family: f__, Genus: g__, Species: s__`.
* The second column lists the respective NCBI Taxon IDs
* The third column lists relative abundances. Since sequence-based profiling is relative and does not provide absolute
cellular abundance measures, clades are hierarchically summed. Each
level will sum to 100%; that is, the sum of all kindom-level clades is
100%, the sum of all genus-level clades (including unclassified) is also
100%, and so forth. OTU equivalents can be extracted by using only the
species-level `s__` clades from this file (again, making sure to include
clades unclassified at this level).
*The fourth column lists additional species for cases where the metagenome profile contains clades that represent multiple species merged into a single representant
