# SSOCO-DGT

SSOCO (*Sediments and SOils with COmplexation*) is an open-source reaction–diffusion modelling tool developed for the quantitative interpretation of Diffusive Gradients in Thin Films (DGT) measurements in soil and sediment systems.

The model solves coupled transport–reaction equations using the Finite Element Method (FEM) and incorporates a novel iterative numerical scheme that ensures high numerical accuracy while reducing computational cost. The framework explicitly accounts for dissolved ligand complexation and finite sorption capacity effects on DGT fluxes.

---

## Associated publication

SSOCO-DGT is described in:

Galceran, J., Li, G., Sans-Duñó, J., Rey-Castro, C., Puy, J., Gao, Y., Cecília, J.  
**Chemical availability in soils and sediments interpreted by coupled transport–reaction models of DGT (Diffusive Gradients in Thin-films) fluxes: Roles of dissolved ligands and finite sorption capacity.**  
*Geoderma*, accepted (2026).  
https://doi.org/10.1016/j.geoderma.2026.117717

---

## Status

This repository has been created to host the public release of the SSOCO-DGT source code corresponding to the version described in the publication.

The first public release (v1.0) will be uploaded following coordination with the co-authors.

---

## Scope

SSOCO-DGT is designed as a methodological tool for interpreting DGT measurements under multicomponent chemical conditions where:

- Dissolved ligands affect metal transport,
- Coupled reaction–diffusion processes control fluxes,
- Finite sorption capacity influences device response.

---

## Implementation

- Language: Fortran  
- Numerical method: Finite Element Method (FEM)  
- Iterative scheme: described in detail in the associated publication and Supplementary Material  

---

## License

This project is released under the GNU General Public License v3.0 (GPLv3).

---

## Contact

For scientific inquiries regarding the model, please contact the corresponding author.
