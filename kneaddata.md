**KneadData Tutorial** 
===================

[KneadData](http://huttenhower.sph.harvard.edu/kneaddata) is a tool designed to perform quality control on metagenomic sequencing data, especially data from microbiome experiments. This tool aims to perform principled in silico separation of bacterial reads from these "contaminant" reads, be they from the host, from bacterial 16S sequences, or other user-defined sources.

**[KneadData User Manual](https://github.com/biobakery/kneaddata) || [KneadData bioBakery Support Forum](https://forum.biobakery.org/c/Infrastructure-and-utilities/KneadData/8)**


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
- [**3. Testing with FastQC**](#3-testing-with-fastqc)  
- [**4. Trimmomatic (Default)**](#4-trimmomatic-default)
- [**5. Contaminant removal**](#5-contaminant-removal)
- [**5a. Bowtie2 (Default)**](#5a-bowtie2-default)
- [**5b. BMTagger (Optional)**](#5b-bmtagger-optional)  
- [**6. Tandem Repeats Finder(TRF) (Optional)**](#6-tandem-repeats-findertrf-optional)
- [**7. Example usage of other Kneaddata options**](#7-example-usage-of-other-kneaddata-options)

------------------------------------------------------------------------

**Overview**
============
![image](https://huttenhower.sph.harvard.edu/wp-content/uploads/2020/05/Untitled-Diagram.png)

------------------------------------------------------------------------

## Complete Option List ##

All options can be accessed with `$ kneaddata --help`.

```
usage: kneaddata [-h] [--version] [-v] -i INPUT -o OUTPUT_DIR
                 [-db REFERENCE_DB] [--bypass-trim]
                 [--output-prefix OUTPUT_PREFIX] [-t <1>] [-p <1>]
                 [-q {phred33,phred64}] [--run-bmtagger] [--run-trf]
                 [--run-fastqc-start] [--run-fastqc-end] [--store-temp-output]
                 [--cat-final-output]
                 [--log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}] [--log LOG]
                 [--trimmomatic TRIMMOMATIC_PATH] [--max-memory MAX_MEMORY]
                 [--trimmomatic-options TRIMMOMATIC_OPTIONS]
                 [--bowtie2 BOWTIE2_PATH] [--bowtie2-options BOWTIE2_OPTIONS]
                 [--bmtagger BMTAGGER_PATH] [--trf TRF_PATH] [--match MATCH]
                 [--mismatch MISMATCH] [--delta DELTA] [--pm PM] [--pi PI]
                 [--minscore MINSCORE] [--maxperiod MAXPERIOD]
                 [--fastqc FASTQC_PATH]

KneadData

optional arguments:
  -h, --help            show this help message and exit
  -v, --verbose         additional output is printed

global options:
  --version             show program's version number and exit
  -i INPUT, --input INPUT
                        input FASTQ file (add a second argument instance to run with paired input files)
  -o OUTPUT_DIR, --output OUTPUT_DIR
                        directory to write output files
  -db REFERENCE_DB, --reference-db REFERENCE_DB
                        location of reference database (additional arguments add databases)
  --bypass-trim         bypass the trim step
  --output-prefix OUTPUT_PREFIX
                        prefix for all output files
                        [ DEFAULT : $SAMPLE_kneaddata ]
  -t <1>, --threads <1>
                        number of threads
                        [ Default : 1 ]
  -p <1>, --processes <1>
                        number of processes
                        [ Default : 1 ]
  -q {phred33,phred64}, --quality-scores {phred33,phred64}
                        quality scores
                        [ DEFAULT : phred33 ]
  --run-bmtagger        run BMTagger instead of Bowtie2 to identify contaminant reads
  --run-trf             run TRF to remove tandem repeats
  --run-fastqc-start    run fastqc at the beginning of the workflow
  --run-fastqc-end      run fastqc at the end of the workflow
  --store-temp-output   store temp output files
                        [ DEFAULT : temp output files are removed ]
  --cat-final-output    concatenate all final output files
                        [ DEFAULT : final output is not concatenated ]
  --log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        level of log messages
                        [ DEFAULT : DEBUG ]
  --log LOG             log file
                        [ DEFAULT : $OUTPUT_DIR/$SAMPLE_kneaddata.log ]

trimmomatic arguments:
  --trimmomatic TRIMMOMATIC_PATH
                        path to trimmomatic
                        [ DEFAULT : $PATH ]
  --max-memory MAX_MEMORY
                        max amount of memory
                        [ DEFAULT : 500m ]
  --trimmomatic-options TRIMMOMATIC_OPTIONS
                        options for trimmomatic
                        [ DEFAULT : SLIDINGWINDOW:4:20 MINLEN:50 ]
                        MINLEN is set to 50 percent of total input read length

bowtie2 arguments:
  --bowtie2 BOWTIE2_PATH
                        path to bowtie2
                        [ DEFAULT : $PATH ]
  --bowtie2-options BOWTIE2_OPTIONS
                        options for bowtie2
                        [ DEFAULT : --very-sensitive ]

bmtagger arguments:
  --bmtagger BMTAGGER_PATH
                        path to BMTagger
                        [ DEFAULT : $PATH ]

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

fastqc arguments:
  --fastqc FASTQC_PATH  path to fastqc
                        [ DEFAULT : $PATH ]
```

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
As input, KneadData requires FASTQ files. Please [click here](https://github.com/biobakery/kneaddata/files/4703820/input.zip) to download the demo input files. 

**Step 2 - Unzip the directory :** 
Navigate to the **input.zip** directory and unzip using `$ unzip input.zip` command. 

**Step 3 - Installation and version check:**   
Please make sure that you have the latest version of KneadData installed before proceeding. 
`$ kneaddata --version`

**Step 4 - Run KneadData Demo:**  
KneadData supports both single end and paired end reads.

### 2a. Single End Reads (SE)
Example:  
```
$ kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --output kneaddataOutputSingleEnd
```  

**Description :** The above command takes three argument (--input, --reference-db, --output). Please note that all of the three arguments are required. 
**Output :** 
KneadData produces at mininimum four primary output files when running a single-ended dataset (this number will increase when dealing with a paired-end dataset).

| Output File Name                                                      | Description                                                                         |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| kneaddata_singleEnd_output/singleEnd_kneaddata.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2/BMTagger+ optional tools                   |
| kneaddata_singleEnd_output/singleEnd_kneaddata_singleEnd_db_bowtie2_contam.fastq | FASTQ file containing reads that were identified as contaminants from the database |
| kneaddata_singleEnd_output/singleEnd_kneaddata.log                          | Log file of the kneaddata run                                                       |
| kneaddata_singleEnd_output/singleEnd_kneaddata.trimmed.fastq                | This file has trimmed reads after running Trimmomatic                                                        |

#### 2b. Available databases: 
Kneaddata provides **human_genome, mouse_C57BL, human_transcriptome, ribosomal_RNA** databases by default.
Example: 
```
$ kneaddata_database
```
This will list all the available databases of either Bowtie2 or BMTagger available to Kneaddata by default. 


#### 2c. Kneaddata Count Table: 
The `kneaddata_count_table` command generate the summary report of all the fastq files in the output folder. 
Example:
```
$  kneaddata_read_count_table --input kneaddataOutputSingleEnd --output kneaddata_read_count_table.tsv
```

### 2d. Paired End Reads (PE)
Usage: 
``` 
$ kneaddata --input input/seq1.fastq --input input/seq2.fastq --reference-db input/demo_db --output kneaddataOutputPairedEnd 
```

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
| seq1_kneaddata_paired_1.fastq                           | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1                        |
| seq1_kneaddata_paired_2.fastq                           | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1                        |
| seq1_kneaddata_unmatched_1.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1 (only Mate 1 survived) |
| seq1_kneaddata_unmatched_2.fastq                        | Final output of KneadData after running Trimmomatic + Bowtie2 for seq1 (only Mate 2 survived) |

---
 
**3. Testing with FastQC**
==============
It's a good idea to take a look at the baseline QC statistics for a dataset prior to diving into any more invovled QC. This can give us an idea of the quality of our sequences, how much sequence we may stand to lose, and can influence the approach taken in downstream QC steps. Also, it is very insightful to run the FastQC after the QC to see the performance of the Kneaddata for a sample.  

#### Additional Requirements
- FastQC

#### Downloading FastQC
- Please click on the [link here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.9.zip) to get the command line compatible FastQC tool for your. 

#### Installing FastQC
- Unzip the downloaded **fastqc_v0.11.9.zip** using `unzip fastqc_v0.11.9.zip`
- Change your directory to **fastqc** and either you can double click on FastQc icon to run the graphical interface or use Kneaddata to run FastQC using command line. 
- Please make sure that the downloaded fastqc is executable. If you get **Permission Error**, 
  ```
  sudo chmod -R 777 FastQC
  ```
#### Running KneadData with FastQC
- Run Command: 
    ```
    kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --output kneaddataOutputFastQC --fastqc /usr/local/bin --run-fastqc-start
    ```


#### Output of FastQC
![fastqc](https://huttenhower.sph.harvard.edu/wp-content/uploads/2020/05/Screen-Shot-2020-05-12-at-1.38.45-AM.png)

#### Additional optional Arguments
- `[--run-fastqc-start]`: Run fastqc at the beginning of the workflow
- `[--run-fastqc-end]`: Run fastqc at the end of the workflow
  
---

**4. Trimmomatic (Default)**
==============
Kneaddata will run Trimmomatic as a default as the first quality control step in the workflow. Please see the example above [(Single end and paired end reads)](https://github.com/biobakery/biobakery/wiki/kneaddata#single-end-reads-se) for running Kneaddata using `--input` samples being passed to Trimmomatic. 


#### Default Parameters: 
- `--max-memory MAX_MEMORY` [ DEFAULT : 500m ]
- `--trimmomatic-options TRIMMOMATIC_OPTIONS` [ DEFAULT : SLIDINGWINDOW:4:20 MINLEN:50 ]

Trimmomatic Option Example:
```
$ kneaddata --input input/singleEnd.fastq --output kneaddataOutputTrimmomatic --reference-db input/demo_db --trimmomatic-options="LEADING:3" --trimmomatic-options="MINLEN:90"
```


                        
                       

**5. Contaminant removal** 
==============
Please note that we either use **Bowtie2** or **BMTagger** for contamination removal in the sequences. Both **BowTie2** and **BMTagger** is **NEVER USED** at the same time in KneadData.  

**5a. Bowtie2 (Default)**
==============

Kneaddata will run Bowtie2 as a default. Please see the example above [(Single end and paired end reads)](https://github.com/biobakery/biobakery/wiki/kneaddata#single-end-reads-se) for running Bowtie2 using `--reference-db` or `--db`. 

If you want to specify additional arguments for Bowtie2 using the `--bowtie2-options` flag, you will need to use the equals sign along with quotes. Add additional flags for each option.

#### Default Parameters: 
- `--very-sesitive` (Default)

Example: 
```
$ kneaddata --input input/singleEnd.fastq --output kneaddataOutputBowtie2 --reference-db demo_db --bowtie2-options="--very-fast" --bowtie2-options="-p 2"
```




**5b. BMTagger (Optional)**
==============
Optionally, **BMTagger** can be used instead of **Bowtie2**.The executables for the required software packages should be installed in your $PATH. 

#### Single end mode with BMTagger example: 
```
$ kneaddata --input input/singleEnd.fastq --reference-db input/demo_db --run-bmtagger
```

By default, this will create the same four files as running with bowtie2. The only differences are the contaminants file will have "bmtagger" in the name instead of "bowtie2" and the included $DATABASE name would differ.

#### Paired end mode with BMTagger example: 
```
$ kneaddata --input input/seq1.fastq --input intput/seq2.fastq -db input/demo_db --run-bmtagger --output kneaddataOutputBMTagger
```


**7. Tandem Repeats Finder(TRF) (Optional)**
==============
A tandem repeat in DNA is two or more adjacent, approximate copies of a pattern of nucleotides. Kneaddata used TRF to locate and remove tandem repeats in DNA sequences.
```
$ kneaddata --input input/singleEnd.fastq -db input/demo_db --output kneaddataOutputTRF --run-trf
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
                       
**8. Example usage of other Kneaddata options**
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
    

