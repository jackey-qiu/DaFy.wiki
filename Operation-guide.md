In this section, the functions of different components will be illustrated, including widgets, modules (data, script and parameter instance). Understanding these components will help you understand the underlying logic of working with SuPerRod.

![Fig2](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/main_frame2.png)
Figure 2. Layout of main GUI frame, three main widget frames, including Dataframe, Graphicframe and Codeframe, are labelled along with the associated constituent tab-widgets.

## Introduction of widgets
The main GUI frame (Fig.2) consist of three tab-widget frames, including Dataframe, Graphicframe and Codeframe. You can hide or show these frames by clicking the associated menu item in View tab. You can also resize these frames by click and drag around the associated splitter. On the tool bar, you can find tool icons for, from left to right, 
* 	initializing a new model: this will empty all the metadata holding by the current model, and a dialog will be prompted to ask for saving current model or not.
* 	opening a saved model: this will load all metadata saved in a model file (*.rod). A model fit is a zip file, which archive data, script and parameter instance using pickle dump.
* 	save model: this will save the changes in the opened model with a same model file name (*.rod). A model fit is a zip file, which archive data, script and parameter instance using pickle dump.
* 	save model as: this will save the changes in the opened model with a different model file name (*.rod). A navigator dialog will pop up for locating the file.
* 	simulating a model: script will be compiled, and the fit variable will be calculated. The fit results will be plotted in the Graphicframe. The model structure will also be updated.
* 	running a model: you launch a model run. Figures in Graphicframe will be updated lively (every 3 secs), so do the parameter values in the Parameter panel (lively).
* 	stopping a model run: you stop a running model. The looping will be terminated, and the associated timer will be stopped. The control is given back to user.
* 	calculating the errors: after you finish the model run, you push this button to calculate the errors for each fit parameter. Note the error bar values are only estimated from all intermediate fit results from meta results of all generations, and the error may not accurately represent the statistic errors. If you want to get statistical errors of each fit parameter, you can run a further NLLS fit using the best fit parameters, which is not implemented in SuPerRod. However, the error bar values should give you a good sense of how sensitive the model fit is to each fit parameter. Higher error bar means low sensitivity, and versa vice.
* 	Previous/next model: in batch run mode, you can migrate to next or previous model file by pushing one of these two buttons.
* 	Start/stop batch run: With SuPerRod, it is possible to run your model in a batch mode. The batch run can be started under two different modes. Either run on a single model file, where the fit parameter will be rolling stepwise in each batch task. It is reserved to run a model-independent RAXS model, where each RAXS spectrum is only dependent on five parameters. In this mode, the used data and fitted parameters (5 in one set) will move forward accordingly in the batch process. The other mode is a real batch mode, where you load in a bunch of model files from the model files panel. These model files will be run one after another until the optimization of every loaded model file is finished. 
    To follow up, functions of widgets on each frame will be illustrated in detail.  
### Data Frame

![data_frame](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/data_frame.png)

Dataframe contains one tabWidget, which consist of a Navigator widget, Data widget,  a Viewer widget, a Solver widget, a Grid widget, a Note widget and an Error widget. 
* 	Navigator widget: a container, where you can load all model (*.rod) files in a folder. Double click of the model will launch this model file. If you want to push them to a queue, then click ‘Hook to queue’, which is a ‘must do’ step to start a batch run. If you want to remove these models from queue, then click ‘purge from queue’.
* 	Data widget: a table widget of 5 columns, most are self-explainable. DataID assigns the id of each dataset taking the naming rule of form “Data-HKL”.  fmt column by default are occupied by string of “sym:6bw;l:3r”, which can be changed according to the plotting style you want. The first part of the string before “;” specifies the symbol size (6 here) and symbol filled color (“w”) and symbol edge color (“b”). The second part of the string specify the line color (‘r’) and line width (3) for simulated profiles. Change these string tags accordingly. Acceptable color tags are: “r”, “b”, “k”, “w”, “y”, “m”, “g”.
* 	View widget: a table widget to show the selected dataset, including 8 columns. X column is L column for CTR data, but it can represent other physical variables for other data type. Y column is the intensity column for CTR data. Error column displays the error values. dL and BL column are used for calculating Robinson’s roughness factor. BL is the first Bragg peak L values in a rod, while dL is the L spacing between two adjacent Bragg peaks in a rod. The last column is mask column, which takes bool values (True, or False). A mask value of True means the associated data point will be displayed and used for fitting, while a data point with a False mask value will be masked out for plotting and fitting. But note that masking a data point will not delete the data point.
* 	Solver widget: this is a parameter tree widget to specify the intrinsic parameters for performing differential evolution fitting. Refer to last part of this section to learn of the meaning of k_r, k_m, and methods. 
    * o	Figure of merit function is the cost function you use for model optimization. To fit CTR data, we most likely want to use chi2bar cost function. It is also common to use diff and log cost functions for problems of general purpose. Refer the DaFy/util/fom_funcs.py to learn more details about the definition of different cost functions. 
    * o	Error bar level (>1) is used to estimate the error bars for fit parameters. 
    * o	“Auto save, interval” define the frequency of saving model during model run. 
    * o	“Save evals, buffer” defines the maximum generations allowed. It is a huge number by default. 
    * o	weighting factor/weighting region define the region where you would like to weight the FOM. You may want to set a higher weighting factor at some anti-Bragg peak region for better fit performance. In the weighting region, this is a dictionary with the keys of (H, K) and values of a list of L segment to be considered for weighting. 
    * o	Under Fitting branch, you will see a check box of “start guess”, which toggle two different ways to initialize the values of fit parameter in the first fit generation, either based on random generation (unchecked) or taking current values in the parameter panel. For a new model, we should always uncheck this button, while for a half-done model it may be wise to check it. 
    * o	“Use(Max,Min)” checkbox should be always checked to tell the fit algorithm to search for values within the boundary you define in the parameter panel. It is always better to set boundary for each fit parameter. 
    * o	Population size and generation size define the size of model refinement (refer to last part of this section). Model runs with larger population size converge more slowly but could essentially avoid finding local minimum. Rule of thumb is the population size should be at least 5 times higher than the total number of independent fit parameters (you need to test this by yourself to find the best population size). You can set an arbitrary large generation size, and stop the model run whenever you see FOM profile has converged to a flat line. 
