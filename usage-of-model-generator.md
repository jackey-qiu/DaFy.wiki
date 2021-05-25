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
#### What is surface file? Surface file an ascii file containing information of all atoms in one surface unit cell.
* The file format is the same as bulk file (8 columns, comma seperted ...)
* Atom coordinates are determined based on a unit cell of origin at (0,0,0). The physical offset of 1 unit cell height from bulk slab will be taken care of in the API function for structure factor calculation.
* The atomic structure defined in surface file is not necessarily the same as bulk file. You can define arbitrarily the surface atoms considering factors, like termination difference, surface reconstruction.
* Unique names should also be respected in making your surface files. The atom names should not chosen from those that have been used in bulk file.
* You can define multiple surface files, each surface file will correspond to one domain in the CTR model.
* See one example of [surface file](https://github.com/jackey-qiu/DaFy/blob/master/util/batchfile/hematite_rcut/full_layer2.str)
