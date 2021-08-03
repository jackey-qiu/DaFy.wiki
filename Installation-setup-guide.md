Install Python 3 (at least>3.5, 3.7 is the best) first.
Install following Python Site-packages:
1. PyQt5: GUI package
1. pyqtgraph: GUI package for graphing
1. qdarkstyle: GUI decoration tool
1. pyopengl:3D molecular rendering engine
1. numba: performance boost
1. periodictable: get atomic number of element for plotting ED profile
1. numpy
1. matplotlib
1. scipy
1. pandas
1. nexusformat(version lower than 0.5.0, buggy with higher version)
1. PyMca5(warning: Seems it is incompatible with Python 3.8)
1. wxPython (required due to some legacy import statements in GenX modules)
1. Ray: distributed computation framework.

This maybe an incomplete list of dependent Python packages. If some required package is missing, you should just install it as well.

I didn’t check the compatibility of these packages of different versions, but it should be safer to install the newest version to avoid compatibility issue. One combination that is working on win32 system may fail on Linux system. You need to try this out by yourself.

Location of DaFy/SuPerRod package: https://github.com/jackey-qiu/DaFy. You can run `git clone https://github.com/jackey-qiu/DaFy` in your terminal or download the package directly. The package is ready to use without an extra installation step. In a terminal you change directory to superrod folder (DaFy/projects/superrod) and run `python3 SuPerRod_GUI.py`. Then you should be able to see the main GUI pop out like below. Read more below to learn further steps after this.
![frame](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/main_frame.png)
