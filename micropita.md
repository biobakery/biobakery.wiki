**microPITA Tutorial**
======================

[microPITA](http://huttenhower.sph.harvard.edu/micropita) (microbiomes:
Picking Interesting Taxonomic Abundance) is a computational tool
enabling sample selection in two-stage (tiered) studies. Using two-stage
designs can more efficiently allocate resources, reducing study costs,
and maximizing the use of samples.

microPITA is available as a [Galaxy
module](http://huttenhower.org/galaxy/), a Docker image, and included in
bioBakery (VM and cloud). For additional information, please refer to
the [microPITA paper](http://www.ncbi.nlm.nih.gov/pubmed/23949665).

We provide support for microPITA users. Please join our Google group
designated specifically for [microPITA
users](https://groups.google.com/forum/#!forum/micropita). Feel free to
post any questions on the google group by posting directly or emailing
[<micropita-users@googlegroups.com>](mailto:micropita-users@googlegroups.com).

------------------------------------------------------------------------

Table of contents

- [**Overview**](#overview)
- [**1. microPITA (Galaxy module)**](#1-micropita--galaxy-module-)
- [**2. microPITA (Docker/VM)**](#2-micropita--docker-vm-)
- [**Notes**](#notes)

------------------------------------------------------------------------

## **Overview**
------------

The following figure shows the workflow for microPITA.

[![microPITA.png](https://github.com/biobakery/biobakery/blob/master/images/1222762766-microPITA.png)](https://github.com/biobakery/biobakery/blob/master/images/1222762766-microPITA.png)

------------------------------------------------------------------------

## **1. microPITA (Galaxy module)**
--------------------------------

microPITA requires a PCL or BIOM input file. For further information on
details of format, please refer to the [microPITA user
manual](https://bitbucket.org/biobakery/micropita). For the purpose of
this tutorial we will be using a sample input file
[Test.pcl](https://bitbucket.org/biobakery/micropita/raw/tip/input/Test.pcl)
depicting the general format of the input file.

-   Go to the Huttenhower Galaxy Server:
    [<http://huttenhower.sph.harvard.edu/galaxy/>](http://huttenhower.sph.harvard.edu/galaxy/)
-   Click on the `Get Data -> Upload File` link on the left pane and
    upload the demo file
    [Test.pcl](https://bitbucket.org/biobakery/micropita/raw/tip/input/Test.pcl).
    You can do this by clicking on the `Browse` button, selecting the
    demo file, and then pressing the `Start` button. Select the format
    `micropita`.

![image](https://github.com/biobakery/biobakery/blob/master/images/3266810747-Screenshot%20from%202017-09-01%2018-41-15.png)

-   Click on the `microPITA -> Run` link on the left pane.
    -   Select the input data from the `Input file` drop-down menu.
    -   Specify the last metadata row in the sample, after which the
        microbial species are listed. For this demo, select `Label`.
    -   Select the sample selection method from the `Select method`
        drop-down menu. For this demo, select `representative`.
    -   Click on Execute

![image](https://github.com/biobakery/biobakery/blob/master/images/3783979542-Screenshot%20from%202017-09-05%2018-40-14.png)

The results will appear on the right pane. You may proceed with viewing
it (by clicking on the Eye symbol) or downloading it on your computer
(by clicking on the Save symbol). The output file will depict the
samples that are representative of the survey.

------------------------------------------------------------------------

## **2. microPITA (Docker/VM)**
----------------------------

microPITA can be installed and run from a Docker image. Please note, if
you are using bioBakery (Vagrant VM or cloud) you do not need to install
microPITA because the tool and its dependencies are already installed.

Install with Docker: `$ docker run -it biobakery/micropita bash`

If you would like to install from source, refer to the [microPITA user
manual](http://bitbucket.org/biobakery/micropita) for the dependencies
and installation instructions.

To run MicroPITA:

-   Open a terminal and create an input folder.
-   Place the [sample input
    file](https://bitbucket.org/biobakery/micropita/src/fc3acbfff810ca9e226e1b75a61114d7467dd1ea/input/Test.pcl?at=default)
    in the input folder, and run the following command:

        $ MicroPITA.py --lastmeta Label -m representative input/Test.pcl output.txt

This will generate an output.txt file containing the results.

For further analysis options and more information, please refer to the
detailed
[documentation](http://bitbucket.org/biobakery/micropita/overview).

------------------------------------------------------------------------

## **Notes**
---------

Please visit <http://huttenhower.sph.harvard.edu/micropita> for more
information
