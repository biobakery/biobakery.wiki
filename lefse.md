**LEfSe Tutorial**
==============

LEfSe (Linear discriminant analysis Effect Size) determines the features
(organisms, clades, operational taxonomic units, genes, or functions)
most likely to explain differences between classes by coupling standard
tests for statistical significance with additional tests encoding
biological consistency and effect relevance.

LEfSe is available as a [Galaxy module](http://huttenhower.org/galaxy/),
a Conda formula, a Docker image, and included in bioBakery (VM and
cloud). For additional information, please refer to the [LEfSe
paper](http://www.ncbi.nlm.nih.gov/pubmed/21702898).

We provide support for LEfSe users. Please join our [Google
group](https://groups.google.com/forum/#!forum/lefse-users) designated
specifically for LEfSe users. Feel free to post any questions on the
google group by posting directly or emailing
[<lefse-users@googlegroups.com>](mailto:%20lefse-users@googlegroups.com).

------------------------------------------------------------------------

Table of contents
- [**Overview**](#overview)
- [**1. LEfSe (Galaxy)**](#1-lefse--galaxy-)
- [**2. LEfSe (Conda/Docker/VM)**](#2-lefse--conda-docker-vm-)
- [**3. Visualization**](#3-visualization)
- [**Notes**](#notes)

------------------------------------------------------------------------

## **Overview**

The following figure shows LEfSe's workflow.

[![LEfSe.png](https://github.com/biobakery/biobakery/blob/master/images/2985856989-LEfSe.png)](https://github.com/biobakery/biobakery/blob/master/images/2985856989-LEfSe.png)

------------------------------------------------------------------------

## **1. LEfSe (Galaxy)**

For the purpose of this tutorial we will be using a sample input file
([hmp\_small\_aerobiosis.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/lefse/input/hmp_small_aerobiosis.txt)).

-   Go to the Huttenhower Galaxy Server:
    [<http://huttenhower.sph.harvard.edu/galaxy/>](http://huttenhower.sph.harvard.edu/galaxy/)
-   Click on the `Get Data -> Upload File` link on the left pane and
    upload the demo file
    ([hmp\_small\_aerobiosis.txt](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/lefse/input/hmp_small_aerobiosis.txt)).
    You can do this by clicking on the `Browse` button, selecting the
    demo file, and then pressing the `Start` button. Select the format
    `tabular`.

![image](https://github.com/biobakery/biobakery/blob/master/images/3266810747-Screenshot%20from%202017-09-01%2018-41-15.png)

-   Click on the `LEfSe -> Format Data for LEfSe` link on the left pane,
    and select the specific rows for Class, Subclass and Subjects in
    your file, and press the `Execute` button as shown below:

![format\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/2001597285-format_lefse_graphlan.png)

-   Click on the `LEfSe -> LDA Effect Size (LEfSe)` link on the left
    pane, and select parameter values according to your analysis
    requirements. Press `Execute`, when done.

![lda\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/1973367308-lda_lefse_graphlan.png)

-   Once complete, you may now plot the LEfSe results, by click on the
    `LEfSe -> Plot LEfSe Results` link on the left pane, and press the
    `Execute` button as shown below:

![plot\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/2471592795-plot_lefse_graphlan.png)

-   This will produce a figure, that will look like as shown below (To
    visualize the figure in the browser, click on the `Eye` symbol
    against the resulting output in the right pane).

![plotii\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/2404748873-plotii_lefse_graphlan.png)

-   To plot a cladogram of your results, you may click on the
    `Plot Cladogram` link on the left pane, and press the `Execute`
    button when ready.

![clad\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/1957816832-clad_lefse_graphlan.png)

-   This action will produce a cladogram, as shown below:

[![cladii\_lefse\_graphlan.png](https://github.com/biobakery/biobakery/blob/master/images/4022640217-cladii_lefse_graphlan.png)](https://github.com/biobakery/biobakery/blob/master/images/4022640217-cladii_lefse_graphlan.png)

You may also plot differential features or one feature. Please refer to
the [LEfSe
documentation](https://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial)
for more information.

------------------------------------------------------------------------

## **2. LEfSe (Conda/Docker/VM)** 

LEfSe can be installed with Conda or run from a Docker image. Please
note, if you are using bioBakery (Vagrant VM or cloud) you do not need
to install LEfSe because the tool and its dependencies are already
installed.

Install with Conda: `$ conda install -c biobakery lefse`

Install with Docker: `$ docker run -it biobakery/lefse bash`

If you would like to install from source, refer to the [LEfSe
documentation](https://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial)
(Step 4).

For the purpose of this tutorial we will be using a [sample input file:
hmp\_small\_aerobiosis.txt](http://huttenhower.sph.harvard.edu/webfm_send/129)
depicting the general format of the input file (two rows of metadata,
one row of sample names and the corresponding microbial abundance
table).

-   Run the following command to format the input file
    (hmp\_small\_aerobiosis.txt). This will generate a file
    (hmp\_aerobiosis\_small.in). :

        $ format_input.py hmp_aerobiosis_small.txt hmp_aerobiosis_small.in -c 1 -s 2 -u 3 -o 1000000

-   Run the following command, passing the file generated in the
    previous step as input. This will generate a file
    (hmp\_aerobiosis\_small.res) consisting of LEfSe analysis results.:

        $ run_lefse.py hmp_aerobiosis_small.in hmp_aerobiosis_small.res

------------------------------------------------------------------------

## **3. Visualization**

To visualize the results, LEfSe provides a couple of options. For all
the options you will need the output from run\_lefse.py (in this case:
*hmp\_aerobiosis\_small.res*)

-   To plot the results of the LEfSe analysis generated from the
    previous step, run the following command.:

        $ plot_res.py hmp_aerobiosis_small.res hmp_aerobiosis_small.png

-   This will produce a figure as shown below:

[![hmp\_aerobiosis\_small.png](https://github.com/biobakery/biobakery/blob/master/images/4185706318-hmp_aerobiosis_small.png)](https://github.com/biobakery/biobakery/blob/master/images/4185706318-hmp_aerobiosis_small.png)

-   You may also choose to visualize the results in a Cladogram. Run the
    following command to generate the Cladogram figure. This will use
    the LEfSe results file generated previously.:

        $ plot_cladogram.py hmp_aerobiosis_small.res hmp_aerobiosis_small.cladogram.png --format png

-   The resulting figure is shown below.

[![hmp\_aerobiosis\_small.cladogram.png](https://github.com/biobakery/biobakery/blob/master/images/2429145998-hmp_aerobiosis_small.cladogram.png)](https://github.com/biobakery/biobakery/blob/master/images/2429145998-hmp_aerobiosis_small.cladogram.png)

------------------------------------------------------------------------

## **Notes** 

For information on more options, and further analyses, please refer to
Step 4 in the [MetaPhlAn Pipeline
Tutorials](http://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial).
