## File Location And Role

The file lives at `/data/etc/motioneye.conf`. At first boot, it is created from the template file `/boot/motioneye.conf`, if present, or otherwise from [`/etc/motioneye.conf`](https://github.com/ccrisan/motioneyeos/blob/master/board/common/overlay/etc/modprobe.d/modprobe.conf)

## File Format

The file should contain only `name value` lines (e.g. `log_level info`).

## Available Options

See [motionEye's Configuration File](https://github.com/ccrisan/motioneye/wiki/Configuration-File) article for more details on available options, keeping in mind that the default values of motionEyeOS are different from those of motionEye.