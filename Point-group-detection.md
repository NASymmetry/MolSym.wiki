Often the first step in computational workflows employing symmetry is to identify the point group of the molecule.

Our algorithm is an adaptation of [Beruski and Vidal's algorithm](https://doi.org/10.1002/jcc.23493), where a sequence of investigations are used to narrow down the possibility of the molecular point group until there is only one option.
The algorithm starts by checking the eigenvalues of the inertia tensor, as this will yield important symmetry information such as whether the molecule is linear (linear top), or belongs to a cubic or icosahedral point group (spherical top).
If neither of these, then we search for possible rotation axes and find the highest order rotation.
Then we can check for the presence of orthogonal $C_2$ rotations, orthogonal $\sigma_h$ reflections, $\sigma_v$ reflections, or inversions.
From these and the highest order rotation we know the point group.

For instance, a nonlinear and nonspherical top, with a highest order rotation axis of 5, no $\sigma_h$, one $\sigma_v$, and no inversion must belong to the $\mathrm{C}_{5\mathrm{v}}$ point group.


***


Workflow:
