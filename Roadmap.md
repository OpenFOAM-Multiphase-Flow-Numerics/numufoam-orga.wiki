# Normal orientation convention for all methods

$\mathbf{n}_c = -(\nabla \alpha)_c$

# Improving PLIC reconstruction 

## Interface reconstruction using face fractions

## Modified Swartz

## Near-wall reconstruction (wetting)

# Improving isoAdvector for large CFL condition

# Spurious velocities from the jump in the density 

# Normal orientation convention for all methods

# Surface tension  

## Curvature approximation 

# How to include surface force in the cell-volume averaged FV

# Fluid-Structure Interaction 

* Stability of FSI

# Cavitation (algebraic | geometric VOF)

# Continuous Benchmarking - Reproducibility

* Automated benchmarks (verification and validation) using Jupyter notebooks and Pandas for high density ratios and wetting - how and where do we organize benchmark repositories? E.g. join benchmarks into the NuMuFoam repo and use CI with small mesh resolutions to make sure test setup follows OpenFOAM releases - if it grows too much in size and original contributors are not maintaining cases, we tag and remove them from the main/dev branch. 