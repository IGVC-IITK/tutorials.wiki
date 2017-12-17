# ZED Setup Guide
This page guides you through the setting up of ZED Stereo Camera.

1. **Install the dependencies:**

     a. Check the correct driver for your GPU and install the compatible one. Follow the steps given at [NVIDIA Display Driver](http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux) (current version is nvidia-387).

     b. NVIDIA CUDA Toolkit 9.0. If you have an earlier version, it is better to uninstall it first (since it takes up a lot of space and may not replaced by the newer version) using `sudo apt-get --purge remove cuda`(or `sudo apt-get --purge remove cuda-8` [this](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)-0 if  you installed it that way). Follow [this](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) guide upto step 2.6, then download [network.deb](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=debnetwork) and follow the instructions on the same page. Then go back to the guide and perform [step 7.1.](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#post-installation-actions)

     c. `sudo apt-get install build-essential` (You probably have this already.)

2. **Install the ZED SDK:**

     a. Download ZED_SDK.run file using `curl -o ZED_SDK_Linux_Ubuntu16_v2.2.1.run "https://cdn.stereolabs.com/developers/downloads/ZED_SDK_Linux_Ubuntu16_v2.2.1.run"`. If the command gives SSL error (due to ironport proxy), retry until it downloads.

     b. Make the downloaded file executable by running `sudo chmod +x ZED_SDK_Linux_Ubuntu16_v2.2.1.run`.

     c. Connect the camera to your system via a USB 3.0 port (so that it can detect the serial number during installation to download the calibration file).

     d. Run the executable `./ZED_SDK_Linux_Ubuntu16_v2.2.1.run`.

     e. If you face proxy issues while downloading the calibration, just download and copy [this](http://calib.stereolabs.com/?SN=12173) file to this path: /usr/local/zed/settings

3. **Install the ZED ROS Wrapper:**

     a. Follow the installation instructions (section 2.3) on [this](http://wiki.ros.org/zed-ros-wrapper) page.

     b. Run this command to check if everything is working fine: `roslaunch zed_wrapper display.launch`

     c. Make sure the video runs at HD720p@60fps at least.
