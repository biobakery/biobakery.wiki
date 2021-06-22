**bioBakery Workflows Tutorial**
================================

[bioBakery
workflows](https://github.com/biobakery/biobakery_workflows) is a
collection of workflows and tasks for executing common microbial
community analyses using standardized, validated tools and parameters.
Quality control and statistical summary reports are automatically
generated for most data types, which include 16S amplicons, metagenomes,
and metatranscriptomes.

------------------------------------------------------------------------

Table of Contents

- [**Overview**](#overview)
- [**1. Setup**](#1-setup)
  * [**1.1 Requirements**](#11-requirements)
  * [**1.2 Installation**](#12-installation)
    + [**1.2.1 Install with Conda**](#121-install-with-conda)
    + [**1.2.2 Install with Docker**](#122-install-with-docker)
    + [**1.2.3 Install with pip**](#123-install-with-pip)
    + [**1.2.4 Install dependencies with licenses**](#124-install-dependencies-with-licenses)
    + [**1.2.5 Install databases**](#125-install-databases)
- [**2. Metagenome profiling**](#2-metagenome-profiling)
  * [**2.1 Input files**](#21-input-files)
  * [**2.2 Run the workflow**](#22-run-the-workflow)
    + [**2.2.1 Scaling up**](#221-scaling-up)
    + [**2.2.2 Expected run time**](#222-expected-run-time)
    + [**2.2.3 Standard output**](#223-standard-output)
  * [**2.3 Output files**](#23-output-files)
    + [**2.3.1 Quality control data**](#231-quality-control-data)
    + [**2.3.2 Taxonomic profiling data**](#232-taxonomic-profiling-data)
    + [**2.3.3 Functional profiling data**](#233-functional-profiling-data)
    + [**2.3.4 Strain profiling data**](#234-strain-profiling-data)
    + [**2.3.5 Log file**](#235-log-file)
- [**3. 16S profiling**](#3-16s-profiling)
  * [**3.1 Input files**](#31-input-files)
  * [**3.2 Run the workflow**](#32-run-the-workflow)
    + [**3.2.1 Expected run time**](#321-expected-run-time)
  * [**3.3 UPARSE output files**](#33-uparse-output-files)
    + [**3.3.1 Quality control data**](#331-quality-control-data)
    + [**3.3.2 OTU mapping data**](#332-otu-mapping-data)
    + [**3.3.3 Taxonomic profiling data**](#333-taxonomic-profiling-data)
    + [**3.3.4 Phylogenetic tree**](#334-phylogenetic-tree)
    + [**3.3.5 Functional profiling data**](#335-functional-profiling-data)
  * [**3.4 DADA2 output files**](#34-dada2-output-files)
    + [**3.4.1 Quality control data**](#341-quality-control-data)
    + [**3.4.2 Taxonomic profiling data**](#342-taxonomic-profiling-data)
    + [**3.4.3 Phylogenetic tree**](#343-phylogenetic-tree)
    + [**3.4.4 RDS files**](#344-rds-files)
- [**4. Visualization workflows**](#4-visualization-workflows)
  * [**4.1 Input files**](#41-input-files)
  * [**4.2 Vis workflow**](#42-vis-workflow)
    + [**4.2.1 Run the workflow**](#421-run-the-workflow)
    + [**4.2.2 Output files**](#422-output-files)
  * [**4.3 Stats workflow**](#43-stats-workflow)
    + [**4.3.1 Run the workflow**](#431-run-the-workflow)
    + [**4.3.2 Output files**](#432-output-files)


------------------------------------------------------------------------

**Overview**
------------

![image](https://github.com/biobakery/biobakery/blob/master/images/314165127-biobakery_workflow_overview.png)

------------------------------------------------------------------------

## **1. Setup**
------------

### **1.1 Requirements**

All of the core requirements for bioBakery workflows (including
AnADAMA2) are automatically installed when installing bioBakery
workflows. Depending on the workflows to be run additional software is
required. For this tutorial, we will be running the whole metagenome
shotgun workflow. It requires the following software.

1.  [Kneaddata](https://github.com/biobakery/kneaddata) (v0.6.1+)
2.  [MetaPhlAn](https://github.com/biobakery/MetaPhlAn)
3.  [HUMAnN](https://github.com/biobakery/humann)
4.  [StrainPhlAn](http://segatalab.cibio.unitn.it/tools/strainphlan/)

### **1.2 Installation**

bioBakery workflows can be installed with Conda, Docker, or pip.

**Please note, if you are using bioBakery (Vagrant VM or Google Cloud)
you do not need to install bioBakery workflows because the tool and its
dependencies are already installed.**

#### **1.2.1 Install with Conda**

bioBakery workflows can be installed using
[Conda](https://docs.conda.io/en/latest/). This will install almost all
of the dependencies for all workflows (ie Kneaddata, MetaPhlan, etc.)
excluding those dependencies that have licenses.

To install with conda:

    $ conda install -c biobakery workflows
    * Before installing the workflows with conda, make sure to configure your channels so biobakery is at the top of the list.

#### **1.2.2 Install with Docker**

bioBakery workflows can be run from a pre-built Docker image. This
option is best if you are running in a computing environment where a
container platform like [Docker](https://www.docker.com/) is installed
or if you have the elevated permissions required to install Docker or a
similar tool. The image will include all dependencies for all workflows
(ie Kneaddata, MetaPhlan, etc.) excluding those dependencies that have
licenses.

To install and run with Docker:

    $ docker run -it biobakery/workflows bash

#### **1.2.3 Install with pip**

bioBakery workflows can be installed with
[pip](https://pypi.python.org/pypi/pip). This will only install the core
software and dependencies. It will not install the dependencies for the
workflows. Refer to the bioBakery workflows user manual on how to
install the dependencies for each workflow.

To install with pip:

    $ pip install biobakery_workflows

To install the core wmgx dependencies for the tutorial (minus strainphlan), first please ensure that python3, python3-dev, gcc, and gcc-c++ are installed.

To install the core wmgx dependencies running biobakery workflows for version 3:

    # installing kneaddata and humann from source to also install dependencies
    $ pip install kneaddata --no-binary :all:
    $ pip install humann --no-binary :all:

    # install metaphlan and databases (set nproc to total cores to use to build database)
    $ pip install metaphlan
    $ metaphlan --install --nproc 4

If running biobakery workflows with version 2 of HUMAnN and MetaPhlAn, replace `humann` with `humann2` in the command above and manually install MetaPhlAn from source following the instructions in the tools readme as MetaPhlAn is only available from PyPI starting with version 3. 

#### **1.2.4 Install dependencies with licenses**

The 16S workflow optionally depends on usearch which requires a license.
Obtain a license for [usearch](http://www.drive5.com/usearch/) and
install it manually if you will be running the 16S workflow.

#### **1.2.5 Install databases**

All of the data processing workflows require large databases. Due to
their size, they are not installed with the Conda, Docker, or VM images.
A demo set of databases will be used with this tutorial to reduce the
run time.

To install the demo shotgun databases:

    $ biobakery_workflows_databases --install wmgx_demo 

To install the full shotgun databases:

    $ biobakery_workflows_databases --install wmgx

To install the full 16S databases:

    $ biobakery_workflows_databases --install 16S

## **2. Metagenome profiling**
---------------------------

Raw metagenome shotgun sequencing reads can be processed through the
workflow with a single command. The workflow will run quality control,
taxonomic profiling, functional profiling, strain profiling, and
optionally assembly for the full set of samples.

![image](https://github.com/biobakery/biobakery/blob/master/images/3637597813-wms_workflow.jpg)

The raw files can be single or paired-end and can be formatted as FASTA
or FASTQ. They can also be compressed with `gzip`. By default `fastq.gz`
files are expected. If paired-end, the default pair identifier is ".R1".
To change the default for these parameters use the options
"`--pair-identifier <R1>`" and "`--input-extension <fasta>`".

### **2.1 Input files**

For this tutorial, we will be using a set of sub-sampled files to reduce
run time. These files were generated using reads obtained from a set of
six healthy and diseased samples ([Alterations of the human gut
microbiome in liver cirrhosis. Nature. 2014 Sep
4;513(7516):59-64.](http://www.ncbi.nlm.nih.gov/pubmed/25079328))

-   [HD32R1\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/HD32R1_subsample.fastq.gz)
-   [HD42R4\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/HD42R4_subsample.fastq.gz)
-   [HD48R4\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/HD48R4_subsample.fastq.gz)
-   [LD96R2\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/LD96R2_subsample.fastq.gz)
-   [LV16R4\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/LV16R4_subsample.fastq.gz)
-   [LV20R4\_subsample.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/input/LV20R4_subsample.fastq.gz)

Download all of the files to run the full tutorial. If you have limited
time, only download one or two files. Place these files in a folder
named `input` in your current working directory.

> NOTE: These files are located in the `Tutorials/workflows/input`
> directory of the bioBakery image. To work with them there, from the
> home directory, type `cd Tutorials/workflows`.

The sample names from the input files are used to differentiate tasks
that are run for all samples along with their corresponding output
files. For example, the sample name for input file
`HD42R4_subsample.fastq.gz` is `HD42R4_subsample`. The name for the task
to run MetaPhlAn on this input file is named
`metaphlan____HD42R4_subsample` and the output files generated from
MetaPhlAn for this input file are named `HD42R4_subsample_bowtie2.sam`
and `HD42R4_subsample_taxonomic_profile.tsv`.

### **2.2 Run the workflow**

Run the following command to start the workflow:

    $ biobakery_workflows wmgx --input input --output output_data --bypass-strain-profiling

All input files are located in the folder `input` and all output files
will be written to the folder `output_data`.

The option to bypass strain profiling reduces the run time. If you have
more time or cores to use to run the tutorial, see the sections that
follow on different workflow options.

#### **2.2.1 Scaling up**

By default, the workflow will run a single task at a time and each task
will be allowed a single core. If you have multiple cores or a grid
computing environment, add the following options to your workflow to
speed up the run.

-   Add the option `--local-jobs 6` to run at most six tasks at once
    locally.
-   Add the option `--threads 2` to give each task two cores.
-   If you are running in an environment where grid computing is
    available (using a SLURM or SGE system), add the option
    `--grid-jobs 6 --threads 8` to run at most six grid jobs at once
    each with eight cores.

#### **2.2.2 Expected run time**

The run time will vary depending on the number of input files and the
workflow options. All run time estimates are based on the use of a
single core.

-   Run a single sample

       -   **5 minutes**: Run bypassing the strain profiling steps
            (option `--bypass-strain-profiling`)
       -   **15 minutes**: Run the full workflow.

-   Run all six samples

       -   **30 minutes**: Run bypassing the strain profiling steps
            (option `--bypass-strain-profiling`)
       -   **60 minutes**: Run the full workflow.

When running the subsampled files with strain profiling it is
recommended to add the option
`--strain-profiling-options="--marker_in_clade 0.01"`. This will allow
for strains to be identified with lower numbers of markers than the
default to account for the subsampled file size.

> NOTE: Putting all of this information together, if you want to get the
> most out of a demo run and have the time to wait for it, use the
> command
> `biobakery_workflows wmgx --input input --output output_data --strain-profiling-options="--marker_in_clade 0.01"`

#### **2.2.3 Standard output**

Running the workflow on a single sample, the output to your terminal
will look something like the following:

    (Jul 18 13:53:24) [ 0/21 -   0.00%] **Ready    ** Task  0: kneaddata____HD42R4_subsample
    (Jul 18 13:53:24) [ 0/21 -   0.00%] **Started  ** Task  0: kneaddata____HD42R4_subsample
    (Jul 18 13:53:26) [ 1/21 -   4.76%] **Completed** Task  0: kneaddata____HD42R4_subsample
    (Jul 18 13:53:26) [ 1/21 -   4.76%] **Ready    ** Task  3: kneaddata_read_count_table
    (Jul 18 13:53:26) [ 1/21 -   4.76%] **Started  ** Task  3: kneaddata_read_count_table
    (Jul 18 13:53:26) [ 2/21 -   9.52%] **Completed** Task  3: kneaddata_read_count_table
    (Jul 18 13:53:26) [ 2/21 -   9.52%] **Ready    ** Task  4: metaphlan____HD42R4_subsample
    (Jul 18 13:53:26) [ 2/21 -   9.52%] **Started  ** Task  4: metaphlan____HD42R4_subsample
    (Jul 18 13:54:18) [ 3/21 -  14.29%] **Completed** Task  4: metaphlan____HD42R4_subsample
    (Jul 18 13:54:18) [ 3/21 -  14.29%] **Ready    ** Task  8: humann____HD42R4_subsample
    (Jul 18 13:54:18) [ 3/21 -  14.29%] **Started  ** Task  8: humann____HD42R4_subsample
    (Jul 18 13:58:39) [ 4/21 -  19.05%] **Completed** Task  8: humann____HD42R4_subsample
    (Jul 18 13:58:39) [ 4/21 -  19.05%] **Ready    ** Task 10: humann_count_alignments_species
    (Jul 18 13:58:39) [ 4/21 -  19.05%] **Started  ** Task 10: humann_count_alignments_species
    (Jul 18 13:58:39) [ 5/21 -  23.81%] **Completed** Task 10: humann_count_alignments_species
    (Jul 18 13:58:39) [ 5/21 -  23.81%] **Ready    ** Task 11: humann_regroup_UniRef2EC____HD42R4_subsample
    (Jul 18 13:58:39) [ 5/21 -  23.81%] **Started  ** Task 11: humann_regroup_UniRef2EC____HD42R4_subsample
    (Jul 18 13:58:40) [ 6/21 -  28.57%] **Completed** Task 11: humann_regroup_UniRef2EC____HD42R4_subsample
    (Jul 18 13:58:40) [ 6/21 -  28.57%] **Ready    ** Task 16: humann_renorm_ecs_relab____HD42R4_subsample
    (Jul 18 13:58:40) [ 6/21 -  28.57%] **Started  ** Task 16: humann_renorm_ecs_relab____HD42R4_subsample
    (Jul 18 13:58:40) [ 7/21 -  33.33%] **Completed** Task 16: humann_renorm_ecs_relab____HD42R4_subsample
    (Jul 18 13:58:40) [ 7/21 -  33.33%] **Ready    ** Task 19: humann_join_tables_ecs_relab
    (Jul 18 13:58:40) [ 7/21 -  33.33%] **Started  ** Task 19: humann_join_tables_ecs_relab
    (Jul 18 13:58:40) [ 8/21 -  38.10%] **Completed** Task 19: humann_join_tables_ecs_relab
    (Jul 18 13:58:40) [ 8/21 -  38.10%] **Ready    ** Task 22: humann_count_features_ecs
    (Jul 18 13:58:40) [ 8/21 -  38.10%] **Started  ** Task 22: humann_count_features_ecs
    (Jul 18 13:58:41) [ 9/21 -  42.86%] **Completed** Task 22: humann_count_features_ecs
    (Jul 18 13:58:41) [ 9/21 -  42.86%] **Ready    ** Task 13: humann_join_tables_ecs
    (Jul 18 13:58:41) [ 9/21 -  42.86%] **Started  ** Task 13: humann_join_tables_ecs
    (Jul 18 13:58:41) [10/21 -  47.62%] **Completed** Task 13: humann_join_tables_ecs
    (Jul 18 13:58:41) [10/21 -  47.62%] **Ready    ** Task 12: humann_join_tables_genefamilies
    (Jul 18 13:58:41) [10/21 -  47.62%] **Started  ** Task 12: humann_join_tables_genefamilies
    (Jul 18 13:58:41) [11/21 -  52.38%] **Completed** Task 12: humann_join_tables_genefamilies
    (Jul 18 13:58:41) [11/21 -  52.38%] **Ready    ** Task 14: humann_join_tables_pathabundance
    (Jul 18 13:58:41) [11/21 -  52.38%] **Started  ** Task 14: humann_join_tables_pathabundance
    (Jul 18 13:58:41) [12/21 -  57.14%] **Completed** Task 14: humann_join_tables_pathabundance
    (Jul 18 13:58:41) [12/21 -  57.14%] **Ready    ** Task 15: humann_renorm_genes_relab____HD42R4_subsample
    (Jul 18 13:58:41) [12/21 -  57.14%] **Started  ** Task 15: humann_renorm_genes_relab____HD42R4_subsample
    (Jul 18 13:58:41) [13/21 -  61.90%] **Completed** Task 15: humann_renorm_genes_relab____HD42R4_subsample
    (Jul 18 13:58:41) [13/21 -  61.90%] **Ready    ** Task 18: humann_join_tables_genes_relab
    (Jul 18 13:58:41) [13/21 -  61.90%] **Started  ** Task 18: humann_join_tables_genes_relab
    (Jul 18 13:58:42) [14/21 -  66.67%] **Completed** Task 18: humann_join_tables_genes_relab
    (Jul 18 13:58:42) [14/21 -  66.67%] **Ready    ** Task 21: humann_count_features_genes
    (Jul 18 13:58:42) [14/21 -  66.67%] **Started  ** Task 21: humann_count_features_genes
    (Jul 18 13:58:42) [15/21 -  71.43%] **Completed** Task 21: humann_count_features_genes
    (Jul 18 13:58:42) [15/21 -  71.43%] **Ready    ** Task 17: humann_renorm_pathways_relab____HD42R4_subsample
    (Jul 18 13:58:42) [15/21 -  71.43%] **Started  ** Task 17: humann_renorm_pathways_relab____HD42R4_subsample
    (Jul 18 13:58:42) [16/21 -  76.19%] **Completed** Task 17: humann_renorm_pathways_relab____HD42R4_subsample
    (Jul 18 13:58:42) [16/21 -  76.19%] **Ready    ** Task 20: humann_join_tables_pathways_relab
    (Jul 18 13:58:42) [16/21 -  76.19%] **Started  ** Task 20: humann_join_tables_pathways_relab
    (Jul 18 13:58:42) [17/21 -  80.95%] **Completed** Task 20: humann_join_tables_pathways_relab
    (Jul 18 13:58:42) [17/21 -  80.95%] **Ready    ** Task 23: humann_count_features_pathways
    (Jul 18 13:58:42) [17/21 -  80.95%] **Started  ** Task 23: humann_count_features_pathways
    (Jul 18 13:58:42) [18/21 -  85.71%] **Completed** Task 23: humann_count_features_pathways
    (Jul 18 13:58:42) [18/21 -  85.71%] **Ready    ** Task 24: humann_merge_feature_counts
    (Jul 18 13:58:42) [18/21 -  85.71%] **Started  ** Task 24: humann_merge_feature_counts
    (Jul 18 13:58:42) [19/21 -  90.48%] **Completed** Task 24: humann_merge_feature_counts
    (Jul 18 13:58:42) [19/21 -  90.48%] **Ready    ** Task  6: metaphlan_join_taxonomic_profiles
    (Jul 18 13:58:42) [19/21 -  90.48%] **Started  ** Task  6: metaphlan_join_taxonomic_profiles
    (Jul 18 13:58:43) [20/21 -  95.24%] **Completed** Task  6: metaphlan_join_taxonomic_profiles
    (Jul 18 13:58:43) [20/21 -  95.24%] **Ready    ** Task  7: metaphlan_count_species
    (Jul 18 13:58:43) [20/21 -  95.24%] **Started  ** Task  7: metaphlan_count_species
    (Jul 18 13:58:43) [21/21 - 100.00%] **Completed** Task  7: metaphlan_count_species
    Run Finished

The output contains the following information.

-   Column 1: `(Jul 18 13:58:42)` : This is the time stamp for the
    status message.
-   Column 2: `[19/21 -  90.48%]` : This is the status of the workflow.
    The first number is the total tasks completed. The second number is
    the total number of tasks in the workflow. The last number is the
    percent of tasks completed.
-   Column 3: `**Started  **` : This is the current status for the task.
    Tasks that are ready have all dependencies available and are waiting
    for computing resources. Tasks that have started are beginning to
    run locally. Tasks that are completed have finished executing.
-   Column 4: `Task  6` : This is the task number associated with the
    status.
-   Column 5: `metaphlan_join_taxonomic_profiles` : This is the name of
    the task. Tasks that are specific to a sample will include the
    sample name at the end of the task name.

A line will be written to standard output anytime a task changes status.
When running on the grid, task status will be polled at minute intervals
to track job progress in standard output.

All text written to standard output will also be written to the log.

### **2.3 Output files**

All output files will be located in the output folder specified with
`--output <folder>` when running the workflow. If you used the same
command as included above, the output folder will be named
`output_data`.

-   Workflow output (\~155MB):
    [output\_data.tar.gz](http://huttenhower.sph.harvard.edu/biobakery_demo/biobakery_workflows/output_data.tar.gz)
    (does not include intermediate HUMAnN2 files (\~2.5GB))
-   Workflow output reduced (\~2M):
    [output\_data\_reduced.tar.gz](http://huttenhower.sph.harvard.edu/biobakery_demo/biobakery_workflows/output_data_reduced.tar.gz)
    (does not include any large intermediate files)

Run the command to list the contents of the output folder to see four
sub-folders along with the workflow log.

    $ ls output_data/
    anadama.log
    humann
    metaphlan
    kneaddata
    strainphlan

Each folder contains data files generated by the corresponding tool. The
`main` sub-folders for each tool contain the core outputs from running
each tool on all samples.

#### **2.3.1 Quality control data**

[Kneaddata](http://huttenhower.sph.harvard.edu/kneaddata) is used for
quality control. For more information on Kneaddata, see the [Kneaddata
user manual](https://github.com/biobakery/kneaddata).

The `kneaddata/main` folder contains all of the main outputs from
running Kneaddata on all samples. The files named
`kneaddata/main/sample_name.fastq`, for example
`kneaddata/main/HD42R4_subsample.fastq` from this tutorial, are the
reads for a specific sample that have passed quality control. These are
the reads that are used for the next steps in the workflow. For more
information on the core output files, see the [Kneaddata user
manual](https://github.com/biobakery/kneaddata).

    $ ls output_data/kneaddata/main/
    HD42R4_subsample.fastq
    HD42R4_subsample_Homo_sapiens_demo_bowtie2_contam.fastq
    HD42R4_subsample.log
    HD42R4_subsample_SILVA_128_LSUParc_SSUParc_ribosomal_RNA_demo_bowtie2_contam.fastq
    HD42R4_subsample.trimmed.fastq
    HD48R4_subsample.fastq
    HD48R4_subsample_Homo_sapiens_demo_bowtie2_contam.fastq
    HD48R4_subsample.log
    HD48R4_subsample_SILVA_128_LSUParc_SSUParc_ribosomal_RNA_demo_bowtie2_contam.fastq
    HD48R4_subsample.trimmed.fastq
    ... ( a set of five files will be included in this folder for each input file )

The `kneaddata/merged` folder contains a single merged data file
containing read counts for each step of the quality control process for
each input file.

#### **2.3.2 Taxonomic profiling data**

[MetaPhlAn](http://huttenhower.sph.harvard.edu/metaphlan3) is used for
taxonomic profiling. For more information on MetaPhlAn, see the
[MetaPhlAn tutorial](https://github.com/biobakery/biobakery/wiki/metaphlan3).

The `metaphlan/main` folder contains all of the main outputs from
running MetaPhlAn on all samples. The files named
`sample_name_taxonomic_profile.tsv` contain the taxonomic profile for
each sample while the files named `sample_name_bowtie2.sam` contain the
alignments of the reads for a specific sample to the MetaPhlAn marker
database. The taxonomic profiles are used for the functional profiling
steps while the marker alignments are used for the strain profiling
steps. For more information on the core output files, see the
[MetaPhlAn user manual](https://github.com/biobakery/MetaPhlAn).

    $ ls output_data/metaphlan/main/
    HD42R4_subsample_bowtie2.sam
    HD42R4_subsample_taxonomic_profile.tsv
    HD48R4_subsample_bowtie2.sam
    HD48R4_subsample_taxonomic_profile.tsv
    ... ( a set of two files will be included in this folder for each input file )

The `metaphlan/merged` folder contains a file of the merged taxonomic
profiles for all samples. It also contains a file of the total number of
species identified for each sample.

#### **2.3.3 Functional profiling data**

[HUMAnN](http://huttenhower.sph.harvard.edu/humann3) is used for
functional profiling. For more information on HUMAnN, see the [HUMANn
user manual](http://github.com/biobakery/humann) or the [HUMAnN
tutorial](https://github.com/biobakery/biobakery/wiki/humann3).

The `humann/main` folder contains all of the output files from running
the core HUMAnN software. Each input file will generate a file of gene
family and pathway abundances, pathway coverage, a log, and a folder of
intermediate output files. For details on each of the main HUMAnN
output files, see the [HUMAnN user manual section on output
files](https://github.com/biobakery/humann#output-files).

    $ ls output_data/humann/main/
    HD42R4_subsample_genefamilies.tsv
    HD42R4_subsample_humann_temp
    HD42R4_subsample.log
    HD42R4_subsample_pathabundance.tsv
    HD42R4_subsample_pathcoverage.tsv
    HD48R4_subsample_genefamilies.tsv
    HD48R4_subsample_humann_temp
    HD48R4_subsample.log
    HD48R4_subsample_pathabundance.tsv
    HD48R4_subsample_pathcoverage.tsv
    ... ( a set of four files and a folder will be included in this folder for each input file )

The `humann/merged` folder contains the gene families, ecs, and
pathways files for all samples merged into a single file. The data sets
normalized to relative abundance (relab) are included in this folder.
The files for each individual sample are located in the
`humann/regrouped` and `humann/relab` folders.

    $ ls output_data/humann/merged/
    ecs_relab.tsv
    ecs.tsv
    genefamilies_relab.tsv
    genefamilies.tsv
    pathabundance_relab.tsv
    pathabundance.tsv

The `humann/counts` folder contains feature counts of gene families,
ecs, and pathways for all samples. It also contains a file of total
species identified after filtering and total reads aligning (for
nucleotide and translated search) for each sample.

#### **2.3.4 Strain profiling data**

[StrainPhlAn](http://segatalab.cibio.unitn.it/tools/strainphlan/) is
used for strain profiling. For more information on StrainPhlAn, see the
[StrainPhlAn tutorial](https://github.com/biobakery/biobakery/wiki/strainphlan3).

The `strainphlan` folder contains all of the core outputs from running
the StrainPhlAn software. For more information on the core output files,
see the [StrainPhlAn user manual](https://github.com/biobakery/MetaPhlAn/wiki/StrainPhlAn-3.0).
By default, at most ten species identified in the set of samples are
profiled. The `RAxML` files contain the trees generated for each
species. If the markers are not present in sufficient quantities for
these ten species, there might not be any trees included in this folder.

#### **2.3.5 Log file**

The workflow log contains all of the details of the workflow execution
including software versions, commands run, and task benchmarking
information if the workflow was run in a grid computing environment. All
of the command line options are captured in the log. The log appends so
if you were to run the workflow twice you would see two log entries, one
for each workflow run.

The beginning of a log file includes the workflow settings. It looks
like the following:

    2017-07-18 15:30:41,946 LoggerReporter  started INFO: Beginning AnADAMA run with 37 tasks.
    2017-07-18 15:30:41,946 LoggerReporter  started INFO: Workflow configuration options
    2017-07-18 15:30:41,946 LoggerReporter  started INFO: strain_profiling_options =
    2017-07-18 15:30:41,946 LoggerReporter  started INFO: grid_benchmark = off
    2017-07-18 15:30:41,946 LoggerReporter  started INFO: grid_partition =
    2017-07-18 15:30:41,946 LoggerReporter  started INFO: pair_identifier = .R1
    2017-07-18 15:30:41,947 LoggerReporter  started INFO: log_level = INFO
    2017-07-18 15:30:41,947 LoggerReporter  started INFO: input_extension = fastq.gz
    2017-07-18 15:30:41,947 LoggerReporter  started INFO: dry_run = False
    2017-07-18 15:30:41,947 LoggerReporter  started INFO: exclude_target = None
    2017-07-18 15:30:41,947 LoggerReporter  started INFO: until_task = None

Each log line includes a time stamp.

Here are two additional log file lines. The first captures the version
of software used by the workflow and the second prints the command run
for a task.

    2017-07-18 15:30:42,988 LoggerReporter  task_command    INFO: Tracked executable version:  kneaddata v0.6.1
    2017-07-18 15:30:42,988 LoggerReporter  task_command    INFO: Executing with shell:  kneaddata --input /code/demo/HD42R4_subsample.fastq.gz --output /code/demo/output/kneaddata/main --threads 1 --output-prefix HD42R4_subsample   --reference-db /code/demo/kneaddata_demo_db/Homo_sapiens_demo/


## **3. 16S profiling**
--------------------

16S sequencing reads can be processed through the workflow with a single
command. The workflow will run quality control, taxonomic profiling, and
functional profiling for the full set of samples.

There are two methods to select from for 16S data sets: UPARSE (VSEARCH
or USEARCH) and DADA2. They both require the same type of input files
and generate similar output files. You can select which method to run by
adding the `--method <vsearch/usearch/dada2>` option to your command.

### **3.1 Input files**

For the 16S workflow the raw files can be single or paired-end and be
multiplexed or de-multiplexed. The raw files can be fastq or fastq.gz
formatted. By default fastq.gz files are expected. If paired-end the
default pair identifier is `_R1_001`. To change the default for the pair
identifiers use the option `--pair-identifier <R1>`. If the files are
multiplexed, a barcode file must be included in the input file set by
adding the option `--barcode-file <file>`. The barcode file should be
tab-delimited with the first column the sample names and the second the
barcode sequences. An index file is also required. To change the default
index file identifier add the option `--index-identifier <_I1_001>`.

For this tutorial, we will be using a set of sub-sampled data to reduce
run time. These files are from the data set generated for the following
study, Melanie Schirmer, Umer Z. Ijaz, Rosalinda D'Amore, Neil Hall,
William T. Sloan, Christopher Quince; Insight into biases and sequencing
errors for amplicon sequencing with the Illumina MiSeq platform, Nucleic
Acids Research, Volume 43, Issue 6, 31 March 2015, Pages e37,
<https://doi.org/10.1093/nar/gku1341>.

-   [sample1\_R1\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample1_R1_001.fastq.gz)
-   [sample1\_R2\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample1_R2_001.fastq.gz)
-   [sample2\_R1\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample2_R1_001.fastq.gz)
-   [sample2\_R2\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample2_R2_001.fastq.gz)
-   [sample3\_R1\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample3_R1_001.fastq.gz)
-   [sample3\_R2\_001.fastq.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/input/sample3_R2_001.fastq.gz)

Download all of the files to run the full tutorial. If you have limited
time, only download one or two pairs of files. Place these files in a
folder named input in your current working directory.

### **3.2 Run the workflow**

Run the following command to start the workflow:

    $ biobakery_workflows 16s --input input --output output_data --method usearch

All input files are located in the folder `input` and all output files
will be written to the folder `output_data`.

By default the UPARSE method will be run. To run the DADA2 method, add
the option `--method dada2`. By default the DADA2 method will use the
SILVA databases. To select a different database add the option
`–dada-db <silva/gg/rdp>`. If you have more time or cores to use to run
the tutorial, see the prior section in this tutorial about scaling up.

See the prior section on standard output for the details on the output
written to standard out for the bioBakery workflows.

#### **3.2.1 Expected run time**

The run time will vary depending on the number of input files and the
workflow options. All run time estimates are based on the use of a
single core.

-   Run a single sample

       -   **5 minutes**: UPARSE method
       -   **5 minutes**: DADA2 method with green genes or rdp
            databases

-   Run all samples

       -   **10 minutes**: UPARSE method
       -   **10 minutes**: DADA2 method with green genes or rdp
            databases
        -   **60 minutes**: DADA2 method with silva database

### **3.3 UPARSE output files**

The UPARSE method follows the [UPARSE
pipeline](https://www.drive5.com/usearch/manual/uparse_pipeline.html)
plus functional profiling with PICRUSt and phylogenetic tree generation
with FastTree.

![image](https://github.com/biobakery/biobakery/blob/master/images/2804767032-16s_workflow_with_fasttree.jpg)

All output files will be located in the output folder specified with
`--output <folder>` when running the workflow. If you used the same
command as included above, the output folder will be named
`output_data`.

-   Workflow output (51MB):
    [usearch\_data\_gg\_tutorial.tar.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/output/usearch_data_gg_tutorial.tar.gz)

If you used the same command as included above, the output folder will
be named `output_data`. Run the command to list the contents of the
output folder to see one sub-folder along with the workflow log.

    $ ls output_data
    merged_renamed
    all_samples_categorize_by_function.biom
    all_samples_categorize_by_function.tsv
    all_samples_closed_reference.fasta
    all_samples_clustalo_aligned_closed_reference.fasta
    all_samples_clustalo_aligned_nonchimera.fasta
    all_samples_concatenated_discarded.fasta
    all_samples_concatenated_filtered.fasta
    all_samples_concatenated_truncated.fasta
    all_samples_concatenated.fasta
    all_samples_concatenated.fastq
    all_samples_denovo_otu_table.tsv
    all_samples_dereplicated.fasta
    all_samples_eestats2.txt
    all_samples_green_genes_mapping_results.tsv
    all_samples_green_genes_mapping_results.uc
    all_samples_normalize_by_copy_number.biom
    all_samples_open_reference.fasta
    all_samples_otu_mapping_results.tsv
    all_samples_otu_mapping_results.uc
    all_samples_otus_nonchimeras.fasta
    all_samples_predict_metagenomes.biom
    all_samples_predict_metagenomes.tsv
    all_samples_read_counts.tsv
    all_samples_sorted.fasta
    all_samples_taxonomy_closed_reference.biom
    all_samples_taxonomy_closed_reference.tsv
    all_samples_taxonomy_open_reference.tsv
    all_samples_uparse_otus.txt
    anadama.log
    closed_reference.tre

The `merged_renamed` folder contains merged pairs with sequences renamed
to sample names.

#### **3.3.1 Quality control data**

Quality of the reads are summarized in `all_samples_eestats2.txt`. Read
counts of original, mapped, and unclassified reads are included in
`all_samples_read_counts.tsv`.

For quality control all reads from all samples are filtered and
truncated. All reads with sequence ids corresponding to sample name are
in `all_samples_concatenated.fastq`.

    all_samples_concatenated_discarded.fasta
    all_samples_concatenated_filtered.fasta
    all_samples_concatenated_truncated.fasta
    all_samples_concatenated.fasta
    all_samples_concatenated.fastq
    all_samples_dereplicated.fasta
    all_samples_sorted.fasta

#### **3.3.2 OTU mapping data**

Then reads are clustered, chimeras are removed, and an OTU table is
created. Details of mapping of reads to OTUs can be found in following
files.

    all_samples_denovo_otu_table.tsv
    all_samples_otu_mapping_results.tsv
    all_samples_otu_mapping_results.uc
    all_samples_otus_nonchimeras.fasta
    all_samples_uparse_otus.txt

#### **3.3.3 Taxonomic profiling data**

The following files are closed and open reference tables after assigning
taxonomy using the green genes database. The closed reference table is
converted to biom format as well for further processing by PICRUSt.

    all_samples_closed_reference.fasta
    all_samples_green_genes_mapping_results.tsv
    all_samples_green_genes_mapping_results.uc
    all_samples_open_reference.fasta
    all_samples_taxonomy_closed_reference.biom
    all_samples_taxonomy_closed_reference.tsv
    all_samples_taxonomy_open_reference.tsv

#### **3.3.4 Phylogenetic tree**

Then Clustal Omega’s multiple sequence alignment algorithm is used to
construct msa files and FastTree to construct phylogenetic tree.

    all_samples_clustalo_aligned_closed_reference.fasta
    all_samples_clustalo_aligned_nonchimera.fasta
    closed_reference.tre

#### **3.3.5 Functional profiling data**

Metagenome functional predictions can be found in these files generated
by PICRUSt’s predict metagenomes and categorize by function modules.

    all_samples_predict_metagenomes.biom
    all_samples_predict_metagenomes.tsv
    all_samples_categorize_by_function.biom
    all_samples_categorize_by_function.tsv

### **3.4 DADA2 output files**

The DADA2 method follows the [DADA2
pipeline](https://benjjneb.github.io/dada2/tutorial.html) plus
phylogenetic tree generation with FastTree.

![image](https://github.com/biobakery/biobakery/blob/master/images/4005903235-DADA2Workflow_75percent.jpg)

All output files will be located in the output folder specified with
`--output <folder>` when running the workflow. If you used the same
command as included above, the output folder will be named
`output_data`.

-   Workflow output (15MB):
    [dada\_data\_silva\_tutorial.tar.gz](https://github.com/biobakery/biobakery_workflows/tree/master/examples/tutorial/16s/output/dada_data_silva_tutorial.tar.gz)

If you used the same command as included above, the output folder will
be named `output_data`. Run the following command to list the contents
of the output folder to see four sub-folders along with the workflow
log.

    $ ls output_data
    Error_rates_per_sample_FWD.png          
    Error_rates_per_sample_REV.png              
    FWD_read_plot.png                   
    REV_read_plot.png                   
    Read_counts_after_filtering.tsv         
    Read_counts_at_each_step.tsv                
    Read_counts_filt.rds                
    all_samples_SV-counts.tsv               
    all_samples_clustalo_aligned_nonchimera.fasta   
    all_samples_taxonomy_closed_reference.tsv       
    all_samples_taxonomy_closed_reference_taxcolumns.tsv
    all_samples_taxonomy_closed_reference_withseqs.tsv
    anadama.log
    closed_reference.tre
    error_ratesFWD.rds
    error_ratesREV.rds
    filtered_input
    mergers.rds
    seqtab_final.rds
    sequences.fasta

The `filtered_input` folder contains filtered and trimmed fastq.gz
files, anadama.log file contains workflow run log information.

#### **3.4.1 Quality control data**

Following plots describe quality of reads for each sample. They are
learned error rates per sample for forward and reverse reads, and
quality of reads per sample for forward and reverse reads.

    Error_rates_per_sample_FWD.png          
    Error_rates_per_sample_REV.png              
    FWD_read_plot.png                   
    REV_read_plot.png           

The workflow tracks read counts on each step of the processing. The
counts are in following files

    Read_counts_after_filtering.tsv         
    Read_counts_at_each_step.tsv                

#### **3.4.2 Taxonomic profiling data**

The Amplicon Sequence Variant (ASV) table generated by DADA2 workflow
uses sequences as ids. It is an equivalent of a high resolution OTU
table.

    all_samples_SV-counts.tsv

The 16S DADA2 workflow gives the option to assign taxonomy including
species level using database of silva, green genes, or rdp. The
following files are closed reference tables after assigning taxonomy in
3 different formats. DADA2 uses sequences as ids, and has separate
column for each taxonomic level. For users convenience and consistence
with other workflows, we generate a version of the table with all
taxonomic levels combined in one column, and a version where ids are not
sequences, but short strings `ASV1, ASV2,…` similar to `OTU1, OTU2,…`.

    all_samples_taxonomy_closed_reference.tsv
    all_samples_taxonomy_closed_reference_taxcolumns.tsv
    all_samples_taxonomy_closed_reference_withseqs.tsv

#### **3.4.3 Phylogenetic tree**

All sequences found in samples after merging pairs, de-replicating and
removing chimeras are saved in fasta format.

    sequences.fasta

Then Clustal Omega’s multiple sequence alignment algorithm is used to
construct a msa file and FastTree to construct phylogenetic tree.

    all_samples_clustalo_aligned_nonchimera.fasta
    closed_reference.tre

#### **3.4.4 RDS files**

The following R native format RDS files are also available in the output
folder:

    Read_counts_filt.rds       read counts after filtering
    error_ratesFWD.rds         error rates by sample, forward reads
    error_ratesREV.rds         error rates by sample, reverse reads
    mergers.rds                merged pairs
    seqtab_final.rds           ASV table after merging, de-replicating and removing chimeras

## **4. Visualization workflows**
-----------------------------------------------------------------

Two generic visualization workflows, named `vis` and `stats`, which are compatible with the data products from both the bioBakery metagenome and 16S workflows (USEARCH and DADA2) are provided. The methods for running these workflows are the same irrespective of the workflow type that generated the data products. In general, the user will provide the vis and stats workflow the "output" folder from the data products workflow as the "input" folder. The vis and stats workflows will use quality control, taxonomic profiles, and functional profiles plus sample metadata to generate initial exploratory reports.

### **4.1 Input files**

For the purposes of this tutorial we will focus on running the workflows on the data products generated by the metagenome workflow. We will use data generated from running the samples from the [HMP2 project](https://www.nature.com/articles/s41586-019-1237-9) through the bioBakery v3 tools for quality control with Kneaddata, taxonomic profiling with MetaPhlAn, and functional profiling with HUMAnN plus a subset metadata file. 

We use the [HMP2 data set](https://ibdmdb.org/tunnel/public/summary.html) for this tutorial instead of the demo files used for the prior sections of this tutorial because it includes a large enough set of data points (samples and abundances) to identify significant associations and to include robust plots. The output files from prior sections of the tutorial can be used to run these demo sections. However, they will only generate a small number of plots and they will likely not include significant associations due to the small number of data points. The files used for the prior sections of the tutorial were created to be as small as possible because of runtime considerations for tutorial purposes yet still exercise all tasks for their representative data products workflows.

> NOTE: These files are located in the `Tutorials/workflows/input_vis_stats`
> directory of the bioBakery VM image.

To begin, first create an input folder and then download the files into the folder:
```
$ mkdir input_vis_stats
$ cd input_vis_stats
```
HMP2 tutorial input files:
* [kneaddata_read_count_table.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input/kneaddata_read_count_table.tsv)
* [metaphlan_taxonomic_profiles.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input/metaphlan_taxonomic_profiles.tsv)
* [pathabundance_relab.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input/pathabundance_relab.tsv)
* [HMP2_metadata_subset.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input/HMP2_metadata_subset.tsv) 
* [anadama.log](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input/anadama.log) 

Now let's look at each file to see what the format is and what the contents are. Run the following command first on the read count file and then again on each of the other files to see what they contain.

```$ head -n 5 kneaddata_read_count_table.tsv```

* `kneaddata_read_count_table.tsv` : The read count table is a tab-delimited file with samples as rows and read counts at each step of the quality control filtering process as columns. 
* `metaphlan_taxonomic_profiles.tsv` : The taxonomic profiles file is another tab-delimited file with samples as columns and rows with taxonomic abundance information. The file was subset to only include the top 50 species based on significant associations from running MaAsLiN 2 plus the 15 most abundant species and genera using average abundance. 
* `pathabundance_relab.tsv` : The pathway abundance file is tab-delimited with samples as columns and rows with pathway abundances. This file was subset to only include the top 50 pathways based on significant associations from running MaAsLiN 2.
* `HMP2_metadata_subset.tsv` : The HMP2 metadata file is reduced from the original to just contain a few metadata variables. It includes some categorical and some continuous variables to illustrate different features of the visualization workflows. 
* `anadama.log` : The Anadama2 log is reduced to just include the commands run for a couple of the samples. This log file is generated when running the data processing workflows, metagenomics and 16S, and it includes information about the workflow run. It captures the command line options, the versions of the software, and the exact commands run to generate the data products.

---
- **Why do you think the HMP2 files were subset from the originals for the tutorials?**
- **How do you think reducing the files will affect the results?**
---

### **4.2 Vis workflow**

The vis workflow is designed to take as input the output folder of data products from the metagenomics or 16S workflows. It will look for files based on file name. If you would like to use this workflow with data files that have been generated by a different method, please review the help message below to determine the input file names and contents expected by the workflow. 

``` 
biobakery_workflows vis --help
```

```
 --input INPUT         A folder containing the final products from the data workflow with at least one file containing the taxonomic profile or OTUs or ASVs.
                        
                        
                        * metaphlan_taxonomic_profiles.tsv ( required for MGX study )
                        -- A tab-delimited file with samples as columns and relative abundance as rows.
                        This file contains the merged taxonomic profiles computed by MetaPhlAn for all samples.
                        
                        * kneaddata_read_count_table.tsv ( optional for MGX study )
                        -- A tab-delimited file with samples as rows and read counts as columns.
                        This file is generated by compiling information from the KneadData log files. 
                        The file contains read counts after each step of the Kneaddata workflow. 
                        Depending on the input to Kneaddata this file will contain counts for 
                        single or paired/orphan reads. The read counts from the filtering steps 
                        are for filtering applied in a serial manner with the reads that do not 
                        map to the first reference used as input in filtering with the next 
                        reference database continuing until all databases have been run.
                        
                        * pathabundance_relab.tsv ( optional for MGX study )
                        -- A tab-delimited file with samples as columns and pathways 
                        as rows. This file is a merged set of pathway abundances for all 
                        samples computed by HUMAnN. This file contains stratified counts 
                        of relative abundances.
                        
                        * ecs_relab.tsv ( optional for MGX study )
                        -- A tab-delimited file with samples as columns and ECs as rows.
                        This file is a merged set of EC abundances for all samples computed 
                        by HUMAnN. This file contains relative abundances.
                        
                        * humann_read_and_species_count_table.tsv ( optional for MGX study )
                        -- A tab-delimited file with samples as rows and counts as columns.
                        This file was created using the HUMAnN logs. It includes the total number 
                        of species used to generate the custom database, the total number of initial
                        reads, and the total reads aligning for both search steps.
                        
                        * humann_feature_counts.tsv ( optional for MGX study )
                        -- A tab-delimited file with samples as rows and features 
                        as columns. This file includes the total feature counts (non-stratified)
                        for the features computed by HUMAnN (genes, ecs, and pathways).
                        
                        
                        * all_samples_taxonomy_closed_reference.tsv ( required for 16S study )
                        -- A tab-delimited file with samples/taxonomy as columns and taxonomy as rows. 
                        First column is the OTU id and the last column is the taxonomy. The remaining
                        columns are sample names. Values are counts.
                        
                        * read_counts_at_each_step.tsv ( optional for 16S DADA2 study )
                        -- A tab-delimited file with samples as rows and counts as columns. 
                        The counts included in each step of workflow process
                        
                        * FWD_read_plot.png ( optional for 16S DADA2 study )
                        -- Plots of quality of forward reads for each sample
                        
                        * REV_read_plot.png ( optional for 16S DADA2 study )
                        -- Plots of quality of reverse reads for each sample
                        
                        * all_samples_read_counts.tsv ( optional for 16S USEARCH study )
                        -- A tab-delimited file with samples as rows and counts as columns. 
                        The counts included are the original read count, total number of reads 
                        mapping to an OTU with known taxonomy, and total reads mapping to an 
                        unclassified OTU.
                       
                        * all_samples_eestats2.txt ( optional for 16S USEARCH study )
                        -- A file with maxee as columns and read lengths as rows.
```


The output of the help command, in the input argument section, describes all of the files the workflow can use to generate the report.

---
- **What files are required when running the workflow to process metagenomics data?**
- **What files are required when running the workflow to process 16S data?**
---

#### **4.2.1 Run the workflow**

To run the workflow, at a minimum, the user would need a taxonomic profile. To generate additional visualizations, include files for quality control and functional profiling. 

```
biobakery_workflows vis --input input_vis_stats --project-name HMP2 --output HMP2_vis_no_metadata --author-name $YOUR_NAME
```
In the command above replace `$YOUR_NAME` with your name as you are the author on this report. You can also replace `HMP2` with a different project name and use a different output folder if you would like. 

The workflow also allows you to include an image at the top of the report. If you would like to try out this feature download the [bioBakery image](https://github.com/biobakery/biobakery_workflows/raw/master/examples/tutorial/stats_vis/biobakery_logo.png) and include in the workflow by adding to the command the option `--header-image biobakery_logo.png` making sure to include the full path to the image file.

The vis workflow command above, with or without the image file as this does not add extra time, will take about 4 minutes to run. You can wait for it to finish running or you can start running the next command. We will look at the output files in a moment in the next section.

Now lets run the workflow again but this time with metadata.

```
biobakery_workflows vis --input input_vis_stats --input-metadata input_vis_stats/HMP2_metadata_subset.tsv --project-name HMP2 --output HMP2_vis_with_metadata --author-name $YOUR_NAME
```

This command will take about 10 minutes to finish running due to the large number of plots generated. Continue to read through the tutorial while the command finishes running. You can also download the final report right away if needed: [wmgx_report.pdf](https://github.com/biobakery/biobakery_workflows/raw/master/examples/tutorial/stats_vis/output/wmgx_report.pdf).

---
- **How do you expect the vis with metadata will differ from the vis without metadata? What additional plots and/or plot modifications do you think there will be?**
- **When do you think you would expect to use the workflow with metadata and without?**
---

#### **4.2.2 Output files**

The vis workflow has a single output folder with two subfolders. Additionally, a zip archive is generated which includes the reports and folders. 

List the contents of the output folder, changing the name of the directory if you chose a different output folder name in the prior step.

```
ls HMP2_vis
anadama.log  data  figures  wmgx_report.pdf
```

The log file named `anadama.log`, like the one generated for the data product workflows, captures the command line options, software versions for any command line executed tools, plus any command line executed tasks. The data folder named `data` contains all of the data files that were used to generate the figures in the report. These files were created using the original files contained in the input folder. The figures folder named `figures` contains high resolution images of all of the figures contained in the report. 
The output files are compiled and summarized in a report named `wmgx_report.pdf` which automatically adjusts in size and content based on the data files included in the input folder. The report name is `16S_report.pdf` if the input files are data products from a 16S workflow. The method to run data products from a 16S workflow is exactly the same as with metagenomics data with the same command line options available.

The report begins with a header including the optional image if provided, the project name, author and date. Next a table of contents is included that is dynamically generated based on the contents of the report. The table of contents includes links to each section of the report.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_table_of_contents.png)

The first section in the report contains an introduction. By default a diagram of the workflow corresponding to the type of data products is included in this section along with a short description. The user can modify this section to include a custom introduction by using the option `--introduction-text $TEXT`, replacing `$TEXT` with the custom introduction. 

The next section includes the quality control data if provided. If no quality control data is provided in the input folder this section will simply not be included in the report. The metagenomic quality control section, much like the sections for 16S, describes the number of reads filtered at each step. If paired end, the results are broken down by paired and orphan reads. Data is shown with respect to the number of raw reads where raw reads are those included in the original input files which have not gone through any processing steps. Starting in this section and continuing through the following sections if any table is too large because of the number of samples included, a partial table is included in the document with a link to the full table which is included as a text file in the "data" folder.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_qc_barplot.png)

The third section, which is always included because a taxonomic abundance file is required, plots the abundance of species and genera for metagenomic data. For 16S data, terminal taxa are plotted instead of species. The section begins with a table listing the total number of taxa after filtering for abundance and prevalence. Then if metadata is provided alpha diversity plots generated using the inverse Simpson index are included with box plots for categorical variables and scatter plots for continuous variables.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_alpha_diversity.png)

Next principal coordinate analysis (PCoA) is performed on Bray-Curtis dissimilarities, and variation among samples is visualized by plotting the top two axes. If metadata is included, these plots are replicated, one for each metadata variable, to show the dissimilarities annotated with the values for each metadata variable with continuous variables colored with a gradient and categorical variables colored individually. Next heatmaps are generated for the top N taxa, with N a variable setting for the workflow that defaults to 25 and is modifiable on the command line. These are annotated with categorical metadata if provided. Finally, stacked barplots show the abundance of the top N taxa, with N a variable setting for the workflow that is modifiable on the command line that defaults to 15. These plots are shown grouped by metadata if metadata is provided. Additionally if metadata is provided plots of average abundance are shown for each categorical metadata variable grouped by level.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_taxa_barplot.png)

The fourth section includes functional profiling plots if pathways or EC data are provided. This data, like taxonomic abundance data, is also first filtered by abundance and prevalence. Heatmaps are included, annotated with metadata if provided, for the top N pathways and ECs. Additionally the total number of reads aligned at each of the HUMAnN processing steps are plotted if this data is provided in the input folder. These counts files are generated by the default metagenomics workflow. The final part of this section includes a list of the top N pathways by average abundance with links to the top three pathways descriptions in MetaCyc. 

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_pathway_heatmap.png)

Finally if a log file is provided, like the one generated by default with the metagenomic or 16S data processing workflow, a section including details about the workflow tasks and environment is included. This part includes two sections with the first listing all of the software run by the workflow plus their versions and the second listing all of the commands run by the workflow to generate the data files.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutoral_workflow_info.png)

### **4.3 Stats workflow**

The stats workflow uses the same types of input files as the vis workflow. However, for the stats workflow a metadata file is required. The metadata file should be tab-delimited and can be of the format of samples as rows or columns. 

The metadata can describe a univariable, multivariable, or longitudinal study with a multivariable study the most common. For a longitudinal study a column or row with the `subject` name for each sample is required. The workflow will recognise a study is longitudinal by the presence of random variables one of which must be subject. For the purpose of this tutorial we will be using the longitudinal study from HMP2. We will run data from the HPM2 study it as a longitudinal design and also subset the data to select the first time point from each subject to create a demo multivariable study design.


Like the vis workflow the stats workflow first identifies files based on file name. See the prior section in the vis workflow for all of the expected file names. These names are shared with the data product workflows so data files generated by one workflow can be used easily with the visualization workflow. Like the vis workflow the stats workflow also requires, at a minimum, a single taxonomic profile.

To allow for flexibility with input files, the stats workflow will work to identify and process any tab-delimited file, with sample and feature names, in the input folder. This allows for processing of a large variety of input files, for example, metabolomics data. However, this also requires the user to reduce the input files to not include any that they would not like to be included in the report. For example, a user would have to curate the output files from the metagenomics data processing workflow to just include the subset they would like included in the stats workflow prior to providing the folder to the stats workflow as input.

#### **4.3.1 Run the workflow**

Running the stats workflow by default is similar to running the vis workflow. More specifically the user is only required to provide the input folder, metadata file, project name, output folder, and author name. However, for the purpose of this tutorial we need to add a few additional parameters to specify how models should handle this project data set.

To run the HMP2 tutorial example, run the stats workflow with the following options, replacing `$AUTHOR_NAME` with your name.

```
biobakery_workflows stats --input input_vis_stats/ --input-metadata input_vis_stats/HMP2_metadata_subset.tsv --fixed-effects="diagnosis,antibiotics,age" --random-effects="site,subject" --project-name HMP2 --output HMP2_stats --static-covariates="age" --permutations 10 --maaslin-options="reference='diagnosis,nonIBD'" --author-name $AUTHOR_NAME
```

The input folder, including the metadata within, remains the same as for the vis workflow. The output folder is changed so as to not overwrite files from the vis output.

Let's look at each of the additional new options in detail. We set the fixed effects and the random effects to indicate how these variables will be treated in the model. For longitudinal studies we always have subject as a random effect. In a study with repeated measurements (ie, longitudinal study, block/cluster study, etc.), fixed and random effects are often used in dealing with correlated data. A fixed effect is typically a fixed parameter estimate for each level of interest, so that we can investigate the differences in responses between levels. A random effect is used for a variable whose levels are regarded as a sample from some larger population of levels (e.g.: individuals in the longitudinal study or neighborhoods in a city) where we are not interested in difference between responses, but rather so that we can model the variance of the population that gave rise to the observed levels. Here we are not interested in comparing the microbiomes of individual subjects, which were sampled from a large population of possible subjects, so we treat this as a random effect. We however include it in the model because not accounting for these differences substantially obscures the fixed effects we are interested in here, such as the effect of diagnosis. Note that being treated as a fixed or random effect does not generally determine a variable’s relevance to the study and that the same variable can sometimes be modeled as either a fixed or a random effect.

Next we set the static covariates, these are variables that do not change for an individual during the course of the study, like gender or age. We reduce the total number of permutations for the PERMANOVA to only 10, which is in practice too small of a number for reliable p-values, but is done to reduce the overall run time for our workflow. In practice you would likely want to use the default number of permutations, which is 4999. Finally, we set the reference level for the diagnosis variable to nonIBD. This is required for MaAsLin 2 factors with more than 2 levels as part of the underlying general linear models. Reported results are changes relative to this level and may vary if another is chosen.

This run should take approximately 4 minutes with 4 cores. You can also download the generated report directly: [stats_report.pdf](https://github.com/biobakery/biobakery_workflows/raw/master/examples/tutorial/stats_vis/output/stats_report.pdf).

Now let's modify the data set to remove the multiple time points. First download the list of samples that correspond to the first time point for each subject: [HMP2_sample_subset.txt](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/HMP2_samples_first_timepoint.txt).

> NOTE: These files are located in the `Tutorials/workflows/input_vis_stats_subset`
> directory of the bioBakery VM image.

Next create a new folder and then generate a subset metadata file, taxonomic profile file, and pathway abundance file. 

We will use a workflows utility script named `subset_file_by_sample_id.py` to subset the files. The script will print out the bash command that it is running to generate the subset file.

First lets create a subset metadata file, excluding column 5 which is the subject id. Then let's create subset taxonomy and pathways files.
```
subset_file_by_sample_id.py --input input_vis_stats/HMP2_metadata_subset.tsv --input-ids HMP2_samples_first_timepoint.txt --output input_vis_stats_subset/HMP2_metadata_subset_multivariable.tsv --exclude-row-name subject
```

```
subset_file_by_sample_id.py --input input_vis_stats/metaphlan_taxonomic_profiles.tsv --input-ids HMP2_samples_first_timepoint.txt --output input_vis_stats_subset/metaphlan_taxonomic_profiles.tsv 
```

```
subset_file_by_sample_id.py --input input_vis_stats/pathabundance_relab.tsv --input-ids HMP2_samples_first_timepoint.txt --output input_vis_stats_subset/pathabundance_relab.tsv
```

Let’s walk through the bash commands the script uses one at a time to see how the utility script created the new files. 

```
cut --complement -f 5 input_vis_stats/HMP2_metadata_subset.tsv | head -n 1 > input_vis_stats_subset/HMP2_metadata_subset_multivariable.tsv && cut --complement -f 5 input_vis_stats/HMP2_metadata_subset.tsv | grep -f HMP2_samples_first_timepoint.txt >> input_vis_stats_subset/HMP2_metadata_subset_multivariable.tsv
```

The first command excludes column 5 from the original metadata file with `cut --complement -f 5` and then it adds just the first line of this output with `head -n 1`. The second command, joined with an `&&`, excludes column 5 and then excludes all rows that do not include the sample ids included in the list with `grep -f `. The command then appends this to the file using the directive `>>`. 

```
COLUMNS=$(head -n 1 input_vis_stats/metaphlan_taxonomic_profiles.tsv | tr '\t' '\n' | cat -n | grep -f HMP2_samples_first_timepoint.txt | awk -F' ' '{ print $1}' | tr '\t' ',' | sed 's/,$//' ) && cut -f '1,'$COLUMNS  input_vis_stats/metaphlan_taxonomic_profiles.tsv > input_vis_stats_subset/metaphlan_taxonomic_profiles.tsv
```

Next we check out the commands to generate the subset taxonomic profile. The first command takes the first line of the taxonomic profile with `head -n 1` and then replaces all tabs with newlines with `tr '\t' '\n'` and then adds row numbers with `cat -n`. Next it excludes any rows that do not include the sample ids of interest with `grep -f` and then it captures just the row numbers remaining with `awk -F" " '{ print $1}'` and then it replaces all newlines with commas with `tr '\n' ','` and then removes the final trailing comma with `sed 's/,$//'. The comma-delimited results are captured in a single environment variable named `COLUMNS`. For the second command the column numbers, uses `$COLUMNS` plus the first column for the row names to cut from the original taxonomic profile to create a new taxonomic profile that just includes the subset of samples of interest.

---
- **Check out the commands to generate the pathway abundance file. How do they differ from those to generate the taxonomic profile file and how are they similar?**
---

If you would prefer to download the resulting files directly you can do so from these links.

* [HMP2_metadata_subset_multivariable.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input_subset/HMP2_metadata_subset_multivariable.tsv)
* [metaphlan_taxonomic_profiles.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input_subset/metaphlan_taxonomic_profiles.tsv)
* [pathabundance_relab.tsv](https://raw.githubusercontent.com/biobakery/biobakery_workflows/master/examples/tutorial/stats_vis/input_subset/pathabundance_relab.tsv)

Now run the stats workflow on this subset of data which is no longer a longitudinal study because it only has a single time point.

```
biobakery_workflows stats --input input_vis_stats_subset/ --input-metadata input_vis_stats_subset/HMP2_metadata_subset_multivariable.tsv --fixed-effects="diagnosis,antibiotics,age" --project-name HMP2 --output HMP2_stats_subset_output --static-covariates="age" --maaslin-options="reference='diagnosis,nonIBD'" --author-name $AUTHOR_NAME
```

This should take about a minute to run with a single core. You can download the resulting report: [stats_report.pdf](https://github.com/biobakery/biobakery_workflows/raw/master/examples/tutorial/stats_vis/output_subset/stats_report.pdf).

---
- **What options differ for this run?**
- **Which plots differ in this report from the prior run?**
---

#### **4.3.2 Output files**

The output folder structure is similar to the vis output with a figures and data subfolder plus a pdf report. Additionally all the output from this workflow is compressed into a single zip archive.

Let's check out the outputs in detail.

```
ls HMP2_stats
anadama.log  data  features  halla_taxonomy_pathways  maaslin2_pathways  maaslin2_taxa  mantel_test  permanova  stats_report.pdf  stratified_pathways
```

There are a few additional folders which contain the full results from running external bioBakery statistics tools. First is the `halla_taxonomy_pathways` folder which contains the results from running the taxonomy against pathways with HAllA. For each pair of input data files there will be a HAllA run evaluating the two feature sets. HAllA is a computationally intensive step so to speed up processing time users can run with the option to bypass these tasks with the setting `--bypass-halla`. These folders contain all of the data products output from the HAllA run while the report just includes the heatmap. Additionally the `anadama.log` in the output folder will contain the exact command run to generate these HAllA results along with the exact commands run to generate any other results like the MaAsLiN 2 runs.

Next are the folders named `maaslin2_pathways` and `maaslin2_taxa` which contain the results from the MaAsLiN 2 runs. A MaAsLiN 2 run will be completed on each data set unless the user runs with the option `--bypass-maaslin`. The report contains the heatmap for each run plus a subset of the plots. The report is limited to showing the top nine plots for each of the metadata variables for each data set. If both taxonomy and pathways data are provided the top N, with N a variable set by default to 3 that can be changed on the command line, then pathways are plotted stratified by species taxonomy. High resolution images of these plots are stored in the `stratified_pathways` folder. 

The next folder named `permanova` contains the high resolution images of the plots for the PERMANOVA results with repeated measures plus the univariable. This folder also contains tab-delimited files of the data points for each of these plots. The final folder named `mantel_test` also contains a tab-delimited file of the data points output from the mantel test plus the high resolution plot.

The stats report contains a title page, like the vis report, with an optional image, title, author name, date, and dynamic table of contents. The table of contents varies based on the data provided by the user and the workflow run time settings. The next page includes the introduction which describes the four sections of the report. By default the workflow is broken into four sections with the contents varying based on the study type. 

*Section 1:* All against all: This section includes correlations between pairs of data sets computed using a Mantel test with Bray-Curtis dissimilarities. Because the mantel test is a permutational method which addresses the dependence of distances (unlike a simple correlation coefficient) and does not make assumptions about the statistical distributions, it is appropriate for a wide variety of data that can be supplied by the user, so long as the matrices are the same shape (e.g. taxa and pathways). This section is included for all study types with a plot and corresponding data table, included as a text file, generated for the manel test.

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_mantel_test.png)

*Section 2:* One against all: The second section includes associations of each metadata variable with each full data set. PERMANOVA is used as a robust method to associate metadata under a variety of experimental designs and metadata distributions with all outcome features simultaneously. This, like ANOVA, compares the between- and within-group variance, but does so without assuming normality and on underlying measures, factors crucial for microbiome data analysis. These results can often be seen qualitatively on the PCoA plots from the vis workflow, however, note that PERMANOVA is performed not on the ordination, but the underlying data. Univariable, multivariable, and longitudinal tests are supported, and plots are generated based on the study type. Pairwise post-hoc tests are included for multivariable studies. 

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_permanova.png)

*Section 3:* Each metadata against all features individually: The third section computes associations for each metadata variable against each individual feature in the data sets. A general linear model approach is utilized through the MaAsLin 2 package which appropriately treats microbial meta’omic data to be tested against a wide range of metadata and experimental designs, with widely customizable parameters with defaults determined by extensive benchmarking. Compared to PERMANOVA, which outputs a single test statistic per metadata variable, MaAsLin 2 runs every feature against every variable as specified in the input model and multiple hypothesis corrects to account for the large number of tests. Note that a significant PERMANOVA result does not ensure significant MaAsLin 2 results and vice versa, due to both the differing natures of the tests and how some associations are more apparent at the community or at the feature level. 

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_maaslin_heatmap.png)

The report contains for each input meta’omic data matrix a heatmap of all significant results relative to the reference level for each variable and up to the top 9 significant results (by corrected p-value) represented by bar or scatter plots as appropriate. Additional figures and full text output can be found in the same directory as the report. For more information on these see the [MaAsLin 2 documentation](http://huttenhower.sph.harvard.edu/maaslin). Additionally, for HUMAnN generated stratified pathways, if provided, the most significant associations, for categorical features only, are plotted stratified by species, using the humann_barplot script provided in that package. Details on these plots are found in the [HUMAnN documentation](http://huttenhower.sph.harvard.edu/humann).

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_humann_stratified_barplot.png)

*Section 4:* Each data type against all other data types: The final section computes correlations between all pairs of features. HAllA is used to discover associations in high-dimensional datasets by a hierarchical hypothesis testing approach which avoids the pitfalls of traditional correlation techniques regarding meta’omic data while retaining high sensitivity. This software reports a correlation for each pair of features as well as generating ranked blocks of associated features, which improves power at the feature level and aids in interpretability. It can handle heterogeneous datasets through a wide variety of supported correlation coefficients and clustering algorithms, and unlike the Mantel test, it is not reliant on a shared distance metric nor equal dimensionality of inputs. 

![](https://github.com/biobakery/biobakery_workflows/raw/master/images/tutorial_halla_heatmap.png)

Output from HAllA is visualized as a hallagram which resembles a typical pairwise correlation heatmap, with rows of features from the first input matrix and columns of features from the second, but with these features arranged by hierarchical clustering and densely associated blocks of features numbered to match output text files. For more information on HAllA and the interpretation of hallagrams, see the [HAllA documentation](http://huttenhower.sph.harvard.edu/halla).



