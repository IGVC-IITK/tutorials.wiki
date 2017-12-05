# ZED Setup Guide
This page guides you through the setting up of ZED Stereo Camera.

1. **Install the dependencies:**

     a. [NVIDIA Display Driver](http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux) (current version is nvidia-387).

     b. NVIDIA CUDA Toolkit 9.0. If you have an earlier version, it is better to uninstall it first (since it takes up a lot of space and may not replaced by the newer version) using `sudo apt-get --purge remove cuda`(or `sudo apt-get --purge remove cuda-8` [this](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)-0 if  you installed it that way). Follow [this](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) guide upto step 2.6, then download [network.deb](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=debnetwork) and follow the instructions on the same page. Then go back to the guide and perform [step 7.1.](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#post-installation-actions)

     c. `sudo apt-get install build-essential` (You probably have this already.)