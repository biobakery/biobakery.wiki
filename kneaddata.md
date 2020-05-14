**KneadData Tutorial** 
===================

[KneadData](http://huttenhower.sph.harvard.edu/kneaddata) is a tool designed to perform quality control on metagenomic sequencing data, especially data from microbiome experiments. This tool aims to perform principled in silico separation of bacterial reads from these "contaminant" reads, be they from the host, from bacterial 16S sequences, or other user-defined sources.

**[KneadData User Manual](https://github.com/biobakery/kneaddata) || [KneadData bioBakery Support Forum](https://forum.biobakery.org/c/Infrastructure-and-utilities/KneadData/8)**

Please report any issues on the [KneadData Issues page](https://github.com/biobakery/kneaddata/issues).

------------------------------------------------------------------------

**Contents**
============
- [**KneadData Tutorial**](#kneaddata-tutorial)  
- [**Contents**](#contents)  
- [**Overview**](#overview)    
- [**1. Install**](#1-install)  
        * [Install with PyPi:](#install-with-pypi)  
        * [Install with Conda:](#install-with-conda)  
        * [Install with Docker:](#install-with-docker)  
        * [Install from source:](#install-from-source)  
- [**2. Running KneadData**](#2-running-kneaddata)  
        * [Demo Run:](#demo-run)  
    + [Single End Reads (SE)](#single-end-reads-se)  
    + [Paired End Reads (PE)](#paired-end-reads--pe)  
- [**3. KneadData Log File**](#3-kneaddata-log-file)  
- [**4. Testing with FastQC**](#4-testing-with-fastqc)  
      - [Additional Requirements](#additional-requirements)
      - [Downloading FastQC](#downloading-fastqc)
      - [Installing FastQC](#installing-fastqc)
      - [Output of FastQC](#output-of-fastqc)
      - [Additional optional Arguments](#additional-optional-arguments)
- [**5. Trimmomatic (Default)**](#5-trimmomatic-default)
- [**6. Contaminant removal**](#6-contaminant-removal)
- [**6a. Bowtie2 (Default)**](#6a-bowtie2-default)
- [**6b. BMTagger (Optional)**](#6b-bmtagger-optional)
      - [Single end mode with BMTagger example:](#single-end-mode-with-bmtagger-example)
      - [Paired end mode with BMTagger example:](#paired-end-mode-with-bmtagger-example)
- [**8. Tandem Repeats Finder(TRF) (Optional)**](#8-tandem-repeats-findertrf-optional)
- [**9. Example usage of other Kneaddata options**](#9-example-usage-of-other-kneaddata-options)

------------------------------------------------------------------------

**Overview**
============
![image](https://huttenhower.sph.harvard.edu/wp-content/uploads/2020/05/Untitled-Diagram.png)

------------------------------------------------------------------------

**1. Install**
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

**2. Running KneadData**
==============

##### Demo Run: 
  KneadData uses either Bowtie2 (default) or BMTagger to identify the contaminant reads.  
**Step 1 - Downloading demo input files:** 
As input, KneadData requires FASTQ files. Please [click here](https://github.com/biobakery/kneaddata/files/4628633/input.zip) to download the demo input files. 

**Step 2 - Unzip the directory :** 
Navigate to the **input.zip** directory and unzip using `$ unzip input.zip -d /input` command. 

**Step 3 - Installation and version check:**   
Please make sure that you have the latest version of KneadData installed before proceeding. 
`$ kneaddata --version`
Sample Output: `kneaddata v0.7.6`

**Step 4 - Run KneadData Demo:**  
KneadData supports both single end and paired end reads.

### Single End Reads (SE)
Example:  
```
$ kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutputSingleEnd
```  

**Description :** The above command takes three argument (--input, --reference-db, --output). Please note that all of the three arguments are required. 
**Output :** 
KneadData produces at mininimum four primary output files when running a single-ended dataset (this number will increase when dealing with a paired-end dataset).

| Output File Name                                                      | Description                                                                         |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| kneaddata_demo_output/demo_kneaddata.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2/BMTagger+ optional tools                   |
| kneaddata_demo_output/demo_kneaddata_demo_db_bowtie2_contam.fastq | FASTQ file containing reads that were identified as contaminants from the database |
| kneaddata_demo_output/demo_kneaddata.log                          | Log file of the kneaddata run                                                       |
| kneaddata_demo_output/demo_kneaddata.trimmed.fastq                | This file has trimmed reads after running Trimmomatic                                                        |

### Paired End Reads (PE)
Usage: 
``` 
$ kneaddata --input input/seq1.fastq --input input/seq2.fastq --reference-db input/demo_db --output kneaddataOutputPairedEnd 
```

Output: 
| Output File Name                                            | Description                                                                         |
|---------------------------------------------------------|-------------------------------------------------------------------------------------|
| seq1_kneaddata_paired_1.fastq                           | Final output of KneadData after running Trimmomatic + Bowtie2/BMTagger+ optional tools for seq1                 |
| seq1_kneaddata_paired_2.fastq                           | Final output of KneadData after running Trimmomatic + Bowtie2/BMTagger+ optional tools for seq2                   |
| seq1_kneaddata.log                                      | Log file of the kneaddata run for seq1                                                       |
| seq1_kneaddata.trimmed.1.fastq                          | This file has trimmed reads as a output of Paired Ends run in Trimmomatic           |
| seq1_kneaddata.trimmed.2.fastq                          | This file has trimmed reads as a output of Paired Ends run in Trimmomatic           |
| seq1_kneaddata.trimmed.single.1.fastq                   | This file has trimmed reads as a output of Single Ends run in Trimmomatic           |
| seq1_kneaddata.trimmed.single.2.fastq                   | This file has trimmed reads as a output of Single Ends run in Trimmomatic           |
| seq1_kneaddata_unmatched_1.fastq                        | This file includes reads that did not match the database.                           |
| seq1_kneaddata_unmatched_2.fastq                        | This file includes reads that did not match the database.                           |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_1.fastq    | FASTQ file containing reads that were identified as contaminants from the database. |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_2.fastq    | FASTQ file containing reads that were identified as contaminants from the database. |
| seq1_kneaddata_demo_db_bowtie2_unmatched_1_contam.fastq | FASTQ file containing reads for which no match were found in the database.          |
| seq1_kneaddata_demo_db_bowtie2_unmatched_2_contam.fastq | FASTQ file containing reads for which no match were found in the database.          |



---

**3. KneadData Log File**
==============

The KneadData log file provides us with some of the same output information we see printed to the screen when the software is running in addition to much more logging and debugging information.
```
04/09/2018 11:29:37 PM - kneaddata.knead_data - INFO: Running kneaddata v0.6.1
04/09/2018 11:29:37 PM - kneaddata.knead_data - INFO: Output files will be written to: /home/hutlab_public/Tutorials/kneaddata/output
04/09/2018 11:29:37 PM - kneaddata.knead_data - DEBUG: Running with the following arguments: 
verbose = False
bmtagger_path = None
minscore = 50
bowtie2_path = /usr/local/bin/bowtie2
maxperiod = 500
no_discordant = False
serial = False
fastqc_start = False
bmtagger = False
cat_final_output = False
log_level = DEBUG
log = /home/hutlab_public/Tutorials/kneaddata/output/p144C_kneaddata.log
max_memory = 500m
```
The first section of the log file contains the version of KneadData being run and all of the options provided to the software. This will include all the default settings so we will see many more options than the ones we provided on the command-line here.
```
04/09/2018 11:29:37 PM - kneaddata.utilities - INFO: Decompressing gzipped file ...
04/09/2018 11:29:37 PM - kneaddata.utilities - INFO: Decompressed file created: /home/hutlab_public/Tutorials/kneaddata/output/decompressed_boYAFi_p144C.
fastq
04/09/2018 11:29:37 PM - kneaddata.utilities - INFO: READ COUNT: raw single : Initial number of reads ( /home/hutlab_public/Tutorials/kneaddata/output/de
compressed_boYAFi_p144C.fastq ): 75000
04/09/2018 11:29:37 PM - kneaddata.utilities - DEBUG: Checking input file to Trimmomatic : /home/hutlab_public/Tutorials/kneaddata/output/decompressed_bo
YAFi_p144C.fastq
04/09/2018 11:29:37 PM - kneaddata.utilities - INFO: Running Trimmomatic ... 
04/09/2018 11:29:37 PM - kneaddata.utilities - INFO: Execute command: java -Xmx500m -d64 -jar /usr/local/bin/trimmomatic-0.33.jar SE -threads 1 -phred33 
/home/hutlab_public/Tutorials/kneaddata/output/decompressed_boYAFi_p144C.fastq /home/hutlab_public/Tutorials/kneaddata/output/p144C_kneaddata.trimmed.fas
tq SLIDINGWINDOW:4:20 MINLEN:70
04/09/2018 11:29:38 PM - kneaddata.utilities - DEBUG: TrimmomaticSE: Started with arguments: -threads 1 -phred33 /home/hutlab_public/Tutorials/kneaddata/output/decompressed_boYAFi_p144C.fastq /home/hutlab_public/Tutorials/kneaddata/output/p144C_kneaddata.trimmed.fastq SLIDINGWINDOW:4:20 MINLEN:70
Input Reads: 75000 Surviving: 49907 (66.54%) Dropped: 25093 (33.46%)
TrimmomaticSE: Completed successfully
Each subsequent section will contain information about each step that is run in the KneadData software package (Trimmomatic, bowtie2/BMTagger, etc.).
```
We see all the commands executed (Trimmomatic, Bowtie2, BMtagger) and can copy these command and run them on the command-line for verification purposes. This information can also be very useful when any errors are encountered.

---
 
**4. Testing with FastQC**
==============
It's a good idea to take a look at the baseline QC statistics for a dataset prior to diving into any more invovled QC. This can give us an idea of the quality of our sequences, how much sequence we may stand to lose, and can influence the approach taken in downstream QC steps. Also, it is very insightful to run the FastQC after the QC to see the performance of the Kneaddata for a sample.  

#### Additional Requirements
- FastQC

#### Downloading FastQC
- Please click on the [link here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.9.zip) to get the command line compatible FastQC tool for your. 

#### Installing FastQC
- Unzip the downloaded **fastqc_v0.11.9.zip** using `unzip fastqc_v0.11.9.zip -d fastqc/`
- Change your directory to **fastqc** and either you can double click on FastQc icon to run the graphical interface or use Kneaddata to run FastQC using command line. 
- Run Command: 
  ```kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutputFastQC --fastqc Path/to/FastQC/fastqc --run-fastqc-start --run-fastqc-end```


#### Output of FastQC
![fastqc](https://huttenhower.sph.harvard.edu/wp-content/uploads/2020/05/Screen-Shot-2020-05-12-at-1.38.45-AM.png)

#### Additional optional Arguments
- `[--run-fastqc-start]`: Run fastqc at the beginning of the workflow
- `[--run-fastqc-end]`: Run fastqc at the end of the workflow
  
---

**5. Trimmomatic (Default)**
==============
Kneaddata will run Trimmomatic as a default as the first quality control step in the workflow. Please see the example above [(Single end and paired end reads)](https://github.com/biobakery/biobakery/wiki/kneaddata#single-end-reads-se) for running Kneaddata using `--input` samples being passed to Trimmomatic. 

Trimmomatic Option Example:
```
$ kneaddata --input input/demo.fastq --output kneaddataOutputTrimmomatic --reference-db input/demo_db --trimmomatic-options="LEADING:3" --trimmomatic-options="MINLEN:90"
```

Additional optional Flags
- `--max-memory MAX_MEMORY` [ DEFAULT : 500m ]
                        max amount of memory
                       
-  `--trimmomatic-options TRIMMOMATIC_OPTIONS` [ DEFAULT : SLIDINGWINDOW:4:20 MINLEN:50 ]
                        options for trimmomatic
                        
                       

**6. Contaminant removal** 
==============
Please note that we either use **Bowtie2** or **BMTagger** for contamination removal in the sequences. Both **BowTie2** and **BMTagger** is **NEVER USED** at the same time in KneadData.  

**6a. Bowtie2 (Default)**
==============

Kneaddata will run Bowtie2 as a default. Please see the example above [(Single end and paired end reads)](https://github.com/biobakery/biobakery/wiki/kneaddata#single-end-reads-se) for running Bowtie2 using `--reference-db` or `--db`. 

If you want to specify additional arguments for Bowtie2 using the `--bowtie2-options` flag, you will need to use the equals sign along with quotes. Add additional flags for each option.

Example: 
```
$ kneaddata --input input/demo.fastq --output kneaddataOutputBowtie2 --reference-db demo_db --bowtie2-options="--very-fast" --bowtie2-options="-p 2"
```
Here are the list of available options: 
- `--very-sesitive` (Default)
- `--very-fast`

#### Download Bowtie2 database:
It is recommended that you download the human (hg37_and_human_contamination) reference database (approx. size = 3.5 GB). However, this step is not required if you are using your own custom reference database or if you will not be running with a reference database.

This database is based on the Decoy Genome (http://www.cureffi.org/2013/02/01/the-decoy-genome/) and contaminants taken from “Human contamination in bacterial genomes has created thousands of spurious proteins” (Salzberg et. al. 2019)

$ `kneaddata_database --download human_genome bowtie2 $DIR`
When running this command, $DIR should be replaced with the full path to the directory you have selected to store the database.
If you are running with bmtagger instead of bowtie2, then download the bmtagger database instead of the bowtie2 database with the following command.

$ `kneaddata_database --download human_transcriptome bowtie2 $DIR`
The SILVA Ribosomal RNA reference database is also available for download (approx. size = 11 GB).

$ `kneaddata_database --download ribosomal_RNA bowtie2 $DIR`
The mouse (C57BL) reference database is also available for download (approx. size = 3 GB).

$ `kneaddata_database --download mouse_C57BL bowtie2 $DIR`


**6b. BMTagger (Optional)**
==============
Optionally, **BMTagger** can be used instead of **Bowtie2**.The executables for the required software packages should be installed in your $PATH. 

#### Single end mode with BMTagger example: 
```
$ kneaddata --input input/demo.fastq --reference-db input/demo_db --run-bmtagger
```

By default, this will create the same four files as running with bowtie2. The only differences are the contaminants file will have "bmtagger" in the name instead of "bowtie2" and the included $DATABASE name would differ.

#### Paired end mode with BMTagger example: 
```
$ kneaddata --input input/seq1.fastq --input intput/seq2.fastq -db input/demo_db --run-bmtagger --output kneaddataOutputBMTagger
```
#### Download the database:
`$ kneaddata_database --download human_genome bmtagger $DIR`
When running this command, $DIR should be replaced with the full path to the directory you have selected to store the database.
The human transcriptome (hg38) reference database is also available for download (approx. size = 254 MB).

**8. Tandem Repeats Finder(TRF) (Optional)**
==============
A tandem repeat in DNA is two or more adjacent, approximate copies of a pattern of nucleotides. Kneaddata used TRF to locate and remove tandem repeats in DNA sequences.
```
$ kneaddata --input input/demo.fastq -db input/demo_db --output kneaddataOutputTRF --run-trf
```

Additional flags: 
- `--trf TRF_PATH`   [ DEFAULT : $PATH ]      
    path to TRF            
-  `--match MATCH`   [ DEFAULT : 2 ]      
    matching weight                    
-  `--mismatch MISMATCH` [ DEFAULT : 7 ]  
    mismatching penalty                    
-  `--delta DELTA`     [ DEFAULT : 7 ]    
     indel penalty                   
-  `--pm PM`     [ DEFAULT : 80 ]          
     match probability                   
-  `--pi PI`    [ DEFAULT : 10 ]            
    indel probability                   
-  `--minscore MINSCORE`  [ DEFAULT : 50 ]
    minimum alignment score to report                    
-  `--maxperiod MAXPERIOD`  [ DEFAULT : 500 ]
    maximum period size to report
                       
**9. Example usage of other Kneaddata options**
==============
- **Quality Scores** 
  Example:
  ``` 
  kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutput --quality-scores {phred33}
  ```
  Other Options: 
    - ` --quality-scores {phred33,phred64}` [ DEFAULT : phred33 ]

- **Threads and Processed** 
  Example: 
  ``` 
  kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutput --threads 4 --processes 4}
  ```
  Other Options: 
    - ` --threads <1>`  [ Default : 1 ]
    - ` --processes <1>`  [ Default : 1 ]
    

