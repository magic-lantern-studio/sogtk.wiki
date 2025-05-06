This page describes how to build version 1.0.0 the SoGtk GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

# Table of Contents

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