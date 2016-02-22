# Requirements

This package is written entirely in python 2.7 and relies heavily on numpy, scipy and opencv. Although MRGAZE is pure python, the python environments under Mac OS X and Linux have notable differences. We'll try to be as specific as possible.

### Mac OS X

MRGAZE was originally developed under Mac OS 10.9 (Mavericks). We won't be using Apple's python environment, rather the one supported by MacPorts. Selecting the MacPorts python over the Apple python is covered in [Installation](Installation)

| Package      | Version | Link | Comments |
|:---          |:---     |:---  |:---      |
| MacPorts     | 2.3.4+  | [MacPorts](https://www.macports.org) | OS X Package Manager |
| python       | 3.4+    |      | Everything now ported to python 3.4 |
| numpy        | 1.10.4+ |      | Core numerical methods |
| scipy        | 0.17.0+ |      | Scientific analysis |
| scikit-image | 0.11.3+ |      | SciKit image processing |
| pywavelets   | 0.4.0+  |      | Python wavelet toolbox |
| opencv       | 3.1.0+  |      | Image, video processing and machine vision |
| matplotlib   | 1.5.1+  |      | Matlab-style figure plotting |
| distutils    | 2.38+   |      | Software distribution |
