Suppose you have a molecule in an .xyz file that is close to symmetric, but not quite to machine precision.
That's no problem because MolSym can symmetrize your molecule for you!
MolSym detects symmetry elements in your molecule within a specified tolerance.
By lowering this tolerance, we can find an approximate point group that you molecule could belong to.
Then we can project the atoms onto the exact symmetry elements for the detected point group.

_WARNING_: This procedure will slightly change the internal coordinates of the molecule, such as distances between atoms. Additionally, it is sensitive to the tolerance that is chosen to detect the initial point group. A small tolerance might not discover the point group you want, and a large tolerance might lead to nonsensical point group assignments.

***

Workflow:

```
>>> import molsym
>>> mol = molsym.Molecule.from_file("test/xyz/ammonia.xyz")
>>> mol
MolSym Molecule:
   N       0.00000000     0.00000000     0.22175369
   H       0.00000000     1.76245118    -0.51742402
   H       1.52632801    -0.88122654    -0.51742402
   H      -1.52632801    -0.88122654    -0.51742402
>>> pg, (paxis, saxis) = molsym.find_point_group(mol)
>>> pg
'C3v' 
>>> mol.tol
1e-05
>>> mol.tol = 1e-12 # Increase the default tolerance for this molecule
>>> pg, (paxis, saxis) = molsym.find_point_group(mol)
>>> pg
'Cs'
```

With a tighter tolerance, the algorithm only detects $\mathrm{C}_\mathrm{s}$ symmetry!

```
>>> mol = molsym.symmetrize(mol, asym_tol=0.05)
>>> mol
MolSym Molecule:
   N       0.00000000     0.00000000     0.13125886
   H      -0.88122565    -1.52632759    -0.60791885
   H      -0.88122565     1.52632759    -0.60791885
   H       1.76245129    -0.00000000    -0.60791885
>>> pg, (paxis, saxis) = molsym.find_point_group(mol)
>>> pg
'C3v'
```

It is advised that the molecule be symmetrized before further operation as there could be small elements of noise that impact later calculations.
