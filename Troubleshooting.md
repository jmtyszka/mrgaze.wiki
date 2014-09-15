### Path Issues
If you cannot run mrgaze_*.py scripts check that the binary install directory for python is in your path and rerun your .bashrc or .bash_profile script (OS X and Linux).

### Pupil Detection Problems

If you're seeing either too many missed pupils or false alarm blinks, try adjusting the LBP:minneighbors parameter in the config file.

> The default minneighbors value is 40, with higher numbers reducing false positive rates (pupil detected when there's a blink, or detected in the wrong place) and lower numbers improving false negative rates (pupil not detected when it's actually there). Set OUTPUT:graphics = True and OUTPUT:overwrite = True to use the pupil detection monitor window to monitor performance in real time.

### Unstable Pupil Boundary

If the pupil boundary seems unstable over time ("dancing" or "wobbling") in the cal_pupils.mov, gaze_pupils.mov results videos or the pupil detection window, there's likely an issue with either the pupil segmentation threshold or the RANSAC refinement level.

> Try setting PUPILSEG:percmax to values between 20 and 40 and RANSAC:maxrefinements to 6 and rerunning (use OUTPUT:graphics = TRUE and OUTPUT:overwrite = True to monitor the detection in real time). If the pupil boundary stability doesn't improve, let us know via the Issues tab.

### Calibration Problems
If fewer than 9 fixation points are detected in the calibration heatmap, resulting in the "* Number of detected fixations (#) and targets (#) differ - exiting" error.

> This can happen if the participant didn't fixate on the calibration points or pupil tracking was lost at certain gaze positions during calibration. If you can identify the calibration target corresponding to the missing fixation you can edit it out of the targetx and targety lists. For example, if the central fixation at (0.5, 0.5) was missing,

> targetx = [0.5, 0.1, 0.9, 0.1, 0.9, 0.5, 0.1, 0.9, 0.5]

> targety = [0.5, 0.9, 0.9, 0.1, 0.1, 0.9, 0.5, 0.5, 0.1]

> becomes

> targetx = [0.1, 0.9, 0.1, 0.9, 0.5, 0.1, 0.9, 0.5]

> targety = [0.9, 0.9, 0.1, 0.1, 0.9, 0.5, 0.5, 0.1]

>  You can then rerun the calibration only (set overwrite = False) to generate gaze estimation.