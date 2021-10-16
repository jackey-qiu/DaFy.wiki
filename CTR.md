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
There are four tab widgets in this part. The first one is the configuration tab widget, which you should edit first before you can launch the background subtraction processing. You may either load a saved config file (e.g. [example config file](https://github.com/jackey-qiu/DaFy/blob/master/projects/ctr/config_files/config_ctr_analysis_i20210783_temp.ini) for PETRA3_P23 or [example config file](https://github.com/jackey-qiu/DaFy/blob/master/projects/ctr/config_files/config_ctr_analysis_standard_aps_ctr_temp.ini) for APS_13IDC) or directly fill out the parameter tree. 

![config](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/config_settings.png)

Note you should select the identifier of the data source first to load correctly the configuration file. At present, only three data source identifiers are available, i.e APS_13IDC (13IDC beamline at APS), PETRA3_P23 (P23 beamline at PETRA3 of DESY) and ESRF_ROBL (ROBL beamline at ESRF). It will be explained below about how to develop a customized plugin for working with data from a different source. 
Most items in the parameter tree are self-explanatory. Some important ones are listed below. 
1. scan_nos: a list of scan numbers for data anlaysis. e.g [100,111,112]
1. data_keys: a list of channels to be saved in the temperary data container. 'peak_intensity' channel is the background subtracted peak intensity with further corrections of different aforementioned correction factors.
1. cen: a tuple giving the position of primary beam position on the 2D detector.
1. clip_width: the width of the clipped region (horizontal and vertical directions) w.r.t cen in pixel unit. e.g. {'hor': 100, 'ver': 200}
1. incidence_ang: here you need to specify the moter name for setting the incidence angle. It typically corresponds to a specific real motor. It will be needed for calculating correction factors.
1. det_ang_ver: motor name corresponding to the vertical detector angle.
1. det_ang_hor: motor name corresponding to the horizontal detector angle. Both detector angles will be needed for correction factor calculation.
1. frame_prefix: head/prefix of image files
1. nexus_path: folder of image files in nexus format.
1. rod_scan:  bool to specify whther the scans are rod scan or energy scan.
1. plot_x_channel: x channel for the integrated profile (L for the rod scan, E for the energy scan). Free to set this if rod_scan is set to False.
1. int_direct: integration direction, either in x or y direction.

The diagram below give you more sense of the items mentioned above.

![img](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/detector_frame_layout.png)

The second tab is Information tab that looks like below.

![information](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/Information.png)

From this tab, you can change the contrast of the color map in different ways (just click and try it out). You can also reprocess previous frame by giving the Frame_offset_index (negative integer that should be smaller than -1). You are free the select the channel to display in the plot viewer widget (read below). In the data storage, you should give the file name of the data file to be saved and how often you want to save the data. You can also export the data in SuPerRod format by clicking the button of export_SuPerRod_data. A dialog will pop up with a list of scan numbers that have been already processed, you can click the ones you want to save. You can load back a saved data (must be excel file not in SuPerRod format) file and examine it further (match_scan is checked). In this case, the parameters used before will be applied to the same point (scan is matched). But if you click off the match_scan, then the parameters of the same HK rod  and the closest l value to the current processed rod will be applied. For example, I saved the datafile where the rod 11L is saved. When I load this file back, the saved bkg parameters from this file will be applied when you process 11L rod. It is a nice way to speed up the background subtraction process if you are working on duplicated data collected from the same sample. The basic information display the information for the current data point. 

## Viewer tab widget
The middle part of GUI is the region to display the background subtraction result for current data point. The top panel shows the clipped pixel image with different rois being shown as well. Color map type and the contrast of the image could be changed through the color bar widget on the right. roi in white is the integrated region, roi in red is background region (this is only used for monitor the noise level of the current image), and roi in green is the peak roi. All these roids can be moved (click and drag the roi simply) or resized (click and drag the squre on edges of each roi) as you wish. The second panel from top is the integrated intensity profile, which will be fed into the background subtraction engine to remove background. From this plot, the red curve is the fit background base line, two vertical green line segments are corresponding to the peak roi mentioned above, which determines the area in the profile to be integrated as the background subtracted peak intensity. The third panel from top display the CTR profile (partial) you are currently working on. When you move to a different rod, the previous rod will disappear and show only the current rod. Last panel show the electrical potentials as a function of frame number. It will be deactivated if there is no potential channel in the temperary data container. A typical view you will see is like this:

![display](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/display_panel.png)

## Manipulation widget

![handle](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ctr/bkg_handle.png)

The right part of the main GUI is where you can manipulate the background subtraction to the maximum flexibility. The button of Run_stepwise will move the process to next data point. You can also run through the process continually by hitting the button of Run_continually, which is not recommended for processing CTR data. But in some cases (e.g energy scan at the same HKL position), where the bkg subtraction parameters are more or less the same, you can use this function to speed up the process. You can stop the continual processing by hitting the STOP button. Don't forget the hit again the same button (stop button labelled as resume) to resume the processing. The peak_tracking, under development, is still not stable to track peak properly. It will be improved in future once a realiable algorithm is developped for peak tracking. Here I skip this part simply. 

There are two types of algorithm you can choose from for doing background subtraction: traditional and Vincent. Both are based on polynormial fit subroutine, but Vincent mode gives you a more flexibility by defining different non-quadratic cost functions. The details for Vincent algorithm is described in [this paper](https://doi.org/10.1016/j.chemolab.2004.10.003). With traditional mode, you can only change the polynormial order while with Vincent mode you can change other parameters as well, including cost functions (read the paper to learn details of each cost function) and ss_factor (a parameter defining the background noise level, 0 means no background signal, higher value means higher background level). With a high S/N point, both modes give very comparable result, while at weak point it seems Vincent mode works better to set the 'right' background level. Besides the aforementioned way to change the roi (size and position) by click and drag the roi directly from the image viewer, it is also possible to fine tweak the roi by all widgets listed in roi_adjustment. You can change position (the position radio button is checked) or the size (the size radio button is checked) of roi (manipulating peak_roi if the big_roi is unchecked, or big_roi, the whole integration region, if the big_roi is checked). You will notice every change made to the rois will update the roi position/size information in the roi TextEditLine. You can lock it by checking the lock, then the roi info will be locked to that value, which can be set back in future. The peak_with controls the peak_roi size in horizontal direction. Last checker is S/N threshold, which you can set and use it as a threshold to decide whether or not to remove the point. If the S/N threshold is set to a value larger than 0, then under the hood, the points with S/N value lower than the threhold will be deleted automatically. If you don't want this feature, just set the threthold to 0. You can also manually remove a weak point by clicking the button of 'Remove current point?' on top the this panel.