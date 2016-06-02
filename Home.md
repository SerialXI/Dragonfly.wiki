<<<<<<< HEAD
Welcome to the ExpandMaximizeCompress (***EMC***) wiki!

This software package implements the [EMC single-particle reconstruction algorithm](http://journals.aps.org/pre/abstract/10.1103/PhysRevE.80.026705) via the OpenMPI and OpenMP frameworks. This package also includes a data stream simulator, that generates noisy single-particle diffraction patterns from a [PDB](http://www.rcsb.org/pdb/home/home.do) file.

-------------------------------------------------------------------------------------
## Simulating single-particle imaging
This workflow simulates the creation of a scattering density from a [PDB](http://www.rcsb.org/pdb/home/home.do) file, sets up an scattering geometry, simulates the collection of photon data, then prepares and initiates a 3D-diffraction volume reconstruction using the EMC algorithm. 

The following modules are sequentially called to effect this workflow.

[[https://github.com/duaneloh/ExpandMaximizeCompress/blob/master/images/emc_sim.png]]

1. [***make_densities***]

2. [***make_intensities***]

3. [***make_detector***]

4. [***make_data***]

5. [***make_quaternion***]

6. [***emc***]


-------------------------------------------------------------------------------------
## Quick start to simulating and experiment
A **quick start** guide is provided [here](Quick start). You might want to learn about [Configuring your experiment](Configuring your experiment) as well.

-------------------------------------------------------------------------------------
## Experimental single-particle imaging
This workflow is used to reconstruct single-particle imaging data from elsewhere (e.g. actual experiments or undisclosed sources!). 

Because of the wide variety of possible external data, we are only offering limited support for this workflow during the initial release. For now, look over at the simulation workflow (and its modules) to understand how you can customize your situation for the experimental workflow below. Pay special attention to how we generate ```photons.emc```, ```detector.dat```, ```quaternion_xx.dat```, and config.ini.

[[https://github.com/duaneloh/ExpandMaximizeCompress/blob/master/images/emc_exp.png]]


-------------------------------------------------------------------------------------
## Folder organization of repository
This parent directory of this repository contains:

1. a Makefile to compile the C modules;

2. a sample configuration file to start a simulation workflow;

3. an ```init_new_recon.py``` Python utility to spawn an isolated reconstruction instance;

4. a ***src*** directory where EMC source code is kept;

5. an ***aux*** directory that holds auxiliary input (e.g. quaternions and scattering factors);

6. a ***utils*** directory that contains Python modules for the data stream simulator and other C source files (e.g. utils/src/make_data.c and utils/src/make_quaternion.c).

-------------------------------------------------------------------------------------
## Modules in the package
###C modules
* [make_data](Data stream simulator#make_data)
* [make_quaternion](Data stream simulator#make_quaternion)
* [emc](EMC algorithm)

**C requirements**
* A UNIX environment to compile code to binaries and execute them
* gcc compiler (or other C compiler)
* OpenMP
* MPI (i.e. mpicc compiler)
* Gnu scientific library (for ***make_data***)


###Python modules
* [make_densities.py](Data stream simulator#make_densities.py)
* [make_intensities.py](Data stream simulator#make_intensities.py)
* [make_detector.py](Data stream simulator#make_detector.py)

**Python requirements (necessary for Data Stream simulator and other utilities)**
* Python 2.7 (or higher)
* Numpy
* Scipy (interpolate)

-------------------------------------------------------------------------------------
## Data formats 
This package uses the following file extensions. Although the extension names can be changed in the configuration file, their data formats are determined by the functions in the package. The specifics of the data format are listed with the usage description of the modules/utilities in this wiki.

**Binary formats**
- ```*.bin```
- ```*.emc```

**ASCII plain text**
- ```*.dat```

-------------------------------------------------------------------------------------
## FAQ and troubleshooting
For more see [FAQ](FAQ).
=======
Welcome to the Dragonfly wiki!
>>>>>>> ec6f2b720f55906cb3222e0bcb2302baf9775d55
