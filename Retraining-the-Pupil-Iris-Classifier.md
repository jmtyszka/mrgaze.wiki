Although we've done our best to provide a reliable classifier for automatically finding and tracking the pupil-iris complex in a video, it's likely that your videos will look different from ours and that the classifier will need retraining. Here's how to do that (it's not particularly straightforward, but not too difficult either).

### Creating a training set

You'll need two training sets of JPEG images extracted from your videos showing either good examples of open eyes (Positive) or good examples of blinks, squints, etc where you don't want MrGaze to attempt pupilometry (Negative).

Starting with a raw video (we'll use an AVI file as an example), you can extract a frame every 10 seconds using ffmpeg, which is freely available on most platforms (we use the MacPorts version under OS X Yosemite).

> % ffmpeg -i example.avi -vf fps=1/30 example_%03d.jpg