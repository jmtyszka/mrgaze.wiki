### Path Issues
1. Cannot run mrgaze_*.py scripts

> Check that binary install directory for python is in your path and rerun your .bashrc or .bash_profile script (OS X and Linux).

### Calibration Problems
1. Fewer than 9 fixation points are detected in the calibration heatmap, resulting in the "* Number of detected fixations (8) and targets (9) differ - exiting" error.

> This can happen if the participant didn't fixate on the calibration points or pupil tracking was lost at certain gaze positions during calibration. If you can identify the calibration target corresponding to the missing fixation you can edit it out of the targetx and targety lists. For example, if the central fixation at (0.5, 0.5) was missing,

> targetx = [0.5, 0.1, 0.9, 0.1, 0.9, 0.5, 0.1, 0.9, 0.5]

> targety = [0.5, 0.9, 0.9, 0.1, 0.1, 0.9, 0.5, 0.5, 0.1]

> becomes

> targetx = [0.1, 0.9, 0.1, 0.9, 0.5, 0.1, 0.9, 0.5]

> targety = [0.9, 0.9, 0.1, 0.1, 0.9, 0.5, 0.5, 0.1]

>  You can then rerun the calibration only (set overwrite = False) to generate gaze estimation.