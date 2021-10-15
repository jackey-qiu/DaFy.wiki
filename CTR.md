# CTR data background subtraction tutorial
##   Purpose of CTR software
CTR app was developped to process crystal truncation rod (CTR) raw data to extract peak intensity (structure factor) from 2D pixel detector image as a function of momentum transfer vector (i.e. L's along different HK rod). The underlying processing engine is background subtraction based on polynormial fit subroutine.

##  Features of software design
Although the background subtraction class could be made uniformly based on the polynormial fit subroutine, a uniform class could not be developped to apply universally for extracting data collected from different Synchrotron X-ray facilities around the world, since different facilities typically take different formats for data storage. For example, APS is using SPEC for controlling beamline devices, while ESRF is switching over to BLISS for the same purpose. As a result, data collected from APS typically contains spec files for storing scan information (e.g scan number, motor angles) and structured detector image folders for holding the detector images. On the other hand, the data colleced from ESRF will be stored in a more compact way based on nexus data format, which is becoming more and more popular data structure protocal for saving synchrotron x-ray data. To overcome the incompatibility of data format, the software was designed in a way that the data extractor class can be extended easily through writting a customized pluggin inheriting from a predefined more abstract base class to fulfill the same general purpose with any specific data source.

The CTR software also features user-friendly interface, which makes possible the fine tweak of background suctraction for each detector frame. From the GUI, you can manipulate the background subtraction with a lot of flexibility. ROIs (tracking peak and background) can be modified through changing the position and/or size by simply clicking and dragging the associated ROI. The polynomial order and other background subtraction parameters can be easily changed as well from the app GUI. Any small tweak made to the background subtraction will take effect immediately with no delay resulting in an all-the-time live view of the image and background subtraction profile. 

Last but not least, the correction factors, including Lorence factor, area factor, Polarization factor and beam fluctuation factor, are taken into account to correct the background subtracted peak intensities. Once being finished, the data can be exported in a format that can be loaded directly by SuPerRod software. 

## Logic flow chart
![logic map](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/logic_flow_chart_small.png)

As shown above, the heart of this app, background subtraction processing, is a stand-alone class instance that process the image data passed over from Image_loader object. The Image_loader will produce a Python iterator object that will gradually consume the images in the raw files. The Image_loader not only grap a detector image each time, but also preprocess (clipping, removing dead points, reducing 2D data to 1D profile) the pixel image to be ready for background subtraction engine. In addition, the Image_loader also read the associated meta data for each data points, such as moter angles, primary beam intensity (I0), attenuation factor. After finishing with the background subtraction, the results (peak intensities, errors and other required meta data channels) will be appended to a temperatory data container (a normal Python dictionary). With a predefined saving frequency (every 5 mins by default), the data will be saved to excel file. In addition, you can export the data to a csv file that is compatible with SuPerRod software (a software contained in DaFy package for CTR model fitting). All these complicated processes are hidden from end-users, and the users only need to edit the config file properly to launch the softwware (see more details below).

## Python enviroment and package dependency
Python 3 (at least>3.5, 3.7 is the best) first.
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

## Layout of CTR GUI

To launch the software, open a terminal and cd to the right folder (DaFy/projects/ctr), and then run `python CTR_bkg_GUI.py`. In a few seconds, the main GUI will pop up like below:

![main_gui](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/main_frame.png)

The main GUI consists of three parts, including, from left to right, information tab widgets, viewer for displaying background subtraction results, and manipulation widgets for doing background subtraction. Each part will be detailed in the following sections.

## Information tab widgets
There are four tab widgets in this part. The first one is the configuration tab widget, where you should edit first before you can launch the processing.