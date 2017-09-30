### Write The OS Image ###

All releases are available from [here](https://github.com/ccrisan/motioneyeos/releases) and are marked by date.

1. download the latest stable release called `motioneyeos-[board]-yyyymmdd.img.gz`, where *[board]* is the name of your board
2. extract the image file from the archive
3. write the image file to your SD card:

    **If you use Windows**, just follow [these instructions](http://www.raspberrypi.org/documentation/installation/installing-images/windows.md).

    **If you use Linux or OSX**, there's a [writeimage.sh](https://raw.githubusercontent.com/ccrisan/motioneyeos/master/writeimage.sh) script that will do everything for you, including the optional setup of a wireless network connection and setting a static IP address. Just run the script as follows (replacing the arguments with appropriate values):

        ./writeimage.sh -d /dev/mmcblk0 -i "/path/to/motioneyeos.img"

    **note**: specify the device path to the disk and not to some partition (e.g. `/dev/mmcblk0` instead of `/dev/mmcblk0p1`)

    You can preconfigure a wireless network connection:

        ./writeimage.sh -d /dev/mmcblk0 -i "/path/to/motioneyeos.img" -n 'yournet:yourkey'

    If you prefer a static IP instead of DHCP, just run the following command:

        ./writeimage.sh -d /dev/mmcblk0 -i "/path/to/motioneyeos.img" -s "192.168.1.101/24:192.168.1.1:8.8.8.8"

    Any other image writing method should work, including using the Unix `dd` command.


If you are having problems using writeimage.sh try using https://etcher.io/ as mentioned in [Issue #857](https://github.com/ccrisan/motioneyeos/issues/857)


### First Boot ###

When booting a fresh image installation, a few initialization steps will take place and therefore the system won't be ready for about 1-2 minutes. *Please do not disconnect or reboot your board during these first two minutes!*. These steps are:

* preparing the data partition on the SD card
* configuring SSH remote access
* auto-configuring any detected camera devices

Of course your motionEyeOS needs an IP address before you can communicate with it so you'll have to use the ethernet connection with DHCP enabled, unless you have preconfigured a static IP address.

As soon as your motionEyeOS is ready it will listen on port 80 and present you a web user interface. To access it, enter the IP address of your board in the address bar of your browser. To find the address, connect to your router (most routers can display the addresses of all connected devices) and look for a device name beginning with "meye-". Alternatively, you can use a network scanner such as the free mobile app `Fing`.

Click on the user icon on the upper-left side of the page to *switch user* to administrator. Use `admin` with no password when asked for credentials. Feel free to explore all the available configuration options.
