### Banana PI ###

* **The watchdog doesn't actually reboot the system when hanging.**

### Cubietruck ###

* **The watchdog doesn't actually reboot the system when hanging.**

### Odroid C1 ###

* **Device will sometimes simply not boot.** The S805 fails for some reason to fetch the bootloader from the micro SD card. If you watch the serial output, you'll notice that it hangs after printing:

    QA5:A;SVN:B72;POC:17F;STS:0;BOOT:0;INIT:10;BOOT:1;

No fix has been found for this problem yet. The only workaround is to simply disconnect and reconnect the power supply.

