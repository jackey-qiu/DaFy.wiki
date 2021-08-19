# ubMate guide
## How to run the GUI app?
From a terminal cd to DaFy/projects/ubmate folder
Then run the command '`python3 UBMate_GUI.py`', then wait for a few seconds you should see the GUI pop up. The GUI appears like this:

![gui](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/full_scale_gui.PNG)
## What is the purpose of developing ubMate app?
ubMate is a tool for different purposes, which are all based on the frame of reciprocal space. The motivation also counts on building a user-friendly GUI platform that help novices to envision the difficulties (potentially timid at first) in the surface X-ray diffraction technique. The following is a list to functionalities equipped with ubMate.
1. Display geometrical relationship between crystal truncation rods and Ewarld sphere for one or multiple crystal systems. 
1. Possible to extract a specific rod to explore all the Bragg reflections on the rod, especially useful for epitaxial grown substrate. The Bragg reflections of grown film material will sit on the associated rod of support substrate. See below for more details.
1. q calculator could compute three components (qx, qy, qz) of a q vector specified in the form of HKL index.
1. The surface diffraction ub matrix engine (based on You geometry, i.e. 4S+2D) could be used for angle calculations given the HKL index and a specific set of constraints. 
1. You can simulate rotating sample along surface normal and tilting sample with respective to incidence beam. The Ewarld sphere and lattice pattern in reciprocal space will change accordingly.
1. You can generate a new cif/structure file for any crystaline plane from tranditional cif file (always terminated at 001 plane). In the generated file, the unitcell vector will be such that the a_v and b_v lie on the specified crystalline plane, c_v is a lattice vector featuring space-filling. Generating arbitray surface unitcell is also possible. The underlying api functions are from Tom Trainor.
1. Simulation of Bragg / rod reflection on a 2D detector, given the dimention of the detector as well as the distance from sample rotation center. The positions of reflections will update accordingly when you rotate/tilt the sample. It is also possible to show the position of all allowed Bragg reflections on the detector image assuming the sample is rotated by 360 degree along surface normal direction. This is useful for high energy x-ray scattering technique.
1. Possible to show molecular structure in real space.

## Operation guide for each tab widget in the controal panel
### Config
![config](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/config.PNG)

