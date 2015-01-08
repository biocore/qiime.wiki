Building the QIIME AMI (i.e., the QIIME Amazon Virtual Machine)
---------------------------------------------------------------

1. We begin with the StarCluster base x86_64 AMI. The latest StarCluster AMI can be found on the [StarCluster website](http://star.mit.edu/cluster/). For QIIME 1.9.0, we used ``ami-765b3e1f``. This is an Ubuntu 12.04 virtual machine.

1. Next, we launch an instance of that AMI (since the Amazon interface changes, we're assuming that the reader knows how to do that). We launch an ``m1.large`` for building the instance, which provides sufficient CPU, memory and storage for building and testing QIIME 1.9.0. Then, log into that instance over ``ssh``. 

1. Open ```/etc/apt/sources.list``` with a text editor. You can use your favorite text editor but we suggest _pico_ for simplicity. Note that at the bottom of the screen you will have the commands to save, exit, etc.:

    ```
    sudo pico /etc/apt/sources.list
    ```

    Uncomment the ``universe`` and ``multiverse`` repositories in this file.

    Add the following line to the bottom of this file in order to install a newer version of R than is available by default on the system:

    ```
    deb http://cran.rstudio.com/bin/linux/ubuntu precise/
    ```

    Save and close this file.

1. Update your system to retrieve the latest list of packages (this step is
especially important because we added new package repositories in the previous
step):

    ```
    sudo apt-get -y update
    ```

1. Remove openblas from the image. OpenBLAS would produce annoying warnings when any QIIME command was run (see [QIIME's #1704](https://github.com/biocore/qiime/issues/1704) for more detail):

    ```
    sudo apt-get -y remove libopenblas-base
    ```

1. Install QIIME's requisite libraries:

    ```
    sudo apt-get --force-yes -y install python-dev libncurses5-dev libssl-dev libzmq-dev libgsl0-dev openjdk-6-jdk libxml2 libxslt1.1 libxslt1-dev ant git subversion build-essential zlib1g-dev libpng12-dev libfreetype6-dev mpich2 libreadline-dev gfortran unzip libmysqlclient18 libmysqlclient-dev ghc sqlite3 libsqlite3-dev libc6-i386 libbz2-dev tcl-dev tk-dev r-base r-base-dev libatlas-dev libatlas-base-dev liblapack-dev swig
    ```

1. Install QIIME's requisite R packages:

    ```
    echo "options(warn=2); install.packages(c('randomForest', 'optparse', 'vegan', 'biom', 'ape', 'RColorBrewer'), repos='http://cran.r-project.org')" | sudo R --slave --vanilla
    echo "options(warn=2); source('http://bioconductor.org/biocLite.R'); biocLite(c('metagenomeSeq', 'DESeq2'))" | sudo R --slave --vanilla
    ```

Acknowledgements
----------------
This document was initially derived from our [AMI release notes](https://docs.google.com/document/d/1F0rLYXkn4wPj83kIWzHb-sJzYJwtXKs3o073VRgOXQg/edit?usp=sharing) and the [qiime-deploy README.md](https://github.com/qiime/qiime-deploy/blob/master/README.md).