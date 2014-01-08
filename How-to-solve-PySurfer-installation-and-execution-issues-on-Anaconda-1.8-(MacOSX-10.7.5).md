### Installation issues

If you try to install PySurfer using pip you will get the following error: 

pip install pysurfer

    Downloading/unpacking pysurfer
    Downloading pysurfer-0.4.tar.gz
    Running setup.py egg_info for package pysurfer
    Qt internal error: qt_menu.nib could not be loaded. The .nib file should be placed in   QtGui.framework/Versions/Current/Resources/  or in the resources directory of your application bundle.
    Complete output from command python setup.py egg_info:
    Qt internal error: qt_menu.nib could not be loaded. The .nib file should be placed in QtGui.framework/Versions/Current/Resources/  or in the resources directory of your application bundle.

In order to solve it, download and install the master branch from github <br/>
(PySurfer-master.zip, version 0.5.dev, the pysurfer available with pip is version is 0.4).

### Execution issues

Now the installation issue is solved, let's try to execute PySurfer in IPython:

ipython --pylab qt