In this widget, you can load structure files (either in cif or str format). cif files are normal cif file. str files is simply a text file that contain the basic information of the unitcell and atom positions (fragtional coordinates) within a unitcell. It is convinient if there are only a few atoms within the unitcell. One example str file can be found here: [str file example](https://github.com/jackey-qiu/DaFy/blob/master/projects/ubmate/cif/Au/Au100.str). The cif file can be downloaded from any crystallograph database, for example [AMS](http://rruff.geo.arizona.edu/AMS/amcsd.php). 
When you launch the ubmate app, some structure files are already loaded as seen in the Base structure list widget. The app will preload all *.str and *.cif files in DaFy/projects/ubmate/cif folder and its next level subfolder , e.g. DaFy/projects/ubmate/cif/Co (but not deeper than that). If you want to load other files that are not in the aforementioned locations, you can clike the button 'Load more...'. 
In the base structure list widget, you can clik any item once to be selected, clik another time will deselect the selected item. Multiple selections are possible. After you have selected the structure files you need, click 'Use selected'. A table view listing some default settings will display underneath. Most columns are self-explanatory. Explanations of those that may confuse you are listed here.
* SN_vec: surface normal vector written in hkl index, which defined the z axis vector in the Cartisian coordinate system.
* x_vec: hkl vector that defines the direction of x axis vector in the Cartisian coordinate system.
* x_offset: offset of rotation angle of x axis vector w.r.t z axis vector
* reference: bool, one should be True and the others should be False. The reference of True means the reciprocal lattice unitcell is based on that structure.
* plot_peaks: bool, whether or not to display Bragg reflections. Similar for plot_rods, plot_grids and plot_unitcell.
In the parameters tree widget, you can specify the X-ray beam energy in keV and different q boundaries to show different objects (peaks, rods and so on) in the reciprocal space. After this, you can click Launch button, after which you will see a constrain information dialog windown pop up. By default, the constraint is for surface diffraction in vertical geometry with incidence angle equivalent to 0 degree. This constraint can be changed afterwards.
Then click Draw button to show pattern in the reciprocal space. Something looks like this:

![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/RecSpaceViewer.PNG)
In this viewer, the Ewarld sphere is a blue sphere. A small rectangular cylinder in green is the detector position right now. The wave vector points from the center of Ewarld sphere and cut through the sphere at one point, which is the origin of the reciprocal space. The rods are shown as different colors, spheres on rods are the places for Bragg reflections. If rods cut through the Ewarld sphere, the cross points will be highlighted as a small bule sphere. Arrows (potential wave vector K_f) from Ewarld sphere center to these cross points will be drawn. Then, the arrow drawn from the origin to those cross points define the q vector. To better visulize the location of each cross point, two circle lines lying on the Ewarld sphere are drawn. One, crossing the associated cross point, is perpendicular to the incidence beam Ki. The other one, besides crossing the cross point, also cross the origin. 
The drawing can be oriented by mouse click + drag (holding the left key). You can also play with the orientation buttons (on top of the viewer widget) to get a nice view angle. 
### ExtractRod
![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/ExtractRod.PNG)

From this widget, you can locate the rod by specifing one Bragg peak and symbol for the rod. The Bragg Peak list is a complete list of all Bragg peaks that have been ordered according to the scattering intensity. Items in 'CTR list' comboBox list all rods. Each rod is represented by one Bragg peak sitting on the rod. For example, for rod 11L, it may be represented by (1,1,0).
Once you have selected the rod you want to show. Click the button ExtracRod. The rod will be shown seperately to the right of RecSpaceViewer widget. Two radioButtons 'show selected rod' and 'show all rods' (by default) are two cases of how to show rods in the main RecSpaceViewer window. You can either show all rods or only the selected rod by cliking the associated radioButton. After this you can click PlotXRD button, to get a profile of Bragg peak intensity along the selected rod.If there are multiple structures that share the rod position (within 0.05 for H and K), a list of profiles representing different structures will be drawn.
### qCalculator
![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/qCalculator.PNG)

In this widget, you can calculate the q (qx, qy, qz, q_parallel, 2theta angle, d_spacing) given the HKL index and the structure to be considered (if you have loaded multiple structures). You can also do this convertion in the other direction, namely calculating the associated HKL index given qx qy qz values (click 'Convert to HKL' button). In the case of multiple structures being loaded, you can calculate the HKL index w.r.t another structure. To do that, just select the structure in the 'reference substrate', and then press Calculate button. This function is very handy for an epitaxial structure. For example, you have epitaxially grown Co3O4_111 thin film on Au(111) substrate. You will line up the sample based on the supported substrate (Au111 in this case). Then how should you move the diffractometer motors to reach a specific HKL (404 for example) in Co3O4 lattice system. To solve this problem, you can just select the Co3O4 structure as the working substrate in the widget, then provide the HKL (4,0,4 in this case), then choose the Au(111) as your reference substrate, the Co3O4(404) peak can be calculated by pressing the Calculate button. The calculated HKL is referenced to the Au(111) structure. You can just 'br' (typical command in beamline control software to move motors) to that HKL to reach the required Bragg peak. 

Besides the functionality of q calculation, the simulation of sample orientation and movement of detector can also be achieved in this tab widget. You can tilt the sample (rotation axis is **x** axis), or rotate the sample along surface normal direction once or continually (click the associated radioButton). In the continual rotation mode, the sample will spin around one circle with a rotation speed that can be specified. When you tilt the sample, incidence angle changes accordingly that trigger the change of constraints of UB matrix calculation. Seperately, you can move the detector with two angles (the vertical rotation angle of delta, and the horizontal rotation angle of gam). The RecSpaceViewer will be updated accordingly upon change of sample / detector position.

The last functionality for this widget is simulation of lscan (scaning along a specified rod) and energy scan (scan energy with a fixed q). 
For lscan, specify the HK, L_begin, L_end and L_step, then click lscan button. Make sure the l's in the scan are reachable with the current constraints.
Similarly, the E_scan can be done by pressing escan button given the HKL index, E_begin (starting energy in keV), E_end (ending energy in keV) and E_step (scanning step in keV). The scan results will be displayed in the textEdit box underneath. Note applying escan function will not change the RecSpaceViewer. Differenly, lscan can be simulated in a live mode by checking the live checkBox and specifying the scan_rate (seconds per point). In the live lscan mode, you will see the sample and detector rotates accordingly after each step in the scan. 
### angCalculator
![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/angCalculator.PNG)

In this widget, you can calculate motor angles given HKL index and allowed geometry constraints (4s + 2d has 6 freedom, for which you need to constrain three to calculate a unqiue solution from UB matrix). The underlying api functions are used from [diffcalc](https://diffcalc.readthedocs.io/en/latest/youmanual.html#introduction), open-source beamline control software used by Diamond. The original version is only Python2 basis, I ported the required modules (not all) to Python3 basis. 
For angle calculation, you first need a U matrix, which by default is an 3 by 3 identity matrix (means no misalignment). You can specify U or UB matrix manually by filling the matrix block on top. Besides this way, you can also provide two set the Bragg reflection angles with energy and calculate the UB matrix by pressing 'Calculate and update UB matrix' button. 
For a unique solution of motor angles, apply some constraints. Three nonequivalent constraints are required to calculate angles. Two predefined constraints can be chosen from the comboBox. One (sxrd_ver) is the mode used for surface diffraction in vertical geometry. The incidence angle is eta, which need to be specified. The sample rotation motor in that mode is phi. The other mode (reflectivity), which is commonly used for reflectivity measurment, can be selected as well. Other modes are also possible, just check the associated constrains for DET (detector motors), REF (related to reference angles) and SAMP (motors for sample orientation). Check diffcalc documentation for more details about possible constraints.
After specifing U matrix and angle calculation constraints, you can calculate angles from HKL index or calculate HKL index from angles.
### surfUnitCell
![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/surfUnitCell.PNG)
In this widget, you can generate a cif file / structure file with arbitrary lattice unit cell. A typical cif file from crystallograph database is based on traditional unit cell (not necessarily a primitive unitcell). When you work with a substrate that terminate differently than the traditional unit cell, it is more convenient to generate a new cif file with the associated termination plane. For example, traditional unit cell for Cu single crystal is a fcc hexagonal coordinate system. If you have a Cu single crystal with the terminated crystalline plane of (111) w.r.t the traditional fcc unit cell. 
### Diffractometer
![](https://github.com/jackey-qiu/DaFy/blob/master/Doc/ubmate/diffractometer.PNG)




