In isolated areas where network connectivity is not an option, you may wish to access motionEyeOS via its own WiFi network. This can be achieved by configuring your board as a WiFi Access Point.

While having your setup behave as an access point may sound cool, keep in mind that:

 * not all board/WiFi adapter combinations support this feature (the Raspberry PI 3 and Zero W do)
 * the actual throughput is in many cases below what you normally get when using a proper access point
 * the connection is often unstable due to broken or experimental drivers
 * the WiFi signal strength is usually lower than what you normally get when using a proper access point
 * you can't use your WiFi adapter in both access point and client (station) mode at the same time

#### Access Point Activation
To activate the access point mode on your motionEyeOS you'll need to complete the following two steps:

1. Enable `hostapd`

    The `hostapd` daemon is the component that makes your WiFi adapter broadcast a network SSID and allow other clients to connect. It is automatically started if you provide a `hostapd.conf` file. This needs to be placed on the boot partition **before the first boot**, as it will be copied on the data partition and used thereafter.

    Following is a simple example of a hostapd configuration that will create an access point with network name `myssid`, key `12345678` and WPA2 encryption, on channel 1:

        ssid=myssid
        wpa_passphrase=12345678
        wpa=2
        wpa_key_mgmt=WPA-PSK
        interface=wlan0
        channel=1
        driver=nl80211
        hw_mode=g
        ieee80211n=1
        ieee80211ac=1