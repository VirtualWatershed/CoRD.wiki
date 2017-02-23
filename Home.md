# CoRD: Coupled RipCAS DFLOW

Welcome to the CoRD wiki! Here are some recipes, notes, and more for running CoRD and building new CoRD software.

## CoRD at a glance

CoRD connects two separate models, the DFLOW model for hydrodynamical streamflow modeling and the Riparian Community Alteration and Succession model (RipCAS). RipCAS is a novel development of ours that we have created based on the [CASiMiR]() model. CASiMiR, however, was only runnable through a Windows-based GUI. We could not programmatically run it, which as we'll see is a necessity.

CoRD proceeds by running a series of years of hydrodynamical and vegetation models: each year a single DFLOW and RipCAS model is run. We begin with an initial vegetation map that is one input to DFLOW. Then DFLOW calculates, among other outputs, the shear stress resulting from streamflow at every point on the map. 

