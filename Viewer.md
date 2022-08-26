## Purpose of viewer
The viewer was developped to display the XRV data, processed using XRV software. One can fully customize the way to plot the data with ax format being set up as wish. It also allows to calculate the pseudocapacitative charge and explore the structural change (strain and grain size) and the correlation between structural parameters within a specified potential range.

## How to start the viewer?
cd to DaFy/projects/viewer, then run the app by >>>python Data_Viewer_XRV_GUI.py
After a while, you should see a main window frame pop up.

## Operation guide

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/viewer/basic_setup_tab.JPG)

### Data loading

1. Load data file: click the first icon in the toolbar, navigate the data file to be loaded. The file is an xlsx file generated from XRV software (read the wiki page for that software) 

2. Once the data is successfully loaded, you should be able to see the descriptive info of the loaded data from the "More setup" tab panel (read the textfield of 'Overview of contents in the loaded datafile').

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/viewer/more_setup_tab.JPG)

### Basic settings

3. Now click the 'Basic setup' tab. Provide the plot channels (one channel for x, multiple y channels). You can click the predefined channel combine tag 'Time scan' to quickly switch to using channels for plotting time scan (corresponding to potential step measurements). You can customize the channel as you wish, as long as the channel names are correctly typed. Note some columns in the datafile may contain metadata, which is not supposed to be plotted (like metadata for fitting, pcov_ip). All available channels can be found in the descriptive info mentioned in step 2.

4. Now specify the scans you would like to plot. Fill the 'scans to be used' lineEdit field with comma seperated scan numbers (e.g. 100,101,102). Available scan numbers could be found in descriptive info. 

5. If you know the Ohmic resistance of these scans, specify in the 'Ohmic resistance' lineEdit field. The input must be in [] (e.g [50,50]). The length should match to the number of selected scans.

6. Now specify the plotting style for each scan in 'Plotting style to use' lineEdit field.The style flags must be comma seperated and allowed fmt flag used by Matplotlib. For example, -ro, :bp. Marker size could also be set but spinning the MarkerSize spinBox.

7. Now you can trim off some data points (for some reason, e.g they are abnormally high) by editting the Point selector. You can also use this selector to select the data points for just one scan cycle. Very straightforwad to set: change scan number, specify the starting point and ending point index, hit update.

8. Set the reference potentials for ZERO value of either strain or grain size (to have this work you must also check the max2zero in the plot_type container.  Two potential values (vs RHE) should be given in the associated lineEdit field (comma seperated).

9. Set up parameters for Structural change for plotting bar chart and correlation profiles (widget group titled 'Structural change rate plot setups'). Specify the cycle index (0 first cycle, -1 the last cycle) and the scan direction (positive sweep or negative sweep direction). You also need to give the potential range for the calculation. For this you can give only one range (in this formt E_start-E_end, eg. 1-1.5 without space) to be applied for all scans, or you can give different range for different scans. In this case, the number of the the potential rang must match the total number of selected scans, and the potential range flag must be comma speperated (e.g. 1-1.5,1-1.4 without space, meaning use 1-1.5 for the first scan and 1-1.4 for the second scan). Then give the colors for each scan to be used in plotting the bar chart. The color flags should be comma sperated. If only one color flag is given, all bar will be in the same color. You can show the seperator in the master figure by checking the 'plot_pot-seperator-on_profiles'.

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/viewer/ax_format_setup.JPG)

### Axis format settings

10. Now click the 'ax format setup' tab, where you can specify the formatting for ax in the master figure and bar charts. You will only need to change the tick_locs (location of major ticks), padding value. Double check the func is corretly set. If the channel belong to y, func name should be set_ylim, for x channel, the func_name is set_xlim. You can format the tick label string by setting the fmt_str. At the begging, you have no idea about the boundary. You can switch off the setting by checking off the 'use' checkBox. This way, you will use the default format setting to plot the figures. Afterwards, you can set up the parameter based on what you see by using the default setting. Don't forget to check the 'use' checkbox again.

### CV files and charge calculation settings

