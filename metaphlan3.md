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
  * [**bowtie2out file as input**](#bowtie2out-file-as-input)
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
[SRS014476-Supragingival\_plaque.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt)

This file contains the intermediate mapping results to unique sequence
markers.

Alignments are listed one per line in tab-separated columns of read and
reference marker: :

    $ less -S SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt

<img src="https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_bowtie2out.png" width= 375>

**File 2:**
[SRS014476-Supragingival\_plaque\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014476-Supragingival_plaque_profile.txt)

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
*The fourth column lists additional species for cases where the metagenome profile contains clades that represent multiple species merged into a single representative

------------------------------------------------------------------------

-   **What do the parts of the read identifiers in the first column of
    the first, per-read/marker output file indicate?**
-   **What do the parts of the gene identifiers in the second column of
    the first, per-read/marker output file indicate?**
-   **Since the second, per-clade abundance output file is already
    normalized, you never need to sum-normalize these relative
    abundances. However, if you tried to, what would the sum of all
    clades' relative abundances be?**

------------------------------------------------------------------------

### **bowtie2out file as input**

If available, it is recommended to use the bowtie2out file as an input to MetaPhlAn as it significantly speeds up metagenomic profiling. Let us delete the **File 2** we created in the previous step and use the bowtie2out file (**File1**) to regenerate it. Notice that we will have to change the `--input_type` argument

    $ rm -f SRS014476-Supragingival_plaque_profile.txt
    $ metaphlan SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt --input_type bowtie2out > SRS014476-Supragingival_plaque_profile.txt
    $ ls -ltr

### **Run on multiple cores**

When available, MetaPhlAn can take advantage of multiple cores using
the `nproc` flag: :

    $ metaphlan SRS014459-Stool.fasta.gz --input_type fasta --nproc 4 > SRS014459-Stool_profile.txt

------------------------------------------------------------------------

-   **Under typical circumstances, how many cores (threads) should you
    ask MetaPhlAn to use?**

------------------------------------------------------------------------

### **Run multiple samples**

Each MetaPhlAn execution processes exactly one sample, but the
resulting single-sample analyses can easily be combined into an
abundance table spanning multiple samples. Let's finish the last four
samples from the input files tutorial section: 

    $ metaphlan SRS014464-Anterior_nares.fasta.gz --input_type fasta --nproc 4 > SRS014464-Anterior_nares_profile.txt
    $ metaphlan SRS014470-Tongue_dorsum.fasta.gz --input_type fasta --nproc 4 > SRS014470-Tongue_dorsum_profile.txt
    $ metaphlan SRS014472-Buccal_mucosa.fasta.gz --input_type fasta --nproc 4 > SRS014472-Buccal_mucosa_profile.txt
    $ metaphlan SRS014494-Posterior_fornix.fasta.gz --input_type fasta --nproc 4 > SRS014494-Posterior_fornix_profile.txt

Alternatively, if you are familiar with shell syntax, you can loop over all input files:

    $ for i in SRS*.fasta.gz
    > do
    >     metaphlan $i --input_type fasta --nproc 4 > ${i%.fasta.gz}_profile.txt
    > done

Either way, you will now have a complete set of six profile output files
and six intermediate mapping files. If you'd like to skip this step to
speed things up, the 12 demo file outputs can be downloaded from the
following links (click the link and then right-click on the preview page
to select "Save as...", or copy the URL to download on a server).

**Profile output files**

-   [SRS014459-Stool\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014459-Stool_profile.txt)
-   [SRS014464-Anterior\_nares\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014464-Anterior_nares_profile.txt)
-   [SRS014470-Tongue\_dorsum\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014470-Tongue_dorsum_profile.txt)
-   [SRS014472-Buccal\_mucosa\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014472-Buccal_mucosa_profile.txt)
-   [SRS014476-Supragingival\_plaque\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014476-Supragingival_plaque_profile.txt)
-   [SRS014494-Posterior\_fornix\_profile.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014494-Posterior_fornix_profile.txt)

**Intermediate mapping output files**

-   [SRS014459-Stool.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014459-Stool.fasta.gz.bowtie2out.txt)
-   [SRS014464-Anterior\_nares.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014464-Anterior_nares.fasta.gz.bowtie2out.txt)
-   [SRS014470-Tongue\_dorsum.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014470-Tongue_dorsum.fasta.gz.bowtie2out.txt)
-   [SRS014472-Buccal\_mucosa.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014472-Buccal_mucosa.fasta.gz.bowtie2out.txt)
-   [SRS014476-Supragingival\_plaque.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014476-Supragingival_plaque.fasta.gz.bowtie2out.txt)
-   [SRS014494-Posterior\_fornix.fasta.gz.bowtie2out.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan3/output/SRS014494-Posterior_fornix.fasta.gz.bowtie2out.txt)

Finally, the MetaPhlAn distribution includes a utility script that will
create a single tab-delimited table from these files: :

    $ merge_metaphlan_tables.py *_profile.txt > merged_abundance_table.txt

-   [merged\_abundance\_table.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/output/merged_abundance_table.txt)

The resulting table can be opened in Excel, any gene expression analysis
program, `less` (example below), or visualized graphically as per
subsequent tutorial sections. :

    $ less -S merged_abundance_table.txt

![](https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_merged_abundance.png)

------------------------------------------------------------------------

-   **How might you convert these relative abundance measures to
    pseudo-RPKs that are sensitive to each sample's read depth?**
-   **In what important ways does analysis of a relative abundance table
    differ from that of a gene expression (microarray or RNA-seq)
    transcript table? In what ways are they similar?**
-   **Under what circumstances is this tab-delimited text data format
    particularly efficient or inefficient? Is this likely to be a
    problem for species-level taxonomic profiles?**

------------------------------------------------------------------------

## **Visualize results**
---------------------

### **Create a heatmap with hclust2**

A heatmap is one way to visualize tabular abundance results such as
those from MetaPhlAn. The plotting tool we'll use here, `hclust2`, is a
convenience script that can show any, some, or all of the microbes or
samples in a MetaPhlAn table. In this tutorial we will plot the heatmap
for all of the samples.

**If you're using this tutorial from the** [bioBakery
VM](https://bitbucket.org/biobakery/biobakery) **(locally or on the
cloud), hclust2 is already installed!** Otherwise, you can install
hclust2 and other bioBakery tools automatically with
[Conda](https://docs.conda.io/en/latest/). :

    $ conda install -c biobakery hclust2

This will install hclust2 and all of its dependencies.

Alternatively, you can manually install hclust2 from source by
[downloading hclust2](https://bitbucket.org/nsegata/hclust2/get/tip.zip)
and then installing the hclust2 dependencies (numpy, pandas, biopython,
scipy, and matplotlib).

------------------------------------------------------------------------

**Step 1:** Generate the species only abundance table

Run the following command to create a species only abundance table,
providing the abundance table (
[merged\_abundance\_table.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/metaphlan2/output/merged_abundance_table.txt)
) created in prior tutorial steps: :

    $ grep -E "(s__)|(^ID)" merged_abundance_table.txt | grep -v "t__" | sed 's/^.*s__//g' > merged_abundance_table_species.txt

There are three parts to this command. The first grep searches the file
for the regular expression `"(s__)|(^ID)"` which matches to those lines
with species information and also to the header. The second grep does
not print out any lines with strain information (labeled as `t__`). The
sed removes the full taxonomy from each line so the first column only
includes the species name.

The new abundance table
([merged\_abundance\_table\_species.txt](https://github.com/biobakery/biobakery/blob/master/demos/biobakery_demos/data/metaphlan3/output/merged_abundance_table_species.txt))
will contain only the species abundances with just the species names
(instead of the full taxonomy).

The first few lines of the file will look like: 

    ID	SRS014459-Stool_profile	SRS014464-Anterior_nares_profile	SRS014470-Tongue_dorsum_profile	SRS014472-Buccal_mucosa_profile	SRS014476-Supragingival_plaque_profile	SRS014494-Posterior_fornix_profile
    Actinomyces_graevenitzii	0.0	0.0	0.85102	0.0	0.0	0.0
    Corynebacterium_matruchotii	0.0	0.0	0.0	0.0	58.21595	0.0
    Corynebacterium_pseudodiphtheriticum	0.0	14.07759	0.0	0.0	0.0	0.0
    Rothia_dentocariosa	0.0	0.0	0.0	0.0	32.10966	0.0
    Bacteroides_cellulosilyticus	3.82206	0.0	0.0	0.0	0.0	0.0
    Bacteroides_massiliensis	10.61295	0.0	0.0	0.0	0.0	0.0
    Bacteroides_ovatus	4.08051	0.0	0.0	0.0	0.0	0.0
    Bacteroides_stercoris	12.82765	0.0	0.0	0.0	0.0	0.0
    Parabacteroides_distasonis	3.7393	0.0	0.0	0.0	0.0	0.0

------------------------------------------------------------------------

-   **Why is it useful to visualize (and particularly to cluster) only
    the "tips" of the taxonomic tree?**

------------------------------------------------------------------------

**Step 2:** Generate the heatmap

Next generate the species only heatmap by running the following command:


    $ hclust2.py -i merged_abundance_table_species.txt -o abundance_heatmap_species.png --ftop 25 --f_dist_f braycurtis --s_dist_f braycurtis --cell_aspect_ratio 0.5 -l --flabel_size 6 --slabel_size 6 --max_flabel_len 100 --max_slabel_len 100 --minv 0.1 --dpi 300

The command above includes options to select the top 25 features, use
Bray-Curtis as the distance measure both between samples and between
features (microbes), set the ratio between the width/height of cells to
0.5, use a log scale for assigning heatmap colors, set the sample and
feature label size to 6, set the max sample and feature label length to
100, select the minimum value to display as 0.1, and select an image
resolution of 300 (in that order!).

Open the resulting heatmap
([abundance\_heatmap\_species.png](https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_abundance_heatmap.png))
to take a look. If you generated it on your local computer, just double
click. If you're using a server with just a terminal interface, you
might have to transfer the file locally first using a tool like `scp`.
If you're using a server with a graphical interface, you can open the
file using a command like `see abundance_heatmap_species.png`). Using
any of these methods, the results should look like:

<img src = "https://github.com/biobakery/biobakery/blob/master/images/MetaPhlAn3_tutorial_abundance_heatmap.png" width=350>

Notice that due to the very large differences between body site
communities in the human microbiome, we can still easily see
site-specific species despite the small demonstration input files (each
is subsampled to only 10,000 reads for efficiency).

------------------------------------------------------------------------

-   **Which microbes are most abundant at each body site in these
    demonstration data?**
-   **Under what circumstances is log-scaling the heatmap abundance
    colors good? When might it be bad (i.e. visually deceptive)?**
-   **Why do we show only the 25 most abundant features in this
    example?**

------------------------------------------------------------------------