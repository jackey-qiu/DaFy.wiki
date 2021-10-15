# CTR data background subtraction tutorial
##   Purpose of CTR software
CTR app was developped to process crystal truncation rod (CTR) raw data to extract peak intensity (structure factor) from 2D pixel detector image as a function of momentum transfer vector (i.e. L's along different HK rod). The underlying processing engine is background subtraction based on polynormial fit subroutine.

##  Feature of software design
Although the background subtraction could be made uniformly using the polynormial fit subroutine, a uniform data extractor class could not be developped to apply universally to data collected from different Synchrotron X-ray facilities around the world that typically takes different format to store the data. For example, APS is still using SPEC for controlling beamline devices, while ESRF is switching over to BLISS for the same purpose. Due to this, the software must be designed in a way that can be extended easily by writting pluggins to fulfill the same purpose.
