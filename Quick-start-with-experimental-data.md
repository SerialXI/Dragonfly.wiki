Here is a tutorial for analyzing experimental data. We recommend doing at least one quick simulated reconstruction  before doing this tutorial. You can start [here](Quick-start-with-simulations) to do a quick reconstruction.

We will first get the data from the CXIDB, generate the configuration file, convert the data and then run the reconstruction.

## Data source
We will work with data collected at the AMO end-station of the Linac Coherent Light Source (LCLS). This data was collected as part of an Single Particle Imaging (SPI) Initiative experiment in July/August 2015. The data will be published as (Reddy, Yoon, et al. _Scientific Data_, 2017) soon.

As a first step, you will need to download the single hits from [CXIDB](http://cxidb.org/id58-cKS93t2U2T/id-58.html). Follow the [hdf5](http://cxidb.org/id58-cKS93t2U2T/data/58/hdf5/) to download the 13 HDF5 files into a folder. Within each of these files, the dataset `photonConverter/pnccdBack/photonCount` contains photon converted data of the 4x4 downsampled pnCCD detector.  

## Experimental geometry
The experimental parameters section of the configuration file is given below:
```ini
[parameters]
detd = 586
lambda = 7.75
detsize = 260 257
pixsize = 0.3
stoprad = 40
ewald_rad = 650.
polarization = x
```
Most of the parameters are self-explanatory. For units and other details, see the configuration file [page](Configuring-your-experiment). The only additional parameter not seen in the simulation examples is `ewald_rad`. This is the radius of curvature of the Ewald sphere in voxels. The size of the 3D grid is determined by the distance (in voxels) of the highest resolution detector pixel. The value of 650 was chosen to get a reasonable oversampling in 3D and this generates a 3D volume of 125x125x125 voxels. 

### Detector file
Here is the `make_detector` section of the configuration file
```ini
[make_detector]
in_mask_file = aux/mask_pnccd_back_260_257.byt
out_detector_file = data/det_pnccd_back.dat
```
In order to generate the detector, we will use a custom mask file representing the different pixel types. After adding this section to the configuration file, run `./make_detector.py` in the reconstruction folder.

## Data conversion

## EMC parameters

## Running and monitoring

## Check your work