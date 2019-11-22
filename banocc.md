**BAnOCC Tutorial**
===================

[BAnOCC](https://bitbucket.org/biobakery/banocc) (Bayesian Analysis of
Compositional Correlations) is a novel Bayesian model to infer
appropriate associations between features in compositional data.

Support is available from [the BAnOCC Google
Group](https://groups.google.com/forum/#!forum/banocc-users). Feel free
to join the group or to post any questions directly by emailing
[<banocc-user@googlegroups.com>](mailto:banocc-user@googlegroups.com).

------------------------------------------------------------------------

Table of Contents

- [**Overview**](#--overview--)
- [**1. Setup**](#--1-setup--)
  * [**1.1 Requirements**](#--11-requirements--)
  * [**1.2 Installation**](#--12-installation--)

------------------------------------------------------------------------

## **Overview**

[![BAnOCC.png](https://github.com/biobakery/biobakery/blob/master/images/3266724635-BAnOCC.png){height="300"}](https://github.com/biobakery/biobakery/blob/master/images/3266724635-BAnOCC.png)

------------------------------------------------------------------------

## **1. Setup**

### **1.1 Requirements**

-   [R software](https://www.r-project.org/) (version &gt;= 3.3)
-   Plus the following R packages: rstan, mvtnorm, coda, and stringr

### **1.2 Installation**

Install BAnOCC by first obtaining the source code. Then install the
dependencies and install the software. Run the following commands to
install BAnOCC and its dependencies. :

    $ git clone https://github.com/biobakery/banocc.git 
    $ R -q -e "install.packages(c('rstan', 'mvtnorm', 'coda', 'stringr'), repos='http://cran.r-project.org')"
    $ R CMD INSTALL banocc

**Under construction: Check back soon for more updates!**
