### Write The OS Image ###

All releases are available from [here](https://github.com/ccrisan/motionPie/releases) and are marked by date.

1. download the latest stable release called `motionpie-[sbc]-yyyymmdd.img.gz`, where *[sbc]* is the name of your board
2. extract the image file from the archive
3. write the image file to your SD card:

    **If you run Windows**, just follow [these instructions](http://www.raspberrypi.org/documentation/installation/installing-images/windows.md).

    **If you run Linux or OSX**, there's a [writeimage.sh](https://raw.githubusercontent.com/ccrisan/motionPie/master/board/common/writeimage.sh) script that will do everything for you, including the setup of a wireless network connection. Just run the script as follows (replacing the arguments with appropriate values):

        ./writeimage.sh -d /dev/mmcblk0 -i /path/to/motionPie.img -n yournet:yourkey

    Any other image writing method should work, including using the Unix `dd` command.

### First Boot ###

When booting a fresh image installation, a few initialization steps will take place and therefore the system won't be ready for about 1-2 minutes. These steps are:

* preparing the data partition on the SD card
* configuring SSH remote access
* setting the default root password for remote login (to the board's serial number)
* auto-configuring any installed camera devices

Of course your motionPie needs an IP address before you can communicate with it so you'll have to use the ethernet connection with DHCP enabled, at least for the first configuration.

As soon as your motionPie is ready it will listen on port 80 and present you with a web user interface. To access it, enter the IP address of your board in the address bar of your browser. To find the address, connect to your router (most routers can display the addresses of all connected devices) and look for a device name beginning with "mp-".  Alternatively, you can use a network scanner such as the free phone app `Fing`.

Click on the key icon on the upper left side of the page to *switch user* to administrator. Use `admin` with no password when asked for credentials.
