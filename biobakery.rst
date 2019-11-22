BioBakery Guide
===============

The Biobakery is the virtual machine image, package repository, and packaging
toolchain that package and distribute the Huttenhower Lab's Tools.

------------------------------------------------------------------------------

.. contents::

------------------------------------------------------------------------------


Getting Biobakery
=================

For the impatient:

     1. Install `Vagrant <http://www.vagrantup.com/>`_

     2. Save the `Biobakery Vagrantfile
	<http://huttenhower.sph.harvard.edu/biobakery-shop/vagrant/gui/vagrantfile/Vagrantfile>`_
	to a directory where you want to install the Biobakery.

     3. Run ``vagrant up`` on the command line in the same directory
	you saved the Vagrantfile from step 2.


That's it! Use the ``vagrant`` command line tool to manage
Biobakery. ``vagrant up`` turns on the Biobakery virtual machine and
``vagrant halt`` shuts it down.

For further reading on using the Vagrant tool, please refer to their
well written `documentation
<http://docs.vagrantup.com/v2/getting-started/>`_.

To use the slimmer, non-gui version of the Biobakery, consider
following the advanced-usage_ tutorial.



Components
==========

Virtual Machine Image
_____________________

The Biobakery image is a basic, Ubuntu 12.04 desktop virtualbox image.
It comes pre-installed with an ever-growing set of pre-installed
`tools <https://bitbucket.org/biobakery/biobakery/wiki/Home>`_.



Package Repository
__________________

The Biobakery package repository is a debian package repository; it
serves up the Huttenhower Lab's tools in a ready-to-use,
Debian-friendly (And thus Ubuntu-friendly), format. 

To download software from the Biobakery repository, add the following
lines to your ``/etc/apt/sources.list``

::

   # Don't forget to sudo apt-get update!
   deb http://huttenhower.sph.harvard.edu/biobakery-shop/deb-packages ./

Once added, the software in the repository is ready for use; just run
``sudo apt-get update``, and the many package installing tools are
available to install any or all of the Huttenhower Lab's tools.


Packaging Tools 
________________

The software packages for the Biobakery are simply debian software
packages.  In crafting these packages, we've found and automated
several of the menial tasks common to our projects.  Usage of these
tools are detailed in the tutorial section for adding a new tool to
the Biobakery; see tool-tutorial_.



Tutorials
=========


.. _advanced-usage:


Advanced Biobakery usage
________________________

Biobakery uses Vagrant for manipulating and packaging virtual
machines. Biobakery is just a virtualbox managed by Vagrant, so the
`Vagrant documentation <http://docs.vagrantup.com/v2/cli/index.html>`_
is a helpful reference.


Building Biobakery from the base Ubuntu image
---------------------------------------------

1. Install `Vagrant <http://www.vagrantup.com/>`_

2. Check out and change directory into the most recent Biobakery
   Vagrant files:

  .. sourcecode:: bash
 
   hg clone https://bitbucket.org/biobakery/biobakery
   cd biobakery/vagrant/biobakery

3. ``vagrant up``

**Note:** If you'd like to run Biobakery without a GUI, use the
Vagrantfile under ``biobakery/vagrant/biobakery-nogui``.  Similarly,
if you'd like to run Biobakery on Amazon's EC2, use the Vagrantfile
under ``biobakery/vagrant/biobakery-aws``.


Running a slimmer Biobakery without a gui
-----------------------------------------

Installing the Biobakery without a GUI is as simple as doing ``vagrant
up`` under a different directory:

.. sourcecode:: bash

    hg clone https://bitbucket.org/biobakery/biobakery
    cd biobakery/vagrant/biobakery-nogui

    # Now let vagrant do its thing
    vagrant up


Running Biobakery on Amazon EC2
-------------------------------

The Biobakery-nogui can be run on Amazon EC2, too.

First, you'll need to install the ``vagrant-aws`` plugin for vagrant. 
This is as easy as typing the below into your friendly terminal:

.. sourcecode:: bash

    vagrant plugin install 'vagrant-aws'


