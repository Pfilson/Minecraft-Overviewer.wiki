CentOS 5 requires python 2.4 in order for the package manager (yum) to function.  Here is a solution to installing python 2.6 along side it with the required libraries, PIL and NumPy.

# CentOS 5 i386 (32-bit)
1. TODO

# CentOS 5 x86_64 (64-bit)
1. Follow the instructions on this page on installing Python 2.6: [Python 2.6 on Centos 5.x](http://ben.timby.com/?p=123)
1. Install the following packages: `yum install python26-imaging python26-devel`
1. Make sure you have a compiler installed: `yum groupinstall 'Development Tools'`
1. Download NumPy source: `svn co http://svn.scipy.org/svn/numpy/trunk numpy`
1. Enter the numpy folder: `cd numpy`
1. Build numpy: `python26 setup.py build`
1. Install numpy: `python26 setup.py install`
1. Replace the first line of overviewer.py with: `#!/usr/bin/env python26`

## Avoid compiling
I have not tried this myself, but if you want to avoid compiling numpy yourself, there is an rpm that I have found:

1. `wget http://download.opensuse.org/repositories/home:/ashigabou/CentOS_5/x86_64/python-numpy-1.2.0-1.4.x86_64.rpm`
1. `rpm -ivh python-numpy-1.2.0-1.4.x86_64.rpm`

# Compiling the C Extension (required)
1. Install the following packages: `yum install python26-imaging-devel`
1. Copy the Imaging headers into the python2.6 include folder: `cp /usr/include/python2.6/Imaging/* /usr/include/python2.6/`
1. Build the modules: `python26 setup.py build`

# Problems and Solutions
* **I receive `OSError: [Errno 13] Permission denied` error when I run Overviewer!**
    * Run this `ls -l /dev/ | grep shm`
    * If you see `drwxr-xr-x` instead of `drwxrwxrwx` then you have two options.
        1. Run overviewer as a single process with `-p 1`, or
        1. Have your server administrator [update the fstab](http://stackoverflow.com/questions/2009278/python-multiprocessing-permission-denied).
* **I have other issues**
    * Every other issue that I've come across is mentioned in the documentation in README.rst

* **Overviewer reports a syntax error**
    * Make sure you're using the right version of python.  Specifically, either follow step #8 above ("Replace the first line of overviewer.py..."), or make sure that you're using "python26 overviewer.py ..." and _not _"python overviewer.py ..."