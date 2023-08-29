Find the working directory in C:\Users. Usually, the working directory is C:\Users\name where name is a user ID. 

For version 0.1.4.0, open HXSettings.json. For versions 0.1.3.4 (and older versions), open mhpSettings.json. Change "Size-dependent-stats.png" and to the name of your calculation and adjust the following parameters:

     {    "opt_numConfs":5, #The number of conformations that will be generated. As number of monomer units increases, increase value.

    "opt_numThreads":0, #The number of threads you would like to use for the optimization and conf generation. 0 means maximum possible.

    "opt_maxIters":1500, #The number of iterations used in optimization of each conformation. Increase this if a job fails to optimize.

    "drawing_subImgSize_edge":250, #The side length of a subimage when saved. 

    "drawing_default":"polymer.png", #The name of an image saved by default (verbosity turned on with no image name specified.)

    "MV_gridSpacing":0.2, #Used for molar volume calculation.

    "MV_boxMargin" :2.0, #Used for molar volume calculation.

    "plot_dataPoint":"o", #Matplotlib argument to change plot point appearance.

    "plot_Filename":"Size-dependent-stats.png" #name of plot. Change to the name of experiment.
}


Construct the command line. See wiki page on Homopolymers for more details.
     For example: makePol -n 10 -m "CC" -p -v -c MHP

Run the calculation.


Consider moving the saved files to another folder. 


More information is forthcoming. 