**bioBakery: Basic Usage**
==========================

The information that follows describes how to install and run bioBakery
(locally or in Google Cloud).

------------------------------------------------------------------------

Table of Contents

- [**1. Installation**](#--1-installation--)
  * [**1.1. Prerequisites**](#--11-prerequisites--)
  * [**1.2. Install bioBakery**](#--12-install-biobakery--)
  * [**1.3. Install bioBakery dependencies**](#--13-install-biobakery-dependencies--)
- [**2. Tool Suite**](#--2-tool-suite--)
- [**3. Shared folders**](#--3-shared-folders--)
- [**4. Demo analysis**](#--4-demo-analysis--)
- [**5. Upgrade bioBakery**](#--5-upgrade-biobakery--)
- [**6. Uninstall bioBakery**](#--6-uninstall-biobakery--)
- [**7. bioBakery in Google Cloud**](#--7-biobakery-in-google-cloud--)
  * [**7.1 SSH access**](#--71-ssh-access--)
  * [**7.2 Desktop access**](#--72-desktop-access--)
- [**8. bioBakery in Amazon EC2**](#--8-biobakery-in-amazon-ec2--)
  * [**8.1 SSH access**](#--81-ssh-access--)
  * [**8.2 Desktop access**](#--82-desktop-access--)

------------------------------------------------------------------------

## **1. Installation**

bioBakery can be installed on Linux, Mac, and Windows operating systems.
We recommend installing on a machine with at least 12 GB of RAM and 16
GB of available disk space.

### **1.1. Prerequisites**

Before you install bioBakery, please install the following software:

-   [VirtualBox](http://www.virtualbox.org/)

[![VirtualBox](https://www.virtualbox.org/graphics/vbox_logo2_gradient.png){height="160"}](http://www.virtualbox.org/)

-   [Vagrant](http://www.vagrantup.com/downloads.html)

[![Vagrant](https://github.com/biobakery/biobakery/blob/master/images/673140350-Screenshot%20from%202017-09-01%2012-26-07.png){height="160"}](http://www.vagrantup.com/downloads.html)

The current bioBakery was built with Vagrant 1.8.1 and VirtualBox
5.0.16\_RPMFusionr105871. It is compatible with VirualBox versions &lt;=
v5.1 but not with the latest VirtualBox major release (v5.2 2017-10-18).

### **1.2. Install bioBakery**

1.  Download and unpack
    [bioBakery](https://bitbucket.org/biobakery/biobakery/downloads/biobakery-v1.7.tar.gz)
2.  Run bioBakery by double clicking (or executing from the command
    line) the file for your operating system
    a.  Linux and MacOS: `start_biobakery.command`
        i.  When installing on Linux, if the double click opens the file
            in a text editor, go to "Files -&gt; Preferences -&gt;
            Behavior". Change the selection for "Executable Text Files"
            to "Ask each time". Then double click on the file and select
            "Run in Terminal" from the prompt.
    b.  Windows: `start_biobakery.bat`

Please note the first time you start bioBakery it will download and
extract the box. This might take about 30 minutes (depending on your
download rate) as the box is around 7.5 GB. When you start bioBakery in
the future, it should take much less time (\~30 seconds).

bioBakery will automatically be installed at `$HOME/biobakery` (
`%HOMEPATH%\biobakery\` on Windows ).

### **1.3. Install bioBakery dependencies**

Some dependencies of the bioBakery tool suite require licenses.
Therefore, they must be installed manually.

1.  Install USEARCH
    a.  Request a [USEARCH Linux
        License](http://www.drive5.com/usearch/download.html)
    b.  Install USEARCH (replace \$USEARCH\_URL with url in the license
        email)
        i.  `$ sudo wget -O /usr/local/bin/usearch $USEARCH_URL`
        ii. `$ sudo chmod +x /usr/local/bin/usearch`

------------------------------------------------------------------------

## **2. Tool Suite**

bioBakery currently includes the following tools in three categories.

Composition Analysis

1.  [HUMAnN2](http://huttenhower.sph.harvard.edu/humann2)
2.  [MelonnPan](http://huttenhower.sph.harvard.edu/melonnpan) `*`
3.  [MetaPhlAn2](http://huttenhower.sph.harvard.edu/metaphlan2)
4.  [PanPhlAn](https://bitbucket.org/CibioCM/panphlan/wiki/Tutorial)
5.  [PhyloPhlAn](http://huttenhower.sph.harvard.edu/phylophlan) `**`
6.  [PICRUSt](http://picrust.github.io/)
7.  [PPANINI](http://huttenhower.sph.harvard.edu/ppanini)
8.  [ShortBRED](https://huttenhower.sph.harvard.edu/shortbred)
9.  [StrainPhlAn](https://github.com/biobakery/biobakery/wiki/strainphlan)

Statistical Analysis

10. [Arepa](http://huttenhower.sph.harvard.edu/arepa) `**`
11. [CCREPE](http://huttenhower.sph.harvard.edu/ccrepe) `*`
12. [BAnOCC](http://huttenhower.sph.harvard.edu/banocc) `*`
13. [HAllA](http://huttenhower.sph.harvard.edu/halla)
14. [LEfSe](http://huttenhower.sph.harvard.edu/lefse)
15. [MaAsLin](http://huttenhower.sph.harvard.edu/maaslin)
16. [MicroPITA](http://huttenhower.sph.harvard.edu/micropita)
17. [SparseDOSSA](http://huttenhower.sph.harvard.edu/sparsedossa)

Infrastructure and Utilities

18. [AnADAMA2](http://huttenhower.sph.harvard.edu/anadama2)
19. [bioBakery
    workflows](http://huttenhower.sph.harvard.edu/biobakery_workflows)
20. [BreadCrumbs](http://huttenhower.sph.harvard.edu/breadcrumbs)
21. [GraPhlAn](http://huttenhower.sph.harvard.edu/graphlan)
22. [Hclust2](https://bitbucket.org/nsegata/hclust2)
23. [KneadData](http://huttenhower.sph.harvard.edu/kneaddata)

Most bioBakery tools (18 of 23) are installed with Linuxbrew in the
Linuxbrew default location at `$HOME/.linuxbrew` on the Vagrantbox and
at `/usr/local/` on the cloud images. Pure R packages (`*`) are
installed with R in the default folder of `/usr/local/`. Tools that
require users run from the source folder (`**`) are installed at `$HOME`
and are only included in the Vagrantbox (since it has a persistent user
of `vagrant`).

Run `$ brew list --versions` for a list of all installed Linuxbrew tools
and their version numbers.

------------------------------------------------------------------------

## **3. Shared folders**

By default, the bioBakery `/vagrant` folder becomes the shared folder
between the bioBakery VM (guest OS) and your local machine (host OS).
The shared folder on your local machine will be located at
`$HOME/biobakery`. Any files that you place in this folder will
automatically be accessible from the `/vagrant` folder in your bioBakery
VM.

For more information on shared folders, see the [advanced configuration
section on shared
folders](https://github.com/biobakery/biobakery/wiki/biobakery_advanced#rst-header-shared-folders).

------------------------------------------------------------------------

## **4. Demo analysis**

Once you have installed bioBakery the tool suite is ready for use on
your datasets. Please refer to the following demo for an example of how
to perform a [GraPhlAn](http://bitbucket.org/nsegata/graphlan)
visualization analysis.

1.  Start bioBakery (all steps that follow should be performed in the
    bioBakery environment)
2.  Open a terminal, by clicking on the `Terminal` icon on the left
    pane.

[![terminal icon.png](https://github.com/biobakery/biobakery/blob/master/images/2877195928-terminal%20icon.png){height="700"}](https://github.com/biobakery/biobakery/blob/master/images/2877195928-terminal%20icon.png)

3.  Run the GraPhlAn demo (all GraPhlAn commands run will be printed to
    the screen)
    a.  `$ biobakery_demos --tool graphlan --mode run --output ~/Desktop/vagrant/`
    b.  This should create output files. For your reference the
        generated cladogram is shown below.

![image](https://github.com/biobakery/biobakery/raw/master/demos/biobakery_demos/data/graphlan/output/merged_abundance.png)

For more information about how to use the other tools, please refer to
their documentation or the associated tutorials.

------------------------------------------------------------------------

## **5. Upgrade bioBakery**

We continue to improve the bioBakery experience for our users, which
involves adding new tools and updating existing tools. If you wish to
upgrade bioBakery to the latest version, please follow the instructions
below.

1.  [Uninstall the current
    bioBakery](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-uninstall-biobakery)
2.  [Install the latest version of
    bioBakery](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-installation)

If you would like to manually upgrade individual tools, please refer to
the section on [Installing individual bioBakery
tools](https://github.com/biobakery/biobakery/wiki/biobakery_advanced#rst-header-installing-individual-biobakery-tools)
.

------------------------------------------------------------------------

## **6. Uninstall bioBakery**

bioBakery can be uninstalled by removing the bioBakery Vagrant and
Virtualbox files. Before uninstalling, please move any data in the
shared `vagrant` folder you would like to keep. For more information
about shared folders, please refer to the [advanced configuration
section on shared
folders](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-shared-folders).

1.  Remove all bioBakery Vagrant files (the top level folder will
    contain the bioBakery Vagrantfile)
    a.  This folder is `$HOME/biobakery` ( `%HOMEPATH%\biobakery\` on
        Windows )
2.  Remove all bioBakery Virtualbox files
    a.  Open Virtualbox
    b.  Right click on the bioBakery VM
    c.  Select "Remove"
    d.  Then select "Delete all files"

------------------------------------------------------------------------

## **7. bioBakery in Google Cloud**

A public bioBakery Google Cloud image is available. To get started
running bioBakery in Google Cloud, create a [Google Cloud
Account](https://cloud.google.com) or login to an existing account then
follow these instructions. As of August 2017, running this instance for
8 hours is estimated to cost about \$1.00. For current costs, please
refer to the [Google Cloud Cost
Calculator](https://cloud.google.com/products/calculator).

1.  Create your own bioBakery image from the public image
    a.  From the left-hand menu select `Compute Engine -> Images`
    b.  From the Images page, select `Create Image`
    c.  On the Create an Image page, select the following and then click
        `Create`:
        i.  Name: `image-biobakery`
        ii. Source: `Cloud Storage file`
        iii. Cloud Storage file:
            `biobakery_bucket/biobakery_image_v1.6.tar.gz`
2.  Create your own bioBakery instance
    a.  From the left-hand menu select `Compute Engine -> VM Instances`
    b.  From the VM Instances page, select `Create Instance`
    c.  On the Create an Instance page, select the following and then
        click `Create`:
        i.  Machine type: `n1-standard-2`
            A.  This machine has 2 CPUs and 7.5 GB of RAM. The machine
                selected is the minimal configuration we suggest.
        ii. Boot disk -&gt; Your image: `image-biobakery` (this is the
            image created in the previous step)

### **7.1 SSH access**

1.  When your instance is ready, ssh to the instance by clicking on the
    `SSH` selection
    a.  A terminal window will appear containing a command prompt.
    b.  If there are any issues connecting to your instance with SSH,
        please refer to the Google Cloud documentation about [SSH
        access](https://cloud.google.com/compute/docs/ssh-in-browser#connecting_to_a_virtual_machine_instance)
        .
2.  In the SSH prompt, run the commands in the instructions to install
    [bioBakery dependencies that require
    licences](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-install-biobakery-dependencies).

### **7.2 Desktop access**

To access the bioBakery desktop, first connect with SSH and then follow
these instructions.

1.  Set up desktop access to your instance
    a.  Start the vncserver
        i.  From the SSH prompt for your instance run: `$ vncserver`
        ii. Remember the password you selected as it will be used to
            login to the machine.
    b.  Add a new firewall rule to allow desktop access
        i.  Go to `Networking -> Firewall rules -> Create rule`, select
            the following and click `Create`:
            A.  Source Filter: Allow from any source
            B.  Allowed protocols and ports: `tcp:5901`
        ii. This will only need to be done once as the rule will apply
            to all current and future instances.
2.  Use a VNCViewer to login to the bioBakery desktop
    a.  Install a VNCViewer ( we suggest [RealVNC
        Viewer](https://www.realvnc.com/download/viewer/) )
    b.  Start the VNCViewer and login to bioBakery with the following
        settings
        i.  Address: `Instance External IP Address : 5901`
            A.  Replace `Instance External IP Address` with the external
                IP address of your instance.
            B.  The external IP address of your instance is listed to
                the left of the `SSH` button.
        ii. Password: This is the password you selected when you started
            the vncserver

Please stop your bioBakery instance when it is not in use. As of June
2016, if an instance is not in use you will only be charged for the disk
space and not the instance.

Refer to the following Google Cloud documentation about [how to access
files from your cloud instance with your file
browser](https://cloud.google.com/compute/docs/instances/transfer-files#filebrowser)
.

------------------------------------------------------------------------

## **8. bioBakery in Amazon EC2**

A public bioBakery Amazon Machine Image (AMI) is available. To get
started running bioBakery in Amazon EC2, create a [Amazon Web Services
Account](https://aws.amazon.com/) or login to an existing account then
follow these instructions. As of August 2017, running this instance for
8 hours is estimated to cost about \$0.80. For current costs, please
refer to the [Amazon EC2 On Demand
Pricing](https://aws.amazon.com/ec2/pricing/on-demand/).

Create a bioBakery Amazon EC2 instance (from region `east1`) by
selecting "Launch Instance" from `Services -> EC2 -> Instances`. From
the "Community AMIs" list search for "biobakery" to find the public
bioBakery AMI. Select this AMI and then at minimum select `t2.large` (2
CPUs and 8GB memory; the min required to run the demos). Then click
"Review and Launch" to start the instance (by creating a new key pair or
using an existing key pair).

### **8.1 SSH access**

You can ssh directly to the instance using its IP address, the private
key (you selected when starting the instance), and the username
`ubuntu`. Refer to the Amazon EC2 instructions on [How to connect to
your instance with
SSH](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html).

Depending on the bioBakery tools you will be running, you might need to
install dependencies with licenses. In the SSH prompt, run the commands
in the instructions to install [bioBakery dependencies that require
licences](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-install-biobakery-dependencies).

### **8.2 Desktop access**

You can connect to your instance through a desktop by following the same
instructions as those for connecting to a [Google Cloud instance through
the
desktop](https://github.com/biobakery/biobakery/wiki/biobakery_basic#rst-header-desktop-access).
The only difference is for AWS you would update the firewall rules
through the "Security Groups". For detailed information refer to the
Amazon EC2 instructions on [Authorizing Inbound Traffic for Your Linux
Instances](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/authorizing-access-to-an-instance.html).