* 	Grid widget: this is a table widget of 7 columns, where you define all fit parameters in terms of set function names, boundaries, fit or freeze check. In the parameter column, we provide the set function names (looks like setParameter1, note you should capitalize the parameter name) for all fit parameters. For example, a function name of rgh.SetA1 will mean a parameter instance rgh containing an attribute A1 to be set by function rgh.SetA1. Therefore, remember the first column is not the name of a fit parameter but the name of the associated set function for setting the value of the associated parameter. In value column, the current best fit parameter values will be displayed in this column. When setting your model, ensure that the value of a parameter should be within the boundary you set for the parameter. The 6th column is the error column, which will be filled after the model run is finished. You can push the button (a cross-like push button found on the tool bar) to calculate the error values. The last column is the linked functions, which are left empty by default. These linked functions will be executed the same time as the associated set functions in the first column. It is a nice quick way if you want to group two fit parameters together during fit. For example, if you put rgh.setA2 in the last column in the row of rgh.setA1, it literally means to group A1 and A2 together to have identical values during model fit. 
* 	Note widget: here you can write down the information about the model fit, sample info and so on. The text info will be saved as well when saving the model file.
* 	Error widget: all error message string will be redirected to be showing here.

### Graphic Frame

![graphic_frame](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/graphic_frame.png)
Figure 4. Layout of each constituent tabWidget in the GraphicFrame, including Data widget(top left), FOM widget (top right), Pars widget (middle left), EDP widget (middle right) and MSV widget (bottom). 

The Graphic Frame contains a tab Widget, which consist of Data widget, FOM widget, Pars widget, FOM scan widget and MSV widget. 
* 	Data widget: display the data profiles (only used datasets) with filled circle symbols, simulated profiles in solid red lines (color can be changed), and calculated profiles for unrelaxed structure (for CTR data only).The figure layout will be expanded accordingly when more datasets are loaded. 
* 	FOM widget: display the evolution of FOM (figure of merit) values during model running. It is a nice way to tell whether or not the model optimization is converged. You will see a more or less straight line spanning most part of the profile if the model fitting has converged. 
* 	Pars widget: display the current best fit values of fit parameters in red filled circles. The values are normalized to range from 0 to 1 using the boundary of each parameter. Besides that, the bar chars illustrate the searching range at the current generation. An aggressive searching corresponds to a long searching bar. When a model is converged, you will most likely see all searching bars converged to a narrow line. This means you cannot improve your fit anymore, and you can stop the model run now.
* 	MSV widget: render the 3D molecular structure based on the opengl rendering engine. You can change the view angle by pushing those buttons on the widget panel. The view angle can be changed as well by clicking and dragging inside the view panel. If you have defined several domains, you can also switch to a different domain by tweaking the spin box. The structure only displays the atoms on the top substrate layer and one sorbate molecule, and the chemical bonds are displayed in the sorbate molecule. The bond lengths are also marked in the figure. 
* 	EDP widget: draw the electron density profile of the system you are fitting. The substrate surface is not necessarily at z=0, it is determined by the atom heights in the associated surface file and the offset height you used in the script. Only total electron density profile is displayed. If you need a fancier EDP, where you show EDP from different contributions, such as substrate, sorbate, water and even Fourier Synthesis from RAXR independent model results, you need to implement your script for this purpose. Contact me for a solution.

### Code Frame

![code](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/script_frame.png)
Figure 5. Layout of each constituent tabWidget in code frame.
***
Code Frame is the place where you display, modify your script. The main widget here is a plaintext editor, which has been styled to highlight Python key words. To use the modifyscript button, you need to define sorbate types, which are stored in a script module to be loaded in main GUI name space. In addition, you should also define name tags in the standard script file, so that the script block for defining sorbate can be located. It is a handy feature, but you don’t have to use it if you don’t know how to get around with the coding trick. The functionality of choosing predefined sorbate type is now only implemented in the model related to CO2 reduction on Cu(100) surface. In addition, it should be noted that you cannot mix-use tab-space and normal space in the editor, otherwise error will be prompted. Therefore, you should always use normal space for indentation. 

