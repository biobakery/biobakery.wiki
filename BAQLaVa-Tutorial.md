**BAQLaVa Tutorial**
===================

BAQLaVa, Bioinformatic Application of Quantification and Labeling of Viral Taxonomy, is a tool designed to perform viral community profiling on metagenomic, metatranscriptomic, or metavirome sequencing data, especially data from complex microbial communities. BAQLaVa can identify all viruses recognized by the International Committee on Taxonomy of Viruses (ICTV), as well as the many novel viruses as captured and released in the [Gut Virome Database](https://doi.org/10.1016/j.chom.2020.08.003), [RNA Viruses in Metatranscriptomes (RVMT) database](https://doi.org/10.1016/j.cell.2022.08.023), and [Benler et al 2021](https://doi.org/10.1186/s40168-021-01017-w).

#### NOTE: This tutorial corresponds to BAQLaVa v0.5

------------------------------------------------------------------------

Table of contents
============
- [**Overview**](#overview)     
- [**Running BAQLaVa**](#running-baqlava) 
- [**Module 1: Metagenomic Sample**](#module-1-metagenomic-sample) 
- [**Module 2: Metatranscriptomic Sample**](#module-2-metatranscriptomic-sample) 
- [**Module 3: Community Analysis**](#module-3-community-analysis) 

*This tutorial is short, as BAQLaVa has minimal argument options at this time. Please let us know what features you would find most useful to add next!*

**Overview**
============

BAQLaVa v0.5 intakes short sequencing reads and runs parallel reference-based searches against a set of Viral Genome Bins (VGBs). Each search is done to a set of material specific to each VGB - genetic marker regions in nucleotide search and VGB-specific ORFs in translated search. The predictions from these two searches are reconciled into one output: a BAQLaVa viral profile. 


**Preparing samples for use with BAQLaVa**
=======================

BAQLaVa simply requires a single input fasta or fastq file and a directory location to save outputs. Input reads should have already been QC'd with a tool such as KneadData. If using paired sequencing samples, reads should be in s single file. This can be done by using ```cat``` to join forward and reverse reads together into one input file. This ensures a singular output of viral profiling per sample.


**Running BAQLaVa**
=======================

For the first BAQLaVa run (this will also test the installation) we can run: 

     baqlava -i baqlava/examples/baqlava_demo.fq -o demo_output --nucdb examples/BAQLaVa.V0.5.nucleotide/ --protdb examples/BAQLaVa.V0.5.protein/ --bypass-bacterial-depletion

Normally, we do not need to specify the nucleotide or translated databases, but we are using smaller databases here so we do.

You should see the output:

     [0/2 -   0.00%] **Ready    ** Task 0: humann
     [0/2 -   0.00%] **Started  ** Task 0: humann
     [1/2 -  50.00%] **Completed** Task 0: humann
     [1/2 -  50.00%] **Ready    ** Task 2: python3
     [1/2 -  50.00%] **Started  ** Task 2: python3
     [2/2 - 100.00%] **Completed** Task 2: python3
     Run Finished

Let's look at what outputs we get:

     ls demo_output/

BAQLaVa produces four output files:*

     BAQLaVa_demo_BAQLaVa_profile.txt
     BAQLaVa_demo_bacterial_depeled.fq
     BAQLaVa_demo_tempfile_markers.txt
     BAQLaVa_demo_tempfile_proteins.txt

Let's look at BAQLaVa_demo_BAQLaVa_profile.tsv. If you want to look at a tabular formatted view you can always pass these commands through `column -t -s $'\t'` first:
```
less -S demo_output/BAQLaVa_demo_BAQLaVa_profile.tsv
```
Some of the lines are quite long:

     BAQLaVa VGB     BAQLaVa_demo_Abundance-RPKs     Reference Species       Taxonomy        Other ICTV Genomes in VGB
     VGB_1593        43.5046709396   VGB_1593        r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g__crassvi>
     VGB_1593|nucleotide     13.2583218371772        VGB_1593        r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclass>
     VGB_1593|translated     43.5046709396   VGB_1593        r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g_>
     VGB_49585       17.25802780111613       VGB_49585       r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__caudoviricetes_unclassified;f__caudoviricete>
     VGB_49585|nucleotide    12.969222165743847      VGB_49585       r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__caudoviricetes_unclassified;f__caudo>
     VGB_49585|translated    17.25802780111613       VGB_49585       r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__caudoviricetes_unclassified;f__caudo>
     VGB_6438        39.447859546400004      VGB_6438        r__viruses_unclassified;k__viruses_unclassified;p__viruses_unclassified;c__viruses_unclassified;o__viruses_unclassi>
     VGB_6438|translated     39.447859546400004      VGB_6438        r__viruses_unclassified;k__viruses_unclassified;p__viruses_unclassified;c__viruses_unclassified;o__viruses_>


Let's look at all columns but only the first couple short rows to get a better look at the file type: 
```
head -n 4 demo_output/BAQLaVa_demo_BAQLaVa_profile.tsv | less -S
```

     BAQLaVa VGB          BAQLaVa_demo_Abundance-RPKs  Reference Species  Taxonomy                                                                                                                                     Other ICTV Genomes in VGB
     VGB_1593             43.5046709396                VGB_1593           r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g__crassvirales_unclassified  
     VGB_1593|nucleotide  13.2583218371772             VGB_1593           r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g__crassvirales_unclassified  
     VGB_1593|translated  43.5046709396                VGB_1593           r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g__crassvirales_unclassified

We see that the first VGB reported, VGB_1593, was observed in both nucleotide search and translated search, with different abundances detected at each point. The first line represents the total abundance detected, which is the maximum across the two individual searches. The following lines represent the breakdown of the abundance detected in individual search, when it is found. 

Let's just look at the first column of VGB abundances (total & stratified):

     cut -f1 demo_output/BAQLaVa_demo_BAQLaVa_profile.txt

The following VGBs are reported:

     BAQLaVa VGB
     VGB_1593
     VGB_1593|nucleotide
     VGB_1593|translated
     VGB_49585
     VGB_49585|nucleotide
     VGB_49585|translated
     VGB_6438
     VGB_6438|translated


*Checkpoint Questions:* 

**How many VGBs were found?**

**Were all VGBs found in both nucleotide & translated search, or were some found only in one of the searches?**

Now let's look at the taxonomy for the VGBs we found. We will just look at the total abundance lines to minimize the text we are looking at:

     grep -v "|" demo_output/BAQLaVa_demo_BAQLaVa_profile.txt | column -t -s $'\t'

We see a full taxonomic lineage for each VGB:

     BAQLaVa VGB  BAQLaVa_demo_Abundance-RPKs  Reference Species  Taxonomy                                                                                                                                                                 Other ICTV Genomes in VGB
     VGB_1593     43.5046709396                VGB_1593           r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__crassvirales;f__crassvirales_unclassified;g__crassvirales_unclassified                            
     VGB_49585    17.38481941893226            VGB_49585          r__duplodnaviria;k__heunggongvirae;p__uroviricota;c__caudoviricetes;o__caudoviricetes_unclassified;f__caudoviricetes_unclassified;g__caudoviricetes_unclassified         
     VGB_6438     39.447859546400004           VGB_6438           r__viruses_unclassified;k__viruses_unclassified;p__viruses_unclassified;c__viruses_unclassified;o__viruses_unclassified;f__viruses_unclassified;g__viruses_unclassified


*Checkpoint Questions:* 

**What is the lowest taxonomic rank known for each VGB?**

**What does it mean when we observe an unclassified VGBs?**

Finally, let's talk about the two remaining columns, ```Reference Species``` and ```Other ICTV Genomes in VGB```. ICTV is the International Committee on the Taxonomy of Viruses, a group which officially recognizes and classifies viruses. This sample was made from viral Metagenome Assembled Genome (MAGs), which are not ICTV species. However, when BAQLaVa finds an ICTV species, that will be reported in these two columns. A singular species is named in ```Reference Species``` column, and any additional ICTV species that also cluster into the same VGB will be named in the ```Other ICTV Genomes in VGB``` column. 

-----------------------

**Module 1: Metagenomic Sample**
=======================

Next, let's look at some real data. For the examples we will be looking it, we have data from the [iHMP Project](https://www.nature.com/collections/fiabfcjbfj). This project gathered human microbiota samples to study a variety of conditions, but we will be focusing on the Inflammatory Bowel Diseases subset and using the fecal samples. We have samples from individuals with IBD and healthy controls, and for samples from all individuals, we have paired metagenomic and metatranscriptomic data prepared from the same origin sample. 
Looking first at a single sample - this input is the metagenomic sequencing of a human fecal sample, and the FASTA file has been enriched for non-bacterial reads (using upstream HUMAnN bacterial depletion). This sample was sequenced at a lower depth than iHMP samples on average (~3M reads), so we will get a result quite quickly with BAQLaVa. Let's get the viral profile with BAQLaVa: 

     baqlava -i input/BAQLaVa.V0.2.tutorial.MGX.fa -o MGX_output/

When that has completed, let's look at the BAQLaVa output:

     less -S MGX_output/BAQLaVa.V0.2.tutorial.MGX_BAQLaVa_profile.tsv

It's quite long - even with this undersequenced sample, we get a lot of viruses. How many unique viruses did we identify?

     cut -f1 MGX_output/BAQLaVa.V0.2.tutorial.MGX_BAQLaVa_profile.tsv | uniq | grep -v "Species" | wc -l

It looks like there were 52 unique entries in column 1, so we observed 52 Viral Genome Bins. From looking at the species profile with `less`, it looks like many are unclassified. **What does it mean that we identified a Viral Genome Bin without a classified virus?** 

Let's look at the Viral Genome Bins we observed that contain an ICTV species: 
     
     cut -f1 MGX_output/BAQLaVa.V0.2.tutorial.MGX_BAQLaVa_profile.tsv | uniq | grep "UNCLASSIFIED" -v | grep -v "Species" 

Which gives:

```
BEHUNAVIRUS_BH1_ASHDUOVIRUS_A2_COLUNAVIRUS_ILP1308_COLUNAVIRUS_CL2_COLUNAVIRUS_CL1_JUNAVIRUS_J1_PLEETREVIRUS_PLE3_JUNAVIRUS_PL1_PLEETREVIRUS_ILP84_LARMUNAVIRUS_LRM1_JUNAVIRUS_LJ.VGB_4696
CULOIVIRUS_AMERICANUS_COHCOVIRUS_SPLANCHNICUS_CULOIVIRUS_FAECALIS_COHCOVIRUS_HIBERNIAE_CANHAEVIRUS_HIBERNIAE_CANHAEVIRUS_FAECALIS_CULOIVIRUS_INTESTINALIS.VGB_566
```
We see that there are two identified VGBs that contain ICTV-recognized viruses in our MGX viral profile. **Do these viral species seem reasonable to observe in the gut virome?**

Next, let's look at the viral species we observe by the different components of reference-based search by running each of the commands below:
```
grep "nucleotide" MGX_output/BAQLaVa.V0.2.tutorial.MGX_BAQLaVa_profile.tsv | wc -l
grep "translated" MGX_output/BAQLaVa.V0.2.tutorial.MGX_BAQLaVa_profile.tsv | wc -l
```
We observed 13 Viral Genome Bins via nucleotide search, and 47 by translated search. Protein space is less specific than nucleotide space, so we were able to identify more species that were present in the sample by utilizing translated search in addition to nucleotide search. 

*Checkpoint questions:*

**Why do we identify so many Viral Genome Bins of unclassified viral species?** 

**Do the classified viral species we observed seem reasonable to be present in a gut virome?**

**Why do we observe more VGBs with translated search than protein search?**

-------------------------------------------

**Module 2: Metatranscriptomic Sample**
=======================

As we learned above, iHMP project samples had paired metagenomic and metatranscriptomic sequencing data. Let's look at what the metatranscriptomic viral sample looks like when profiled with BAQLaVa:

     baqlava -i input/BAQLaVa.V0.2.tutorial.MTX.fa -o MTX_output/

How many species do we see in the paired metatranscriptomic data?

     cut -f1 MTX_output/BAQLaVa.V0.2.tutorial.MTX_BAQLaVa_profile.tsv | uniq | wc -l     

We observed 25 unique species. How many of these are novel unclassified Viral Genome Bins? 

     cut -f1 MTX_output/BAQLaVa.V0.2.tutorial.MTX_BAQLaVa_profile.tsv | uniq | grep -v "Species" | grep "UNCLASSIFIED" | wc -l

21 observed viruses were novel. 
Let's look at the Viral Genome Bins we observed that contain an ICTV species: 

     cut -f1 MTX_output/BAQLaVa.V0.2.tutorial.MTX_BAQLaVa_profile.tsv | uniq | grep "UNCLASSIFIED" -v | grep -v "Species" 

Which gives:

```
BEHUNAVIRUS_BH1_ASHDUOVIRUS_A2_COLUNAVIRUS_ILP1308_COLUNAVIRUS_CL2_COLUNAVIRUS_CL1_JUNAVIRUS_J1_PLEETREVIRUS_PLE3_JUNAVIRUS_PL1_PLEETREVIRUS_ILP84_LARMUNAVIRUS_LRM1_JUNAVIRUS_LJ.VGB_4696
CANDIDA_ALBICANS_TCA2_VIRUS.VGB_66696
CULOIVIRUS_AMERICANUS_COHCOVIRUS_SPLANCHNICUS_CULOIVIRUS_FAECALIS_COHCOVIRUS_HIBERNIAE_CANHAEVIRUS_HIBERNIAE_CANHAEVIRUS_FAECALIS_CULOIVIRUS_INTESTINALIS.VGB_566
YONGLOOLINVIRUS_CDMH1_YONGLOOLINVIRUS_C2_YONGLOOLINVIRUS_MMP03_YONGLOOLINVIRUS_MMP01.VGB_19001
```

We observed VGB_4696 and VGB_566 in both the MGX and MTX data for this sample. The species contained in these VGBs are dsDNA phages - **what does it indicate about these phages that we observe them in both the MGX & MTX data?**

We did not observe VGB_66696 or VGB_19001 in the MGX viral profile. **What are two potential explanations for observing a virus in MTX data but not in MGX data?**

VGB_66696 is a ssRNA virus and VGB_19001 is a dsDNA virus - **are the two potential explanations above sufficient to explain both of their observations in the MTX sample?**

*Checkpoint questions:*

**When a virus with a DNA backbone is observed in metatranscriptomic data, what can we learn about it's role in the microbial community at the time of sequencing?**

**What are two reasons we might observe a virus in paired MTX data but not in MGX data? Do these explanations encompass the different nucleic acid viral types?** 

-------------------------

**Module 3: Community Analysis**
=======================

Today we only ran samples from one individual, but if we had time to run more FASTA files, we could get a table with multiple viral profiles. A table like this has samples across the columns and the species identified in rows. Luckily, we ran 10 metagenomic samples from the iHMP Project and made a table we can work with. Let's take a look at it now: 
```
less -S prebaked_outputs/BAQLaVa.HMP2.merged.3.txt
```
As always, that Species line is long. Let's look just at the samples:
```
cut -f2-12 prebaked_outputs/BAQLaVa.HMP2.merged.3.txt | less -S
```
This file has the 500 most prevalent VGBs observed across ten random metagenomic samples from the HMP2 project. Let's visualize these samples with a heatmap:

Go to https://maayanlab.cloud/clustergrammer/ and upload the output/BAQLaVa.HMP2.merged.3.txt file. 

Chose 'Correlation' and 'Average', then submit.

Move the Opacity slider all the way to the right. 

Play around with the sum sliders to look at the top 100, 50, and 25 viral species by summed RPK.

*Checkpoint questions:*

**The HMP2 project has samples from individuals with IBD and healthy controls. Based on the heatmap, do you observe clustering that indicates a viral profile can differentiate groups of individuals?**

**Are there viral species that are present across all virome samples?**

**Refer to the table below. Do you observe any trends in the heatmap by IBD diagnosis or dysbiosis status?**
```
Sample       IBD Status    Dysbiosis Status
PSM7J17V     nonIBD        TRUE
HSM7J4LD     nonIBD        TRUE
HSM5MD43     UC            FALSE
HSM7J4IS     CD            FALSE
HSM5MD7Q     CD            TRUE
HSM67VFD     CD            TRUE
MSMAPC6A     CD            FALSE
CSM79HI7     CD            TRUE
MSM6J2MH     CD            FALSE
CSM79HH4     CD            FALSE
```
**Based on this small dataset, what properties do viromes look to share with bacterial microbiomes? Which appear to be different?** 

