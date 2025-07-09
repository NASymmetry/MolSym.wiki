Suppose you have a molecule in an .xyz file that is close to symmetric, but not quite to machine precision.
That's no problem because MolSym can symmetrize your molecule for you!
MolSym detects symmetry elements in your molecule within a specified tolerance.
By lowering this tolerance, we can find an approximate point group that you molecule could belong to.
Then we can project the atoms onto the exact symmetry elements for the detected point group.

_WARNING_: This procedure will slightly change the internal coordinates of the molecule, such as distances between atoms. Additionally, it is sensitive to the tolerance that is chosen to detect the initial point group. A small tolerance might not discover the point group you want, and a large tolerance might lead to nonsensical point group assignments.

***

Workflow:

