SparseDOSSA Tutorial
====================

[SparseDOSSA](http://huttenhower.sph.harvard.edu/sparsedossa) introduces
a hierarchical model of microbial ecological population structure. It is
capable of simulating realistic metagenomic data with known correlation
structures, and thus provides a gold standard to enable benchmarking of
statistical metagenomics methods.

We provide support for SparseDOSSA users. Please join our [Google
group](https://groups.google.com/forum/#!forum/sparsedossa-user)
designated specifically for SparseDOSSA users. Feel free to post any
questions on the google group by posting directly or emailing
[<sparsedossa-users@googlegroups.com>](mailto:sparsedossa-users@googlegroups.com)

------------------------------------------------------------------------

Table of contents

- [**Overview**](#overview)
- [**1. Install**](#1-install)
- [**2. How to Run**](#2-how-to-run)
  * [**2.1. Basic Usage**](#21-basic-usage)
  * [**2.2. Output**](#22-output)

------------------------------------------------------------------------

## **Overview**
-----------------

The following figure shows the workflow for SparseDOSSA.

[![SparseDOSSA.png](https://github.com/biobakery/biobakery/blob/master/images/119511738-SparseDOSSA.png)](https://github.com/biobakery/biobakery/blob/master/images/119511738-SparseDOSSA.png)

------------------------------------------------------------------------

## **1. Install**
------------------

SparseDOSSA can be installed and run from a Docker image. Please note,
if you are using bioBakery (Vagrant VM or Google Cloud) you do not need
to install SparseDOSSA because the tool and its dependencies are already
installed.

Install with Docker: `$ docker run -it biobakery/sparsedossa bash`

If you would like to install from source, refer to the [SparseDOSSA user
manual](https://bitbucket.org/biobakery/sparsedossa) for the
pre-requisites/dependencies and installation instructions.

## **2. How to Run**
---------------------

### **2.1. Basic Usage**
------------------------

This section presents some basic usages of SparseDOSSA.

SparseDOSSA's hierarchical model is calibrated using the [PRISM
dataset](https://www.dropbox.com/s/akgv0bv8bbpzcqo/prism.tsv?dl=0) by
default. If you have your own reference dataset and would like to
simulate data based on it, please follow the example below. Your dataset
must be in a QIIME OTU table format, that is taxonomic units in rows and
samples in columns, with each cell indicates the observed counts. Assume
the file is *reference\_OTU.txt*, using the following command, we can
simulate microbiome dataset that has the same dimension and follows
similar patterns with *reference\_OTU.txt*:

    $ synthetic_datasets_script.R -c reference_OTU.txt

Here is a basic example of simulating dataset with 150 features (OTUs),
180 samples and 10 metadata for each type (binary, quaternary and
continuous), without any correlation structure. We use the default model
parameters:

    $ synthetic_datasets_script.R -f 150 -n 180 -p 10

If we want to add feature-metadata correlation, with 2% of the features
spiked and each spiked feature correlated with one randomly selected
metadata, we can use:

    $ synthetic_datasets_script.R -f 150 -n 180 -i 2 -k 0.02 -p 10

You can also simulate dataset with feature-feature correlation only.
Assume each spiked feature is correlated with two other randomly
selected features and 10 of the features are spiked:

    $ synthetic_datasets_script.R -f 50 -b 10 -m 2 -n 10 -p 10 --runBugBug

As an final example to show sparseDOSSA can replicate results in
previous literature, we choose to benckmark CSS normalization introduced
in metagenomeSeq (Paulson, et al, 2013). We use their testing dataset to
calibrate our model and introduce binary association to emulate the
cluster structure present in the original dataset. The mice dataset can
be found
[here](https://www.dropbox.com/s/e1jlinzqnkyyrh5/mouse_raw.pcl?dl=0).
Assume the data file is \$mice.txt\$, the command we used to simulate
the data is:

    $ synthetic_datasets_script.R -c mice.txt -m 1 -p 10

### **2.2. Output**
--------------------

For each simulation using default model parameters, SparseDOSSA will
produce three txt files: *SyntheticMicrobiome.pcl*,
*SyntheticMicrobiome-Counts.pcl*,
*SyntheticMicrobiomeParameterFile.txt*. The first two files contain the
actual microbiome abundance data and the third file records values of
model parameters, diagnostic information and spike-in assignment.

**SyntheticMicrobiome.pcl**

This file records the synthetic microbiome data for null community (no
spike-in and outliers), outlier-added community without spike-in and
final spiked data. We put samples in columns and features in rows. The
first chunk of the file is metadata, with row names **Metdata**. The
second chunk is for null community, with row names
**Feature\_Lognormal**. The third chunk is for outlier-introduced
community, with row names **Feature\_Outlier**. The last chunk is for
spiked data, with row names **Feature\_spike**. This file records
relative abundance data.

> ![Sparse.png](https://github.com/biobakery/biobakery/blob/master/images/3838561178-Sparse.png)

**SyntheticMicrobiome-Counts.pcl**

This file has the same organization as *SyntheticMicrobiome.pcl* but
records raw counts data.

> ![image](https://github.com/biobakery/biobakery/blob/master/images/3608657860-simulation-results-counts.png)
>
> > alt
> >
> > :   simulation-results-counts.png
> >
**SyntheticMicrobiomeParameterFile.txt**

This file records diagnostic information and values of model paramters
as well as the spike-in assignment. The most part of this file is used
only for debugging. Users can focus on lines after **Minimum Spiked-in
Samples**. Those lines record which metadata are correlated with which
feature. The format is all metadata that are correlated with a specific
features are listed under the name of the feature.

> ![simulation-results-parameter.png](https://github.com/biobakery/biobakery/blob/master/images/195178034-simulation-results-parameter.png)
