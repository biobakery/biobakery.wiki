**Miscellaneous tools and techniques** ==============================

------------------------------------------------------------------------

[TOC]

------------------------------------------------------------------------

1. Manipulating Human Microbiome Project (HMP) data
===================================================

This tutorial illustrates how you can combine the publicly available
metadata to the existing Human Microbiome Project (HMP) data tables.

1.1 Obtaining Data Tables ....................

1.  [Shotgun MetaPHlAn Community Profiling](http://hmpdacc.org/HMSMCP/)
2.  [Metabolic Reconstruction through HUMAnN](http://hmpdacc.org/HMMRC/)
3.  [16S mothur Community Profiling](http://hmpdacc.org/HMMCP/)
4.  [16S QIIME Community Profiling](http://hmpdacc.org/HMQCP/)

1.2 Obtaining the metadata
--------------------------

Obtain the metadata from the [dbGaP project's
website](https://dbgap.ncbi.nlm.nih.gov/). *You will need to register at
dbGaP to obtain the metadata XML file on dbGaP*.

For information about what the file contains, please refer to the
[tutorial](http://www.ncbi.nlm.nih.gov/projects/gap/tutorial/dbGaP_demo_1.htm)
Further instructions about download and registration are available
online.

Alternatively, you may access the publicly available metadata (which is
the subset of the metadata available at dbGaP mentioned above) from the
HMPDACC Data Browser
[here](http://www.hmpdacc.org/micro_analysis/microbiome_analyses.php).
The link features three files, each of which maps each sample to sex,
body-site, and sub body-site, along with other information.

1.3 Combing metadata to data tables
-----------------------------------

-   Once you have the data table and the metadata XML file from dbGaP,
    please download and extract [this
    folder](http://huttenhower.sph.harvard.edu/webfm_send/39). **The
    scripts require Python and make to be installed.** *This process
    should work as described on Linux or on Windows using Cygwin*
-   The README file in the folder contains information about using the
    scripts to generate tab-delimited metadata tables from the dbGaP
    input XML files, which can then be mapped to the HMP data tables
    mentioned above.

------------------------------------------------------------------------

If you have any questions, please feel free to [contact
us](http://www.huttenhower.org).