Then you'll need a few bits of information before launching your own
Biobakery instance:

    - AWS_KEYPAIR_NAME: An SSH keypair setup with AWS. Specifically,
      the name by which Amazon knows that keypair
    - PATH_TO_SSH_PRIVATE_KEY: The location on disk of your private
      key associated with the AWS_KEYPAIR_NAME
    - AWS_ACCESS_KEY_ID: The access key you got by signing up with AWS
    - AWS_SECRET_ACCESS_KEY: The secret key given to you by AWS


With these bits of information in hand, launching a Biobakery EC2
instance should seem like a familiar process:

.. sourcecode:: bash

    hg clone https://bitbucket.org/biobakery/biobakery
    cd biobakery/vagrant/biobakery-aws

    # Now edit the Vagrant file in this directory with your favorite
    # text editor. (Not a word processor like Word or LibreOffice! Use
    # notepad if you need to). 
    # Set the ALL_UPPERCASE_CONSTANTS near the top of the file to
    # match your particular environment.

    # Finished editing? Go, vagrant, go.
    vagrant up --provider aws


.. _tool-tutorial:

Adding a new tool to the Biobakery
__________________________________

The Biobakery has a number of tools that ease many of our
commonly-found packaging woes. As an outline of these tools, below is
a tutorial for adding a new hypothetical tool, Pmcounter.

This tutorial assumes the use of a Debian-based, Linux operating
system and a small amount of command-line courage.

Like many of the other tools used in the Huttenhower Lab, Pmcounter is a
python script. It's a simple script that says how many papers exist
for a given organism on Pubmed; here's the source:

.. sourcecode:: python

   import sys
   import re
   
   import requests

   try:
       organism = sys.argv[1]
   except:
       print >> sys.stderr, "Need an organism, please"
       sys.exit(1)

   url = "http://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi"

   response = requests.get(url, 
                           params={ "db": "pubmed", "term":organism })

   hits = re.search(r'<Count>([0-9]+)</Count>', response.text)
   if not hits:
       print "No Hits for ", organism
   else:
       print "Pubmed has %s papers on that organism" % hits.group(0)


We'll name this script ``pmcounter.py``.
For reference, this script is kept in a bitbucket `repository
<https://bitbucket.org/rschwager-hsph/pmcounter>`_ 


Packaging Pmcounter
-------------------

The first step to getting Pmcounter into the Biobakery is packaging. 
Under the Biobakery's `Bitbucket repository
<https://bitbucket.org/biobakery/biobakery/src>`_, the ``bread`` 
directory contains a tool and a set of examples for making scripts
into packages.

Start by cloning the Biobakery repository.
Note: If you don't already have Mercurial, get it from your package manager
or from the `download page <http://mercurial.selenic.com/downloads>`_.

.. sourcecode:: bash

   hg clone https://bitbucket.org/biobakery/biobakery


Next, you'll need to install a few prerequisites:

.. sourcecode:: bash

   sudo apt-get -y install build-essential devscripts debhelper dch


For the script you'd like to add, make sure that

- The script lives in a bitbucket repository somewhere
- The repository is accessable through mercurial
- The repository is tagged at some version


Now ``cd`` into the biobakery's ``bread`` directory. This directory
contains a number of 'bread' files and a python script by which one
can generate said files. A bread file is an INI file that
``bread_factory.py`` reads to generate a package. Essentially, fill
out a bread file, run the bread_factory, and get your package.

The bread file for pmcounter.py looks like this:

::

   [Tool]
   Name: pmcounter
   Repository: https://bitbucket.org/rschwager-hsph/pmcounter
   Version(Tag): 0.1
   Email: schwager@hsph.harvard.edu
   Webpage: https://bitbucket.org/rschwager-hsph/pmcounter
   Copyright: Randall Schwager
   CopyrightYear: 2013
   Dependencies: python (>= 2.7), python-requests
   Description(<60char): Count hits on pubmed
   Description(Longer): Using Pubmed's cgi interface, run a search and print the number of hits for the search query
   CommandlineScripts: pmcounter/pmcounter.py

