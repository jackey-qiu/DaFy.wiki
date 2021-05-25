To build a CTR model, you need to formulate the model script module, which is the most difficult part. To aid the script construction, a GUI dialog of script_generator is available to help you generate your script in no time.
Before going, you should have the bulk file and the surface files ready.

#### What is bulk file? Bulk file an ascii file containing information of all atoms in one bulk unit cell.
* This is an ascii file of 8 columns, values are comma seperated. From 1st to 8th columns are atom ids, atom elements, fractional **x** coordinate, fractional **y** coordinate, fractional **z** coordinate, Debye Waller factor, occupancy, multiplication factor (not used in model).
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
In the code panel of the main GUI, push the button 'GenrateScript' to open the script generator dialog panel. You will see a dialog widget poping up like the following screenshot figure. Here you need to fill out the information for Bulk and RAXS. Besides, there are another three tab widgets to be filled, i.e. Surface, Sorbate, Script. Let's take at look at this one by one in the following sections.
## Bulk information
On the top of the poped dialog, most information blocks are straighforward. 
* Bulk structure file:  give the full path to the bulk file
* Lattice parameters: give the lattice parameters in a square bracket. eg [1,1,1,90,90,90] corresponding to [a,b,c,alpha,beta,gamma]
* Surface offset: the correction factors for x and y coordinates if the basis vector c is not defined such that it go through one lattice point. The result is that the arbitrary define c vector is not a space-filling vector, we need extra two correction factors in the calculation of momentum transfer Q in the defined surface coordinate system. Refer to [Trainor et al_2002](https://onlinelibrary.wiley.com/doi/abs/10.1107/S0021889802013985) for details. If you choose the unit cell in a traditinal way that features space-filling in all directions, then this offset will be 0 in a format of `{'delta1': 0.0, 'delta2': 0.0}`.
* Energy: give the X-ray energy in keV you used for collecting CTR data
## RAXS information
If you are not familiar with RAXS technique, refer to this paper [Parks_Fenter_2002](https://onlinelibrary.wiley.com/doi/abs/10.1107/S0021889806053131) for details.
* RAXS_el: give the resonant element
* Edge (ev): give the absorbtion edge you used for collection RAXS data
* RAXS dataset number: how many RAXS dataset do you have?
* Fit mode: either MI for model-independent model or MD for model-dependnet mode
* f1f2 file: full path to the file for Anomalous Scattering Coefficients(f' and f").The file has three columns, which correspond to f', f" and energy (in eV). Values are space seperated. See one example [f1f2](https://github.com/jackey-qiu/DaFy/blob/master/util/batchfile/hematite_rcut/As_K_edge_March28_2018.f1f2) here.


