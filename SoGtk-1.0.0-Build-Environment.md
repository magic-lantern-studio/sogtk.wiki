This page describes how to build version 1.0.0 the SoGtk GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents

* [Dependencies](https://github.com/magic-lantern-studio/sogtk/wiki/SoGtk-1.0.0-Build-Environment#dependencies)
* [Download the Source](https://github.com/magic-lantern-studio/sogtk/wiki/SoGtk-1.0.0-Build-Environment#download-the-source)
* [Use the Magic Lantern Branch](https://github.com/magic-lantern-studio/soxt/wiki/SoGtk-1.0.0-Build-Environment#use-the-magic-lantern-branch)
* [SoGtk Build Instructions](https://github.com/magic-lantern-studio/soxt/wiki/SoGtk-1.0.0-Build-Environment#sogtk-build-instructions)
  * [Run CMake](https://github.com/magic-lantern-studio/sogtk/wiki/SoGtk-1.0.0-Build-Environment#run-cmake)
  * [Build SoXt](https://github.com/magic-lantern-studio/sogtk/wiki/SoXt-1.0.0-Build-Environment#build-soxt)
  * [Install SoXt](https://github.com/magic-lantern-studio/sogtk/wiki/SoXt-1.0.0-Build-Environment#install-sogtk)

# Dependencies

SoGtk has the following dependencies:

~~~~~
sudo apt-get install libmotif-dev libxmu-dev libxpm-dev cmake
~~~~~

## Download the Source

The Coin 3D SoGtk source code resides on Github (https://github.com/magic-lantern-studio/sogtk). It is in a Git repository and the following command can be used to retrieve the source:

~~~~~
git clone --recurse-submodules  https://github.com/magic-lantern-studio/sogtk sogtk
~~~~~

This will create the _sogtk_ directory and set the branch to _magiclantern_, bringing in the sogui modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D SoXt v1.4.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.