------------------------------------------------------------------------------
### make_quaternion
This module generates the quaternions of a quasi-uniform rotation group sampling (see [this page](Data stream simulator#make_quaternion)).


------------------------------------------------------------------------------
### emc

Preamble...

We start by saying that you'll probably forget which flags you ought to pass to this function. If this happens to you, simply run the executable without any options/flags to get the help text:

    ./emc

    Format: ./emc [-c config_fname] [-t num_threads] [-r] num_iter
    Default: -c config.ini -t 12
    Missing <num_iter>

There are two basic ways to run this executable: start a new reconstruction or continue an existing one. We explore these two options in turn. Before we proceed, note that since the convenience utility [run_emc.py](Convenience utilities#run_emc.py) basically uses the emc executable, the options here are also available to run_emc.py.

##### Starting a new reconstruction
First, ensure that you have the following: 
 *  ```config.ini``` properly filled out (details [here](Configuring your experiment)), 
 *  ```photons.emc``` in the correct format (data format listed [here](Data stream simulator#make_data), also shown uin figure below),
 *  and ```detector.dat``` correctly labeled (data format listed [here](Data stream simulator#make_detector.py) ).

To start a reconstruction you'll have to decide how many MPI processes, openMP threads, and iterations to do. Once decided, you can run:

    mpirun -n <num_mpi_jobs> ./emc -t <num_threads> <num_iter>

[[https://github.com/duaneloh/ExpandMaximizeCompress/blob/master/images/dataFormat.png]]

