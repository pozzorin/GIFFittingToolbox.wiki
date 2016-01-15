The content of this web page is associated with the publication:

**Enhanced sensitivity to rapid input fluctuations by nonlinear threshold dynamics in neocortical pyramidal neurons**

_S. Mensi, O. Hagens, W. Gerstner and C. Pozzorini_

PLOS Computational Biology 2016

# Getting started

In this paper, the [GIF model](https://github.com/pozzorin/GIFFittingToolbox/wiki/Step-3:-GIF-model-parameter-extraction) introduced in our previous publication (Pozzorini et al. PLOS Comp. Biol. 2015) is extended by:

1. Transforming the spike-triggered current in to a spike-triggered conductance.

2. By coupling (nonlinearly and dynamically) the firing threshold to the subthreshold membrane potential.

The nonlinear coupling between membrane potential and firing threshold can be expressed either as:

2a. A linear combination of rectangular basis functions (iGIF_NP model, where NP stands for non-parametric)

2b. A smooth linear rectifier accounting for fast Na-channel inactivation (iGIF_Na, where Na stands for Na-channels)

These models have now been included in the GIFFittingToolbox introduced in Pozzorini et al. 2015.

More instructions on how to fit these models to data will be posted soon. Stay tuned!

# GIF model extensions currently available in the GIFFittingToolbox

## GIF

Generalized Integrate and Fire model introduced in Pozzorini et al. 2015. Spikes are generated stochastically according to the escape rate model; the sub-threshold dynamics of the membrane potential is described by a leaky integrator extended with a spike-triggered conductance; the firing threshold dynamics is given by a baseline and includes spike-triggered movements.

## iGIF_NP

GIF model extended with a dynamic, nonlinear coupling between membrane potential and firing threshold

iGIF_Na

gGIF


