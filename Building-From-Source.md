If you want to compile the latest GIT version, you need a computer running Linux (any recent distro should work). Follow the steps below to download, compile and prepare the image from the GIT repo. Replace [sbc] with your actual SBC (e.g. `raspberrypi`).

1. make sure your system meets the [BuildRoot requirements](http://buildroot.uclibc.org/downloads/manual/manual.html#requirement)

2. clone the repository:
    
        git clone --depth 1 https://github.com/ccrisan/motionPie.git

3. build the image for your SBC (you'll be prompted for your password to become root at some point):

        cd motionPie && ./build.sh [sbc]

    If everything went well, you will find your freshly built image at `output/[sbc]/images/motionPie.img`.

6. write the image file to your SD card using your preferred method (e.g. with `dd`, replacing `/dev/mmcblk0` with your SD card reader device):

        sudo dd if=output/[sbc]/images/motionPie.img of=/dev/mmcblk0 bs=4M
