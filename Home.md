# CoRD: Coupled RipCAS DFLOW

Welcome to the CoRD wiki! Here are some recipes, notes, and more for running CoRD and building new CoRD software.

## CoRD at a glance

CoRD connects two separate models, the DFLOW model for hydrodynamical streamflow modeling and the Riparian Community Alteration and Succession model (RipCAS). RipCAS is a novel development of ours that we have created based on the [CASiMiR](http://www.casimir-software.de/ENG/veg_eng.html) model. CASiMiR, however, was only runnable through a Windows-based GUI. We could not programmatically run it, which as we'll see is a necessity.

CoRD proceeds by running a series of years of hydrodynamical and vegetation models: each year a single DFLOW and RipCAS model is run. We begin with an initial vegetation map that is one input to DFLOW. Then DFLOW calculates, among other outputs, the shear stress resulting from streamflow at every point on the map. Given shear stress, RipCAS determines whether the vegetation at a grid cell will age or reset. A data adapter converts the vegetation code output in .asc format to Manning's roughness values in .pol format. Then, with a new streamflow value for the next year of the simulation, DFLOW runs with the updated n-value map, and the process repeats like this for all years of streamflow data.

CoRD is run through a command-line interface on the CARC computing cluster. The code for running this is contained in [`cord/scripts/cord.py`](https://github.com/VirtualWatershed/CoRD/blob/master/cord/scripts/cord.py). Here is the help output for running cord, which can be accessed by just running `cord` from the command line:

```
$ cord
Usage: cord [OPTIONS] COMMAND [ARGS]...

Options:
  --debug
  --logfile TEXT
  --help          Show this message and exit.

Commands:
  from_config      Run CoRD with params from <config_file>
  generate_config  Generate a configuration file
  interactive      Run CoRD interactively or with options
  post_hs          Post the model run data to HydroShare
```

Assuming one has generated a configuration file using the `generate_config` subcommand and edited it approrpriately, the user would then run `cord from_config path/to/my.cfg`. This generates the initial n-value .pol file from the vegetation code file, then submits the first DFLOW job to the cluster. That job status is queried every ten minutes (which could add up in the worst case scenario, so maybe it should be changed). When that job finishes, RipCAS is run on the log-in node on the cluster (which is not best practices for cluster computing--we should be running it as a submitted job, but oh well). Then the process repeats. There are many details we have left out, which we fill in below. Simultaneously, relevant parts of the code that implement the algorithms explained below will also be summarized.


## Details of the CoRD process

When `cord from_config path/to/my.cfg` is run, the [command line interface script calls `modelrun_series`](https://github.com/VirtualWatershed/CoRD/blob/master/cord/scripts/cord.py#L76), which is contained in [cord/modelrun.py](https://github.com/VirtualWatershed/CoRD/blob/master/cord/modelrun.py). Here, 

1. a new model run is initialized
2. boundary conditions are calculated
3. DFLOW is run
4. DFLOW outputs are converted for use in RipCAS
5. RipCAS is run
6. RipCAS outputs are converted for use in DFLOW
7. Repeat 1-6 for all peak flows in the `peak_flow_file`

Model runs are encapsulated in the [`ModelRun` class](https://github.com/VirtualWatershed/CoRD/blob/master/cord/modelrun.py#L27), also found in `cord/modelrun.py`.