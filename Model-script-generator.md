To build a CTR model, you need to formulate the model script module, which is the most difficult part. To aid the script construction, a GUI dialog of script_generator is available to help you generate your script in no time.
Before going, you should have the bulk file and the surface files ready.

#### What is bulk file? Bulk file an ascii file containing information of all atoms in one bulk unit cell.
* This is an ascii file of 8 columns, values are comma seperated. From 1st to 8th columns are atom ids, atom elements, fractional **x** coordinate, fractional **y** coordinate, fractional **z** coordinate, Debye Waller factor (u or B), occupancy, multiplication factor (not used in model).
* Atom ids should be uniquely defined, duplicated atom ids are not acceptable.
* Note the coordinates of atoms is determined based on one unit cell with an origin at (0,0,0). You should not include translational symmetry copies of one atom. For example atom at (1.5,0.5,0.5) is a symmetry copy of (0.5,0.5,0.5). 
* Although you can list atoms in any order, it is recommended to list atoms according to fractional z then to fractional x then to fractional y. The atom ids are recommended to be named in such a way that you can easily tell which layer this atom is from. For example, 'Fe1_1' and 'Fe2_1' are ids for two Fe atoms sitting at Layer 1.
* You can add comments by heading the row with '#'.
* Atoms defined in bulk file are freezed and should not be changed in the CTR model. 
* You need only one bulk file for a CTR model.
* See one example of [bulk file](https://github.com/jackey-qiu/DaFy/blob/master/util/batchfile/hematite_rcut/bulk.str)
#### What is surface file? Surface file an ascii file containing information of all atoms in one surface unit cell.
* The file format is the same as bulk file (8 columns, comma seperted ...)
* Atom coordinates are determined based on a unit cell of origin at (0,0,0). The physical offset of 1 unit cell height from bulk slab will be taken care of in the API function for structure factor calculation.
* The atomic structure defined in surface file is not necessarily the same as bulk file. You can define arbitrarily the surface atoms considering factors, like termination difference, surface reconstruction.
* Unique names should also be respected in making your surface files. The atom names should not chosen from those that have been used in bulk file.
* You can define multiple surface files, each surface file will correspond to one domain in the CTR model.
* See one example of [surface file](https://github.com/jackey-qiu/DaFy/blob/master/util/batchfile/hematite_rcut/full_layer2.str)

# Going through the script generator step by step
In the code panel of the main GUI, push the button 'GenrateScript' to open the script generator dialog panel. You will see a dialog widget poping up like the following screenshot figure. Here you need to fill out the information for Bulk and RAXS. Besides, there are another three tab widgets to be filled, i.e. Surface, Sorbate, Script. Let's take at look at this one by one in the following sections. Notice three handy buttons on top are available to quickly load the associated bulk file and surface file and crystal lattice parameters for either hematite (1-102), or Cu(001) or muscovite (001). If you will work on one of these substrates, you can take advantage of pusing the associated preset button. If not, then you need to manually fill in all those missing information according to the following guidance.

![code_generator1](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/code_generator1.png)

## Bulk information
On the top of the poped dialog, most information blocks are straighforward. 
* Bulk structure file:  give the full path to the bulk file
* Lattice parameters: give the lattice parameters in a square bracket. eg [1,1,1,90,90,90] corresponding to [a,b,c,alpha,beta,gamma]
* Surface offset: the correction factors for x and y coordinates if the basis vector c is not defined such that it go through one lattice point. The result is that the arbitrary define c vector is not a space-filling vector, we need extra two correction factors in the calculation of momentum transfer Q in the defined surface coordinate system. Refer to [Trainor et al_2002](https://onlinelibrary.wiley.com/doi/abs/10.1107/S0021889802013985) for details. If you choose the unit cell in a traditinal way that features space-filling in all directions, then this offset will be 0 in a format of `{'delta1': 0.0, 'delta2': 0.0}`.
* Energy: give the X-ray energy in keV you used for collecting CTR data
* T_factor: tag label to specify the type of DWF parameter, either 'u' or 'B'.
## RAXS information
If you are not familiar with RAXS technique, refer to this paper [Parks_Fenter_2002](https://onlinelibrary.wiley.com/doi/abs/10.1107/S0021889806053131) for details.
* RAXS_el: give the resonant element
* Edge (ev): give the absorbtion edge you used for collection RAXS data
* RAXS dataset number: how many RAXS dataset do you have?
* Fit mode: either MI for model-independent model or MD for model-dependnet mode
* f1f2 file: full path to the file for Anomalous Scattering Coefficients(f' and f").The file has three columns, which correspond to f', f" and energy (in eV). Values are space seperated. See one example [f1f2](https://github.com/jackey-qiu/DaFy/blob/master/util/batchfile/hematite_rcut/As_K_edge_March28_2018.f1f2) here.
## Surface slabs information
* folder: give the folder path where you store all the surface files
* files: file names of surface file. You can give multiple file names here, files must be space sperated.
* Extract button: extract the surface file information. You should see a table view listing all the atom information in the surface files. Note the slab column contains incremental integers according to the index of surface domain. If you have two surface files, then the rows with slab index of 1 represent atoms from first domain, while index of 2 represent atoms from second domain.
   * You can define atom_group by editing the last column. Atoms from the same domain or from different domains can be groupped together.
   * By default, the values are all NaN in the last column. A value of NaN will be ignored for creating atom group. 
   * For example, if you want to group atoms from first atomic layer together, you can type in a name different from NaN in rows of the associated atoms. For atom group, you can further define the sym_matrix, which is a list containing 9 values (will be reshapped to 3*3 matrix) defining the symmetry relation among groupped atoms. By default, all groupped atoms move in the same way (same direction by same amount).
* DrawStructure: will render a 3by3 molecular structure with each atom marked by its id. You need to pick those atoms you want to display by setting the show column values (0 not showing, 1 showing) in the abovementioned tableview. Normally, we only want to show the top few atom layers to better locate the potential surface binding sites. Note the label of each atom is made of its id and the translation offset. For example a label of 'Fe1_1_0x' will mean atom of id 'Fe1_1_0' shifted by 1 unit cell in positive x direction (a axis). These labels are very useful for setting sorbate binding geometry, which will be discussed in the following section. To change the camera view angle of the structure, you can simply click and drag to orient the MS properly. You may also want to pan the view by pushing the pan button to make a better view.
## Sorbate information
In CTR model, we often need to deal with sorbate species that are associated with the substrate surface in different binding geometries, including inner-sphere binding mode and/or outer-sphere binding mode. The inner-sphere binding configuration features surface complex species bonding to reactive surface sites (typically undercoordinated surface oxygen groups). Depending on how many covalent bonds are formed in the surface bonding, we can further define the binding geometries according to monodentate (one chemical bond formation), bidentate (two chemical bonds formation) and tridentate (three chemical bonds formation) binding geometries. The complexity will even increase if we consider the diversity of local geometry of surface complex species, such as trigonal pyramid, tetrahedral, octahedra structural motifs (there are more), and surface sites to which these motif would bind to. It is nontrivial to define a standadized class object to cover all sorbate binding cases. Instead of making that big efforts to make one class object, numerouse class objects are defined according to the type of structural motif. Inside each class object, different factory functions are defined to consider different binding configuraitons for the structural motif. This way makes the code extention to consider new sorbate binding cases easier, you just need to create the associated class object or the associatedd factory function in one of the predefined classs objects. 

The whole idea of defining seemingly complicated binding geometry objects is to fit the model in a sensible way. It is definetly better to vary the geometry parameters (e.g. bond length, bond angle) (called geometry mode from here on) than to directly manipulate the atom positions through changing the coordinates during model fitting (called coordinates mode afterwards). The danger of changing atom coordinates lies in the fact that we cannot predict how the atom will move and how the binding geometry will look like in the end. On the contrary, in the geometry mode through changing the bond length/bond angle or relative rotation angle, the binding geomtry is always guaranteed during model fit, which also speed up the convergence of model fit.  
The following is a screenshot picture of the sorbate tab widget, where you can set the sorbate binding configuration as well as the surface symmetry of the sorbate motif.

![sorbate_info](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/code_generator2.png)

In the following sections, I will elaborate all predefined geometry modes. 

### [1. TrigonalPyramid motif](https://github.com/jackey-qiu/DaFy/wiki/TrigonalPyramid-motif)
### [2. Tetrahedra motif](https://github.com/jackey-qiu/DaFy/wiki/Tetrahedra-motif)
### [3. Octahedra motif](https://github.com/jackey-qiu/DaFy/wiki/Octahedra-motif)
### [4. Gaussian motif](https://github.com/jackey-qiu/DaFy/wiki/Gaussian-motif)
### [5. CarbonOxygen motif](https://github.com/jackey-qiu/DaFy/wiki/CarbonOxygen-motif)
After filling the setting table, you should push Apply button for the settings to take effect. If the settings are successful, you should see a sorbate instance string (eg Sorbate_1) showing in the LineEdit widget labeled as 'sorbate slabs already set'. You can set multiple sorbate instances on the same or different surface slab if necessary. Just repeat the previous step, but don't forget the spin up by 1 the spinbox widget labeled as 'Sorbate slab index'.
### Surface symmetry
As the last step, you should specify the surface symmetry for sorbate motif. It contains at least one `[[1,0],[0,1]]` with `t = [0,0]`, which is itself. Depending on the lattice of the substrate you work with, there maybe more than one surface symmetry availale. For example, on hematite rcut plane, there is glide plane symmetry running along x =1/4 or 3/4. Then the right surface symmetry for this case will be `[[-1,0],[0,1]]` with `t = [0.5,0.5]`. Then you can add two surface symmetries in this case. Note if you have multiple surface symmetries, the real occupancy of the sorbate species should be scaled by the number of symmetry copies. For example, if you got an occupancy of 0.3 for the sorbate motif considering two symmetry copies, then the total occupancy is actually 0.6 with 0.3 for each symmetry copy. To add symmetry copy, there are some predefined symmetry listing in the 'Predefined symmetry' comboBox where you can pick as wish. If the symmetry you want is not in the predefined list, just type in the matrix and offset lineEdit directely and then push the button 'Add'.
### Final step to generate model script
After all these steps, you are ready to generate the script. You simply push the button of Generate Script located at the bottom right of the dialog panel. After this, you can check the generated script in the Script tab widget. This script can be transfered to the main GUI script widget by pressing the button of Transfer. You are all set now, and you are free to close the dialog and go back to the main GUI to simualte the model script you just created.