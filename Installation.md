# Installation

### Mac OS 10.9 (Mavericks)

You'll need sudo permission (ask your system administrator). All lines beginning with a $ are executed from within a Terminal.

1. Install the latest version of [MacPorts](www.macports.org)

2. Install python 2.7

  $ _sudo port install python27_

3. Install essential packages for python 2.7

  $ _sudo port install numpy scipy opencv +python27_

4. Download the mrgaze package from GitHub

  [Download the zip archive from here](https://github.com/jmtyszka/mrgaze/archive/master.zip)

5. Expand the zip archive and run the setup.py script

  $ _sudo python setup.py install_


