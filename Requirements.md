# Requirements

This package is written entirely in python 2.7 and relies heavily on numpy, scipy and opencv. MRGAZE was originally developed under Mac OS 10.9 (Mavericks) with MacPorts for python package management.

## List of required software and python packages

Although MRGAZE is pure python, the python environments under Mac OS X and Linux have notable differences. We'll try to be as specific as possible.

### Mac OS X

We won't be using Apple's python environment, rather the one supported by MacPorts.

| Package    | Version | Link | Comments |
|:-----------|:--------|:-----|:---------|
| MacPorts   | 2.3.1+  | [MacPorts](https://www.macports.org) | OS X Package Manager |
| python     | 2.7.x   |      | Python 2.7 for now - upgrading to 3.x |
| numpy      | 1.8.1+  |      | Core numerical methods |
| scipy      | 0.14.0+ |      | Scientific analysis |
| opencv     | 2.4.9+  |      | Image, video processing and machine vision |
| matplotlib | 1.3.1+  |      | Matlab-style figure plotting |
| distutils  | 1.91.2+ |      | Software distribution |

Selecting the MacPorts python over the Apple python is covered in [Installation](Installation)