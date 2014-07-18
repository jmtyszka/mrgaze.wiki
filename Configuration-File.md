# Configuration File Parameters

MRGAZE uses a configuration file to control the way the analysis runs. This file is named "mrgaze.cfg" and is an editable text file divided into sections. If no config file exists in the root data directory (for batch processing) or a subject/session directory (for single session processing), MRGAZE will create one filled with default parameters. These parameters work well for most of the videos acquired in our center, but let you tweak the analysis if needed.

### Default Configuration File

As of MRGAZE v0.2.0, the default config file looks like this:

    [VIDEO]
    inputextension = .mpg
    outputextension = .mov
    downsampling = 4
    border = 16
    rotate = 0

    [RANSAC]
    maxiterations = 5
    maxrefinements = 3
    maxinlierperc = 95

    [LBP]
    minneighbors = 16
    scalefactor = 1.05

    [ARTIFACTS]
    mrclean = True
    zthresh = 8.0

    [CALIBRATION]
    calibrate = False
    targetx = 0.5, 0.1, 0.9, 0.1, 0.1, 0.5, 0.1, 0.9, 0.5
    targety = 0.5, 0.9, 0.9, 0.1, 0.9, 0.9, 0.5, 0.5, 0.1

    [OUTPUT]
    verbose = True
    graphics = False
    overwrite = True

