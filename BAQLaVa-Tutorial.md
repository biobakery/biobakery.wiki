**BAQLaVa Tutorial**
===================

BAQLaVa, Bioinformatic Application of Quantification and Labeling of Viral Taxonomy, is a tool designed to perform viral community profiling on metagenomic, metatranscriptomic, or metavirome sequencing data, especially data from microbiome experiments. BAQLaVa can identify all viruses recognized by the International Committee on Taxonomy of Viruses (ICTV), as well as many novel viruses as captured and released in the [Gut Virome Database](https://doi.org/10.1016/j.chom.2020.08.003), [RNA Viruses in Metatranscriptomes (RVMT) database](https://doi.org/10.1016/j.cell.2022.08.023), and [Benler et al 2021](https://doi.org/10.1186/s40168-021-01017-w), 

### NOTE: This tutorial corresponds to BAQLaVa v0.2
------------------------------------------------------------------------

Table of contents
============
- [**Overview**](#overview)    
- [**Install**](#install)  
    * [Install from source](#install-from-source)  
- [**Running BAQLaVa**](#running-baqlava) 
- [**Module 1: Metagenomic Sample**](#module-1-metagenomic-sample) 
- [**Module 2: Metatranscriptomic Sample**](#module-2-metatranscriptomic-sample) 
- [**Module 3: Community Analysis**](#module-3-community-analysis) 

**Overview**
============

![baqlava v0 2 overviewfig](https://github.com/biobakery/biobakery/assets/64109894/52a831e9-0128-42ac-8297-24ee7b017d5b)


**Install**
==============

To download BAQLaVa V0.2, clone the repository:

     git clone https://github.com/biobakery/baqlava.git

Next, load the required hutlab modules and install BAQLaVa in the desired location: 

     hutlab load centos7/python3/anadama2/0.10.0-devel
     hutlab load centos7/python3/humann3/3.7-devel
     python3 <DIR>/setup.py install --user
 

**Running BAQLaVa**
=======================

BAQLaVa simply requires a single input fasta or fastq file and a directory location to save outputs. If using paired sequencing samples, cat forward and reverse reads together into one input file for BAQLaVa to ensure a single output viral profile per sample.
For the first BAQLaVa run (this will also test the installation) we can run: 

     baqlava -i examples/BAQLaVa.V0.2.demo.fq -o demo_output/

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

BAQLaVa is built with the functionality of HUMAnN, so we see HUMAnN outputs BAQLaVa.V0.2.demo_genefamilies.tsv, BAQLaVa.V0.2.demo_pathabundance.tsv, and BAQLaVa.V0.2.demo_pathcoverage.tsv. The BAQLaVa output we care about is BAQLaVa.V0.2.demo_BAQLaVa_profile.tsv.

     anadama.log			       
     BAQLaVa.V0.2.demo_genefamilies.tsv  
     BAQLaVa.V0.2.demo_pathabundance.tsv
     BAQLaVa.V0.2.demo_BAQLaVa_profile.tsv  
     BAQLaVa.V0.2.demo_humann_temp	   
     BAQLaVa.V0.2.demo_pathcoverage.tsv

Let's look at BAQLaVa.V0.2.demo_BAQLaVa_profile.tsv:

     head BAQLaVa.V0.2.demo_BAQLaVa_profile.tsv




**Module 1: Metagenomic Sample**
=======================

**Module 2: Metatranscriptomic Sample**
=======================

**Module 3: Community Analysis**
=======================



