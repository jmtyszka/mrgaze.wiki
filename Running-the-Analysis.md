One you have a correctly named and organized data directory tree, you're ready to run the MRGAZE analysis scripts. Both the single-session and the batch script are run from the command line. Under OS X and Ubuntu, this accessed from a Terminal application.

### Setup
Make sure that the mrgaze_single.py and mrgaze_batch.py scripts are in the executable path. For example, typing ```which mrgaze_single.py``` should return the path to the script, eg ```/usr/local/bin/mrgaze_single.py```. If it doesn't, go to [Troubleshooting](Troubleshooting).

### Single session analysis

1. Open a command line terminal.
2. Navigate to your data root directory (see [Data Organization](Data Organization))
3. Type ```mrgaze_single.py [SUBJECT_SESSION_NAME] <Enter>``` where [SUBJECT_SESSION_NAME] is replaced by your single session directory name (eg RA0100_1)

The analysis pipeline will run on the single session directory specified. If no mrgaze.cfg file was present in the session directory, one will be created and can be edited before rerunning the analysis if necessary. Pipeline output will depend on configuration settings (see [Configuration File](Configuration File))

### Batch analysis

1. Open a command line terminal.
2. Navigate to your data root directory (see [Data Organization](Data Organization))
3. Type ```mrgaze_batch.py <Enter>```

The analysis pipeline will run on the single session directory specified. If no mrgaze.cfg file was present in the session directory, one will be created and can be edited before rerunning the analysis if necessary. Pipeline output will depend on configuration settings (see [Configuration File](Configuration File))