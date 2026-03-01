Welcome to the Eclipse7 Repository wiki!

# Project Contents

## Manzy

### System Setup

* Ubuntu 25.10
  * User: Alan Tooring `toor:9286` `/home/toor`
  * User: Joe Coder `coder:code` `/home/code`
* Update & Upgrade: `sudo apt update` & `sudo apt upgrade`
* Chromium: $ `snap install chromium`
  * Login: EIRtony (magentaish) eclipseir.tony:O3Aug#10
  * Login: TonyFRM (blueish) tony.otto.frm:Lanc3r#7679
* LxQt Configuration Center
  * Network Connections
    * eno1
      * Switch Method from DHCP to Manual
      * Add static Address 192.168.2.101/24
      * Add DNS servers: 192.168.2.1, 8.8.8.8, 8.4.4.8
      * [Save]
  * Bluetooth Manager: _TBD Add Headset_
  * Openbox: 
    * Appearance
      * Button Order: NLMC
  * XScreenSaver:
    * Blank Only, Blank After 30, NO Lock
* GitKraken: `sudo snap install gitkraken --classic`
  * Clone into `/home/code/repo`
    * Elipse7
    * QtCV
    * CIRC
    * Moringa
    * MBFIA
    * INDI2
    * ottoZcode
  * Setup Builds into `/home/code/bin/`...

### Development Environment

* Linux Build Tools: `sudo apt install build-essential`
* Python 3: `sudo apt install python3`
* Python Toys: `sudo apt install python3-pip python3-venv`
* Qt download: `https://www.qt.io/development/download-qt-installer-oss`
* Make executable: `~/Downloads$ chmod 777 ./qt-online-installer-linux-x64-4.10.0.run` 
* Qt install: ~/Downloads$ `sudo ./qt-online-installer-linux-x64-4.10.0.run` 
  * _Note: Only for first time install, later use Maintenance Tool to modify._
  * Welcome: [Next]
  * Login: eclipseir.tony@gmail.com:03Aug#10, Disable [Next]
  * Obligations: Check I have read, `EclipseIR` [Next]
  * Options: Check Desktop, &iquest;Mobile>?, and Custom [Next]
  * Customize: 
    * Extensions
      * Qt PDF, Qt 6.10.2, both
    * Qt 
      * Qt 6.10.2
        * Desktop, Android
          * Additional Libraries
            * Uncheck Charts, Quick 3D, Sgader
            * Check Http Server, Image Formats, Multimedia, State Machines
          * Check Debug Info
      * Build Tools
        * Check Installer
    * [Next]
  * Agreement: Agree [Next]
  * Summary: Verify [Install]
  * Installing: Make a drink
  * Finished: [Finish]
* OpenGL: `sudo apt install libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev`
* OpenCV Libraries: `sudo apt install libopencv-dev`
* [Qt Preferences](QtPrefs.md)
* [OpenCV4.pri](OpenCV4pri.nd)


## Desktop

### [IREngine](./desktop/irengine.md): Eclipse Identity Recognition Engine
### [FrimView](./desktop/frimview.md): Frame Image Viewer
### [FaceView](./desktop/frimview.md): Detected Face Viewer
### [VidView](./desktop/frimview.md): Video Viewer


## Eclipse Libs

### eirCore

### eirGui

### eirImage - Color Management and Still Images

### eirVideo - The Magic of Moving Pictures

### eirWidgets

### eirObjdet

### eirStore

## QtCV Libs - OpenCV4 interface with Qt6 classes

### QtCVutils - Utilities for interfacing

### QtCVcore - Interface to QpenCV4 core module: Core functionality

### QtCVimgproc - Interface to QpenCV4 imgproc module: Image Processing

### QtCVimgcodecs - Interface to QpenCV4 imgcodecs module: Image file reading and writing

### QtCVvideoio - Interface to QpenCV4 videoio module: Video I/O

### QtCVhighgui - Interface to QpenCV4 highgui module: High-level GUI

### QtCVvideoio - Interface to QpenCV4 video module: Video Analysis

### QtCVcalib3d - Interface to QpenCV4 calib3d module: Camera Calibration and 3D Reconstruction

### QtCVfeatures2d - Interface to QpenCV4 fatures2d module: 2D Features Framework

### QtCVobjdetect - Interface to QpenCV4 objdetect module: Object Detection

### QtCVdnn - Interface to QpenCV4 objdetect module: Deep Neural Network

### QtCVml - Interface to QpenCV4 ml module: Machine Learning

### QtCVflann - Interface to QpenCV4 flann module: Clustering and Search in Multi-Dimensional Spaces

### QtCVphoto - Interface to QpenCV4 photo module: Computational Photography

### QtCVstitching - Interface to QpenCV4 stitching module: Images Stitching

### QtCVgapi - Interface to QpenCV4 gapi module: Graph API

## QtCVX Libs - OpenCV4 extras interface with Qt6 classes

### QtCValphamat - Interface to QpenCV4 alphamat extra module: Alpha Matting









