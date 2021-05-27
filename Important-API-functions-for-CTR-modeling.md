Here I will give a list of important API functions used very often in CTR modeling to help you better understand your model script.
### UnitCell
UnitCell is a class object defined in the module file sxrd_dafy.py, which is located at DaFy/models/structure_tools. It is used to create a unitcell object responsible for q calculation for any (H,K,L).
Example to use it
```python
import models.structure_tools.sxrd_dafy as model
lat_pars = [5.038, 5.434, 7.3707, 90, 90, 90]
unitcell = model.UnitCell(*lat_pars)
h, k, l = [0,0,0],[0,0,0],[0.1,0.2,0.3]
unitcell.abs_hkl(h, k, l)#This is equal to the inverse lattice spacing 1/d_hkl
q_par,q_ver = unitcell.q_par_q_ver(h, k, l) #calculate the q vector in horizontal direction and vertical direction
```

