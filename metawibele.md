<h1>Welcome to the MetaWIBELE tutorial</h1>

**MetaWIBELE** (**W**orkflow to **I**dentify novel **B**ioactive **Ele**ments in the microbiome) is a workflow to efficiently and systematically identify and prioritize potentially bioactive (and often uncharacterized) gene products in microbial communities. It prioritizes candidate gene products from assembled metagenomes using a combination of sequence homology, secondary-structure-based functional annotations, phylogenetic binning, ecological distribution, and association with environmental parameters or phenotypes to target candidate bioactives.


**For more information about the method and its associated publication, visit [our summary page](https://huttenhower.sph.harvard.edu/metawibele/) and read the [MetaWIBELE User Manual](https://github.com/biobakery/metawibele/).** 

Support for MetaWIBELE is available via [the MetaWIBELE channel](https://forum.biobakery.org/c/Microbial-community-profiling/metawibele) of the bioBakery Support Forum.

---

<h2>Contents</h2>

<!-- TOC -->

- [1. Setup](#1-setup)
    - [1.1 Requirements](#11-requirements)
    - [1.2 Installation](#12-installation)
        - [1.2.1 Download MetaWIBELE](#121-download-metawibele)
        - [1.2.2 Install MetaWIBELE](#122-install-metawibele)
        - [1.2.3 Install dependent databases](#123-install-dependent-databases)
        - [1.2.4 Prepare configuration files](#124-prepare-configuration-files)
- [2. MetaWIBELE utility: preprocessing metagenomic sequencing reads](#2-metawibele-utility-preprocessing-metagenomic-sequencing-reads)
    - [2.1 MetaWIBELE-preprocess input files](#21-metawibele-preprocess-input-files)
    - [2.2 Running MetaWIBELE utility: preprocessing module](#22-running-metawibele-utility-preprocessing-module)
    - [2.3 Preprocessing outputs](#23-preprocessing-outputs)
- [3. Characterizing assembled metagenomic genes](#3-characterizing-assembled-metagenomic-genes)
    - [3.1 MetaWIBELE-characterize input files](#31-metawibele-characterize-input-files)
    - [3.2 Running MetaWIBELE: characterization module](#32-running-metawibele-characterization-module)
    - [3.3 MetaWIBELE characterization outputs](#33-metawibele-characterization-outputs)
    	- [3.3.1 finalized annotations](#331-finalized-annotations)
    	- [3.3.2 protein families](#332-protein-families)
    	- [3.3.3 global-homology based annotations](#333-global-homology-based-annotations)
    	- [3.3.4 domain-motif annotations](#334-domain-motif-annotations)
    	- [3.3.5 abundance annotations](#335-abundance-annotations)
- [4. Prioritizing metagenomic protein families](#4-prioritizing-metagenomic-protein-families)
    - [4.1 MetaWIBELE-prioritize input files](#41-metawibele-prioritize-input-files)
    - [4.2 Running MetaWIBELE: prioritization module](#42-running-metawibele-prioritization-module)
    - [4.3 MetaWIBELE prioritization outputs](#43-metawibele-prioritization-outputs)
    - [4.4 Visualization of highly prioritized protein families](#44-visualization-of-highly-prioritized-protein-families) 
- [5. Advanced MetaWIBELE topics](#5-advanced-metawibele-topics)
    - [5.1 MetaWIBELE supervised prioritization with binary filtering](#51-metawibele-supervised-prioritization-with-binary-filtering)
    - [5.2 Building dependent databases](#52-building-dependent-databases)
		- [5.2.1 create local uniref databases](#521-create-local-uniref-databases)
		- [5.2.2 create local domain databases](#522-create-local-domain-databases)
<!-- /TOC -->

-----

<h2>Overview</h2>

![workflow.png](https://github.com/biobakery/biobakery/blob/master/images/MetaWIBELE_overview.png)

-----

## 1. Setup

### 1.1 Requirements

1. [Python](https://www.python.org/) (version >= 3.7, required numpy, pandas,scipy packages)
2. [AnADAMA2](https://huttenhower.sph.harvard.edu/anadama2) (version >= 0.7.4-devel)
3. [CD-hit](http://weizhongli-lab.org/cd-hit/) (version >= 4.7)
4. [Diamond](http://www.diamondsearch.org/index.php) (version >= 0.9.24)
5. [MSPminer](https://www.enterome.com/downloads/) (version >= 2; licensed software)
6. [MaAsLin2](https://huttenhower.sph.harvard.edu/maaslin2) (version >= 1.1.2) (only required if using MaAsLin2 to associate with environmental parameters or phenotypes)
7. [Interproscan](https://github.com/ebi-pf-team/interproscan/wiki) (version >= 5.31-70) (only required if using Interproscan to annotate domains and motifs; installing with activating Phobius/SignalP/TMHMM analyses)
8. [Signalp](http://www.cbs.dtu.dk/services/SignalP-4.1/) (version >= 4.1) (only required if using Signalp to annotate signal peptides integrated in interproscan; licensed software)
9. [TMHMM](http://www.cbs.dtu.dk/services/TMHMM/) (version >= 2.0) (only required if using TMHMM to annotate transmembrane proteins integrated by interproscan; licensed software)
10. [Phobius](http://phobius.sbc.su.se/) (version >= 1.01) (only required if using Phobius to annotate both signal peptides and transmembrane proteins integrated by interproscan; licensed software)
11. [PSORTb](https://psort.org/documentation/index.html) (version >= 3.0) (only required if using PSORTb to predict subcellular localization; licensed software)
12. **Optional**: only required if using MetaWIBELE utility to preprocess metagenomic sequencing reads
	* [MEGAHIT](https://github.com/voutcn/megahit) (version >= 1.1.3) 
	* [Prokka](https://github.com/tseemann/prokka) (version >= 1.14-dev; recommend to not set '-c' parameter when running prodigal with metagenome mode)
	* [Prodigal](https://github.com/hyattpd/Prodigal) (version >= 2.6)
	* [USEARCH](http://www.drive5.com/usearch/) (version >= 9.0.2132; licensed software)
	* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (version >= 2.3.2)
	* [SAMtools](https://github.com/samtools/) (version >= 1.9)
	* [featureCounts](http://bioinf.wehi.edu.au/featureCounts/) (version >= 1.6.2)

**Note:** Please install the required software in a location in your `$PATH`. If you always run with gene families (non-redundant gene catalogs), the optional software is not required. Also if you always run with one or more bypass options (for information on bypass options, see optional arguments to the section [Workflow by bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode)), the software required for the steps you bypass does not need to be installed.

				
### 1.2 Installation

**Note:** If you are using a bioBakery machine image (e.g. in Google Cloud) you do not need to install MetaWIBELE because the tool and its dependencies are already installed.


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
You can choose one of the following options to install the MetaWIBELE package.


Option 1: Installing with pip

* `$ pip install metawibele`
* If you do not have write permissions to `/usr/lib/`, then add the option --user to the install command. This will install the python package into subdirectories of `~/.local/`. Please note when using the --user install option on some platforms, you might need to add `~/.local/bin/` to your $PATH as it might not be included by default. You will know if it needs to be added if you see the following message `metawibele: command not found` when trying to run MetaWIBELE after installing with the --user option.

Option 2: Installing with docker

* `$ docker pull biobakery/metawibele`
* This docker image includes most of the dependent software packages.
* Large software packages and those with licenses are not included in this image:
	* Software with large size: interproscan
	* Software with the licenses : mspimer, signalp, TMHMM, phobius, psortb
	* Users should review the license terms and install these packages manually. 
	
Option 3: Installing with conda

* `$ conda install -c biobakery metawibele`


Option 4: Installing from source

* Move to the MetaWIBELE directory
	* `$ cd $MetaWIBELE_PATH`

* Install MetaWIBELE package
	* `$ python setup.py install`
	* If you do not have write permissions to `/usr/lib/`, then add the option --user to the install command. This will install the python package into subdirectories of `~/.local/`. Please note when using the --user install option on some platforms, you might need to add `~/.local/bin/` to your $PATH as it might not be included by default. You will know if it needs to be added if you see the following message `metawibele: command not found` when trying to run MetaWIBELE after installing with the --user option. 
	* Similarly, you can also specify the installation directory using the --prefix option which will install the python package into the directory `$YOUR_INSTALL_DIR` that is a directory on PYTHONPATH and which Python reads ".pth" files from. You might need to add `$YOUR_INSTALL_DIR/bin` to your `$PATH` as it might not be included by default.

		
		
#### 1.2.3 Install dependent databases
To run metawibele, you need to install the dependent UniRef databases (**for both sequences and annotations**). We have built these databases based on UniProt/UniRef90 2019\_01 sequences and annotations. 

**Note: For the purposes of this tutorial alone, you will download demo databases to reduce run time: [demo\_uniref_database.tar.gz](http://huttenhower.sph.harvard.edu/MetaWIBELE_data/demo_uniref_database.tar.gz)**


Otherwise, you can use **any one** of the following options to install these databases:

Option 1: Download and uncompress them and provide `$UNIREF_LOCATION` as the location to install the databases.

* UniRef90 sequences indexed by Diamond v0.9.24 (20.0GB): [uniref90.fasta.dmnd.tar.gz](http://huttenhower.sph.harvard.edu/MetaWIBELE_data/uniref90.fasta.dmnd.tar.gz)
* UniRef90 annotation files (5.3 GB): [uniref90_annotations.tar.gz](http://huttenhower.sph.harvard.edu/MetaWIBELE_data/uniref90_annotations.tar.gz)

Option 2: Run the following commands to install the databases into the location `$UNIREF_LOCATION`.

* download the UniRef90 sequences indexed by Diamond v0.9.24 into `$UNIREF_LOCATION`:
`$ metawibele_download_database --database uniref --build uniref90_diamond --install-location $UNIREF_LOCATION`
* download the UniRef90 annotation files into `$UNIREF_LOCATION`:
`$ metawibele_download_database --database uniref --build uniref90_annotation --install-location $UNIREF_LOCATION`


#### 1.2.4 Prepare configuration files
To run MetaWIBELE, you are **required** to customize the global configuration file `metawibele.cfg` and make sure that it's in your working directory. 

1. **Download global configuration template**

	You can use one of the following options to get the configuration template.

	* Option 1: obtain copies by right-clicking the link and selecting "save link as": [metawibele.cfg](http://huttenhower.sph.harvard.edu/MetaWIBELE_data/configs/metawibele.cfg)		
	* Option 2: run this command to download global configuration file:
`$ metawibele_download_config --config-type global`


2. **Customize the global configuration**
	
	The path of the dependent databases is **the most important** setting to configure and is required for customization. Most of other sections can be left as defaults.
	
	* Customize the path of dependent databases (**required**):
	
		```
		[database]
		# The absolute path of UniRef databases folder.
		uniref_db = 
		# The domain databases used by MetaWIBELE. [data_path] provide the absolute path of the domain databases folder; [none] use the dedault domain databases installed in the metawibele package [ Default: none ]
		domain_db = none 
		```
		
	* Customize basic information for outputs (e.g. prefix name of output files, etc.) (**optional**):

		```
		[basic]
		# Study name [ Default: MGX ]
		study = MGX
		# The prefix name for output results [ Default: metawibele ]
		basename = metawibele
		```
		
	* Customize applied computational resources (e.g. CPU cores, memory, etc.) (**optional**):

		```
		[computation]
		# The number of cores that you’re requesting [ Default: 1 ]
		threads = 1
		# The amount of memory (in MB) that you will be using for your job [ Default: 20000 ] 
		memory = 20000
		# The amount of time (in minute) that you will be using for your job [ Default: 60 ]
		time = 60
		```

	* Customize parameter settings for abundance-based and domain/motif-based annotations (**optional**):

		```
		[abundance]
		# The absolute path of the config file used by MSPminer. [config_file] provide the mspminer config file; [none] use the dedault config files installed in the metawibele package [ Default: none ]
		mspminer = none
		# The method for normalization [Choices: cpm, relab]. [cpm] copies per million units (sum to 1 million); [relab] relative abundance (sum to 1) [ Default: cpm ]  
		normalize = cpm
		# The minimum abundance for each feature [ Default: 0 ]   
		abundance_detection_level = 0

		[interproscan]
		# Interproscan executable file, e.g. /my/path/interproscan/interproscan.sh [ Default: interproscan.sh ]
		interproscan_cmmd = interproscan.sh
		# The appls used by interroiscan: [appls] comma separated list of analyses, [ Choices: CDD,COILS,Gene3D,HAMAP,MobiDBLite,PANTHER,Pfam,PIRSF,PRINTS,ProDom,PROSITEPATTERNS,PROSITEPROFILES,SFLD,SMART,SUPERFAMILY,TIGRFAM,Phobius,SignalP,TMHMM ]; [none] use all all analyses for running [ Default: Pfam,Phobius,SignalP,TMHMM ]
		interproscan_appl = "Pfam,SignalP,TMHMM"
		# The number of spliting files which can be annotated in parallel 	[ Default: 1 ]
		split_number = 1
		```
		
	* Customize parameter settings for association with environmental/host phenotypes (**optional**; but if you plan to run MetaWIBELE for supervised prioritization you **need** to specify your settings for MaAsLin2 and specify the main phenotype metadata used for prioritization):
		
		```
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
MetaWIBELE provides utilities to build gene families starting from quality-controlled shotgun sequencing reads.

This tutorial will use demo input files distributed with the MetaWIBELE installation under the `examples/raw_reads/` directory. If you installed with `pip` or `conda` and don't have these handy, you can obtain copies by right-clicking these links and selecting "save link as":


- [sample1_R1.fastq.gz](https://github.com/biobakery/metawibele/tree/master/examples/raw_reads/sample1_R1.fastq.gz)
- [sample1_R2.fastq.gz](https://github.com/biobakery/metawibele/tree/master/examples/raw_reads/sample1_R2.fastq.gz)
- [sample2_R1.fastq.gz](https://github.com/biobakery/metawibele/tree/master/examples/raw_reads/sample2_R1.fastq.gz)
- [sample2_R2.fastq.gz](https://github.com/biobakery/metawibele/tree/master/examples/raw_reads/sample2_R2.fastq.gz)

These two demo samples were taken from the PRISM (Prospective Registry in IBD Study at MGH) cohort. One sample is from a subject with Crohn’s disease (CD) and the other is from a non-IBD control. 


### 2.2 Running MetaWIBELE utility: preprocessing module
The preprocessing module is a utility in the MetaWIBELE package for preprocessing metagenomic reads. It performs the following steps: (i) metagenomic assembly, (ii) open reading frame prediction, (iii) gene family (i.e. non-redundant gene catalogs) construction, and (iv) gene abundance estimation.

If you're on the VM, use these files from `metawibele/raw_reads`. If you installed from conda / pip, download them here and save them to `metawibele/raw_reads` directory. If you installed from source, copy them from the metawibele source package to `metawibele/raw_reads`. To run the following command, change to the `metawibele/` directory and run:

`$ metawibele preprocess --input raw_reads/ --output output/preprocess/ --output-basename demo --extension-paired "_R1.fastq.gz,_R2.fastq.gz" --extension ".fastq.gz" --local-jobs 4`

**Note:**

* The input directory should contain quality-controlled shotgun sequencing metagenome files (fastq, fastq.gz, fasta, or fasta.gz format)
* See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The preprocessing workflow will run with the default settings for all subtasks. You can change the command line parameters to customize your settings for the preprocessing workflow. 
	* For example, if your samples have a different file type extension or different paired-end labels you can modify the default settings when running the assembly task using the command line parameters `--extension` and `--extension-paired`. Using the text that follows after `$SAMPLE` in the input file name specify: `--extension-paired "$R1_suffix,$R2_suffix"`, `--extension "$fastq_suffix"`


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

The following are the two main output files of the preprocessing utility that are used for MetaWIBELE:

```
output/preprocess/demo_genecatalogs.centroid.faa
output/preprocess/demo_genecatalogs_counts.all.tsv

```

The pre-generated demo files can be directly downloaded here:

- [demo\_genecatalogs.centroid.faa] (https://github.com/biobakery/metawibele/tree/master/examples/output/preprocess/demo_genecatalogs.centroid.faa) 
- [demo\_genecatalogs\_counts.all.tsv] (https://github.com/biobakery/metawibele/tree/master/examples/output/preprocess/demo_genecatalogs_counts.all.tsv)



##### demo\_genecatalogs.centroid.faa
		
```
>PRISM_7938_21108
MKTRRKKQTKRVLAGTLAALMTVSAVPVSNSVVHAEESQDRSELKLRYSSAAPDSYAGWEKWSLPIGNSGIGASVFGGVQ
TERIQLNEKSLWSGGPSDSRPNYNGGNLEEKGKNGQTVKEIQQLFANGDNDAASSKCGELVGLSDDAGVNGYGYYLSYGN
MYLDFKDISDKDVENYERTLDLNTAIAGVEYDNGDTHYTRENFVSYPDNVLVTRLTAEGGDKLNLDVRVEPDNKKGNGSN
NPQPQSYEREWTTNVEDALISIDGQLKDNQMKFSSQTKVLTEGGTTEDGDEKVTVKDAKAVTIITSIGTDYKNDYPVYRT
GESQEQVASRVRAYVDKAADTVEKDSYDTLRQTHVDDYSSIFGRVNLDLGQVPSEKTTDKLLKAYNDGSASDQERRYLEV
...
>PRISM_8496_61239
MKKGKKGLALAMTLAVTMTSVPTAFALDGNAQPTKQPDNQLGQRDTKAISYKYTKLDQAPMKESVQASSENTPMQWSEGP
ANLAFDGDVNTGWHTDYNTHQGPYTIEWNLGGTYKIGKVEYTRKKTGAAGIWKEIKIEVKNGETGSWQTAYNGTIAETAD
GASTDITFEPVDASDVKVTVVKSYDNPEGKYASAGEINVYSATKEVTLVNPIKILPEEGKTTTMKEGETQQFRYELTQEA
EEAGGTVKWRVQDSSILKVDENGFVTAVSAGKGKVSANYKLGNTTYNTYIDVTVEKVETECTISLNGTQYKGMSLQEVVE
QSKLTELTSVKFESGVIRDADFDYLKKFNRLQWTLKEFSIGDDVKLRGLSGDAIPLNAFYASYPGYNIEKVYLGKNVKGM
...
```
	
* This file provides the amino acid sequences for each gene identified as the representative of its gene family (Fasta format file).
* Each gene is given a MetaWIBELE-specific ID (i.e. PRISM\_7938\_21108 and PRISM\_8496\_61239) based on the sample and order in which it was identified.

##### demo\_genecatalogs\_counts.all.tsv

```
ID	PRISM_7122	PRISM_7147	PRISM_7150	PRISM_7153	PRISM_7184	PRISM_7238	PRISM_7406	PRISM_7408	PRISM_7421
PRISM_7122_03545	42	2	0	4	2	22	1098	117	16
PRISM_7122_03875	197	16	2	15	87	0	0	80	92
PRISM_7122_12067	216	20	6	28	2	12	2006	258	17
PRISM_7122_131770	36	6	6	2	0	70	2274	24	22
PRISM_7122_19039	6	0	0	0	0	14	750	57	5
PRISM_7122_26201	17	6	3	8	2	59	2584	199	20
PRISM_7122_32823	10	0	1	2	0	0	136	19	2
PRISM_7122_38863	16	3	2	8	2	34	905	62	12
PRISM_7122_50124	26	3	3	16	6	35	2139	191	22
...
```

* This file provides the counts of the number of reads mapped to each gene family (rows) in each sample (columns) (TSV format file).


**Intermediate files** 

1. Assembly results:
	
	* `output/preprocess/demo_contig_sequence.fasta`: contig sequences (Fasta format file).
	* The assembly outputs for each sample are in the `output/preprocess/assembly/` folder.

2. Gene-calling results:
	
	* `output/preprocess/demo_gene_info.tsv`: all gene calling information (TSV format file).
	* `output/preprocess/demo_combined_gene_protein_coding.sorted.fna`: nucleotide sequences for all ORFs sorted by gene length (Fasta format file).
	* `output/preprocess/demo_combined_protein.sorted.faa`: protein sequences for all ORFs sorted by gene length (Fasta format file).
	* `output/preprocess/demo_combined_gene_protein_coding.complete.sorted.fna`: nucleotide sequences for all complete ORFs sorted by gene length (Fasta format file).
	* `output/preprocess/demo_combined_protein.complete.sorted.faa`: protein sequences for all complete ORFs sorted by gene length (Fasta format file).
	* The gene-calling outputs from prodigal are in the `output/preprocess/gene_calls` folder. 
	* The gene-annotation outputs from prokka are in the `output/preprocess/gene_annotation` folder.
	
3. Gene families:
	
	* `output/preprocess/demo_genecatalogs.clstr`: clustering information for non-redudant gene families (Fasta format file).
	* `output/preprocess/demo_genecatalogs_counts.all.tsv`: read counts of gene families across samples (TSV format file).
	* `output/preprocess/demo_genecatalogs.centroid.fna`: nucleotide sequences of gene family representatives (Fasta format file).
	* `output/preprocess/demo_genecatalogs.centroid.faa`: protein sequences of gene family representatives (Fasta format file).
	* All mapping outputs for each sample are in the `output/preprocess/mapping` folder. 


---

* **Single-sample assembly allows us to estimate the genomes per metagenomic sample using countable computational resources. What might be some pros/cons of this approach in real data? How about co-assembly by assembling metagenomes across samples?**

---



## 3. Characterizing assembled metagenomic genes


### 3.1 MetaWIBELE-characterize input files
The MetaWIBELE-characterize module is run using gene families with protein sequence and read count information:

	
* protein sequences for gene families (non-redudant gene catalogs) (Fasta format file), e.g. [demo\_genecatalogs.centroid.faa](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_genecatalogs.centroid.faa)
* read count table for gene families (TSV format file), e.g. [demo\_genecatalogs_counts.all.tsv](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_genecatalogs_counts.all.tsv)
* metadata file (TSV format file), e.g. [demo\_mgx_metadata.tsv](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_mgx_metadata.tsv)
* the global configuration file in your working directory, e.g. [metawibele.cfg](https://github.com/biobakery/metawibele/tree/master/examples/metawibele.cfg)


This tutorial will use the demo input files distributed with the MetaWIBELE installation under the `examples/input/` directory. If you installed with `pip` or `conda` and don't have these handy, you can obtain copies by right-clicking these links and selecting "save link as":


- [demo\_genecatalogs.centroid.faa](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_genecatalogs.centroid.faa)
- [demo\_genecatalogs_counts.all.tsv](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_genecatalogs_counts.all.tsv)
- [demo\_mgx_metadata.tsv](https://github.com/biobakery/metawibele/tree/master/examples/input/demo_mgx_metadata.tsv)


### 3.2 Running MetaWIBELE: characterization module

A canonical MetaWIBELE run uses gene families (non-redundant gene catalogs) to build protein families and annotate them functionally and taxonomically. By default, protein families are annotated using global-homology-based, domain/motif-based, and abundance-based approaches. From the `examples` folder (or the location where you saved the gene families and sample metadata files above) execute the following:


If you're on the VM, use the files from `metawibele/input/`. If you installed with `pip` or `conda`, download them here and save them to the `metawibele/raw_reads` directory. If you installed from source, copy them from the metawibele source package to the `metawibele/input/` directory. To run the following command, change to the `metawibele/` directory and run:

`$ metawibele characterize --input-sequence input/demo_genefamilies.centroid.faa --input-count input/demo_genefamilies_counts.all.tsv --input-metadata input/demo_mgx_metadata.tsv --output output/characterization/ --local-jobs 4 --bypass-psortb`


**Note:**

* Make sure the global configuration file `metawibele.cfg` is in your working directory (i.e. `metawibele/` directory).
* In the command replaces `output/characterization/` with the path to the folder where you want to write the output files. 
* See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The workflow runs with the default settings used to run all modules. These settings will work for most data sets. If you need to modify the default settings, you can use command line parameters to customize the characterization workflow settings. For example, you can run with one or more bypass options (for information on bypass options, see the section [Workflow bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode)).
	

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

Note the characterization phases of MetaWIBELE-characterize in the above log: 1) building protein families, 2) mapping proteins to UniRef (global-homology based annotation), 3) characterizing protein domains and motifs for protein families (domain-motif based annotation), 4) profiling taxonomy by binning co-abundant gene families and propagating the taxa to unclassified genes, 5) building an abundance table for protein families and associating it with environmental parameters or phenotypes.

---

* **How would you customize the workflow settings to skip the domain-motif based annotation step in order to reduce computational consumption?**

---


### 3.3 MetaWIBELE characterization outputs

These are the main finalized characterization output files:

```
output/characterization/demo_proteinfamilies_annotation.tsv
output/characterization/demo_proteinfamilies_annotation.attribute.tsv
output/characterization/demo_proteinfamilies_annotation.taxonomy.tsv
output/characterization/demo_proteinfamilies_nrm.tsv
```

The pre-generated demo files can be directly downloaded here:

- [demo\_proteinfamilies_annotation.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_annotation.tsv)
- [demo\_proteinfamilies_annotation.attribute.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_annotation.attribute.tsv)
- [demo\_proteinfamilies_annotation.taxonomy.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_annotation.taxonomy.tsv)
- [demo\_proteinfamilies_nrm.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_nrm.tsv)


MetaWIBELE-characterize creates four main output subfolders that contain the main outputs of each step:

```
output/characterization/clustering/
output/characterization/global_homology_annotation/
output/characterization/domain_motif_annotation/
output/characterization/abundance_annotation/
```


Let's inspect the contents of the finalized annotation files (not in a subfolder) and the intermediate subfolders for each annotation step:



#### 3.3.1 finalized annotations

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
	
* This file details the annotation of each protein family in the community (TSV format file). 
* Protein families are groups of evolutionarily-related protein-coding sequences that often perform similar functions.
* MetaWIBELE annotates protein families by combining global-homology similarity, local-homology similarity, and non-homology based methods.
* The annotations for each protein family come from multiple information sources, e.g. biochemical annotation, taxonomic annotation, ecological properties and association with environmental parameters or phenotypes, etc.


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
	
* This is the supplementary results for characterization (TSV format file).
* Each line in the file provides supplemental information about the corresponding annotation results. `AID` is the key to connect `demo_proteinfamilies_annotation.tsv` with `demo_proteinfamilies_annotation.attribute.tsv`.
	
	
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
	
* This file provides detailed information about taxonomic annotation (TSV format file).
* `demo_proteinfamilies_annotation.taxonomy.all.tsv` shows the taxonomic information at each taxonomic level.
	
	
##### demo\_proteinfamilies\_nrm.tsv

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
		
* This file contains the relative abundance per protein family across samples (TSV format file).
* Protein family abundance is reported in copies per million (CPM) units by default, which is "total sum scaling (TSS)"-style normalization (i.e. each sample is constrained to sum to 1 million). First, each protein family is normalized to RPK (reads per kilobase) units for gene length normalization; RPK units reflect relative gene (or transcript) copy numbers in the community. Then, RPK values are further sum-normalized (CPM) to adjust for differences in sequencing depth across samples. For further information, refer to the normalization approach in [HUMAnN](https://github.com/biobakery/humann).


#### 3.3.2 protein families

The `clustering` folder contains the outputs of clustering proteins into **protein families** using the same criteria for building UniRef90 clusters.

The pre-generated demo files can be directly downloaded here:

- [demo\_proteinfamilies.clstr](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/clustering/demo_proteinfamilies.clstr)
- [demo\_proteinfamilies.centroid.faa](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/clustering/demo_proteinfamilies.centroid.faa)

##### demo\_proteinfamilies.clstr

```
>PRISM_7861_211956;Cluster_1;length=85;size=24;cluster=1
PRISM_7861_211956
PRISM_7791_142577
PRISM_8794_132719
PRISM_7910_97769
PRISM_8774_132255
PRISM_8496_12696
PRISM_7847_96543
PRISM_9126_111168
...
>PRISM_7855_54982;Cluster_2;length=559;size=12;cluster=2
PRISM_7855_54982
PRISM_8776_12844
PRISM_8467_139927
PRISM_9148_54414
PRISM_8475_22744
PRISM_7122_03875
PRISM_8589_39036
PRISM_8776_341235
...
```

* This file shows the clustered proteins (Fasta format file). 
* The top ID (ex. PRISM\_7861\_211956) is the representative of the cluster and it is followed by a list of cluster members.
* Each protein is given a MetaWIBELE-specific ID (i.e. PRISM\_7861\_211956 and PRISM\_7861\_211956) based on the sample and order in which it was identified.

##### demo\_proteinfamilies.centroid.faa

```
>PRISM_7938_21108
MKTRRKKQTKRVLAGTLAALMTVSAVPVSNSVVHAEESQDRSELKLRYSSAAPDSYAGWEKWSLPIGNSGIGASVFGGVQ
TERIQLNEKSLWSGGPSDSRPNYNGGNLEEKGKNGQTVKEIQQLFANGDNDAASSKCGELVGLSDDAGVNGYGYYLSYGN
MYLDFKDISDKDVENYERTLDLNTAIAGVEYDNGDTHYTRENFVSYPDNVLVTRLTAEGGDKLNLDVRVEPDNKKGNGSN
NPQPQSYEREWTTNVEDALISIDGQLKDNQMKFSSQTKVLTEGGTTEDGDEKVTVKDAKAVTIITSIGTDYKNDYPVYRT
GESQEQVASRVRAYVDKAADTVEKDSYDTLRQTHVDDYSSIFGRVNLDLGQVPSEKTTDKLLKAYNDGSASDQERRYLEV
...
>PRISM_8496_61239
MKKGKKGLALAMTLAVTMTSVPTAFALDGNAQPTKQPDNQLGQRDTKAISYKYTKLDQAPMKESVQASSENTPMQWSEGP
ANLAFDGDVNTGWHTDYNTHQGPYTIEWNLGGTYKIGKVEYTRKKTGAAGIWKEIKIEVKNGETGSWQTAYNGTIAETAD
GASTDITFEPVDASDVKVTVVKSYDNPEGKYASAGEINVYSATKEVTLVNPIKILPEEGKTTTMKEGETQQFRYELTQEA
EEAGGTVKWRVQDSSILKVDENGFVTAVSAGKGKVSANYKLGNTTYNTYIDVTVEKVETECTISLNGTQYKGMSLQEVVE
QSKLTELTSVKFESGVIRDADFDYLKKFNRLQWTLKEFSIGDDVKLRGLSGDAIPLNAFYASYPGYNIEKVYLGKNVKGM
...
```

* This file provides the amino acid sequences for each protein identified as the representative of its protein family (Fasta format file).


#### 3.3.3 global-homology based annotations

The `global_homology_annotation` folder contains the outputs from querying each sequence in the protein families against the UniRef90 database via a protein-level search.

The pre-generated demo files can be directly downloaded here:

- [demo\_proteinfamilies\_annotation.uniref90\_annotation.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/global_homology_annotation/demo_proteinfamilies_annotation.uniref90_annotation.tsv)
- [demo\_UniRef90\_proteinfamilies.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/global_homology_annotation/demo_UniRef90_proteinfamilies.detail.tsv)

##### demo\_proteinfamilies\_annotation.uniref90\_annotation.tsv

```
familyID	study	map_type	query_type	mutual_type	identity	query_coverage	mutual_coverage	detail	Tax	TaxID	Rep_Tax	Rep_TaxID	UniProtKB	unirefID	taxa_id	taxa_name	taxa_rank	taxa_lineage	note
Cluster_1	demo	UniRef90_characterized	high_confidence	high_confidence	100.0	1.0	1.0	Translation initiation factor IF-1	root	1	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B522	UniRef90_A7B522	411470	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	Terminal	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus|t__Ruminococcus_gnavus_(strain_ATCC_29149_/_VPI_C7-9)	good
Cluster_10	demo	UniRef90_uncharacterized	high_confidence	high_confidence	97.2	0.8294573643410853	0.8294573643410853	Uncharacterized protein	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6W8Q5	UniRef90_A0A0M6W8Q5	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_100	demo	UniRef90_characterized	high_confidence	high_confidence	99.7	1.0	1.0	S-adenosylmethionine:tRNA ribosyltransferase-isomerase	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6WLI9	UniRef90_A0A0M6WLI9	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_1000	demo	UniRef90_uncharacterized	high_confidence	high_confidence	99.5	1.0	1.0	Domain of uncharacterized function (DUF1836)	Clostridiales	186802	[Eubacterium] rectale	39491	A0A174GTW6	UniRef90_A0A174GTW6	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_1001	demo	UniRef90_characterized	high_confidence	high_confidence	97.7	1.0	1.0	DUF624 domain-containing protein	Clostridiales	186802	[Eubacterium] rectale	39491	A0A173U990	UniRef90_A0A173U990	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
...
```

* This file shows the mapping results of protein families to UniRef90 (TSV format file). 
* Each row in this file corresponds to a protein family (i.e. Cluster\_1, Cluster\_10). Based on the sequence identity to and coverage of the UniRef90 sequence, each protein family is labeled as:
    * **UniRef90\_characterized**: proteins with strong homology to known characterized proteins
    * **UniRef90\_uncharacterized**: proteins with strong homology to proteins of uncharacterized function (i.e. lacking a GO term assignment)
    * **UniRef90\_weak\_homology**: potentially novel proteins that only had weak homology to any UniRef90 family
    * **UniRef90\_worse\_homology**: completely novel proteins without any significant homology 


##### demo\_UniRef90\_proteinfamilies.detail.tsv

```
familyID	type	detail	Protein_names	Gene_names	Tax	TaxID	Rep_Tax	Rep_TaxID	UniProtKB	unirefID
Cluster_1	UniRef90_GO	GO:0003743;GO:0005737;GO:0019843;GO:0043022	Translation initiation factor IF-1	RUMGNA_02659{ECO:0000313|EMBL:EDN77045.1}	root	1	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B522	UniRef90_A7B522
Cluster_1	UniRef90_PfamDomain	PF01176	Translation initiation factor IF-1	RUMGNA_02659{ECO:0000313|EMBL:EDN77045.1}	root	1	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B522	UniRef90_A7B522
Cluster_1	UniRef90_eggNOG	COG0361;ENOG4105K9U	Translation initiation factor IF-1	RUMGNA_02659{ECO:0000313|EMBL:EDN77045.1}	root	1	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B522	UniRef90_A7B522
Cluster_10	UniRef90_uncharacterized	UniRef90_uncharacterized	Uncharacterized protein	T1815_02191{ECO:0000313|EMBL:CRL31850.1}	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6W8Q5	UniRef90_A0A0M6W8Q5
Cluster_100	UniRef90_GO	GO:0005737;GO:0008616;GO:0016740;GO:0016853	S-adenosylmethionine:tRNA ribosyltransferase-isomerase	T1815_15831{ECO:0000313|EMBL:CRL37473.1}	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6WLI9	UniRef90_A0A0M6WLI9
Cluster_100	UniRef90_Level4EC	2.4.99.17	S-adenosylmethionine:tRNA ribosyltransferase-isomerase	T1815_15831{ECO:0000313|EMBL:CRL37473.1}	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6WLI9	UniRef90_A0A0M6WLI9
Cluster_100	UniRef90_PfamDomain	PF02547	S-adenosylmethionine:tRNA ribosyltransferase-isomerase	T1815_15831{ECO:0000313|EMBL:CRL37473.1}	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6WLI9	UniRef90_A0A0M6WLI9
...
```

* This file details the annotations of the UniRef90s to other groupings, including GO terms, KEGG Orthogroups, EggNOG (including COGs), and Pfams (TSV format file).
* Protein families may also be labeled as:
    * **UniRef90\_characterized**: proteins with strong homology to known characterized proteins
    * **UniRef90\_uncharacterized**: proteins with strong homology to proteins of uncharacterized function (i.e. lacking a GO term assignment)
    * **UniRef90\_weak\_homology**: potentially novel proteins that only had weak homology to any UniRef90 family
    * **UniRef90\_worse\_homology**: completely novel proteins without any significant homology 


#### 3.3.4 domain-motif annotations
The `domain_motif_annotation` folder contains the outputs created by using the local-homology approach (domain/motif search) to characterize the secondary structures of protein families.

The pre-generated demo files can be directly downloaded here:

- [demo\_Denovo\_proteinfamilies.signaling.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/domain_motif_annotation/demo_Denovo_proteinfamilies.signaling.detail.tsv)
- [demo\_Denovo\_proteinfamilies.transmembrane.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/domain_motif_annotation/demo_Denovo_proteinfamilies.transmembrane.detail.tsv)
- [demo\_InterProScan\_proteinfamilies.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/domain_motif_annotation/demo_InterProScan_proteinfamilies.detail.tsv)
- [demo\_DOMINE\_proteinfamilies.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/domain_motif_annotation/demo_DOMINE_proteinfamilies.detail.tsv)

##### demo\_Denovo\_proteinfamilies.signaling.detail.tsv

```
familyID	type	detail	consistency
Cluster_1012	Denovo_signaling	signaling	1.0;1.0
Cluster_1021	Denovo_signaling	signaling	1.0;1.0
Cluster_1051	Denovo_signaling	signaling	1.0;1.0
Cluster_1089	Denovo_signaling	signaling	1.0;1.0
Cluster_1153	Denovo_signaling	signaling	1.0;1.0
Cluster_1205	Denovo_signaling	signaling	1.0;1.0
Cluster_1259	Denovo_signaling	signaling	1.0;1.0
Cluster_1279	Denovo_signaling	signaling	1.0;1.0
...
```

* This file lists potential signaling proteins based on de novo prediction of function (TSV format file). 
* Proteins that are not predicted to be signaling proteins are excluded from the file.  
* The consistency score (column 4) contains the consistency scores from SignalP and Phobius predictions. When both of SignalP and Phobius predict the same type of signal and have high consistency scores the prediction is believed to be true and the protein family is included in this file. 


##### demo\_Denovo\_proteinfamilies.transmembrane.detail.tsv

```
familyID	type	detail	consistency
Cluster_1001	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1002	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1005	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1008	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1011	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1015	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1018	Denovo_transmembrane	transmembrane	1.0;1.0
Cluster_1020	Denovo_transmembrane	transmembrane	1.0;1.0
...
```

* Similar to the above, this file lists potential transmembrane proteins based on de novo prediction of function (TSV format file). 

##### demo\_InterProScan\_proteinfamilies.detail.tsv

```
familyID	type	detail	description	InterPro_accession	consistency
Cluster_860	InterProScan_PfamDomain	PF01226	Formate/nitrite transporter	IPR000292	1.0
Cluster_328	InterProScan_PfamDomain	PF01293	Phosphoenolpyruvate carboxykinase, ATP-utilising	IPR001272	1.0
Cluster_1523	InterProScan_PfamDomain	PF00301	Rubredoxin domain	IPR024935	1.0
Cluster_1201	InterProScan_PfamDomain	PF00583	GNAT domain	IPR000182	1.0
Cluster_1068	InterProScan_PfamDomain	PF00005;PF02518	ABC transporter-like;Histidine kinase/HSP90-like ATPase	IPR003439;IPR003594	1.0;1.0
Cluster_1249	InterProScan_PfamDomain	PF13782	Stage V sporulation protein AB	IPR020144	1.0
Cluster_784	InterProScan_PfamDomain	PF00005	ABC transporter-like	IPR003439	1.0
Cluster_200	InterProScan_PfamDomain	PF01797	Transposase IS200-like	IPR002686	1.0
...
```

* This file lists the results of using InterProScan to predict Pfam IDs or other domain signatures for each protein family (TSV format file). 
* The consistency score is calculated as the proportion of members within the cluster that receive the same predicted Pfam ID as the protein family representative.

##### demo\_DOMINE\_proteinfamilies.detail.tsv

```
familyID	type	detail	description	consistency
Cluster_328	DOMINE_interaction	PF01293:PF00342	Phosphoenolpyruvate carboxykinase:Phosphoglucose isomerase	1.0
Cluster_1523	DOMINE_interaction	PF00301:PF07992	Rubredoxin:Pyridine nucleotide-disulphide oxidoreductase	1.0
Cluster_1201	DOMINE_interaction	PF00583:PF00439;PF00583:PF00514;PF00583:PF00696;PF00583:PF02629;PF00583:PF04055;PF00583:PF04112;PF00583:PF07479;PF00583:PF00244	Acetyltransferase (GNAT) family:Bromodomain;Acetyltransferase (GNAT) family:Armadillo/beta-catenin-like repeat;Acetyltransferase (GNAT) family:Amino acid kinase family;Acetyltransferase (GNAT) family:CoA binding domain;Acetyltransferase (GNAT) family:Radical SAM superfamily;Acetyltransferase (GNAT) family:Mak10 subunit, NatC N(alpha)-terminal acetyltransferase;Acetyltransferase (GNAT) family:NAD-dependent glycerol-3-phosphate dehydrogenase C-terminus;Acetyltransferase (GNAT) family:14-3-3 protein	1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0
Cluster_1068	DOMINE_interaction	PF00005:PF00009;PF00005:PF00037;PF00005:PF00571;PF00005:PF00664;PF02518:PF00012;PF02518:PF00072;PF02518:PF00183;PF02518:PF00204;PF02518:PF00240;PF02518:PF00515;PF02518:PF00989;PF02518:PF01119;PF02518:PF01590;PF02518:PF01624;PF02518:PF01740;PF02518:PF01751;PF02518:PF00512;PF02518:PF04968;PF02518:PF04969;PF02518:PF08565;PF02518:PF10436	ABC transporter:Elongation factor Tu GTP binding domain;ABC transporter:4Fe-4S binding domain;ABC transporter:CBS domain;ABC transporter:ABC transporter transmembrane region;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Hsp70 protein;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Response regulator receiver domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Hsp90 protein;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:DNA gyrase B;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Ubiquitin family;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Tetratricopeptide repeat;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:PAS fold;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:DNA mismatch repair protein, C-terminal domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:GAF domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:MutS domain I;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:STAS domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Toprim domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:His Kinase A (phospho-acceptor) domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:CHORD;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:CS domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Cdc37 Hsp90 binding domain;Histidine kinase-, DNA gyrase B-, and HSP90-like ATPase:Mitochondrial branched-chain alpha-ketoacid dehydrogenase kinase	1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0;1.0
Cluster_784	DOMINE_interaction	PF00005:PF00009;PF00005:PF00037;PF00005:PF00571;PF00005:PF00664	ABC transporter:Elongation factor Tu GTP binding domain;ABC transporter:4Fe-4S binding domain;ABC transporter:CBS domain;ABC transporter:ABC transporter transmembrane region	1.0;1.0;1.0;1.0
Cluster_533	DOMINE_interaction	PF00589:PF02022	Phage integrase family:Integrase Zinc binding domain	1.0
Cluster_908	DOMINE_interaction	PF00528:PF00005	Binding-protein-dependent transport system inner membrane component:ABC transporter	1.0
Cluster_1067	DOMINE_interaction	PF00293:PF00300;PF00293:PF05026;PF00293:PF09296	NUDIX domain:Histidine phosphatase superfamily (branch 1);NUDIX domain:Dcp2, box A domain;NUDIX domain:NADH pyrophosphatase-like rudimentary NUDIX domain	1.0;1.0;1.0
...
```

* This file lists the results of using DOMINE to predict domain-domain interactions for each protein (TSV format file). 
* In this step, MetaWIBELE searches the DOMINE database of known and predicted protein domain (domain-domain) interactions in order to identify microbial proteins that interact with other microbial proteins or host proteins.
* Looking at the first row for protein family Cluster\_328, the details column contains "PF01293:PF00342". The first value is the Pfam ID for this protein family, and the second value is the Pfam ID of the protein it is known or predicted to interact with.
* Protein families can interact with multiple other proteins and multiple interactions are separated by ";" in the details column. For example, the third row for protein family Cluster\_1201 has Pfam ID PF00583 and interacts with multiple other proteins including PF00439, PF00514, PF00696, and many others. 


#### 3.3.5 abundance annotations
The `abundance_annotation` folder contains the outputs created from utilizing a non-homology based strategy compromising (i) taxonomic annotation with phylogenetic binning, (ii) abundance profiling for protein families, and (iii) association with environmental parameters or phenotypes based on differential abundance. 

The pre-generated demo files can be directly downloaded here:

- [demo\_DNA\_proteinfamilies.abundance.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/abundance_annotation/demo_DNA_proteinfamilies.abundance.detail.tsv)
- [demo\_MaAsLin2\_proteinfamilies.DA.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/abundance_annotation/demo_MaAsLin2_proteinfamilies.DA.detail.tsv)
- [demo\_MaAsLin2\_proteinfamilies.DA-sig.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/abundance_annotation/demo_MaAsLin2_proteinfamilies.DA-sig.detail.tsv)
- [demo\_MSPminer\_proteinfamilies.detail.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/abundance_annotation/demo_MSPminer_proteinfamilies.detail.tsv)
- [demo\_proteinfamilies\_annotation.taxonomy.tsv](https://github.com/biobakery/metawibele/blob/master/examples/output/characterization/abundance_annotation/demo_proteinfamilies_annotation.taxonomy.tsv)

##### demo\_DNA\_proteinfamilies.abundance.detail.tsv

```
familyID	type	detail	mean_abundance	mean_prevalent_abundance	prevalence	total_abundance	total_samples
Cluster_1	DNA-CD_abundance	5139.606527941177	5139.606527941177	5547.511807936508	0.9264705882352942	349493.2439	68
Cluster_1	DNA-CD_prevalence	0.9264705882352942	5139.606527941177	5547.511807936508	0.9264705882352942	349493.2439	68
Cluster_1	DNA_abundance	3804.56850882353	3804.56850882353	4000.6802876288666	0.9509803921568627	388065.98790000007	102
Cluster_1	DNA_prevalence	0.9509803921568627	3804.56850882353	4000.6802876288666	0.9509803921568627	388065.98790000007	102
Cluster_1	DNA-nonIBD_abundance	1134.4924705882354	1134.4924705882354	1134.4924705882354	1.0	38572.744000000006	34
Cluster_1	DNA-nonIBD_prevalence	1.0	1134.4924705882354	1134.4924705882354	1.0	38572.744000000006	34
Cluster_1	DNA-within-phenotype_abundance	5139.606527941177	5139.606527941177	5547.511807936508	0.9264705882352942	349493.2439	68
Cluster_1	DNA-within-phenotype_prevalence	1.0	1134.4924705882354	1134.4924705882354	1.0	38572.744000000006	34
...

```

* This file lists the results of abundance annotations for each protein (TSV format file).
* In this file, the number of rows per protein family is equal to 4+(2*the number of levels of the phenotype variable of interest). In this case, our phenotype variable of interest contains two levels (CD and non-IBD) and so there are 8 rows per protein family. 
* We calculate the mean abundance and mean prevalence of the protein family within levels of the phenotype variable. The "within phenotype" abundance and prevalence are used later by MetaWIBELE and are equal to the largest of these values, respectively. For example, for Cluster\_1 the "within phenotype" abundance is equal to the CD abundance, as this is larger than the non-IBD abundance. 
* Additionally, we calculate the mean abundance and prevalence of the protein family across all the samples ("DNA\_abundance", "DNA\_prevalence").
 

##### demo\_MaAsLin2\_proteinfamilies.DA.detail.tsv

```
familyID	type	detail	cmp_type	prevalence	prevalence_case	prevalence_control	coef	stderr	pvalue	qvalue	log(FC)	Cohen's_d	mean(log)	mean_abundance	mean_abundance_case	mean_abundance_control	mean_prevalent_abundance	mean_prevalent_abundance_case	mean_prevalent_abundance_control
Cluster_501	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.7745098039215687	0.6764705882352942	0.9705882352941176	-1.6866677305075	0.461401983575518	0.000429152165426368	0.000821536273841642	-1.2058056911634496	-1.9898175510844818	-4.58795778485937	1036.5701465784314	582.3852639852943	1944.9399117647063	1338.35639178481	860.9173467608698	2003.8774848484852
Cluster_1250	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6862745098039216	0.5441176470588235	0.9705882352941176	-2.16376768594862	0.422835228421407	1.71436643792749e-06	1.81595852313801e-05	-1.087420678860329	-1.771682298261677	-4.53012255514243	940.6351264901962	568.0995279705883	1685.7063235294117	1370.6397557428572	1044.074808162162	1736.7883333333334
Cluster_1418	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6666666666666666	0.5147058823529411	0.9705882352941176	-1.89615520145796	0.404744302647836	9.76909860132316e-06	4.90168807013759e-05	-1.0977847875118905	-1.7841888537942725	-4.367923587339115	966.1329441568628	579.8366368235293	1738.7255588235294	1449.1994162352942	1126.539751542857	1791.4142121212121
Cluster_1463	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6666666666666666	0.5147058823529411	0.9705882352941176	-1.98567821867595	0.39921971325762	3.07925075928469e-06	2.52225564937802e-05	-1.1536875247261986	-1.8935798428591195	-4.347362476887167	940.3737018627452	545.5275674999999	1730.0659705882351	1410.5605527941177	1059.882131142857	1782.4922121212119
Cluster_1357	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.5686274509803921	0.39705882352941174	0.9117647058823529	-2.00121890454408	0.42207114855513	7.81481528078365e-06	4.34832134300413e-05	-1.1302347162969166	-1.1971879075241385	-4.326880883608513	667.8597475882352	393.00803049999985	1217.563181764706	1174.5119698965516	989.7980027407403	1335.3918767741936
Cluster_851	MaAsLin2_DA	up(CD_vs_nonIBD)	CD_vs_nonIBD	0.5784313725490197	0.7647058823529411	0.20588235294117646	2.0249828141438	0.412465172857406	3.99533184302755e-06	2.91496149771908e-05	3.687907930917645	1.1568934395502648	4.326250198008992	477.74769082352935	707.8800434411764	17.482985588235298	825.9366858305084	925.6892875769231	84.9173585714286
Cluster_1252	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6372549019607843	0.4852941176470588	0.9411764705882353	-1.70217667879725	0.436640171043192	0.000184980281138554	0.000415370240859483	-1.0085099051744213	-1.3019982462826991	-4.30183437120616	715.4774555294117	452.6078597647059	1241.2166470588234	1122.7492379076923	932.646498909091	1318.7926874999998
Cluster_1143	MaAsLin2_DA	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.696078431372549	0.5588235294117647	0.9705882352941176	-2.24389061671986	0.462634152711223	5.06792752412828e-06	3.32877172071801e-05	-0.7522965466805491	-0.9205445283786505	-4.278331397832457	1084.6377756078434	789.3764722352944	1675.1603823529413	1558.2120156619724	1412.5684240000003	1725.9228181818182
...
```

* This file contains the results of running MaAsLin2 linear models to assess the differential abundance of the protein families across levels of the phenotype variable of interest (TSV format file). 
* The detail type of "down" indicates that the abundance of the protein family was lower in CD compared to the non-IBD control, while a detail type of "up" indicates that the abundance of the protein family was higher in CD compared to the non-IBD control. 

##### demo\_MaAsLin2\_proteinfamilies.DA-sig.detail.tsv

```
familyID	type	detail	cmp_type	prevalence	prevalence_case	prevalence_control	coef	stderr	pvalue	qvalue	log(FC)	Cohen's_d	mean(log)	mean_abundance	mean_abundance_case	mean_abundance_control	mean_prevalent_abundance	mean_prevalent_abundance_case	mean_prevalent_abundance_control
Cluster_501	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.7745098039215687	0.6764705882352942	0.9705882352941176	-1.6866677305075	0.461401983575518	0.000429152165426368	0.000821536273841642	-1.2058056911634496	-1.9898175510844818	-4.58795778485937	1036.5701465784314	582.3852639852943	1944.9399117647063	1338.35639178481	860.9173467608698	2003.8774848484852
Cluster_1250	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6862745098039216	0.5441176470588235	0.9705882352941176	-2.16376768594862	0.422835228421407	1.71436643792749e-06	1.81595852313801e-05	-1.087420678860329	-1.771682298261677	-4.53012255514243	940.6351264901962	568.0995279705883	1685.7063235294117	1370.6397557428572	1044.074808162162	1736.7883333333334
Cluster_1418	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6666666666666666	0.5147058823529411	0.9705882352941176	-1.89615520145796	0.404744302647836	9.76909860132316e-06	4.90168807013759e-05	-1.0977847875118905	-1.7841888537942725	-4.367923587339115	966.1329441568628	579.8366368235293	1738.7255588235294	1449.1994162352942	1126.539751542857	1791.4142121212121
Cluster_1463	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6666666666666666	0.5147058823529411	0.9705882352941176	-1.98567821867595	0.39921971325762	3.07925075928469e-06	2.52225564937802e-05	-1.1536875247261986	-1.8935798428591195	-4.347362476887167	940.3737018627452	545.5275674999999	1730.0659705882351	1410.5605527941177	1059.882131142857	1782.4922121212119
Cluster_1357	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.5686274509803921	0.39705882352941174	0.9117647058823529	-2.00121890454408	0.42207114855513	7.81481528078365e-06	4.34832134300413e-05	-1.1302347162969166	-1.1971879075241385	-4.326880883608513	667.8597475882352	393.00803049999985	1217.563181764706	1174.5119698965516	989.7980027407403	1335.3918767741936
Cluster_851	MaAsLin2_DA-sig	up(CD_vs_nonIBD)	CD_vs_nonIBD	0.5784313725490197	0.7647058823529411	0.20588235294117646	2.0249828141438	0.412465172857406	3.99533184302755e-06	2.91496149771908e-05	3.687907930917645	1.1568934395502648	4.326250198008992	477.74769082352935	707.8800434411764	17.482985588235298	825.9366858305084	925.6892875769231	84.9173585714286
Cluster_1252	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.6372549019607843	0.4852941176470588	0.9411764705882353	-1.70217667879725	0.436640171043192	0.000184980281138554	0.000415370240859483	-1.0085099051744213	-1.3019982462826991	-4.30183437120616	715.4774555294117	452.6078597647059	1241.2166470588234	1122.7492379076923	932.646498909091	1318.7926874999998
Cluster_1143	MaAsLin2_DA-sig	down(CD_vs_nonIBD)	CD_vs_nonIBD	0.696078431372549	0.5588235294117647	0.9705882352941176	-2.24389061671986	0.462634152711223	5.06792752412828e-06	3.32877172071801e-05	-0.7522965466805491	-0.9205445283786505	-4.278331397832457	1084.6377756078434	789.3764722352944	1675.1603823529413	1558.2120156619724	1412.5684240000003	1725.9228181818182
...
```

* This file contains similar data to the demo\_MaAsLin2\_proteinfamilies.DA.detail.tsv file above (TSV format file); however, it only includes results for protein families that were significantly (q<0.05) differentially abundant by default. 

---

* **Under what circumstances would you want to skip the association analysis?** 

---


##### demo\_MSPminer\_proteinfamilies.detail.tsv

```
familyID	type	detail	gene_class	module_name	msp_description	msp_component	multi_msp	total_member	core_gene	accessory_gene	module_compoment	multi_module	taxa_id	taxa_name	taxa_rank	taxa_lineage	note
Cluster_1	MSPminer_MSP	msp_1	msp_1__core	msp_1__core	num_genes(689),num_unclassified_genes(44),num_hit_genes(567)	msp_1;msp_unknown	2	24	0.08333333333333333	0	msp_1__core	1	33038	Ruminococcus gnavus	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus	good
Cluster_10	MSPminer_MSP	msp_2	msp_2__core	msp_2__core	num_genes(609),num_unclassified_genes(34),num_hit_genes(518)	msp_2;msp_unknown	2	5	0.2	0.2	msp_2__accessory_module_062;msp_2__core	2	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_100	MSPminer_MSP	msp_2	msp_2__core	msp_2__core	num_genes(609),num_unclassified_genes(34),num_hit_genes(518)	msp_2;msp_unknown	2	2	0.5	0	msp_2__core	1	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_1000	MSPminer_MSP	msp_2	msp_2__core	msp_2__core	num_genes(609),num_unclassified_genes(34),num_hit_genes(518)	msp_2	1	1	1.0	0	msp_2__core	1	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_1001	MSPminer_MSP	msp_2	msp_2__accessory	msp_2__accessory_module_091	num_genes(609),num_unclassified_genes(34),num_hit_genes(518)	msp_2	1	1	0	1.0	msp_2__accessory_module_091	1	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale	good
Cluster_1002	MSPminer_MSP	msp_unknown	NA	NA	NA	msp_unknown	1	1	0	0	NA	0	NA	NA	Unclassified	NA	good
Cluster_1003	MSPminer_MSP	msp_1	msp_1__core	msp_1__core	num_genes(689),num_unclassified_genes(44),num_hit_genes(567)	msp_1	1	1	1.0	0	msp_1__core	1	33038	Ruminococcus gnavus	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus	good
...
Cluster_1068	MSPminer_MSP	msp_1	msp_1__core	msp_1__core	num_genes(689),num_unclassified_genes(44),num_hit_genes(567)	msp_1	1	1	1.0	0	msp_1__core	1	33038	Ruminococcus gnavus	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus	good
...
```

* MetaWIBELE uses MSPminer to construct Metagenomic Species Pan-genomes (MSPs) by binning co-abundant genes across samples (TSV format file). 
* For each protein family, the detail column lists the MSP that protein family has been assigned to. For example, protein family Cluster\_1 belongs to the first MSP (msp\_1). 


##### demo\_proteinfamilies\_annotation.taxonomy.tsv

```
familyID	study	map_type	query_type	mutual_type	identity	query_coverage	mutual_coverage	detail	Tax	TaxID	Rep_Tax	Rep_TaxID	UniProtKB	unirefID	note	msp_name	msp_taxa_name	msp_taxa_id	MSP_Tax	MSP_TaxID	MSP_Rep_Tax	MSP_Rep_TaxID	taxa_id	taxa_name	taxa_rank	taxa_lineage
Cluster_1	demo	UniRef90_characterized	high_confidence	high_confidence	100.0	1.0	1.0	Translation initiation factor IF-1	root	1	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B522	UniRef90_A7B522	good	msp_1	Ruminococcus gnavus	33038	Lachnospiraceae	186803	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	411470	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	Terminal	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus|t__Ruminococcus_gnavus_(strain_ATCC_29149_/_VPI_C7-9)
Cluster_10	demo	UniRef90_uncharacterized	high_confidence	high_confidence	97.2	0.8294573643410853	0.8294573643410853	Uncharacterized protein	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6W8Q5	UniRef90_A0A0M6W8Q5	good	msp_2	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale
Cluster_100	demo	UniRef90_characterized	high_confidence	high_confidence	99.7	1.0	1.0	S-adenosylmethionine:tRNA ribosyltransferase-isomerase	Clostridiales	186802	[Eubacterium] rectale	39491	A0A0M6WLI9	UniRef90_A0A0M6WLI9	good	msp_2	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale
Cluster_1000	demo	UniRef90_uncharacterized	high_confidence	high_confidence	99.5	1.0	1.0	Domain of uncharacterized function (DUF1836)	Clostridiales	186802	[Eubacterium] rectale	39491	A0A174GTW6	UniRef90_A0A174GTW6	good	msp_2	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale
Cluster_1001	demo	UniRef90_characterized	high_confidence	high_confidence	97.7	1.0	1.0	DUF624 domain-containing protein	Clostridiales	186802	[Eubacterium] rectale	39491	A0A173U990	UniRef90_A0A173U990	good	msp_2	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	[Eubacterium] rectale	39491	39491	[Eubacterium] rectale	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|unclassified_Lachnospiraceae|s__[Eubacterium]_rectale
Cluster_1002	demo	UniRef90_characterized	high_confidence	high_confidence	93.5	1.0	0.9819004524886877	Proton-coupled thiamine transporter YuaJ	Clostridiales	186802	Ruminococcus gnavus	33038	A0A2N5PZR6	UniRef90_A0A2N5PZR6	good	msp_unknown	NA	NA	Ruminococcus gnavus	33038	Ruminococcus gnavus	33038	33038	Ruminococcus gnavus	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus
Cluster_1003	demo	UniRef90_characterized	high_confidence	high_confidence	98.6	1.0	1.0	HAD hydrolase, family IA, variant 1	Clostridiales	186802	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	A7B2S9	UniRef90_A7B2S9	good	msp_1	Ruminococcus gnavus	33038	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	411470	411470	Ruminococcus gnavus (strain ATCC 29149 / VPI C7-9)	Terminal	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus|t__Ruminococcus_gnavus_(strain_ATCC_29149_/_VPI_C7-9)
...
Cluster_1068	demo	UniRef90_weak_homology	low_confidence	low_confidence	98.5	0.7083333333333334	0.2982456140350877	Histidine kinase	Clostridiales	186802	Ruminococcus gnavus	33038	A0A396G387	UniRef90_A0A396G387	good	msp_1	Ruminococcus gnavus	33038	Ruminococcus gnavus	33038	Ruminococcus gnavus	33038	33038	Ruminococcus gnavus	Species	k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|g__Blautia|s__Ruminococcus_gnavus
...
```

* In this step, MetaWIBELE uses Metagenomic Species Pan-genomes (MSPs) to assign taxonomy to protein families that were not able to be identified through step 3.3.2 global-homology based annotations (TSV format file). 
* For example, in row 8 protein family Cluster\_1068 had only weak homology with UniRef90s at the sequence level. However, using co-abundance data it was assigned to msp\_1, which we know from other protein family information corresponds to *Ruminococcus gnavus*. 

---

* **MetaWIBELE uses a non-homology based approach to perform taxonomic classification. What would be some pros/cons of this approach in real data with different levels of characterization? (Hint: consider well-characterized microbiome communities vs. poorly-characterized microbiome communities)**

---



## 4. Prioritizing metagenomic protein families

### 4.1 MetaWIBELE-prioritize input files

MetaWIBELE can perform prioritization to identify important proteins using the following outputs of the MetaWIBELE-characterize module: 

* annotation file produced by MetaWIBELE-characterize workflow, e.g. [demo\_proteinfamilies_annotation.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_annotation.tsv)
* attribute file produced by MetaWIBELE-characterize workflow, e.g. [demo\_proteinfamilies\_annotation.attribute.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/characterization/demo_proteinfamilies_annotation.attribute.tsv)

	 

### 4.2 Running MetaWIBELE: prioritization module

A canonical MetaWIBELE run will prioritize protein families using unsupervised and supervised approaches. By default, protein families are 1) quantitatively ranked based on ecological properties (abundance and prevalence) and/or associations with environmental parameters or phenotypes (q-value and effect size), 2) prioritized based on specified functions of interest via binary filtering.


From the working directory where you executed the MetaWIBELE-prioritize module (`metawibele/` directory), execute the following:

`$ metawibele prioritize --input-annotation output/characterization/demo_proteinfamilies_annotation.tsv --input-attribute output/characterization/demo_proteinfamilies_annotation.attribute.tsv --output output/prioritization/ --local-jobs 4`

**Note:**

* Make sure the global configuration file `metawibele.cfg` is in your working directory.
* In the command replaces `output/prioritization/` with the name of the directory to write the output files to. 
* See the section on parallelization options to optimize the workflow run based on your computing resources. 
* The workflow runs with the default settings used to run all modules. These settings will work for most data sets. If you need to modify the default settings, you can use command line parameters to customize the characterization workflow settings. For example, you can run with one or more bypass options (for information on bypass options, see the section [Workflow bypass mode](https://github.com/biobakery/metawibele#workflow-by-bypass-mode)).
	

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


### 4.3 MetaWIBELE prioritization outputs

Three main output output files will be created:

```
output/prioritization/demo_unsupervised_prioritization.rank.table.tsv
output/prioritization/demo_supervised_prioritization.rank.table.tsv
output/prioritization/demo_supervised_prioritization.rank.selected.table.tsv
```

The pre-generated demo files can be directly downloaded here:

- [demo\_unsupervised_prioritization.rank.table.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/prioritization/demo_unsupervised_prioritization.rank.table.tsv)
- [demo\_supervised_prioritization.rank.table.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/prioritization/demo_supervised_prioritization.rank.table.tsv)
- [demo\_supervised_prioritization.rank.selected.table.tsv](https://github.com/biobakery/metawibele/tree/master/examples/output/prioritization/demo_supervised_prioritization.rank.selected.table.tsv)


**demo\_unsupervised\_prioritization.rank.table.tsv**
	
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
	
* These are the results of unsupervised prioritization based on ecological properties (TSV format file). 
* Each protein family has a numeric priority score based on its meta ranking.
* `demo_unsupervised_prioritization.rank.tsv` is the overall ranking for all protein families.

	

**demo\_supervised\_prioritization.rank.table.tsv**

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
	

* These are the results of supervised prioritization combining ecological properties and environmental/phenotypic properties (TSV format file). 
* Each protein family has a numeric priority score based on its meta ranking.
* `demo_supervised_prioritization.rank.tsv` is the overall ranking for all protein families.



**demo\_supervised\_prioritization.rank.selected.table.tsv**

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

* This file is the result of binary filtering of the protein families based on biochemical annotations (TSV format file).
* The settings require that each of the prioritized protein families should 1) be predicted as signaling peptides, and 2) have at least one of the following features: extracellular, cellWall, outerMembrane, transmembrane, Pfam domains, domain-domain interaction annotations. 


---

* **Under what circumstances would skipping supervised prioritization be reasonable? Under what circumstances would skipping supervised prioritization be inadvisable?**

---

### 4.4 Visualization of highly prioritized protein families
Unsupervised hierarchical clustering of the 30 protein families most prioritized in IBD which are potentially secreted proteins with signaling functions:

![MetaWIBELE_demo_heatmap.png](https://github.com/biobakery/biobakery/blob/master/images/MetaWIBELE_demo_heatmap.png)


---

## 5. Advanced MetaWIBELE topics
### 5.1 MetaWIBELE supervised prioritization with binary filtering
By default, MetaWIBELE will perform binary filtering using the prioritization configuration file installed in the package. **Optionally**, you can also make your own configuration files and provide them as optional arguments to MetaWIBELE. For example, the local prioritization configuration file can be provided with `--prioritization-config $PRIORITIZE_CONF` where `$PRIORITIZE_CONF` is the file with characterization configurations.

#### 5.1.1 Select subset of interest annotated with multiple specific biochemical annotations simultaneously
	 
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
* `$ metawibele prioritize --prioritization-config $PRIORITIZE_CONF --bypass-mandatory --input-annotation output/characterization/demo_proteinfamilies_annotation.tsv --input-attribute output/characterization/demo_proteinfamilies_annotation.attribute.tsv --output output/prioritization/ --selected-output demo_prioritized.selected.tsv`
* Output file name: `$OUTPUT_DIR/prioritization demo_prioritized.selected.tsv`
* This file is the results of binary filtering of the protein families based on biochemical annotations.
* These settings require that each of prioritized protein family should 1) significantly associated with the main phenotype, 2) be annotated to domain-domain interaction with the host, 3) predicted as signal peptides, and 4) have at least one of the following features: extracellular, cellWall, outerMembrane, transmembrane 
	
#### 5.1.2 Select subset of interest based on specific functions
	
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
* `$ metawibele prioritize --prioritization-config $PRIORITIZE_CONF --bypass-mandatory --vignette-config my_vignette_function_file --input-annotation output/characterization/demo_proteinfamilies_annotation.tsv --input-attribute output/characterization/demo_proteinfamilies_annotation.attribute.tsv --output output/prioritization/ --selected-output demo_prioritized_pilin.tsv`
* Provide your own vignette function file for filtering specific functions.
* Output file name: `$OUTPUT_DIR/prioritization/demo_prioritized_pilin.tsv`
* This file is the result of binary filtering of the protein families based on pilin related functions (TSV format file).

---

* **How would you customize your local configuration file for prioritization to select the subset of protein families annotated with domain-domain interactions?**
* **How would you customize your local configuration for prioritization to select the subset of protein families which are 1) significantly associated with the phenotype or environmental parameter, 2) annotated to domain-domain interactions, and 3) predicted as signal peptides?**

---


### 5.2 Building dependent databases

#### 5.2.1: create local UniRef databases

You can also create these databases locally using MetaWIBELE utility scripts based on the latest release version of UniProt/UniRef, and provide `$DATABASE_LOCATION` as the location to install the database.

* Download and obtain UniProt annotations:

	`$ metawibele_prepare_uniprot_annotation --output $DATABASE_LOCATION`

* Download UniRef sequences and obtain annotations:
	
	`$ metawibele_prepare_uniref_annotation -t uniref90 --output $DATABASE_LOCATION`

* Use `diamond` to index sequences
	
	`diamond makedb --in uniref90.fasta -d uniref90.fasta`


#### 5.2.2: create local domain databases
Protein domain databases are required if you will use MetaWIBELE to perform domain-based annotation. By default, these databases have already been installed when you install the MetaWIBELE package. Alternatively, you can also create these domain databases locally and provide `$DATABASE_LOCATION` as the location to install the database.

* Download and obtain dependent protein domain information:
	
	`$ metawibele_prepare_domain_databases -t Pfam33.0 --output $DATABASE_LOCATION`
	
	* Pfam domains from the specified version of [Pfam](https://pfam.xfam.org/) database will be downloaded.
	* PDB information from the latest version of [SIFT](https://www.ebi.ac.uk/pdbe/docs/sifts/) database will be downloaded.
	* Domain-domain interactions from version 2.0 of [DOMINE](https://manticore.niehs.nih.gov/cgi-bin/Domine?page=start) database will be downloaded.