<h1>Welcome to the MetaWIBELE tutorial</h1>

**MetaWIBELE** (**W**orkflow to **I**dentify novel **B**ioactive **Ele**ments in the microbiome) is a workflow to efficiently and systematically identify uncharacterized microbial community gene products with potential bioactivity. It prioritizes candidate gene products from assembled metagenomes using a combination of sequence homology, secondary-structure-based functional annotations, phylogenetic binning, ecological distribution, and phenotypic population statistics to target candidate bioactives linked to phenotypes such as IBD. MetaWIBELE is available as a module of bioBakery [bioBakery repository](https://github.com/biobakery).


**For additional information, read the** [MetaWIBELE User Manual](https://github.com/biobakery/metawibele/)

Support for MetaWIBELE is available via [the MetaWIBELE channel](https://forum.biobakery.org/c/Microbial-community-profiling/MetaWIBELE) of the bioBakery Support Forum.

---

<h2>Contents</h2>

<!-- TOC -->

- [1. Setup](#1-setup)
    - [1.1 Requirements](#11-requirements)
    - [1.2 Installation](#12-installation)
        - [1.2.1 Download MetaWIBELE](#121-download-metawibele)
        - [1.2.2 Install MetaWIBELE](#122-install-metawibele)
        - [1.2.3 Download dependent databases](#123-download-dependent-databases)
- [2. MetaWIBELE utility: preprocessing metagenomic sequencing reads](#2-metawibele-utility-preprocessing-metagenomic-sequencing-reads)
    - [2.1 MetaWIBELE-preprocess input files](#21-metawibele-preprocess-input-files)
    - [2.2 Running MetaWIBELE utility: preprocessing module](#22-running-metawibele-utility-preprocessing-module)
    - [2.3 Preprocessing outputs](#23-preprocessing-outputs)
- [3. Characterizing assembled metagenomic genes](#3-characterizing-assembled-metagenomic-genes)
    - [3.1 MetaWIBELE-characterize input files](#31-metawibele-characterize-input-files)
    - [3.2 Running MetaWIBELE: characterization module](#32-running-metawibele-characterization-module)
    - [3.3 MetaWIBELE characterization outputs](#33-metawibele-characterization-outputs)
        - [3.3.1 protein families](#331-protein-families)
        - [3.3.2 global-homology based annotations](#332-global-homology-based-annotations)
        - [3.3.3 domain-motif annotations](#333-domain-motif-annotations)
        - [3.3.4 abundance annotations](#334-abundance-annotations)
        - [3.3.5 finalized annotations](#335-finalized-annotations)
        	- [demo\_proteinfamilies\_annotation.tsv](#demo_proteinfamilies_annotationtsv)
        	- [demo\_proteinfamilies\_annotation.attribute.tsv](#demo_proteinfamilies_annotationattributetsv)
        	- [demo\_proteinfamilies\_annotation.taxonomy.tsv](#demo_proteinfamilies_annotationtaxonomytsv)
        	- [demo\_proteinfamilies\_relab.tsv](#demo_proteinfamilies_relabtsv)
- [4. Prioritizing metagenomic protein families](#4-prioritizing-metagenomic-protein-families)
    - [4.1 MetaWIBELE-prioritize input files](#41-metawibele-prioritize-input-files)
    - [4.2 Running MetaWIBELE: prioritization module](#42-running-metawibele-prioritization-module)
    - [4.3 MetaWIBELE prioritization outputs](#43-metawibele-prioritization-outputs)
        - [demo\_unsupervised\_prioritization.rank.tsv](#demo_unsupervised_prioritizationranktsv)
        - [demo\_supervised\_prioritization.rank.tsv](#demo_supervised_prioritizationranktsv)
        - [demo\_supervised\_prioritization.rank.selected.tsv](#demo_supervised_prioritizationrankselectedtsv)
- [5. Advanced MetaWIBELE topics](#5-advanced-metawibele-topics)
    - [5.1 MetaWIBELE supervised prioritization with binary filtering](#51-metawibele-supervised-prioritization-with-binary-filtering)
    - [5.2 Building dependent databases](#52-building-dependent-databases)
		- [5.2.1 create local uniref databases](#521-create-local-uniref-databases)
		- [5.2.2 create local domain databases](#522-create-local-domain-databases)
<!-- /TOC -->

-----

<h2>Workflow</h2>

![workflow.png](https://www.dropbox.com/s/vsg7baww6utske1/MetaWIBELE_overview.png?raw=1)

-----

## 1. Setup

### 1.1 Requirements

1. [Python](https://www.python.org/) (version >= 3.7, required pandas,scipy packages)
2. [AnADAMA2](https://huttenhower.sph.harvard.edu/anadama2) (version >= 0.7.4-devel)
3. [CD-hit](http://weizhongli-lab.org/cd-hit/) (version >= 4.7)
4. [Diamond](http://www.diamondsearch.org/index.php) (version >= 0.9.5)
5. [MSPminer](https://www.enterome.com/downloads/) (version >= 2)
6. [MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin2) (version >= 1.1.2) (only required if using MaAsLin2 to associate with environmental parameters or phenotypes)
7. [Interproscan](https://github.com/ebi-pf-team/interproscan/wiki) (version >= 5.31-70) (only required if using Interproscan to annotate domains and motifs)
8. [Signalp](http://www.cbs.dtu.dk/services/SignalP-4.1/) (version >= 4.1) (only required if using Signalp to annotate signal peptides integrated in interproscan)
9. [TMHMM](http://www.cbs.dtu.dk/services/TMHMM/) (version >= 2.0) (only required if using TMHMM to annotate transmembrane proteins integrated in interproscan)
10. [Phobius](http://phobius.sbc.su.se/) (version >= 1.01) (only required if using Phobius to annotate both signal peptides and transmembrane proteins integrated in interproscan)
11. [PSORTb](https://psort.org/documentation/index.html) (version >= 3.0) (only required if using PSORTb to predict subcellular localization)
12. **Optional**: only required if using MetaWIBELE utitlity to preprocess metagenomic sequencing reads
	* [MEGAHIT](https://github.com/voutcn/megahit) (version >= 1.1.3) 
	* [Prokka](https://github.com/tseemann/prokka) (version >= 1.14-dev; recommend to not set '-c' parameter when running prodigal with metagenome mode)
	* [Prodigal](https://github.com/hyattpd/Prodigal) (version >= 2.6)
	* [USEARCH](http://www.drive5.com/usearch/) (version >= 9.0.2132_i86linux64)
	* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (version >= 2.3.2)
	* [SAMtools](https://github.com/samtools/) (version >= 1.9)
	* [featureCounts](http://bioinf.wehi.edu.au/featureCounts/) (version >= 1.6.2)

**Note:** Please install the required software in a location in your `$PATH`. If you always run with gene catalogs, the optional softwares are not required. Also if you always run with one or more bypass options (for information on bypass options, see optional arguments to the section [Workflow by bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode), the software required for the steps you bypass does not need to be installed.


### 1.2 Installation

Please note, if you are using a bioBakery machine image (e.g. in Google Cloud) you do not need to install MetaWIBELE because the tool and its dependencies are already installed.


#### 1.2.1 Download MetaWIBELE
You can download the latest MetaWIBELE release or the development version. The source contains example files.

Option 1: Latest Release (Recommended)

* download [metawibele-master.zip](https://github.com/biobakery/metawibele/archive/master.zip) and unpack the latest release of MetaWIBELE

Option 2: Development Version

* Create a clone of the Git repository 
	* `$ git clone https://github.com/biobakery/metawibele.git`
* You can always update to the latest version of the repository with:
	* `$ git pull --update`


#### 1.2.2 Install MetaWIBELE

* Installing from source
	* Move to the MetaWIBELE directory
		* `$ cd $MetaWIBELE_PATH`

	* Install MetaWIBELE package
		* `$ python setup.py install`
		* If you do not have write permissions to `/usr/lib/`, then add the option --user to the install command. This will install the python package into subdirectories of `~/.local/`. Please note when using the --user install option on some platforms, you might need to add `~/.local/bin/` to your $PATH as it might not be included by default. You will know if it needs to be added if you see the following message `metawibele: command not found` when trying to run MetaWIBELE after installing with the --user option. 
		* Similarly, you can also specify the installation directory using --prefix option which will install the python package into the directory `$YOUR_INSTALL_DIR` that is a directory on PYTHONPATH and which Python reads ".pth" files from. You might need to add `$YOUR_INSTALL_DIR/bin` to your `$PATH` as it might not be included by default.
		
		
#### 1.2.3 Download dependent databases
1. **Download UniRef databases**
	We have built these dependent uniref databases based on UniProt/UniRef 2019_01 sequences and annotations which have also been host by [HUMAnN](https://github.com/biobakery/humann). You can download and uncompress these databases and provide `$UNIREF_LOCATION` as the location to install the database.
	
	* full UniRef90 database (11.0GB): [uniref90_annotated.tar.gz](http://huttenhower.sph.harvard.edu/humann2_data/uniprot/uniref_annotated/uniref90_annotated_v201901.tar.gz)
	* additional UniRef90 mapping files (3.0 GB): [full_mapping.tar.gz](http://huttenhower.sph.harvard.edu/humann2_data/full_mapping_v201901.tar.gz)
		
2. **Download global configuration template**

	To run MetaWIBELE, one global configuration file `metawibele.cfg` is required to make basic settings. 

	* Download `metawibele.cfg` into  your working directory:
		* `$ metawibele_download_config --config-type global`
	* Make required configurations in `metawibele.cfg` to run MetaWIBELE:
	
		* Specify your input files and output folder:

		```
		[input]
		# Study name
		study = 
		# The absolute path of metadata file
		metadata = 
		# The absolute path of protein sequences of representatives of gene catalogs
		gene_catalog_prot = 
		# The absolute path of reads counts table across samples of gene catalogs
		gene_catalog_count = 

		[output]
		# The prefix name for output results
		basename = 
		# The output directory
		output_dir =
		``` 
		
		* Specify the path of uniref databases:
	
		```
		[database]
		# The absolute path of uniref databases folder.
		uniref_db = 
		# The domain databases used by MetaWIBELE. [data_path] provide the absolute path of the domain databases folder; [none] use the dedault domain databases installed in the metawibele package [ Default: none ]
		domain_db = none 
		```
		
		* Specify applied computational resources:

		```
		[computation]
		# The number of cores that you’re requesting [ Default: 1 ]
		threads = 1
		# The amount of memory (in MB) that you will be using for your job [ Default: 20000 ] 
		memory = 20000
		# The amount of time (in minute) that you will be using for your job [ Default: 60 ]
		time = 60
		```

		* Specify parameter settings for annotations

		```
		[abundance]
		# The absolute path of config file used by MSPminer. [config_file] provide the mspminer config file; [none] use the dedault config files installed in the metawibele package [ Default: none ]
		mspminer = none
		# The method for normalization [Choices: cpm, relab]. [cpm] copies per million units (sum to 1 million); [relab] relative abundance (sum to 1) [ Default: cpm ]  
		normalize = cpm
		# The minimum abundance for each feature [ Default: 0 ]   
		abundance_detection_level = 0

		[interproscan]
		# The appls used by interroiscan: [appls] comma separated list of analyses, [ Choices: CDD,COILS,Gene3D,HAMAP,MobiDBLite,PANTHER,Pfam,PIRSF,PRINTS,ProDom,PROSITEPATTERNS,PROSITEPROFILES,SFLD,SMART,SUPERFAMILY,TIGRFAM,Phobius,SignalP,TMHMM ]; [none] use all all analyses for running [ Default: Pfam,Phobius,SignalP,TMHMM ]
		interproscan_appl = "Pfam,SignalP,TMHMM"
		# The number of spliting files which can be annotated in parallel 	[ Default: 1 ]
		split_number = 1
	
		[maaslin2]
		# The absolute path of Maaslin2 executable file, e.g. /my/path/Maaslin2/R/Maaslin2.R [ Default: Maaslin2.R ]
		maaslin2_cmmd = Maaslin2.R
		# The minimum abundance for each feature [ Default: 0 ]  
		min_abundance = 0 
		# The minimum percent of samples for which a feature is detected at minimum abundance [ Default: 0.1 ]
		min_prevalence = 0.1  
		# The q-value threshold for significance [ Default: 0.25 ]
		max_significance = 0.25
		# The normalization method to apply [ Choices: TSS, CLR, CSS, NONE, TMM ], [ Default: TSS ]
		normalization = NONE
		# The transform to apply [ Choices: LOG, LOGIT, AST, NONE ],  [ Default: LOG ]
		transform = LOG
		# The analysis method to apply [ Choices: LM, CPLM, ZICP, NEGBIN, ZINB ], [ Default: LM ]
		analysis_method = LM
		# The fixed effects for the model, comma-delimited for multiple effects [ Default: all ]
		fixed_effects = all
		# The random effects for the model, comma-delimited for multiple effects [ Default: none ]
		random_effects = none
		# The correction method for computing the q-value [ Default: BH ]
		correction = BH
		# Apply z-score so continuous metadata are on the same scale [ Default: TRUE ]pply z-score so continuous metadata are on the same scale [ Default: TRUE ]
		standardize = TRUE
		# Generate a heatmap for the significant associations [ Default: FALSE ]
		plot_heatmap = FALSE
		# In heatmap, plot top N features with significant associations [ Default: FALSE ]
		heatmap_first_n = FALSE
		# Generate scatter plots for the significant associations [ Default: FALSE ]
		plot_scatter = FALSE
		# The number of R processes to run in parallel [ Default: 1 ]
		maaslin2_cores = 1
		# The minimum percent of case-control samples used for comparision in which a feature is detected [ Default: 0.1 ]
		tshld_prevalence = 0.10
		# The q-value threshold for significance used as DA annotations [ Default: 0.05 ]
		tshld_qvalue = 0.05
		# The statistic used as effect size [ Choices: coef, mean(log) ]. [coef] represents the coefficient from the model; [mean(log)] represents the difference of mean values between case and control conditions. [  Default: mean(log) ]
		effect_size = mean(log)
		# The main phenotype metadata used for prioritization, e.g. metadata1. [ Default: none ]: skip the association with environmental/phenotypic parameters
		phenotype = none
		# Case and control metadata pairs for phenotype metadata variables; use semicolon to seperate variables, e.g. "metadata1:case_status1|control_status1;metadata2:case_status2|control_status2,case_status3|control_status2". [Default: none] where metadata values for the main phenotype will be sorted based on alphabet order and the value with the smallest alphabet order will be treated as control status.
		case_control_status = none
		```

---

## 2. MetaWIBELE utility: preprocessing metagenomic sequencing reads

### 2.1 MetaWIBELE-preprocess input files
MetaWIBELE provides utilities to build gene catalogs by starting with QC'ed shotgun sequencing reads.

This tutorial will use demo input files distributed with the MetaWIBELE installation under the `examples/raw_reads/` directory. If you installed with `pip` or `conda` and don't have these handy, you can obtain copies by right-clicking these links and selecting "save link as":


- [sample1_R1.fastq.gz](https://github.com/biobakery/metawibele/examples/input/raw_reads/sample1_R1.fastq.gz)
- [sample1_R2.fastq.gz](https://github.com/biobakery/metawibele/examples/input/raw_reads/sample1_R2.fastq.gz)
- [sample2_R1.fastq.gz](https://github.com/biobakery/metawibele/examples/input/raw_reads/sample2_R1.fastq.gz)
- [sample2_R2.fastq.gz](https://github.com/biobakery/metawibele/examples/input/raw_reads/sample2_R2.fastq.gz)


### 2.2 Running MetaWIBELE utility: preprocessing module
A utility workflow in MetaWIBELE package for preprocessing metagenomes reads, used for (i) metagenomic assembly, (ii) open reading frame prediction, (iii) non-redundant gene catalogs construction and (iv) gene abundance estimation.

`$ metawibele preprocess --input demo_data/input/raw_reads/ --output output/preprocess/ --output-basename demo --extension-paired "_R1.fastq.gz,_R2.fastq.gz" --extension ".fastq.gz" --local-jobs 4`

**Note:**

* QC'ed shotgun sequencing metagenome file (fastq, fastq.gz, fasta, or fasta.gz format)
* See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The workflow runs with the default settings for all main tool subtasks. If you need to customize your workflow settings for the preprocessing workflow to determine the optimum setting, you can change the parameter settings.
* For example, `--extension-paired "$R1_suffix,$R2_suffix"`, `--extension "$fastq_suffix"` (what are the following part after `$SAMPLE` in the input file names) will modify the default settings when running the assembly task.


This command yields:

```
(Jun 20 12:51:22) [ 0/36 -   0.00%] **Started  ** Task  0: demo_MSM5LLDA__megahit
(Jun 20 12:51:33) [ 4/36 -  11.11%] **Started  ** Task  7: ln__demo_MSM5LLDA.contigs.fa
(Jun 20 12:51:33) [ 5/36 -  13.89%] **Started  ** Task  9: format_contig_table
(Jun 20 12:51:38) [14/36 -  38.89%] **Started  ** Task 28: ln__demo_MSM79HEY.ffn
(Jun 20 12:51:39) [18/36 -  50.00%] **Started  ** Task 25: ln__demo_MSM5LLDA.ffn
(Jun 20 12:51:40) [24/36 -  66.67%] **Started  ** Task 39: extract_complete_ORF_seq
(Jun 20 12:51:43) [28/36 -  77.78%] **Started  ** Task 44: extract_non_redundance_seq
(Jun 20 12:51:46) [32/36 -  88.89%] **Started  ** Task 51: ln__demo_MSM5LLDA.sort.bed
```


### 2.3 Preprocessing outputs

**Main output files**

Two main output files used for MetaWIBELE:

```
output/preprocess/demo_genecatalogs.centroid.faa
output/preprocess/demo_genecatalogs_counts.all.tsv

```

**Intermediate files** 

1. assembly results
	
	* `output/preprocess/assembly/demo_contig_sequence.fasta`: contig sequences
	* The assembly outputs for each of sample are in `output/preprocess/assembly/` folder.

2. gene-calling results
	
	* `output/preprocess/demo_gene_info.tsv`: all gene calls information
	* `output/preprocess/demo_combined_gene_protein_coding.sorted.fna`: nucleotide sequences for all ORFs sorted.
	* `output/preprocess/demo_combined_protein.sorted.faa`: protein sequences for all ORFs sorted by gene length.
	* `output/preprocess/demo_combined_gene_protein_coding.complete.sorted.fna`: nucleotide sequences for all complete ORFs sorted by gene length.
	* `output/preprocess/demo_combined_protein.complete.sorted.faa`: protein sequences for all complete ORFs sorted by gene length.
	* The gene-calling outputs from prodigal are in `output/preprocess/gene_calls` folder. 
	* The gene-annotation outputs from prokka are in `output/preprocess/gene_annotation` folder.
	
3. gene catalogs
	
	* `output/preprocess/demo_genecatalogs.clstr`: clustering information for non-redudant gene catalogs
	* `output/preprocess/demo_genecatalogs.centroid.fna`: nucleotide sequences of representatives for gene catalogs.
	* `output/preprocess/demo_genecatalogs.centroid.faa`: protein sequences of representatives for gene catalogs.
	* `output/preprocess/demo_genecatalogs_counts.all.tsv`: reads counts of gene catalogs across samples.
	* All mapping outputs for each sample are in `output/preprocess/mapping` folder. 


---
- **Questions**
---


## 3. Characterizing assembled metagenomic genes


### 3.1 MetaWIBELE-characterize input files
MetaWIBELE can start with gene catalogs with protein sequences and reads counts inforamtion:

	
* protein seqeuences for non-redudant gene catalogs, e.g. [demo_genecatalogs.centroid.faa](https://github.com/biobakery/metawibele/examples/input/demo_genecatalogs.centroid.faa)
* reads counts table for non-redudant gene catalogs, e.g. [demo\_genecatalogs_counts.all.tsv](https://github.com/biobakery/metawibele/examples/input/demo_genecatalogs_counts.all.tsv)
* metadata file, e.g. [demo\_mgx_metadata.tsv](https://github.com/biobakery/metawibele/examples/input/demo_mgx_metadata.tsv)
* all the above information can be specified in the `metawibele.cfg` file.


This tutorial will use demo input files distributed with the MetaWIBELE installation under the `examples` directory. If you installed with `pip` or `conda` and don't have these handy, you can obtain copies by right-clicking these links and selecting "save link as":


- [demo_genecatalogs.centroid.faa](https://github.com/biobakery/metawibele/examples/input/demo_genecatalogs.centroid.faa)
- [demo\_genecatalogs_counts.all.tsv](https://github.com/biobakery/metawibele/examples/input/demo_genecatalogs_counts.all.tsv)
- [demo\_mgx_metadata.tsv](https://github.com/biobakery/metawibele/examples/input/demo_mgx_metadata.tsv)


### 3.2 Running MetaWIBELE: characterization module

A canonical MetaWIBELE run uses gene catalogs to build protein families and annotate them functionally and taxonomically. By default, protein families are annotated using global-homology based, domain/motif-based, and abundance-based approaches. From the `examples` folder (or the location where you saved gene catalogs and sample metadata information above) execute the following:


`$ metawibele characterize --output output/ --local-jobs 4 --bypass-psortb`

**Note:**

* Make sure the global configuration file `metawibele.cfg` is in your working directory.
* In the command replaces `output/` with the path to the folder to write output files. See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The workflow runs with the default settings to run all modules. These settings will work for most data sets. However, if you need to customize your workflow settings for the preprocessing workflow to determine the optimum setting. You can run with one or more bypass options (for information on bypass options, see optional arguments to the section [Workflow by bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode).
	

This command yields:

```
(Jun 20 12:53:29) [ 0/84 -   0.00%] **Ready    ** Task 115: metadata_format
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task 30: interproscan____split2
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task 32: interproscan____split3
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task 34: interproscan____split4
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task 27: interproscan____split1
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task  0: clustering-proteins
(Jun 20 12:53:31) [ 0/84 -   0.00%] **Ready    ** Task  9: uniref_annotator
(Jun 20 12:53:31) [ 1/84 -   1.19%] **Completed** Task 115: metadata_format
(Jun 20 12:53:38) [ 2/84 -   2.38%] **Completed** Task  0: clustering-proteins
(Jun 20 12:53:38) [ 2/84 -   2.38%] **Ready    ** Task  3: clustering-proteins
(Jun 20 12:53:38) [ 2/84 -   2.38%] **Ready    ** Task  4: ln__clustering-proteins
(Jun 20 12:53:38) [ 2/84 -   2.38%] **Ready    ** Task  5: extract_cluster_CD-hit
(Jun 20 12:53:40) [ 3/84 -   3.57%] **Completed** Task  9: uniref_annotator
(Jun 20 12:53:40) [ 3/84 -   3.57%] **Ready    ** Task 13: uniref_annotator_stat
(Jun 20 12:53:40) [ 4/84 -   4.76%] **Completed** Task  3: clustering-proteins
(Jun 20 12:53:40) [ 5/84 -   5.95%] **Completed** Task  4: ln__clustering-proteins
(Jun 20 12:53:41) [ 6/84 -   7.14%] **Completed** Task  5: extract_cluster_CD-hit
(Jun 20 12:53:41) [ 6/84 -   7.14%] **Ready    ** Task  7: ln__clustering-proteins
(Jun 20 12:53:41) [ 6/84 -   7.14%] **Ready    ** Task  8: ln__clustering-proteins
(Jun 20 12:53:43) [ 7/84 -   8.33%] **Completed** Task 13: uniref_annotator_stat
(Jun 20 12:53:43) [ 7/84 -   8.33%] **Ready    ** Task 15: uniref_protein
(Jun 20 12:53:43) [ 8/84 -   9.52%] **Completed** Task  7: ln__clustering-proteins
(Jun 20 12:53:43) [ 9/84 -  10.71%] **Completed** Task  8: ln__clustering-proteins
```

Note the characterization phases of MetaWIBELE-characterize in the above log: 1) building protein families, 2) mapping proteins to uniref (global-homology based annotation), 3) characterizing protein domains and motifs for protein families (domain-motif based annotation), 4) profiling taxonomy by binning co-abundance gene catalogs and propagating taxa to unclassified genes, building abundance table for protein families and associating with the environmental parameters or phenotypes.

---
- **Question?**
---


### 3.3 MetaWIBELE characterization outputs

Four main output subfolder including main outputs of each step will be created:

```
output/characterization/clustering
output/characterization/global_homology_annotation
output/characterization/domain_motif_annotation
output/characterization/abundance_annotation
```

These are the main finalized characterization output files:

```
output/characterization/characterization/demo_proteinfamilies_annotation.tsv
output/characterization/characterization/demo_proteinfamilies_annotation.attribute.tsv
output/characterization/characterization/demo_proteinfamilies_annotation.taxonomy.tsv
output/characterization/characterization/demo_proteinfamilies_relab.tsv
```

Let's inspect the contents of the individual subfolder for each annotation step:

#### 3.3.1 protein families

This folder contains the outputs by clustering proteins into **proteins family** by using the same criteria for building UniRef90 clusters.


#### 3.3.2 global-homology based annotations

This folder contains the outputs by querying each sequence in protein families against the UniRef90 database by performing a protein-level search


#### 3.3.3 domain-motif annotations
This folder contains the outputs by using the local-homology approach (domain/motif search) to characterize the secondary structures of protein families.


#### 3.3.4 abundance annotations
This folder contains the outputs by implementing a non-homology based strategy compromising (i) taxonomic annotation with phylogenetic binning, (ii) abundance profiling for protein families, and (iii) association with environmental parameters or phenotypes based on differential abundance. 


#### 3.3.5 finalized annotations

##### demo\_proteinfamilies\_annotation.tsv
		
```
	familyID    annotation  feature category    method  AID
	Cluster_1   demo    study   project Shotgun NA
	Cluster_1   Cluster_1   protein_family  Denovo_clustering   CD-hit  Cluster_1__Denovo_clustering
	Cluster_1   UniRef90_A0A3E2UKI3 strong_homology UniRef90_homology   UniRef90    Cluster_1__UniRef90_homology
	Cluster_1   Faecalibacterium prausnitzii    Species Taxonomy_characterization   Taxonomy_annotation	Cluster_1__Taxonomy_characterization
	Cluster_1   UniRef90_uncharacterized    UniRef90_uncharacterized    UniRef90_characterization   UniRef90    Cluster_1__UniRef90_uncharacterized
	Cluster_1   184.02247661692778  DNA_abundance   Denovo_characterization DNA Cluster_1__DNA_abundance
	Cluster_1   0.9410658307210031  DNA_prevalence  Denovo_characterization DNA Cluster_1__DNA_prevalence
	Cluster_1   PF00408:PF02878;PF00408:PF02879;PF00408:PF02880;PF02878:PF02879;PF02878:PF02880;PF02879:PF02880 DOMINE_interaction  Denovo_characterization DOMINE  Cluster_1__DOMINE_interaction
	...
```
	
* This file details the annotation of each protein family in the community. Protein families are groups of evolutionarily-related protein-coding sequences that often perform similar functions.
* MetaWIBELE annotate protein family by combining global-homology similarity, local-homology similarity, and non-homology based methods.
* The annotations for each protein family coming from multiple information sources, e.g. biochemical annotation, taxonomical annotation, ecological properties and association with environmental parameters or phenotypes, etc.
			

##### demo\_proteinfamilies\_annotation.attribute.tsv
	
```
	TID AID key value
	1   Cluster_1__Denovo_clustering    repID   HSMA33LJ_27125
	2   Cluster_1__Denovo_clustering    rep_length  504
	3   Cluster_1__Denovo_clustering    cluster_size    139
	4   Cluster_1__UniRef90_homology    UniProtKB   A0A3E2UKI3_9FIRM
	5   Cluster_1__UniRef90_homology    description Phosphoglucosamine mutase
	6   Cluster_1__UniRef90_homology    organism    Faecalibacterium prausnitzii
	7   Cluster_1__UniRef90_homology    query_cov_type  high_confidence
	8   Cluster_1__UniRef90_homology    mutual_cov_type high_confidence
	9   Cluster_1__UniRef90_homology    identity    95.2
	10  Cluster_1__UniRef90_homology    query_coverage  0.9146825396825397
	11  Cluster_1__UniRef90_homology    mutual_coverage 0.9146825396825397
	12  Cluster_1__UniRef90_homology    taxa_id 1239
	13  Cluster_1__UniRef90_homology    taxa_name   Firmicutes
	...
```
	
* This is the supplementary results for characterization.
* Each of item is the supplemental information about the corresponding results. `AID` is the key to connect `$BASENAME_proteinfamilies_annotation.tsv` with `$BASENAME_proteinfamilies_annotation.attribute.tsv`.
	
	
##### demo\_proteinfamilies\_annotation.taxonomy.tsv
	
```
	familyID    study   map_type    query_type  mutual_type identity    query_coverage  mutual_coverage detail  Tax TaxID   Rep_Tax Rep_TaxID   organism    UniProtKB   unirefID    note    msp_name    msp_taxa_name   msp_taxa_id MSP_Tax MSP_TaxID   MSP_Rep_Tax MSP_Rep_TaxID   taxa_id taxa_name   taxa_rank   taxa_lineage
	Cluster_1   demo    UniRef90_uncharacterized    high_confidence high_confidence 95.2    0.9146825396825397  0.9146825396825397  Phosphoglucosamine mutase   Firmicutes  1239    Faecalibacterium prausnitzii    853 Faecalibacterium prausnitzii    A0A3E2UKI3_9FIRM    UniRef90_A0A3E2UKI3 good    msp_unknown NA  NA  Faecalibacterium prausnitzii    853 Faecalibacterium prausnitzii    853 853 Faecalibacterium prausnitzii    Species k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii
	Cluster_10  demo    UniRef90_uncharacterized    high_confidence high_confidence 93.3    0.9782608695652174  0.9782608695652174  MafF    Bacteria    2   Escherichia coli    562 Escherichia coli    B8QUG6_ECOLX    UniRef90_B8QUG6 good    msp_unknown NA  NA  NA  NA  Escherichia coli    562 562 Escherichia coli    Species k__Bacteria|p__Proteobacteria|c__Gammaproteobacteria|o__Enterobacterales|f__Enterobacteriaceae|g__Escherichia|s__Escherichia_coli
	Cluster_100 demo    UniRef90_characterized  high_confidence high_confidence 95.8    1.0 1.0 Uncharacterized protein Clostridiales   186802  Faecalibacterium prausnitzii M21/2  411485  Faecalibacterium prausnitzii M21/2  A8SEK6_9FIRM    UniRef90_A8SEK6 good    msp_unknown NA  NA  Faecalibacterium prausnitzii M21/2  411485  Faecalibacterium prausnitzii M21/2  411485  411485  Faecalibacterium prausnitzii M21/2  Terminal    k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii|t__Faecalibacterium_prausnitzii_M21/2
	Cluster_1000    demo    UniRef90_characterized  high_confidence high_confidence 99.8    1.0 1.0 FeS assembly protein SufD   Bacteroidaceae  815 Bacteroides fragilis HMW 615    1073387 Bacteroides fragilis HMW 615    K1GB77_BACFG    UniRef90_K1GB77 good    msp_02  Bacteroides fragilis    817 Bacteroides 816 Bacteroides fragilis HMW 615    1073387 1073387 Bacteroides fragilis HMW 615    Terminal    k__Bacteria|p__Bacteroidetes|c__Bacteroidia|o__Bacteroidales|f__Bacteroidaceae|g__Bacteroides|s__Bacteroides_fragilis|t__Bacteroides_fragilis_HMW_615
	Cluster_10000   demo    UniRef90_characterized  high_confidence high_confidence 90.9    0.900355871886121   0.900355871886121   Methanol dehydrogenase  Faecalibacterium    216851  Faecalibacterium prausnitzii    853 Faecalibacterium prausnitzii    A0A329U1M8_9FIRM    UniRef90_A0A329U1M8 good    msp_unknown NA  NA  NA  NA  Faecalibacterium prausnitzii    853 853 Faecalibacterium prausnitzii    Species k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Ruminococcaceae|g__Faecalibacterium|s__Faecalibacterium_prausnitzii
	...
```
	
* These files report the detailed information about taxonomic annotation.
* `$BASENAME_proteinfamilies_annotation.taxonomy.all.tsv` shows the taxonomic information at each of taxonomic level.
	
	
##### demo\_proteinfamilies\_relab.tsv

```
	ID      CSM5FZ3N_P      CSM5FZ3R_P      CSM5FZ3T_P      CSM5FZ3V_P      CSM5FZ3X_P      CSM5FZ3Z_P      CSM5FZ42_P      CSM5F
	Cluster_1       399.304 15.8845 0       171.157 1.41663 0.275544        1.16031 0       0       8.46607 321.148 60.9853 347.5
	Cluster_10      11.1512 8.81212 9.00341 5.77603 0       3.019   4.62291 5.2878  2.12412 7.00065 8.10752 27.1621 47.862  39.04
	Cluster_100     54.6202 26.7423 0       13.5309 8.26367 0       2.21515 11.261  0       44.7264 12.0862 65.9435 284.451 165.2
	Cluster_1000    21.6101 11.235  134.379 157.494 244.854 361.196 93.9497 126.383 269.297 0       280.881 13.575  11.6934 20.65
	Cluster_10000   62.6742 4.6883  0       48.853  0       0       0       0       0       0       72.9965 2.8902  20.9542 16.77
	Cluster_10001   2.42532 7.18719 0       0.628126        0       0       0       0       0       12.5615 7.93502 2.21535 8.351
	...
```
		
* This is the relative abundance per protein family across samples.
* Protein family abundance is reported in copies per million (CPM) units, which is "total sum scaling (TSS)"-style normalization: each sample is constrained to sum to 1 million. First, each protein family is normalized to RPK (reads per kilobase) units for gene length normalization; RPK units reflect relative gene (or transcript) copy number in the community. Then, RPK values are further sum-normalized (CPM) to adjust for differences in sequencing depth across samples. Further information can refer to the normalization approach in [HUMAnN](https://github.com/biobakery/humann). 
	

---
- **Question?**
---


## 4. Prioritizing metagenomic protein families

### 4.1 MetaWIBELE-prioritize input files

After finishing MetaWIBELE-characterize module, MetaWIBELE can do prioritization to identify important proteins.

* anntation file produced by MetaWIBELE-characterize workflow: $OUTPUT_DIR/characterization/$BASENAME\_proteinfamilies\_annotation.tsv
* attribute file produced by MetaWIBELE-characterize workflow: $OUTPUT_DIR/characterization/$BASENAME\_proteinfamilies\_annotation.attribute.tsv
	 

### 4.2 Running MetaWIBELE: prioritization module

A canonical MetaWIBELE run will prioritize protein families using unsupervised and supervised approaches. By default, protein families are 1) quantitatively ranking based on ecological properties (abundance and prevalence) and/or associations with environmental parameters or phenotypes (q-value and effect size), 2) prioritizing based on specific interested functions by binary filtering.

From the working directory where you executed MetaWIBELE-characterize module execute the following:

`$ metawibele prioritize --input output/characterization/ --output output/ --local-jobs 4`

**Note:**

* Make sure the global configuration file `metawibele.cfg` is in your working directory.
* In the command replaces $INPUT with the path to the folder containing your characterization input files and $OUTPUT with the path to the folder to write output files. See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The workflow runs with the default settings to run all modules. These settings will work for most data sets. However, if you need to customize your workflow settings for the preprocessing workflow to determine the optimum setting. You can run with one or more bypass options (for information on bypass options, see optional arguments to the section [Workflow by bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode).
	

This command yields:

```
(Jun 20 13:05:45) [0/6 -   0.00%] **Ready    ** Task 5: quantify_prioritization__supervised
(Jun 20 13:05:45) [0/6 -   0.00%] **Started  ** Task 5: quantify_prioritization__supervised
(Jun 20 13:05:53) [1/6 -  16.67%] **Completed** Task 5: quantify_prioritization__supervised
(Jun 20 13:05:53) [1/6 -  16.67%] **Ready    ** Task 10: finalize_prioritization__supervised_rank
(Jun 20 13:05:53) [1/6 -  16.67%] **Started  ** Task 10: finalize_prioritization__supervised_rank
(Jun 20 13:05:54) [2/6 -  33.33%] **Completed** Task 10: finalize_prioritization__supervised_rank
(Jun 20 13:05:54) [2/6 -  33.33%] **Ready    ** Task 6: filter_prioritization
(Jun 20 13:05:54) [2/6 -  33.33%] **Started  ** Task 6: filter_prioritization
(Jun 20 13:05:57) [3/6 -  50.00%] **Completed** Task 6: filter_prioritization
(Jun 20 13:05:57) [3/6 -  50.00%] **Ready    ** Task 11: finalize_prioritization__selected_priority
(Jun 20 13:05:57) [3/6 -  50.00%] **Started  ** Task 11: finalize_prioritization__selected_priority
(Jun 20 13:05:58) [4/6 -  66.67%] **Completed** Task 11: finalize_prioritization__selected_priority
(Jun 20 13:05:58) [4/6 -  66.67%] **Ready    ** Task 0: quantify_prioritization__unsupervised
(Jun 20 13:05:58) [4/6 -  66.67%] **Started  ** Task 0: quantify_prioritization__unsupervised
(Jun 20 13:06:06) [5/6 -  83.33%] **Completed** Task 0: quantify_prioritization__unsupervised
(Jun 20 13:06:06) [5/6 -  83.33%] **Ready    ** Task 8: finalize_prioritization__unsupervised_rank
(Jun 20 13:06:06) [5/6 -  83.33%] **Started  ** Task 8: finalize_prioritization__unsupervised_rank
(Jun 20 13:06:07) [6/6 - 100.00%] **Completed** Task 8: finalize_prioritization__unsupervised_rank
Run Finished
```

---
- **Question?**
---


### 4.3 MetaWIBELE prioritization outputs

Three main output subfolder including main outputs will be created:

```
output/prioritization/demo_unsupervised_prioritization.rank.table.tsv
output/prioritization/demo_supervised_prioritization.rank.table.tsv
output/prioritization/demo_supervised_prioritization.rank.selected.table.tsv
```

#### demo\_unsupervised\_prioritization.rank.table.tsv
	
```
TID familyID    evidence    value   rank    description note 
1   Cluster_2   DNA_abundance   6728.564309677419   0.9994472084024323  ranking based on single evidence    
2   Cluster_2   DNA_prevalence  0.9741935483870968  0.9994472084024323  ranking based on single evidence    
3   Cluster_2   priority_score  0.9994472084024324  0.9994472084024324  meta ranking based on multiple evidences    
4   Cluster_269 DNA_abundance   4748.32714451613    0.9983416252072969  ranking based on single evidence    
5   Cluster_269 DNA_prevalence  0.9483870967741935  0.9964068546158098  ranking based on single evidence    
6   Cluster_269 priority_score  0.9973733016134971  0.9973733016134971  meta ranking based on multiple evidences 
...
```
	
* These are the results of unsupervised prioritization based on ecological properties. Each protein family has a numeric priority score based on meta ranking.
* `$BASENAME_unsupervised_prioritization.rank.tsv` is the overall ranking for all protein families.

	

#### demo\_supervised\_prioritization.rank.table.tsv

```
TID familyID    evidence    value   rank    description note 
1   Cluster_1058    DNA_within_phenotype_abundance  1455.2607352941177  0.857379767827529   ranking based on single evidence    CD_vs_nonIBD
2   Cluster_1058    DNA_within_phenotype_prevalence 1.0 1.0 ranking based on single evidence    CD_vs_nonIBD
3   Cluster_1058    MaAsLin2_DA__mean_log   -3.7441751012074533 0.9336650082918739  ranking based on single evidence    CD_vs_nonIBD
4   Cluster_1058    MaAsLin2_DA__qvalue 5.01463564253508e-05    0.85437430786268    ranking based on single evidence    CD_vs_nonIBD
5   Cluster_1058    priority_score  0.9074740723963038  0.9074740723963038  meta ranking based on multiple evidences    CD_vs_nonIBD
6   Cluster_1152    DNA_within_phenotype_abundance  1617.4002382352937  0.9364289662797125  ranking based on single evidence    CD_vs_nonIBD
7   Cluster_1152    DNA_within_phenotype_prevalence 1.0 1.0 ranking based on single evidence    CD_vs_nonIBD
8   Cluster_1152    MaAsLin2_DA__mean_log   -3.7580207457514616 0.9380873410724156  ranking based on single evidence    CD_vs_nonIBD
9   Cluster_1152    MaAsLin2_DA__qvalue 0.000106062753712042    0.7574750830564784  ranking based on single evidence    CD_vs_nonIBD
10  Cluster_1152    priority_score  0.8980568683016749  0.8980568683016749  meta ranking based on multiple evidences    CD_vs_nonIBD
...
```
	

* These are the results of supervised prioritization by combing ecological properties and environmental/phenotypic properties. Each protein family has a numeric priority score based on meta ranking.
* `$BASENAME_supervised_prioritization.rank.tsv` is the overall ranking for all protein families.



#### demo\_supervised\_prioritization.rank.selected.table.tsv

```
TID familyID    evidence    value   rank    description note 
1   Cluster_1058    DNA_within_phenotype_abundance  1455.2607352941177  0.857379767827529   ranking based on single evidence    CD_vs_nonIBD
2   Cluster_1058    DNA_within_phenotype_prevalence 1.0 1.0 ranking based on single evidence    CD_vs_nonIBD
3   Cluster_1058    MaAsLin2_DA__mean_log   -3.7441751012074533 0.9336650082918739  ranking based on single evidence    CD_vs_nonIBD
4   Cluster_1058    MaAsLin2_DA__qvalue 5.01463564253508e-05    0.85437430786268    ranking based on single evidence    CD_vs_nonIBD
5   Cluster_1058    priority_score  0.9074740723963038  0.9074740723963038  meta ranking based on multiple evidences    CD_vs_nonIBD
6   Cluster_1152    DNA_within_phenotype_abundance  1617.4002382352937  0.9364289662797125  ranking based on single evidence    CD_vs_nonIBD
7   Cluster_1152    DNA_within_phenotype_prevalence 1.0 1.0 ranking based on single evidence    CD_vs_nonIBD
8   Cluster_1152    MaAsLin2_DA__mean_log   -3.7580207457514616 0.9380873410724156  ranking based on single evidence    CD_vs_nonIBD
9   Cluster_1152    MaAsLin2_DA__qvalue 0.000106062753712042    0.7574750830564784  ranking based on single evidence    CD_vs_nonIBD
10  Cluster_1152    priority_score  0.8980568683016749  0.8980568683016749  meta ranking based on multiple evidences    CD_vs_nonIBD
```

* This file is the result of supervised filtering of protein families based on biochemical annotations.
* These settings require that each of the prioritized protein families should 1) be significantly associated with the main phenotype, and 2) have at least one of the following features: signaling, extracellular, cellWall, outerMembrane, transmembrane, domain-domain interaction annotations. 


---
- **Question?**
---


## 5. Advanced MetaWIBELE topics
### 5.1 MetaWIBELE supervised prioritization with binary filtering
By default, MetaWIBELE will perform by using the prioritization configuration file installed in the package. **Optionally**, you can also make your own configuration file and provide them with optional arguments to MetaWIBELE. For example, the local prioritization configuration file can be provided with `--prioritization-config $PRIORITIZE_CONF` where `$PRIORITIZE_CONF` is the file includes characterization configurations.

####5.1.1 Select interested subset annotated with multiple specific biochemical annotations simultaneously**
	 
Setting `$PRIORITIZE_CONF` as following:
	
	```
	##Binary filtering for selection subset
	[filtering]
	# Filter for interested functional vignettes type [Choices: pilin | secreted_system | other user defined | none]
	vignettes = none

	# significant associations for filtering: [required] required item, [optional] optional item, [none] ignoring
	MaAsLin2_DA-sig = required

	# biochemical annotation for filtering: [required] required item, [optional] optional item, [none] ignoring
	ExpAtlas_interaction = required
	DOMINE_interaction = none
	SIFTS_interaction = none
	Denovo_signaling = required
	Denovo_transmembrane = optional
	PSORTb_extracellular = optional
	PSORTb_cellWall = optional
	PSORTb_outerMembrane = optional
	UniRef90_extracellular = optional
	UniRef90_signaling = none
	UniRef90_transmembrane = optional
	UniRef90_cellWall = optional
	UniRef90_outerMembrane = optional
	UniRef90_PfamDomain = none
	InterProScan_PfamDomain = none
	InterProScan_SUPERFAMILY = none
	InterProScan_ProSiteProfiles = none 
	InterProScan_ProSitePatterns = none
	InterProScan_Gene3D = none
	InterProScan_PANTHER = none
	InterProScan_TIGRFAM = none
	InterProScan_SFLD = none
	InterProScan_ProDom = none
	InterProScan_Hamap = none
	InterProScan_SMART = none
	InterProScan_CDD = none
	InterProScan_PRINTS = none
	InterProScan_PIRSF = none
	InterProScan_MobiDBLite = none
	```
	
* Re-run prioritization workflow for filtering:
* `$ metawibele prioritize --prioritization-config $PRIORITIZE_CONF --bypass-mandatory --selected-output demo_prioritized.selected.tsv --output $OUTPUT_DIR/`
* Output file name: $OUTPUT_DIR/prioritization demo_prioritized.selected.tsv
* This file is the results of supervised filtering of protein families based on biochemical annotations.
* These settings require that each of prioritized protein family should 1) significantly associated with the main phenotype, 2) be annotated to domain-domain interaction with the host, 3) predicted as signal peptides, and 4) have at least one of the following features: extracellular, cellWall, outerMembrane, transmembrane 
	
####3.3 Select interested subset based on specific functions
	
Setting `$PRIORITIZE_CONF` as following:
	
	```
	[filtering]
	# Filter for interested functional vignettes type [Choices: pilin | secreted_system | other user defined | none]
	vignettes = pilin

	# Filter for significant associations: [required] required item, [optional] optional item, [none] ignoring [ Default: required ]
	MaAsLin2_DA-sig = none

	# biochemical annotation for filtering: [required] required item, [optional] optional item, [none] ignoring
	ExpAtlas_interaction = optional
	DOMINE_interaction = optional
	SIFTS_interaction = optional
	Denovo_signaling = optional
	Denovo_transmembrane = optional
	PSORTb_extracellular = optional
	PSORTb_cellWall = optional
	PSORTb_outerMembrane = optional
	UniRef90_extracellular = optional
	UniRef90_signaling = optional
	UniRef90_transmembrane = optional
	UniRef90_cellWall = optional
	UniRef90_outerMembrane = optional
	UniRef90_PfamDomain = optional
	InterProScan_PfamDomain = optional
	InterProScan_SUPERFAMILY = optional
	InterProScan_ProSiteProfiles = optional 
	InterProScan_ProSitePatterns = optional
	InterProScan_Gene3D = optional
	InterProScan_PANTHER = optional
	InterProScan_TIGRFAM = optional
	InterProScan_SFLD = optional
	InterProScan_ProDom = optional
	InterProScan_Hamap = optional
	InterProScan_SMART = optional
	InterProScan_CDD = optional
	InterProScan_PRINTS = optional
	InterProScan_PIRSF = optional
	InterProScan_MobiDBLite = optional
	```
	
* Re-run prioritization workflow for filtering:
* `$ metawibele prioritize --prioritization-config $PRIORITIZE_CONF --bypass-mandatory --vignette-config my_vignette_function_file  --selected-output demo_prioritized_pilin.tsv --output $OUTPUT_DIR/`
* Provide your own vignette function file for filtering specific functions.
* Output file name: $OUTPUT_DIR/prioritization/demo_prioritized_pilin.tsv
* This file is the result of supervised filtering of protein families based on pilin related functions.

---
- **Question?**
---


### 5.2 Building dependent databases

#### 5.2.1: create local uniref databases

You can also create these databases locally by using MetaWIBELE utility scripts based on the latest release version of UniProt/UniRef, and provide `$DATABASE_LOCATION` as the location to install the database.

* Download and obtain UniProt annotations:

	`$ metawibele_prepare_uniprot_annotation --output $DATABASE_LOCATION`

* Download UniRef sequences and obtain annotations:
	
	`$ metawibele_prepare_uniref_annotation -t uniref90 --output $DATABASE_LOCATION`

* Use `diamond` to index sequences
	
	`diamond makedb --in uniref90.fasta -d uniref90.fasta`


#### 5.2.1: create local domain databases
Protein domain databases are required if you will use MetaWIBELE to do domain-based annotations. De default, these databases have already been installed when you install MetaWIBELE package. Alternatively, you can also create these domain databases locally and proved `$DATABASE_LOCATION` as the location to install the database.

* Download and obtain dependent protein domains information:
	
	`$ metawibele_prepare_domain_databases -t Pfam33.0 --output $DATABASE_LOCATION`
	
	* Pfam domains from the specified version of [Pfam](https://pfam.xfam.org/) database will be downloaded.
	* PDB information from the latest version of [SIFT](https://www.ebi.ac.uk/pdbe/docs/sifts/) database will be downloaded.
	* Domain-domain interactions from version 2.0 of [DOMINE](https://manticore.niehs.nih.gov/cgi-bin/Domine?page=start) database will be downloaded.


---
- **Question?**
---