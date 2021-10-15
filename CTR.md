# CTR data background subtraction tutorial
##   Purpose of CTR software
CTR app was developped to process crystal truncation rod (CTR) raw data to extract peak intensity (structure factor) from 2D pixel detector image as a function of momentum transfer vector (i.e. L's along different HK rod). The underlying processing engine is background subtraction based on polynormial fit subroutine.

##  Features of software design
Although the background subtraction class could be made uniformly based on the polynormial fit subroutine, a uniform class could not be developped to apply universally for extracting data collected from different Synchrotron X-ray facilities around the world, since different facilities typically take different formats for data storage. For example, APS is using SPEC for controlling beamline devices, while ESRF is switching over to BLISS for the same purpose. As a result, data collected from APS typically contains spec files for storing scan information (e.g scan number, motor angles) and structured detector image folders for holding the detector images. On the other hand, the data colleced from ESRF will be stored in a more compact way based on nexus data format, which is becoming more and more popular data structure protocal for saving synchrotron x-ray data. To overcome the incompatibility of data format, the software was designed in a way that the data extractor class can be extended easily through writting a customized pluggin inheriting from a predefined more abstract base class to fulfill the same general purpose with any specific data source.

The CTR software also features user-friendly interface, which makes possible the fine tweak of background suctraction for each detector frame. From the GUI, you can manipulate the background subtraction with a lot of flexibility. ROIs (tracking peak and background) can be modified through changing the position and/or size by simply clicking and dragging the associated ROI. The polynomial order and other background subtraction parameters can be easily changed as well from the app GUI. Any small tweak made to the background subtraction will take effect immediately with no delay resulting in an all-the-time live view of the image and background subtraction profile. 

Last but not least, the correction factors, including Lorence factor, area factor, Polarization factor and beam fluctuation factor, are taken into account to correct the background subtracted peak intensities. Once being finished, the data can be exported in a format that can be loaded directly by SuPerRod software. 

## Logic flow chart
![logic map](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/logic_flow_chart_small.png)

## Layout of CTR GUI
![main_gui](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/main_frame.png)