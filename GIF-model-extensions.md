The content of this web page is associated with the publication:

**Enhanced sensitivity to rapid input fluctuations by nonlinear threshold dynamics in neocortical pyramidal neurons**

_S. Mensi, O. Hagens, W. Gerstner and C. Pozzorini_

PLOS Computational Biology 2016

## Getting started

In this paper, the [GIF model](https://github.com/pozzorin/GIFFittingToolbox/wiki/Step-3:-GIF-model-parameter-extraction) introduced in our previous publication (Pozzorini et al. PLOS Comp. Biol. 2015) is extended by:

1. Transforming the spike-triggered current in to a spike-triggered conductance;

2. Coupling (nonlinearly and dynamically) the firing threshold to the subthreshold membrane potential.

The nonlinear coupling between membrane potential and firing threshold can be expressed either as a linear combination of rectangular basis functions (allowing for a non-parametric fit) or as a smooth linear rectifier accounting for fast Na-channel inactivation.

These models are now available in the GIFFittingToolbox, which was originally introduced in Pozzorini et al. 2015. More instructions and concrete examples on how to fit these models to intracellular recordings will be posted soon.

## GIF models currently available in the Toolbox

The GIFFittingToolbox now includes several variants of the Generalized Integrate-and-Fire model:

### GIF (standard model)

Generalized Integrate-and-Fire model introduced in Pozzorini et al. 2015. Spikes are generated stochastically according to the escape rate model; the sub-threshold dynamics of the membrane potential is described by a leaky integrator extended with a spike-triggered conductance; the firing threshold dynamics is given by a baseline and includes spike-triggered movements.

Detailed instructions on how to fit a GIF model to data can be found [here](https://github.com/pozzorin/GIFFittingToolbox/wiki/Automated-high-throughput-single-neuron-characterization). Before using the other models, make sure you understand how to fit this model to data.

### iGIF_NP

GIF model extended with a dynamic, nonlinear coupling between membrane potential and firing threshold. The nonlinearity linking the firing threshold to the membrane potential is defined as a linear combination of rectangular basis function. This model, and its fitting procedure, allows to extract from data the shape of the nonlinear coupling without a priori assumptions. This model differs form the iGIF_NP model introduced in Mensi et al. PLOS Comp. Biol. 2016 only because spike-dependent adaptation is current-based and not conductance based.

To create a new model of this type, use the following code:

    from iGIF_NP() import *
    myiGIF_NP = iGIF_NP(0.1)

where the parameter 0.1 specify (in ms) the time step used for numerical integration.

In order to fit the iGIF_NP model to a set of experimental data previously loaded in an object Experiment use the following code:

    myiGIF_NP.fit(experiment, theta_inf_nbbins=8, theta_tau_all=np.array([2.0, 6.0, 10.0]), DT_beforeSpike=5.0)

where _experiment_ is an instance of the class _Experiment_ containing the experimental data to be fitted; theta_if_nbbins specifies the number of rectangular functions used to define the nonlinear function coupling the firing threshold to the membrane potential; _theta_tau_all_ is a numpy array specifying the time scales (in ms) of the threshold-voltage coupling that will be systematically explored during the fit; _DT_beforeSpike_ defines the amount of data (in ms) that are discarded before each spike when fitting the parameters controlling the sub threshold voltage dynamics.

### iGIF_Na

GIF model extended with a dynamic, nonlinear coupling between membrane potential and firing threshold. The nonlinearity linking the firing threshold to the membrane potential is defined a smooth linear rectifier. This model differs form the iGIF_Na model introduced in Mensi et al. PLOS Comp. Biol. 2016 only because spike-dependent adaptation is current-based and not conductance based.

### gGIF

Will come soon.

### giGIF_NP

Will come soon.

### giGIF_Na

Will come soon.