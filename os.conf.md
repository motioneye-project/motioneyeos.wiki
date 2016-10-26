## File Location And Role

The file can be found at `/data/etc/os.conf`. At first boot, it is created from the template file `/boot/os.conf`, if present, or otherwise from [`/etc/os.conf`](https://github.com/ccrisan/motioneyeos/blob/master/board/common/overlay/etc/os.conf).

The file contains settings that affect the functioning of the entire operating system.

## File Format

This is a simple shell script that should contain only `name="value"` lines. The file is *sourced* by various init scripts.

## Available Variables

##### `os_debug`

If set to `true`, enables verbose logging and various debugging options. Defaults to `false`.

##### `os_prereleases`

If set to `true`, the system will consider prereleases/beta versions when checking for updates. Defaults to `false.

##### `os_tty_login`

Determines the tty to be used as a login console (used for debugging purposes). The default value depends on the board, but it usually is `tty1`.

##### `os_eth`

Determines the name of the ethernet (wired) network interface. Defaults to `eth0`.

##### `os_wlan`

Determines the name of the WiFi (wireless) network interface. Defaults to `wlan0`.

##### `os_ppp`

Determines the name of the mobile network (modem) interface. Defaults to `ppp0`.

##### `os_networkless`

When `true`, the system won't start any services that depend on (require) a network connection. Defaults to `false`.

##### `os_country`

Represents the country and is currently used for selecting the wireless regulatory domain. The value must be given as an ISO3166 alpha2 (two letters) country code. Defaults to `US`.
