# Purpose of XRV app
XRV app was developped to extract structural parameters (coherent grain size and strain values in both horizontal and vertical direcrions) from Bragg peak detector images collected for a crystalline material. The associated experiment is typically an operando X-ray diffraction experiment coupling with electrical chemistry measurement, where cyclic electrical potentials was applied (cv). With this app, we will get the evolution of structural parameters as a function of applied electrical potentials.

# Python enviroment and package dependency
Python 3 (at least>3.5, 3.7 is the best).
Required Python Site-packages:
1. PyQt5: GUI package
1. pyqtgraph (version = 0.11.1): GUI package for graphing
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
The background subtraction algorithm is based on the traditional polynormial fit subroutine. The underlying api function is from numpy: `np.poly1d(np.polyfit(n, y, ord_cus))`, where `n` is the x values, `y` is the data values and `ord_cus` is he polynormial order.

## peak fitting
Fit the Pvoigt function (sum of Gaussian and Lorentz function) against the line profile obtained by cutting through the peak center with a finite cut width. The obtained peak center coordinates (q_z and q_parallel) will be used to compared with the associated ideal values to deduce the strain values. The fitted FWHM value is related to grain size in the equation of 0.2*pi / FWHM.

# Operation guide

## How to run the app?
cd to the xrv folder (DaFy/projects/xrv) in a terminal, and run `python3 XRV_GUI.py`. You will see the main GUI frame pop up as below (but a clean version without showing any processed data points),

