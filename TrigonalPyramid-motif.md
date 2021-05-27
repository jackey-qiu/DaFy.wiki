* **TrigonalPyramid motif**: The sorbate element sit at the apex (A) that forms a pyramid with three coordinated atoms (O1, O2, O3), see he figure below to learn the geometrical relation in the configuration. To ease the following description, let's make the following definitions. sorbate atom: the atom that occupy the apex of the pyramid (Pb atom in the following figure); foreign coordinated atom: the coordinated atom that is not from substrate slab (O3 in the following figure); surface binding site atoms: the coordinated atoms that are from the substrate slab (O1 and O2 in the following figure).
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
