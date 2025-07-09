Often the first step in computational workflows employing symmetry is to identify the point group of the molecule.

Our algorithm is an adaptation of [Beruski and Vidal's algorithm](https://doi.org/10.1002/jcc.23493), where a sequence of investigations are used to narrow down the possibility of the molecular point group until there is only one option.
The algorithm starts by checking the eigenvalues of the inertia tensor, as this will yield important symmetry information such as whether the molecule is linear (linear top), or belongs to a cubic or icosahedral point group (spherical top).
If neither of these, then we search for possible rotation axes and find the highest order rotation.
Then we can check for the presence of orthogonal $C_2$ rotations, orthogonal $\sigma_h$ reflections, $\sigma_v$ reflections, or inversions.
From these and the highest order rotation we know the point group.

For instance, a nonlinear and nonspherical top, with a highest order rotation axis of 5, no $\sigma_h$, one $\sigma_v$, and no inversion must belong to the $\mathrm{C}_{5\mathrm{v}}$ point group.


***


Workflow:
```
>>> import molsym
>>> mol = molsym.Molecule.from_file("water.xyz")
>>> print(mol)
MolSym Molecule:
   O       2.28496925     3.33803456    -0.03243034
   H       4.15452511     3.39717967     0.02289625
   H       1.73814777     4.64498188     1.19013795
>>> pg_str, (paxis, saxis) = molsym.find_point_group(mol)
>>> print(pg_str)
'C2v'
>>> print(paxis)
array([-0.577, -0.596, -0.558])
>>> print(saxis)
array([-0.   , -0.683,  0.73 ])
```

The `find_point_group` function returns a string of the detected point group, and a tuple of two Cartesian vectors.
The first is referred to as the primary axis, and the second is the secondary axis.
These are used to orient the molecule to a fixed frame so the symmetry elements generated on Symtext construction are aligned with the molecule.
