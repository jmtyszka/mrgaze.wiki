# Configuration File Parameters

MRGAZE uses a configuration file to control the way the analysis runs. This file is named "mrgaze.cfg" and is an editable text file divided into sections. If no config file exists in the root data directory (for batch processing) or a subject/session directory (for single session processing), MRGAZE will create one filled with default parameters. These parameters work well for most of the videos acquired in our center, but let you tweak the analysis if needed.

### Default Configuration File

As of MRGAZE v0.2.0, the default config file looks like this:



## Parameter Explanations

### [VIDEO]
This section covers video input and output including rotation and border trimming

**inputextension** ['.mpg']
The expected filename extension for calibration and gaze video files

**outputextension** ['.mov']
The filename extension for output videos (preprocessed with pupil ROI and boundary overlayed)

**downsampling** ['4']
Downsampling factor used on the full frame to improve pupilometry performance. In general there is no need to perform pupilometry at full NTSC resolution over the whole eye region.

**border** ['16']
Border width in pixels to strip from each video frame, eliminating any edge border introduced by frame grabbing. The border is stripped from all edges, so the total width and height are reduced by twice the border.

**rotate** ['0']
Clockwise rotation angle in degrees to apply to the frame. This value is limited to multiples of 90 (ie 0, 90, 180 or 270).

###[RANSAC]

These are parameters for the RANSAC ellipse fitting of the pupil boundary once the pupil/iris has been identified in the video frame.

**maxiterations** ['5']
Maximum number of outer loop iterations on random ellipses

**maxrefinements** ['3']
Maximum number of inner loop refinements of inlier points.

**maxinlierperc** ['95']
Maximum percentage of inlier points allowed. If the inlier percentage exceeds this value, the fit is good and the loop exits.

##[LBP]

These parameters are for the Local Binary Pattern classifier which detects pupil-iris-like patterns in the video frame. This approach is faster than a Haar cascade, but serves the same purpose.

**minneighbors** ['16']
The minimum number of detected objects found in the same location across multiple object scalings. The higher the number, the lower the false detection rate (but the higher the false negative rate). In other words, high numbers make the detector more careful about calling and object a pupil/iris.

**scalefactor** ['1.05']
Fractional scale factor step size used during scaling loop of classifier. 1.05 is a good general scale factor step.

##[ARTIFACTS]

Theses parameters control whether MRI artifact (horizontal scan line artifacts from RF and gradient pulses) is performed and the z-score detection threshold for considering a frame-to-frame difference an artifact.

**mrclean** ['True']


**zthresh** ['8.0']

##[CALIBRATION]
    calibrate = False
    targetx = 0.5, 0.1, 0.9, 0.1, 0.1, 0.5, 0.1, 0.9, 0.5
    targety = 0.5, 0.9, 0.9, 0.1, 0.9, 0.9, 0.5, 0.5, 0.1

##[OUTPUT]
    verbose = True
    graphics = False
    overwrite = True