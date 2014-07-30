# Installation

### Mac OS 10.9 (Mavericks)

You'll need sudo permission (ask your system administrator). All lines beginning with a $ are executed from within a Terminal.

1. Install the latest version of [MacPorts](www.macports.org). See [Requirements](Requirements).

2. Install python 2.7 and required packages. See [Requirements](Requirements).

```
$ sudo port install python27 numpy scipy disutils
$ sudo port install py27-scikit-image py27-pywavelets
$ sudo port install opencv +python27
```

3. Download the mrgaze package from [GitHub](https://github.com/jmtyszka/mrgaze/archive/master.zip)

4. Expand the zip file into a temporary folder (eg ~/temp)

5. Run the setup.py script within the expanded folder

```
$ sudo python setup.py install
```

6. Add the following lines to your .bashrc or .bash_profile to let your shell find the MRGAZE scripts

```
# Add active python site-packages script directory to path
PYBIN=`python -c "import distutils.sysconfig as ds; import os; print(os.path.join(ds.PREFIX,'bin'))"`
export PATH=${PATH}:${PYBIN}
```

### Ubuntu 14.04.1 LTS, Trusty Tahr

1. Install Dependencies. 

```
$ sudo apt-get install python-setuptools python-numpy python-scipy python-opencv python-pywt python-skimage
```

2. Run the setup.py script within the expanded folder

```
$ sudo python setup.py install
```
