## File Location And Role

The file can be found at `/data/etc/watch.conf`. At first boot, it is created from the template file `/boot/watch.conf`, if present, or otherwise from [`/etc/watch.conf`](https://github.com/ccrisan/motioneyeos/blob/master/board/common/overlay/etc/watch.conf).

The file contains settings that control how various components of the system (such as services or network connectivity) are watched over.

## File Format

This is a simple shell script that should contain only `name="value"` lines. The file is *sourced* by many init scripts.

## Available Variables

##### `link_watch`

Determines the timeout, in seconds, used to wait for a response from the date/time server, when synchronizing the system time. Defaults to `10`.

##### `link_watch_timeout`

##### `ip_watch`

##### ``
##### ``