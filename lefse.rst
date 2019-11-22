**LEfSe Tutorial**
==============

LEfSe (Linear discriminant analysis Effect Size) determines the features (organisms, clades, operational taxonomic units, genes, or functions) most likely to explain differences between classes by coupling standard tests for statistical significance with additional tests encoding biological consistency and effect relevance.

LEfSe is available as a `Galaxy module <http://huttenhower.org/galaxy/>`_, a Conda formula, a Docker image, and included in bioBakery (VM and cloud). For additional information, please refer to the `LEfSe paper <http://www.ncbi.nlm.nih.gov/pubmed/21702898>`_.


We provide support for LEfSe users. Please join our `Google group <https://groups.google.com/forum/#!forum/lefse-users>`_ designated specifically for LEfSe users. Feel free to post any questions on the google group by posting directly or emailing `lefse-users@googlegroups.com <mailto: lefse-users@googlegroups.com>`_.

----

.. contents::

-----

**Overview**
----------------

The following figure shows LEfSe's workflow.

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/2985856989-LEfSe.png
   :alt: LEfSe.png
   :target: https://github.com/biobakery/biobakery/blob/master/images/images/2985856989-LEfSe.png
   :height: 300
   :scale: 100


----

**1. LEfSe (Galaxy)**
-----------------------

For the purpose of this tutorial we will be using a sample input file (`hmp_small_aerobiosis.txt <https://bitbucket.org/biobakery/biobakery/raw/tip/demos/biobakery_demos/data/lefse/input/hmp_small_aerobiosis.txt>`_).

* Go to the Huttenhower Galaxy Server: `http://huttenhower.sph.harvard.edu/galaxy/ <http://huttenhower.sph.harvard.edu/galaxy/>`_
* Click on the ``Get Data -> Upload File`` link on the left pane and upload the demo file (`hmp_small_aerobiosis.txt <https://bitbucket.org/biobakery/biobakery/raw/tip/demos/biobakery_demos/data/lefse/input/hmp_small_aerobiosis.txt>`_). You can do this by clicking on the ``Browse`` button, selecting the demo file, and then pressing the ``Start`` button. Select the format ``tabular``.

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/3266810747-Screenshot%20from%202017-09-01%2018-41-15.png

* Click on the ``LEfSe -> Format Data for LEfSe`` link on the left pane, and select the specific rows for Class, Subclass and Subjects in your file, and press the ``Execute`` button as shown below:

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/2001597285-format_lefse_graphlan.png
   :alt: format_lefse_graphlan.png
   :height: 300
   :scale: 100

* Click on the ``LEfSe -> LDA Effect Size (LEfSe)`` link on the left pane, and select parameter values according to your analysis requirements. Press ``Execute``, when done.

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/1973367308-lda_lefse_graphlan.png
   :alt: lda_lefse_graphlan.png
   :height: 300
   :scale: 100

* Once complete, you may now plot the LEfSe results, by click on the ``LEfSe -> Plot LEfSe Results`` link on the left pane, and press the ``Execute`` button as shown below:

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/2471592795-plot_lefse_graphlan.png
   :alt: plot_lefse_graphlan.png
   :height: 300
   :scale: 100

* This will produce a figure, that will look like as shown below (To visualize the figure in the browser, click on the ``Eye`` symbol against the resulting output in the right pane).

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/2404748873-plotii_lefse_graphlan.png
   :alt: plotii_lefse_graphlan.png
   :height: 300
   :scale: 100

* To plot a cladogram of your results, you may click on the ``Plot Cladogram`` link on the left pane, and press the ``Execute`` button when ready.

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/1957816832-clad_lefse_graphlan.png
   :alt: clad_lefse_graphlan.png
   :height: 300
   :scale: 100

* This action will produce a cladogram, as shown below:

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/4022640217-cladii_lefse_graphlan.png
   :alt: cladii_lefse_graphlan.png
   :target: https://github.com/biobakery/biobakery/blob/master/images/images/4022640217-cladii_lefse_graphlan.png
   :height: 300
   :scale: 100

You may also plot differential features or one feature. Please refer to the `LEfSe documentation <https://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial>`_ for more information.

----

**2. LEfSe (Conda/Docker/VM)**
--------------------------

LEfSe can be installed with Conda or run from a Docker image. Please note, if you are using bioBakery (Vagrant VM or cloud) you do not need to install LEfSe because the tool and its dependencies are already installed. 

Install with Conda: ``$ conda install -c biobakery lefse``

Install with Docker: ``$ docker run -it biobakery/lefse bash`` 

If you would like to install from source, refer to the `LEfSe documentation <https://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial>`_ (Step 4).

For the purpose of this tutorial we will be using a `sample input file: hmp_small_aerobiosis.txt <http://huttenhower.sph.harvard.edu/webfm_send/129>`_ depicting the general format of the input file (two rows of metadata, one row of sample names and the corresponding microbial abundance table).

* Run the following command to format the input file (hmp_small_aerobiosis.txt). This will generate a file (hmp_aerobiosis_small.in). 

.. sourcecode:: Python

    $ format_input.py hmp_aerobiosis_small.txt hmp_aerobiosis_small.in -c 1 -s 2 -u 3 -o 1000000


* Run the following command, passing the file generated in the previous step as input. This will generate a file (hmp_aerobiosis_small.res) consisting of LEfSe analysis results.

.. sourcecode:: Python

    $ run_lefse.py hmp_aerobiosis_small.in hmp_aerobiosis_small.res

----

**3. Visualization**
---------------------

To visualize the results, LEfSe provides a couple of options. For all the options you will need the output from run_lefse.py (in this case: *hmp_aerobiosis_small.res*)

* To plot the results of the LEfSe analysis generated from the previous step, run the following command.

.. sourcecode:: Python

    $ plot_res.py hmp_aerobiosis_small.res hmp_aerobiosis_small.png

* This will produce a figure as shown below:

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/4185706318-hmp_aerobiosis_small.png
   :alt: hmp_aerobiosis_small.png
   :target: https://github.com/biobakery/biobakery/blob/master/images/images/4185706318-hmp_aerobiosis_small.png
   :height: 300
   :scale: 100

* You may also choose to visualize the results in a Cladogram. Run the following command to generate the Cladogram figure. This will use the LEfSe results file generated previously.

.. sourcecode:: Python

    $ plot_cladogram.py hmp_aerobiosis_small.res hmp_aerobiosis_small.cladogram.png --format png

* The resulting figure is shown below.

.. image:: https://github.com/biobakery/biobakery/blob/master/images/images/2429145998-hmp_aerobiosis_small.cladogram.png
   :alt: hmp_aerobiosis_small.cladogram.png
   :target: https://github.com/biobakery/biobakery/blob/master/images/images/2429145998-hmp_aerobiosis_small.cladogram.png
   :height: 300
   :scale: 80

------

**Notes**
------

For information on more options, and further analyses, please refer to Step 4 in the `MetaPhlAn Pipeline Tutorials <http://bitbucket.org/nsegata/metaphlan/wiki/MetaPhlAn_Pipelines_Tutorial>`_.