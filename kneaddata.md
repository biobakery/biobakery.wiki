**KneadData Tutorial** 
===================

[KneadData](http://huttenhower.sph.harvard.edu/kneaddata) is a tool designed to perform quality control on metagenomic sequencing data, especially data from microbiome experiments. This tool aims to perform
principled in silico separation of bacterial reads from these "contaminant" reads, be they from the host, from bacterial 16S sequences, or other user-defined sources.

**[KneadData User Manual](https://github.com/biobakery/kneaddata) || [KneadData bioBakery Support Forum](https://forum.biobakery.org/c/Infrastructure-and-utilities/KneadData/8)**

Please report any issues on the [KneadData Issues page](http://bitbucket.org/biobakery/kneaddata/issues).

------------------------------------------------------------------------

**Overview**
============

------------------------------------------------------------------------

**1. Install**
==============

KneadData can be installed with Conda, PyPi,run from a Docker image or manually. Please
note that if you are using [bioBakery (Vagrant VM or Google Cloud)](https://github.com/biobakery/biobakery/wiki/biobakery_basic), you do not
need to install KneadData because the tool and its dependencies are
already installed.

##### Install with PyPi: 
`$ pip install kneaddata`

##### Install with Conda: 
`$ conda install -c biobakery kneaddata`

##### Install with Docker: 
`$ docker run -it biobakery/kneaddata bash`

##### Install from source: 
**STEP 1 :**  `$ git clone https://github.com/biobakery/kneaddata.git`
**STEP 2 :**  `$ python setup.py install`


**Under construction: Check back soon for more updates!**

