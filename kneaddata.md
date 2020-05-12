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

#### Single End Reads (SE)
Usage:  
```
$ kneaddata --input input/demo.fastq --reference-db input/demo_db --output kneaddataOutput
```  

**Output :** 
KneadData produces at mininimum four primary output files when running a single-ended dataset (this number will increase when dealing with a paired-end dataset).

| Output File Name                                                      | Description                                                                         |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| kneaddata_demo_output/demo_kneaddata.fastq                        | This file includes reads that were not in the reference database.                   |
| kneaddata_demo_output/demo_kneaddata_demo_db_bowtie2_contam.fastq | FASTQ file containing reads that were identified as contaminants from the database. |
| kneaddata_demo_output/demo_kneaddata.log                          | Log file of the kneaddata run                                                       |
| kneaddata_demo_output/demo_kneaddata.trimmed.fastq                | This file has trimmed reads.                                                        |

#### Paired End Reads (PE)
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

**3. Testing with FastQC**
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
- [--run-fastqc-start]: Run fastqc at the beginning of the workflow
- [--run-fastqc-end]: Run fastqc at the end of the workflow

