Building the QIIME AMI (i.e., the QIIME Amazon Virtual Machine)
---------------------------------------------------------------

1. We begin with the StarCluster base x86_64 AMI. The latest StarCluster AMI can be found on the [StarCluster website](http://star.mit.edu/cluster/). For QIIME 1.9.0, we used ``ami-765b3e1f``. This is an Ubuntu 12.04 virtual machine.

1. Next, we launch an instance of that AMI (since the Amazon interface changes, we're assuming that the reader knows how to do that). We launch an ``m1.large`` for building the instance, which provides sufficient CPU, memory and storage for building and testing QIIME 1.9.0. Then, log into that instance over ``ssh``. 

1. Add a repository in order to obtain a newer version of R than is available by default on the system:

    ```
    echo "deb http://cran.rstudio.com/bin/linux/ubuntu precise/" | sudo tee -a /etc/apt/sources.list 
    ```

1. Update your system to retrieve the latest list of packages (this step is
especially important because we added a new package repository in the previous
step):

    ```
    sudo apt-get -y update
    ```

1. Remove OpenBLAS from the image. OpenBLAS would produce annoying warnings when any QIIME command was run (see [QIIME's #1704](https://github.com/biocore/qiime/issues/1704) for more detail):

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

1. Perform a base QIIME install:

   ```
   sudo easy_install -U distribute pip
   sudo apt-get remove python-matplotlib*
   sudo pip install numpy numexpr --upgrade
   sudo pip install qiime
   ```

sudo mkdir /qiime_software
ubuntu@ip-10-138-37-54:~$ sudo chown ubuntu /qiime_software
ubuntu@ip-10-138-37-54:~$ sudo chgrp ubuntu /qiime_software

cd /qiime_software/
ubuntu@ip-10-138-37-54:/qiime_software$ git clone git://github.com/qiime/qiime-deploy.git
Cloning into 'qiime-deploy'...
remote: Counting objects: 330, done.
remote: Total 330 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (330/330), 91.09 KiB, done.
Resolving deltas: 100% (168/168), done.
ubuntu@ip-10-138-37-54:/qiime_software$ git clone git://github.com/qiime/qiime-deploy-conf.git
Cloning into 'qiime-deploy-conf'...
remote: Counting objects: 873, done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 873 (delta 0), reused 1 (delta 0)
Receiving objects: 100% (873/873), 140.18 KiB, done.
Resolving deltas: 100% (371/371), done.
ubuntu@ip-10-138-37-54:/qiime_software$ cd qiime-deploy
ubuntu@ip-10-138-37-54:/qiime_software/qiime-deploy$ python qiime-deploy.py /qiime_software/ -f /qiime_software/qiime-deploy-conf/qiime-dev/qiime.conf --force-remove-failed-dirs --force-remove-previous-repos

Message of the day
------------------

The following text should be included as the message of the day (so it is printed when users boot a new QIIME virtual machine instance). To do this, first remove the StarCluster message of the day (we instead credit StarCluster in ours):

```
rm /etc/update-motd.d/00-starcluster
```

Then create a new file, ``/etc/update-motd.d/00-qiime``

with the following contents:

```
#!/bin/sh
cat<<"EOF"
   ___      _____  _____  ____    ____  ________
 .'   `.   |_   _||_   _||_   \  /   _||_   __  |
/  .-.  \    | |    | |    |   \/   |    | |_ \_|
| |   | |    | |    | |    | |\  /| |    |  _| _
\  `-'  \_  _| |_  _| |_  _| |_\/_| |_  _| |__/ |
 `.___.\__||_____||_____||_____||_____||________|


QIIME 1.9.0 AMI (derived from the StarCluster Ubuntu 12.04 AMI)
www.qiime.org

Getting help: help.qiime.org
QIIME script index: scripts.qiime.org
QIIME workshops: workshops.qiime.org
StarCluster (building AWS-based clusters): star.mit.edu/cluster
IPython, and the IPython Notebook: ipython.org
Software Carpentry (educational resources for Linux and scientific computing):
    software-carpentry.org

QIIME is powered by scikit-bio: scikit-bio.org
Qiita, QIIME-powered microbiome data storage and analysis: qiita.microbio.me
biocore, collaboratively developed bioinformatics software: github.com/biocore

To print configuration and version info for QIIME and its dependencies, run:
    print_qiime_config.py

Current System Stats:

EOF

landscape-sysinfo | grep -iv 'graph this data'
```

Acknowledgements
----------------
This document was initially derived from our [AMI release notes](https://docs.google.com/document/d/1F0rLYXkn4wPj83kIWzHb-sJzYJwtXKs3o073VRgOXQg/edit?usp=sharing) and the [qiime-deploy README.md](https://github.com/qiime/qiime-deploy/blob/master/README.md).