Finally, run ``python bread_factory.py`` and let it build up the
package. If all goes according to plan, it should produce a single
package in the current directory that provides all scripts described
in all bread files.


Publishing The Package
----------------------

The next step along the road to making Pmcounter widely available is
publishing the package to the biobakery debian package repository,
biobakery.bitbucket.org.

The process is five straightforward steps:

.. sourcecode:: bash

   # 1. Start by cloning the deb repository
   hg clone https://bitbucket.org/biobakery/biobakery.bitbucket.org

   # 2. Pull down existing debs from the current repository
   cd biobakery.bitbucket.org/deb-packages
   ./sync.sh
   
   # 3. Move the package created earlier into the (current) deb-packages
   #     directory
   mv -iv /WHEREVER_THAT_DEB_IS/pmcounter_20131201.precise_amd64.deb .

   # 4. Execute the import.sh script to update the deb repository's metadata.
   #    Otherwise, nobody will know that the repo has new packages.
   ./import.sh

   # 5. Push the new debs back to the repository to make it live
   ./update.sh


Using The Package on the Virtual Image
--------------------------------------

Once the new packages are live on the deb repository, newly created
virtual machine should pick up the new packages and ``apt-get
install`` them automatically during the initial setup process.
Virtual machines, or any other machine that subscribes to the deb
repository will need to run ``apt-get update && apt-get upgrade`` to
update to the most recent version.

Packages are installed on the virtual machines by name. For example,
in the biobakery-nogui virtualmachine, metaphlan is installed with
``apt-get install metaphlan``. Thus, if you are adding a new package
and would like to add the package to future distributions of virtual
machines, edit the setup.sh script associated with the Vagrantfile in
question.

So to extend the pmcounter example above, add ``apt-get install -y
pmcounter`` to ``biobakery/vagrant/biobakery-aws/setup.sh`` to have
pmcounter installed on all new biobakery-aws instances provisioned
with the updated setup.sh script.  Current Biobakery users can simply
run ``apt-get install pmcounter`` to install pmcounter.


Packaging a New Virtual Image
-----------------------------

Once you've built virtual image using the steps documented in the
`Building Biobakery from the base Ubuntu image`_ section and the
vagrant docs, use the ``vagrant package`` command to package up the
current image for public consumption.

Note: 
    The ``vagrant package`` command will package up the virtual
    machine in its current state (as-is).  Be sure that you've built
    the image from the ground up by following the `Building Biobakery
    from the base Ubuntu image`_ section before packaging the image.

    The ``vagrant up`` build process should be able to run once and
    produce a ready-to-go virtual image.  Changing or adding new steps
    in the build process (e.g. by editing setup.sh) should be tested
    by running ``vagrant destroy -f`` then ``vagrant up`` to ensure
    this one-run behavior.

Here's an example of packaging the GUI-flavored Biobakery iamge:

.. sourcecode:: bash

   # make sure that the virtual machine is shut down first
   vagrant halt

   # now package
   vagrant package \
       --output biobakery.box \
       --include README.html,\
                 WELCOME.pdf,\
		 bioBakeryWallpaper.png,\
		 bioBakeryWallpaper.pptx


Now that the new image is packaged, it's ready to be distributed to
the world. Check out `Releasing a New Virtual Image`_ for details on
this process.


Releasing a New Virtual Image
-----------------------------

Similar to `Publishing the Package`_, adding a new image to the
public-facing repository is carried out by using a few shell commands:

.. sourcecode:: bash

   # 1. Clone the public repo files if you haven't yet
   hg clone https://bitbucket.org/biobakery/biobakery.bitbucket.org

   # 2. Change directory into the vagrant section and sync
   cd biobakery.bitbucket.org/vagrant
   ./sync.sh
   
   # 3. Move the image created earlier into the appropriate directory
   mv -iv /WHEREVER_THAT_IMG_IS/biobakery.box gui/

   # 4. Push the new images back to the repository to make it live
   ./update.sh
