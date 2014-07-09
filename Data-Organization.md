# Data Organization

MRGAZE requires a specific organization data within subject/session directories containing calibration and gaze video files. Configuration files (mrgaze.cfg) control the analysis both globally and at the session level if needed.

### Example Directory Tree

    data/
      mrgaze.cfg [Global configuration file]
      session_1/
        videos/
          cal.mpg
          gaze.mpg
        results/
      session_2/
        mrgaze.cfg [Session-specific configuration file]
        videos/
          cal.mpg
          gaze.mpg
        results/
