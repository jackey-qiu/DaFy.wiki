Install Python 3 (at least>3.5, 3.7 is the best) first.
Install following Python Site-packages:
1. PyQt5: GUI package
2. pyqtgraph: GUI package for graphing
3. qdarkstyle: GUI decoration tool
4. pyopengl:3D molecular rendering engine
5. numba: performance boost
6. numpy
7. matplotlib
8. scipy
9. pandas
10. nexusformat
11. PyMca5(warning: Seems it is incompatible with Python 3.8)
12. wxPython (required due to some legacy import statements in GenX modules)
This is an incomplete list of dependent Python packages. If some required package is missing, you should just install it as well.
13. Ray: distributed computation framework.  
I didn’t check the compatibility of these packages of different versions, but it should be safer to install the newest version to avoid compatibility issue. One combination that is working on win32 system may fail on Linux system. You need to try this out by yourself.

Location of DaFy/SuPerRod package: https://github.com/jackey-qiu/DaFy. You can run ‘git clone https://github.com/jackey-qiu/DaFy’ in your terminal or download the package directly. The package is ready to use without an extra installation step. After you decompress the DaFy package, in a terminal you change directory to superrod folder (DaFy/projects/superrod) and run “python3 SuPerRod_GUI.py”. Then you should be able to see the main GUI pop out like below. Read more below to learn further steps after this.
![frame](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/main_frame.png)
