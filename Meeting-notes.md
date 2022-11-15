# 2022-11-15

## SIG naming

* Do we stick with NuMuFoam? Other suggestions:

## Repository setup

* Repository name.
* Mirroring the Multiphase Comittee.

## Method design 

* Tomislav: [KISS](https://en.wikipedia.org/wiki/KISS_principle) - no templates, no macros, simple object-oriented RTS model hierarchies to make it possible for Ph.D. students and other researchers with limited OpenFOAM and C++ knowledge to contribute. Using macros for type instantiation with templates on top leads to complicated compiler errors difficult to understand for non-C++ experts. 

I think what we need can be modeled with a simple OO hierarchy [https://drive.google.com/file/d/1rsuQNdgOtQ72juphMlRcxcbzN1SkiKDS/view?usp=sharing](https://drive.google.com/file/d/1rsuQNdgOtQ72juphMlRcxcbzN1SkiKDS/view?usp=sharing)


## Meeting frequency

## Documentation 

* Doxygen?

## Roadmap - possible collaboration points

* We are coming up with automated benchmarks (verification and validation) using Jupyter notebooks and Pandas for high density ratios and wetting - how and where do we organize benchmark repositories? E.g. join benchmarks into the NuMuFoam repo and use CI with small mesh resolutions to make sure test setup follows OpenFOAM releases - if it grows too much in size and original contributors are not maintaining cases, we tag and remove them from the main/dev branch. 

* Interface reconstruction using face fractions. 
 

