<h1>Welcome to the HUMAnN 4.0 tutorial</h1>

Tutorials for previous versions of HUMAnN:

- [HUMAnN 1.0 tutorial](https://github.com/biobakery/biobakery/wiki/humann1/)
- [HUMAnN 2.0 tutorial](https://github.com/biobakery/biobakery/wiki/humann2/)
- [HUMAnN 3.0 tutorial](https://github.com/biobakery/biobakery/wiki/humann3/)

[HUMAnN](http://huttenhower.sph.harvard.edu/humann) (the HMP Unified Metabolic Analysis Network) is a method for efficiently and accurately profiling the abundance of microbial metabolic pathways and other molecular functions from metagenomic or metatranscriptomic sequencing data. It is appropriate for any type of microbial community, not just the human microbiome (the name "HUMAnN" is a historical product of the method's origins in the [Human Microbiome Project](http://hmpdacc.org)).

HUMAnN can be installed 1) from [PyPI](https://pypi.python.org/pypi/humann), 2) as source code from [the HUMAnN Github repository](https://github.com/biobakery/humann), or 3) using [our quickstart documentation](http://huttenhower.sph.harvard.edu/humann).

Support for HUMAnN is available via [the HUMAnN channel](https://forum.biobakery.org/c/Microbial-community-profiling/HUMAnN) of the bioBakery Support Forum.

---

<h2>Table of Contents</h2>

<!-- TOC -->

- [1. Setup](#1-setup)
    - [1.1 Requirements](#11-requirements)
    - [1.2 Installation](#12-installation)
        - [1.2.1 Install HUMAnN](#121-install-humann)
        - [1.2.2 Install and configure MetaPhlAn](#122-install-and-configure-metaphlan)
- [2. Metagenome functional profiling](#2-metagenome-functional-profiling)
    - [2.1 HUMAnN input formats](#21-humann-input-formats)
    - [2.2 Running HUMAnN: the basics](#22-running-humann-the-basics)
    - [2.3 HUMAnN default outputs](#23-humann-default-outputs)
        - [2.3.1 demo\_0.log](#231-demo\_0log)
        - [2.3.2 demo\_1\_metaphlan_profile.tsv](#232-demo\_1\_metaphlan_profiletsv)
        - [2.3.3 demo\_2\_genefamilies.tsv](#233-demo\_2\_genefamiliestsv)
        - [2.3.4 demo\_3\_reactions.tsv](#234-demo\_3\_reactionstsv)
        - [2.3.5 demo\_4\_pathabundance.tsv](#235-demo\_4\_pathabundancetsv)
- [3. Non-default HUMAnN analysis modes](#3-non-default-humann-analysis-modes)
    - [3.1 Bypass translated search](#31-bypass-translated-search)
    - [3.2 Change alignment stringency](#32-change-alignment-stringency)
- [4. Manipulating HUMAnN output tables](#4-manipulating-humann-output-tables)
    - [4.1 Regrouping genes to other functional categories](#41-regrouping-genes-to-other-functional-categories)
    - [4.2 Attaching names to features](#42-attaching-names-to-features)
- [5. Plotting stratified functions](#5-plotting-stratified-functions)

<!-- /TOC -->

-----

<h2>Overview</h2>

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann_workflow.png)

-----

## 1. Setup

### 1.1 Requirements

- [Python](http://www.python.org) (version >= 3.10)
- [MetaPhlAn](http://huttenhower.sph.harvard.edu/metaphlan) (version >= 4.0)
- [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (version >= 2.2)
- [DIAMOND](http://ab.inf.uni-tuebingen.de/software/diamond) (version >= 2.0)
- [MinPath](http://omics.informatics.indiana.edu/MinPath)

(_NOTE: Bowtie2, DIAMOND, and MinPath are automatically installed when installing HUMAnN. If these dependencies do not appear to be installed after installing HUMAnN with `pip`, it might be that your environment is setup to use wheels instead of installing from source. HUMAnN must be installed from source for it to also be able to install dependencies. To force `pip` to install HUMAnN from source, add one of the following options to your install command, `--no-use-wheel` or `--no-binary :all:`._)

### 1.2 Installation

(_NOTE: If you are using a bioBakery machine image (e.g. in Google Cloud) you do not need to install HUMAnN because the software and its dependencies are already available._)

#### 1.2.1 Install HUMAnN

The easiest way to install HUMAnN is with [`pip`](https://pypi.python.org/pypi/pip), Conda, or Docker. For other options, please refer to the [HUMAnN User Manual](https://github.com/biobakery/humann).

To install with `pip`:

```
pip install humann
```

You can also install via Conda, which will additionally install MetaPhlAn and utility dependencies. Before doing so, make sure to configure your channels so that biobakery is at the top of the list:

```
conda install -c biobakery humann
```

By default, a `pip` (or other) HUMAnN install does not include the full-scale nucleotide and protein sequence databases needed for real-world metagenome or metatranscriptome profiling, as these are quite large (several GBs). The `humann_databases` script can be used to fetch these from the web and connect them to your HUMAnN installation. For tutorial purposes, we'll be using (small) demo databases, which are also fetchable with `humann_databases` (if not already available).

```
humann_databases  --download chocophlan       demo  humann_dbs/
humann_databases  --download uniref           demo  humann_dbs/
humann_databases  --download utility_mapping  demo  humann_dbs/
```

The commands above download the demo-scale databases to a folder named `humann_dbs/` in the current working directory. Please note that you can download these (and full-scale) databases to _any_ location on your system: HUMAnN will track where you have placed the databases and update its configuration file. To download the full-scale databases, replace `demo` with `full` (or consult `humann_databases -h` for additional options). HUMAnN will raise an error if you try to analyze a real meta-omic sequencing sample on the demo databases.

After installation from `pip` or another source, you may optionally test your local HUMAnN environment (this takes ~1 minute) by executing `humann_test`.

#### 1.2.2 Install and configure MetaPhlAn

HUMAnN provides organism-specific community functional profiles, and to do so it first detects the organisms present in a community using [MetaPhlAn](http://huttenhower.sph.harvard.edu/metaphlan). As MetaPhlAn is thus a prerequisite for running the HUMAnN software, please ensure that you've [installed MetaPhlAn](http://huttenhower.sph.harvard.edu/metaphlan) before running HUMAnN. You can test if MetaPhlAn is available in your system path by executing `metaphlan --version`. Installing HUMAnN by the methods above should automatically install MetaPhlAn as a dependency.

Regardless of how you installed HUMAnN 4, you must configure MetaPhlAn to use an appropriate marker gene database compatible with HUMAnN's pangenome database. As of HUMAnN v4.0.0.alpha.1, this would be:

```
metaphlan --install --index mpa_vOct22_CHOCOPhlAnSGB_202403
```

---

## 2. Metagenome functional profiling

**A note on inspecting files from the command line:** During this tutorial you'll inspect many HUMAnN input and output files, many of which are tab-delimitted tables (TSV files). For simplicity the tutorial uses `less -S file.tsv` for this task. To match the more spreadsheet-like columns seen in the tutorial document, you would first use the `column` command, as in:

```
column -t -s $'\t' file.tsv | less -S
```

### 2.1 HUMAnN input formats

HUMAnN can start from a few different types of input data each in a few different types of formats:

- Quality-controlled shotgun sequencing reads
  - *This is the most common starting point*
  - A metagenome (DNA reads) or metatranscriptome (RNA reads)
  - Formats: `fastq`, `fastq.gz`, `fasta`, or `fasta.gz`
- Pre-computed mappings of reads to database sequences
  - Formats: `sam`, `bam`, or `blastm8`
- Pre-computed (typically gene) abundance tables 
  - Formats: `tsv` or `biom`

This tutorial will use demo input files distributed with the HUMAnN installation under the `examples` directory. If you installed with `pip` or `conda` and don't have these handy, you can obtain copies by right-clicking the link(s) below and selecting "save link as":

- [demo.fastq.gz](https://github.com/biobakery/humann/raw/master/examples/demo.fastq.gz)

### 2.2 Running HUMAnN: the basics

If you are running this tutorial as part of a short course, all input files have been pre-downloaded into your cloud instance. To run this tutorial from the correct location, enter:

```
cd ~/Tutorials/humann4
```

Check if all input files are available in the `input` directory with `ls`. We will copy files from this folder to the current working directory over the course of the tutorial. To get started:

```
cp input/demo.fastq.gz .
```

A canonical HUMAnN run uses nucleotide mapping and translated search to provide organism-specific gene, reaction, and pathway abundance profiles from a single metagenome. As depicted in the overview figure above, community species are first identified with bioBakery's [MetaPhlAn](http://huttenhower.sph.harvard.edu/metaphlan) method. Then, reads are mapped to the pangenomes of detected species to quantify their gene families, with [UniRef90](http://www.uniprot.org/help/uniref) serving as a basis for gene-family definition. Reads that don't map to pangenomes are subjected to a broad, relaxed translated search to quantify taxonomy-`unclassified` gene-family abundance.

Next, UniRef90-like gene families are "regrouped" (summed) into broader functional units (e.g. metabolic reactions) based on their functional annotations. Finally, metabolic pathways are reconstructed from component reaction abundances, with [MetaCyc](http://metacyc.org/) serving as the default system for reaction and pathway definition.

To see all of this in action, from the `examples` folder (or the location where you saved `demo.fastq.gz` above), execute the following minimal `humann` command:

```
humann --input demo.fastq.gz --output demo_fastq
```

(_NOTE: If you have more than 1 CPU available for computation, you can use _N_ of them by adding `--threads N` to the above command._)

This command yields (with blank lines removed):

```
Creating output directory: demo_fastq
Output files will be written to: demo_fastq
Decompressing gzipped file ...
Running metaphlan ........
Found SGB2091 : 44.23% of mapped reads ( s__GGB1511_SGB2091 )
Found SGB1871 : 43.05% of mapped reads ( s__Bacteroides_ovatus )
Found SGB2301 : 12.73% of mapped reads ( s__Alistipes_finegoldii )
Total species selected from prescreen: 3
Selected species explain 100.00% of predicted community composition
Creating custom ChocoPhlAn database ........
Running bowtie2-build ........
Running bowtie2 ........
Total bugs from nucleotide alignment: 3
s__Bacteroides_ovatus.t__SGB1871: 78602 hits
s__GGB1511_SGB2091.t__SGB2091: 27259 hits
s__Alistipes_finegoldii.t__SGB2301: 8688 hits
Total gene families from nucleotide alignment: 3163
Unaligned reads after nucleotide alignment: 19.5532020984 %
Running diamond ........
Aligning to reference database: demo_proteins_v2019_06.dmnd
Total bugs after translated alignment: 4
s__Bacteroides_ovatus.t__SGB1871: 78602 hits
s__GGB1511_SGB2091.t__SGB2091: 27259 hits
s__Alistipes_finegoldii.t__SGB2301: 8688 hits
unclassified: 5610 hits
Total gene families after translated alignment: 3384
Unaligned reads after translated alignment: 15.6161555154 %
Computing gene families ...
Computing reaction and pathway abundance ...
Output files created:
demo_fastq/demo_0.log
demo_fastq/demo_1_metaphlan_profile.tsv
demo_fastq/demo_2_genefamilies.tsv
demo_fastq/demo_3_reactions.tsv
demo_fastq/demo_4_pathabundance.tsv
```

Note the three phases of HUMAnN's tiered search in the above log suggested by the `running...` lines: 1) identifying community species (with `metaphlan`), 2) mapping reads to community pangenomes (with `bowtie2`), and 3) aligning unmapped reads to a protein database (with `diamond`).

---
- **Why is nucleotide-level search generally faster than translated search?**
- **What makes nucleotide-level search extra fast in HUMAnN?**
---

### 2.3 HUMAnN default outputs

(_NOTE: The outputs in this tutorial were generated using `HUMAnN 4.0.0.alpha.1` with its corresponding demo databases. If you are running a different version of HUMAnN or are using a different set of databases, the outputs might differ._)

When HUMAnN is run from any input type, five main output files will be created:

```
$OUTPUT_DIR/$SAMPLE_0.log
$OUTPUT_DIR/$SAMPLE_1_metaphlan_profile.tsv
$OUTPUT_DIR/$SAMPLE_2_genefamilies.tsv
$OUTPUT_DIR/$SAMPLE_3_reactions.tsv
$OUTPUT_DIR/$SAMPLE_4_pathabundance.tsv
```

For the `demo.fastq.gz` file analyzed above, these look like:

```
demo_fastq/demo_0.log
demo_fastq/demo_1_metaphlan_profile.tsv
demo_fastq/demo_2_genefamilies.tsv
demo_fastq/demo_3_reactions.tsv
demo_fastq/demo_4_pathabundance.tsv
```

As listed toward the end of the `STDOUT` stream above. Note the files' infixes (`_0_`, `_1_`, `_2_`, etc.) which mirror the order of their creation, and follow the steps of the HUMAnN workflow outlined above.

An additional folder of temporary files is also created by a HUMAnN run: `demo_fasta/demo_humann_temp` in the example above, or `$OUTPUT_DIR/$SAMPLE_humann_temp` more generally. Beginning with HUMAnN v4, main vs. temp outputs have been reorganized to make the `humann_temp` folder safer to remove in its entirety after a run is finished. Outside of special applications, all of the useful information from a HUMAnN run is stored in the five main output files, which we'll inspect in more detail below. That said, feel free to also dig around in `humann_temp` and see if you can work out what the various files represent and how they might be used!

#### 2.3.1 demo\_0.log

HUMAnN's log file contains many details about the run for a particular sample, including listings of software and database versions that were used and corresponding parameter settings (defaults and user-tuned values). As the run proceeds, profiling and alignment statistics are also reported along with performance data. Some of the most important elements of the log are also printed to the screen as `STDOUT` during execution, as noted above.  

From inspecting the log file or its digest (as printed to `STDOUT`):

---
- **How many species were detected in this sample?**
- **What fraction of the reads did those species explain?**
- **What fraction of the reads were mapped during translated search only (i.e. assigned to gene families but without specific taxonomic attribution)?**
---

From inspecting the log file itself:

---
- **How many alignment identity thresholds does HUMAnN use, and what are their default values?**
- **What method dependencies did HUMAnN call during its execution, and what were the version numbers of the corresponding software?** (_HINT: try `grep 'version'` on your `log` file._)
- **Which step in HUMAnN was the fastest? The slowest? If you were using demo databases, how do you expect that your answers might change using full databases?** (_HINT: try `grep 'seconds'` on your `log` file._)
---

#### 2.3.2 demo\_1\_metaphlan_profile.tsv

The 1st proper output file from the analysis is the sample's taxonomic profile from MetaPhlAn, the first 10 lines of which can be seen here:

```
#[your_metaphlan_database_version]
#[your_metaphlan_command]
#135403 reads processed
#Average read length 95.55673064850852
#SampleID       Metaphlan_Analysis
#estimated_reads_mapped_to_known_clades:355069
#clade_name     clade_taxid     relative_abundance      coverage        estimated_number_of_reads_from_the_clade
k__Bacteria     2       100.0   0.08023 355069
k__Bacteria|p__Bacteroidetes    2|976   100.0   0.08023 355069
k__Bacteria|p__Bacteroidetes|c__Bacteroidia     2|976|200643    55.77207        0.04475 262153
k__Bacteria|p__Bacteroidetes|c__CFGB4425        2|976|  44.22793        0.03548 92916
...
```

HUMAnN 4 runs MetaPhlAn using the non-default `-t rel_ab_with_read_stats` option, which changes the output in a few ways. First, we can see that, in addition to a count of the reads processed, the average read length has also been computed (here, 95-96 nt, reflecting quality trimming of reads that were initially 100 nt).

In addition, two new columns have been added to the output: "coverage [reads per nt]" and "estimated number of reads from the clade." The latter can be used to estimate the percentage of unclassified read mass in sample. However, HUMAnN is more concerned with the former: multiplying "coverage" by average read length provides an estimate of a clade's average coverage depth. HUMAnN uses this estimate to decide which clades' pangenomes are worth mapping reads against in the next step, with a tunable default threshold of 0.5.

---
- **MetaPhlAn can detect the presence of a species even when only ~10% of its genome is covered by reads. What are possible advantages of using a more stringent coverage threshold for functional profiling?**
- **How would you estimate the unclassified read mass in a sample based on the statistics above? What statistic from the HUMAnN log file is most related to this estimate?**
---

#### 2.3.3 demo\_2\_genefamilies.tsv

The `genefamilies` file is the first HUMAnN-specific output file. Most of HUMAnN's analysis time is spent generating this file, and we'll spend a proportionate amount of time inspecting it. This `genefamilies` file contains the abundances of each gene family in the community reported in copies per million (CPM) units, which adjust for 1) individual genes' alignable sequence lengths and 2) samples' total alignable read depths.

Note that, before CPM adjustment, longer genes tend to recruit more reads than shorter genes, and all genes tend to recruit more reads when profiled from samples of greater sequencing depth. All subsequent estimates from HUMAnN (e.g. reaction and pathway abundance) are likewise computed in these CPM units.

To inspect the `genefamilies` file, execute:

```
column -t -s $'\t' demo_fastq/demo_2_genefamilies.tsv | less -S
```

Which yields:

```
# Gene Family HUMAnN v4.0.0.alpha.1 Adjusted CPMs             demo
READS_UNMAPPED                                                22236.0000000000
UniClust90_2091-GCALNOJE_01720                                23897.0591813141
UniClust90_2091-GCALNOJE_01720|s__GGB1511_SGB2091.t__SGB2091  23897.0591813141
UniRef90_A0A174UN13                                           4316.9913461275
UniRef90_A0A174UN13|s__GGB1511_SGB2091.t__SGB2091             2539.7728292147
UniRef90_A0A174UN13|s__Bacteroides_ovatus.t__SGB1871          1777.2185169128
UniRef90_A0A174UGP2                                           3404.4397791567
UniRef90_A0A174UGP2|s__Bacteroides_ovatus.t__SGB1871          3404.4397791567
...
```

At the top of the file, we see a count of the number of unmapped reads: 22,236. Following this, we see the abundances of individual gene families reported in HUMAnN's "stratified functional profile" format. In this format, a function's community-total abundance is listed first followed by a series of contributions to that function from known or `unclassified` taxa (delimited by the pipe character, `|`). For gene families and related functions, community-total abundance is the sum over stratified contributions, which you can verify in the following example:

```
UniRef90_A0A174MM23                                     740.2702453105
UniRef90_A0A174MM23|s__Bacteroides_ovatus.t__SGB1871    524.5112458803
UniRef90_A0A174MM23|s__Alistipes_finegoldii.t__SGB2301  215.7589994302
```

This UniRef90 gene family, with `A0A174MM23` as a representative sequence, was detected from SGBs assigned to both _Bacteroides ovatus_ and _Alistipes finegoldii_, with the former at roughly 2x the abundance of the latter (reflecting the species' overall abundance and/or gene copy number for this particular family). We can verify that the summed abundance of all stratified gene families is 1 million (as expected with CPM normalization) by executing the following shell command:

```
$ grep "|" demo_fastq/demo_2_genefamilies.tsv | cut -f2 | paste -s -d+ - | bc
1000000.0000000008
```

> What is this command doing?
> - `grep "|"`: isolates lines containing "|", which mark stratified abundances;
> - `cut -f2`: extracts the second column of the file containing the abundances;
> - `paste -s -d+ -`: converts the column of numbers to a summation (1 + 2 + 3 + ...);
> - `bc`: sums the numbers.

While systematic gene IDs like `A0A174MM23` are convenient for computing, they are not very easy to interpret by eye. We'll see how to attach human-readable names to UniRef90 (and other) identifiers [in a subsequent section](#42-attaching-names-to-features). You can also learn more about a given UniRef90 family by looking up its representative protein on UniProt by URL (note the removal of the `UniRef90_` prefix):

https://www.uniprot.org/uniprotkb/A0A174MM23/entry

---
- **From which species was this gene family characterized? Does this make sense relative to the stratified abundance profile observed above?**
- **What is the sum of all community-total gene-family abundances in the file?** (_HINT: modify the command above to exclude stratified rows, the file's header, and the `UNMAPPED` feature._)
---

In the `UniRef90_A0A174MM23` example above, the gene family's abundance was entirely attributable to known species, meaning that all read mapping occurred during the pangenome/nucleotide search phase. This is not always the case, as seen here:

```
UniRef90_A0A401M1U1                                   641.1807139322
UniRef90_A0A401M1U1|s__Bacteroides_ovatus.t__SGB1871  512.2682991053
UniRef90_A0A401M1U1|unclassified                      128.9124148269
```

In this example, an `unclassified` stratification contributes to the community total, indicating that reads that failed to map to this family during pangenome/nucleotide search _did_ map to the family during downstream (more sensitive) translated search, albeit with unclear taxonomic provenance. Moreover, this result suggests that UniProt sequence `A0A401M1U1`, in addition to representing a UniRef90 family, also represents one of the broader UniRef50 families that HUMAnN aligns against during translated search.

---
- **What are the differences between UniRef90 and UniRef50 protein families?**
- **What are the advantages of aligning to UniRef50 (rather than UniRef90) during relaxed translated search?**
---

As a final example from the `genefamilies` file, consider the following rows:

```
UniClust90_2091-MJBFKGKL_00937                                1030.8037427127
UniClust90_2091-MJBFKGKL_00937|s__GGB1511_SGB2091.t__SGB2091  1030.8037427127
```

In this case, the gene family ID is preceded by `UniClust90` rather than `UniRef90`: This indicates that the family originated from a previously reconstructed metagenome-assembled genome (MAG) that was included in HUMAnN's database, and that it didn't have a close homolog in UniRef90 (which is focused on gene families derived from sequenced isolate genomes). In this example, the gene family is stratified to clade SGB2091, which is itself poorly characterized  (having only a phylum-level taxonomic assignment in MetaPhlAn). While such unclassified SGBs (uSGBs) are enriched for novel gene families, 1) uSGBs can also contain homologs of known families (i.e. having UniRef90 IDs), and 2) known species (kSGBs) can also contribute to UniClust90s (i.e. when MAGs within that kSGB contain previously unseen genes).

---
- **Can you find examples of phenomena 1 and 2 (as outlined above) in the gene family profile?**
---

#### 2.3.4 demo\_3\_reactions.tsv

As noted above, as a stepping stone to metabolic pathway reconstruction, HUMAnN next computes the abundances of pathways' component metabolic reactions. These abundances are reported in the `reactions` file.

The nature of these reactions depends on the set of pathways a user is considering. When using [MetaCyc](https://metacyc.org/) pathways (HUMAnN's default), reactions are a MetaCyc-specific creation, but are closely related to [Enzyme Commission](https://en.wikipedia.org/wiki/Enzyme_Commission_number) (EC) numbers. When working with [KEGG](https://www.genome.jp/kegg/) pathways, reactions are 1:1 with [KEGG Orthology](https://www.genome.jp/kegg/ko.html) (KO) groups. In either case, gene family abundances are summed to generate reaction abundances based on functional annotations of the detected UniRef90 gene families (which we inherit from UniProt) or UniClust90 families (which we generate ourselves by a variety of means).

To inspect the `reactions` file, execute:

```
column -t -s $'\t' demo_fastq/demo_3_reactions.tsv | less -S
```

Which yields:

```
# Reaction HUMAnN v4.0.0.alpha.1                 demo
READS_UNMAPPED                                   22236.0000000000
UNGROUPED                                        53651.3996211286
UNGROUPED|s__Bacteroides_ovatus.t__SGB1871       26199.2092936944
UNGROUPED|s__GGB1511_SGB2091.t__SGB2091          21952.8417341932
UNGROUPED|s__Alistipes_finegoldii.t__SGB2301     4962.9714938443
UNGROUPED|unclassified                           536.3770993966
2.7.13.3-RXN                                     3533.9581849627
2.7.13.3-RXN|s__Bacteroides_ovatus.t__SGB1871    2846.7905043723
2.7.13.3-RXN|unclassified                        275.6685042432
2.7.13.3-RXN|s__GGB1511_SGB2091.t__SGB2091       219.9382523238
2.7.13.3-RXN|s__Alistipes_finegoldii.t__SGB2301  191.5609240234
3.2.1.23-RXN                                     915.7699297072
3.2.1.23-RXN|s__Bacteroides_ovatus.t__SGB1871    716.2162221942
3.2.1.23-RXN|unclassified                        101.9124294732
3.2.1.23-RXN|s__GGB1511_SGB2091.t__SGB2091       81.2481290298
3.2.1.23-RXN|s__Alistipes_finegoldii.t__SGB2301  16.3931490100
```

The `reactions` file has the same stratified structure introduced above in the context of the `genefamilies` file: i.e. a community total for each feature summed over contributing taxonomic stratifications/`unclassified`. Reactions are summed over their member gene families, and hence they are also reported in CPM units. This allows multiple gene families in the same species to contribute to the same reaction and, more commonly, for distinct gene families in different species to contribute to the same community-total reaction abundance.

The `READS_UNMAPPED` feature is carried forward from the `genefamilies` file. In addition, a new stratified feature also appears for the first time in the `reactions` file: `UNGROUPED`. This feature relates the total summed abundance of gene families that did _not_ contribute to a reaction (community-total and per-species). In reality, most gene families are under-annotated, and only ~10% are mapped to reactions in a typical system of pathway definitions. As a result, `UNGROUPED` tends to represent a large fraction of sample read mass.

---
- **Why do we sum abundances of 2+ gene families assigned to the same reaction rather than, say, taking some robust average of their individual abundances?**
- **What steps could you take (outside the scope of HUMAnN) to decrease "ungrouped" abundance?**
---

#### 2.3.5 demo\_4\_pathabundance.tsv

HUMAnN's final output file, `pathabundance`, contains the abundances of metabolic pathways that were reconstructed at the community-level and per-species (in CPM units, as usual). HUMAnN's pathway reconstruction algorithm is fairly complicated, with the details provided in the [the HUMAnN User Manual](https://github.com/biobakery/humann) and the [original HUMAnN publication](https://pubmed.ncbi.nlm.nih.gov/22719234/).

The basic idea is two-fold: first, try to find a minimal set of pathways that explains the reactions profiled from the community (as detailed above); then, compute the abundance of each pathway as a robust average over the abundances of its member reactions. During the second step, we maximize over "OR" relationships (e.g. the pathway requires reaction **A** _OR_ **B**), minimize over "AND" relationships (e.g. the pathway requires reaction **A** _AND_ **B**), and optionally allow a small amount of "gap-filling" (i.e. imputing abundances for conspicuously absent reactions).

Let's inspect the `pathabundance` file to further explore these ideas:

```
column -t -s $'\t' demo_fastq/demo_4_pathabundance.tsv | less -S
```

Which yields:

```
# Pathway HUMAnN v4.0.0.alpha.1                                                          demo
READS_UNMAPPED                                                                           8389.2254313373
UNINTEGRATED                                                                             32437.9098775971
UNINTEGRATED|s__Bacteroides_ovatus.t__SGB1871                                            17592.5624686891
UNINTEGRATED|s__GGB1511_SGB2091.t__SGB2091                                               9459.9226824986
UNINTEGRATED|s__Alistipes_finegoldii.t__SGB2301                                          2994.1046473028
UNINTEGRATED|unclassified                                                                1364.6415457234
PWY-7237: myo-, chiro- and scyllo-inositol degradation                                   249.1108955563
PWY-7237: myo-, chiro- and scyllo-inositol degradation|s__Bacteroides_ovatus.t__SGB1871  206.7057726738
PWY-6527: stachyose degradation                                                          214.0739959077
PWY-6527: stachyose degradation|s__Bacteroides_ovatus.t__SGB1871                         129.7051367814
PWY-6527: stachyose degradation|s__GGB1511_SGB2091.t__SGB2091                            22.8100478310
PWY-6527: stachyose degradation|s__Alistipes_finegoldii.t__SGB2301                       18.6617244635
PWY-1042: glycolysis IV                                                                  155.8523885298
PWY-1042: glycolysis IV|s__Bacteroides_ovatus.t__SGB1871                                 81.6905450442
PWY-1042: glycolysis IV|s__GGB1511_SGB2091.t__SGB2091                                    30.2154604559
PWY-1042: glycolysis IV|s__Alistipes_finegoldii.t__SGB2301                               17.7248521322
```

Like gene families and reactions, pathways are broken down into per-organism contributions when possible (again delineated by the `|` character) alongside a community-total abundance. But something is different now, as exemplified by `PWY-7237` in the snippet above: the community-total abundance is no longer a strict sum over the species' contributions! This is due to 1) HUMAnN performing pathway reconstruction separately at the community level and for each stratification and 2) pathway reconstruction math being nonlinear (e.g. minimizing over "AND" relationships).

As an extreme but clarifying example, a pathway requiring reactions **A** _AND_ **B** could be satisified at the community level if community species 1 contributes only reaction **A** and species 2 contributes only reaction **B**, even though neither single species satisfied the pathway on its own. We can think about this as representing metabolic synergism between community members, assuming that reactants and products can flow freely between cells. On a more pragmatic level, this approach helps us to reconstruct the metabolism of a community more robustly knowing that the reaction annotations of any given member species are likely incomplete.

Like the `reactions` file, the `pathabundance` file contains its own "special" feature, `UNINTEGRATED`. This feature relates the mass of quantified reactions that were not incorporated into at least one pathway, scaled relative to the ratio of integrated reaction abundances and reconstructed pathway abundances (in practice this value is not widely used, and exists mostly for diagnostic purposes).

Another unique feature of the `pathabundance` file is that it's the first case where HUMAnN automatically attaches human-readable features names to the output, e.g. feature `PWY-6527` is "stachyose degradation." We'll see below how to attach names to other features, e.g. reactions.

---
- **Many reactions belong to more than one pathway, and hence their abundances can influence the abundances of multiple reconstructed pathways. How does it affect your interpretation of the pathway abundance profile?**
- **Gap filling allows us to quantify a pathway even when a small number of its reactions are conspicuously absent. What are some potential pros and cons of this approach in real data?**
---

## 3. Non-default HUMAnN analysis modes

The command we ran above represents the most minimal HUMAnN execution with all parameters set to their default values. In reality, this is a pretty common way to run HUMAnN! At the same time, HUMAnN offers a variety of options that can be fine-tuned for different user needs. Some of these are convenience parameters, e.g. changing output names with `--output-basename` or parallelizing read-level search by increasing `--threads`. Other parameters provide means by which to change the stringency of steps in HUMAnN's tiered search, often with an eye toward favoring sensitivity (e.g. in shallow shotgun data) or specificity (e.g. in highly complex communities).

To see and explore the full list of options, execute `humann --help | less -S`. We'll explore a few specific options below, but feel free to experiment!

### 3.1 Bypass translated search

To run HUMAnN without the fallback to translated search (i.e. leaning on nucleotide mapping to detected pangenomes only), one can provide the `--bypass-translated-search` flag. This applies to `FASTA`, `FASTQ`, `SAM/BAM`, or other raw nucleotide inputs, and is sometimes done in the interest of speed when performing an initial draft analysis. Here is an example execution using the same demo input:

```
humann --input demo.fastq.gz --output demo_fastq_bypass \
    --bypass-translated-search
```

Compare the `STDOUT` of this command to what we saw above in the default run. What critical steps/outputs are missing when running with `--bypass-translated-search`?

As one measure of the impact of this new mode, we can determine the number of gene families that were _lost_ as a function of bypassing translated search. It's possible to do this by comparing the `STDOUT` of the two commands (or inspecting their `log` files), but let's assume we only have the `genefamilies` profiles to work with and try to answer the question with some command-line magic:

```
cut -f1 demo_fastq/demo_2_genefamilies.tsv | tail -n +3 | grep -v "|" | sort -u | wc -l 
```

> What is this command doing?
> - `cut -f1` extracts the first column of the file, i.e. gene identifiers;
> - `tail -n +3` removes the first two lines of the file, i.e. the header and `UNMAPPED`;
> - `grep -v "|"` removes the stratified headers;
> - `sort -u` isolates the unique headers; 
> - `wc -l` counts those headers.

The resulting answer is 3,384 (unique gene families). Execute the same command on the `genefamilies` output from the HUMAnN run using `--bypass-translated-search`. How many gene families did we lose? How could you identify these families in the original `genefamilies` file? (_NOTE: In the interest of tutorial speed, HUMAnN's demo files contain only a relatively small number of gene families quantified by translated search, as translated search is very slow compared to other analysis steps. On a non-demo metagenome using non-demo databases, the relative number of additional gene families uncovered by translated search would be far larger!_)

There is an analogous flag for skipping nucleotide search, i.e. `--bypass-nucleotide-search`, but it is rarely used outside of benchmarking HUMAnN's tiered search algorithm. That said, feel free to try it out! See if you can guess how this bypass flag will affect HUMAnN's runtime and outputs before executing the command.

---
- **Under what circumstances would skipping translated search be reasonable?**
- **When would it be a very bad idea?**
- **How could you tell which regime you were in based on your sample's MetaPhlan profile?**
---

### 3.2 Change alignment stringency

Many other parameters in HUMAnN's command-line interface (CLI) are designed for configuring the relative stringency of the different steps in the tiered search. Four key parameters here are the percent identity and subject coverage threholds used in each of nucleotide/pangenome search and translated search. These parameters are tuned with the flags below, with their default values shown in `<>`s:

```
--nucleotide-identity-threshold <0.0>
--nucleotide-subject-coverage-threshold <50.0>
--translated-identity-threshold <50.0>
--translated-subject-coverage-threshold <50.0>
```

The _identity threshold_ is the minimum percentage of nucleotides (or translated codons) that must align exactly between a query read and database sequence (gene or protein) for HUMAnN to accept the alignment. This value is considered on a per-alignment basis. The default value for nucleotide search is 0.0, i.e. accept all nucleotide-level alignments. The default value for translated search is 50.0, i.e. require 50% of translated codons in the query to align exactly to amino acids in a UniRef50 (database) protein.

The _subject coverage threshold_ is the minimum fraction of sites in a database sequence that must be covered by otherwise well-aligned reads for HUMAnN to consider the sequence _detected_. This value is considered after all alignments have been processed. The default value is 50% for both nucleotide search and translated search, i.e. only consider a gene/protein detected if more than half of its sites are covered by reads.

Try setting one of these parameters to a more extreme value (e.g. 1% or 99%) and reanalyze the `demo.fastq` file. Inspect and compare `STDOUT` or the main output files to determine the effects of the change. For example:

```
humann --input demo.fastq.gz --output demo_fastq_retuned \
    --nucleotide-identity-threshold 99.0
```

Would dramatically increase the stringency of pangenome search, accepting only those alignments more consistent with genes from the same _strain_ as the database sequence rather than the same _species_. In a real-world setting, reads that failed to meet this stringent criterion would be forwarded to translated search, where they would likely still contribute to the `unclassified` abundance of their source gene families.

---
- **How did your parameter change affect the alignment results?**
- **Is there a real-world setting where you might consider using this option?**
---

## 4. Manipulating HUMAnN output tables

A HUMAnN installation comes with a collection of helper scripts, all prefixed with `humann_` and added to your `$PATH`, for performing downstream transformations and analyses on HUMAnN's stratified functional profile outputs. One of these, `humann_join_tables`, will merge multiple profiles (e.g. `genefamilies` output for 10 metagenomes, each profiled separately) into a single large table. Other scripts can then be run on per-sample profiles or a merged table covering multiple samples. In this section, we'll focus on two of the more common transformations as applied to the original (default settings) per-sample profiles we generated above. Please consult [the HUMAnN manual](https://github.com/biobakery/humann) to learn more about other helper scripts and their options.

### 4.1 Regrouping genes to other functional categories

HUMAnN's `genefamilies` output is the most highly resolved functional profile produced by the method. While there are some applications where analyzing individual gene families is helpful (e.g. describing strain-level variation in a species' accessory genome), it is often more convenient to "regroup" (e.g. by summing) these families into broader functional units for downstream analysis. We have already seen this happen once by default in the `reactions` file: there, UniRef90 (and UniClust90) abundances were summed according to the metabolic reactions to which they were annotated.

We can also perform this regrouping process manually (outside of the main HUMAnN workflow) using the `humann_regroup_table` script. Execute `humann_regroup_table -h` to learn more about how to use this script and the options available for regrouping (listed as options for the `--groups` parameter). If a particular annotation system `XYZ` is available only for UniRef90s, it will be listed as `uniref90_XYZ`. If we've also manually applied those annotations to UniClust90s, it will be listed as `uniclust90_XYZ` (which is also inclusive of UniRef90).

Let's use the following command to regroup our `genefamilies` output to Level-4 EC categories:

```
humann_regroup_table --input demo_fastq/demo_2_genefamilies.tsv \
    --output demo_fastq/level4ec.tsv --groups uniclust90_level4ec
```

The script reports the fraction of original features (here, UniRef90s and UniClust90s) that were regrouped into at least one (i.e. 1+) and at least two (i.e. 2+) level-4 ECs. The demo files have been designed to favor genes with reaction annotation, which makes these regrouping rates higher than we'd expect in practice. Inspect the beginning of the regrouped file with `less -S`:

```
# Gene Family HUMAnN v4.0.0.alpha.1 Adjusted CPMs  demo
UNGROUPED                                          445444.2646851042
UNGROUPED|s__Alistipes_finegoldii.t__SGB2301       40388.979840518565
UNGROUPED|s__Bacteroides_ovatus.t__SGB1871         204429.71711095734
UNGROUPED|s__GGB1511_SGB2091.t__SGB2091            178389.56773362955
1.1.1.1                                            338.05901749479995
1.1.1.1|s__Alistipes_finegoldii.t__SGB2301         132.6108613043
1.1.1.1|unclassified                               205.4481561905
1.1.1.100                                          2202.4888277155
1.1.1.100|s__Alistipes_finegoldii.t__SGB2301       239.3812942467
1.1.1.100|s__Bacteroides_ovatus.t__SGB1871         1315.0954675946
1.1.1.100|s__GGB1511_SGB2091.t__SGB2091            430.2566534167
1.1.1.100|unclassified                             217.7554124575
```

We can see that, as in the `reactions` file explored earlier, UniRef90s and UniClust90s have been replaced by new, higher-level stratified features: i.e. ECs like 1.1.1.1 and 1.1.1.100. A stratified `UNGROUPED` feature also appears, as explained in the context of the `reactions` file. Also as before, the regrouped abundances are still in CPM units. However, if we sum up all community abundances (or all stratified abundances) in the regrouped file, we find that the total exceeds 1 million:

```
$ grep -v "#" level4ec.tsv | grep -v "|" | cut -f2 | paste -s -d+ - | bc
1076753.94920948108983
```

In contrast, when we sum up the abundances of the original community-total gene family abundances (discounting `UNMAPPED`) we find exactly 1 million, as expected for a CPM-normalized profile.

---
- **Why are these two totals different, and is it a problem for downstream analysis?**
---

If you have other regrouping options available in your environment (e.g. `uniref90_pfam`) you can repeat the above steps for another option and compare 1) the rate of regrouping and 2) the structure of the regrouped output. You can also pass a custom grouping to `humann_regroup_table` via the `-c, --custom` flag, which refers to a `.tsv` (or `.tsv.gz`) file in which 1) the first column is a group ID (e.g. `1.1.1.1` in the level-4 EC case) and 2) subsequent columns contain UniRef90s and UniClust90s annotated to that group ID.

### 4.2 Attaching names to features

With the exception of the `pathabundance` file, we've so far been looking at a bunch of inscrutable gene family and reaction IDs in our functional profiles. While HUMAnN is happy to work with these all day, and they're helpful for minimizing file size, it's typically helpful to attach human-readable descriptions to such IDs to facilitate biological interpretation (especially after merging profiles into a combined table). This can be accomplished with the aid of the `humann_rename_table` script. Let's attach names to the regrouped table we generated above.

```
humann_rename_table --input demo_fastq/level4ec.tsv \
    --output demo_fastq/level4ec_named.tsv --names ec
```

And here's how the resulting table looks:

```
# Gene Family HUMAnN v4.0.0.alpha.1 Adjusted CPMs                                         demo
UNGROUPED                                                                                 445444.2646851042
UNGROUPED|s__Alistipes_finegoldii.t__SGB2301                                              40388.979840518565
UNGROUPED|s__Bacteroides_ovatus.t__SGB1871                                                204429.71711095734
UNGROUPED|s__GGB1511_SGB2091.t__SGB2091                                                   178389.56773362955
1.1.1.1: Alcohol dehydrogenase                                                            338.05901749479995
1.1.1.1: Alcohol dehydrogenase|s__Alistipes_finegoldii.t__SGB2301                         132.6108613043
1.1.1.1: Alcohol dehydrogenase|unclassified                                               205.4481561905
1.1.1.100: 3-oxoacyl-[acyl-carrier-protein] reductase                                     2202.4888277155
1.1.1.100: 3-oxoacyl-[acyl-carrier-protein] reductase|s__Alistipes_finegoldii.t__SGB2301  239.3812942467
1.1.1.100: 3-oxoacyl-[acyl-carrier-protein] reductase|s__Bacteroides_ovatus.t__SGB1871    1315.0954675946
1.1.1.100: 3-oxoacyl-[acyl-carrier-protein] reductase|s__GGB1511_SGB2091.t__SGB2091       430.2566534167
1.1.1.100: 3-oxoacyl-[acyl-carrier-protein] reductase|unclassified                        217.7554124575
```

Ah, much better! It turns out that 1.1.1.1 is actually "Alcohol dehydrogenase" and 1.1.1.100 is the (somewhat less famous...) "3-oxoacyl-[acyl-carrier-protein] reductase."

In the event that a name can't be found for a non-special feature (e.g. `UNMAPPED`), the script will assign it the name `NO_NAME` for consistency. You can apply `grep 'NO_NAME'` to see if this applies to any of the features in our table. Missing names sometimes arise due to 1) incompleteness in HUMAnN's underlying feature-name mapping files and/or 2) synchronization issues between the service providing the group annotations, e.g. UniProt, and the service describing the groups, e.g. Expasy in the case of EC terms.

If you generated a second regrouped gene family abundance file above, you can try renaming it here by modifying the `rename` command above (execute `humann_rename_table -h` for additional help). In a full HUMAnN installation, the "Utility Mapping Database" contains many files for regrouping UniRef90s and UniClust90s to broader functions as well as names for those functions. As of HUMAnN 4, this database is required when using HUMAnN outside of a demo context, as described in the installation instructions.

---
- **From a statistical power perspective, what is an advantage of regrouping gene family abundances to a smaller list of group abundances?**
- **What is a more practical advantage of regrouping?**
---

## 5. Plotting stratified functions

For this section, we'll operate on a table of pathway abundances from \~400 samples from the Human Microbiome Project (as originally profiled by HUMAnN 2.0):

- [hmp\_pathabund.pcl](https://raw.githubusercontent.com/biobakery/biobakery/master/test_suite/biobakery_tests/data/humann/input/hmp_pathabund.pcl)

Download or copy (if in VM: `cp input/hmp_pathabund.pcl .`) this file to your working directory and examine it using `less`:

```
less -S hmp_pathabund.pcl
```

Which yields:

```
FEATURE \ SAMPLE                                                                                      SRS011084    SRS011086      SRS011090
STSite                                                                                                Stool        Tongue_dorsum  Buccal_mucosa
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis                                                  0.000498359  0.000628096    0.000304951
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Acidovorax.s__Acidovorax_ebreus               0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Bacteroides.s__Bacteroides_finegoldii         0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Haemophilus.s__Haemophilus_influenzae         0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Klebsiella.s__Klebsiella_pneumoniae           0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Staphylococcus.s__Staphylococcus_epidermidis  0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|g__Veillonella.s__Veillonella_sp_oral_taxon_158  0            0              0
1CMET2-PWY: N10-formyl-tetrahydrofolate biosynthesis|unclassified                                     7.89502e-06  1.60101e-05    0
```

We can see three samples from three different body sites (via the `STSite` metadatum). A single pathway, N10-formyl-tetrahydrofolate biosynthesis (`1CMET2-PWY`), and its stratifications are visible. In these three samples, the pathway can only be assigned to the unclassified stratum, and with very low abundance. In a third sample (SRS011090) the pathway is only observed at the community level (how?).

Using [MaAsLin](https://huttenhower.sph.harvard.edu/maaslin/) (or another method for making statistical associations with microbiome data), we can compare community total abundances from HUMAnN tables with sample metadata. In this case, a model relating community-total pathway abundance to sample body site reveals a strong enrichment for L-homoserine and L-methionine biosynthesis (`METSYN-PWY`) at the three oral sites (buccal mucosa, tongue, and plaque).

Now that we have identified this enrichment, use the `grep` command to explore the stratifications of this pathway from the `hmp_pathabund.pcl` file.

```
grep 'METSYN-PWY' hmp_pathabund.pcl | less -S
```

---
- **Do the major contributing species seem reasonable for an orally-enriched pathway?**
---

HUMAnN includes a utility `humann_barplot` to assist with visualizing stratified outputs. Let's use this tool to make a plot of the differentially abundant pathway we identified above:

```
humann_barplot --input hmp_pathabund.pcl --focal-metadata STSite --last-metadata STSite \
    --output plot1.png --focal-feature METSYN-PWY 
```

> Use `see plot1.png` to open the resulting figure if working in a graphical environment.)

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann3demo-plot1-2021.png)

Not terribly informative... Let's try adding a "sort" on the summed stratified abundance:

```
humann_barplot --input hmp_pathabund.pcl --focal-metadata STSite --last-metadata STSite \
    --output plot2.png --focal-feature METSYN-PWY --sort sum
```

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann3demo-plot2-2021.png)

A pattern has started to emerge: we can clearly see that the oral body sites are enriched on the left (high) end of the plot. We can continue this line of analysis by adding an additional sort on body site (metadata) and "logstack" scaling (i.e. scaling the tops of the stacked bars in proportion to the log of community abundance, while scaling species contributions linearly within total bar height):

```
humann_barplot --input hmp_pathabund.pcl --focal-metadata STSite --last-metadata STSite \
    --output plot3.png --focal-feature METSYN-PWY --sort sum metadata --scaling logstack
```

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann3demo-plot3-2021.png)

We see now that the pathway is most strongly enriched in the buccal mucosa, where it is contributed almost exclusively by *Streptococcus* species. The pathway's relative abundance in the other two oral sites is generally lower (by about an order of magnitude, as emphasized on the log scale), and is more often "unclassified" at the tongue body site.

---
- **How could you find other pathways with a similar abundance distribution in this functional profile?**
- **What might be causing the "unclassified" contributors of homoserine/methionine synthesis in tongue dorsum communities?**
---

Let's examine one additional pathway, coenzyme A biosynthesis (`COA-PWY`), which is more broadly conserved across body sites:

```
humann_barplot --input hmp_pathabund.pcl --focal-metadata STSite --last-metadata STSite \
    --output plot4.png --focal-feature COA-PWY --sort sum
```

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann3demo-plot4-2021.png)

Now sorting by total abundance is less informative. To remedy that, let's try some additional plotting options: 1) regrouping species to genera (`--as-genera`), 2) removing samples that lack the coenzyme A biosynthesis pathway (`--remove-zeros`), 3) and sorting on ecological similarity (`--sort braycurtis`):

```
humann_barplot --input hmp_pathabund.pcl --focal-metadata STSite --last-metadata STSite \
    --output plot5.png --focal-feature COA-PWY --sort braycurtis --scaling logstack --as-genera --remove-zeros 
```

![](https://raw.githubusercontent.com/biobakery/biobakery/master/images/humann3demo-plot5-2021.png)

Notably, sorting by the similarity of pathway contributions has tended to group samples from the same body site even without the explicit metadata sort. This is because, for broadly distributed pathways, organismal contributions tend to follow overall sample ecology (which tends to be quite different from one body site to the next). This plot also includes an appearance of the dark gray "other" bin, which in this case represents the sum of contributions from named genera that were outside of the top *N* we selected for coloring (default *N*=18).

---
- **Is it surprising to see coenzyme A biosynthesis present in diverse human body site microbiomes?**
---