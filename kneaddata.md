**KneadData Tutorial(<=v0.10.0)** 
===================

[KneadData](http://huttenhower.sph.harvard.edu/kneaddata) is a tool designed to perform quality control on metagenomic sequencing data, especially data from microbiome experiments. This tool aims to perform principled _in silico_ separation of bacterial reads from these "contaminant" reads, be they from the host, from bacterial 16S sequences, or other user-defined sources.

For more information, see [here](https://github.com/biobakery/kneaddata).

Please direct your questions to [KneadData bioBakery Support Forum](https://forum.biobakery.org/c/Infrastructure-and-utilities/KneadData/8).


------------------------------------------------------------------------
### Update note: Please note the input parameter change in the new version:   
**KneadData Tutorial (v0.11.0)**   
- Pair1: --input1 (-i1)
- Pair2: --input2 (-i2)
- Unpaired: --unpaired (-un)
[KneadData Tutorial (v0.11.0)](https://github.com/biobakery/biobakery/wiki/KneadData-Tutorial-(v-0.11.0))

**KneadData Tutorial (v0.10.0)**   
- Pair1: --input(-i)
- Pair2: --input (-i)
- Unpaired: --input (-i)
KneadData Tutorial (v0.10.0))

------------------------------------------------------------------------
Table of contents
============
- [**Overview**](#overview)    
- [**Install**](#install)  
    * [Install with PyPi](#install-with-pypi)  
    * [Install with Conda](#install-with-conda)  
    * [Install with Docker](#install-with-docker)  
    * [Install from source](#install-from-source)  
- [**Running KneadData**](#running-kneaddata)  
   * [Input Files](#input-files)  
   * [Single End Reads](#single-end-reads)
   * [Kneaddata Count Table](#kneaddata-count-table)
   * [Checking with FastQC](#checking-with-fastqc)
   * [Paired End Reads](#paired-end-reads)  
- [**Changing Defaults**](#changing-defaults)  
   * [Trimmomatic](#trimmomatic)
   * [BowTie2](#bowtie2)
   * [BMTagger](#bmtagger)
   * [Contaminant Databases](#contaminant-databases)  
   * [Tandem Repeats Finder](#tandem-repeats-finder)
   * [Other KneadData options](#other-kneaddata-options)

------------------------------------------------------------------------

**Overview**
============
<img src = "https://github.com/biobakery/biobakery/blob/master/images/kneaddata-overview.png"
width=650>
---------------------------------------------------------------------------------------------

**Install**
==============

KneadData can be installed with Conda, PyPi,run from a Docker image or can be manually installed. Please note that if you are using [bioBakery (Vagrant VM or Google Cloud)](https://github.com/biobakery/biobakery/wiki/biobakery_basic), you do not need to install KneadData because the tool and its dependencies are already installed.

----

##### Install with PyPi:  
`$ pip install kneaddata`    

**Requirements:**   
- [Python 2.7](https://www.python.org/downloads/release/python-2718/) 
- [Pip](https://pip.pypa.io/en/stable/installing/)
 

----


##### Install with Conda: 
`$ conda install -c biobakery kneaddata`  
  
**Requirements :**   
- [Python 2.7](https://www.python.org/downloads/release/python-2718/)  
- [Conda](https://docs.conda.io/en/latest/miniconda.html)

----

##### Install with Docker: 
`$ docker run -it biobakery/kneaddata bash`  

**Requirements :**   
- [Docker](https://docs.docker.com/get-docker/) 



----
**Requirements :**   
- [Git](https://git-scm.com/downloads) 

##### Install from source:   
**STEP 1 :**  `$ git clone https://github.com/biobakery/kneaddata.git`   
**STEP 2 :**  `$ cd kneaddata`   
**STEP 3 :**  `$ python setup.py install`   

---

**Running KneadData**
=======================
Please make sure that you have the latest version of KneadData installed before proceeding. 
`$ kneaddata --version`.

To view all options, type `kneaddata --help | less`. Use the arrow key to move up and down. Type `q` to quit back to the prompt.
```
usage: kneaddata [-h] [--version] [-v] -i INPUT -o OUTPUT_DIR
                 [-db REFERENCE_DB] [--bypass-trim]
                 [--output-prefix OUTPUT_PREFIX] [-t <1>] [-p <1>]
                 [-q {phred33,phred64}] [--run-bmtagger] [--run-trf]
                 [--run-fastqc-start] [--run-fastqc-end] [--store-temp-output]
                 [--remove-intermediate-output] [--cat-final-output]
                 [--log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}] [--log LOG]
                 [--trimmomatic TRIMMOMATIC_PATH] [--max-memory MAX_MEMORY]
                 [--trimmomatic-options TRIMMOMATIC_OPTIONS]
                 [--bowtie2 BOWTIE2_PATH] [--bowtie2-options BOWTIE2_OPTIONS]
                 [--no-discordant] [--reorder] [--serial]
                 [--bmtagger BMTAGGER_PATH] [--trf TRF_PATH] [--match MATCH]
                 [--mismatch MISMATCH] [--delta DELTA] [--pm PM] [--pi PI]
                 [--minscore MINSCORE] [--maxperiod MAXPERIOD]
                 [--fastqc FASTQC_PATH]
```


### Input Files
**Step 1: Create a new working directory on your `Desktop`**.
Open a new terminal and type:

```
$ cd Desktop
$ mkdir kneaddata_analysis
```
 
**Step 2: Downloading demo input files** 
As input, KneadData can use FASTQ files. Please [click here](https://github.com/biobakery/kneaddata/files/4703820/input.zip) to download the 6 demo input fastq files. Save this at the correct location i.e. the folder we just created. Alternatively you can navigate to the folder and use `wget` or `curl -LO` to download.

```
$ cd kneaddata_analysis
$ wget https://github.com/biobakery/kneaddata/files/4703820/input.zip

OR 

$ curl -LO https://github.com/biobakery/kneaddata/files/4703820/input.zip
```
Use `ls` to check if `input.zip` is present in the working directory.

**Step 2: Unzip the folder and list its contents** 
```
$ unzip input.zip
$ ls input
```
You should see
```
demo_db.1.bt2  demo_db.2.bt2  demo_db.3.bt2  demo_db.4.bt2  demo_db.rev.1.bt2  demo_db.rev.2.bt2  SE_extra.fastq  seq1.fastq  seq2.fastq  singleEnd.fastq
```
There are several fastq files. The `singleEnd.fastq` file is a single-end reads file while the `seq1.fastq` and  `seq2.fastq` files are the paired-end reads files. The `bt2` files are the Bowtie2 database files.

Let us run KneadData on both types of reads.


### Single End Reads

```
$ kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --output kneaddataOutputSingleEnd
```  
The progress is displayed on the terminal. Also, peek the `log file` in the output folder to see KneadData default parameters, values and workflow.

```
Initial number of reads ( /home/hutlab_public/Desktop/kneaddata_analysis/input/singleEnd.fastq ): 16902
Running Trimmomatic ... 
Total reads after trimming ( /home/hutlab_public/Desktop/kneaddata_analysis/kneaddataOutputSingleEnd/singleEnd_kneaddata.trimmed.fastq ): 16457
Decontaminating ...
Running bowtie2 ... 
Total reads after removing those found in reference database ( /home/hutlab_public/Desktop/kneaddata_analysis/kneaddataOutputSingleEnd/singleEnd_kneaddata_demo_db_bowtie2_clean.fastq ): 16453
Total reads after merging results from multiple databases ( /home/hutlab_public/Desktop/kneaddata_analysis/kneaddataOutputSingleEnd/singleEnd_kneaddata.fastq ): 16453
Final output file created: 
/home/hutlab_public/Desktop/kneaddata_analysis/kneaddataOutputSingleEnd/singleEnd_kneaddata.fastq
```


The above command takes three arguments (`--input`, `--reference-db`, `--output`). 
**Please note that all of the three arguments are required.** 
The output from this command is stored in the `kneaddataOutputSingleEnd` which is automatically created.

**Output:** 
KneadData produces at mininimum four primary output files when running a single-ended dataset (this number will increase when dealing with a paired-end dataset). Use `ls kneaddataOutputSingleEnd` to list the files. What are these files?

| Output File Name                                                      | Description                                                                         |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| singleEnd_kneaddata.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2/BMTagger+ optional tools                   |
| singleEnd_kneaddata_singleEnd_db_bowtie2_contam.fastq | FASTQ file containing reads that were identified as contaminants from the database |
| singleEnd_kneaddata.log                          | Log file of the kneaddata run                                                       |
| singleEnd_kneaddata.trimmed.fastq                | This file has trimmed reads after running Trimmomatic                                                        |



### Kneaddata Count Table

The `kneaddata_read_count_table` utility generates the summary report of all the fastq files in the output folder. Notice that the `input` to this utility is the output folder from the `kneaddata` command where all output fastqs live.
```
$  kneaddata_read_count_table --input kneaddataOutputSingleEnd --output kneaddata_read_count_table.tsv
```
Open this file with Libre Office Calc or type

```
$ column -t -s $'\t' kneaddata_read_count_table.tsv | less -S
```
Output:

```
Sample               raw single  trimmed single  decontaminated demo_db single  final single
singleEnd_kneaddata  16902       16457           16453                          16453
```

The input file contained `16902 raw reads` of which 355 were removed post-trimming, hence `16457 trimmed reads`. Of these `4 were contaminant reads` (check this using `$ wc -l kneaddataOutputSingleEnd/singleEnd_kneaddata_singleEnd_db_bowtie2_contam.fastq`; remember that fastq files have 4 lines per read) and hence we have `16543 final high-quality reads` which passed contamination.



### Checking with FastQC
It is a good idea to take a look at the QC scores for reads before and after clean-up i.e. trimming. In general, this practice informs us of the quality of our sequences, how much data we may stand to lose, and how to proceed with downstream analyses. We will use FastQC for this. You can follow the steps below to download and install this software.

**Downloading FastQC**
- Please click on the [link here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.9.zip) to get the command line compatible FastQC tool. 

**Installing FastQC**
- Unzip the downloaded **fastqc_v0.11.9.zip** using `unzip fastqc_v0.11.9.zip`
- Change your directory to `FastQC` and either you can double click on FastQC icon to run the graphical interface or use Kneaddata to run FastQC using command line. 
- Please make sure that the downloaded `fastqc` is executable. If you get an error, you can change permissions for all files in the `FastQC` folder with 

  ```
  sudo chmod -R 777 FastQC
  ```
**Using FastQC**
- We can invoke FastQC from within KneadData in two ways: `--run-fastqc-start` and `--run-fastqc-end` to check the quality of our reads before and after KneadData has trimmed them. You can even do any one of those which is of interest to you. We will use another single-end read file for this called `SE_extra.fastq`.
```
    kneaddata --input input/SE_extra.fastq --reference-db input/demo_db --output kneaddataOutputFastQC --run-fastqc-start --run-fastqc-end
```

**Output**
- The results are at `kneaddataOutputFastQC/fastqc`. There are 2 `.html` files. One for the raw:`SE_extra_fastqc.html` and another for the processed `SE_extra_kneaddata_fastqc.html` reads. We can open these files with the browser. You will see that there is a significant difference in the quality of reads before and after trimming.

**Before:**

<img src = "https://github.com/biobakery/biobakery/blob/master/images/kneaddata_fastqc_before.png"
width=400>

**After:**

<img src = "https://github.com/biobakery/biobakery/blob/master/images/kneaddata_fastqc_after.png"
width=400>


**Additional important arguments**
- `[--fastqc <path>]` where <path> is the path to the folder where the fastqc executable is.



### Paired End Reads

For paired end reads, we have to provide the forward and reverse reads for all sequences which are stored in 2 files. 

``` 
$ kneaddata --input input/seq1.fastq --input input/seq2.fastq --reference-db input/demo_db --output kneaddataOutputPairedEnd 
```

Note that the output is twice as much because we now have information for 2 files. You can get a consolidated report with `kneaddata_read_count_table` like we saw earlier. The final files (in bold) are the files with high-quality decontaminated reads.


Output: 
| Output Files (Listed in the order created)              | Description                                                                                   |
|---------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| seq1_kneaddata.log                                      | Log file of the kneaddata run                                                                 |
| seq1_kneaddata.trimmed.1.fastq                          | This file has trimmed reads (Mate 1) as a output of Paired Ends run in Trimmomatic            |
| seq1_kneaddata.trimmed.2.fastq                          | This file has trimmed reads (Mate 2) as a output of Paired Ends run in Trimmomatic            |
| seq1_kneaddata.trimmed.single.1.fastq                   | This file has trimmed reads (only Mate 1 survived) after running Trimmomatic                  |
| seq1_kneaddata.trimmed.single.2.fastq                   | This file has trimmed reads (only Mate 2 survived) after running Trimmomatic                  |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_1.fastq    | FASTQ file containing reads that were identified as contaminants from the database.           |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_2.fastq    | FASTQ file containing reads that were identified as contaminants from the database.           |
| seq1_kneaddata_demo_db_bowtie2_unmatched_1_contam.fastq | This file includes reads (Mate 1) that were identified as contaminants from the database      |
| seq1_kneaddata_demo_db_bowtie2_unmatched_2_contam.fastq | This file includes reads (Mate 2) that were identified as contaminants from the database      |
| **seq1_kneaddata_paired_1.fastq**                           | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1                        |
| **seq1_kneaddata_paired_2.fastq**                           | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1                        |
| seq1_kneaddata_unmatched_1.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1 (only Mate 1 survived) |
| seq1_kneaddata_unmatched_2.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1 (only Mate 2 survived) |
--------


**Changing defaults**
=======================
KneadData uses _third party_ software for trimming and decontamination. The default values for several parameters in these software (to be used by KneadData) are carefully picked by our developers so that they will apply/work for _most_ real world sequence data. However, there are provisions to change these if you deem it necessary for your data. 
Let us explore some of these.

---
### Trimmomatic

Kneaddata runs Trimmomatic as default for the first quality control step in the workflow i.e. trimming. See below the default values for Trimmomatic parameters (you will find these when you `$kneaddata --help`.

```
  --trimmomatic TRIMMOMATIC_PATH
                        path to trimmomatic
                        [ DEFAULT : $PATH ]
  --max-memory MAX_MEMORY
                        max amount of memory
                        [ DEFAULT : 500m ]
  --trimmomatic-options TRIMMOMATIC_OPTIONS
                        options for trimmomatic
                        [ DEFAULT : ILLUMINACLIP:/TruSeq3-SE.fa:2:30:10 SLIDINGWINDOW:4:20 MINLEN:50 ]
                        MINLEN is set to 50 percent of total input read length
```

Let us change the `MINLEN` parameter to `90` using the `--trimmomatic-options=` and observe how it changes our results.

```
$ kneaddata --input input/singleEnd.fastq --output kneaddataOutputTrimmomatic --reference-db input/demo_db --trimmomatic-options="MINLEN:90"
$ kneaddata_read_count_table --input kneaddataOutputTrimmomatic/ --output kneaddata_read_count_table2.tsv
$ column -t -s $'\t' kneaddata_read_count_table2.tsv | less -S
```
Before(MINLEN:50):
```
Sample               raw single  trimmed single  decontaminated demo_db single  final single
singleEnd_kneaddata  16902       16457           16453                          16453
```
After:
```
Sample               raw single  trimmed single  decontaminated demo_db single  final single
singleEnd_kneaddata  16902       16902           16899                          16899                        
``` 
The full list and description of Trimmomatic parameters is given in the [Trimmomatic Manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).   
                   
---
### BowTie2

Kneaddata uses Bowtie2 as its default mapper. The default values for Bowtie2 parameters are as follows:
```
bowtie2 arguments:
  --bowtie2 BOWTIE2_PATH
                        path to bowtie2
                        [ DEFAULT : $PATH ]
  --bowtie2-options BOWTIE2_OPTIONS
                        options for bowtie2
                        [ DEFAULT : --very-sensitive ]
  --no-discordant       do not include discordant alignments for pairs (ie one of the two pairs aligns)
                        [ DEFAULT : Discordant alignments are included ]
  --reorder             order the sequences in the same order as the input
                        [ DEFAULT : With discordant paired alignments sequences are not ordered ]
  --serial              filter the input in serial for multiple databases so a subset of reads are processed in each database search
```
You may change these using the `--bowtie2-options="<parameter-new value>"` flag. For example: 
```
$ kneaddata --input input/singleEnd.fastq --output kneaddataOutputBowtie2 --reference-db input/demo_db --bowtie2-options="--very-fast" --bowtie2-options="-p 2"
```
The full list and description of BowTie2 parameters is given in the [BowTie2 Manual](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml).


---
### BMTagger
BMTagger can be used instead of Bowtie2.

**Single end with BMTagger example:** 
```
$ kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --run-bmtagger --output kneaddataOutputBMTagger
```

By default, this will create the same four files as when running with Bowtie2. The only differences are the contaminants file will have "bmtagger" in the name instead of "bowtie2" and the included $DATABASE name would differ.

**Paired end with BMTagger example:** 
```
$ kneaddata --input input/seq1.fastq --input input/seq2.fastq -db input/demo_db --run-bmtagger --output kneaddataOutputBMTagger
```

Full list and description of BMTagger parameters can be found on the [BMTagger website](https://www.westgrid.ca/support/software/bmtagger).

---
### Contaminant Databases
Several BowTie2 and BMTagger compatible contaminant databases are distributed with KneadData. These can be seen using `$ kneaddata_database`.

```
human_genome : bmtagger = http://huttenhower.sph.harvard.edu/kneadData_databases/Homo_sapiens_BMTagger_v0.1.tar.gz
human_genome : bowtie2 = http://huttenhower.sph.harvard.edu/kneadData_databases/Homo_sapiens_hg37_and_human_contamination_Bowtie2_v0.1.tar.gz
mouse_C57BL : bowtie2 = http://huttenhower.sph.harvard.edu/kneadData_databases/mouse_C57BL_6NJ_Bowtie2_v0.1.tar.gz
human_transcriptome : bowtie2 = http://huttenhower.sph.harvard.edu/kneadData_databases/Homo_sapiens_hg38_transcriptome_Bowtie2_v0.1.tar.gz
ribosomal_RNA : bowtie2 = http://huttenhower.sph.harvard.edu/kneadData_databases/SILVA_128_LSUParc_SSUParc_ribosomal_RNA_v0.2.tar.gz
```

You can also build and use a custom database with the `kneaddata_build_database` utility.

```
usage: kneaddata_build_database [-h] [-o OUTPUT_PREFIX] [-b BMTOOL_PATH]
                                [-s SRPRISM_PATH] [-m MAKEBLASTDB_PATH]
                                [-l LOGDIR]
                                fasta

positional arguments:
  fasta                 input FASTA file

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT_PREFIX, --output-prefix OUTPUT_PREFIX
                        prefix for all output files
  -b BMTOOL_PATH, --bmtool-path BMTOOL_PATH
                        path to bmtool executable
  -s SRPRISM_PATH, --srprism-path SRPRISM_PATH
                        path to srprism executable
  -m MAKEBLASTDB_PATH, --makeblastdb-path MAKEBLASTDB_PATH
                        path to makeblastdb executable
  -l LOGDIR, --logdir LOGDIR
                        location to store log files
```

---

### Tandem Repeats Finder

A tandem repeat (TR) in DNA is two or more adjacent, approximate copies of a pattern of nucleotides. Kneaddata uses TRF to locate and remove reads which _look like_ TR. The default values for TRF parameters are as follows:

```
trf arguments:
  --trf TRF_PATH        path to TRF
                        [ DEFAULT : $PATH ]
  --match MATCH         matching weight
                        [ DEFAULT : 2 ]
  --mismatch MISMATCH   mismatching penalty
                        [ DEFAULT : 7 ]
  --delta DELTA         indel penalty
                        [ DEFAULT : 7 ]
  --pm PM               match probability
                        [ DEFAULT : 80 ]
  --pi PI               indel probability
                        [ DEFAULT : 10 ]
  --minscore MINSCORE   minimum alignment score to report
                        [ DEFAULT : 50 ]
  --maxperiod MAXPERIOD
                        maximum period size to report
                        [ DEFAULT : 500 ]
```

By default, KneadData does not run TRF but this can be changed with the `--run-trf` argument.
```
$ kneaddata --input input/singleEnd.fastq -db input/demo_db --output kneaddataOutputTRF --run-trf
```

Full list and description of TRF parameters can be found in the [TRF Manual](https://tandem.bu.edu/trf/trf.unix.help.html).

                       
---

### Other KneadData options

- **Quality Scores:** 
`--quality-scores {phred33,phred64} [ DEFAULT : phred33 ]`

Example:

``` 
  kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --output kneaddataOutput --quality-scores phred64
```

- **Threads and Processes:** 
`--threads <1> [ Default : 1 ]`;`--processes <1> [ Default : 1 ]`

Example: 

``` 
kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --output kneaddataOutput --threads 4 --processes 4
```

---
    

