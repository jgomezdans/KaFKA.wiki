# An example of using KaFKA

KaFKA relies on a few things:

1. The existence of an observation operator (e.g. RT model) interfaced by a Gaussian Process emulator (not necessarily, but it helps)
2. The provision of an observations object that reads in the EO data, and provides an estimate of uncertainty. 
3. A class used for writing the output to disk. This can probably use information from the observations to define e.g. locations and whatnot.


## The observations class

The observation class requires two methods which are compulsory (these are used by the inference engine and are expected):

* `get_band_data(the_date, band_no)`, which returns observation, uncertainty and relevant emulators as a `namedtuple` (or similar class) with elements attributes `observations`, `uncertainty`, `mask`, `metadata` and `emulator` (need to define the actual contents)

## The data dumper class
* `dump_data(timestep, x_analysis, P_analysis, P_analysis_inv, state_mask)` which dumps the data into the disk. This method doesn't return anything.


## Setting up the inference engine

We use the `LinearKalman` class. The setup takes the observations and output objects, as well as a description of a "state mask". The state mask is a 2D boolean array that flags the pixels over the region of interest where the inference is to be done.