![main gui](https://github.com/jackey-qiu/DaFy/blob/master/Doc/xrv/main_gui.png)

## Load a config file or edit the parameter tree
Now you can either load a saved config file (*.ini) or make edition to the parameter tree and save as a specified config file (*.ini).
### Explanation of some parameters
* **Global parameters**
1. beamline: name of beamline, for identification purpose
1. beamtime_id: id for the processed datasets, for identification purpose
1. scan_nos: a list of scans to be processed, eg [100,101,102]. Dont forget to use []
1. phs : a list of solution pHs for each scans
1. data_keys: names of each save data column, just leave it as default values
1. cen: pixel coordinates [which row, which column] for primary beam position on the detector image. Note the coordinates should change accordingly if you have apply matrix pretreatment (transpose or flip). For example, you found the prim beam position at [200, 900] for the raw image, then the cen will be [900, 516 - 200] = [900, 316] assuming the pretreatment of both transpose and horizontally flipping. This could be very confusing. Just remember, the cen is the cen after all matrix transformation performed to the raw image.
1. clip_width: the dimension for image clipping in horizonzal and vertical directions. eg {'hor': 100, 'ver': 200}, the real width is actually twice that value. In this case, the width will be 200 pixels in horizonzal direction and 400 pixels in vertical direction.
1. dim_detector: the dimension of 2d image detector. [how many rows, how many columns]
* **Data_Storage (not used, can be ignored)**
* **Film_Lattice**
1. film_material_cif: cif file name of the studied material (cif file should be placed in DaFy/util/cif)
1. film_hkl_bragg_peak: The HKL index of the Bragg peak you are looking into. eg, `[[-1, 1, 3]]`
1. film_hkl_normal: The HKL vector defining the qz direction
1. film_hkl_x: the HKL vector defining the qx direction (can be any vector not in parallel to qz, since you are considering q_parallel not qx or qy. The q_parallel will be the same with a same qz vector no matter where the qx point to.

* **Reciprocal_Mapping**
1. ub: 3by3 ub matrix, which is flattened as a list of 9 values, first three values --> first row, second three values --> second row, last three values --> third row 
1. sdd: sample detector distance in mm
1. e_kev: x ray beam energy in kev
1. pixelsize: pixel size in mm
1. boost_mapping: not used, set it to False

* **Peak_Fit**
1. pot_step_scan: not used, to be removed in future
1. use_first_fit_for_pos: the peak fitting is performed in two sequential trials. In the first trial, we typically apply large cut width to locate the peak center. In second trial, we will use narrow cut to get more reliable FWHM value for calculating grain size. By default, we set this par to True, meaning that we will get the peak center data based on the peak fit results in the first trial where we apply larger cut width. You can of cause set this to False if you think there is a good reason for doing that.
1. fit_bounds: define the boundary for each fit parameters in Pvoigt function. No need to change it. It will be updated automatically for different cases.
1. fit_p0 and fit_p0_2: the initial fit parameter values used in the aforementioned first and second trial peak fitting. You may need to change the first two values, i.e the peak center value and the FWHM value. Usually, it works fine to take the default values.
1. cut_offset: Here you define the cut width in both horizontal and vertical directions for two trial. eg {'hor': [60, 30], 'ver': [60, 30]}. The first cut width is larger than the second one.
1. data_range_offset: Here you define the length of the line profile for peak fitting. The length of line profile will be twice that value. You need to set a larger value for a broader peak. Just try it.
* **Image_Loader**
1. check_abnormality: bool, always be set to True internally. Therefore, the change made here will not take effect. If adjacent data points have resolved peak center too far away (10 pixels away), then it is considered as abnormal case where the error will be output in terminal. The data values will be masked out.
1. transpose: Do you want to tranpose the raw image in the image pretreatment step
1. flip: Do you want to further flip the image horizontally in the image pretreatment step
1. left_offset/right_offset: legacy, not used anymore
1. frame_prefix: the common heading of all image files
1. nexus_path: the full path to the folder storing all image files
1. constant_motors: dictionary storing all motor angles not being saved in the data file. The motor angles saved in the data file will overwrite the motor angles specified in here. 
* **Visulization**(to be removed, ignore this)
* **Mask**
1. threshold: the threshold value (based on original pixel intensity without normalization with i0) to be used for masking.
1. compare_method: Method for doing masking. It should always be larger. That means any pixel values larger than the threshold value will be masked out by resetting the value to 0. It is a way to remove dead pixels, which usually show very unrealistic high intensity values.
1. remove_columns: a list of column index to be removed further from the clipped image (note here we remove not mask cols, so only makes sense to remove edge cols). Not needed anymore, since you need to clip the image any way.
1. remove_rows: a list of row index to be removed further from the clipped image (note here we remove not mask rows, so only makes sense to remove edge rows). Not needed anymore, since you need to clip the image any way.
1. remove_pix: a list of coordinates (list of two item, row-major) for pixels to be set to 0 intensity
1. remove_q_par: a list of q_par ranges to be masked out. Each list item is a list of two items corresponding to the start and end of specified q_par range.eg. `[[1.2,1.21]]`. You can use this to remove detector 'gap area' between adjacent chip elements if the Bragg peak cover the 'gap area'. 
1. remove_q_ver: same as above but in vertical direction
1. line_strike_segments: if the strike area you want to mask out is neither at vertical nor at horizonzal direction, but a clique line. Then you can specify the q coordinates of two end points here. The line_strike_segments is a list of different dictionary item, and each dictionary item holds two key-value pairs with 'p1' and 'p2' as the key name, and the values being the the associated q coordinates ([q_parallel, q_ver]).Each strike segment corresponds to one dictionary item. eg. [{'p1': [2.16, 1.35], 'p2': [2.18, 1.38]}] contains one strike segment. The width of the strike will be specified in line_strike_width (see next par below).
1. line_strike_width: define the width of the line_strike_segments defined above. It is a list of integer values. The length must match the lenght of line_strike_segment. And here the unit of width is in pixel unit. 

* **Background_Subtraction**
The row_width and column_width will be updated automatically from roi size and roi position (refer to next section for the details). You don't need to touch any parameters here except for peak_width, which define the width of the fitted peak. Depending on how broadened the studied peak is, you need to adjust this value accordingly. Note the polynormial fit subroutine will use data points not in the peak area. If the peak_width is narrower than the real peak_width, then the fit will not cut the peak somewhere rather than sit as a baseline underneath the peak, which is a wrong fit. You should make this width larger to avoid that. But if the peak_width is larger than the data range, then there is not data points for the background fit. Be wise to choose the right peak_width. And also know that the real peak_width is twice the value you set here.

## launch the run
Once you finsh with the edition of parameter tree, you can hit the launch button to start the analysis loop. But before doing that, you need to decide how do you want to do the peak fitting, and whether or not you want to apply an extra Gaussian filter to the raw image. There are two ways for peak fitting, one is based on pixel image the other one is based on q image. The first case, the q mapping was not performed on the image, but by doing peak fitting we get the peak center in pixel coordiantes and FWHM in pixel unit. This values will be used to recalculate the associated q_parallel and q_vertical at the peak center, and also the FWHM in q unit. The results based on these two modes should be very close to each other. If you want to apply Gaussian filter to the image, just give the sigma value (>0) for the filter (sigma = 0 means no filter).

## Image viewer information panel
The image viewer looks like below

![image viewer](https://github.com/jackey-qiu/DaFy/blob/master/Doc/xrv/data_viewer_panel.png)

Top left panel is the color map, which can be changed by right clicking on the color bar. The horizontal green line can be moved up and down to change the iso value for showing the isoconture lines on the image. Top right panel show the working image for data analysis. Two rois are shown on the image. The roi in white is the peak roi for extracting peak intensity, while the roi in red is background roi used to monitor the background level. Therefore the red roi must be placed outside of the peak area, and the white roi should cover all the peak area. The the size of each roi can be adjusted by click and drag two squre handles on the edge. The position of red roi can be changed by click and drag the whole roi to a new place. The white roi position cannot be changed, since it is linked to center obtained from the peak fitting. The other figures have been titled, there is no need to give furher explanation, just read the associated figure title and the axis label. One more thing to mension is that in the figure of film structure parameters, you can sweep your cursor on the figure to show the structural values at any specific point on the right panel (Basic Information). 

## Control panel
On the right of the main gui is the control panel, where you can manipulate the data analysis as you wish. The control panel looks like below.

![control panel](https://github.com/jackey-qiu/DaFy/blob/master/Doc/xrv/right_panel.png)

You can run stepwise (pushing the Run stepwise button) or run continually (pushing the Run continually button). In a continually running mode, you can stop the run by pushing the Stop button. To resume, just press the button (labelled as Resume now) again. For XRV data analysis, usually you can just run the scans through using continually running mode. But before you start the run, it is a good idea to press the Recenter button underneath, just in case the primary beam position is far off from the peak center. In this case, the program will treat this incorrectly as abnormal point, and all the following points will be masked out as 'bad' points. You will see the data profile does not update anymore. Press Recenter fix this issue. This step needs to be done only once at the beginning.

You can change the polynormial order here. Just check the order checkbox, the total will be calculated as the order to be used. Polynormial order of 1 will work for many cases. You can mask a sequence of data points by sliding the point selector bars in the fig of film structural parameters. Once you have selected the area, where the data points need to be masked out, press the button (del points). If you want to mask out the data point you are processing now, press the button (del one pt). 

Further down in this control panel, you will see controls for Plot selector and tweak offset. You can show parameter values (strain and grain size) either in vertical or horizontal directions (unfold the combo box and click the item you want). If you want to plot the values as a function of potential, you can check on the x=E checkbox. If you want to show the large cut (small cut by default), you can check off the yes checkbox. Then you will see the peak fit profiles for the first fit cycle with a larger cut width. The line strike width on the image will also change. It is a way to check how good the first fit in the first fit cycle is. You can play with the cut offset to see what happen when you change the offset values, but it is rarely needed.

The last part of the control panel just show the basic information for the data point you are currently working or one previous processed point when you move around your cursor on the figure of film structure parameters.
