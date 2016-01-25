#powder.py
By default this utility operates within a reconstruction directory: it reads the ```out_photons_file``` in the config.ini file in this directory and adds all the patterns together into a virtual two-dimensional powder pattern. However, we do not average the detector readout in-plane, thus do not produce a one-dimensional powder pattern. The output of this utility is a binary two-dimensional array that is saved to ```data/powder.bin``` within the reconstruction directory.

For more help on customizing this utility, type:

    ./powder.py -h

---------------------------------------------------
#run_emc.py

This Python utility helps you start a reconstruction 

---------------------------------------------------
#autoplot.py

This utility is meant to process the intermediate output that the EMC algorithm writes to disk. These output are saved after every EMC iteration and include the 3D diffraction models, the RMS change between these consecutive models, the most likely quaternion of every pattern, and the visitation weights of all the voxels in the 3D diffraction volume. 

Here are some of the elements implemented in this graphical user interface.

[[https://github.com/duaneloh/ExpandMaximizeCompress/blob/master/images/Screenshot_autoplot.png]]

####Log Filename:
This is the log file that we will use to plot these figures. By default this is the EMC.log in the reconstruction directory.

####PlotMax:
The maximum plot value for the central sections.

####Filename:
The central sections of this file is shown in the upper row. If in auto-check mode, this will be the 3D intensities from the latest iteration. For example, you could change this to either ```data/intensities.bin``` (true solution from simulation) or ```data/weights/weights_nnn.bin``` (visitation frequency of 3D volume).

####Image name:
The ***top row*** can be saved to an image of this name. These are the supported formats: 
eps, jpeg, jpg, pdf, pgf, png, ps, raw, rgba, svg, svgz, tif, tiff. 


####Log image name:
The ***bottom row*** can be saved to an image of this name. These are the supported formats: 
eps, jpeg, jpg, pdf, pgf, png, ps, raw, rgba, svg, svgz, tif, tiff. 


####Layer no. (slider)
Scans through layers perpendicular to a particular axis of the volume. Click on the "-" and "+" buttons if the slider is unresponsive. 


#### Iteration (slider)
Scans through ***ONLY*** the intensity sections of the reconstruction. Click on the "-" and "+" buttons if the slider is unresponsive. 




####Keep Checking
Checking this box will force this utility to scan the reconstruction directory every few seconds for updates on EMC.log (record of the reconstruction). The central sections of the reconstructed volume will be updated to those from the latest iteration whenever it becomes available. These updates occur for the diagnostic plots in the lower row as well. 

####Need more information?
We direct the interested reader to our J.A.C.S paper (reference needed) for details on how to interpret these diagnostics.   
