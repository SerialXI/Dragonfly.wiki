#powder.py
By default this utility operates within a reconstruction directory: it reads the ```out_photons_file``` in the config.ini file in this directory and adds all the patterns together into a virtual two-dimensional powder pattern. However, we do not average the detector readout in-plane, thus do not produce a one-dimensional powder pattern. The output of this utility is a binary two-dimensional array that is saved to ```data/powder.bin``` within the reconstruction directory.

For more help on customizing this utility, type:

    ./powder.py -h

---------------------------------------------------
#autoplot.py

This utility is meant to process the intermediate output that the EMC algorithm writes to disk. These output are saved after every EMC iteration and include the 3D diffraction models, the RMS change between these consecutive models, the most likely quaternion of every pattern, and the visitation weights of all the voxels in the 3D diffraction volume. 

Here are some of the elements implemented in this graphical user interface.

[[https://github.com/duaneloh/repository/ExpandMaximizeCompress/master/Screenshot_autoplot.png|alt=autoplot]]

####Layer no. (slider)

####Layer no. (slider)

Saving file names

Switching to viewing weights instead.

PlotMax. 




####Keep Checking
Checking this box will force this utility to scan the reconstruction directory every few seconds for updates on EMC.log (record of the reconstruction). The central sections of the reconstructed volume will be updated to those from the latest iteration whenever it becomes available. These updates occur for the diagnostic plots in the lower row as well. 

####Need more information?
We direct the interested reader to our J.A.C.S paper (reference needed) for details on how to interpret these diagnostics.   

---------------------------------------------------
#run_emc.py