11. Now it is time to specify the cv files for each scan. Click the 'More setup' tab. Give the root folder where the cv files are located. Now you should spin the #rows spinBox to specify the total rows to display (i.e. the total number of selected scans). Hit append. You should see a new table viewer containing rows with specified row number. Then edit each row for each correponding scan. fill in scan number in the scan column, cv file name in the cv_name column, cycle index you want to display (you may have more than one cycle), scaling factor to scale up the double layer region. smooth_len and smooth_order can be left as they are. Color should be match to what you have set. And pH value should also be given. In the last column, you should provide the func to extract the cv data. Depending on the cv data format, you can use extract_cv_file_fouad, extract_cv_file_ivium and extract_cv_file_biologic to extract cv files recorded using Fouad's home-built potentiostat, ivium potentiostat and biologic potentiostat, respectively.

12. Now you come to charge calculation. Just specify the potential range (RHE) to be used for pseudocapacitative charge in double layer range, and the scan_rate.

### Potential synchronization

13. The potential offset is used to sychronize the potential values saved together with the datafile and those recorded by potentiostat software. Sometimes, there is a small shift between those two potential values sources.

14. The 'Tweak to shift' is used to manually tweak the x, y channel when the algorithm to automatically set the reference ZERO doesn't work perfectly.

15. The External Slope info file settings are legacy setting to be removed in future.

### Label the figure

16. You can specify how you want to title each column in the master figure. Either based on pH, scan_number, without using title or using customized labels (fill in the lineEdit field with customized labels seperated by comma).  

### Correlation between structural parameters

17. Go to BarChartView tab, where you should specify the correlation pairs to display along with the bar chart. You first select the x channel in the 'link group' comboBox (left), and then the y channel from the comboBox on right. Then click add button to generate one pair. Repeat this step to generate more pairs. Note that you can at most generate 4 pairs in total. Each pair will be populated in the pair comboBox, where you can select and remove one pair by clicking the 'remove one' button (clicking 'remove all' button will remove all saved pairs). If you select an input channel (either as x or y channel), you should also provide the input values in square bracket (e.g. [1,2,3,4,5,6,7]). Note the lenght of the input values must match the total number of selected scans. The 'input name' lineEdit field is to hold the input channel axis label (e.g sequence number, temperature). 

18. Then you should specify the current for extracting the OER potential (OER_j@E(RHE/V)) and the potential for extracting OER current (OER_E@j(mA/cm2). 'hspace+wspace' (e.g. [0.55, 0.8]) is used to set the spacing of correlation pair panels. First value is the vertical spacing between correlation pair plot, while the second value is the horizontal spacing between the correlation plot column and the bar chart column.

19. If you need plot the linear trend line in any panel. Just check on the associated panel. The 'within' lineEdit allow you to pick some points for linear regression fit. There are three possible settings you can choose from. 
[*]: You will use all data points for linear fit.
-[1,2]: You will remove second the the third points from the linear fit.
+[0,1,2,3,4,5]: You only use the first six data points for the linear fit.

20. You can show the sequence number by checking 'show marker' checkBox.

### Generate plots

21. Once you are here. You can plot the master figure by clicking the profile-like icon and then plot the bar chart by clicking the barchart-like icon in the toolbar. In the DataView tab you will see the master figure, and in the BarChartView you should see the bar chart along with the plots for the correlation pairs. And all the structural parameter values will be illustrated in the DataSummary tab. Read the table notes to learn the meaning for each column. This big table can be copy and paste to an xsxl file.

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/viewer/master_fig_panel.JPG)

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/viewer/bar_chart.JPG)

22. You can go to CVView tab and populate partial XRV settings (cv settings) to the config editor. Here you have only cv data files without any X-ray structural parameters to work on. This tab is used to analyze cv files, which can be from normal CV measurments without beamtime experiment. The settings are selfexplanary, I will not explain anything in detail here. 

23. To play with the app. There are a few zip files available in the repository (DaFy/examples/viewer_examples). You can load in these zip files. Note those files heading with 'xrv' are supposed to be XRV files, which should be loaded in the main window frame (the second icon in the tool bar). Those files heading with a 'cv' are supposed to be cv setting zip file, which should be loaded in the 'CV setup' tag.

### Save and load config files

22. You can save these settings together with cv and data file into a single zip file to be loaded next time. Simply click the saveConfig icon in the tool bar. Next time, to load these back, just click the LoadConfig icon and locate the saved zip file and then you should see the master figure being displayed. The save zip file can be sent around and be used on a different computer without having to set up the file structure for cv files and data file.