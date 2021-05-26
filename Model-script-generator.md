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

![code_generator1](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/code_generator1.png)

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

The whole idea of defining seemingly complicated binding geometry objects is to make the model fitting in a sensible way. It is definetly better to vary the geometry parameters (e.g. bond length, bond angle) (called geometry mode from here on) than to directly manipulate the atom positions through changing the coordinates during model fitting (called coordinates mode afterwards). The danger of changing atom coordinates lies in the fact that we cannot predict how the atom will move and how the binding geometry will look like in the end. On the contrary, in the geometry mode through changing the bond length/bond angle or relative rotation angle, the binding geomtry is always guaranteed during model fit, which also speed up the convergence of model fit.  

In the following sections, I will elaborate all predefined geometry modes.
* **TrigonalPyramid motif**: The sorbate element sit at the apex (A) that from a pyramid with three coordinated atoms (O1, O2, O3), see he figure below to learn the geometrical relation in the configuration. To ease the following description, let's make the following definitions. sorbate atom: the atom that occupy the apex of the pyramid (Pb atom in the following figure); foreign coordinated atom: the coordinated atom that is not from substrate slab (O3 in the following figure); surface binding site atoms: the coordinated atoms that are from the substrate slab (O1 and O2 in the following figure).
    * **BD_CASE_TP**: bidentate binding mode (two of coordinated atoms are provided by substrate surface atoms). Pick the right item in the two comboBox (Motif type and predefined subMotifs) in the sorbate tab, then click the button [Extract settings]. A tableview will show up underneath with initialized values. You should modify these init values accordingly.
   * ![BD_TP](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/BD_TP_geometry.png)
        * **sorbate**: index of sorbate,same as the spinBox value. You can define multiple sorbates on the same surface substrate by simply changing the sorbate index.
        * **motif**: BD_CASE_TP (don't change this)
        * **ids**: two-item list, which you define the id of the sorbate atom and the foreign coordinated atom. You can define the name in your own style as long as they are not used in the substrate and bulk unit cell.
        * **anchor_id**: the id of sorbate atom (one of the ids defined above)
        * **substrate_domain**: the object name of substrate domain. This name has to be unique if there are multiple surface domains. You can name it like surface_1 for domain 1, surface_2 for domain 2 and so on. Keep this simple.   
        * **attach_atm_ids**: the ids of two binding site atoms. It is a good place where you should switch to the surface tab to check the molecular structure and get the surface atoms that you want to consider for surface complexation.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms. This tag info can be read out from the molecular structure view as well.
        * **anchor_ref**: id for the anchor atom. This anchor ref is used to define a reference such that when the rotation angle phi = 0 (see below for definition of phi), this anchor atom is coplaner with the sorbate atom and two binding site atoms. You can set the associated metal center that form a substrate structural motif containing two binding site atoms (eg the Fe atom in the above figure). If those two binding site atoms are of a same height, you can just set it to None.
        * **anchor_offset**: x, y translation symmetry tag for anchor_ref atom as described in aforementioned offset.
        * **mode**: BD, means bidentate. Should not change it.
        * **mirror**: bool, define the handedness of the foriegn coordinated atom in reference to the sorbate atom. The effect you will see is the atom will be placed either left (mirror = True) or right (mirror = False) side of the plane formed by sorbate atom and two surface binding site atoms (see the figure above).
        * **switch**: bool, just change the order of attach_atm_ids. If you see the sorbate atoms are burried inside the surface substrate, then you don't have set the switch right. In this case, just set the switch to the other possible case (either True or False).
        * **top_angle**: angle of O1-Pb-O2 (in degree) in the above figure.
        * **phi**: rotation angel in degree (φ shown in the figure above). The surface complex motif rote about the axis (defined by the surface binding site atoms) by this degree. When phi = 0, sorbate atom, two surface binding site atoms and the anchor atom will be coplanar.
        * **edge_offset**: list of two items (δ1 and δ2 shown in the figure above) defining the offset (in Å) of one A-O (O from substrate surface) and one A-O (O is the foriegn coordinated atom).
        * **angle_offset**: angle offset in degreee (θ shown in the figure above, can be negative or positive number)to define the position of foriegn coordinated atom.
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

   * **TD_CASE_TP**: tridentate binding mode (all three coordinated atoms are provided by substrate surface atoms). The given three coordinates will not form an equilateral triangle. To make a dummpy equilateral triangular base for the pyramid construction, we stick to the scheme shown in the following figure to calculate the dummpy point. Note in the following figure the geometry solution is for octahedra motif. However, the way to calculate the dummpy point is also fit in this case. Pick the right item in the two comboBox (Motif type and predefined subMotifs) in the sorbate tab, then click the button [Extract settings]. A tableview will show up underneath with initialized values. You should modify these init values accordingly.
   * ![TD_mode](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/TD_mode.png)
   * Figure. _Geometrical solution of the Sb position in a tridentate binding mode (A1, A2, and A3 represent three anchored O atoms forming the tridentate binding site). A bisecting plane through the center point of A1A2 (o) is used to find a dummy point A3’ which forms an equilateral triangle with A1 and A2 and is nearest to A3. To locate A3’, a circle centered at o on the bisecting plane is drawn with a radius which makes each point on the circle form an equilateral triangle with A1 and A2. Then A3 is projected on the bisecting plane to point A3prj, which is connected to point o. Based on this, oA3prj will cross the dummy point A3’ on the circle. With dummy point A3’ computed, the position for Sb (shown as purple ball labeled Sb) as well as positions for the other three distal oxygens (red balls without labels) can be calculated by knowing the dihedral angles (OSbO) is 90° and the SbO bond length. Note the dummy point A3’ does not exist in the real model structure; it only serves as a reference to calculate the Sb and distal O atom positions in a regular octahedral geometry._

        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always TD_CASE_TP
        * **ids**: one item list, id for the sorbate atom.
        * **els**: one item list, element symbol for the sorbate atom.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: the ids of three binding site atoms. 
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: TD, means tridentate. Should not change it.
        * **mirror**: bool, define the handedness of the sorbate atom. If sorbate atom is burried in the substrate, then you should set mirror to the other bool value.
        * **top_angle**: same definition as above.
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.
   * **OS_CASE_TP**: outer-sphere binding mode (no coordinated atoms are provided by substrate surface atoms). Pick the right item in the two comboBox (Motif type and predefined subMotifs) in the sorbate tab, then click the button [Extract settings]. A tableview will show up underneath with initialized values. You should modify these init values accordingly.
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always OS_CASE_TP
        * **ids**: four item list, ids for the sorbate atom and three foreign coordinated atoms.
        * **els**: four item list, element symbols for the constituent atoms.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: one item list containing the id of surface binding site atom. This is a dummpy site, which will not be anchored by sorbate atoms in the outer-sphere binding mode. This atom serves as a reference for setting the height offset of surface complex species. The height of sorbate atom will be set relative to the height of this atom.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: OS, means outher-sphere binding mode. Should not change it.
        * **r_sorbate_O**: the bond length of covalent bond of sorbate-O.
        * **ang_O_M_O**: alias of top_angle defined above
        * **phi**: rotation angle along z axis (alias to the rotation_z defined below)
        * **rotation_x**: rotation angle along x axis (a basis vector)
        * **rotation_y**: rotation angle along y axis (b basis vector)
        * **rotation_z**: rotation angle along z axis (c basis vector)
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

* **Tetrahedra motif**: The sorbate element sit at the center of a tetrahedra, of which four corners are occupied by coordinated atoms (usually O atom). To ease the following description, let's make the following definitions. sorbate atom: the atom that occupy the center of the tetrahedra motif; foreign coordinated atoms: the coordinated atoms that are not from substrate slab; surface binding site atoms: the coordinated atoms that are from the substrate slab. Pick the right item in the two comboBox (Motif type and predefined subMotifs) in the sorbate tab, then click the button [Extract settings]. A tableview will show up underneath with initialized values. You should modify these init values accordingly.
   * **BD_CASE_TH**: bidentate binding mode (two of coordinated atoms are provided by substrate surface atoms). The items in the setting tablee.
        * **sorbate**: index of sorbate,same as the spinBox value. You can define multiple sorbates on the same surface substrate by simply changing the sorbate index.
        * **motif**: BD_CASE_TH (don't change this)
        * **ids**: three-item list, which you define the id of the sorbate atom and the foreign coordinated atoms. You can define the name in your own style as long as they are not used in the substrate and bulk unit cell.
        * **els**: four item list, element symbols for the constituent atoms.
        * **anchor_id**: the id of sorbate atom (one of the ids defined above)
        * **substrate_domain**: the object name of substrate domain. This name has to be unique if there are multiple surface domains. You can name it like surface_1 for domain 1, surface_2 for domain 2 and so on. Keep this simple.   
        * **attach_atm_ids**: the ids of two binding site atoms. It is a good place where you should switch to the surface tab to check the molecular structure and get the surface atoms that you want to consider for surface complexation.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms. This tag info can be read out from the molecular structure view as well.
        * **anchor_ref**: id for the anchor atom. This anchor ref is used to define a reference such that when the rotation angle phi = 0 (see below for definition of phi), this anchor atom is coplaner with the sorbate atom and two binding site atoms. You can set the associated metal center that form a substrate structural motif containing two binding site atoms (eg the Fe atom in the above figure). If those two binding site atoms are of a same height, you can just set it to None.
        * **anchor_offset**: x, y translation symmetry tag for anchor_ref atom as described in aforementioned offset.
        * **mode**: BD, means bidentate. Should not change it.
        * **mirror**: bool, define the handedness of the foriegn coordinated atom in reference to the sorbate atom. The effect you will see is the atom will be placed either left (mirror = True) or right (mirror = False) side of the plane formed by sorbate atom and two surface binding site atoms (see the figure above).
        * **switch**: bool, just change the order of attach_atm_ids. If you see the sorbate atoms are burried inside the surface substrate, then you don't have set the switch right. In this case, just set the switch to the other possible case (either True or False).
        * **top_angle_offset**: offset (positive or negative values in degree) from the ideal angle of O1-M-O2 (109.5 degree) in a tetrahedra geometry.
        * **phi**: rotation angel in degree (φ shown in the figure above). The surface complex motif rote about the axis (defined by the surface binding site atoms) by this degree. When phi = 0, sorbate atom, two surface binding site atoms and the anchor atom will be coplanar.
        * **edge_offset**: list of two items defining the offset (in Å) of two M-O bonds(O from substrate surface).
        * **angle_offset**: angle offset in degreee (list of two items) to apply extra bond length offset to two foriegn coordinated atoms.
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

   * **TD_CASE_TH**: tridentate binding mode (all three coordinated atoms are provided by substrate surface atoms). Refer to case of TD_CASE_TP for how to compute the dummpy point.
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always TD_CASE_TH
        * **ids**: two item list, id for the sorbate atom and one foreign coordinated atom.
        * **els**: two item list, element symbols for the sorbate atom and foreign coordinated atom.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: the ids of three binding site atoms. 
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: TD, means tridentate. Should not change it.
        * **mirror**: bool, define the handedness of the sorbate atom. If sorbate atom is burried in the substrate, then you should set mirror to the other bool value.
        * **center_offset**: moving the sorbate atom away from its ideally calculated positino along the axis formed by the tetrahedra center and the foriegn coordinated atom by this center_offset (Å). The effect is either pushing the sorbate atom down or pulling it up.
        * **edge_offset**: instead of moving sorbate atom, here move the foreign coordinated atom along the same axis.
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

   * **OS_CASE_TH**: outer-sphere binding mode (no coordinated atoms are provided by substrate surface atoms). 
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always OS_CASE_TH
        * **ids**: five item list, ids for the sorbate atom and four foreign coordinated atoms.
        * **els**: five item list, element symbols for the constituent atoms.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: one item list containing the id of surface binding site atom. This is a dummpy site, which will not be anchored by sorbate atoms in the outer-sphere binding mode. This atom serves as a reference for setting the height offset of surface complex species. The height of sorbate atom will be set relative to the height of this atom.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: OS, means outher-sphere binding mode. Should not change it.
        * **r_sorbate_O**: the bond length of covalent bond of sorbate-O. A negative r value will flip the motif upside down.
        * **phi**: rotation angle along z axis (alias to the rotation_z defined below)
        * **rotation_x**: rotation angle along x axis (a basis vector)
        * **rotation_y**: rotation angle along y axis (b basis vector)
        * **rotation_z**: rotation angle along z axis (c basis vector)
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

* **Octahedra motif**: The sorbate element sit at the center of an octahedra, of which six corners are occupied by coordinated atoms (usually O atom). To ease the following description, let's make the following definitions. sorbate atom: the atom that occupy the center of the tetrahedra motif; foreign coordinated atoms: the coordinated atoms that are not from substrate slab; surface binding site atoms: the coordinated atoms that are from the substrate slab. Pick the right item in the two comboBox (Motif type and predefined subMotifs) in the sorbate tab, then click the button [Extract settings]. A tableview will show up underneath with initialized values. You should modify these init values accordingly.
   * **BD_CASE_OH**: bidentate binding mode (two of coordinated atoms are provided by substrate surface atoms). The items in the setting table:
        * **sorbate**: index of sorbate,same as the spinBox value. You can define multiple sorbates on the same surface substrate by simply changing the sorbate index.
        * **motif**: BD_CASE_OH (don't change this)
        * **ids**: five-item list, which you define the id of the sorbate atom and the foreign coordinated atoms. You can define the name in your own style as long as they are not used in the substrate and bulk unit cell.
        * **els**: five item list, element symbols for the constituent atoms.
        * **anchor_id**: the id of sorbate atom (one of the ids defined above)
        * **substrate_domain**: the object name of substrate domain. This name has to be unique if there are multiple surface domains. You can name it like surface_1 for domain 1, surface_2 for domain 2 and so on. Keep this simple.   
        * **attach_atm_ids**: the ids of two binding site atoms. It is a good place where you should switch to the surface tab to check the molecular structure and get the surface atoms that you want to consider for surface complexation.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms. This tag info can be read out from the molecular structure view as well.
        * **anchor_ref**: id for the anchor atom. This anchor ref is used to define a reference such that when the rotation angle phi = 0 (see below for definition of phi), this anchor atom is coplaner with the sorbate atom and two binding site atoms. You can set the associated metal center that form a substrate structural motif containing two binding site atoms (eg the Fe atom in the above figure). If those two binding site atoms are of a same height, you can just set it to None.
        * **anchor_offset**: x, y translation symmetry tag for anchor_ref atom as described in aforementioned offset.
        * **mode**: BD, means bidentate. Should not change it.
        * **mirror**: bool, define the handedness of the foriegn coordinated atom in reference to the sorbate atom. The effect you will see is the atom will be placed either left (mirror = True) or right (mirror = False) side of the plane formed by sorbate atom and two surface binding site atoms (see the figure above).
        * **switch**: bool, just change the order of attach_atm_ids. If you see the sorbate atoms are burried inside the surface substrate, then you don't have set the switch right. In this case, just set the switch to the other possible case (either True or False).
        * **top_angle_offset**: offset (positive or negative values in degree) from the ideal angle of O1-M-O2 (109.5 degree) in a tetrahedra geometry.
        * **phi**: rotation angel in degree (φ shown in the figure above). The surface complex motif rote about the axis (defined by the surface binding site atoms) by this degree. When phi = 0, sorbate atom, two surface binding site atoms and the anchor atom will be coplanar.
        * **dr1, dr2, dr3**: defining the offsets (in Å) of three M-O bonds(O from substrate surface).
        * **angle_offset**: angle offset in degreee (list of two items) to apply extra bond length offset to two foriegn coordinated atoms.
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

   * **TD_CASE_OH**: tridentate binding mode (all three coordinated atoms are provided by substrate surface atoms). Refer to case of TD_CASE_TP for how to compute the dummpy point.
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always TD_CASE_OH
        * **ids**: four item list, id for the sorbate atom and three foreign coordinated atom.
        * **els**: four item list, element symbols for the sorbate atom and foreign coordinated atom.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: the ids of three binding site atoms. 
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: TD, means tridentate. Should not change it.
        * **mirror**: bool, define the handedness of the sorbate atom. If sorbate atom is burried in the substrate, then you should set mirror to the other bool value.
        * **dr1,dr2,dr3**: edge offset of three M-O bonds (O is one of the foreign coordinated atoms).
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

   * **OS_CASE_OH**: outer-sphere binding mode (no coordinated atoms are provided by substrate surface atoms). 
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always OS_CASE_OH
        * **ids**: seven item list, ids for the sorbate atom and four foreign coordinated atoms.
        * **els**: seven item list, element symbols for the constituent atoms.
        * **anchor_id**: id for the sorbate atom.
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: one item list containing the id of surface binding site atom. This is a dummpy site, which will not be anchored by sorbate atoms in the outer-sphere binding mode. This atom serves as a reference for setting the height offset of surface complex species. The height of sorbate atom will be set relative to the height of this atom.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: OS, means outher-sphere binding mode. Should not change it.
        * **r_sorbate_O**: the bond length of covalent bond of sorbate-O.
        * **phi**: rotation angle along z axis (alias to the rotation_z defined below)
        * **rotation_x**: rotation angle along x axis (a basis vector)
        * **rotation_y**: rotation angle along y axis (b basis vector)
        * **rotation_z**: rotation angle along z axis (c basis vector)
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

* **Gaussian motif**: Gaussian motif is not a geometry-based structure, but simply a sequence of atoms (called Gaussian sorbate atoms afterwards) occupying along the z axis. The x, y coordinates of each atom will not be used for model fitting. This motif is useful if you have only specular rod data, which is only a function of z coordinates. The molecular structure seen in the MSV widget is physically meaningful only from the perspective of average electron density distribution along surface normal direction, you should not interprete the structue as those described above in a 3D space (the x, y coordinates are not determined in this case). Therefore, it makes more sense to check the electron density profile. There is only one subMotif (GS_FLAT). Items in the setting table are as follows:
    * **GS_FLAT**
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always GS_FLAT
        * **ids**: list, ids for the Gaussian sorbate atoms. You can give any number of ids.
        * **els**: element symbols for the constituent atoms. It should have the same length as ids
        * **anchor_id**: id for the first Gaussian atom (closest to the substrate surface).
        * **substrate_domain**: the object name of substrate domain. See more details in the case of BD_CASE_TP.
        * **attach_atm_ids**: one item list containing the id of surface binding site atom. This is a dummpy site, which will not be anchored by sorbate atoms in this binding mode. This atom serves as a reference for setting the height offset of the Gaussian atom species. The height of anchor sorbate atom (id is anchor_id) will be set relative to the height of this atom.
        * **offset**: x, y translation symmetry tag (either None, '+x', '-x', '+y'or '-y') of the surface binding site atoms.
        * **mode**: OS, means outher-sphere binding mode. Should not change it.
        * **first_peak_height**: The relative height of the anchor atom with respect to the attach atom (attach_atm_ids).
        * **inter_peak_spacing**: spacing between the nearest adjacent Gaussin atoms
        * **lat_pars**: lattice parameters you already defined above.
        * **T**:Transformation matrix to map a non-tetragonal non-orthohombic coordinate system to a cartesian system, since all geometry manipulation is performed based on cartesian system. 
        * **T_inv**: this is just inverse of T described above.

* **CarbonOxygen motif**: CarbonOxygen motif represent a range of small C&O-containing compounds that are chained together by C-O/C=O bonds. The motif is developed for CTR modeling for the CO2 reduction project I am currently involving in. In princible, H atoms should also be present to make a complete C-containing compound, but H atoms are invisible to X-ray, they are not included for simplicity. 
Each subMotif is a specific C-O compound. The constituent atoms will be coplanar. The procedure to make such a compound is as follows.
    1. Determine which atom is the main anchor atom, which will serve as a reference for calculating directly or indirectly the positions of all the other atoms.
    1. Which atoms will lie down flat above the substrate surface plane? These atoms will have the same height as the anchor atom.
    1. Except for the main anchor atom, you need to specify the anchor atoms (can be the main anchor atom or other constituent atoms) for all the rest atoms. With anchor atoms being defined, the position of each atom can be calculated in a polar coordinate system that origin at the associated anchor atom by specifing the radial coordinate r and the angular coordinates  φ, θ. We fix the angular coordinate φ (azimuth angle) to 0, and freely define the zenith angle as needed. In other words, all constituent atoms share one azimuth angle, and thus are coplanar. The orientation of the compound can be changed by rotating the whole compound molecule along x-axis, y-axis and z axis with each axis passing through the main anchor atom.
    1. Note by default, the initial zenith angles are all set to the same value. You should modify these values accordingly to create a C-O compound of expected structure.

   * There are five predefined subMotifs available to choose, including OCCO, CCO, CO, CO3, CO2. The items in the setting tables are the same. Here only give one example for the case of OCCO.
        * **sorbate**: sorbate index, same definition as in BD_CASE_TP
        * **motif**: always OCCO
        * **els**: element symbols for the constituent atoms. The atom ids will be automatically generated.
        * **anchor_index_list**: a list of anchor index for each atom. The value for the main anchor atom should be set to None. First item 1 in an anchor_index_list [1, None, 1, 2] literally means the first atom will be achored to the atom with an index of 1 (second atom from left).
        * **flat_down_index**: A list of index of atoms,which have a 0 zenith angle in the polar coordinate system (the atom will lie flat above the substrate surface).
        * **xyzu_oc_m**: specify the information for the main anchor atom (first three items correspond to x, y, z fractional coordinates, 4th item is DWF, 5th the occupancy, 6th the multiplicatin factor [not used, but you need to feed this value for script compatability])
        * **structure_pars_dict**: structure parameters in a dictionary format `{'r': 1.5, 'delta': 0}`, r is the initial value for radial coordinate (equivalent to the bond length of C-O), delta is the aforementioned zenith angle.
        * **binding_mode**: always OS.



