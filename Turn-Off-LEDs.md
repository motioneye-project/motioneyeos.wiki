As mentioned in Issue #184.

Set these values in your /boot/config.txt


    # Disable the ACT LED.
    dtparam=act_led_trigger=none
    dtparam=act_led_activelow=off

    # Disable the PWR LED.
    dtparam=pwr_led_trigger=none
    dtparam=pwr_led_activelow=off


For Raspberry Pi Zero:

    # Disable the ACT LED.
    dtparam=act_led_trigger=none
    dtparam=act_led_activelow=on


For Raspberry Pi 3B+:

    # Disable the Ethernet LEDs.
    dtparam=eth_led0=14
    dtparam=eth_led1=14


As mentioned in [Issue #184](https://github.com/ccrisan/motioneyeos/issues/184) and [Issue #832](https://github.com/ccrisan/motioneyeos/issues/832)

Please note that the `boot` partition is mounted as _**read-only**_ by default. If you want to make changes to it, you'll have to remount it as read-write first.

To remount boot as read-write: `mount -o remount,rw,noatime,sync /boot`

When you are done editing the boot file, you can simply reboot your device and it will be mounted as read-only again.