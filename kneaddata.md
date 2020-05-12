**KneadData Tutorial** 
===================

[KneadData](http://huttenhower.sph.harvard.edu/kneaddata) is a tool designed to perform quality control on metagenomic sequencing data, especially data from microbiome experiments. This tool aims to perform principled in silico separation of bacterial reads from these "contaminant" reads, be they from the host, from bacterial 16S sequences, or other user-defined sources.

**[KneadData User Manual](https://github.com/biobakery/kneaddata) || [KneadData bioBakery Support Forum](https://forum.biobakery.org/c/Infrastructure-and-utilities/KneadData/8)**

Please report any issues on the [KneadData Issues page](https://github.com/biobakery/kneaddata/issues).

------------------------------------------------------------------------

**Overview**
============
![image](https://huttenhower.sph.harvard.edu/wp-content/uploads/2020/05/Screen-Shot-2020-05-12-at-1.37.15-AM.png)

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
As input, KneadData requires FASTQ files. Please [click here](https://github.com/biobakery/kneaddata/files/4611421/input.zip) to download the demo input files. 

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
$ kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutput
```  

**Description :** The above command takes three argument (--input, --reference-db, --output). Please note that all of the three arguments are required. 
**Output :** 
KneadData produces at mininimum four primary output files when running a single-ended dataset (this number will increase when dealing with a paired-end dataset).

| Output File Name                                                      | Description                                                                         |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| kneaddata_demo_output/demo_kneaddata.fastq                        | This file includes reads that were not in the reference database.                   |
| kneaddata_demo_output/demo_kneaddata_demo_db_bowtie2_contam.fastq | FASTQ file containing reads that were identified as contaminants from the database. |
| kneaddata_demo_output/demo_kneaddata.log                          | Log file of the kneaddata run                                                       |
| kneaddata_demo_output/demo_kneaddata.trimmed.fastq                | This file has trimmed reads.                                                        |

### Paired End Reads (PE)
Usage: 
``` 
$ kneaddata --input input/seq1.fastq --input input/seq2.fastq --reference-db input/demo_db --output kneaddataOutput 
```

Output: 
| Output File Name                                            | Description                                                                         |
|---------------------------------------------------------|-------------------------------------------------------------------------------------|
| seq1_kneaddata.log                                      | Log file of the kneaddata run                                                       |
| seq1_kneaddata.trimmed.1.fastq                          | This file has trimmed reads as a output of Paired Ends run in Trimmomatic           |
| seq1_kneaddata.trimmed.2.fastq                          | This file has trimmed reads as a output of Paired Ends run in Trimmomatic           |
| kneaddata_demo_output/demo_kneaddata.trimmed.fastq      | This file has trimmed reads.                                                        |
| seq1_kneaddata.trimmed.single.1.fastq                   | This file has trimmed reads as a output of Single Ends run in Trimmomatic           |
| seq1_kneaddata.trimmed.single.2.fastq                   | This file has trimmed reads as a output of Single Ends run in Trimmomatic           |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_1.fastq    | FASTQ file containing reads that were identified as contaminants from the database. |
| seq1_kneaddata_demo_db_bowtie2_paired_contam_2.fastq    | FASTQ file containing reads that were identified as contaminants from the database. |
| seq1_kneaddata_demo_db_bowtie2_unmatched_1_contam.fastq | FASTQ file containing reads for which no match were found in the database.          |
| seq1_kneaddata_demo_db_bowtie2_unmatched_2_contam.fastq | FASTQ file containing reads for which no match were found in the database.          |
| seq1_kneaddata_paired_1.fastq                           | This file includes reads that were not in the reference database.                   |
| seq1_kneaddata_paired_2.fastq                           | This file includes reads that were not in the reference database.                   |
| seq1_kneaddata_unmatched_1.fastq                        | This file includes reads that did not match the database.                           |
| seq1_kneaddata_unmatched_2.fastq                        | This file includes reads that did not match the database.                           |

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
  ```kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutput     --fastqc Path/to/FastQC/fastqc```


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
$ kneaddata --input input/demo.fastq --output kneaddata_output --reference-db input/demo_db --trimmomatic-options="LEADING:3" --trimmomatic-options="TRAILING:3"
```

Additional optional Flags
- `--max-memory MAX_MEMORY` [ DEFAULT : 500m ]
                        max amount of memory
                       
-  `--trimmomatic-options TRIMMOMATIC_OPTIONS` [ DEFAULT : SLIDINGWINDOW:4:20 MINLEN:50 ]
                        options for trimmomatic
                        
                       


**6. Bowtie2 (Default)**
==============

Kneaddata will run Bowtie2 as a default. Please see the example above [(Single end and paired end reads)](https://github.com/biobakery/biobakery/wiki/kneaddata#single-end-reads-se) for running Bowtie2 using `--reference-db` or `--db`. 

If you want to specify additional arguments for Bowtie2 using the `--bowtie2-options` flag, you will need to use the equals sign along with quotes. Add additional flags for each option.

Example: 
```
$ kneaddata --input input/demo.fastq --output kneaddata_output --reference-db demo_db --bowtie2-options="--very-fast" --bowtie2-options="-p 2"
```
Here are the list of available options: 
- `--very-sesitive` (Default)
- `--very-fast`
- `-p 2`

**7. BMTagger (Optional)**
==============
Optionally, **BMTagger** can be used instead of **Bowtie2**.The executables for the required software packages should be installed in your $PATH. 

#### Single end mode with BMTagger example: 
```
$ kneaddata --input input/demo.fastq --reference-db input/demo_db --run-bmtagger
```

By default, this will create the same four files as running with bowtie2. The only differences are the contaminants file will have "bmtagger" in the name instead of "bowtie2" and the included $DATABASE name would differ.

#### Paired end mode with BMTagger example: 
```
$ kneaddata --input input/seq1.fastq --input intput/seq2.fastq -db input/demo_db --run-bmtagger --output kneaddata_output
```

**8. Tandem Repeats Finder(TRF) (Optional)**
==============
A tandem repeat in DNA is two or more adjacent, approximate copies of a pattern of nucleotides. Kneaddata used TRF to locate and remove tandem repeats in DNA sequences.
```
$ kneaddata --input input/seq1.fastq --input intput/seq2.fastq -db input/demo_db --output kneaddata_output --run-trf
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
