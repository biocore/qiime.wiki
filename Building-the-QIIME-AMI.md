These notes describe how we build the QIIME AMI (i.e., the QIIME Amazon Virtual Machine).

1. We begin with the StarCluster base x86_64 AMI. The latest StarCluster AMI can be found on the [StarCluster website](http://star.mit.edu/cluster/). For QIIME 1.9.0, we used ``ami-765b3e1f``. This is an Ubuntu 12.04 virtual machine.

2. Next, we launch an instance of that AMI (since the Amazon interface changes, we're assuming that the reader knows how to do that). We launch an ``m1.large`` for building the instance, which provides sufficient CPU, memory and storage for building and testing QIIME 1.9.0. Then, log into that instance over ``ssh``. 

3. Open ```/etc/apt/sources.list``` with a text editor. You can use your favorite text editor but we suggest _pico_ for simplicity. Note that at the bottom of the screen you will have the commands to save, exit, etc.:

```
sudo pico /etc/apt/sources.list
```

Uncomment the ``universe`` and ``multiverse`` repositories in this file.

Add the following line to the bottom of this file in order to install a newer version of R than is available by default on the system:

```
deb http://cran.rstudio.com/bin/linux/ubuntu precise/
```

Save and close this file.


Acknowledgements
----------------
This document was initially derived from our AMI release notes (credit: @antgonza) and the [qiime-deploy README.md](https://github.com/qiime/qiime-deploy/blob/master/README.md).