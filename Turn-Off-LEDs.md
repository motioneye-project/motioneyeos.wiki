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

As mentioned in [Issue #184](https://github.com/ccrisan/motioneyeos/issues/184) and [Issue #832](https://github.com/ccrisan/motioneyeos/issues/832)