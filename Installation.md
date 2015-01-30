### Stable Version ###

All releases are available from [here](https://github.com/ccrisan/motionPie/releases) and are marked by date.

1. download the latest stable release (called `motionPie-YYYYmmdd.img.gz`)
2. extract the image file called `motionPie.img` from the archive
3. write the image file to your SD card:

    **If you run Linux or OSX**, there's a [writeimage.sh](https://raw.githubusercontent.com/ccrisan/motionPie/master/board/raspberrypi/writeimage.sh) script that will do everything for you, including the setup of a wireless network connection. Just run the script as follows (replacing the arguments with appropriate values):
    
        ./writeimage.sh -d /dev/mmcblk0 -i /path/to/motionPie.img -n yournet:yourkey
        
   Optionally you can give other arguments to `writeimage.sh` to configure various features of your system. Here's a full list of available arguments:

* `<-i image_file>` - indicates the path to the image file (e.g. `-i /home/user/Download/motionPie.img`)
* `<-d sdcard_dev>` - indicates the path to the sdcard block device (e.g. `-d /dev/mmcblk0`)
* `[-a off|public|auth|writable]` - configures the internal samba server (e.g. `-a auth`)
    * default - shares are read-only, no authentication required
    * `off` - samba server disabled
    * `public` - shares are read-only, no authentication required
    * `auth` - shares are read-only, authentication required
    * `writable` - shares are writable, authentication required
* `[-f off|public|auth|writable]` - configures the internal ftp server (e.g. `-f auth`)
    * default - read-only mode, anonymous logins
    * `off` - ftp server disabled
    * `public` - read-only mode, anonymous logins
    * `auth` - read-only mode, authentication required
    * `writable` - writable mode, authentication required
* `[-h off|on]` - configures the internal ssh server (e.g. `-h on`)
    * default - ssh server enabled
    * `off` - ssh server disabled
    * `on` - ssh server enabled
* `[-l]` - disables the LED on the CSI camera module
* `[-n ssid:psk]` - sets the wireless network name and key (e.g. `-n mynet:mykey1234`)
* `[-o none|modest|medium|high|turbo]` - overclocks the PI according to a preset (e.g. `-o high`)
    * default - arm=900Mhz, core=500Mhz, sdram=500MHz, ov=6
    * `none` - arm=700Mhz, core=250Mhz, sdram=400MHz, ov=0
    * `modest` - arm=800Mhz, core=250Mhz, sdram=400MHz, ov=0
    * `medium` - arm=900Mhz, core=250Mhz, sdram=450MHz, ov=2
    * `high` - arm=950Mhz, core=250Mhz, sdram=450MHz, ov=6
    * `turbo` - arm=1000Mhz, core=500Mhz, sdram=600MHz, ov=6
* `[-p port]` - listen on the given port rather than on 80 (e.g. `-p 8080`)
* `[-s ip/cidr:gw:dns]` - sets a static IP configuration instead of DHCP (e.g. `-s 192.168.3.107/24:192.168.3.1:8.8.8.8`)
* `[-w]` - disables rebooting when the network connection is lost

    **If you don't know how to write an OS image to an SD card**, just follow [these instructions](http://www.raspberrypi.org/documentation/installation/installing-images/README.md). System customizations are not available when using these methods.

### Latest GIT Version ###

Although not recommended, you may want to compile the latest GIT version. You need a computer running Linux to do this. Follow the steps below to download, compile and prepare the image from the GIT repo. Replace [sbc] with your actual SBC (e.g. `raspberrypi`).

1. make sure your system meets the [BuildRoot requirements](http://buildroot.uclibc.org/downloads/manual/manual.html#requirement)
2. clone the repository:
    
        git clone --depth 1 https://github.com/ccrisan/motionPie.git

3. choose the configuration for your SBC:

        make [sbc]_defconfig

4. compile everything (don't use `-j`):

        make

5. prepare your image file (will invoke sudo):

        board/[sbc]/mkimage.sh
        
    If everything went well, you will find your freshly built image at `output/[sbc]/images/motionPie.img`.

6. write the image file to your SD card using your preferred method (e.g. with `dd`, replacing `/dev/mmcblk0` with your SD card reader device):

        sudo dd if=output/[sbc]/images/motionPie.img of=/dev/mmcblk0 bs=4M

### First Boot ###

When booting a fresh image installation, a few initialization steps will take place and therefore the system won't be ready for about 1-2 minutes. These steps are:

* preparing the data partition on the SD card
* configuring SSH remote access
* setting the default root password for remote login (to the PI's serial number)
* auto-configuring any installed camera devices

Of course your motionPie needs an IP address before you can communicate with it so you'll have to use the ethernet connection with DHCP enabled, at least for the first configuration. This will set the IP address of the Raspberry Pi.

As soon as your motionPie is ready it will listen on port 80 and present you with a web user interface. To access this, enter the IP address of the Raspberry Pi in the address bar of your browser.  To find the address, connect to your router (most routers can display the addresses of all connected devices) and look for a device name beginning with "mp-".  Alternatively, use a network scanner such as the free phone app `fing`. 

Click on the key icon on the upper left side of the page to *switch user* to admin. Use `admin` with no password when asked for credentials.

