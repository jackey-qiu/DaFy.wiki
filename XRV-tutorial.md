# Purpose of XRV app
XRV app was developped to extract structural parameters (coherent grain size and strain values in both horizontal and vertical direcrions) from Bragg peak detector images collected for a crystalline material. The associated experiment is typically an operando X-ray diffraction experiment coupling with electrical chemistry measurement, where cyclic electrical potentials was applied (cv). With this app, we will get the evolution of structural parameters as a function of applied electrical potentials.

# Python enviroment and package dependency
Python 3 (at least>3.5, 3.7 is the best).
Required Python Site-packages:
1. PyQt5: GUI package
1. pyqtgraph: GUI package for graphing
1. qdarkstyle: GUI decoration tool
1. numpy
1. matplotlib
1. scipy
1. pandas
1. nexusformat(version lower than 0.5.0, buggy with higher version)

This maybe an incomplete list of dependent Python packages. If some required package is missing, you should just install it as well. Please also note that I didn’t check the compatibility of these packages of different versions, but it should be safer to install the newest version to avoid compatibility issue. One combination that is working on win32 system may fail on Linux system. You need to try this out by yourself.

# Flowchart of underlying logics in XRV data analysis
![flowchart](https://github.com/jackey-qiu/DaFy/blob/master/Doc/xrv/flowchart.png)
As shown in the above flowchart, the data reduction consist of pretreatment of raw image, q mapping, background subtraction and peak fitting. 
##  image pretreatment: 
1. **Transpose**: If the raw image was stored in a column-major mode (pixel values in vertical direction are saved as rows), which is the case for data collected from P23 beamline at PETRA 3. However, it doesn't necessarily apply to the other beamlines, ensure to double check that. This can be set in the configuration file.

1. **flipping**: Depending on the rotation sense of horizontal detector motor (gamma), you may also need to apply a further transformation of **flipping** horizontally, such that the positive direction of peak shift in horizontal direction matches the positive direction of motor rotation sense.

1. **clipping**: Simply to clip the original image size down to speed up the data processing. You need to make sure the clipped image cover all the Bragg peak area. This can be set in the configuration file.

## q mapping:
Transform the raw image based on pixel unit in an angular space to one based on q unit in a reciprocal space. After q mapping, the obtained image is a new two-dimension image with the column direction corresponding to the q_z direction and the row direction corresponding to the q_parallel direction. In other words, the q is projected into two directions, i.e. q_z and q_parallel. To achieve q mapping, you need to provide the cif file with lattice parameters for the studied material, the hkl vector along the q_z direction, q_x direction (any one as long as non-parallel to q_z), beam energy, sample-detector distance, ub matrix, and all motor angles.

## background subtraction
The background subtraction algorithm is based on polynormial fit subroutine, which was adapted by Vincent throught defining different non-quadratic cost functions. The details for Vincent algorithm is described in [this paper](https://linkinghub.elsevier.com/retrieve/pii/S0169743904002412). 

## peak fitting
Fit the Pvoigt function (sum of Gaussian and Lorentz function) against the line profile obtained by cutting through the peak center with a finite cut width. The obtained peak center coordinates (q_z and q_parallel) will be used to compared with the associated ideal values to deduce the strain values. The fitted FWHM value is related to grain size in the equation of 0.2*pi / FWHM.

# Operation guide

## How to run the app?
cd to the xrv folder (DaFy/projects/xrv) in a terminal, and run `python3 XRV_GUI.py`. You will see the main GUI frame pop up as below (but a clean version without showing any processed data points),

![main gui](https://github.com/jackey-qiu/DaFy/blob/master/Doc/xrv/main_gui.png)

## Load a config file or edit the parameter tree
Now you can either load a saved config file (*.ini) or make edition to the parameter tree and save as ...
