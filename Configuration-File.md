# Configuration File Parameters

MRGAZE uses a configuration file to control the way the analysis runs. This file is named "mrgaze.cfg" and is an editable text file divided into sections. If no config file exists in the root data directory (for batch processing) or a subject/session directory (for single session processing), MRGAZE will create one filled with default parameters. These parameters work well for most of the videos acquired in our center, but let you tweak the analysis if needed.

If you need to edit the config file, the following should help you decide which parameters are most likely to help in a given situation. Default values for a newly created config file are shown in [square braces].

## Parameter Explanations

### [VIDEO]
This section covers video input and output including rotation and border trimming

**inputextension** [.mpg]
The expected filename extension for calibration and gaze video files

**outputextension** [.mov]
The filename extension for output videos (preprocessed with pupil ROI and boundary overlayed)

**downsampling** [4]
Downsampling factor used on the full frame to improve pupilometry performance. In general there is no need to perform pupilometry at full NTSC resolution over the whole eye region.

**border** [16]
Border width in pixels to strip from each video frame, eliminating any edge border introduced by frame grabbing. The border is stripped from all edges, so the total width and height are reduced by twice the border.

**rotate** [0]
Clockwise rotation angle in degrees to apply to the frame. This value is limited to multiples of 90 (ie 0, 90, 180 or 270).

### [PUPILSEG]
These parameters control pupil segmentation within the pupil-iris ROI

**method** [otsu]
The segmentation method: 'manual', 'otsu' or 'kmeans'. K-means clustering has a significant time penalty.

**pupil_percmax** [25]
Estimated maximum area fraction of the ROI occupied by the pupil, in percent. This value is scaled up slightly and used to clamp the upper intensity during robust rescaling, emphasizing dark regions in the ROI (namely the pupil).

**glint_percmin** [99]
Estimated maximum area fraction of the ROI occupied by the glint(s). Used to detect bright glints within the ROI.

**pupil_threshold** [20]
Absolute upper threshold for the pupil intensity in range [0, 255]. Useful for real-time eye tracking systems calling the mrgaze package functions, or when automatic threshold never seems to work just right.

###[RANSAC]
These are parameters for the RANSAC ellipse fitting of the pupil boundary once the pupil/iris has been identified in the video frame.

**maxiterations** [5]
Maximum number of outer loop iterations on random ellipses

**maxrefinements** [3]
Maximum number of inner loop refinements of inlier points.

**maxinlierperc** [95]
Maximum percentage of inlier points allowed. If the inlier percentage exceeds this value, the fit is good and the loop exits.

##[LBP]
These parameters are for the Local Binary Pattern classifier which detects pupil-iris-like patterns in the video frame. This approach is faster than a Haar cascade, but serves the same purpose.

**minneighbors** [16]
The minimum number of detected objects found in the same location across multiple object scalings. The higher the number, the lower the false detection rate (but the higher the false negative rate). In other words, high numbers make the detector more careful about calling and object a pupil/iris.

**scalefactor** [1.05]
Fractional scale factor step size used during scaling loop of classifier. 1.05 is a good general scale factor step.

##[ARTIFACTS]
Theses parameters control whether MRI artifact (horizontal scan line artifacts from RF and gradient pulses) is performed and the z-score detection threshold for considering a frame-to-frame difference an artifact.

**mrclean** [True]
When this parameter is True, an attempt is made to minimize the MRI scanline artifacts in all video frames.

**zthresh** [8.0]
Frame-to-frame differences with a z-score exceeding this value are considered artifacts and repaired using rows from the other interleaved frame (for interleaved video only).

**motioncorr** [highpass]
Head motion correction method. Can take one of the following values:

* none

* highpass : High pass temporal filtering of the pupil center. The long-term baseline is estimated using a moving median filter and subtracted from the x and y pupil center timeseries. The pupil center position corresponding to central target fixation (0.5, 0.5) is then added back, effectively imposing an assumption of central fixation for the majority of the expriment. This approach only works well if the participants spends more than 50% of the time centrally fixating (common in some fMRI tasks).

* knownfixation : [not yet implemented]

* pseudoglint : [not yet implemented]

* glint : [not yet implemented]

**mocokernel** [151]
Width in samples of the moving median filter used to estimate baseline drift by the highpass motion correction.

##[CALIBRATION]
These parameters control the calibration of gaze position estimation (derived from the cal.* video).

**calibrate** [False]
When this parameter is True, the calibration derived from the cal video is used to map pupil centers to gaze location.

**targetx** [0.5, 0.1, 0.9, 0.1, 0.1, 0.5, 0.1, 0.9, 0.5]
This a vector of values for the fractional x (horizontal) coordinate of each fixation during the calibration video. At least 6 points should be provided.

**targety** [0.5, 0.9, 0.9, 0.1, 0.9, 0.9, 0.5, 0.5, 0.1]
This a vector of values for the fractional y (vertical) coordinate of each fixation during the calibration video. This vector should be the same length as targetx

**heatpercmin** [5.0]
Lower percentile on x and y projections of the calibration heatmap for bounding box estimation. Excludes extreme pupil center outliers from calibration.

**heatpercmin** [95.0]
Upper percentile on x and y projections of the calibration heatmap for bounding box estimation. Excludes extreme pupil center outliers from calibration.

**heatsigma** [2.0]
Gaussian blurring sigma in pixels used to smooth calibration heatmap. Regularizes spatial fixation detection.

##[OUTPUT]
These parameters control text and graphical output from the pipeline.

**verbose** [True]
Flag for verbose text output in the terminal window.

**graphics** [False]
Flag for video display of every hundredth processed frame, with pupilometry overlaid.

**overwrite** [True]
Flag to allow overwriting of existing results. If false, previous results are kept and the pipeline skips over these steps. Useful for regenerating the HTML report.