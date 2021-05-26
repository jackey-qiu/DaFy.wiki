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