The script will be compiled upon model simulation through “exec script_string”. After compiling, the variables and functions will be stored in the name space of model.script_module, which is defined in the main GUI frame class. I will elaborate below the guides to setup the script for model fitting.
### Data format
Data loader loads data file of contents in a special format. Data file is an ascii file, which must contain 8 columns of space separated numeric values. When the data file is loaded, the data loader will split the data values into multiple date sets according to the values of second and third columns. The rows with same values in both 2nd and 3rd columns will be grouped into one dataset. For example, rows with the 2nd column values of 0 and 3rd column values of 0 will be assigned to a separated data instance, which will be named as Dataset_00L.  For each dataset, a special name will be assigned to each column in the associated data instance. From column 1 to column 8, the corresponding names are ‘x’, ‘h’, ‘k’, ‘Y’, ‘y’, ‘error’, ‘BL’ and ‘dL’. While ‘x’, ‘y’, ‘error’ are direct attributes of the data instance, the others are stored in the extra_data attribute, which is a normal Python dictionary. For example, if we define a data instance with a name of data, one-to-one corresponding match between the original column in the data file and the name space defined in data instance is as follows: 
* 1st column: `data.x`, 
* 2nd column: `data.extra_data[‘h’]`, 
* 3rd column: `data.extra_data[‘k’]`, 
* 4th column: `data.extra_data[‘Y’]`, 
* 5th column: `data.y`, 
* 6th column: `data.error`, 
* 7th column: `data.BL`,
* 8th column: `data.dL`.

When dealing with CTR/RAXR data, you stick to the data format as follows:
1.   For CTR data, x column is L column, Y column is filled with 0
1.   For RAXR data, x column is energy column, Y column is L column
1.   h, k columns are holding H, K values
1.   y column is holding background-subtracted intensity of CTR signal
1.  BL and dL are two values for roughness calculation, of which BL represents smallest Bragg peak L along one rod, dL represents L interval spacing between two adjacent Bragg peak.

If the data you want to load is not in CTR format, to make successful loading, assure:
1. > your data file has 8 columns
1. > columns are space-separated (or tab-separated)
1. > you can add comment lines heading with "#"
1. > if your data has <8 columns, then fill the unused columns with 0
1. > to assess your data column, you should use the naming rule described above, although the real meaning of each column, eg x column, could be arbitrary depending on your data. For example, if you put frequency values to the first column(x column), then to access this column, you use data.x to achieve the frequency values.

Data file of 8 columns should be enough to cover many different data format situations. You can freely format your datafile, as long as you remember which column corresponds to what and how to extract them from a data instance. If you fill, for example, frequency data in first column, then to extract them using `data.x`. If you do it differently by filling the frequency data in 8th column, the to extract them using `data.extra_data[‘dL’]`, which has no literal connection with the name “dL” to the meaning of your values (frequency). If you know the naming rule for a data instance, you should know how to extract the data column you would like to use in your model script. 
### Script module
Script module (named script_module) is a `module` attribute of the `model` instance, which is defined in the main GUI object.  `script_module` holds a name space, which include all object variables defined in your script. Besides that, it also holds the data list (named `data`), which is a list dataset instances. For example, you can achieve the first dataset instance using `model.script_module.data[0]`. Then obviously, `model.script_module.data[0].x` will return the first column of this dataset. As a user, you don’t need to manipulate script module for your modeling, but it can help you understand the logic flow map shown below.
### Fit Parameters
Defining fit parameters is an indispensable part of setting up a model. It is extremely flexible and convenient to define a fit parameter in SuPerRod. All you need to do is implementing the associated set function for each parameter. In other words, you should wrap a parameter as an property attribute of a class instance. Let’s take one class instance objects (obj1) as an example here. I define and initialize an attribute named attr1 in this object through: 
`self.attr1 = 1`
At the same time, I also define the associated set function for this attribute (you can also use the decorator `@property` for the same purpose).

```python
def setattr1(self, val): 
    self.attr1 = val
```

With these steps, you have already defined a fit parameter and its set function. In the parameter table (Fig. 2, bottom right), you can filled one row of the first column with the set function name, i.e `obj1.setattr1`, then the program knows you want to fit the attribute `attr1` living in the name space of `obj1`. Besides this way, there is a built-in class object (`UserVars`) you can import to quickly set up a fit parameter. In your script, you can simply import it through `from models.utils import UserVars`. Then the same work shown above can be done in a much more concise and easier way: 

```python
obj1 = UserVars()
obj1.new_var(“attr1”,1)
```

In summary, you can create your fit parameters through defining the attribute of any class object along with its set function or using built-in class object (`UserVars`). Both ways could be helpful in different situations. 
